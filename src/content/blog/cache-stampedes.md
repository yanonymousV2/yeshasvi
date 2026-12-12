---
title: "Cache stampedes: what happens when a hot key expires"
description: "When a popular cache entry expires, every request that arrives before it's rebuilt goes to the database at once. Here's how request coalescing, stale-while-revalidate, probabilistic early expiration, TTL jitter and a Redis lock each prevent that, with tested Go code."
pubDate: 2026-11-29
tags: [caching, go, redis, reliability, performance, concurrency]
draft: false
---

A product page is served from a cache. The query behind it takes 50 ms, the cached copy lives for 60 seconds, and the page gets a thousand requests a second. The database sees one query a minute for it and is mostly idle.

Then the entry expires. The next request misses, goes to the database, and starts rebuilding it. That takes 50 ms, and during those 50 ms another 50 requests arrive. They all miss too, because the value isn't back yet, so they all query the database. If the database slows down under the extra load, the rebuild takes longer, the window gets wider, and more requests fall into it. A cache that was absorbing 99.9% of the traffic is suddenly passing all of it through.

This is a **cache stampede**, sometimes called a thundering herd or dog-piling. Here's the textbook read-through cache, hit by 1,000 concurrent requests for a key that isn't cached, next to the version built in this post:

```text
naive cache:     1000 concurrent misses -> 1000 loads
singleflight:    1000 concurrent misses -> 1 loads
```

## Why it happens

The naive cache does the obvious thing:

```go
func (c *NaiveCache) Get(ctx context.Context, key string) ([]byte, error) {
	c.mu.Lock()
	v, ok := c.data[key]
	c.mu.Unlock()
	if ok {
		return v, nil
	}
	v, err := c.load(ctx, key) // every concurrent miss runs this
	if err != nil {
		return nil, err
	}
	c.mu.Lock()
	c.data[key] = v
	c.mu.Unlock()
	return v, nil
}
```

Nothing in it is wrong for a single request. The problem is that a miss lasts as long as the load, and every request arriving in that time starts its own. Roughly, duplicate loads equal request rate times load time, so the keys that hurt most are the popular, slow-to-build ones: exactly the ones worth caching.

There's a quieter version too. Keys written at the same moment, say after a deploy restarted every instance with an empty cache, get the same TTL and expire together. One key is fine; a few thousand expiring in the same second is not.

## Five fixes for different parts of the problem

| Technique | What it prevents |
|---|---|
| Request coalescing | Duplicate loads of one key inside one process |
| A shared lock | Duplicate loads of one key across instances |
| Stale-while-revalidate | Requests waiting at all while a value is rebuilt |
| Probabilistic early expiration | The key ever being missing while it's popular |
| TTL jitter | Many keys expiring at the same moment |

They combine well. The cache below uses the first, third, fourth and fifth together, and the Redis section adds the second.

## Coalescing: one load per key

