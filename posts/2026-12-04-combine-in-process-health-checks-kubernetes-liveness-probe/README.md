# Combine Multiple In-Process Health Checks into One Kubernetes Liveness Probe

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Liveness Probe, Health Check, Reliability, Observability

Description: Aggregate lock-free worker heartbeats, event-loop lag, and bounded active checks into one fast Kubernetes /livez endpoint without triggering false restarts.

Your container serves HTTP traffic on port 8080, runs an in-process queue consumer draining background jobs, and executes a periodic cache-refresh loop. One morning, the queue consumer deadlocks on an internal lock or exits silently after an unhandled error, while the HTTP server keeps returning `200 OK` on `/healthz`. Kubernetes treats the container as healthy for hours while the backlog piles up.

Your first instinct is to add a second `livenessProbe` to the container spec, or to combine an `httpGet` probe with an `exec` probe inside the same `livenessProbe` block. Kubernetes rejects both manifests at admission time.

The common quick fixes you find online often make production worse:

- Chaining several commands inside `exec: ["/bin/sh", "-c", "curl ... && nc ... && pgrep ..."]` spawns multiple processes on every probe tick, shares a single sequential timeout budget, and risks container-runtime cleanup hangs.
- Stuffing PostgreSQL, Redis, and downstream API pings into `/livez` turns a brief upstream outage into a cluster-wide `CrashLoopBackOff` storm.

This guide shows how Kubernetes actually enforces its single-probe model in `v1.37.3`, how to design a lock-free, timeout-bounded in-process `/livez` aggregator, and when to reach for heartbeat files or native sidecars instead. The Node.js, Python, shell, and YAML examples below were verified locally on Node.js `v26.13.1` and Python `3.12.3`; kubelet and API server behavior is cited directly from the pinned Kubernetes `v1.37.3` source.

## Why Kubernetes allows only one `livenessProbe` per container

Kubernetes models a container as one restart unit. Kubelet cannot restart half of a container, so the Pod API asks for a single binary decision per container: keep it running, or kill and restart it.

Four source-level rules in Kubernetes `v1.37.3` shape how you must combine multiple in-process checks:

