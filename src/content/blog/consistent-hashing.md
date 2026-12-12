---
title: "Consistent hashing, visually: adding a node without moving every key"
description: "With hash(key) % N, adding one cache server sends about 80% of keys to a different server. Consistent hashing moves only the keys the new server takes over. Here's how the ring works, drawn from real output, with tested Go code and the trade-offs against rendezvous, jump hash and fixed slots."
pubDate: 2026-12-06
tags: [distributed-systems, caching, go, load-balancing, hashing]
draft: false
---

A service keeps sessions in four cache servers. To pick a server for a key it does the obvious thing:

```go
// Modulo is the naive mapping: hash the key, take it mod the node count.
func Modulo(key string, nodes []string) string {
	return nodes[hash64(key)%uint64(len(nodes))]
}
```

(`hash64` is any stable 64-bit hash; the one used here is shown later.) Traffic grows, so someone adds a fifth server. Within seconds the cache hit rate collapses, every request falls through to the database, and the database, which was sized for a warm cache, falls over.

Nothing failed. Adding the fifth server changed `len(nodes)` from 4 to 5, and that changed the answer for almost every key. A key stays where it was only if `h % 4 == h % 5`, which is true for 4 out of every 20 hash values. So **80% of keys moved**, and a moved key is a cache miss. In general, going from N to N + 1 servers keeps only 1/(N + 1) of keys in place. The more servers you have, the worse a resize gets.

