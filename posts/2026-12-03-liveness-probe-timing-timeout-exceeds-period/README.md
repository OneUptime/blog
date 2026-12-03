# How to Measure Liveness Probe Timing When timeoutSeconds Exceeds periodSeconds

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Kubelet, Liveness Probe, Prometheus, Troubleshooting

Description: Verify kubelet worker ticker timing when timeoutSeconds exceeds periodSeconds, understand why probe duration histograms miss timeouts, and measure real restart latency.

You configure a liveness probe with `periodSeconds: 3`, `timeoutSeconds: 10`, and `failureThreshold: 3`. Kubernetes accepts the manifest without an error or admission warning. When the application stalls under load, the restart timeline stops matching your mental math:

- When every probe times out, kubelet triggers the container kill after **30 seconds**, not `3 * 3s = 9s` and not `3 * (3s + 10s) = 39s`.
- When one probe times out and the next two fail fast with HTTP 500, `kubectl describe pod` can show three `Unhealthy` failures inside roughly **2 seconds**, even though `periodSeconds` is `3`.
- When the health endpoint is slow (say, 4 seconds) yet still returns HTTP 200, kubelet hits `/healthz` back-to-back with **zero idle pause** between requests.
- Worse, querying kubelet's `prober_probe_duration_seconds` histogram during a timeout incident shows **zero failed-probe samples**, making the health check look fast right before the container dies.

Every behavior above comes directly from how the kubelet probe worker drives Go's `time.NewTicker`, combined with how kubelet records probe metrics and events. Everything below is verified against the **Kubernetes `v1.37.3`** source (built with Go `1.26.11`), and the ticker and HTTP prober loop were reproduced locally on Go `1.25.3` against a loopback HTTP server. Cluster-only pieces (CRI `ExecSync` cleanup and container termination) are cited directly from the pinned `v1.37.3` kubelet source.

## Why Kubernetes accepts `timeoutSeconds > periodSeconds`

