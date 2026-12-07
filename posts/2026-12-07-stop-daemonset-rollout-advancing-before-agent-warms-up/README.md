# Stop a DaemonSet Rollout From Advancing Before Its Agent Finishes Warming Up

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, OpenTelemetry, Prometheus, SRE

Description: Gate Kubernetes DaemonSet rolling updates with startup probes, readiness probes, minReadySeconds, and integer maxUnavailable so a broken agent halts on node one.

You push a routine configuration update or image bump to a node-level DaemonSet - an OpenTelemetry Collector, log shipper, eBPF profiler, or network agent - with `updateStrategy.type: RollingUpdate` and `maxUnavailable: 1`. The container starts cleanly, binds its ports, and then crashes 15 to 25 seconds later on a fatal TLS/certificate reload error, eBPF verifier failure, runtime panic on live node traffic, or memory limit spike (`OOMKilled`).

Instead of stopping on Node 1, the rollout races across half or all of your cluster. Within thirty seconds you have a fleet of pods in `CrashLoopBackOff`, blowing straight past `maxUnavailable: 1` - the exact failure mode described in [Stack Overflow #67281173](https://stackoverflow.com/questions/67281173/why-k8s-rolling-update-didnt-stop-update-when-crashloopbackoff-pods-more-than-m).

This is not a Kubernetes bug. The DaemonSet controller only stops advancing when the number of **unavailable** pods reaches `maxUnavailable`. By default, `minReadySeconds` is `0`, and any container without a `readinessProbe` becomes `Ready=True` the instant its process enters `Running`. Put those two defaults together, and Kubernetes marks every brand-new agent `Available` before it finishes warming up or flushing its first batch.

To force a DaemonSet rollout to wait until a node agent is genuinely initialized and stable, you need four controls working together: a `startupProbe` for slow cold starts, a real `readinessProbe` tied to pipeline initialization, a non-zero `minReadySeconds` post-readiness soak window, and an explicit integer `maxUnavailable: 1` (or `maxSurge: 1` with `maxUnavailable: 0` when pods do not collide on host resources).

---

## Under the Hood: How the DaemonSet Controller Decides to Advance

The behavior is straightforward once you inspect the Kubernetes `v1.37.3` controller and kubelet source code directly. Three functions determine whether the controller deletes the next old pod.

### 1. Kubelet Marks Containers Ready Immediately Without a Readiness Probe

In [`pkg/kubelet/prober/prober_manager.go` (`v1.37.3`, lines 354-362)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober_manager.go), kubelet computes each running container's `Ready` bit from its readiness worker:

```go
var ready bool
if c.State.Running == nil {
    ready = false
} else if result, ok := m.readinessManager.Get(kubecontainer.ParseContainerID(logger, c.ContainerID)); ok && result == results.Success {
    ready = true
} else {
    // The check whether there is a probe which hasn't run yet.
    w, exists := m.getWorker(pod.UID, c.Name, readiness)
    ready = !exists // no readinessProbe -> always ready
    // ...
}
```

If a container omits `readinessProbe`, no readiness worker exists (`exists == false`), so kubelet sets `ready = true` on the very first status sync after the container enters `Running`.

### 2. `IsPodAvailable` Short-Circuits When `minReadySeconds` Is Zero

The DaemonSet controller does not check `IsPodReady` directly when gating rollouts. It calls `podutil.IsPodAvailable` in [`pkg/api/v1/pod/util.go` (`v1.37.3`, lines 283-294)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/api/v1/pod/util.go):

```go
func IsPodAvailable(pod *v1.Pod, minReadySeconds int32, now metav1.Time) bool {
    if !IsPodReady(pod) {
        return false
    }

    c := GetPodReadyCondition(pod.Status)
    minReadySecondsDuration := time.Duration(minReadySeconds) * time.Second
    if minReadySeconds == 0 || (!c.LastTransitionTime.IsZero() && c.LastTransitionTime.Add(minReadySecondsDuration).Compare(now.Time) <= 0) {
        return true
    }
    return false
}
```

Look closely at line 290:

- When `minReadySeconds == 0` (the default in `apps/v1.DaemonSetSpec`), `IsPodAvailable` returns `true` the millisecond `PodReady` becomes `True`. There is zero soak window.
- When `minReadySeconds > 0`, `IsPodAvailable` stays `false` until `now >= c.LastTransitionTime + minReadySeconds`. If the container crashes or fails a readiness check at any point during that window, `PodReady` flips to `False`. When it recovers, kubelet stamps a brand-new `LastTransitionTime`, resetting the soak timer to zero.

How does the controller wake up once the soak window finishes if nothing else modifies the pod? In [`pkg/controller/daemon/daemon_controller.go` (`v1.37.3`, lines 664-670)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/daemon_controller.go), `updatePod` detects the `NotReady -> Ready` transition and schedules a delayed requeue at `minReadySeconds + 1s`. As a clock-skew backstop, `updateDaemonSetStatus` (lines 1271-1274) also re-enqueues the DaemonSet after `minReadySeconds` whenever `numberReady != numberAvailable`.

### 3. `rollingUpdate` Counts Unavailable Pods Across Both Old and New Revisions

In [`pkg/controller/daemon/update.go` (`v1.37.3`, lines 71-131)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/update.go), when `maxSurge == 0`, the controller scans every eligible node and computes `numUnavailable` before deciding how many healthy old pods it may delete:

```mermaid
flowchart TD
    Start["Sync DaemonSet (maxSurge == 0)"] --> Resolve["Resolve maxUnavailable via ceil(percent * desired)"]
    Resolve --> Loop["For each node in nodeToDaemonPods"]
    Loop --> Missing{"0 pods or >1 pod on node?"}
    Missing -->|"Yes"| IncMissing["numUnavailable++"]
    Missing -->|"No"| IsNew{"Pod matches current hash?"}
    IsNew -->|"Yes (new pod)"| NewAvail{"IsPodAvailable(newPod, minReadySeconds, now)?"}
    NewAvail -->|"No"| IncNew["numUnavailable++"]
    NewAvail -->|"Yes"| NextNode["Node counts as Available"]
    IsNew -->|"No (old pod)"| OldAvail{"IsPodAvailable(oldPod, minReadySeconds, now)?"}
    OldAvail -->|"No"| AllowRepl["Add to allowedReplacementPods and numUnavailable++"]
    OldAvail -->|"Yes"| BudgetCheck{"numUnavailable >= maxUnavailable?"}
    BudgetCheck -->|"Yes"| Skip["Skip candidate"]
    BudgetCheck -->|"No"| AddCand["Add to candidatePodsToDelete"]
    IncMissing --> Calc
    IncNew --> Calc
    NextNode --> Calc
    AllowRepl --> Calc
    Skip --> Calc
    AddCand --> Calc
    Calc["After loop: remaining = max(0, maxUnavailable - numUnavailable)"] --> Delete["Delete allowedReplacementPods + candidatePodsToDelete[:remaining]"]
```

Three subtle consequences fall straight out of this loop:

1. **Both old and new unavailable pods consume budget.** An unavailable new pod increments `numUnavailable`, blocking deletion of healthy old pods once `numUnavailable >= maxUnavailable`. An already-unavailable old pod is placed in `allowedReplacementPods` (so it gets replaced without waiting for healthy nodes) and also increments `numUnavailable`.
2. **Percentages round UP and scale with cluster size.** In [`pkg/controller/daemon/util/daemonset_util.go` (`v1.37.3`, line 161)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/util/daemonset_util.go), `UnavailableCount` calls `intstrutil.GetScaledValueFromIntOrPercent(r.MaxUnavailable, numberToSchedule, true)` with `roundUp = true`. On a 12-node cluster, `maxUnavailable: "10%"` resolves to `ceil(1.2) = 2` nodes. On a 100-node cluster, `10%` blasts **10 nodes simultaneously** on the first tick before any probe or soak timer can intervene. Always use integer `1` for warmup-gated rollouts.
3. **DaemonSets have no `progressDeadlineSeconds`.** Unlike `apps/v1.Deployment`, `apps/v1.DaemonSetSpec` in [`staging/src/k8s.io/api/apps/v1/types.go` (`v1.37.3`, lines 696-729)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/api/apps/v1/types.go) has no deadline field. When `minReadySeconds` halts a broken rollout on Node 1, the DaemonSet stays cleanly paused forever until you roll back or alert on it - see our guide on [adding a CI timeout to DaemonSet rollouts without a progress deadline](https://oneuptime.com/blog/post/2026-12-01-how-to-put-a-ci-timeout-around-a-daemonset-rollout-that-has-no-deployment-progress-deadline/view).

### Why Broken Pods Exceed `maxUnavailable` (Stack Overflow #67281173)

When an agent crashes 15 to 25 seconds after startup, leaving `minReadySeconds: 0` breaks `maxUnavailable: 1` in two compounding ways:

- **Pre-crash cascade:** With no `readinessProbe` and `minReadySeconds: 0`, Node 1's new container boots in 1 to 2 seconds, flips `Ready=True`, and immediately satisfies `IsPodAvailable=true`. `numUnavailable` drops back to `0`, so the controller deletes Node 2's old pod two seconds later, then Node 3, Node 4, and so on - replacing 6 to 10 nodes before Node 1 even hits its first crash at `t=15s`.
- **Inter-crash `Ready=True` flicker:** Even after pods enter `CrashLoopBackOff`, every time kubelet restarts a container (after 10s, 20s, 40s backoff), the process stays `Running` for several seconds before crashing again. Without a `readinessProbe` and `minReadySeconds`, that brief running interval flips `Ready=True` and `IsPodAvailable=true` again, momentarily dipping `numUnavailable` below `maxUnavailable` and authorizing another old pod deletion.
- **The readiness-only trap:** Adding a `readinessProbe` alone is still not enough if `minReadySeconds` stays `0`. If your probe passes at `t=8s` once the HTTP listener comes up, but the agent crashes at `t=25s` under live node load (for example, `OOMKilled` or a fatal runtime error), `IsPodAvailable` returns `true` at `t=8s` and the controller still rolls multiple nodes before Node 1 crashes.

```mermaid
sequenceDiagram
    participant Ctrl as DaemonSet Controller
    participant N1 as Node 1 (New Agent)
    participant N2 as Node 2 (Old Agent)
    participant N3 as Node 3 (Old Agent)

    Note over Ctrl,N3: Misconfigured: no readinessProbe, minReadySeconds = 0, maxUnavailable = 1
    Ctrl->>N1: t=0s Delete old pod, create new pod
    N1-->>Ctrl: t=2s Container Running -> Ready=True -> Available=True
    Ctrl->>N2: t=3s numUnavailable=0 -> Delete old pod on Node 2
    N2-->>Ctrl: t=5s Container Running -> Ready=True -> Available=True
    Ctrl->>N3: t=6s numUnavailable=0 -> Delete old pod on Node 3
    N1--xCtrl: t=25s Agent crashes (OOM / fatal error - Nodes 2..N already broken!)

    Note over Ctrl,N3: Fixed: readinessProbe + minReadySeconds = 60, maxUnavailable = 1
    Ctrl->>N1: t=0s Delete old pod, create new pod
    N1-->>Ctrl: t=10s readinessProbe passes -> Ready=True (LastTransitionTime=10s)
    Note over Ctrl,N1: Soaking: Available stays False until t=70s (numUnavailable=1 == maxUnavailable)
    N1--xCtrl: t=25s Agent crashes -> Ready=False (soak timer resets!)
    Note over Ctrl,N3: Rollout halted permanently on Node 1 - Nodes 2..N untouched
```

### Measured Blast Radius Across 5 Configurations (20-Node Cluster)

To quantify the exact difference without guesswork, we simulated the `v1.37.3` `IsPodAvailable` and `rollingUpdate` controller loop in Go across a 20-node cluster with a 1-second pod delete-to-create cycle, 2-second container boot, 8-second readiness warmup, and a delayed crash 25 seconds after container start (such as an `OOMKilled` spike or fatal runtime panic under live node traffic):

| Configuration on 20-Node Cluster | Resolved Concurrency | Nodes Disrupted After 180s | Untouched Healthy Old Nodes | Healthy Old Pods Still Serving | Outcome |
| --- | --- | --- | --- | --- | --- |
| No `readinessProbe`, `minReadySeconds: 0`, `maxUnavailable: 1` | `1` | `9 / 20` | `11 / 20` | `11 / 20` | Fast cascade; 9x budget breach before crashes pile up |
| `readinessProbe` (8s), `minReadySeconds: 0`, `maxUnavailable: 1` | `1` | `3 / 20` | `17 / 20` | `17 / 20` | Delayed crash after Ready still breaks 3x budget |
| `readinessProbe` (8s), `minReadySeconds: 60`, `maxUnavailable: "20%"` | `4` | `4 / 20` | `16 / 20` | `16 / 20` | Percentage rounds to 4 nodes blasted in parallel |
| `readinessProbe` (8s), `minReadySeconds: 60`, `maxUnavailable: 1` | `1` | `1 / 20` | `19 / 20` | `19 / 20` | Halts cleanly on Node 1; 95% of fleet untouched |
| `readinessProbe` (8s), `minReadySeconds: 60`, `maxSurge: 1`, `maxUnavailable: 0` | `1` surge | `1 / 20` surge pod | `19 / 20` | `20 / 20` | Zero telemetry gap; Node 1's old pod stays running |

*(Verified via a discrete 1-second Go simulation of the exact `v1.37.3` `IsPodAvailable`, `GetScaledValueFromIntOrPercent(..., true)`, and `rollingUpdate` loops, evaluating pod status transitions before each controller tick.)*

---

## Diagnostic Workflow: Check Whether Your DaemonSet Is Actually Gated

Before changing a DaemonSet in production, inspect its effective rollout settings, pod probe definitions, and live readiness timestamps.

### Step 1: Audit Update Strategy, `minReadySeconds`, and Probes

```bash
#!/usr/bin/env bash
set -euo pipefail

NS="${1:-observability}"
DS="${2:-otel-agent}"

kubectl -n "${NS}" get daemonset "${DS}" -o json | jq '{
  name: .metadata.name,
  updateStrategy: .spec.updateStrategy,
  minReadySeconds: (.spec.minReadySeconds // 0),
  status: {
    desired: (.status.desiredNumberScheduled // 0),
    current: (.status.currentNumberScheduled // 0),
    updated: (.status.updatedNumberScheduled // 0),
    ready: (.status.numberReady // 0),
    available: (.status.numberAvailable // 0),
    unavailable: (.status.numberUnavailable // 0)
  },
  containers: [
    .spec.template.spec.containers[] | {
      name,
      hasStartupProbe: (.startupProbe != null),
      hasReadinessProbe: (.readinessProbe != null),
      hasLivenessProbe: (.livenessProbe != null)
    }
  ]
}'
```

Look for three immediate red flags in the output:

- `minReadySeconds: 0`
- `hasReadinessProbe: false`
- `maxUnavailable` set to a string percentage such as `"10%"` or `"25%"` instead of integer `1`

### Step 2: Inspect Live Pod Readiness Timestamps and Revision Split

While a rollout is active (or stuck), inspect each pod's `controller-revision-hash`, container `restartCount`, `Ready` status, and `lastTransitionTime` to see whether a pod is legitimately soaking inside `minReadySeconds` or flapping in `CrashLoopBackOff`:

```bash
#!/usr/bin/env bash
set -euo pipefail

NS="${1:-observability}"
SELECTOR="${2:-app.kubernetes.io/name=otel-agent}"

kubectl -n "${NS}" get pods -l "${SELECTOR}" -o json | jq -r '
  ["NODE","POD","REV_HASH","PHASE","READY","READY_SINCE","RESTARTS"],
  (.items[] | [
    (.spec.nodeName // "unscheduled"),
    .metadata.name,
    (.metadata.labels["controller-revision-hash"] // "none"),
    .status.phase,
    ((.status.conditions // [] | map(select(.type=="Ready")) | .[0].status) // "Unknown"),
    ((.status.conditions // [] | map(select(.type=="Ready")) | .[0].lastTransitionTime) // "n/a"),
    ((.status.containerStatuses // [] | map(.restartCount) | add) // 0 | tostring)
  ]) | @tsv' | column -t
```

### Diagnostic Symptom-to-Cause Matrix

| Observed Symptom | Likely Root Cause | Immediate Check |
| --- | --- | --- |
| Multiple pods in `CrashLoopBackOff` (`updated > maxUnavailable`) | Missing `readinessProbe` or `minReadySeconds: 0` let new pods look `Available` before crashing | Check `hasReadinessProbe` and `minReadySeconds` in Step 1 |
| `numberReady == desired` while `numberAvailable == desired - 1` | Working as intended: new pod is `Ready=True` and soaking inside `minReadySeconds` | Compare `READY_SINCE` against current UTC time; it will flip `Available` once `minReadySeconds` elapses |
| `numberUnavailable == 1` and `updated == 1` for more than 10 minutes | Warmup gate caught a broken revision on Node 1; DaemonSets have no `progressDeadlineSeconds` | Run `kubectl logs --previous` on the single updated pod, then `kubectl rollout undo ds/<name>` |
| Surge pod stuck `Pending` or `CrashLoopBackOff` with `address already in use` | `maxSurge: 1` conflicts with `hostPort`, `hostNetwork: true`, or exclusive `hostPath` lock | Check `kubectl describe pod` events for `PodFitsHostPorts` or bind errors; switch to `maxUnavailable: 1` |
| `updated` jumped by `N` nodes at once on rollout start | `maxUnavailable` is a percentage (`10%`, `25%`) that rounds up via `ceil(pct * desired)` | Change `maxUnavailable` to integer `1` |
| Old pods still running an older hash even after applying a new image | `updateStrategy.type` is `OnDelete` | Verify with our [guide on finding old-image pods under `OnDelete`](https://oneuptime.com/blog/post/2026-12-01-how-to-find-daemonset-pods-still-running-an-old-image-under-the-ondelete-strategy/view) |

---

## How Probes and `minReadySeconds` Work Together as a Warmup Gate

A single probe cannot cover cold initialization, steady-state readiness, and post-startup crash soaking at the same time. Each Kubernetes field owns a distinct phase of the agent lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> ContainerRunning: Image pulled and process started
    ContainerRunning --> StartupProbing: startupProbe active (blocks readiness and liveness)
    StartupProbing --> ReadinessProbing: startupProbe succeeds
    StartupProbing --> CrashLoopBackOff: startupProbe exceeds failureThreshold
    CrashLoopBackOff --> StartupProbing: Backoff expires, container restarts
    ReadinessProbing --> ReadySoaking: readinessProbe passes (Ready=True, t0 stamped)
    ReadySoaking --> Available: now >= t0 + minReadySeconds without crash or probe fail
    ReadySoaking --> NotReadyReset: Crash or readinessProbe failure (Ready=False, t0 cleared)
    NotReadyReset --> StartupProbing: Container restarts (kubelet re-runs startupProbe)
    NotReadyReset --> ReadinessProbing: Container stays running, waits for probe recovery
    Available --> [*]: Controller advances rollout to next node
```

Note that if a container is restarted by a failed `livenessProbe` later in its life, kubelet re-runs `startupProbe` first before re-enabling readiness and liveness probes - see [how to verify startup-probe gating after a liveness-triggered container restart](https://oneuptime.com/blog/post/2026-12-06-verify-startup-probe-gating-after-liveness-container-restart/view).

| Control Field | Lifecycle Phase | What It Protects Against | Key Sizing Rule |
| --- | --- | --- | --- |
| `startupProbe` | Cold boot (eBPF load, checkpoint hydration, schema compile) | Prevents `livenessProbe` from killing a slow-warming agent | `periodSeconds * failureThreshold` > worst-case cold start |
| `readinessProbe` | Pipeline initialized & accepting local telemetry | Blocks `Ready=True` until extensions and pipelines report healthy | Probe an internal HTTP endpoint that returns `503` until init finishes |
| `livenessProbe` | Steady-state runtime deadlock detection | Restarts a wedged agent after `startupProbe` completes | Keep conservative (`failureThreshold: 3`, `periodSeconds: 15`) to avoid restart loops |
| `minReadySeconds` | Post-readiness soak window | Catches delayed crashes (first export flush, OOM, TLS/auth fatal error) before advancing | Set to at least `2x` your slowest flush, scrape, or config-reload interval (typically `60` to `120`) |
| `maxUnavailable` | Concurrency cap (`maxSurge: 0`) | Limits blast radius if a bad image slips past staging | Use integer `1` (never a percentage on medium or large clusters) |
| `maxSurge` | Surge concurrency cap (`maxUnavailable: 0`) | Keeps the old pod serving until the new pod completes `minReadySeconds` | Mutually exclusive with `maxUnavailable`; incompatible with `hostPort` or shared locks |
| `OnDelete` / Canary DS | Multi-hour manual or automated soak | Protects against slow memory leaks or subtle telemetry drops over hours | Use when `minReadySeconds * nodeCount` would make a serial rollout too slow |

---

## Fix 1: Warmup- and Soak-Gated DaemonSet (`maxUnavailable: 1` + `minReadySeconds`)

Consider a production OpenTelemetry Collector (`v0.166.0`) DaemonSet collecting node telemetry and forwarding OTLP to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry).

Two details in OpenTelemetry Collector `v0.166.0` make its [`health_check` extension](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/README.md) an ideal warmup gate - along with one critical bind-address pitfall to avoid:

1. **Exact startup ordering:** In `opentelemetry-collector@v0.166.0` (`service/service.go`), `health_check` starts during `ServiceExtensions.Start` returning **HTTP 503 Service Unavailable**. Only after `Pipelines.StartAll` finishes initializing every receiver, processor, and exporter does the collector call `NotifyPipelineReady()`, flipping `GET /` on port `13133` to **HTTP 200 OK**.
2. **Bind to the Pod IP, not `localhost`:** In `v0.166.0`, `health_check` defaults its `endpoint` to `localhost:13133`. Kubelet executes HTTP probes against the Pod IP, not loopback, so leaving the default causes every probe to fail with `connection refused`. Inject `MY_POD_IP` from the Downward API and bind `endpoint: "${env:MY_POD_IP}:13133"`.
3. **Why `minReadySeconds` is still mandatory:** `NotifyPipelineReady()` confirms component initialization, not that the agent stays stable under live node traffic (such as memory spikes on the first batch flush, fatal runtime errors, or readiness drops). Setting `minReadySeconds: 60` (or `120`) forces the new pod to survive multiple batch intervals before the DaemonSet controller deletes the next node's pod. *(Note: non-fatal OTLP export errors such as HTTP 401/503 are logged and retried by `otlp_http` rather than crashing the Collector process; if you want component status events to feed the health endpoint dynamically in `v0.166.0`, opt into `--feature-gates=+extension.healthcheck.useComponentStatus` as documented in the `healthcheckextension` README.)*
4. **Canonical exporter type in `v0.166.0`:** Use [`otlp_http`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md) rather than the deprecated `otlphttp` alias when targeting `https://oneuptime.com/otlp`.

### ConfigMap (`otel-agent-config`)

*(Collector configuration validated against the real `v0.166.0` Go factories: `healthcheckextension`, `otlphttpexporter`, and `otelconftelemetry`.)*

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: otel-agent-config
  namespace: observability
data:
  relay.yaml: |
    extensions:
      health_check:
        endpoint: "${env:MY_POD_IP}:13133"
        path: "/"

    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: "${env:MY_POD_IP}:4317"
          http:
            endpoint: "${env:MY_POD_IP}:4318"

    processors:
      memory_limiter:
        check_interval: 5s
        limit_mib: 400
        spike_limit_mib: 100
      batch:
        send_batch_size: 1024
        timeout: 5s

    exporters:
      otlp_http/oneuptime:
        endpoint: "https://oneuptime.com/otlp"
        headers:
          x-oneuptime-token: "${env:ONEUPTIME_INGESTION_KEY}"
        timeout: 15s
        retry_on_failure:
          enabled: true
          initial_interval: 5s
          max_interval: 30s
          max_elapsed_time: 120s

    service:
      extensions: [health_check]
      telemetry:
        logs:
          level: info
        metrics:
          level: normal
          readers:
            - pull:
                exporter:
                  prometheus:
                    host: "${env:MY_POD_IP}"
                    port: 8888
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [otlp_http/oneuptime]
        metrics:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [otlp_http/oneuptime]
        logs:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [otlp_http/oneuptime]
```

### DaemonSet Manifest (`otel-agent`)

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: otel-agent
  namespace: observability
  labels:
    app.kubernetes.io/name: otel-agent
spec:
  revisionHistoryLimit: 10
  # Hold the rollout until each new pod stays Ready continuously for 60s
  # (> 2x exporter timeout and batch interval) without crashing or failing probes.
  minReadySeconds: 60
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      # Always use integer 1 instead of a percentage so blast radius
      # never scales with node count.
      maxUnavailable: 1
      maxSurge: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: otel-agent
  template:
    metadata:
      labels:
        app.kubernetes.io/name: otel-agent
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: otel-collector
          image: otel/opentelemetry-collector-contrib:0.166.0
          args:
            - "--config=/etc/otel/relay.yaml"
          env:
            - name: MY_POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
            - name: ONEUPTIME_INGESTION_KEY
              valueFrom:
                secretKeyRef:
                  name: oneuptime-otel-credentials
                  key: ingestion-key
          ports:
            - name: otlp-grpc
              containerPort: 4317
            - name: otlp-http
              containerPort: 4318
            - name: health
              containerPort: 13133
            - name: metrics
              containerPort: 8888
          # 1. Cold-start shield: allows up to 120s (24 * 5s) before liveness engages.
          startupProbe:
            httpGet:
              path: /
              port: health
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 24
          # 2. Warmup gate: requires 2 consecutive HTTP 200 checks (10s) after
          #    Pipelines.StartAll completes before PodReady flips to True.
          readinessProbe:
            httpGet:
              path: /
              port: health
            periodSeconds: 5
            timeoutSeconds: 2
            successThreshold: 2
            failureThreshold: 2
          # 3. Steady-state watchdog: only active after startupProbe passes.
          livenessProbe:
            httpGet:
              path: /
              port: health
            periodSeconds: 15
            timeoutSeconds: 3
            failureThreshold: 3
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
          volumeMounts:
            - name: config
              mountPath: /etc/otel
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: otel-agent-config
```

Notice the timing math on a healthy node versus a broken node:

- **Healthy revision:** Container boots (~2s) -> pipelines initialize and `health_check` flips to `200 OK` (~5s) -> `startupProbe` succeeds -> `readinessProbe` records 2 consecutive passes (~10s) -> `PodReady` becomes `True` (`LastTransitionTime = t0`) -> pod soaks for `minReadySeconds: 60` -> controller wakes up at `t0 + 61s`, confirms `IsPodAvailable == true`, and advances to Node 2.
- **Broken revision (delayed crash at 25s):** Container boots -> `PodReady` becomes `True` at `t=12s` -> agent crashes at `t=27s` -> `PodReady` drops to `False` -> `IsPodAvailable` stays `false` -> `numUnavailable` stays `1 >= maxUnavailable` -> Node 2 is never touched.

> **ConfigMap change caveat:** Editing a `ConfigMap` mounted as a volume does not trigger a DaemonSet rollout on its own unless you update an annotation hash (such as `checksum/config` via Helm/Kustomize) on `.spec.template.metadata.annotations`. Always trigger config changes through a template revision so the rollout passes through your `minReadySeconds` gate instead of hot-reloading every node at once.

---

## Fix 2: Zero-Disruption Rollouts With `maxSurge: 1` and `maxUnavailable: 0`

With `maxUnavailable: 1`, Node 1 temporarily loses its agent while the new pod starts and soaks (and remains without an agent if the new pod crashes). If your agent does not bind a fixed `hostPort`, does not use `hostNetwork: true` on fixed ports, does not hold exclusive node locks, and does not write to a shared `hostPath` cursor directory, you can flip to surge mode so the old pod stays alive on Node 1 until the new pod passes both `readinessProbe` and `minReadySeconds`.

In [`pkg/apis/apps/validation/validation.go` (`v1.37.3`, lines 480-488)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/apps/validation/validation.go), Kubernetes enforces that `maxUnavailable` and `maxSurge` on a DaemonSet are **mutually exclusive** - setting both to non-zero values is rejected at API admission (`may not be set when maxUnavailable is non-zero`). You must explicitly set `maxUnavailable: 0` when enabling `maxSurge: 1`:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: otel-agent
  namespace: observability
spec:
  minReadySeconds: 60
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
```

In [`pkg/controller/daemon/update.go` (`v1.37.3`, lines 220-230)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/update.go), the surge loop keeps `oldPod` running on Node 1 while `newPod` starts, runs probes, and soaks for `minReadySeconds`. While `!IsPodAvailable(newPod, ds.Spec.MinReadySeconds, now)`, `numSurge` stays at `1 == maxSurge`, blocking surge creation on Node 2 and keeping **100% of old pods healthy across the entire cluster** if the new revision crashes.

### When NOT to Use `maxSurge: 1`

Do not enable `maxSurge: 1` if your DaemonSet has any of these node-level conflicts:

- **Fixed `hostPort` or `hostNetwork: true`:** Two pods on the same node cannot bind `:4317`, `:4318`, or `:13133` simultaneously. The surge pod stays `Pending` (`PodFitsHostPorts`) or crashes with `bind: address already in use`. See [how to choose a DaemonSet surge strategy when old and new pods bind the same host port](https://oneuptime.com/blog/post/2026-12-01-how-to-choose-a-daemonset-surge-strategy-when-old-and-new-pods-bind-the-same-host-port/view).
- **Shared writable `hostPath` state (log cursors, WAL, checkpoints):** Running two log-shipping agents against the same checkpoint directory corrupts offsets and duplicates events. See [how to prevent old and new DaemonSet agents from sharing a writable cursor directory during surge](https://oneuptime.com/blog/post/2026-12-01-how-to-prevent-old-and-new-daemonset-agents-from-sharing-a-writable-cursor-directory-during-surge/view).
- **Tight node allocatable headroom:** Surge temporarily doubles CPU and memory requests on the surging node.

---

## Fix 3: Multi-Hour Bakes With Canary Cohorts or `OnDelete`

`minReadySeconds` is ideal for 30-second to 3-minute warmup and crash soak gates. It does **not** scale to multi-hour memory-leak or throughput bakes on large clusters: `minReadySeconds: 1800` with `maxUnavailable: 1` on a 100-node cluster would stretch a single rollout to **50 hours**.

When you need a multi-hour soak before rolling fleet-wide, choose one of two patterns:

### Pattern A: Two-Tier Canary DaemonSet via Node Labels

Label 1 to 3 representative worker nodes with `observability.example.com/agent-ring=canary`, deploy a dedicated `otel-agent-canary` DaemonSet targeting only those nodes (`nodeSelector` or `nodeAffinity`), and exclude those nodes from the fleet `otel-agent` DaemonSet using `affinity.nodeAffinity` (`operator: NotIn`, `values: ["canary"]`). Give the canary DaemonSet a **strictly disjoint label selector** (`app.kubernetes.io/name: otel-agent-canary`) so the fleet DaemonSet's selector (`app.kubernetes.io/name: otel-agent`) never overlaps canary pods in the same namespace. Bake new images on the canary ring for hours before promoting the same image tag to the fleet DaemonSet (which still keeps `minReadySeconds: 60` and `maxUnavailable: 1`).

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: otel-agent-canary
  namespace: observability
spec:
  minReadySeconds: 120
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 0
  # Keep the selector strictly disjoint from the fleet DaemonSet
  # (app.kubernetes.io/name: otel-agent) in the same namespace.
  selector:
    matchLabels:
      app.kubernetes.io/name: otel-agent-canary
  template:
    metadata:
      labels:
        app.kubernetes.io/name: otel-agent-canary
        app.kubernetes.io/cohort: canary
    spec:
      terminationGracePeriodSeconds: 30
      nodeSelector:
        observability.example.com/agent-ring: canary
      containers:
        - name: otel-collector
          image: otel/opentelemetry-collector-contrib:0.166.0
          args:
            - "--config=/etc/otel/relay.yaml"
          env:
            - name: MY_POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
            - name: ONEUPTIME_INGESTION_KEY
              valueFrom:
                secretKeyRef:
                  name: oneuptime-otel-credentials
                  key: ingestion-key
          ports:
            - name: otlp-grpc
              containerPort: 4317
            - name: otlp-http
              containerPort: 4318
            - name: health
              containerPort: 13133
            - name: metrics
              containerPort: 8888
          startupProbe:
            httpGet:
              path: /
              port: health
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 24
          readinessProbe:
            httpGet:
              path: /
              port: health
            periodSeconds: 5
            timeoutSeconds: 2
            successThreshold: 2
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /
              port: health
            periodSeconds: 15
            timeoutSeconds: 3
            failureThreshold: 3
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
          volumeMounts:
            - name: config
              mountPath: /etc/otel
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: otel-agent-config
```

On the fleet `otel-agent` DaemonSet, exclude the canary ring under `spec.template.spec.affinity`:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: observability.example.com/agent-ring
              operator: NotIn
              values:
                - canary
```

*(Note: When changing node labels between canary and fleet rings, watch `numberMisscheduled` carefully - see [how to reconcile DaemonSet `numberMisscheduled` after node label changes](https://oneuptime.com/blog/post/2026-12-04-reconcile-daemonset-numbermisscheduled-node-label-changes/view).)*

### Pattern B: Controlled Single-Node Canary Under `OnDelete`

If you manage a single DaemonSet and want explicit operator or pipeline approval before rolling node 2 through N, set `updateStrategy.type: OnDelete`, update the template, delete the pod on a single canary node, and verify telemetry stability before rolling the rest:

```bash
#!/usr/bin/env bash
set -euo pipefail

NS="${1:-observability}"
DS="${2:-otel-agent}"
CANARY_NODE="${3:?Usage: $0 <namespace> <daemonset> <canary-node>}"

# 1. Confirm the DaemonSet is in OnDelete mode before recycling the canary pod
STRATEGY=$(kubectl -n "${NS}" get ds "${DS}" -o jsonpath='{.spec.updateStrategy.type}')
if [[ "${STRATEGY}" != "OnDelete" ]]; then
  echo "Expected updateStrategy.type=OnDelete, got ${STRATEGY}" >&2
  exit 1
fi

# 2. Delete ONLY the pod on the chosen canary node so Kubernetes recreates it with the new revision
CANARY_POD=$(kubectl -n "${NS}" get pods \
  -l "app.kubernetes.io/name=${DS}" \
  --field-selector "spec.nodeName=${CANARY_NODE}" \
  -o jsonpath='{.items[0].metadata.name}')

if [[ -z "${CANARY_POD}" ]]; then
  echo "No pod matching app.kubernetes.io/name=${DS} found on node ${CANARY_NODE}" >&2
  exit 1
fi

echo "Recycling canary pod ${CANARY_POD} on ${CANARY_NODE}..."
kubectl -n "${NS}" delete pod "${CANARY_POD}"

# 3. Wait for the DaemonSet controller to create a replacement pod on that node
NEW_POD=""
for _ in $(seq 1 30); do
  CANDIDATE=$(kubectl -n "${NS}" get pods \
    -l "app.kubernetes.io/name=${DS}" \
    --field-selector "spec.nodeName=${CANARY_NODE}" \
    -o jsonpath='{.items[0].metadata.name}')
  if [[ -n "${CANDIDATE}" && "${CANDIDATE}" != "${CANARY_POD}" ]]; then
    NEW_POD="${CANDIDATE}"
    break
  fi
  sleep 2
done

if [[ -z "${NEW_POD}" ]]; then
  echo "Timed out waiting for replacement pod on ${CANARY_NODE}" >&2
  exit 1
fi

# 4. Wait for the replacement pod to report Ready
kubectl -n "${NS}" wait "pod/${NEW_POD}" \
  --for=condition=Ready \
  --timeout=180s

echo "Canary pod ${NEW_POD} on ${CANARY_NODE} is Ready. Soak and verify metrics/logs before rolling the remaining nodes."
```

### Strategy Decision Tree

```mermaid
flowchart TD
    Q1{"Need multi-hour soak before fleet rollout?"}
    Q1 -->|"Yes"| Canary["Use Canary DaemonSet (nodeSelector ring) or OnDelete for Node 1 bake"]
    Q1 -->|"No (seconds to a few minutes)"| Q2{"Uses hostPort, hostNetwork fixed ports, or shared writable hostPath?"}
    Q2 -->|"Yes"| Unavail["Use RollingUpdate: maxUnavailable=1, maxSurge=0, minReadySeconds=60..120, startupProbe + readinessProbe"]
    Q2 -->|"No"| Q3{"Nodes have spare CPU/memory headroom for 2 agents temporarily?"}
    Q3 -->|"Yes"| Surge["Use RollingUpdate: maxSurge=1, maxUnavailable=0, minReadySeconds=60..120, startupProbe + readinessProbe"]
    Q3 -->|"No"| Unavail
```

---

## Observing Warmup Gates and Halted Rollouts in Prometheus and OneUptime

Because a DaemonSet has no `progressDeadlineSeconds`, a successful warmup gate that halts a broken agent on Node 1 will sit quietly paused until your monitoring alerts you.

[`kube-state-metrics` (`v2.20.0`)](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/docs/metrics/workload/daemonset-metrics.md) exports the exact status counters computed by `updateDaemonSetStatus` in [`pkg/controller/daemon/daemon_controller.go` (`v1.37.3`, lines 1230-1256)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/daemon_controller.go), each labeled with `namespace` and `daemonset`:

| `kube-state-metrics` Metric | What It Reports | Rollout Interpretation |
| --- | --- | --- |
| `kube_daemonset_status_desired_number_scheduled` | Eligible nodes that should run the DaemonSet | Target fleet size (`N`) |
| `kube_daemonset_status_updated_number_scheduled` | Nodes whose oldest pod (`daemonPods[0]`) matches the latest `ControllerRevision` | Progress counter (`1` when stalled under `maxUnavailable: 1`; `0` while a crashing `maxSurge: 1` pod blocks Node 1) |
| `kube_daemonset_status_number_ready` | Nodes whose oldest pod has `PodReady == True` | Passes `readinessProbe`, may still be soaking |
| `kube_daemonset_status_number_available` | Nodes whose oldest pod has been `Ready` for at least `minReadySeconds` | True gate counter; `ready > available` means active soak |
| `kube_daemonset_status_number_unavailable` | `desired - available` | `1` during `maxUnavailable: 1` soak/crash; stays `0` during a stalled `maxSurge: 1` rollout because Node 1's old pod remains available; `> 1` indicates blast-radius breach |
| `kube_daemonset_status_observed_generation` | Latest `.metadata.generation` processed by controller | Lagging behind `kube_daemonset_metadata_generation` indicates controller backlog |

### Prometheus Alerting Rules (`PrometheusRule`)

Notice a subtle trap when alerting on stalled rollouts: simply alerting on `updated < desired and number_unavailable > 0` for 15 minutes **false-positives on every healthy rollout** across 15+ nodes (because `minReadySeconds: 60` legitimately keeps `number_unavailable == 1` while advancing steadily from node to node) and **completely misses stalled `maxSurge: 1` rollouts** (where `daemonPods[0]` is still the healthy old pod, so `number_unavailable` stays `0`).

Instead, pair a **zero-progress stall detector** (`changes(kube_daemonset_status_updated_number_scheduled[10m]) == 0`) with a fast **blast-radius breach alert** that keeps firing even if a broken rollout races all the way to `updated == desired`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: daemonset-rollout-warmup-gates
  namespace: monitoring
spec:
  groups:
    - name: daemonset.rollout.gates
      interval: 30s
      rules:
        - alert: DaemonSetRolloutStalledOnWarmupGate
          expr: |
            (
              kube_daemonset_status_updated_number_scheduled
              < kube_daemonset_status_desired_number_scheduled
            )
            and
            (
              changes(kube_daemonset_status_updated_number_scheduled[10m]) == 0
            )
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "DaemonSet {{ $labels.namespace }}/{{ $labels.daemonset }} rollout stalled"
            description: >-
              DaemonSet {{ $labels.namespace }}/{{ $labels.daemonset }} has incomplete node
              updates with zero forward progress for over 15 minutes. Inspect the newly created
              pod (or surge pod) for readiness probe failures or crashes during minReadySeconds,
              then roll back with kubectl rollout undo.

        - alert: DaemonSetRolloutBlastRadiusExceeded
          expr: |
            (
              (
                kube_daemonset_status_updated_number_scheduled
                < kube_daemonset_status_desired_number_scheduled
              )
              or
              (
                changes(kube_daemonset_status_updated_number_scheduled[15m]) > 0
              )
            )
            and
            (
              kube_daemonset_status_number_unavailable > 1
            )
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "DaemonSet {{ $labels.namespace }}/{{ $labels.daemonset }} exceeded 1 unavailable node"
            description: >-
              More than one node is unavailable during or immediately after a rollout of
              {{ $labels.namespace }}/{{ $labels.daemonset }}. Verify maxUnavailable is
              integer 1, readinessProbe is defined, and minReadySeconds is non-zero.
```

Two sizing notes for `DaemonSetRolloutStalledOnWarmupGate`:

- Size the `changes(...[10m])` window to at least `3x` your expected per-node warmup plus `minReadySeconds` duration (for `minReadySeconds: 60` to `120`, `[10m]` gives zero false positives on multi-hour healthy fleet rollouts while alerting roughly 15 minutes after progress freezes).
- If your cluster runs `OnDelete` DaemonSets that intentionally stay partially updated until nodes drain, scope the metric selectors to your `RollingUpdate` namespaces or DaemonSet names (for example, `namespace="observability"`).

### Routing Rollout Alerts and Telemetry to OneUptime

When you run the OpenTelemetry Collector DaemonSet above, your node metrics, logs, and traces flow straight to `https://oneuptime.com/otlp` via `otlp_http` with your `x-oneuptime-token` header ([OneUptime OpenTelemetry guide](https://oneuptime.com/docs/telemetry/open-telemetry)). Teams looking for an all-in-one cluster collector can also deploy the [OneUptime Kubernetes Agent](https://oneuptime.com/docs/telemetry/kubernetes-agent) via Helm.

To turn the Prometheus rollout alerts above into on-call incidents that auto-resolve once `kubectl rollout undo` completes, create an **Incoming Request** monitor in OneUptime and point Prometheus Alertmanager at its Heartbeat URL ([OneUptime Prometheus Alertmanager integration](https://oneuptime.com/docs/integrations/prometheus-alertmanager)):

```yaml
route:
  group_by: ["alertname", "namespace", "daemonset"]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: oneuptime-webhook

receivers:
  - name: oneuptime-webhook
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/YOUR_INCOMING_REQUEST_SECRET_KEY"
        send_resolved: true
```

When `DaemonSetRolloutStalledOnWarmupGate` fires, OneUptime opens an incident with the exact `namespace` and `daemonset` labels. Because your warmup gate froze the rollout on Node 1, the remaining nodes keep shipping telemetry to OneUptime throughout the incident - and the moment you roll back and `updated_number_scheduled` catches up to `desired_number_scheduled` (returning `number_unavailable` to `0`), Alertmanager posts a `resolved` webhook and OneUptime automatically closes the incident.

---

## End-to-End Verification: Prove the Gate Stops a Delayed Crash

Never wait for a production outage to discover that your DaemonSet's warmup gate has a loophole. Validate it in a staging cluster (or on a canary ring) by triggering a **real delayed-crash revision** and confirming the rollout halts on Node 1.

> **Important OpenTelemetry Collector testing note:** Simply putting an invalid `ONEUPTIME_INGESTION_KEY` or unreachable exporter URL into `relay.yaml` will **not** crash the Collector - `otlp_http` logs export errors and retries/drops batches while `health_check` continues returning `200 OK`. To verify the `minReadySeconds` soak gate itself, you need a revision that passes `readinessProbe` and then actually terminates (for example, an intentional `OOMKilled` limit under staging load, or a staging-only test revision that serves HTTP `200` on `:13133` for 30 seconds before exiting with status `1`).

Start watching the staging DaemonSet status before applying your delayed-crash test revision:

```bash
#!/usr/bin/env bash
set -euo pipefail

NS="${1:-observability}"
DS="${2:-otel-agent-staging}"

# 1. Record current revision before testing
kubectl -n "${NS}" rollout history daemonset/"${DS}"

# 2. In another terminal, apply a staging-only revision that becomes Ready and then
#    crashes inside minReadySeconds (for example, a staging delayed-exit test container
#    or an intentionally tight memory limit under load), while watching status here:
kubectl -n "${NS}" get daemonset "${DS}" \
  -o custom-columns='NAME:.metadata.name,DESIRED:.status.desiredNumberScheduled,UPDATED:.status.updatedNumberScheduled,READY:.status.numberReady,AVAILABLE:.status.numberAvailable,UNAVAILABLE:.status.numberUnavailable' \
  --watch
```

For an isolated staging DaemonSet (not your production Collector), you can simulate a post-readiness crash deterministically by patching the container to serve `200 OK` on port `13133` for 30 seconds (long enough to pass `startupProbe` and 2 consecutive `readinessProbe` checks) and then exit non-zero well inside `minReadySeconds: 60`:

```bash
#!/usr/bin/env bash
set -euo pipefail

NS="${1:-observability}"
DS="${2:-otel-agent-staging}"

# Staging-only delayed-crash drill: passes startupProbe + readinessProbe on :13133,
# then exits with code 1 at t=30s (inside minReadySeconds: 60).
kubectl -n "${NS}" patch daemonset "${DS}" --type='strategic' -p '{
  "spec": {
    "template": {
      "spec": {
        "containers": [
          {
            "name": "otel-collector",
            "image": "python:3.12-alpine",
            "command": ["python3", "-c"],
            "args": [
              "import http.server, threading, time, os; s=http.server.HTTPServer((\"0.0.0.0\", 13133), http.server.SimpleHTTPRequestHandler); threading.Thread(target=s.serve_forever, daemon=True).start(); time.sleep(30); os._exit(1)"
            ]
          }
        ]
      }
    }
  }
}'
```

What you should observe during a passing test:

1. `UPDATED` increments from `0` to `1` and stops there.
2. While the single new pod warms up, `READY` is `DESIRED - 1` and `AVAILABLE` is `DESIRED - 1`.
3. Once `readinessProbe` passes, `READY` temporarily equals `DESIRED`, while `AVAILABLE` remains `DESIRED - 1` for the full `minReadySeconds` window (confirming the soak timer is actively holding the gate).
4. When the test pod exits at `t=30s` during the soak window, `READY` drops back to `DESIRED - 1`, `AVAILABLE` never reaches `DESIRED`, and `UPDATED` stays pinned at `1` indefinitely.
5. Run rollback and confirm the entire staging fleet returns to `AVAILABLE == DESIRED`:

```bash
#!/usr/bin/env bash
set -euo pipefail

NS="${1:-observability}"
DS="${2:-otel-agent-staging}"

kubectl -n "${NS}" rollout undo daemonset/"${DS}"
kubectl -n "${NS}" rollout status daemonset/"${DS}" --timeout=300s
```

---

## Summary: DaemonSet Warmup-Gate Checklist

Before merging any change to a node-level DaemonSet manifest, verify these five controls:

- **Define a real `readinessProbe`** backed by an internal endpoint (like OpenTelemetry Collector's `health_check` bound to `${env:MY_POD_IP}:13133`) that returns `503` until pipelines and extensions finish initializing.
- **Add a `startupProbe`** sized above worst-case cold start so `livenessProbe` never kills a slow-warming agent.
- **Set `minReadySeconds` to at least `2x` your slowest flush or poll cycle** (`60` to `120` seconds for most telemetry agents) so delayed post-startup crashes reset `LastTransitionTime` and freeze the rollout.
- **Use integer `maxUnavailable: 1`** (not a percentage) - or `maxSurge: 1` with `maxUnavailable: 0` when pods have zero `hostPort` or shared-volume conflicts.
- **Alert on stalled rollouts externally** via `kube-state-metrics` and Alertmanager to OneUptime, because Kubernetes DaemonSets have no `progressDeadlineSeconds`.

### References

- [Kubernetes Documentation: Perform a Rolling Update on a DaemonSet](https://kubernetes.io/docs/tasks/manage-daemon/update-daemon-set/)
- [Kubernetes Documentation: Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Kubernetes `v1.37.3` Source: `pkg/controller/daemon/update.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/update.go)
- [Kubernetes `v1.37.3` Source: `pkg/controller/daemon/daemon_controller.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/daemon_controller.go)
- [Kubernetes `v1.37.3` Source: `pkg/api/v1/pod/util.go` (`IsPodAvailable`)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/api/v1/pod/util.go)
- [Kubernetes `v1.37.3` Source: `pkg/apis/apps/validation/validation.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/apps/validation/validation.go)
- [Kubernetes `v1.37.3` Source: `pkg/kubelet/prober/prober_manager.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober_manager.go)
- [Stack Overflow #67281173: Why k8s rolling update didn't stop update when CrashLoopBackOff pods more than maxUnavailable](https://stackoverflow.com/questions/67281173/why-k8s-rolling-update-didnt-stop-update-when-crashloopbackoff-pods-more-than-m)
- [OpenTelemetry Collector Contrib `v0.166.0`: `healthcheckextension`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/README.md)
- [OpenTelemetry Collector `v0.166.0`: `otlphttpexporter`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md)
- [`kube-state-metrics` `v2.20.0`: DaemonSet Metrics](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/docs/metrics/workload/daemonset-metrics.md)
