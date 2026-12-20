---
title: "Graceful shutdown on Kubernetes: SIGTERM, preStop and the endpoints race"
description: "When a Pod is deleted, Kubernetes stops sending it traffic and tells it to stop at the same time, and neither waits for the other. Here's the termination sequence, why a correct Go shutdown still drops requests, and the preStop and grace-period settings that close the gap."
pubDate: 2026-12-20
tags: [kubernetes, go, graceful-shutdown, reliability, deployments]
draft: true
---

When Kubernetes deletes a Pod, two things need to happen. The Pod has to stop receiving traffic, and the process inside it has to stop. Which one happens first?

Neither. They start at the same moment, in different components on different machines, and nothing makes one wait for the other. The Pod termination docs say it plainly: "At the same time as the kubelet is starting graceful shutdown of the Pod, the control plane evaluates whether to remove that shutting-down Pod from EndpointSlice objects" ([Termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)).

That one sentence explains most of the failed requests people see during rolling updates, and why a perfectly written shutdown handler doesn't make them go away on its own.

## What happens when a Pod is deleted

Here's the sequence for a Pod deleted with the default settings, taken from the termination docs:

1. The API server records a deletion time and a grace period on the Pod. The default `terminationGracePeriodSeconds` is 30 seconds. `kubectl` now shows the Pod as `Terminating`.
2. **On the Pod's node**, the kubelet sees this and starts shutting the Pod down. If a container has a `preStop` hook, the kubelet runs it first. Then the container runtime sends `SIGTERM` to process 1 in each container. (Many runtimes send the image's `STOPSIGNAL` instead, if it defines one.)
3. **In the control plane, at the same time**, the EndpointSlice controller marks the Pod's endpoint as terminating. It isn't removed from the slice straight away, but its `ready` condition becomes `false`.
4. Every consumer of EndpointSlices has to notice that change and act on it: kube-proxy on every node rewrites its rules, and ingress controllers and cloud load balancers update their backend lists. Until each one has, it can still send new connections to the Pod.
5. When the grace period runs out, anything still running gets `SIGKILL`, and the Pod object is removed from the API server.

Steps 2 and 3 race. Step 4 takes however long it takes: the docs don't promise a bound for it, because it depends on your cluster, your proxies and whatever load balancers sit in front of them.

<figure>
<svg viewBox="0 0 720 330" role="img" aria-label="Timeline after a Pod is deleted. Top row: traffic keeps arriving until the endpoint change has reached every proxy. Middle row: without a preStop hook, SIGTERM arrives at once, the app stops listening, and requests that are still routed to it are refused. Bottom row: with a preStop sleep, the app keeps serving until traffic has stopped, then gets SIGTERM, drains and exits, well inside the grace period.">
  <line x1="170" y1="20" x2="170" y2="290" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 5"/>
  <text x="170" y="14" font-size="12" text-anchor="middle">Pod deleted (t = 0)</text>

  <text x="10" y="64" font-size="13">traffic</text>
  <rect x="170" y="48" width="230" height="26" rx="5" fill="var(--accent)" opacity=".25"/>
  <rect x="170" y="48" width="230" height="26" rx="5" fill="none" stroke="var(--accent)" stroke-width="2"/>
  <text x="285" y="66" font-size="12" text-anchor="middle">still routed to the Pod</text>
  <line x1="400" y1="61" x2="690" y2="61" stroke="currentColor" stroke-width="1.5" opacity=".4"/>
  <text x="545" y="52" font-size="12" text-anchor="middle">every proxy has caught up</text>
  <text x="545" y="88" font-size="12" text-anchor="middle" opacity=".7">no new connections</text>

  <text x="10" y="144" font-size="13">no preStop</text>
  <circle cx="170" cy="140" r="5" fill="currentColor"/>
  <text x="178" y="120" font-size="12">SIGTERM</text>
  <rect x="172" y="127" width="228" height="26" rx="5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-dasharray="6 4"/>
  <text x="286" y="145" font-size="12" text-anchor="middle">connection refused</text>
  <text x="286" y="172" font-size="12" text-anchor="middle" opacity=".7">listener already closed</text>

  <text x="10" y="224" font-size="13">preStop sleep</text>
  <rect x="170" y="207" width="260" height="26" rx="5" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="300" y="225" font-size="12" text-anchor="middle">sleep, still serving</text>
  <circle cx="430" cy="220" r="5" fill="currentColor"/>
  <text x="438" y="200" font-size="12">SIGTERM</text>
  <rect x="432" y="207" width="90" height="26" rx="5" fill="none" stroke="var(--accent)" stroke-width="2"/>
  <text x="477" y="225" font-size="12" text-anchor="middle">drain</text>
  <text x="540" y="225" font-size="12">exit 0</text>

  <line x1="170" y1="270" x2="690" y2="270" stroke="currentColor" stroke-width="1.5"/>
  <line x1="170" y1="263" x2="170" y2="277" stroke="currentColor" stroke-width="1.5"/>
  <line x1="690" y1="263" x2="690" y2="277" stroke="currentColor" stroke-width="1.5"/>
  <text x="430" y="296" font-size="12" text-anchor="middle">terminationGracePeriodSeconds (preStop counts against it)</text>
  <text x="690" y="318" font-size="12" text-anchor="end">SIGKILL</text>