The nginx docs say the same about their plain `hash` load-balancing method: "adding or removing a server from the group may result in remapping most of the keys to different servers" ([nginx upstream module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#hash)).

What you want is a mapping where adding a fifth server moves about a fifth of the keys, all of them **to** the new server, and leaves everything else alone. That's consistent hashing.

## The ring

Consistent hashing was introduced by Karger and colleagues in 1997, for spreading web caches across machines ([Consistent Hashing and Random Trees](https://doi.org/10.1145/258533.258660)). The idea fits in two sentences:

1. Hash every **server** to a point on a circle, the range of a 64-bit hash with the end joined back to the start.
2. Hash every **key** to a point on the same circle, and walk clockwise until you hit a server. That server owns the key.

Each server owns the arc between the server before it and itself. Add a server, and it lands somewhere on the circle and takes over part of **one** arc. Keys on every other arc don't notice.

The test code for this post can draw the ring cut open at 0 and laid flat as 64 cells, each showing the first letter of the server that owns that part of the hash space. Here are three servers, `alpha`, `bravo` and `charlie`, each placed on the ring once, and then the same ring after adding `delta`:

```text
before  aaaaaaaaaaaabbbbbbcccccccccccccccccccccccccccccccccccccaaaaaaaaa
after   dddddddddddabbbbbbcccccccccccccccccccccccccccccccccccccddddddddd
moved   ^^^^^^^^^^^                                            ^^^^^^^^^
```

(The `a` region wraps around: the left and right ends are the same arc.)

Two things jump out. The good one: only cells that `delta` took over changed. The bad one: the split is terrible. `charlie` owns more than half of the hash space before and after, while `bravo` owns under a tenth. And `delta` took its whole share from `alpha`, so `alpha` lost most of its keys while `charlie` kept every one.

Random points on a circle aren't evenly spaced, so with one point per server the arcs vary wildly.

## Virtual nodes

The fix is to put each server on the ring many times, at points derived from names like `alpha#0`, `alpha#1`, and so on. These are **virtual nodes**. Each server now owns many small arcs scattered around the circle, and the sum of many random arcs is much closer to the average than one random arc.

The same three servers with 8 points each, before and after adding `delta`:

```text
before  accccccccccaaaaabbbbccccccccccaaccccccbbbbbaaaaacbcccccaaabbaaaa
after   addddddddddadddabbbbcccdddccccaaddddccbbbdbdddddcbcccccaaadbaaaa
moved    ^^^^^^^^^^ ^^^        ^^^      ^^^^     ^ ^^^^^          ^
```

`delta` now takes small pieces from all three servers instead of one large piece from a single neighbour. The same thing helps when a server **dies**: its keys spread over many survivors instead of doubling the load on whoever happens to be next on the ring.

Eight points is still lumpy. Here's how balance improves with more virtual nodes for a ring of 10 servers, measured as the exact share of the hash space each server owns:

```text
   1 vnodes per node: smallest 0.39×, largest 1.73× the average share
  10 vnodes per node: smallest 0.62×, largest 1.58× the average share
 100 vnodes per node: smallest 0.87×, largest 1.18× the average share
1000 vnodes per node: smallest 0.95×, largest 1.05× the average share
```

More points cost memory and a slightly slower lookup, which is a binary search over all of them. For comparison, Envoy's ring hash load balancer defaults to a ring of at least 1,024 entries and allows up to 8M ([RingHash config](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/load_balancing_policies/ring_hash/v3/ring_hash.proto)), and the `cassandra.yaml` shipped with current Cassandra sets `num_tokens: 16` per node and turns on `allocate_tokens_for_local_replication_factor`, an allocation algorithm that chooses tokens to balance load rather than placing them at random ([cassandra.yaml](https://github.com/apache/cassandra/blob/trunk/conf/cassandra.yaml)).

Virtual nodes also give you **weights** for free. Envoy places each host on the ring "some number of times proportional to its weight" ([Envoy load balancers](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers)). A server with twice the memory gets twice the points.

## A Go implementation

First, the hash function. It has to give the same answer in every process that uses the ring, so it can't be a seeded hash. I use the first 8 bytes of SHA-256: it's in the standard library, its output is well mixed even for similar inputs like `cache-1#17` and `cache-1#18`, and every language has it.

```go
// hash64 turns any string into a point on the ring. It must give the same
// answer in every process and every language that shares the ring, so it
// uses a fixed, well-specified function rather than a seeded one.
func hash64(s string) uint64 {
	sum := sha256.Sum256([]byte(s))
	return binary.BigEndian.Uint64(sum[:8])
}
```

The ring itself is a sorted slice of points:

```go
type point struct {
	hash uint64
	node string
}

// Ring is an immutable consistent-hash ring. To change membership, build a
// new one; that keeps lookups lock-free and every caller sees one version.
type Ring struct {
	points []point // sorted by hash
}

// NewRing places each node on the ring vnodes times.
func NewRing(nodes []string, vnodes int) *Ring {
	r := &Ring{points: make([]point, 0, len(nodes)*vnodes)}
	for _, n := range nodes {
		for i := 0; i < vnodes; i++ {
			r.points = append(r.points, point{hash64(n + "#" + strconv.Itoa(i)), n})
		}
	}
	slices.SortFunc(r.points, func(a, b point) int {
		if c := cmp.Compare(a.hash, b.hash); c != 0 {
			return c
		}
		return cmp.Compare(a.node, b.node) // break the (very unlikely) tie the same way everywhere
	})
	return r
}
```

A lookup is "find the first point at or after this hash", which is a binary search. Falling off the end means wrapping around to the first point, which is what makes it a ring:

```go
// search returns the index of the first point at or after h, wrapping
// around to 0 past the end of the ring.
func (r *Ring) search(h uint64) int {
	i, _ := slices.BinarySearchFunc(r.points, h, func(p point, h uint64) int {
		return cmp.Compare(p.hash, h)
	})
	if i == len(r.points) {
		i = 0
	}
	return i
}

// Get returns the node that owns key: the first point clockwise from the key's hash.
func (r *Ring) Get(key string) string {
	if len(r.points) == 0 {
		return ""
	}
	return r.points[r.search(hash64(key))].node
}
```

That's the whole algorithm. The `consistenthash` package in [golang/groupcache](https://github.com/golang/groupcache/blob/master/consistenthash/consistenthash.go) does the same thing in about 80 lines, with CRC-32 as its default hash.

## Measuring it

The tests map 100,000 keys onto four servers, add a fifth, and count how many keys changed owner. They also check where each moved key went:

```text
modulo            4 → 5 nodes:  79.9% of keys moved
ring, 100 vnodes  4 → 5 nodes:  17.0% of keys moved
```

For the ring, every moved key went to `cache-5`. Nothing was shuffled between the four old servers. A matching test removes a server and checks that the only keys that move are the ones it owned.

Why 17% and not exactly 20%? With 100 virtual nodes, `cache-5` happens to own 17.2% of the ring. The ring moves exactly the keys in the new server's arcs, so its imbalance shows up directly in how many keys it takes. More virtual nodes would bring that closer to 20%.

## Replicas: keep walking

To store a key on three servers, keep walking clockwise after the owner and collect the next **distinct** servers. With virtual nodes the next point is often the same server again, so it has to be skipped:

```go
// GetN returns up to n distinct nodes for key, walking clockwise.
// The first is the owner; the rest are where its replicas go.
func (r *Ring) GetN(key string, n int) []string {
	if len(r.points) == 0 || n <= 0 {
		return nil
	}
	out := make([]string, 0, n)
	start := r.search(hash64(key))
	for i := 0; i < len(r.points) && len(out) < n; i++ {
		node := r.points[(start+i)%len(r.points)].node
		if !slices.Contains(out, node) {
			out = append(out, node)
		}
	}
	return out
}
```

If the owner dies, the next server in that list is already the new owner and already has a copy.

## Changing membership safely

The ring is immutable on purpose. When a server joins or leaves, build a new ring and swap it in atomically. Lookups never take a lock, and no lookup ever sees half an update:

```go
// Router holds the current ring. Lookups never block; a membership change
// builds a whole new ring and swaps it in with one atomic store.
type Router struct {
	ring atomic.Pointer[Ring]
}

func NewRouter(nodes []string, vnodes int) *Router {
	r := &Router{}
	r.SetNodes(nodes, vnodes)
	return r
}

func (r *Router) SetNodes(nodes []string, vnodes int) {
	r.ring.Store(NewRing(nodes, vnodes))
}

func (r *Router) Get(key string) string {
	return r.ring.Load().Get(key)
}
```

A test hammers `Get` from eight goroutines while membership changes underneath, and passes under `go test -race`.

## Alternatives to the ring

The ring isn't the only way to get "add a server, move only its share". Two others are short enough to show in full.

**Rendezvous hashing**, also called highest random weight, scores every server against the key and picks the highest score. It was published by Thaler and Ravishankar in 1998 ([Using Name-Based Mappings to Increase Hit Rates](https://www.microsoft.com/en-us/research/?p=362984)):

```go
// Rendezvous (highest random weight) scores every node for the key and
// picks the highest. No ring, no virtual nodes, but O(nodes) per lookup.
func Rendezvous(key string, nodes []string) string {
	var best string
	var bestScore uint64
	for _, n := range nodes {
		if s := hash64(n + "/" + key); best == "" || s > bestScore {
			best, bestScore = n, s
		}
	}
	return best
}
```

Adding a server only changes the answer for keys where the new server scores highest, and those keys all move to it. It needs no virtual nodes, and the top N scores give you N replicas. The cost is one hash per server on every lookup.

**Jump consistent hash**, by Lamping and Veach ([A Fast, Minimal Memory, Consistent Hash Algorithm](https://arxiv.org/abs/1406.2294)), needs no table or ring at all, only a few local variables:

```go
// Jump is Lamping and Veach's jump consistent hash. It maps a 64-bit key
// to a bucket in [0, buckets) without any table or ring, but buckets are
// numbered: you can only add or remove the last one.
func Jump(key uint64, buckets int) int {
	var b, j int64 = -1, 0
	for j < int64(buckets) {
		b = j
		key = key*2862933555777941757 + 1
		j = int64(float64(b+1) * (float64(int64(1)<<31) / float64((key>>33)+1)))
	}
	return int(b)
}
```

The catch is in the comment. Jump hash returns a bucket **number**, so it suits shards numbered 0 to N − 1 that only grow or shrink at the end. It can't remove server 2 out of 5. That makes it a good fit for sharding data across numbered partitions, and a poor one for a cache cluster where any machine can die.

The same test, run on all four:

```text
modulo            4 → 5 nodes:  79.9% of keys moved
ring, 100 vnodes  4 → 5 nodes:  17.0% of keys moved
rendezvous        4 → 5 nodes:  19.8% of keys moved
jump              4 → 5 nodes:  20.0% of keys moved
```

**Maglev hashing**, from Google's Maglev load balancer, builds a fixed-size lookup table instead of a ring. Envoy offers it alongside ring hash and describes the trade-off plainly: much faster table builds and lookups, but "it is not as stable as ring hash when upstream hosts change", with simulations showing "approximately double the keys will move" when hosts are removed ([Envoy load balancers](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers)).

## Or don't hash to servers at all

Redis Cluster takes a different route. Keys hash to one of **16,384 slots**, with `HASH_SLOT = CRC16(key) mod 16384`, and a separate table says which node serves which slot ([Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)). Adding a node means moving some slots to it, explicitly, one at a time.

The slot count never changes, so neither does the key-to-slot mapping. Only the slot-to-node table changes, and only on purpose. Redis also lets you force related keys into one slot with **hash tags**: only the part between the first `{` and the following `}` is hashed, so `{user1000}.following` and `{user1000}.followers` always land together, which is what makes multi-key operations possible in a cluster.

When moving a key means copying data, explicit moves like this are easier to reason about than a ring.

## Production concerns

- **Pin the hash function.** Every client must compute the same hash, including clients in other languages. Go's `hash/maphash` is the wrong tool here: its docs say each seed "is local to a single process and cannot be serialized or otherwise recreated in a different process". Pick a specified function and write it down, the way the Redis spec names its exact CRC16 variant.
- **Hash a stable identity, not an address.** If a server's ring position comes from its IP and it restarts with a new IP, it lands somewhere else and its keys move. Envoy lets you set a `hash_key` per endpoint for exactly this, for example the stable name of a pod in a Kubernetes StatefulSet.
- **Make every client agree on membership.** Two clients with different server lists route the same key to different servers. Push one membership list from one source, and swap the ring atomically.
- **Moved keys still have to move.** Consistent hashing tells you *which* keys changed owner, not how to get their data there. For a cache, a moved key is a miss, and 20% misses is much better than 80%. For a database, it's a migration you have to run.
- **Spreading keys isn't spreading load.** One hot key still lands on one server. If load per key is uneven, look at **consistent hashing with bounded loads** ([Mirrokni, Thorup and Zadimoghaddam](https://arxiv.org/abs/1608.01350)), which caps each server's load and forwards overflow to the next server. Envoy implements it as `hash_balance_factor`, where a value of 150 means no host gets more than 1.5 times the average load.
- **Watch the distribution.** Export how many keys or requests each server gets. Envoy publishes `min_hashes_per_host` and `max_hashes_per_host` gauges for its ring for the same reason.

## Checklist

- [ ] No `hash(key) % len(nodes)` anywhere servers can be added or removed
- [ ] Each server has enough virtual nodes that its share is close to average; check it, don't assume
- [ ] Weights are expressed as proportional virtual node counts
- [ ] The hash function is fixed, unseeded and documented for every client language
- [ ] Ring positions come from stable server names, not IPs
- [ ] All clients share one membership list, and ring changes are swapped in atomically
- [ ] Replicas go to distinct physical servers
- [ ] Per-server key or request counts are on a dashboard
- [ ] For stateful data, there's a plan for actually moving the keys that change owner

The modulo operator is fine for a number of buckets that never changes. Servers aren't that. Consistent hashing turns "add a server" from a cache-wide flush into a move of exactly the keys that server takes on.

---

**Further reading**

- [Consistent Hashing and Random Trees](https://doi.org/10.1145/258533.258660), Karger et al., STOC 1997
- [Using Name-Based Mappings to Increase Hit Rates](https://www.microsoft.com/en-us/research/?p=362984), Thaler and Ravishankar, 1998 (rendezvous hashing)
- [A Fast, Minimal Memory, Consistent Hash Algorithm](https://arxiv.org/abs/1406.2294), Lamping and Veach, 2014 (jump hash)
- [Consistent Hashing with Bounded Loads](https://arxiv.org/abs/1608.01350), Mirrokni, Thorup and Zadimoghaddam
- [Maglev: A Fast and Reliable Software Network Load Balancer](https://research.google/pubs/pub44824/), NSDI 2016
- [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/): hash slots and hash tags
- [Envoy: supported load balancers](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers) and the [RingHash configuration](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/load_balancing_policies/ring_hash/v3/ring_hash.proto)
- [nginx: the `hash` directive](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#hash), including `consistent` (ketama)
- [groupcache `consistenthash`](https://github.com/golang/groupcache/blob/master/consistenthash/consistenthash.go)
- [Go: `hash/maphash`](https://pkg.go.dev/hash/maphash)