1. **One `Probe` struct per container.** In [`staging/src/k8s.io/api/core/v1/types.go#L3251-L3256`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/api/core/v1/types.go#L3251-L3256), `Container.LivenessProbe` is a single `*Probe` pointer, not a slice. The [`Probe` struct (`types.go#L2936-L2972`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/api/core/v1/types.go#L2936-L2972) embeds one [`ProbeHandler` (`types.go#L3332-L3345`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/api/core/v1/types.go#L3332-L3345) with `exec`, `httpGet`, `tcpSocket`, and `grpc`.
2. **Exactly one handler type per probe.** [`validateHandler` (`pkg/apis/core/validation/validation.go#L3615-L3662`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/core/validation/validation.go#L3615-L3662) rejects any probe with more than one handler (`"may not specify more than 1 handler type"`) or zero handlers (`"must specify a handler type"`).
3. **`successThreshold` must be `1` for liveness and startup probes.** [`validateLivenessProbe` (`pkg/apis/core/validation/validation.go#L3360-L3371`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/core/validation/validation.go#L3360-L3371) and [`validateStartupProbe` (`#L3386-L3397`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/core/validation/validation.go#L3386-L3397) enforce `SuccessThreshold == 1`. Defaults in [`SetDefaults_Probe` (`pkg/apis/core/v1/defaults.go#L275-L288`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/core/v1/defaults.go#L275-L288) set `timeoutSeconds: 1`, `periodSeconds: 10`, `successThreshold: 1`, and `failureThreshold: 3`.
4. **Kubelet caps probe output at 10 KiB and hides HTTP failure bodies from Pod Events.** This is the detail that catches most teams off guard during an incident:
   - In [`pkg/probe/http/http.go#L33-L35`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/http/http.go#L33-L35) and [`#L128-L135`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/http/http.go#L128-L135), kubelet reads at most `maxRespBodyLength = 10 * 1 << 10` (10 KiB) and closes the connection (`DisableKeepAlives: true` at [`#L53`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/http/http.go#L53)). Returning a large diagnostic JSON dump triggers truncation and broken-pipe server logs (covered in detail in [Stop Kubernetes HTTP Probe Broken-Pipe Logs from Large Responses](https://oneuptime.com/blog/post/2026-12-01-how-to-stop-kubernetes-http-liveness-probes-from-producing-broken-pipe-logs-on-large-responses/view)).
   - More importantly, in [`DoHTTPProbe` (`pkg/probe/http/http.go#L145-L148`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/http/http.go#L145-L148), kubelet explicitly strips the HTTP response body from the user-facing failure message:

```go
klog.V(4).Infof("Probe failed for %s with request headers %v, response body: %v", url.String(), headers, body)
// Note: Until https://issue.k8s.io/99425 is addressed, this user-facing failure message must not contain the response body.
failureMsg := fmt.Sprintf("HTTP probe failed with statuscode: %d", res.StatusCode)
return probe.Failure, failureMsg, nil
```

When kubelet records the `Warning Unhealthy` Pod Event in [`pkg/kubelet/prober/prober.go#L122-L125`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober.go#L122-L125), `kubectl describe pod` only prints `Liveness probe failed: HTTP probe failed with statuscode: 503`. You will **not** see your JSON body in Pod Events unless kubelet runs at `-v=4`. By contrast, [`pkg/probe/exec/exec.go#L31-L33`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/exec/exec.go#L31-L33) and [`#L69`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/exec/exec.go#L69) return up to 10 KiB of combined stdout/stderr directly into the `Warning Unhealthy` event, but every `exec` probe spawns processes inside the container namespace and carries a CRI `ExecSync` cleanup margin (`r.timeout + timeout` in [`staging/src/k8s.io/cri-client/pkg/remote_runtime.go#L702-L705`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/cri-client/pkg/remote_runtime.go#L702-L705)).

The practical takeaway for an HTTP `/livez` aggregator is simple: keep the HTTP response compact (well under 1 KiB) for manual `curl` debugging, **and** have your `/livez` handler log the failing sub-check names to structured `stderr` and flip a per-check metric gauge before sending `503`.

For the full API contract, see the [Kubernetes Pod v1 Probe API reference](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/#Probe) and the [Configure Liveness, Readiness and Startup Probes guide](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/).

## The golden rule: only aggregate restart-recoverable in-process checks

Before writing any aggregation code, filter every candidate sub-check through one question:

**Will killing and restarting this container fix the failure?**

If the answer is yes, the sub-check belongs in `/livez`. If the answer is no, putting it in `/livez` turns a partial degradation into a self-inflicted restart loop.

| Subsystem or failure mode | Include in `/livez`? | Where it belongs instead | Why |
|---|---|---|---|
| Event loop frozen or worker thread pool deadlocked | Yes | `/livez` | Restarting the process clears the deadlock and restores request handling. |
| Background queue consumer exited or stopped heartbeating | Yes | `/livez` | The container is silently dropping background work; a restart re-establishes the consumer loop. |
| Internal scheduler or metrics/batch flusher loop wedged | Yes | `/livez` | Local loop state is wedged inside the process and recovers on a clean start. |
| Internal IPC pipe closed or local listener failed | Yes | `/livez` | In-process plumbing is broken and cannot self-heal. |
| Corrupted unrecoverable in-memory state or poisoned mutex | Yes | `/livez` | Fresh process memory is the only safe recovery path. |
| PostgreSQL, MySQL, or Redis temporarily unreachable | **No** | `/readyz` and external monitor | Restarting pods during a database failover triggers a connection thundering herd and `CrashLoopBackOff`. |
| Upstream HTTP or gRPC dependency returning 503 | **No** | `/readyz` or circuit breaker | Killing your container cannot fix another team's service. |
| Slow cold boot, model load, or cache warmup | **No** | `startupProbe` | `startupProbe` gates `livenessProbe` during boot without loosening steady-state liveness thresholds. |
| High CPU usage, GC pause burst, or growing queue depth | **No** | HPA and alerting | Restarting overloaded pods reduces cluster capacity and spreads the load spike to surviving replicas. |

If you want a deeper breakdown of separating process health from database dependencies and traffic readiness, see [How to Separate Process Health from Database Journey Checks](https://oneuptime.com/blog/post/2026-11-15-how-to-separate-process-health-from-database-journey-checks/view) and [How to Implement Health Checks That Distinguish Between Liveness and Readiness](https://oneuptime.com/blog/post/2026-02-09-health-checks-liveness-vs-readiness/view).

```mermaid
flowchart LR
    K["Kubelet Prober"]

    subgraph Container["Application Container (Single Restart Unit)"]
        L["In-Process /livez Aggregator"]
        R["In-Process /readyz Handler"]
        L -->|"O(1) read"| EL["Event Loop Delay Monitor"]
        L -->|"Lock-free monotonic read"| HB["Heartbeat Registry"]
        L -->|"Parallel check (400ms cap)"| IPC["Local IPC / Loop Check"]

        Q["Queue Consumer Loop"] -->|"beat() each poll tick"| HB
        S["Cache Refresher / Scheduler"] -->|"beat() each cycle"| HB

        L -->|"On 503: emit failing check names"| LOG["Structured stderr Logs + /metrics"]
    end

    K -->|"livenessProbe: GET /livez (port 9091)"| L
    K -->|"readinessProbe: GET /readyz (port 9091)"| R
    R -->|"Connectivity check"| DB[("PostgreSQL")]
    R -->|"Ping"| RD[("Redis")]
```

Notice the hard boundary in the diagram: `/livez` touches zero network sockets outside the container. Even if PostgreSQL and Redis go completely dark, `/readyz` removes the Pod from Service endpoints while `/livez` continues returning `200 OK` so the container stays alive and recovers immediately when dependencies return.

## Design principles for an in-process `/livez` aggregator

A naive aggregator is easy to write and easy to break under load. Five design rules keep `/livez` fast, deterministic, and immune to the deadlocks it is supposed to detect.

### 1. Push monotonic heartbeats, read lock-free in O(1)

Do not make `/livez` call into a background worker by acquiring the worker's internal mutex. If that worker deadlocks while holding the lock, `/livez` hangs until kubelet hits `timeoutSeconds`, and you lose the diagnostic signal telling you which subsystem froze.

Instead, invert the flow:

- Each background worker updates its own monotonic timestamp (`performance.now()` in Node.js, `time.monotonic()` in Python, `atomic.Int64` in Go) on every iteration.
- `/livez` reads those timestamps with zero mutexes and checks `now - lastBeat <= maxStale`.
- Never rely on wall-clock time (`Date.now()` or `time.time()`) for staleness math. An NTP clock step forward can make every healthy worker appear stale at once and kill healthy pods across a node.

### 2. Heartbeat on idle polls, not only on processed jobs

One of the most common liveness bugs in queue consumers is calling `beat("queue_consumer")` only inside `handleMessage(msg)`. When traffic drops at 3 AM and the queue goes empty for 60 seconds, Kubernetes restarts every idle replica.

Call `beat()` at the top or bottom of every poll iteration, including empty poll timeouts (for example, after `poll(1000ms)` or `BRPOP` returns nothing). Set `maxStale` conservatively above `pollTimeout + maxSingleJobTime` (or track in-flight job age explicitly if individual jobs can run for minutes).

### 3. Bound every active sub-check concurrently inside `timeoutSeconds`

Sometimes you need an active check in addition to passive heartbeats, such as verifying an internal Unix socket, checking that an internal dispatcher loop schedules a callback, or probing an in-process worker thread over a message channel.

Never run active sub-checks sequentially without per-check deadlines. If kubelet's `timeoutSeconds` is `2` and you run three sequential 1-second checks, a single hung check pushes latency past `2` seconds and kubelet aborts the HTTP request before your aggregator can log which check hung.

Run active sub-checks in parallel (`Promise.all` / `asyncio.gather`) with a per-check deadline strictly smaller than kubelet's `timeoutSeconds`. For `timeoutSeconds: 2`, a `400 ms` per-check cap guarantees your aggregator cancels the hung check, writes its structured failure log, updates metrics, and returns HTTP `503` in roughly `405 ms`, leaving more than 1.5 seconds of margin for TCP accept, scheduling jitter, and socket flush.

```mermaid
sequenceDiagram
    participant K as Kubelet (timeoutSeconds 2)
    participant A as /livez Aggregator
    participant HB as Heartbeat Registry
    participant C1 as Active Check internal_ipc (400ms)
    participant C2 as Active Check dispatcher (400ms)
    participant O as stderr Logs and /metrics

    K->>A: GET /livez at t=0ms
    A->>HB: Read monotonic worker ages (0.1ms)
    HB-->>A: queue_consumer=12ms (ok), cache_refresher=28ms (ok)
    par Run internal_ipc (400ms cap)
        A->>C1: Start check (AbortSignal / wait_for)
    and Run dispatcher (400ms cap)
        A->>C2: Start check (AbortSignal / wait_for)
    end
    C2-->>A: ok in 2ms
    Note over C1: Hung subsystem (would block 10s)
    A->>C1: Cancel at t=400ms (timeout_after_400ms)
    A->>O: Log failed check internal_ipc and set gauge to 0
    A-->>K: HTTP 503 (~228 bytes) at t=403ms (1597ms before kubelet timeout)
```

Also keep `timeoutSeconds < periodSeconds` in your Pod spec. When `timeoutSeconds` exceeds `periodSeconds`, kubelet's `time.NewTicker` loop drops intermediate ticks and fires back-to-back probes with zero idle pause; see [How to Measure Liveness Probe Timing When timeoutSeconds Exceeds periodSeconds](https://oneuptime.com/blog/post/2026-12-03-liveness-probe-timing-timeout-exceeds-period/view) and [How to Measure Liveness Recovery Time When CrashLoopBackOff Dominates](https://oneuptime.com/blog/post/2026-12-03-liveness-recovery-time-crashloopbackoff-dominates/view).

### 4. Keep `/livez` payloads tiny and log failures locally

Remember `pkg/probe/http/http.go`: kubelet stops reading at 10 KiB and omits the response body from `Warning Unhealthy` Pod Events. Return a compact JSON summary (a few hundred bytes) containing only status, duration, and each check's pass/fail status and short reason string. Never include stack traces, environment variables, or dependency inventories.

### 5. Separate the management port from user traffic

Bind `/livez`, `/readyz`, and `/metrics` on a dedicated internal port (for example `9091`) that is not exposed through your Ingress or Gateway. In multi-threaded runtimes, a dedicated management port prevents user-facing connection pools or middleware rate limiters from blocking kubelet probes. In single-threaded Node.js, running the health server on port `9091` within the same process keeps it off the public router while still sharing the event loop, so a completely frozen main loop naturally fails liveness by timing out.

## Implementation 1: Node.js in-process `/livez` aggregator

The module below uses only the Node.js standard library (`node:http` and `node:perf_hooks`), so it works cleanly alongside Express, Fastify, or plain HTTP servers. It combines:

- **Event-loop delay monitoring** via `monitorEventLoopDelay({ resolution: 20 })` with a minimum reset window (`histogramWindowMs`) so ad-hoc `curl /livez` debugging does not wipe the p99 window right before kubelet probes.
- **Lock-free monotonic worker heartbeats** via `performance.now()`.
- **Concurrent bounded active checks** via `AbortController` + `Promise.race` with `.unref()` timers so probes never leak handles or block graceful shutdown.
- **Structured `stderr` logging** on failure and a `/metrics` Prometheus endpoint exposing `app_liveness_check_ok{check="..."}`.

```javascript
// liveness-aggregator.mjs (Node.js stdlib only; tested on Node.js v26.13.1)
import http from "node:http";
import { monitorEventLoopDelay, performance } from "node:perf_hooks";

export class HeartbeatRegistry {
  constructor() {
    this.entries = new Map();
  }

  register(name, maxStaleMs) {
    this.entries.set(name, {
      lastBeatMs: performance.now(),
      maxStaleMs,
    });
  }

  beat(name) {
    const entry = this.entries.get(name);
    if (!entry) {
      throw new Error(`Unknown heartbeat worker: ${name}`);
    }
    entry.lastBeatMs = performance.now();
  }

  snapshot() {
    const now = performance.now();
    const results = {};
    for (const [name, entry] of this.entries.entries()) {
      const ageMs = Math.round(now - entry.lastBeatMs);
      const ok = ageMs <= entry.maxStaleMs;
      results[name] = ok
        ? { ok: true, ageMs }
        : {
            ok: false,
            ageMs,
            maxStaleMs: entry.maxStaleMs,
            reason: "heartbeat_stale",
          };
    }
    return results;
  }
}

export class LivenessAggregator {
  constructor({
    eventLoopMaxP99Ms = 2000,
    perCheckTimeoutMs = 400,
    histogramWindowMs = 5000,
  } = {}) {
    this.heartbeats = new HeartbeatRegistry();
    this.activeChecks = new Map();
    this.perCheckTimeoutMs = perCheckTimeoutMs;
    this.eventLoopMaxP99Ms = eventLoopMaxP99Ms;
    this.histogramWindowMs = histogramWindowMs;
    this.lastHistogramResetMs = performance.now();
    this.lastStatusByCheck = new Map();

    this.loopHistogram = monitorEventLoopDelay({ resolution: 20 });
    this.loopHistogram.enable();
  }

  registerWorker(name, maxStaleMs) {
    this.heartbeats.register(name, maxStaleMs);
  }

  beat(name) {
    this.heartbeats.beat(name);
  }

  registerActiveCheck(name, fn) {
    this.activeChecks.set(name, fn);
  }

  checkEventLoop() {
    const now = performance.now();
    const p99Ms = Math.round(this.loopHistogram.percentile(99) / 1e6);
    if (now - this.lastHistogramResetMs >= this.histogramWindowMs) {
      this.loopHistogram.reset();
      this.lastHistogramResetMs = now;
    }
    const ok = p99Ms <= this.eventLoopMaxP99Ms;
    return ok
      ? { ok: true, p99Ms }
      : {
          ok: false,
          p99Ms,
          maxP99Ms: this.eventLoopMaxP99Ms,
          reason: "event_loop_blocked",
        };
  }

  async runBoundedCheck(name, fn) {
    const started = performance.now();
    const ac = new AbortController();
    let timer;
    try {
      const timeoutPromise = new Promise((_, reject) => {
        timer = setTimeout(() => {
          ac.abort(new Error("check_timeout"));
          reject(new Error(`timeout_after_${this.perCheckTimeoutMs}ms`));
        }, this.perCheckTimeoutMs);
        timer.unref();
      });

      await Promise.race([
        Promise.resolve().then(() => fn(ac.signal)),
        timeoutPromise,
      ]);
      return [name, { ok: true, ms: Math.round(performance.now() - started) }];
    } catch (err) {
      return [
        name,
        {
          ok: false,
          ms: Math.round(performance.now() - started),
          reason: err instanceof Error ? err.message : String(err),
        },
      ];
    } finally {
      clearTimeout(timer);
    }
  }

  async evaluate() {
    const started = performance.now();
    const checks = {
      event_loop: this.checkEventLoop(),
      ...this.heartbeats.snapshot(),
    };

    const activeResults = await Promise.all(
      [...this.activeChecks.entries()].map(([name, fn]) =>
        this.runBoundedCheck(name, fn)
      )
    );
    for (const [name, result] of activeResults) {
      checks[name] = result;
    }

    const failed = [];
    for (const [name, result] of Object.entries(checks)) {
      this.lastStatusByCheck.set(name, result.ok ? 1 : 0);
      if (!result.ok) failed.push(name);
    }

    const ok = failed.length === 0;
    const payload = {
      status: ok ? "ok" : "fail",
      durationMs: Math.round(performance.now() - started),
      checks,
    };

    if (!ok) {
      // Kubelet omits HTTP failure bodies from Warning Unhealthy Pod Events
      // (pkg/probe/http/http.go), so log failing sub-checks to structured stderr.
      console.error(
        JSON.stringify({
          level: "error",
          event: "liveness_probe_failed",
          failedChecks: failed,
          durationMs: payload.durationMs,
          checks,
        })
      );
    }

    return { ok, payload };
  }

  renderPrometheusMetrics() {
    const lines = [
      "# HELP app_liveness_check_ok Whether an in-process liveness sub-check passed (1) or failed (0).",
      "# TYPE app_liveness_check_ok gauge",
    ];
    for (const [name, value] of this.lastStatusByCheck.entries()) {
      const escaped = name
        .replace(/\\/g, "\\\\")
        .replace(/"/g, '\\"')
        .replace(/\n/g, "\\n");
      lines.push(`app_liveness_check_ok{check="${escaped}"} ${value}`);
    }
    return lines.join("\n") + "\n";
  }

  close() {
    this.loopHistogram.disable();
  }
}

export function createHealthServer(aggregator, readinessCheck) {
  return http.createServer(async (req, res) => {
    const pathname = (req.url || "/").split("?")[0];
    try {
      if (req.method === "GET" && pathname === "/livez") {
        const { ok, payload } = await aggregator.evaluate();
        const body = JSON.stringify(payload);
        res.writeHead(ok ? 200 : 503, {
          "Content-Type": "application/json",
          "Content-Length": Buffer.byteLength(body),
          "Cache-Control": "no-store",
        });
        res.end(body);
        return;
      }

      if (req.method === "GET" && pathname === "/readyz") {
        let ready = false;
        try {
          ready = Boolean(await readinessCheck());
        } catch {
          ready = false;
        }
        const body = JSON.stringify({ status: ready ? "ready" : "not_ready" });
        res.writeHead(ready ? 200 : 503, {
          "Content-Type": "application/json",
          "Content-Length": Buffer.byteLength(body),
          "Cache-Control": "no-store",
        });
        res.end(body);
        return;
      }

      if (req.method === "GET" && pathname === "/metrics") {
        const body = aggregator.renderPrometheusMetrics();
        res.writeHead(200, {
          "Content-Type": "text/plain; version=0.0.4; charset=utf-8",
          "Content-Length": Buffer.byteLength(body),
        });
        res.end(body);
        return;
      }

      res.writeHead(404).end();
    } catch (err) {
      console.error(
        JSON.stringify({
          level: "error",
          event: "health_server_error",
          path: pathname,
          reason: err instanceof Error ? err.message : String(err),
        })
      );
      if (!res.headersSent) {
        res.writeHead(500).end();
      } else {
        res.destroy();
      }
    }
  });
}
```

Wire background loops into the registry so each worker beats on every poll tick, including idle polls:

```javascript
// Wiring background workers into the aggregator
const aggregator = new LivenessAggregator({
  eventLoopMaxP99Ms: 2000,
  perCheckTimeoutMs: 400,
});

aggregator.registerWorker("queue_consumer", 15_000);
aggregator.registerWorker("cache_refresher", 30_000);

async function runQueueConsumer(signal) {
  while (!signal.aborted) {
    // Poll with a bounded wait (for example 2000 ms) so idle queues still beat.
    const msg = await pollQueueWithTimeout(2000);
    if (msg) {
      await processMessage(msg);
    }
    aggregator.beat("queue_consumer");
  }
}

const healthServer = createHealthServer(aggregator, () => isDatabasePoolReady());
healthServer.listen(9091, "0.0.0.0");
```

### Live verification output (Node.js v26.13.1)

Running an automated loopback HTTP test against `createHealthServer` across three failure scenarios produces the following verified responses:

```text
1. /livez (healthy, DB down): 200 191 bytes {"status":"ok","durationMs":1,"checks":{"event_loop":{"ok":true,"p99Ms":0},"queue_consumer":{"ok":true,"ageMs":14},"cache_refresher":{"ok":true,"ageMs":14},"internal_ipc":{"ok":true,"ms":0}}}
1b. /readyz (DB down): 503 {"status":"not_ready"}

# Simulated stale queue_consumer heartbeat (22s old > 15s maxStaleMs):
{"level":"error","event":"liveness_probe_failed","failedChecks":["queue_consumer"],"durationMs":0,"checks":{"event_loop":{"ok":true,"p99Ms":0},"queue_consumer":{"ok":false,"ageMs":22001,"maxStaleMs":15000,"reason":"heartbeat_stale"},"cache_refresher":{"ok":true,"ageMs":25},"internal_ipc":{"ok":true,"ms":0}}}
2. /livez (stale worker): 503 243 bytes {"status":"fail","durationMs":0,"checks":{"event_loop":{"ok":true,"p99Ms":0},"queue_consumer":{"ok":false,"ageMs":22001,"maxStaleMs":15000,"reason":"heartbeat_stale"},"cache_refresher":{"ok":true,"ageMs":25},"internal_ipc":{"ok":true,"ms":0}}}
2b. /metrics:
# HELP app_liveness_check_ok Whether an in-process liveness sub-check passed (1) or failed (0).
# TYPE app_liveness_check_ok gauge
app_liveness_check_ok{check="event_loop"} 1
app_liveness_check_ok{check="queue_consumer"} 0
app_liveness_check_ok{check="cache_refresher"} 1
app_liveness_check_ok{check="internal_ipc"} 1

# Simulated active sub-check hanging for 10s (capped at 400ms):
3. /livez (hung active check, 403ms): 503 228 bytes {"status":"fail","durationMs":401,"checks":{"event_loop":{"ok":true,"p99Ms":0},"queue_consumer":{"ok":true,"ageMs":1},"cache_refresher":{"ok":true,"ageMs":28},"internal_ipc":{"ok":false,"ms":401,"reason":"timeout_after_400ms"}}}
```

Every payload stays under 250 bytes (under 2.5% of kubelet's 10 KiB limit), external database unavailability only flips `/readyz`, a stale worker immediately flips `app_liveness_check_ok{check="queue_consumer"} 0`, and a 10-second hung active sub-check aborts deterministically at 403 ms.

## Implementation 2: Python `asyncio` in-process `/livez` aggregator

For Python services running `asyncio` tasks or background worker threads (Kafka consumers, APScheduler loops, FastAPI/Starlette APIs), the exact same lock-free pattern takes about 100 lines of standard library code using `time.monotonic()` and `asyncio.wait_for`.

Note one thread-safety property in CPython: updating `entry.last_beat = time.monotonic()` from a background worker thread never acquires any application mutex held by that worker, so `/livez` can always read heartbeat timestamps even if the worker thread deadlocks on an application lock.

```python
# liveness_aggregator.py (Python 3.12 stdlib only; tested on Python 3.12.3)
import asyncio
import json
import sys
import time
from dataclasses import dataclass
from typing import Awaitable, Callable


@dataclass
class HeartbeatEntry:
    last_beat: float
    max_stale_s: float


class LivenessAggregator:
    """Aggregates lock-free monotonic worker heartbeats and bounded active checks."""

    def __init__(self, per_check_timeout_s: float = 0.4) -> None:
        self._heartbeats: dict[str, HeartbeatEntry] = {}
        self._active_checks: dict[str, Callable[[], Awaitable[None]]] = {}
        self._per_check_timeout_s = per_check_timeout_s
        self.last_status_by_check: dict[str, int] = {}

    def register_worker(self, name: str, max_stale_s: float) -> None:
        self._heartbeats[name] = HeartbeatEntry(
            last_beat=time.monotonic(),
            max_stale_s=max_stale_s,
        )

    def beat(self, name: str) -> None:
        self._heartbeats[name].last_beat = time.monotonic()

    def register_active_check(
        self, name: str, check_fn: Callable[[], Awaitable[None]]
    ) -> None:
        self._active_checks[name] = check_fn

    async def _run_bounded(
        self, name: str, check_fn: Callable[[], Awaitable[None]]
    ) -> tuple[str, dict]:
        started = time.monotonic()
        try:
            await asyncio.wait_for(check_fn(), timeout=self._per_check_timeout_s)
            return name, {"ok": True, "ms": round((time.monotonic() - started) * 1000)}
        except asyncio.TimeoutError:
            return name, {
                "ok": False,
                "ms": round((time.monotonic() - started) * 1000),
                "reason": f"timeout_after_{int(self._per_check_timeout_s * 1000)}ms",
            }
        except Exception as exc:
            return name, {
                "ok": False,
                "ms": round((time.monotonic() - started) * 1000),
                "reason": f"{type(exc).__name__}: {str(exc)[:120]}",
            }

    async def evaluate(self) -> tuple[bool, dict]:
        started = time.monotonic()
        now = started
        checks: dict[str, dict] = {}

        for name, entry in list(self._heartbeats.items()):
            age_ms = max(0, round((now - entry.last_beat) * 1000))
            max_ms = round(entry.max_stale_s * 1000)
            if age_ms <= max_ms:
                checks[name] = {"ok": True, "ageMs": age_ms}
            else:
                checks[name] = {
                    "ok": False,
                    "ageMs": age_ms,
                    "maxStaleMs": max_ms,
                    "reason": "heartbeat_stale",
                }

        active_results = await asyncio.gather(
            *(self._run_bounded(n, fn) for n, fn in list(self._active_checks.items()))
        )
        for name, res in active_results:
            checks[name] = res

        failed = []
        for name, res in checks.items():
            self.last_status_by_check[name] = 1 if res["ok"] else 0
            if not res["ok"]:
                failed.append(name)

        ok = len(failed) == 0
        payload = {
            "status": "ok" if ok else "fail",
            "durationMs": round((time.monotonic() - started) * 1000),
            "checks": checks,
        }

        if not ok:
            print(
                json.dumps(
                    {
                        "level": "error",
                        "event": "liveness_probe_failed",
                        "failedChecks": failed,
                        "durationMs": payload["durationMs"],
                        "checks": checks,
                    }
                ),
                file=sys.stderr,
                flush=True,
            )

        return ok, payload
```

Mount `aggregator.evaluate()` inside your FastAPI/Starlette route (or serve it directly on a dedicated internal `asyncio.start_server` port `9091` if your worker container does not use an ASGI framework). Verified locally on Python `3.12.3` over loopback TCP:

```text
PY TEST 1 (healthy): 200 156 bytes -> {"status":"ok","durationMs":0,"checks":{"kafka_consumer":{"ok":true,"ageMs":20},"scheduler_loop":{"ok":true,"ageMs":20},"dispatch_loop":{"ok":true,"ms":0}}}
PY TEST 2 (stale worker): 503 208 bytes -> {"status":"fail","durationMs":0,"checks":{"kafka_consumer":{"ok":false,"ageMs":25000,"maxStaleMs":15000,"reason":"heartbeat_stale"},"scheduler_loop":{"ok":true,"ageMs":21},"dispatch_loop":{"ok":true,"ms":0}}}
PY TEST 3 (hung active check, 402ms): 503 -> {"status":"fail","durationMs":401,"checks":{"kafka_consumer":{"ok":true,"ageMs":0},"scheduler_loop":{"ok":true,"ageMs":22},"dispatch_loop":{"ok":false,"ms":401,"reason":"timeout_after_400ms"}}}
```

## Wiring the Kubernetes Deployment manifest

Pair your `/livez` aggregator with a `startupProbe` (so slow initial boots or warmups never trip liveness) and a separate `readinessProbe` on `/readyz`. Every probe below obeys Kubernetes `v1.37.3` validation (`successThreshold: 1` on liveness and startup, single handler per probe, `timeoutSeconds < periodSeconds`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9091"
        prometheus.io/path: "/metrics"
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: order-service
          image: ghcr.io/example/order-service:1.4.2
          ports:
            - name: http
              containerPort: 8080
            - name: health
              containerPort: 9091
          startupProbe:
            httpGet:
              path: /livez
              port: health
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 12
            successThreshold: 1
          livenessProbe:
            httpGet:
              path: /livez
              port: health
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
            successThreshold: 1
          readinessProbe:
            httpGet:
              path: /readyz
              port: health
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 2
            successThreshold: 1
```

With `periodSeconds: 10`, `timeoutSeconds: 2`, and `failureThreshold: 3`, a wedged worker whose `maxStaleMs` is `15000` is detected on the first probe after 15 seconds and triggers a container restart roughly 20 seconds later (three consecutive `503` responses at `t`, `t+10s`, `t+20s`), while a single transient GC pause never kills the pod. When `startupProbe` points at `/livez`, bind `healthServer.listen(9091)` only after cold-boot initialization finishes (or point `startupProbe` at a dedicated `/startupz` flag) so Kubernetes does not pass startup before your background loops are running.

## Choosing between the 3 ways to combine health checks

An in-process HTTP `/livez` aggregator is the best default, but it is not the only option. Sometimes a container has no HTTP server at all, or it bundles two unrelated processes that should never kill each other.

```mermaid
flowchart TD
    Q1{"Are the subsystems tightly coupled inside one process?"}
    Q1 -->|"No (independent binaries or helpers)"| S1["Split into separate containers or Kubernetes native sidecars"]
    Q1 -->|"Yes (threads, tasks, or loops in one process)"| Q2{"Can the process expose an internal HTTP or gRPC health port?"}
    Q2 -->|"Yes"| S2["Use an in-process /livez HTTP aggregator (Recommended)"]
    Q2 -->|"No (pure worker or constrained runtime)"| S3["Write worker heartbeats to tmpfs emptyDir + compact exec probe"]
```

| Dimension | 1. In-process `/livez` HTTP aggregator (Recommended) | 2. Heartbeat files on `emptyDir: Memory` + `exec` probe | 3. Separate containers or native sidecars |
|---|---|---|---|
| **Best for** | APIs, hybrid web+worker processes, async services you own | Pure background workers (Celery, batch consumers) with no HTTP server | Distinct binaries or helper daemons (token refresher, proxy, log forwarder) |
| **Per-probe overhead** | Lowest (single loopback HTTP GET, no fork) | Moderate (CRI `ExecSync` + short-lived shell/binary spawn) | Lowest per container (each container runs its own HTTP/gRPC probe) |
| **Clock safety** | Uses monotonic clock (`performance.now()`, `time.monotonic()`) | Uses file mtime (wall-clock sensitive to large forward NTP jumps) | Uses monotonic clock inside each process |
| **Failure detail in `kubectl describe pod`** | Status code only (`HTTP probe failed with statuscode: 503`); requires structured app logs | Includes stdout/stderr up to 10 KiB directly in `Warning Unhealthy` Pod Event | Per-container events clearly isolate which container restarted |
| **Blast radius on failure** | Restarts the entire container | Restarts the entire container | Restarts **only** the unhealthy container without killing sibling processes |

### Pattern 2: Heartbeat files on `emptyDir: Memory` for non-HTTP workers

If a batch or queue worker has no HTTP server, do **not** run `sh -c "curl ... && nc ... && pgrep ..."` inside `livenessProbe.exec`. Instead, mount a tiny in-memory `emptyDir` volume at `/run/health`, have each internal worker touch its heartbeat file (`os.utime` / `Path.touch()`) on every poll cycle, and run a zero-network, single-shell `exec` probe that checks file age in memory:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: billing-worker
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: billing-worker
  template:
    metadata:
      labels:
        app: billing-worker
    spec:
      volumes:
        - name: health-state
          emptyDir:
            medium: Memory
            sizeLimit: 1Mi
      containers:
        - name: worker
          image: ghcr.io/example/billing-worker:2.1.0
          volumeMounts:
            - name: health-state
              mountPath: /run/health
          startupProbe:
            exec:
              command:
                - /bin/sh
                - -ec
                - test -f /run/health/queue_consumer.hb && test -f /run/health/scheduler_loop.hb
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 12
            successThreshold: 1
          livenessProbe:
            exec:
              command:
                - /bin/sh
                - -euc
                - |
                  now=$(date +%s)
                  for spec in queue_consumer:15 scheduler_loop:30; do
                    name=${spec%%:*}
                    max_age=${spec##*:}
                    file="/run/health/$name.hb"
                    [ -f "$file" ] || { echo "liveness_fail check=$name reason=missing_heartbeat" >&2; exit 1; }
                    mtime=$(stat -c %Y "$file")
                    age=$((now - mtime))
                    [ "$age" -le "$max_age" ] || { echo "liveness_fail check=$name age=${age}s max=${max_age}s reason=stale_heartbeat" >&2; exit 1; }
                  done
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
            successThreshold: 1
```

Mounting `emptyDir` with `medium: Memory` avoids node disk I/O stalls from breaking liveness, and printing one concise failure line to `stderr` surfaces the exact failing worker inside `kubectl describe pod` (both GNU coreutils and BusyBox/Alpine support `stat -c %Y`; for distroless images without `/bin/sh`, use Pattern 1 or a small static probe binary):

```text
liveness_fail check=queue_consumer age=25s max=15s reason=stale_heartbeat
```

Notice the `startupProbe` paired with the `livenessProbe`: it waits until both heartbeat files exist before liveness begins checking their age, preventing false restarts during boot.

### Pattern 3: Split independent processes with Kubernetes native sidecars

If your container uses `supervisord` or a wrapper script to run two unrelated binaries (for example, an API server plus a token-refresh daemon), aggregating their health into one liveness probe couples their blast radii: when the helper wedges, kubelet kills in-flight API requests too.

Move the helper into a [Kubernetes sidecar container](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) (`initContainers` with `restartPolicy: Always`, stable since Kubernetes `v1.33`). Now each container owns one `livenessProbe` and restarts independently:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-with-sidecar
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-with-sidecar
  template:
    metadata:
      labels:
        app: api-with-sidecar
    spec:
      initContainers:
        - name: token-refresher
          image: ghcr.io/example/token-refresher:1.0.0
          restartPolicy: Always
          livenessProbe:
            httpGet:
              path: /livez
              port: 9092
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
            successThreshold: 1
      containers:
        - name: api
          image: ghcr.io/example/api:3.2.0
          ports:
            - name: http
              containerPort: 8080
            - name: health
              containerPort: 9091
          livenessProbe:
            httpGet:
              path: /livez
              port: health
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
            successThreshold: 1
```

## Making aggregated liveness failures observable

Because kubelet strips HTTP failure bodies from `Warning Unhealthy` Pod Events, a plain `HTTP probe failed with statuscode: 503` event tells you *that* a container restarted, not *which* in-process subsystem caused it. Close that blind spot with three complementary signals:

1. **Structured failure logs from `/livez`.** Every time `/livez` returns `503`, emit a single JSON log line to `stderr` listing `failedChecks`, `durationMs`, and per-check reasons. Because Kubernetes preserves the terminated container's logs (`kubectl logs <pod> --previous`), you can still read the exact failing sub-check after kubelet restarts the container.
2. **Per-subcheck gauges (`app_liveness_check_ok{check="..."}`).** Export a gauge per internal check so dashboards and alert rules correlate container restart spikes (`increase(kube_pod_container_status_restarts_total[15m]) > 0`) directly with whichever sub-check dropped to `0` right before termination.
3. **Cluster-level and external monitoring with OneUptime.** Use the [OneUptime Kubernetes Agent](https://oneuptime.com/docs/en/monitor/kubernetes-agent) to track Pod restarts, container termination reasons, and cluster health events automatically, and forward your per-subcheck metrics and structured `liveness_probe_failed` logs over [OpenTelemetry to OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry). Pair those internal signals with external synthetic monitors hitting your real user-facing endpoints (never `/livez`) so you catch database and upstream outages without ever putting external dependencies into your liveness probe.

## Common pitfalls and quick fixes

| Symptom in production | Root cause | Fix |
|---|---|---|
| Every replica enters `CrashLoopBackOff` during a brief PostgreSQL failover | Database or Redis query was included in `/livez` | Move external dependency checks to `/readyz` and synthetic monitors. |
| Pods restart automatically during quiet overnight hours | Queue consumer only updates its heartbeat when processing a message | Call `beat()` on every bounded poll iteration, including empty polls. |
| Kubelet logs `context deadline exceeded` with no failed sub-check in app logs | Active checks ran sequentially or exceeded `livenessProbe.timeoutSeconds` | Run active checks in parallel with per-check deadlines strictly below `timeoutSeconds` (for example `400 ms` inside `timeoutSeconds: 2`). |
| `kubectl describe pod` only shows `HTTP probe failed with statuscode: 503` | Kubelet `DoHTTPProbe` intentionally omits HTTP failure bodies from Pod Events | Log `failedChecks` to structured `stderr` before returning `503` and export `app_liveness_check_ok{check="..."}`. |
| Recurring `BrokenPipeError` or `EPIPE` in app logs while probes stay green | `/livez` returns a large diagnostic payload exceeding kubelet's 10 KiB read cap | Strip diagnostic dumps and keep `/livez` JSON compact (< 1 KiB). |
| False liveness restarts right after node time sync | Heartbeat age computed with wall-clock time (`Date.now()` / `time.time()`) | Switch to monotonic clocks (`performance.now()`, `time.monotonic()`). |

## Summary

Kubernetes limits each container to one `livenessProbe` and one handler because the container is the atomic unit of restart. Rather than fighting that model with fragile `sh -c` pipelines or stuffing external dependencies into `/livez`, aggregate only restart-recoverable in-process signals behind a single fast `/livez` endpoint: lock-free monotonic worker heartbeats, event-loop health, and parallel active checks capped well below `timeoutSeconds`. Keep the response compact, log failing sub-checks to structured `stderr`, export per-check gauges, and split truly independent binaries into native sidecar containers so one wedged helper never takes down your primary workload.