</svg>
<figcaption>The kubelet and the endpoint update start together. A preStop sleep moves SIGTERM past the moment traffic stops arriving.</figcaption>
</figure>

## The race, reproduced

Without a cluster, you can still reproduce the timeline on one machine with the real server binary and real signals. A small Go harness starts the server, sends it a request every 10 ms (each one takes 200 ms to serve), and "deletes" the Pod half a second in. Requests keep arriving for one more second after that, standing in for the time the endpoint change takes to spread. The harness sends `SIGTERM` either at the moment of deletion or two seconds later, the way a preStop sleep would. The core of it:

```go
	// Open loop: a new request every 10ms (100 per second), whatever happens
	// to the earlier ones. POST, because Go's client silently retries an
	// interrupted GET on a reused connection, which would hide the failures.
	client := &http.Client{Timeout: 5 * time.Second}
	var wg sync.WaitGroup
	deleted := time.Now().Add(500 * time.Millisecond)
	stopSending := deleted.Add(*routed)
	sent := make(chan struct{})
	go func() {
		defer close(sent)
		for t := time.Tick(10 * time.Millisecond); time.Now().Before(stopSending); <-t {
			wg.Add(1)
			go func() {
				defer wg.Done()
				resp, err := client.Post("http://"+addr+"/work?ms=200", "text/plain", nil)
				if err != nil {
					record("error: " + kind(err))
					return
				}
				io.Copy(io.Discard, resp.Body)
				resp.Body.Close()
				record(resp.Status)
			}()
		}
	}()

	time.Sleep(time.Until(deleted.Add(*sigterm)))
	cmd.Process.Signal(syscall.SIGTERM)
```