Kubernetes API validation does not enforce `timeoutSeconds < periodSeconds`. In [`validateProbe` (`pkg/apis/core/validation/validation.go`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/core/validation/validation.go#L3399-L3416), the API server only checks that `initialDelaySeconds`, `timeoutSeconds`, `periodSeconds`, `successThreshold`, and `failureThreshold` are non-negative.

Defaulting happens in [`SetDefaults_Probe` (`pkg/apis/core/v1/defaults.go`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/core/v1/defaults.go#L275-L288): `periodSeconds` defaults to `10`, `timeoutSeconds` to `1`, `failureThreshold` to `3`, and `successThreshold` to `1`. That means a manifest that sets only `timeoutSeconds: 15` and omits `periodSeconds` silently produces `timeoutSeconds (15) > periodSeconds (10)`.

## How kubelet `worker.run()` actually schedules probes

In [`pkg/kubelet/prober/prober_manager.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober_manager.go#L230-L241), kubelet spawns **one goroutine** per `(podUID, containerName, probeType)`. That goroutine runs [`worker.run()` in `pkg/kubelet/prober/worker.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L158-L202):

```go
probeTickerPeriod := time.Duration(w.spec.PeriodSeconds) * time.Second
// ...optional startup jitter if kubelet started less than probeTickerPeriod ago...
probeTicker := time.NewTicker(probeTickerPeriod)

probeLoop:
for w.doProbe(ctx) {
    // Wait for next probe tick.
    select {
    case <-w.stopCh:
        break probeLoop
    case <-probeTicker.C:
        // continue
    case <-w.manualTriggerCh:
        probeTicker.Reset(probeTickerPeriod)
        // continue
    }
}
```

Three consequences fall straight out of those twenty lines and Go's `time.Ticker` runtime (`runtime/time.go`):

1. **Probes never overlap.** `w.doProbe(ctx)` executes synchronously inside the `for` condition. Kubelet never queues or runs a second liveness probe for the same container while the first is still blocking.
2. **Missed ticks are dropped, except one overdue tick that fires immediately.** While `doProbe()` blocks past one or more `periodSeconds` boundaries, Go's ticker drops the intermediate ticks rather than piling up a backlog. When `doProbe()` finally returns and enters `select`, `probeTicker.C` is already overdue (`t.when <= now`), so Go delivers one tick **immediately (0 ms gap)** and advances the next firing time to the next grid boundary: `next = t.when + period * (1 + delay / period)`.
3. **Slow-then-fast responses create catch-up bursts.** Because the overdue tick starts the next probe immediately and keeps the ticker aligned to its original `periodSeconds` grid, a probe that finishes fast right after a slow probe only waits for the **remainder** of the current grid interval (strictly less than `periodSeconds`), not a full `periodSeconds`.

```mermaid
flowchart TD
    S["Start worker goroutine"] --> T["Create time.NewTicker(periodSeconds)"]
    T --> P["Run doProbe() synchronously (blocks up to timeoutSeconds)"]
    P --> R{"Probe outcome"}
    R -->|"Success"| M1["Inc prober_probe_total(successful) and observe prober_probe_duration_seconds"]
    R -->|"Failure"| M2["Inc prober_probe_total(failed) ONLY (duration NOT observed)"]
    M1 --> C["Update consecutive resultRun"]
    M2 --> C
    C --> F{"Liveness failure reached failureThreshold?"}
    F -->|"Yes"| K["Set resultsManager Failure, set onHold=true, kubelet kills container"]
    F -->|"No"| W{"Did doProbe() run past next tick?"}
    W -->|"No (finished early)"| W1["Wait remaining time until next periodSeconds grid tick"]
    W -->|"Yes (overdue tick ready)"| W2["Consume overdue tick immediately (0 ms gap), advance next tick to next periodSeconds multiple"]
    W1 --> P
    W2 --> P
    K --> H["Wait on ticker until new containerID appears"]
```

### Extra multipliers that affect real restart time

A few more code paths in `v1.37.3` shift real-world timing beyond the basic ticker math:

- **Container termination happens after the final failure.** Once `resultRun` reaches `failureThreshold`, `worker.go` pushes `results.Failure` to `livenessManager.Updates()` and sets `w.onHold = true` ([lines 379-391](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L379-L391)) so kubelet stops probing the dying container. Kubelet's sync loop ([`kubelet.go#L2809-L2812`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go#L2809-L2812)) then terminates the container, honoring probe-level or Pod-level `terminationGracePeriodSeconds` (default 30s).
- **HTTP, TCP, gRPC, and Exec timeouts do not trigger internal retries.** [`runProbeWithRetries`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober.go#L139-L150) retries up to `maxProbeRetries = 3` times only when `runProbe` returns a non-nil `error`. Normal timeouts in [`pkg/probe/http/http.go#L123-L126`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/http/http.go#L123-L126), [`pkg/probe/tcp/tcp.go#L54-L57`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/tcp/tcp.go#L54-L57), [`pkg/probe/grpc/grpc.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/grpc/grpc.go#L88-L116) (dial timeout at lines 88-90 and RPC timeout at lines 114-116), and [`pkg/probe/exec/exec.go#L72-L74`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/exec/exec.go#L72-L74) are converted into `(probe.Failure, message, nil)`, so they execute once per `doProbe()`. Runtime errors (such as a broken body read after HTTP headers or a CRI transport error on exec) do retry up to 3 times and are then discarded by [`worker.go#L350-L353`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L350-L353).
- **Exec probes carry a CRI cleanup margin.** In [`staging/src/k8s.io/cri-client/pkg/remote_runtime.go#L702-L705`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/cri-client/pkg/remote_runtime.go#L702-L705), `ExecSync` sends `timeoutSeconds` to the container runtime but sets its own gRPC context deadline to `r.timeout + timeout` (kubelet's `runtimeRequestTimeout` default is 2 minutes). If the runtime struggles to reap a stuck exec child process, a single exec probe can block far longer than `timeoutSeconds`.
- **`initialDelaySeconds` is checked on ticker boundaries.** During the delay window, [`worker.go#L331`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L331) returns immediately on each tick until `int32(time.Since(startedAt).Seconds()) >= initialDelaySeconds`, so the first live check can land up to one `periodSeconds` past `initialDelaySeconds`.

## Four timing regimes compared

Let `P = periodSeconds`, `T = timeoutSeconds`, `F = failureThreshold`, and `L = actual probe latency`.

| Scenario | Config relation | Gap between probes | Detection time (start of probe #1 to kill trigger) | What surprises operators |
|---|---|---|---|---|
| Baseline timeouts | `T < P` | `P - T` | `(F - 1) * P + T` | Shorter than `F * P` by `P - T` |
| Consecutive timeouts | `T >= P` | `0s` (overdue tick) | `F * T` | Much longer than `F * P`, yet shorter than `F * (P + T)` |
| 1 timeout + fast HTTP 500s (`F = 3`) | `T > P` (not a multiple of `P`) | `0s`, then `< P` to next `P` grid boundary | `ceil(T / P) * P + L` (approx.) | All 3 failures finish inside `< P` seconds in Pod events |
| Slow healthy endpoint (`P < L < T`) | `T > P` | `0s` while slow | No restart | 100% continuous back-to-back probing at `1 / L` req/s |

The sequence diagram below contrasts consecutive timeouts (`P = 2s, T = 5s, F = 3`) against a timeout followed by two fast HTTP 500 responses (`P = 3s, T = 5s, F = 3`):

```mermaid
sequenceDiagram
    participant T as Ticker Grid
    participant W as Kubelet Worker
    participant A as App /healthz

    Note over T,A: Scenario 1 - Consecutive timeouts (P=2s, T=5s, F=3)
    W->>A: Probe 1 starts at t=0.0s
    T-->>W: Ticks at t=2.0s and 4.0s (dropped, one overdue tick retained)
    A--xW: Client timeout at t=5.0s (failure 1 of 3)
    W->>A: Probe 2 starts immediately at t=5.0s (0 ms gap)
    A--xW: Client timeout at t=10.0s (failure 2 of 3)
    W->>A: Probe 3 starts immediately at t=10.0s (0 ms gap)
    A--xW: Client timeout at t=15.0s (failure 3 of 3)
    Note over W: Triggers container kill at t=15.0s (F * T = 15s)

    Note over T,A: Scenario 2 - One 5s timeout followed by fast HTTP 500s (P=3s, T=5s, F=3)
    W->>A: Probe 1 starts at t=0.0s
    T-->>W: Tick at t=3.0s (probe still blocking, tick becomes overdue)
    A--xW: Client timeout at t=5.0s (failure 1 of 3)
    Note over W: Consumes overdue tick at t=5.0s (0 ms wait), next grid tick = 6.0s
    W->>A: Probe 2 starts immediately at t=5.0s
    A-->>W: HTTP 500 in 50 ms at t=5.05s (failure 2 of 3)
    T->>W: Grid tick arrives at t=6.0s (only 0.95s gap)
    W->>A: Probe 3 starts at t=6.0s
    A-->>W: HTTP 500 in 50 ms at t=6.05s (failure 3 of 3)
    Note over W: Triggers container kill at t=6.05s (3 failures within 1.05s)
```

## Reproduce kubelet probe timing locally in Go

You can verify all four regimes locally without a cluster by running the exact `worker.go` ticker loop and `pkg/probe/http/http.go` transport settings (`DisableKeepAlives: true`, `http.Client{Timeout: timeout}`) against a loopback HTTP server on an ephemeral port (`127.0.0.1:0`).

Save this as `probe_harness.go` and run `go run probe_harness.go`:

```go
package main

import (
	"context"
	"fmt"
	"io"
	"net"
	"net/http"
	"sync/atomic"
	"time"
)

type probeSpec struct {
	periodSeconds    int
	timeoutSeconds   int
	failureThreshold int
}

type step struct {
	delay  time.Duration
	status int
}

func runScenario(name string, spec probeSpec, steps []step) {
	fmt.Printf("\n=== %s ===\n", name)
	fmt.Printf("Config: periodSeconds=%d, timeoutSeconds=%d, failureThreshold=%d\n",
		spec.periodSeconds, spec.timeoutSeconds, spec.failureThreshold)

	var reqNum, inFlight, maxInFlight atomic.Int32
	mux := http.NewServeMux()
	mux.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) {
		cur := inFlight.Add(1)
		for prev := maxInFlight.Load(); cur > prev && !maxInFlight.CompareAndSwap(prev, cur); prev = maxInFlight.Load() {
		}
		defer inFlight.Add(-1)

		idx := int(reqNum.Add(1)) - 1
		if idx >= len(steps) {
			idx = len(steps) - 1
		}
		select {
		case <-time.After(steps[idx].delay):
			w.WriteHeader(steps[idx].status)
			_, _ = w.Write([]byte("done"))
		case <-r.Context().Done():
		}
	})

	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	srv := &http.Server{Handler: mux}
	go func() { _ = srv.Serve(ln) }()
	defer func() { _ = srv.Shutdown(context.Background()) }()

	transport := &http.Transport{
		DisableKeepAlives:  true,
		Proxy:              http.ProxyURL(nil),
		DisableCompression: true,
	}

	epoch := time.Now()
	ticker := time.NewTicker(time.Duration(spec.periodSeconds) * time.Second)
	defer ticker.Stop()

	timeout := time.Duration(spec.timeoutSeconds) * time.Second
	var resultRun, count int
	var lastResult string
	var lastEnd time.Duration

	doProbe := func() bool {
		count++
		pStart := time.Since(epoch)
		gap := time.Duration(0)
		if count > 1 {
			gap = pStart - lastEnd
		}

		client := &http.Client{Timeout: timeout, Transport: transport}
		req, _ := http.NewRequest(http.MethodGet, "http://"+ln.Addr().String()+"/healthz", nil)
		res, err := client.Do(req)

		outcome, detail := "Failure", "timeout/error"
		if err == nil {
			_, _ = io.ReadAll(io.LimitReader(res.Body, 10*1024))
			_ = res.Body.Close()
			detail = fmt.Sprintf("HTTP %d", res.StatusCode)
			if res.StatusCode >= 200 && res.StatusCode < 400 {
				outcome = "Success"
			}
		}

		pEnd := time.Since(epoch)
		lastEnd = pEnd
		if lastResult == outcome {
			resultRun++
		} else {
			lastResult = outcome
			resultRun = 1
		}

		fmt.Printf("  probe #%d | start=%6.3fs | end=%6.3fs | dur=%6.3fs | gap=%6.3fs | %-7s (%s) | run=%d\n",
			count, pStart.Seconds(), pEnd.Seconds(), (pEnd - pStart).Seconds(), gap.Seconds(), outcome, detail, resultRun)

		if outcome == "Failure" && resultRun >= spec.failureThreshold {
			fmt.Printf("  --> LIVENESS FAILED at t=%6.3fs | max_concurrent_probes=%d\n",
				pEnd.Seconds(), maxInFlight.Load())
			return false
		}
		return count < 6
	}

	for doProbe() {
		<-ticker.C
	}
}

func main() {
	runScenario("1. Consecutive timeouts (timeoutSeconds > periodSeconds)",
		probeSpec{periodSeconds: 2, timeoutSeconds: 5, failureThreshold: 3},
		[]step{{delay: 10 * time.Second, status: 200}})

	runScenario("2. Timeout followed by fast HTTP 500s",
		probeSpec{periodSeconds: 3, timeoutSeconds: 5, failureThreshold: 3},
		[]step{
			{delay: 10 * time.Second, status: 200},
			{delay: 50 * time.Millisecond, status: 500},
			{delay: 50 * time.Millisecond, status: 500},
		})

	runScenario("3. Slow healthy probes (3.2s > period 2s), then recovery",
		probeSpec{periodSeconds: 2, timeoutSeconds: 5, failureThreshold: 3},
		[]step{
			{delay: 3200 * time.Millisecond, status: 200},
			{delay: 3200 * time.Millisecond, status: 200},
			{delay: 3200 * time.Millisecond, status: 200},
			{delay: 100 * time.Millisecond, status: 200},
			{delay: 100 * time.Millisecond, status: 200},
			{delay: 100 * time.Millisecond, status: 200},
		})

	runScenario("4. Baseline (timeoutSeconds < periodSeconds)",
		probeSpec{periodSeconds: 5, timeoutSeconds: 2, failureThreshold: 3},
		[]step{{delay: 10 * time.Second, status: 200}})
}
```

Running this locally with `go1.25.3` produces:

```text
=== 1. Consecutive timeouts (timeoutSeconds > periodSeconds) ===
Config: periodSeconds=2, timeoutSeconds=5, failureThreshold=3
  probe #1 | start= 0.000s | end= 5.001s | dur= 5.001s | gap= 0.000s | Failure (timeout/error) | run=1
  probe #2 | start= 5.002s | end=10.002s | dur= 5.001s | gap= 0.000s | Failure (timeout/error) | run=2
  probe #3 | start=10.002s | end=15.018s | dur= 5.016s | gap= 0.000s | Failure (timeout/error) | run=3
  --> LIVENESS FAILED at t=15.018s | max_concurrent_probes=1

=== 2. Timeout followed by fast HTTP 500s ===
Config: periodSeconds=3, timeoutSeconds=5, failureThreshold=3
  probe #1 | start= 0.000s | end= 5.010s | dur= 5.010s | gap= 0.000s | Failure (timeout/error) | run=1
  probe #2 | start= 5.010s | end= 5.069s | dur= 0.059s | gap= 0.000s | Failure (HTTP 500) | run=2
  probe #3 | start= 6.005s | end= 6.064s | dur= 0.059s | gap= 0.936s | Failure (HTTP 500) | run=3
  --> LIVENESS FAILED at t= 6.064s | max_concurrent_probes=1

=== 3. Slow healthy probes (3.2s > period 2s), then recovery ===
Config: periodSeconds=2, timeoutSeconds=5, failureThreshold=3
  probe #1 | start= 0.000s | end= 3.215s | dur= 3.215s | gap= 0.000s | Success (HTTP 200) | run=1
  probe #2 | start= 3.215s | end= 6.420s | dur= 3.205s | gap= 0.000s | Success (HTTP 200) | run=2
  probe #3 | start= 6.420s | end= 9.622s | dur= 3.202s | gap= 0.000s | Success (HTTP 200) | run=3
  probe #4 | start= 9.622s | end= 9.724s | dur= 0.102s | gap= 0.000s | Success (HTTP 200) | run=4
  probe #5 | start=10.005s | end=10.108s | dur= 0.102s | gap= 0.281s | Success (HTTP 200) | run=5
  probe #6 | start=12.002s | end=12.115s | dur= 0.113s | gap= 1.894s | Success (HTTP 200) | run=6

=== 4. Baseline (timeoutSeconds < periodSeconds) ===
Config: periodSeconds=5, timeoutSeconds=2, failureThreshold=3
  probe #1 | start= 0.000s | end= 2.004s | dur= 2.004s | gap= 0.000s | Failure (timeout/error) | run=1
  probe #2 | start= 5.001s | end= 7.015s | dur= 2.014s | gap= 2.997s | Failure (timeout/error) | run=2
  probe #3 | start=10.001s | end=12.001s | dur= 2.000s | gap= 2.986s | Failure (timeout/error) | run=3
  --> LIVENESS FAILED at t=12.001s | max_concurrent_probes=1
```

Look closely at Scenario 2 and Scenario 3:

- In Scenario 2, all three failures complete between `5.010s` and `6.064s` (`1.05s` total span) even though `periodSeconds` is `3`.
- In Scenario 3, probes #1 through #4 run back-to-back with `0.000s` gap (probe #3 crossed the `8.0s` grid mark and finished at `9.622s`, so probe #4 fired immediately). Once latency dropped to `100 ms`, probe #5 waited only `0.281s` to snap back onto the `10.0s` grid tick, and probe #6 settled into the normal `1.894s` idle gap before the `12.0s` tick.
- Across all four runs, `max_concurrent_probes` stayed `1`. (Small millisecond overruns such as `5.016s` reflect normal OS timer and scheduling jitter, which occurs on Kubernetes nodes as well.)

## How to measure actual probe timing in Kubernetes

No single Kubernetes signal shows probe start time, timeout duration, inter-probe gap, and restart time all at once. Combine four signals and know what each one hides:

```mermaid
flowchart LR
    K["Kubelet Probe Worker"] --> M["/metrics/probes (Prometheus)"]
    K --> E["Kubernetes Events (Unhealthy, Killing)"]
    K --> L["Kubelet journald logs (klog V1-V4)"]
    K --> A["Container /healthz handler"]
    M --> MNote["Rates and slow-success latency ONLY (misses Failure duration)"]
    E --> ENote["Completion timestamps ONLY (firstTimestamp misses probe #1 duration)"]
    L --> LNote["Start at V4, Failure at V1 (requires node log access)"]
    A --> ANote["Exact start, end, gap, and client-cancel timeout detection"]
```

| Signal | Shows probe start? | Shows timeout duration? | Main blind spot |
|---|---|---|---|
| Kubelet `/metrics/probes` (`prober_probe_duration_seconds`) | No | **No** (omits `Failure`) | Only records `Success` and `Unknown`; classic buckets cap at `10s` |
| Kubelet `/metrics/probes` (`prober_probe_total`) | No | Indirectly (via `1 / rate`) | Rate also drops while container is restarting or in `initialDelaySeconds` |
| Kubernetes Events (`Unhealthy` / `Killing`) | No | Indirectly | Aggregated by identical message; `lastTimestamp - firstTimestamp` is `(F - 1)` intervals |
| App `/healthz` logs or OTel spans | **Yes** | **Yes** (via context cancel) | HTTP/gRPC only (not `exec` or `tcpSocket`); missed if container is fully deadlocked |
| Kubelet logs (`journalctl -u kubelet`) | At `--v=4` | Yes (at `--v=4`) | Requires node access; `--v=4` is noisy on dense nodes |

### 1. Audit pods where `timeoutSeconds >= periodSeconds`

Even `timeoutSeconds == periodSeconds` triggers overdue back-to-back ticks whenever a probe times out, because the timeout finishes at `periodSeconds + epsilon`. Run this audit query across your cluster (it applies Kubernetes defaults `periodSeconds: 10`, `timeoutSeconds: 1`, and `failureThreshold: 3` so omitted fields are not missed):

```bash
kubectl get pods -A -o json | jq -r '
  .items[] as $pod |
  ($pod.spec.containers + ($pod.spec.initContainers // []))[] as $c |
  $c.livenessProbe // empty |
  ((.periodSeconds // 10) as $p | (.timeoutSeconds // 1) as $t | (.failureThreshold // 3) as $f |
  select($t >= $p) |
  [$pod.metadata.namespace, $pod.metadata.name, $c.name, "period=\($p)s", "timeout=\($t)s", "threshold=\($f)", "all_timeout_kill=\($t * $f)s"] | @tsv)
'
```

Example output verified locally against sample Pod JSON:

```text
prod	api-0	api	period=3s	timeout=10s	threshold=3	all_timeout_kill=30s
prod	worker-0	worker	period=10s	timeout=15s	threshold=3	all_timeout_kill=45s
```

Notice `worker-0` had no explicit `periodSeconds`, so Kubernetes defaulted it to `10s` while `timeoutSeconds: 15` overrode the timeout.

### 2. Query `/metrics/probes` and work around the histogram blind spot

Kubelet registers `prober_probe_total` (`BETA`) and `prober_probe_duration_seconds` (`ALPHA`) on its dedicated `/metrics/probes` endpoint ([`pkg/kubelet/server/server.go#L559-L568`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/server/server.go#L559-L568)). You can inspect a single node directly through the API server proxy:

```bash
kubectl get --raw "/api/v1/nodes/<node-name>/proxy/metrics/probes" | grep '^prober_probe_'
```

Before writing alerts, check [`pkg/kubelet/prober/worker.go#L355-L364`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L355-L364):

```go
switch result {
case results.Success:
    ProberResults.With(w.proberResultsSuccessfulMetricLabels).Inc()
    ProberDuration.With(w.proberDurationSuccessfulMetricLabels).Observe(time.Since(startTime).Seconds())
case results.Failure:
    ProberResults.With(w.proberResultsFailedMetricLabels).Inc()
default:
    ProberResults.With(w.proberResultsUnknownMetricLabels).Inc()
    ProberDuration.With(w.proberDurationUnknownMetricLabels).Observe(time.Since(startTime).Seconds())
}
```

Two traps live in those lines:

1. **`results.Failure` never observes `prober_probe_duration_seconds`.** Timed-out liveness probes are completely invisible in the duration histogram.
2. **`prober_probe_duration_seconds` uses Prometheus default classic buckets** (`[0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]` seconds, from [`histogram.go#L271`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/vendor/github.com/prometheus/client_golang/prometheus/histogram.go#L271)). Any slow *succeeding* probe above `10s` lands in `le="+Inf"`, making `histogram_quantile()` saturate at `10` unless native histograms are enabled.

Use two complementary PromQL queries instead:

First, compute **mean duration of succeeding probes** from `_sum / _count` (which remains accurate above 10s) to catch slow-but-healthy endpoints creeping past `periodSeconds`:

```promql
sum by (namespace, pod, container) (
  rate(prober_probe_duration_seconds_sum{
    namespace="prod", pod="api-0", container="api", probe_type="Liveness"
  }[2m])
)
/
sum by (namespace, pod, container) (
  rate(prober_probe_duration_seconds_count{
    namespace="prod", pod="api-0", container="api", probe_type="Liveness"
  }[2m])
)
```

Second, compute the **effective seconds per completed probe** across both successes and failures from `prober_probe_total`. During a non-restarting window, a healthy probe with `L < P` completes roughly once every `periodSeconds` (`1 / rate ≈ P`). When probes block for `D > P` (whether slow successes or timeouts), completions drop to `1 / D`, so `1 / rate` rises above `periodSeconds`:

```promql
1 / sum by (namespace, pod, container, pod_uid) (
  rate(prober_probe_total{
    namespace="prod", pod="api-0", container="api", probe_type="Liveness"
  }[2m])
)
```

Pair that with `increase(prober_probe_total{probe_type="Liveness", result="failed"}[2m])` and container restart counts so you do not confuse `w.onHold` restart pauses with slow probes. If probe completion times climb alongside CPU throttling, follow [How to Correlate Liveness Probe Timeouts with Container CPU Throttling](https://oneuptime.com/blog/post/2026-12-01-how-to-correlate-liveness-probe-timeouts-with-container-cpu-throttling/view) to separate CFS quota starvation from application stalls.

### 3. Instrument `/healthz` to capture start time, gap, and kubelet disconnects

Because kubelet sends `User-Agent: kube-probe/<major>.<minor>` ([Kubernetes Probes Concept Docs](https://kubernetes.io/docs/concepts/workloads/pods/probes/#http-probes)) and opens a fresh TCP connection per check (`DisableKeepAlives: true`), your `/healthz` handler can record exact arrival timestamps, inter-probe gaps, and client-side timeout aborts (`r.Context().Done()`):

```go
var (
	probeMu      sync.Mutex
	lastProbeEnd time.Time
	probeSeq     atomic.Int64
)

func healthzHandler(w http.ResponseWriter, r *http.Request) {
	start := time.Now()
	seq := probeSeq.Add(1)

	probeMu.Lock()
	var gapMs int64
	if !lastProbeEnd.IsZero() {
		gapMs = start.Sub(lastProbeEnd).Milliseconds()
	}
	probeMu.Unlock()

	// runHealthCheck respects ctx.Done() and returns (499, true) if kubelet aborts on timeout.
	status, canceled := runHealthCheck(r.Context())
	if !canceled {
		w.WriteHeader(status)
		_, _ = w.Write([]byte(http.StatusText(status) + "\n"))
	}

	end := time.Now()
	probeMu.Lock()
	lastProbeEnd = end
	probeMu.Unlock()

	_ = json.NewEncoder(os.Stdout).Encode(map[string]any{
		"seq":               seq,
		"user_agent":        r.UserAgent(),
		"duration_ms":       end.Sub(start).Milliseconds(),
		"gap_since_prev_ms": gapMs,
		"status":            status,
		"client_canceled":   canceled,
	})
}
```

Running this handler locally behind the same `periodSeconds: 3, timeoutSeconds: 5, failureThreshold: 3` worker loop (1 hung probe followed by two 40 ms HTTP 500s) logged:

```text
{"client_canceled":true,"duration_ms":5000,"gap_since_prev_ms":0,"seq":1,"status":499,"user_agent":"kube-probe/1.37"}
{"client_canceled":false,"duration_ms":41,"gap_since_prev_ms":7,"seq":2,"status":500,"user_agent":"kube-probe/1.37"}
{"client_canceled":false,"duration_ms":49,"gap_since_prev_ms":955,"seq":3,"status":500,"user_agent":"kube-probe/1.37"}
```

The `gap_since_prev_ms: 7` right after `client_canceled: true` confirms the immediate overdue tick, and `gap_since_prev_ms: 955` confirms the snap to the 6-second grid boundary (`5000 + 7 + 41 + 955 = 6003 ms`).

### 4. Reconstruct the full restart timeline from Events and Pod status

Pull events sorted by timestamp alongside the container's termination and restart timestamps:

```bash
kubectl get events -n prod \
  --field-selector involvedObject.name=api-0 \
  --sort-by='.lastTimestamp' \
  -o custom-columns=FIRST:.firstTimestamp,LAST:.lastTimestamp,COUNT:.count,REASON:.reason,MESSAGE:.message

kubectl get pod -n prod api-0 -o json | jq '.status.containerStatuses[] | {
  name,
  restartCount,
  lastStarted: .lastState.terminated.startedAt,
  lastFinished: .lastState.terminated.finishedAt,
  currentStarted: .state.running.startedAt
}'
```

When reading `Unhealthy` events, remember that kubelet emits each event **after** `doProbe()` finishes ([`pkg/kubelet/prober/prober.go#L124`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober.go#L124)), and `EventRecorder` aggregates identical failure messages:

- For three consecutive 10s timeouts (`count: 3`), `firstTimestamp` is the **end** of probe #1 (`t = 10s`) and `lastTimestamp` is the **end** of probe #3 (`t = 30s`). Subtracting `lastTimestamp - firstTimestamp` gives **20s (`(F - 1) * timeoutSeconds`)**, missing probe #1's 10s wait. Add one `timeoutSeconds` to get the real detection window (`30s`).
- Subtract `lastFinished - Killing timestamp` to measure graceful shutdown time (bounded by `terminationGracePeriodSeconds`), separate from probe detection time.
- If you have node access and need kubelet-side timestamps for `exec` or `tcpSocket` probes, `prober.go` logs `"Probe failed"` at `klog` verbosity `V(1)` ([line 123](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober.go#L123)), `"Probe succeeded"` at `V(3)` ([line 114](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober.go#L114)), and probe start messages (`"HTTP-Probe"`, `"Exec-Probe runProbe"`, `"TCP-Probe"`, `"GRPC-Probe"`) at `V(4)` ([lines 157-204](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober.go#L157-L204)).

## How to fix the probe configuration and verify

Use your measured p99 `/healthz` latency to size `timeoutSeconds`, then give `periodSeconds` clean headroom above `timeoutSeconds` so overdue ticks never happen during normal failures:

```mermaid
flowchart TD
    Q1["Measure p99 /healthz latency under peak load"] --> Q2{"Is p99 latency above 2s?"}
    Q2 -->|"Yes, during startup only"| S1["Move slow init checks to startupProbe"]
    Q2 -->|"Yes, steady state"| S2["Remove remote DB/RPC calls from livenessProbe, keep them in readinessProbe"]
    Q2 -->|"No"| S3["Set timeoutSeconds to 2x to 3x p99 latency (min 2s)"]
    S1 --> S3
    S2 --> S3
    S3 --> S4["Set periodSeconds above timeoutSeconds (at least timeoutSeconds + 2s)"]
    S4 --> S5["Set failureThreshold from target restart budget: (F - 1) * P + T + terminationGracePeriodSeconds"]
```

For example, if your `/healthz` p99 is `800 ms` and you want container kills triggered within ~25 seconds of a deadlock:

```yaml
# Before: timeoutSeconds (10) > periodSeconds (3)
# All-timeout kill = 30s; mixed 1 timeout + 2 fast 500s kills in ~12s with back-to-back bursts.
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 3
  timeoutSeconds: 10
  failureThreshold: 3
```

```yaml
# After: periodSeconds (10) > timeoutSeconds (3)
# Predictable 7s idle buffer between timeouts; all-timeout kill = (3 - 1) * 10 + 3 = 23s.
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3
  terminationGracePeriodSeconds: 15
```

After rolling out the change, verify three things:

1. Re-run the `jq` audit query and confirm zero containers report `timeoutSeconds >= periodSeconds`.
2. Confirm `1 / sum by (namespace, pod, container, pod_uid) (rate(prober_probe_total{probe_type="Liveness"}[2m]))` tracks your configured `periodSeconds` (around `10s`) rather than drifting upward under load.
3. Check your `/healthz` structured logs and verify `gap_since_prev_ms` sits near `(periodSeconds - duration)` instead of dropping to `0 ms`.

If you collect Kubernetes telemetry into [OneUptime](https://oneuptime.com/docs), you can scrape kubelet's `/metrics/probes` endpoint with the OpenTelemetry Collector `prometheus` receiver (or forward from Prometheus via `remote_write`) alongside your application's `/healthz` logs and traces. Alerting when effective probe spacing (`1 / sum by (namespace, pod, container, pod_uid) (rate(prober_probe_total{probe_type="Liveness"}[2m]))`) exceeds `periodSeconds` catches slow health endpoints before they cascade into back-to-back timeouts and restart loops.