The core fix is to let the first request do the load and make every other request for the same key wait for that result instead of starting its own. Go has this ready-made in [`golang.org/x/sync/singleflight`](https://pkg.go.dev/golang.org/x/sync/singleflight). Its `Do` method, in the package's words, executes a function "making sure that only one execution is in-flight for a given key at a time. If a duplicate comes in, the duplicate caller waits for the original to complete and receives the same results."

The cache stores, per key, the value and two deadlines:

```go
type entry struct {
	value      []byte
	freshUntil time.Time     // serve without question until here
	staleUntil time.Time     // after freshUntil, serve stale and refresh in the background
	delta      time.Duration // how long the last load took
}
```

And `Get` decides what to do based on where the current time falls:

```go
func (c *Cache) Get(ctx context.Context, key string) ([]byte, error) {
	now := c.opt.Now()
	c.mu.RLock()
	e, ok := c.entries[key]
	c.mu.RUnlock()

	switch {
	case ok && now.Before(e.freshUntil):
		if c.expireEarly(e, now) {
			c.refreshInBackground(ctx, key)
		}
		return e.value, nil
	case ok && now.Before(e.staleUntil):
		c.refreshInBackground(ctx, key) // stale-while-revalidate
		return e.value, nil
	}

	// A miss, or too stale to serve: wait for the value, but share one load.
	ch := c.group.DoChan(key, func() (any, error) { return c.fill(ctx, key) })
	select {
	case res := <-ch:
		if res.Err != nil {
			return nil, res.Err
		}
		return res.Val.([]byte), nil
	case <-ctx.Done():
		return nil, ctx.Err() // this caller gives up; the load carries on for the others
	}
}
```

It uses `DoChan` rather than `Do`. `Do` blocks until the load finishes; `DoChan` returns a channel, so each waiting request can also watch its own context and give up at its deadline without affecting anyone else.

## Don't let one caller cancel everyone's load

That raises a subtle problem. The natural context for the load is that of whichever request started it. But if that request is cancelled, because its client disconnected or its deadline was short, the load is cancelled with it, and every other waiter gets an error it didn't cause. So detach the load from the caller's cancellation and give it a deadline of its own:

```go
// fill runs the loader once and stores the result.
func (c *Cache) fill(ctx context.Context, key string) ([]byte, error) {
	// Keep the caller's values (trace IDs and so on) but not its cancellation:
	// other callers are waiting on this load too.
	ctx, cancel := context.WithTimeout(context.WithoutCancel(ctx), c.opt.LoadTimeout)
	defer cancel()

	start := c.opt.Now()
	v, err := c.load(ctx, key)
	if err != nil {
		return nil, err // not cached: the next request tries again
	}
	end := c.opt.Now()
	ttl := c.jitteredTTL()

	c.mu.Lock()
	c.entries[key] = entry{
		value:      v,
		freshUntil: end.Add(ttl),
		staleUntil: end.Add(ttl + c.opt.Stale),
		delta:      end.Sub(start),
	}
	c.mu.Unlock()
	return v, nil
}
```

[`context.WithoutCancel`](https://pkg.go.dev/context#WithoutCancel), added in Go 1.21, "returns a derived context that points to the parent context and is not canceled when parent is canceled." Values such as trace IDs still come through. `LoadTimeout` then bounds the load, so a hung database call can't hold the key forever.

In the tests, a caller that gives up after 10 ms gets `context.DeadlineExceeded`, while a second caller still gets the value from the same, uncancelled load.

Errors are deliberately not stored: everyone waiting gets the error, and the next request tries again. That retry is still coalesced, so a failing database sees one attempt at a time per key, not one per request.

## Serve stale while refreshing

Coalescing stops the duplicate loads, but every request that arrives during a load still waits for it. For many values, a copy a few seconds old is much better than making a thousand requests wait.

HTTP caches have a name for this. [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861) defines the `stale-while-revalidate` `Cache-Control` extension: it "indicates that caches MAY serve the response in which it appears after it becomes stale, up to the indicated number of seconds", and that the cache "SHOULD attempt to revalidate it while still serving stale responses (i.e., without blocking)". Its example is `Cache-Control: max-age=600, stale-while-revalidate=30`: fresh for 600 seconds, then usable for up to 30 more while a refresh happens. RFC 5861 is an Informational RFC from the Independent Submission stream, not a Standards Track document, but the same idea works just as well inside an application cache.

That's what `staleUntil` is for. Between `freshUntil` and `staleUntil`, `Get` returns the old value immediately and starts a refresh:

```go
// refreshInBackground starts a load unless one is already running for key.
// DoChan's channel is buffered, so nobody has to read from it.
func (c *Cache) refreshInBackground(ctx context.Context, key string) {
	c.group.DoChan(key, func() (any, error) { return c.fill(ctx, key) })
}
```

The refresh goes through the same singleflight group, so a burst of stale reads triggers one load. The test holds that refresh open and sends 100 reads; all return the old value at once, and the loader runs exactly twice. This is also where `WithoutCancel` earns its place: the request that triggers a background refresh returns immediately, and its context is cancelled long before the refresh finishes.

If the refresh fails, the stale value keeps being served until `staleUntil`, much like RFC 5861's other extension, `stale-if-error`. After that, requests wait for a fresh load again. So `TTL + Stale` is the oldest data you'll ever serve, which is why RFC 5861 advises setting `max-age` plus `stale-while-revalidate` to the longest total lifetime you can tolerate.

## Refresh before it expires

Stale-while-revalidate needs a request to arrive *after* the value goes stale. A different approach refreshes the value *before* it expires, so a popular key is never missing at all.

The naive version, "refresh when under 10% of the TTL remains", has every request in that window try, which is the stampede again, just earlier. **Probabilistic early expiration**, described by Vattani, Chierichetti and Lowenstein in [Optimal Probabilistic Cache Stampede Prevention](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf) (VLDB 2015), avoids that without any locking. Each read independently decides whether to refresh early, with a probability that's tiny long before expiry and rises sharply just before it. The algorithm, called XFetch, recomputes the value when:

```text
now - delta * beta * log(rand()) >= expiry
```

where `rand()` is uniform in (0, 1], `delta` is how long the last recompute took, and `beta` scales how eager it is (1 is the usual default; larger values refresh earlier). Since `log(rand())` is never positive, the left side is "now plus a random gap". In Go:

```go
// expireEarly is the XFetch test: recompute early with a probability that
// rises as expiry approaches, and rises sooner for values that are slow to load.
func (c *Cache) expireEarly(e entry, now time.Time) bool {
	if c.opt.Beta == 0 {
		return false
	}
	gap := time.Duration(float64(e.delta) * c.opt.Beta * -math.Log(c.opt.Rand()))
	return !now.Add(gap).Before(e.freshUntil)
}
```

Because the gap is exponentially distributed, the chance that a single read refreshes when `t` remains is `e^(-t / (delta × beta))`. For a value that takes one second to build, simulated over 100,000 reads at each point:

```text
10s before expiry: 0.006% of reads trigger a refresh
 5s before expiry: 0.647% of reads trigger a refresh
 3s before expiry: 5.067% of reads trigger a refresh
 2s before expiry: 13.531% of reads trigger a refresh
 1s before expiry: 36.652% of reads trigger a refresh
```

A key read a thousand times a second will almost certainly be refreshed a few seconds early by one request. A key read once a minute will usually just expire, which is fine: it was never going to stampede. And because the gap scales with `delta`, slow values start refreshing earlier than fast ones.

In this cache the early refresh goes through singleflight, so even if several reads win the draw at once, one load runs. Without coalescing, XFetch can still let a few reads recompute at the same time; it makes that unlikely rather than impossible.

## Spread the expiry times

The last in-process fix is the simplest. Instead of giving every key exactly the same TTL, randomise it a little:

```go
// jitteredTTL spreads expiry times so keys written together don't expire together.
func (c *Cache) jitteredTTL() time.Duration {
	f := 1 + c.opt.Jitter*(2*c.opt.Rand()-1)
	return time.Duration(float64(c.opt.TTL) * f)
}
```

With a 100-second TTL and 10% jitter, 1,000 keys written at the same instant expire anywhere in a 20-second window instead of in the same second:

```text
1000 keys written at once expire between 1m30s and 1m50s
```

It does nothing for a single hot key, but it removes synchronized expiry after a cold start or bulk load.

## More than one instance

Singleflight works inside one process. Behind a load balancer with 20 instances, a hot key can still be loaded 20 times at once, and if the cache itself is shared (Redis or Memcached), all 20 see the same miss at the same moment.

For that you need coordination through the shared store. Redis's documentation describes a simple lock built on [`SET`](https://redis.io/docs/latest/commands/set/): `SET resource_name my_random_value NX PX 30000` sets the key only if it doesn't already exist (`NX`), with an expiry of 30,000 milliseconds (`PX`). The value should be unique per lock request, so the lock is released with a check rather than a plain `DEL`; otherwise a client whose lock already expired could delete a lock that now belongs to someone else. Redis 8.4 added `DELEX key IFEQ value` for that; on earlier versions the [Redis docs](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) give a short Lua script, which is what this code uses:

```go
// unlockScript deletes the lock only if we still hold it.
var unlockScript = redis.NewScript(`
if redis.call("GET", KEYS[1]) == ARGV[1] then
  return redis.call("DEL", KEYS[1])
end
return 0
`)

// tryLock runs SET lock:<key> <token> NX PX <ttl>. The token is random, so
// we can never release a lock that expired and was taken by someone else.
func tryLock(ctx context.Context, rdb *redis.Client, key string, ttl time.Duration) (unlock func(), ok bool, err error) {
	b := make([]byte, 16)
	rand.Read(b)
	token := hex.EncodeToString(b)

	lockKey := "lock:" + key
	ok, err = rdb.SetNX(ctx, lockKey, token, ttl).Result()
	if err != nil || !ok {
		return nil, false, err
	}
	return func() {
		unlockScript.Run(context.WithoutCancel(ctx), rdb, []string{lockKey}, token)
	}, true, nil
}
```

The winner loads the value and writes it to Redis. Everyone else polls the cache briefly until it appears or their own deadline passes:

```go
// GetShared reads key from Redis. On a miss, one caller across all instances
// loads the value; the rest wait for it to appear, until their context ends.
func GetShared(ctx context.Context, rdb *redis.Client, key string, ttl, lockTTL time.Duration, load Loader) ([]byte, error) {
	for {
		v, err := rdb.Get(ctx, key).Bytes()
		if err == nil {
			return v, nil
		}
		if !errors.Is(err, redis.Nil) {
			return nil, err
		}

		unlock, ok, err := tryLock(ctx, rdb, key, lockTTL)
		if err != nil {
			return nil, err
		}
		if ok {
			defer unlock()
			// The previous holder may have filled the key just before we got the lock.
			if v, err := rdb.Get(ctx, key).Bytes(); err == nil {
				return v, nil
			}
			v, err := load(ctx, key)
			if err != nil {
				return nil, err
			}
			if err := rdb.Set(ctx, key, v, ttl).Err(); err != nil {
				return nil, err
			}
			return v, nil
		}

		select { // someone else is loading: look again shortly
		case <-time.After(25 * time.Millisecond):
		case <-ctx.Done():
			return nil, ctx.Err()
		}
	}
}
```

The test runs four separate clients, standing in for four instances, each sending 250 concurrent requests against a real Redis 7 server:

```text
4 instances x 250 concurrent misses -> 1 loads, 0 failures
```

Two details matter. First, the second `GET` after taking the lock: between a request's miss and its `SET NX`, the previous winner may have written the value and released the lock, and without the check the request would load it all over again. Second, `lockTTL` has to be comfortably longer than a load. If the lock expires mid-load, a second instance starts its own load.

That's acceptable here. Redis's documentation is explicit that a single-instance lock can fail, for example if the primary fails over before the lock key is replicated, and calls it viable "in applications where a race condition from time to time is acceptable." A stampede lock is an efficiency lock: if it fails, two instances do the same work, which still beats two thousand. Don't reuse it where two holders at once would corrupt data.

Polling costs a few Redis `GET`s per waiting request, which is cheap next to a database query each. Where a stale copy exists, serving it beats polling: store a soft expiry inside the value, give the Redis key a longer real TTL, and let only the lock winner refresh.

## Production concerns

- **Measure the herd.** Export cache hits, misses and loads per key. `singleflight`'s `Do` and `DoChan` report whether a result was shared, which shows how often coalescing is saving you a load.
- **Cache "not found" too.** A request for a row that doesn't exist misses every time. If those requests are frequent, store a short-lived "missing" marker, or they stampede the database forever.
- **Keep the loader from panicking.** With `DoChan`, a panic in the loader can't be recovered: the singleflight source deliberately re-panics in a new goroutine so the waiting channels don't block forever, and that takes the whole process down. Recover inside the loader and return an error.
- **Bound memory.** The map in this post never evicts anything. In production, use a cache with a size limit and eviction, and keep the stampede logic in front of it.
- **Choose the stale window from the business.** A product description can be minutes old; a stock level maybe not at all, in which case coalescing alone is the right fix.
- **Expect cold starts.** A restart or cache flush makes every key a miss at once. Coalescing and jitter limit the damage; rolling deploys limit it further.

## Checklist

- [ ] Concurrent misses for one key share one load (singleflight or equivalent)
- [ ] Waiting requests can give up on their own deadline without cancelling the load
- [ ] The load is detached from the caller's cancellation and has its own timeout
- [ ] Popular keys are served stale while one refresh runs, within a documented maximum age
- [ ] Hot, slow keys are refreshed early (XFetch) so they don't expire under load
- [ ] TTLs are jittered so bulk writes don't expire together
- [ ] Across instances, one lock holder per key loads; the lock TTL is longer than a load
- [ ] Missing rows are negatively cached, and loader panics become errors
- [ ] Hit, miss and load counts are on a dashboard

A cache that works on average can still fail at the exact moment a hot key expires. Make sure the miss path is as carefully designed as the hit path.

---

**Further reading**

- [`golang.org/x/sync/singleflight`](https://pkg.go.dev/golang.org/x/sync/singleflight) ([source](https://github.com/golang/sync/blob/master/singleflight/singleflight.go))
- [Go `context.WithoutCancel`](https://pkg.go.dev/context#WithoutCancel)
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861)
- [Optimal Probabilistic Cache Stampede Prevention](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf), Vattani, Chierichetti and Lowenstein, PVLDB 8(8), 2015
- [Redis `SET`](https://redis.io/docs/latest/commands/set/)
- [Redis: Distributed locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
