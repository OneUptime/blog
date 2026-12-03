# How to Measure Liveness Recovery Time When CrashLoopBackOff Dominates

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Kubelet, Liveness Probe, CrashLoopBackOff, Prometheus, Troubleshooting

Description: Decompose Kubernetes liveness recovery time into probe detection, termination, CrashLoopBackOff wait, and readiness so you measure real downtime instead of tuning periodSeconds blindly.

Your service gets stuck during a traffic spike, the liveness probe kills the container, and the Pod stays out of service for **over five minutes**. The instinct during an incident is to tighten `livenessProbe.periodSeconds` from `10` down to `2` so Kubernetes detects the failure five times faster. You roll out the change, the fault recurs, and the Pod is still unreachable for over five minutes - except now it enters `CrashLoopBackOff` even earlier.

That happens because once a container restarts repeatedly, the liveness probe interval is no longer the dominant term in recovery time. Kubelet's exponential restart backoff (`10s -> 20s -> 40s -> 80s -> 160s -> 300s`) and graceful termination window swallow 80% to 94% of total downtime, leaving `periodSeconds` responsible for only a few percent.

Every kubelet constant, code path, and event format below is verified against the **Kubernetes `v1.37.3`** source and **`kube-state-metrics` `v2.20.0`**. The restart progression numbers, `jq` queries, and Python Pod/Events analyzer were tested locally on Python `3.15.0` against offline Kubernetes JSON fixtures and a state-machine simulator rather than against a live cluster; cluster-side CRI termination and kubelet scheduling behaviors are cited directly from pinned `v1.37.3` source.

## Where liveness recovery time actually goes

When a container in a Pod with `restartPolicy: Always` (the default for Deployments, StatefulSets, and DaemonSets) fails its liveness check and recovers into a `Ready` replacement, total outage time decomposes into four sequential phases:

```text
Total Recovery Time = T_detect + T_terminate + T_backoff + T_start_and_ready
```

```mermaid
flowchart LR
    F["App stalls or fails /healthz"] --> P1["1. Probe detection (initialDelay + failureThreshold * period or timeout)"]
    P1 --> P2["2. Container termination (preStop + SIGTERM -> SIGKILL grace period)"]
    P2 --> P3["3. CrashLoopBackOff wait (0s inline or 10s..300s + worker jitter)"]
    P3 --> P4["4. Container start + startupProbe + readinessProbe"]
    P4 --> R["Pod condition Ready=True (back in Endpoints)"]
```

Each phase is controlled by a different part of kubelet:

1. **Probe detection (`T_detect`)**: In [`pkg/kubelet/prober/worker.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L158-L394), kubelet waits out `initialDelaySeconds` ([line 331](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L331)) and any `startupProbe` ([lines 335-346](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L335-L346)), then requires `failureThreshold` (`F`, default `3`) consecutive failures on a `periodSeconds` (`P`, default `10`) ticker. When `timeoutSeconds` (`T`, default `1`) is smaller than `P`, detection from probe #1 to the kill trigger takes `(F - 1) * P + L` (where `L` is failure latency, up to `T`), plus up to one `P` waiting for the first tick after an in-flight stall. When `T >= P`, consecutive timeouts collapse into back-to-back `F * T` cycles as explained in [How to Measure Liveness Probe Timing When timeoutSeconds Exceeds periodSeconds](https://oneuptime.com/blog/post/2026-12-03-liveness-probe-timing-timeout-exceeds-period/view). Once `resultRun` reaches `failureThreshold`, `worker.go` sets `w.onHold = true` ([lines 379-391](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L379-L391)) and sends `results.Failure` to `kubelet.go`, which invokes [`handleProbeSync`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go#L2809-L2812) ([lines 2868-2879](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go#L2868-L2879)).
2. **Container termination (`T_terminate`)**: Inside [`SyncPod`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go#L1583-L1629), [`computePodActions`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go#L1447-L1477) marks the container for both killing (`reasonLivenessProbe`) and restarting. [`killContainer`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_container.go#L864-L929) computes the grace period via [`setTerminationGracePeriod`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_container.go#L1423-L1453): it uses `livenessProbe.terminationGracePeriodSeconds` if set, otherwise `pod.spec.terminationGracePeriodSeconds` (default **30s**), clamped to at least `minimumGracePeriodInSeconds = 2` ([`kuberuntime_manager.go#L84`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go#L84), [`kuberuntime_container.go#L908-L910`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_container.go#L908-L910)). A deadlocked process that tripped liveness often ignores `SIGTERM` too, consuming the entire 30s budget before CRI sends `SIGKILL` (exit code `137`).
3. **`CrashLoopBackOff` wait (`T_backoff`)**: Before starting a container, kubelet calls [`doBackOff`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go#L2077-L2109) backed by [`flowcontrol.Backoff`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/client-go/util/flowcontrol/backoff.go#L96-L187). Once a container enters `CrashLoopBackOff`, it sits in `Waiting` state for up to **300 seconds** (5 minutes) plus kubelet worker requeue jitter before starting again.
4. **Container startup and readiness (`T_start_and_ready`)**: After backoff clears, kubelet creates and starts the new container, runs any `startupProbe`, and waits for `readinessProbe` (`initialDelaySeconds` plus `successThreshold` passes) before `Pod` condition `Ready` flips back to `True` and Services route traffic to it again.

## How kubelet advances and resets `CrashLoopBackOff` in v1.37.3

Kubelet initializes its container restart backoff tracker in [`pkg/kubelet/kubelet.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go#L165-L178) and [`newCrashLoopBackOff`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go#L353-L369):

- **Initial backoff**: `initialCrashLoopBackOff = 10 * time.Second` ([`kubelet.go#L173`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go#L173)).
- **Maximum cap**: `MaxCrashLoopBackOff = v1beta1.MaxContainerBackOff = 300 * time.Second` (5 minutes) ([`kubelet.go#L166`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go#L166), [`defaults.go#L45`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/apis/config/v1beta1/defaults.go#L45)).
- **Progression**: [`flowcontrol.NewBackOff(base, boMax)`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/client-go/util/flowcontrol/backoff.go#L55-L57) sets `maxJitterFactor = 0.0`, so [`Backoff.Next`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/client-go/util/flowcontrol/backoff.go#L96-L109) doubles deterministically: **`10s -> 20s -> 40s -> 80s -> 160s -> 300s`**.
- **Reset window (10 minutes)**: Kubelet overrides `HasExpiredFunc` directly in [`kubelet.go#L1087-L1090`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go#L1087-L1090):

```go
klet.crashLoopBackOff = flowcontrol.NewBackOff(base, boMax)
klet.crashLoopBackOff.HasExpiredFunc = func(eventTime time.Time, lastUpdate time.Time, maxDuration time.Duration) bool {
	return eventTime.Sub(lastUpdate) > 600*time.Second
}
```

Housekeeping also invokes `kl.crashLoopBackOff.GC()` every 2 seconds (`housekeepingPeriod`, [`kubelet_pods.go#L1497`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet_pods.go#L1497)), deleting entries once `now.Sub(lastUpdate) > 600s`. As the [Kubernetes Pod Lifecycle documentation](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy) summarizes, a container must run continuously for **10 minutes (`600s`)** without another tracked crash before kubelet resets its backoff to `10s`. That means a flaky service that survives 3 to 8 minutes between liveness kills still never resets - every hiccup climbs one rung higher until it hits the `300s` ceiling.

What *does* reset the backoff entry immediately? Inspect [`GetBackoffKey`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/helpers.go#L193-L207): kubelet hashes `pod.Name`, `pod.Namespace`, `pod.UID`, `container.Name`, `container.Image`, and `container.Resources`. Deleting the Pod (new `UID`), rolling a new image, or changing container resources produces a fresh key. An in-place liveness restart keeps the exact same Pod `UID` and spec, so backoff state carries across every kill.

In Kubernetes `v1.37.3`, cluster administrators can lower the **node-level** cap via `KubeletConfiguration.crashLoopBackOff.maxContainerRestartPeriod` (`1s` to `300s`, controlled by the `KubeletCrashLoopBackOffMax` feature gate, Beta and enabled by default since `v1.35`, [`kube_features.go#L1754-L1757`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/features/kube_features.go#L1754-L1757), [`types.go#L1078-L1085`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/kubelet/config/v1beta1/types.go#L1078-L1085)). An alpha gate, `ReduceDefaultCrashLoopBackOffDecay` (default `false`, [`kube_features.go#L2044-L2046`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/features/kube_features.go#L2044-L2046)), changes the default curve to `1s -> 60s`. Notice that neither setting is per-Pod, and `HasExpiredFunc` remains pinned at `600s` regardless of `boMax`.

### Why liveness-only loops skip lower rungs and overshoot nominal timings

Two details in `v1.37.3` regularly confuse operators who compare real Pod timestamps against the textbook `10s, 20s, 40s, 80s, 160s, 300s` ladder:

1. **`SyncPod` evaluates `doBackOff` against the pre-kill `podStatus` snapshot.** In a crash where the process exits on its own, PLEG observes the exit first and triggers `SyncPod` with the just-exited container already marked `ContainerStateExited`. In a liveness-triggered kill, however, [`SyncPod`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go#L1620-L1962) kills the running container in Step 3 (`killContainer`) and immediately attempts to start the replacement in Step 9 (`startWithInitState` -> `doBackOff`) using the `podStatus` captured *before* Step 3. [`doBackOff`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go#L2080-L2108) therefore checks `IsInBackOffSince(key, prevExited.FinishedAt)` against the **previous** exited container:
   - On liveness kill #1, no exited container exists yet (`cStatus == nil`), so the container restarts inline with `0s` wait.
   - While the active backoff rung is shorter than one full cycle (`T_detect + T_terminate`), `now - prevExited.FinishedAt >= currentBackoff`, so `IsInBackOffSince` returns `false`, `backOff.Next()` **silently doubles the rung** (`10s -> 20s -> 40s -> 80s`), and the replacement still starts immediately.
   - As soon as the rung exceeds the cycle time (for example, `80s > 57s`), `doBackOff` returns `ErrCrashLoopBackOff`. Within ~1 second (`genericPlegRelistPeriod`), PLEG updates `podStatus` with the container that just died, and kubelet enforces the full rung (such as `80s`, then `160s`, then `300s`) measured from the new `FinishedAt`.
   - Once capped at `300s`, after a container finishes a `300s` wait and dies 57 seconds later, `now - prevExited.FinishedAt` is `357s >= 300s` - allowing one immediate inline restart before the next liveness kill drops straight back into a `300s` `CrashLoopBackOff`.
2. **Pod worker requeue jitter adds extra seconds past the nominal rung.** When `doBackOff` returns `NewBackoffError(ErrCrashLoopBackOff, ts.Add(backoff))` ([`kuberuntime_manager.go#L2104`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go#L2104)), [`podWorkers.completeWork`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/pod_workers.go#L1538-L1547) caps each requeue at `resyncInterval` (`1m`, [`defaults.go#L77`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/apis/config/v1beta1/defaults.go#L77)) and applies `wait.Jitter(backoff, 0.5)` ([`wait.go#L92-L98`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/apimachinery/pkg/util/wait/wait.go#L92-L98)). That adds 0% to 50% of the final requeue slice, which is why real measured gaps (`state.running.startedAt - lastState.terminated.finishedAt`) commonly read `308s` to `325s` on a nominal `5m0s` (`300s`) backoff.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Detecting : Health check starts failing
    Detecting --> Killing : failureThreshold reached (handleProbeSync)
    Killing --> InlineBackoffCheck : killContainer exits (gracePeriod or SIGKILL)
    InlineBackoffCheck --> Running : No prev exit or elapsed >= rung (inline restart)
    InlineBackoffCheck --> CrashLoopBackOff : Elapsed since prev exit < rung (ErrCrashLoopBackOff)
    CrashLoopBackOff --> CrashLoopBackOff : PLEG records FinishedAt (~1s), requeue <=1m + 0.5 jitter
    CrashLoopBackOff --> Running : Clock >= FinishedAt + rung (rung doubles up to 300s)
    Running --> BackoffReset : Healthy > 600s since lastUpdate (GC clears entry)
    BackoffReset --> Running : Next failure starts back at 10s
```

## Why cutting `periodSeconds` from 10s to 2s barely helps once backoff kicks in

To quantify the exact trade-off without guessing, we ran a local Python 3 simulation of the `v1.37.3` `SyncPod` + `doBackOff` state machine across three probe configurations for a deadlocked app that ignores `SIGTERM` (consuming the full grace period) and takes `8s` from container start to `Ready=True`:

- **Config A (Baseline)**: `initialDelaySeconds: 5`, `periodSeconds: 10`, `timeoutSeconds: 2`, `failureThreshold: 3`, Pod `terminationGracePeriodSeconds: 30` (`T_detect = 27s`, `T_terminate = 30s`).
- **Config B (Aggressive `periodSeconds`)**: `initialDelaySeconds: 5`, `periodSeconds: 2`, `timeoutSeconds: 1`, `failureThreshold: 3`, Pod `terminationGracePeriodSeconds: 30` (`T_detect = 10s`, `T_terminate = 30s`).
- **Config C (Probe-level grace period)**: Same `periodSeconds: 10` as Config A, plus `livenessProbe.terminationGracePeriodSeconds: 5` (`T_detect = 27s`, `T_terminate = 5s`).

| Restart stage (simulated v1.37.3 loop) | Config A (`period=10s`, `grace=30s`) | Config B (`period=2s`, `grace=30s`) | Config C (`period=10s`, `probeGrace=5s`) |
|---|---|---|---|
| Kill #1 (`0s` backoff) | `65s` (`0%` backoff) | `48s` (`0%` backoff) | **`40s`** (`0%` backoff) |
| First visible `CrashLoopBackOff` | Kill #6 at `80s` (`145s` total, `55.2%` BO) | Kill #6 at `80s` (`128s` total, `62.5%` BO) | Kill #5 at `40s` (`80s` total, `50.0%` BO) |
| `160s` backoff rung (Kill #7) | `225s` (`71.1%` backoff) | `208s` (`76.9%` backoff) | `200s` (`80.0%` backoff) |
| `300s` backoff cap (Kill #8) | `365s` (`82.2%` backoff) | `348s` (`86.2%` backoff) | `340s` (`88.2%` backoff) |
| Wall-clock time until `300s` cap hits | `696s` (`11m 36s`) | **`560s` (`9m 20s`)** | `536s` (`8m 56s`) |

Look at three findings in that table:

1. **At the `300s` cap, cutting `periodSeconds` 5x (from `10s` to `2s`) saves only `17s` out of `365s` - a `4.7%` reduction.** `CrashLoopBackOff` accounts for `82.2%` to `86.2%` of total downtime (and `94.3%` on Config B if `initialDelaySeconds: 0` and `probeGrace: 5s`, where total recovery is `318s`).
2. **Tightening `periodSeconds` reaches the `300s` ceiling `2m 16s` *sooner* (`560s` vs `696s`)** while multiplying health-check request volume 5x. Worse, on CPU-constrained containers, more frequent probes increase the odds of false-positive timeouts - see [How to Correlate Liveness Probe Timeouts with Container CPU Throttling](https://oneuptime.com/blog/post/2026-12-01-how-to-correlate-liveness-probe-timeouts-with-container-cpu-throttling/view).
3. **For a single transient deadlock (Kill #1), lowering `livenessProbe.terminationGracePeriodSeconds` to `5` beats shrinking `periodSeconds` (`40s` vs `48s`)** without increasing probe traffic at all.

```mermaid
sequenceDiagram
    participant P as Probe Worker
    participant K as Kubelet SyncPod
    participant C as Container

    Note over P,C: Kill #1 - Backoff is 0s (Config A: 65s total)
    P->>K: 3 failures in 27s (initialDelay 5s + 2*10s + 2s)
    K->>C: SIGTERM -> ignores -> SIGKILL after 30s (exit 137)
    K->>C: Inline restart immediately (0s backoff)
    C-->>K: Ready=True after 8s (Total = 65s, probe = 41.5%)

    Note over P,C: Kill #8 - Backoff capped at 300s (Config A: 365s total)
    P->>K: 3 failures in 27s
    K->>C: SIGTERM -> SIGKILL after 30s (exit 137)
    Note over K: CrashLoopBackOff waits 300s (+ up to ~30s worker jitter)
    K->>C: Start container after 300s+ wait
    C-->>K: Ready=True after 8s (Total = 365s+, backoff = 82.2%+)
```

## How to measure each phase from Pod status and Events

Before editing any probe field, capture the Pod JSON and its Events so you can measure every phase directly:

```bash
kubectl get pod -n prod api-0 -o json > pod.json
kubectl get events -n prod \
  --field-selector involvedObject.name=api-0 \
  --sort-by='.lastTimestamp' \
  -o json > events.json
```

### 1. Quick `jq` check on Pod container status

Inspect `lastState.terminated`, `state.running`, and `state.waiting` first:

```bash
jq '.status.containerStatuses[] | {
  name,
  restartCount,
  lastStarted: .lastState.terminated.startedAt,
  lastFinished: .lastState.terminated.finishedAt,
  lastExitCode: .lastState.terminated.exitCode,
  currentStarted: .state.running.startedAt,
  waitingReason: .state.waiting.reason,
  waitingMessage: .state.waiting.message,
  restartGapSeconds: (
    if (.state.running.startedAt != null and .lastState.terminated.finishedAt != null)
    then ((.state.running.startedAt | fromdateiso8601) - (.lastState.terminated.finishedAt | fromdateiso8601))
    else null end
  )
}' pod.json
```

Tested locally against our recovered Pod fixture (`restartCount: 8` after a capped backoff), `jq` outputs:

```json
{
  "name": "api",
  "restartCount": 8,
  "lastStarted": "2026-12-03T12:00:00Z",
  "lastFinished": "2026-12-03T12:00:57Z",
  "lastExitCode": 137,
  "currentStarted": "2026-12-03T12:06:11Z",
  "waitingReason": null,
  "waitingMessage": null,
  "restartGapSeconds": 314
}
```

And while the container is actively sitting in `CrashLoopBackOff`, `waitingMessage` exposes the exact active rung formatted by Go's `time.Duration.String()` (`10s`, `20s`, `40s`, `1m20s`, `2m40s`, `5m0s`, emitted at [`kuberuntime_manager.go#L2102`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go#L2102)):

```json
{
  "name": "api",
  "restartCount": 6,
  "lastStarted": "2026-12-03T12:00:00Z",
  "lastFinished": "2026-12-03T12:00:57Z",
  "lastExitCode": 137,
  "currentStarted": null,
  "waitingReason": "CrashLoopBackOff",
  "waitingMessage": "back-off 2m40s restarting failed container=api pod=api-0_prod(8a7c2f9e-4b11-4d2c-9a10-7c4e2b1109af)",
  "restartGapSeconds": null
}
```

Keep two timestamp subtleties in mind when reading raw `kubectl describe pod` events:

- **`Unhealthy` events log at the *end* of each probe.** Subtracting `lastTimestamp - firstTimestamp` for three consecutive failures equals `(F - 1) * P` (or `(F - 1) * T` when `T >= P`), missing probe #1's execution latency.
- **`Killing` to `lastState.terminated.finishedAt` isolates graceful shutdown.** If `finishedAt - Killing` matches `terminationGracePeriodSeconds` and `lastExitCode` is `137`, your app ignored `SIGTERM` and waited for `SIGKILL`.

### 2. Automated four-phase breakdown script (Python 3, stdlib only)

Save this script as `measure_liveness_recovery.py` to combine Pod spec, container timestamps, `Ready` condition transition, and Events into one summary:

```python
#!/usr/bin/env python3
"""Decompose Kubernetes liveness recovery time from Pod + Events JSON."""

import argparse
import json
import re
import sys
from datetime import datetime, timezone

BACKOFF_RE = re.compile(r"back-off\s+(?:(\d+)h)?(?:(\d+)m)?(?:(\d+(?:\.\d+)?)s)?\s+restarting")


def parse_ts(val):
    if not val:
        return None
    return datetime.fromisoformat(val.replace("Z", "+00:00")).astimezone(timezone.utc)


def event_times(ev):
    series = ev.get("series") or {}
    first = parse_ts(ev.get("firstTimestamp") or ev.get("eventTime"))
    last = parse_ts(ev.get("lastTimestamp") or series.get("lastObservedTime") or ev.get("eventTime"))
    count = int(ev.get("count") or series.get("count") or 1)
    return first or last, last or first, count


def matches_container(ev, name):
    fp = (ev.get("involvedObject") or {}).get("fieldPath", "")
    return f"{{{name}}}" in fp if fp else name in ev.get("message", "")


def main():
    p = argparse.ArgumentParser()
    p.add_argument("pod_json")
    p.add_argument("events_json")
    p.add_argument("-c", "--container", default=None)
    p.add_argument("--now", default=None, help="Override UTC time (ISO-8601) for offline fixtures")
    args = p.parse_args()

    with open(args.pod_json, encoding="utf-8") as f:
        pod = json.load(f)
    with open(args.events_json, encoding="utf-8") as f:
        events_doc = json.load(f)
    now = parse_ts(args.now) if args.now else datetime.now(timezone.utc)

    cname = args.container or pod["spec"]["containers"][0]["name"]
    cspec = next(c for c in pod["spec"]["containers"] if c["name"] == cname)
    cstat = next(c for c in pod["status"]["containerStatuses"] if c["name"] == cname)

    lp = cspec.get("livenessProbe") or {}
    period = int(lp.get("periodSeconds", 10))
    timeout = int(lp.get("timeoutSeconds", 1))
    threshold = int(lp.get("failureThreshold", 3))
    init_delay = int(lp.get("initialDelaySeconds", 0))
    raw_pod_grace = pod["spec"].get("terminationGracePeriodSeconds")
    pod_grace = int(raw_pod_grace) if raw_pod_grace is not None else 30
    probe_grace = lp.get("terminationGracePeriodSeconds")
    eff_grace = max(2, int(probe_grace if probe_grace is not None else pod_grace))

    # Probe detection window once probing is active (see kubelet worker.go ticker rules)
    detect_s = float(threshold * timeout) if timeout >= period else float((threshold - 1) * period + timeout)

    last_term = (cstat.get("lastState") or {}).get("terminated") or {}
    last_started = parse_ts(last_term.get("startedAt"))
    last_finished = parse_ts(last_term.get("finishedAt"))
    curr_started = parse_ts((cstat.get("state", {}).get("running") or {}).get("startedAt"))
    waiting = cstat.get("state", {}).get("waiting") or {}

    ready_cond = next((c for c in pod["status"].get("conditions", []) if c["type"] == "Ready"), {})
    ready_ts = parse_ts(ready_cond.get("lastTransitionTime"))

    evs = [e for e in events_doc.get("items", []) if matches_container(e, cname)]
    kill_times = [
        event_times(e)[1] for e in evs
        if e.get("reason") == "Killing" and "failed liveness probe" in e.get("message", "")
    ]
    kill_times = [t for t in kill_times if t and (last_finished is None or t <= last_finished)]
    kill_ts = max(kill_times) if kill_times else None
    backoff_count = sum(event_times(e)[2] for e in evs if e.get("reason") == "BackOff")

    term_s = max(0.0, (last_finished - kill_ts).total_seconds()) if (kill_ts and last_finished) else None
    ready_s = (
        (ready_ts - curr_started).total_seconds()
        if (curr_started and ready_cond.get("status") == "True" and ready_ts and ready_ts >= curr_started)
        else None
    )

    nominal_rung_s, backoff_s, mode = None, None, "none"
    if waiting.get("reason") == "CrashLoopBackOff":
        mode = "active_waiting"
        m = BACKOFF_RE.search(waiting.get("message", ""))
        if m:
            nominal_rung_s = float(m.group(1) or 0) * 3600 + float(m.group(2) or 0) * 60 + float(m.group(3) or 0)
        if last_finished:
            backoff_s = max(0.0, (now - last_finished).total_seconds())
    elif curr_started and last_finished:
        backoff_s = max(0.0, (curr_started - last_finished).total_seconds())
        mode = "recovered_running" if backoff_s >= 5.0 else "immediate_restart"

    bo_for_total = max(backoff_s or 0.0, nominal_rung_s or 0.0) if mode == "active_waiting" else (backoff_s or 0.0)
    total_s = detect_s + (term_s or 0.0) + bo_for_total + (ready_s or 0.0)
    pct = lambda v: f"{100.0 * v / total_s:5.1f}%" if total_s > 0 else "  n/a"

    ns = pod["metadata"].get("namespace", "default")
    print(f"Pod: {ns}/{pod['metadata']['name']}  Container: {cname}  RestartCount: {cstat.get('restartCount', 0)}")
    print(
        f"Liveness spec: initialDelay={init_delay}s, period={period}s, timeout={timeout}s, "
        f"failureThreshold={threshold}, effectiveGrace={eff_grace}s"
    )
    print("\nPhase Breakdown (latest restart cycle):")
    prev_run = f" (prev container ran {(kill_ts - last_started).total_seconds():.0f}s before Killing)" if (last_started and kill_ts) else ""
    print(f"  1. Probe detection (spec max) : {detect_s:6.1f}s ({pct(detect_s)}){prev_run}")
    if term_s is not None:
        sigkill = " <-- hit grace period (SIGKILL / exit 137)" if last_term.get("exitCode") == 137 and term_s >= eff_grace - 2 else ""
        print(f"  2. Termination (Kill->Exit)   : {term_s:6.1f}s ({pct(term_s)}) exitCode={last_term.get('exitCode')}{sigkill}")
    if mode == "active_waiting":
        el_str = f"{backoff_s:.1f}s" if backoff_s is not None else "n/a"
        rung_str = f"{nominal_rung_s:.0f}s" if nominal_rung_s is not None else "n/a"
        rem_str = f"{max(0.0, nominal_rung_s - backoff_s):.1f}s" if (nominal_rung_s is not None and backoff_s is not None) else "n/a"
        print(
            f"  3. CrashLoopBackOff (ACTIVE)  : {bo_for_total:6.1f}s ({pct(bo_for_total)}) "
            f"elapsed={el_str}, nominalRung={rung_str}, remaining~={rem_str}"
        )
    elif backoff_s is not None:
        print(f"  3. Restart gap (Exit->Start)  : {bo_for_total:6.1f}s ({pct(bo_for_total)}) mode={mode} (BackOff events={backoff_count})")
    if ready_s is not None:
        print(f"  4. Start -> Pod Ready=True    : {ready_s:6.1f}s ({pct(ready_s)})")
    else:
        print(f"  4. Start -> Pod Ready=True    :    n/a (Pod Ready={ready_cond.get('status')})")
    print("  -------------------------------------------------")
    print(f"  Estimated cycle recovery time : {total_s:6.1f}s")
    if total_s > 0 and bo_for_total / total_s >= 0.50:
        print(f"\nDominant bottleneck: CrashLoopBackOff ({100.0 * bo_for_total / total_s:.1f}% of recovery time).")


if __name__ == "__main__":
    sys.exit(main() or 0)
```

Running this script locally against our recovered fixture (`restartCount: 8`, `314s` restart gap after a `5m0s` backoff) prints:

```text
Pod: prod/api-0  Container: api  RestartCount: 8
Liveness spec: initialDelay=5s, period=10s, timeout=2s, failureThreshold=3, effectiveGrace=30s

Phase Breakdown (latest restart cycle):
  1. Probe detection (spec max) :   22.0s (  5.9%) (prev container ran 27s before Killing)
  2. Termination (Kill->Exit)   :   30.0s (  8.0%) exitCode=137 <-- hit grace period (SIGKILL / exit 137)
  3. Restart gap (Exit->Start)  :  314.0s ( 84.0%) mode=recovered_running (BackOff events=6)
  4. Start -> Pod Ready=True    :    8.0s (  2.1%)
  -------------------------------------------------
  Estimated cycle recovery time :  374.0s

Dominant bottleneck: CrashLoopBackOff (84.0% of recovery time).
```

And running it against our active waiting fixture (`restartCount: 6`, `80s` into a `2m40s` backoff) prints:

```text
Pod: prod/api-0  Container: api  RestartCount: 6
Liveness spec: initialDelay=5s, period=10s, timeout=2s, failureThreshold=3, effectiveGrace=30s

Phase Breakdown (latest restart cycle):
  1. Probe detection (spec max) :   22.0s ( 10.4%) (prev container ran 27s before Killing)
  2. Termination (Kill->Exit)   :   30.0s ( 14.2%) exitCode=137 <-- hit grace period (SIGKILL / exit 137)
  3. CrashLoopBackOff (ACTIVE)  :  160.0s ( 75.5%) elapsed=80.0s, nominalRung=160s, remaining~=80.0s
  4. Start -> Pod Ready=True    :    n/a (Pod Ready=False)
  -------------------------------------------------
  Estimated cycle recovery time :  212.0s

Dominant bottleneck: CrashLoopBackOff (75.5% of recovery time).
```

## Measuring CrashLoopBackOff dominance cluster-wide with `kube-state-metrics`

Pod JSON snapshots cover one incident at a time. To track whether `CrashLoopBackOff` dominates recovery across a cluster, use [`kube-state-metrics` (`v2.20.0`) pod metrics](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/docs/metrics/workload/pod-metrics.md):

- `kube_pod_container_status_restarts_total` (Counter, `STABLE`)
- `kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"}` (Gauge, `STABLE`)
- `kube_pod_container_status_ready` (Gauge, `STABLE`)
- `kube_pod_container_status_last_terminated_timestamp` (Gauge, `EXPERIMENTAL`)

### 1. Measure the share of unready time spent in `CrashLoopBackOff`

In `kube-state-metrics` `v2.20.0`, `kube_pod_container_status_waiting_reason` only emits a series (value `1`) while a container is actively in `Waiting` state ([`internal/store/pod.go#L566-L587`](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/internal/store/pod.go#L566-L587)) and omits it while running, whereas `kube_pod_container_status_ready` emits `0` or `1` on every scrape. Because `avg_over_time` over sparse `1` samples would always return `1.0`, compare scrape counts with `sum_over_time` and `count_over_time`, and ignore the extra `reason` label when dividing:

```promql
# Share of NotReady scrapes in the last 15m spent in CrashLoopBackOff (0.0 to 1.0)
sum_over_time(
  kube_pod_container_status_waiting_reason{namespace="prod",reason="CrashLoopBackOff"}[15m]
)
/ ignoring(reason)
clamp_min(
  count_over_time(kube_pod_container_status_ready{namespace="prod"}[15m])
  - sum_over_time(kube_pod_container_status_ready{namespace="prod"}[15m]),
  1
)
```

When that ratio approaches `0.7` to `0.9`, nearly all of the container's unready outage is `CrashLoopBackOff` sleep time rather than probe detection or container boot.

### 2. Measure live elapsed backoff seconds for stuck containers

If your `kube-state-metrics` deployment exposes the experimental `kube_pod_container_status_last_terminated_timestamp` gauge, you can read the live elapsed backoff wait in seconds:

```promql
(
  time()
  - max by (namespace, pod, container) (
      kube_pod_container_status_last_terminated_timestamp{namespace="prod"}
    )
)
and on (namespace, pod, container) (
  max by (namespace, pod, container) (
    kube_pod_container_status_waiting_reason{namespace="prod",reason="CrashLoopBackOff"}
  ) == 1
)
```

### 3. Alert specifically when backoff dominates restarts

Pair `kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"}` with `kube_pod_container_status_restarts_total` so a single transient restart does not page on-call, while a container trapped in a backoff loop fires immediately with actionable context:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: liveness-crashloop-recovery
  namespace: monitoring
spec:
  groups:
    - name: kubernetes-liveness-recovery
      interval: 30s
      rules:
        - alert: ContainerRecoveryDominatedByCrashLoopBackOff
          expr: |
            (
              max by (namespace, pod, container) (
                kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"}
              ) == 1
            )
            and on (namespace, pod, container) (
              increase(kube_pod_container_status_restarts_total[15m]) >= 3
            )
          for: 3m
          labels:
            severity: critical
          annotations:
            summary: "Container {{ $labels.namespace }}/{{ $labels.pod }} ({{ $labels.container }}) is stuck in CrashLoopBackOff"
            description: "Container has restarted >= 3 times in 15m and is waiting in CrashLoopBackOff; backoff wait now dominates recovery time."
```

## What to fix based on which phase dominates

Use your measured breakdown to pick the fix that actually shrinks recovery time:

| Dominant phase | Diagnostic signature | Effective fix | Reflex to avoid |
|---|---|---|---|
| **CrashLoopBackOff (`>50%`)** | `restartGapSeconds` in `40s..330s`, `BackOff` events, `waiting_reason="CrashLoopBackOff"` | Fix the recurring crash/deadlock; move slow init to `startupProbe`; strip remote DB/RPC checks out of `livenessProbe` so dependency blips do not cause restart loops; add replicas so healthy Pods absorb traffic | Shrinking `livenessProbe.periodSeconds` (reaches the `300s` cap faster and saves `<5%` once capped) |
| **Termination (`>40%`)** | `finishedAt - Killing == terminationGracePeriodSeconds`, `exitCode: 137` | Set a shorter `livenessProbe.terminationGracePeriodSeconds` (e.g., `5` seconds) and fix `SIGTERM` handling for normal rollouts | Lowering Pod-wide `terminationGracePeriodSeconds` if rolling deploys still need 30s to drain traffic |
| **Probe detection (`>40%`, `0s` backoff)** | Single transient deadlock (`restartCount` increments by 1), `BackOff` absent | Keep `periodSeconds > timeoutSeconds` and size `failureThreshold * periodSeconds` to your target detection SLA | Setting `timeoutSeconds >= periodSeconds`, which creates back-to-back probing and overdue-tick bursts |
| **Start to Ready (`>40%`)** | Large gap `Ready.lastTransitionTime - state.running.startedAt` | Use `startupProbe` for slow initialization, reduce image/init work, and set an appropriately short `readinessProbe.periodSeconds` | Removing `readinessProbe` (routes user traffic to an uninitialized container) |

```mermaid
flowchart TD
    M["Run measure_liveness_recovery.py or PromQL breakdown"] --> B{"CrashLoopBackOff > 50% of recovery?"}
    B -->|"Yes"| B1["Stop the repeat trigger: check app logs, CPU throttling, startupProbe, and remove external deps from /healthz"]
    B -->|"No"| T{"Termination near grace period with exit 137?"}
    T -->|"Yes"| T1["Set livenessProbe.terminationGracePeriodSeconds (e.g. 5s) while keeping Pod grace period for drains"]
    T -->|"No"| D{"Startup to Ready > 40%?"}
    D -->|"Yes"| D1["Optimize boot path, separate startupProbe from livenessProbe, tune readinessProbe"]
    D -->|"No"| P1["Tune livenessProbe.periodSeconds (> timeoutSeconds) and failureThreshold for single-fault SLA"]
```

For a service that needs 30 seconds to drain active connections during normal deployments, up to 60 seconds to warm up on boot, and fast kills if a worker thread deadlocks, separate those budgets explicitly in the Pod template:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          image: ghcr.io/example/api:v2.4.1
          ports:
            - containerPort: 8080
          startupProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 12
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
            terminationGracePeriodSeconds: 5
          readinessProbe:
            httpGet:
              path: /readyz
              port: 8080
            periodSeconds: 5
            timeoutSeconds: 1
            failureThreshold: 3
            successThreshold: 1
```

After rolling out the change, verify three signals:

1. Check `restartCount` and `kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"}`: a healthy deployment should emit no active `CrashLoopBackOff` waiting series (`0` waiting-in-backoff containers) and hold continuous uptime past the 10-minute (`600s`) kubelet reset window.
2. When you intentionally induce a single liveness fault in staging, re-run `measure_liveness_recovery.py` and confirm `Termination (Kill->Exit)` drops from `30.0s` to `~5.0s` while `Restart gap (Exit->Start)` stays near `0s`.
3. Confirm `Unhealthy` events do not recur during cold starts (covered by `startupProbe`) or downstream outages (handled by `readinessProbe` without killing the container).

## Tracking restart loops and alerts in OneUptime

Once you know which phase owns your downtime, keep Pod events, container restart counters, and pod logs correlated in one timeline. Installing the [OneUptime Kubernetes Agent](https://oneuptime.com/docs/en/monitor/kubernetes-agent) via Helm deploys a cluster collector (cluster metrics, Kubernetes events such as `Unhealthy`, `Killing`, and `BackOff`, and workload specs) alongside a node collector DaemonSet (pod logs, kubelet metrics, and cAdvisor metrics) that ships telemetry to OneUptime over OTLP so Kubernetes monitors can alert directly on restart anomalies. If you already evaluate `kube-state-metrics` rules like `ContainerRecoveryDominatedByCrashLoopBackOff` in Prometheus, you can forward Alertmanager webhooks into OneUptime via the [Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager), opening an on-call incident when a container gets pinned in `CrashLoopBackOff` and auto-resolving it once the workload recovers.