(The comment about retries is from the `net/http` docs: the `Transport` retries a request after a network error only on a connection that was already used successfully, and only for idempotent requests such as `GET`. That's helpful in real clients, but it would make failures harder to count here.)

Three runs, 150 requests each:

```text
$ ./sim -naive
    30  200 OK
    20  error: EOF (connection closed mid-request)
    99  error: connection refused
     1  error: connection reset
server exit: signal: terminated
$ ./sim 
    51  200 OK
    99  error: connection refused
server exit: exit status 0
$ ./sim -sigterm=2s
   150  200 OK
server exit: exit status 0
```

| Run | What the server does | Cut mid-request | Refused | OK |
|---|---|---|---|---|
| `-naive` | No signal handling at all | 20 (+1 reset) | 99 | 30 |
| default | Graceful `Shutdown` on SIGTERM | 0 | 99 | 51 |
| `-sigterm=2s` | Graceful `Shutdown`, SIGTERM after a 2 s "preStop" | 0 | 0 | 150 |

The first run is a Go program that never asked for signals. The `os/signal` docs say a `SIGTERM` "causes the program to exit", so it dies with 20 requests in flight, and every request after that finds nothing listening.

The second run is the one that surprises people. The server shuts down correctly. Every request it had accepted completed. But it stopped listening the moment `SIGTERM` arrived, while traffic was still being routed to it, so 99 requests were refused anyway. Graceful shutdown in the app is necessary, but it can't fix a problem that comes from timing outside the app.

The third run changes nothing in the server. It only moves `SIGTERM` to after traffic has stopped arriving.

These numbers come from a single-process simulation, not a cluster. How long "still routed" lasts in a real cluster depends on its size, its proxies and its load balancers, so measure your own rather than borrowing these.

## The Go side: drain, don't die

Here's the shutdown logic the server uses. It's small on purpose:

```go
// Serve runs srv on ln until ctx is cancelled, then shuts it down gracefully:
// stop accepting new connections, let in-flight requests finish, and give up
// after timeout.
func Serve(ctx context.Context, srv *http.Server, ln net.Listener, timeout time.Duration) error {
	errc := make(chan error, 1)
	go func() { errc <- srv.Serve(ln) }()

	select {
	case err := <-errc:
		return err // Serve failed on its own; nothing to drain
	case <-ctx.Done():
	}

	// ctx is already cancelled, so the shutdown needs a fresh deadline of its own.
	sctx, cancel := context.WithTimeout(context.Background(), timeout)
	defer cancel()
	if err := srv.Shutdown(sctx); err != nil {
		srv.Close() // out of time: cut whatever is left
		return fmt.Errorf("graceful shutdown: %w", err)
	}
	if err := <-errc; !errors.Is(err, http.ErrServerClosed) {
		return err
	}
	return nil
}
```

And `main` wires it to the signal:

```go
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, os.Interrupt)
	defer stop()
	if err := drain.Serve(ctx, srv, ln, 20*time.Second); err != nil {
		log.Fatal(err)
	}
	log.Print("drained, exiting")
```

A few details from the `net/http` docs matter here:

- `Shutdown` "works by first closing all open listeners, then closing all idle connections, and then waiting indefinitely for connections to return to idle". *Indefinitely* is why it needs a context with a deadline, and why that deadline must fit inside the grace period.
- As soon as `Shutdown` is called, `Serve` returns `ErrServerClosed`. The docs warn: "Make sure the program doesn't exit and waits instead for Shutdown to return." Returning from `main` when `Serve` returns is the most common way to get this wrong.
- `Shutdown` doesn't close or wait for hijacked connections such as WebSockets. Use `RegisterOnShutdown` to tell them to wrap up.
- While shutting down, the server turns off keep-alives. A response sent during the drain carries `Connection: close`, so a client holding a keep-alive connection to this Pod has to open a new connection for its next request, and that one goes wherever the proxies now send it.

`signal.NotifyContext` also changes what a *second* signal does: until you call `stop`, further signals just cancel the same context instead of killing the process.

The tests run with `go test -race` and check the three behaviours that matter: a request in flight when shutdown starts still gets its full response (with `Connection: close`), new connections are refused once `Serve` returns, and a request that outlives the budget makes `Serve` return `context.DeadlineExceeded` on time instead of hanging:

```go
func TestShutdownGivesUpAfterTimeout(t *testing.T) {
	url, shutdown, done := start(t, 2*time.Second, 200*time.Millisecond)
	go http.Get(url) // a request that outlives the shutdown budget
	time.Sleep(100 * time.Millisecond)

	began := time.Now()
	shutdown()
	err := <-done
	if !errors.Is(err, context.DeadlineExceeded) {
		t.Fatalf("Serve returned %v, want DeadlineExceeded", err)
	}
	if took := time.Since(began); took > time.Second {
		t.Fatalf("shutdown took %v, should stop at the 200ms budget", took)
	}
}
```

## The Kubernetes side: wait, then stop

The fix for the race is to keep serving for a while after deletion, and only then begin the shutdown. You could do that in the app (sleep after `SIGTERM`, then call `Shutdown`), but a `preStop` hook keeps the delay out of your code and makes it visible in the manifest.

Kubernetes has a built-in `sleep` action for lifecycle hooks. It was alpha in 1.29, beta and on by default from 1.30, and is stable from 1.34 (feature gate `PodLifecycleSleepAction`). Unlike an `exec` hook that runs `sleep` inside the container, the `sleep` action is run by the kubelet, so it works with images that have no shell or `sleep` binary, such as `FROM scratch` and distroless images.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      # Total budget: preStop sleep (10s) + the app's own drain (up to 20s),
      # with room to spare before SIGKILL.
      terminationGracePeriodSeconds: 45
      containers:
        - name: web
          image: registry.example.com/web:1.4.2
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 5
          lifecycle:
            preStop:
              # Keep serving while the endpoint removal reaches every proxy.
              # Runs in the kubelet, so the image needs no `sleep` binary.
              sleep:
                seconds: 10
```

This manifest validates against the Kubernetes 1.34 schema with `kubeconform -strict`. On clusters older than 1.30, where the sleep action isn't on by default, an `exec` hook running `sleep` does the same job if the image has one.

### The grace period is one budget

The grace period countdown starts *before* the preStop hook runs. The lifecycle hooks docs give the example of a 60-second grace period, a hook that takes 55 seconds and a container that needs 10 more to stop: it gets killed, because 55 + 10 is more than 60. If the hook is still running when the period ends, the kubelet grants a one-off 2-second extension, and that's all.

So add it up:

| Phase | Set by | In this example |
|---|---|---|
| preStop sleep | `lifecycle.preStop.sleep.seconds` | 10 s |
| Drain in-flight requests | your `Shutdown` timeout | up to 20 s |
| Close pools, flush logs | your code after `Shutdown` | a few seconds |
| **Must fit in** | `terminationGracePeriodSeconds` | **45 s** |

How long should the sleep be? Long enough for the endpoint change to reach everything that routes to your Pods. Inside the cluster that's kube-proxy on every node (or whatever replaces it in your network plugin). In front of it, it may be an ingress controller or a cloud load balancer with its own deregistration delay. There's no universal number; pick one, then measure errors during a rollout and adjust.

### What about the readiness probe?

A common recipe is to make the readiness endpoint fail on `SIGTERM` so the Pod is "taken out of rotation". For a Pod that's being deleted, Kubernetes already does that. The EndpointSlice docs say the `terminating` condition is set "when the Pod is first deleted", and terminating endpoints always have `ready: false`, "so load balancers will not use it for regular traffic". Failing the probe doesn't make that happen any faster.

There's one case where it can hurt. A terminating endpoint still reports its real readiness as `serving`, and the docs note that proxies "may route traffic to endpoints that are both `serving` and `terminating` if all available endpoints are `terminating`". Failing readiness during shutdown removes that last fallback.

Keep the readiness probe for what it's good at: telling Kubernetes when a new Pod is ready to start taking traffic, and when a running one is temporarily overloaded.

## A checklist

- [ ] Kubernetes signals process 1 in the container. Make sure that's your app, or something that forwards signals to it; a shell wrapper may not.
- [ ] The app handles `SIGTERM` and calls `Shutdown` with a deadline, and `main` waits for `Shutdown` to return.
- [ ] Long-lived connections (WebSockets, streams) get told to close via `RegisterOnShutdown` or your own signal.
- [ ] A `preStop` sleep covers the time it takes the endpoint change to reach every proxy and load balancer.
- [ ] preStop + drain + cleanup fits inside `terminationGracePeriodSeconds`, with room to spare.
- [ ] Readiness isn't failed on purpose during shutdown.
- [ ] A rollout under steady load produces zero errors. That's the only test that covers the whole path.

## Further reading

- [Termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/): the full termination sequence, stop signals and forced deletion.
- [Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/): preStop, the hook handler types and how the grace period covers them.
- [PodLifecycleSleepAction feature gate](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/): the sleep action's alpha, beta and stable versions.
- [EndpointSlices: conditions](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions): `ready`, `serving` and `terminating`.
- [Explore Termination Behavior for Pods And Their Endpoints](https://kubernetes.io/docs/tutorials/services/pods-and-endpoint-termination-flow/): the official tutorial on draining.
- [Pod Lifecycle: container probes](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#container-probes): what readiness probes do.
- Go [`net/http.Server.Shutdown`](https://pkg.go.dev/net/http#Server.Shutdown), [`RegisterOnShutdown`](https://pkg.go.dev/net/http#Server.RegisterOnShutdown) and [`Transport`](https://pkg.go.dev/net/http#Transport) (retry rules).
- Go [`os/signal`](https://pkg.go.dev/os/signal): default signal behaviour and `NotifyContext`.
