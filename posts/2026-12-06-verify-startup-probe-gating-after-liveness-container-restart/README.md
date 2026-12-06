# How to Verify Startup-Probe Gating After a Liveness-Triggered Container Restart

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Liveness Probe, Startup Probes, Kubelet, SRE, Observability, Troubleshooting

Description: Verify that Kubernetes startup probes re-gate liveness and readiness checks after a liveness-triggered restart, diagnose kubelet issue #141155, and run an automated harness.

Your slow-starting service boots cleanly on initial deployment. The `startupProbe` shields it for two minutes while it hydrates caches, loads model weights, or runs schema checks, and only after `/startup` succeeds do `livenessProbe` and `readinessProbe` kick in. Hours later, a transient deadlock triggers a liveness probe failure and kubelet restarts the container. Instead of getting its warmup window back, the replacement container starts receiving `/livez` and `/readyz` traffic immediately - before `/startup` has succeeded once - killing the process mid-boot and throwing the pod into `CrashLoopBackOff`.

If you have seen this on Kubernetes `v1.35`, `v1.36`, or `v1.37`, you are not imagining things, and it is not always a probe misconfiguration. In [kubernetes/kubernetes#141155](https://github.com/kubernetes/kubernetes/issues/141155), a kubelet regression introduced alongside the `ChangeContainerStatusOnKubeletRestart` feature gate (`Deprecated`, `Default: false` in Kubernetes `v1.35`) lets a replacement container inherit `status.containerStatuses[].started = true` from the container that was just killed. Because kubelet's `liveness` and `readiness` workers gate themselves on that boolean, both probes can fire against the new container before `startupProbe` runs.

This guide walks through how kubelet's probe workers actually enforce startup gating in upstream source code, why issue `#141155` breaks it, how to tell a kubelet regression apart from a bad probe spec, and how to prove empirically whether any cluster enforces startup-probe gating across a liveness-triggered restart.

---

## How Kubelet Gates Probes Across a Container Restart

According to the [Kubernetes probe lifecycle documentation](https://kubernetes.io/docs/concepts/workloads/pods/probes/), if a container defines a `startupProbe`, all other probes (`livenessProbe` and `readinessProbe`) must remain disabled until the startup probe succeeds. That guarantee applies not only to the first container instance in a pod, but to every replacement container created after a restart.

Under the hood, kubelet implements this guarantee across three collaborating components (all line numbers below are verified against [`kubernetes/kubernetes` tag `v1.37.3`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go)):

1. **Independent Probe Workers (`pkg/kubelet/prober/prober_manager.go`)**: When `AddPod` registers a pod, kubelet spawns up to three separate goroutines per container - one each for `startup`, `readiness`, and `liveness` - each ticking independently on its own `time.NewTicker(PeriodSeconds)`.
2. **Per-ContainerID Results Managers (`pkg/kubelet/prober/results/results_manager.go`)**: Kubelet keeps three in-memory maps (`startupManager`, `readinessManager`, and `livenessManager`) keyed by `kubecontainer.ContainerID`.
3. **Pod Status Gate (`pkg/kubelet/prober/worker.go` and `pkg/kubelet/prober/prober_manager.go`)**: Before executing a probe, every worker reads the pod's cached `v1.ContainerStatus` from `statusManager` and checks two fields: `c.ContainerID` (to detect restarts) and `c.Started` (a `*bool` pointer that controls gating).

Here is the exact gating logic inside `worker.doProbe` ([`pkg/kubelet/prober/worker.go`, lines 330-346](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go)):

```go
// Probe disabled for InitialDelaySeconds.
if int32(time.Since(c.State.Running.StartedAt.Time).Seconds()) < w.spec.InitialDelaySeconds {
    return true
}

if c.Started != nil && *c.Started {
    // Stop probing for startup once container has started.
    // we keep it running to make sure it will work for restarted container.
    if w.probeType == startup {
        return true
    }
} else {
    // Disable other probes until container has started.
    if w.probeType != startup {
        return true
    }
}
```

Notice two crucial details that drive everything that happens during a restart:

- **Workers survive container restarts.** When a `startup` probe succeeds (or fails at `failureThreshold`), or when a `liveness` probe fails at `failureThreshold`, the worker sets `w.onHold = true` (`worker.go`, lines 381-391) instead of exiting. It stays parked until `c.ContainerID` changes (`w.containerID.String() != c.ContainerID` at line 250), at which point it drops the old `ContainerID`, writes `w.initialValue` for the new `ContainerID`, and clears `w.onHold = false`.
- **Every worker trusts `c.Started` from `statusManager`.** If `c.Started` is `true` on the replacement container, the `startup` worker skips probing (line 338), while the `liveness` and `readiness` workers walk straight past the gate at line 341 and hit the container immediately.

### Probe Worker Gating Matrix

| Probe Worker | `initialValue` Seeded on New `ContainerID` | When `c.Started == nil` or `false` | When `c.Started == true` | Sets `w.onHold = true` When | Effect on `statusManager` / Runtime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `startup` | `results.Unknown` | Executes `startupProbe` every `periodSeconds` | Returns early without probing | `Success` (at `successThreshold`) or `Failure` (at `failureThreshold`) | `Success` sets `Started=true`; `Failure` kills container |
| `liveness` | `results.Success` | Gated (returns early without probing) | Executes `livenessProbe` every `periodSeconds` | `Failure` (at `failureThreshold`) | `Failure` triggers `SyncPod` kill and restart |
| `readiness` | `results.Failure` | Gated (returns early; `Ready` stays `false`) | Executes `readinessProbe` (and receives `manualTriggerCh`) | Never holds on failure (keeps polling) | `Success` sets `Ready=true`; `Failure` removes pod from Endpoints |

The state diagram below contrasts the expected lifecycle after a liveness-triggered restart with the broken transition where `Started=true` leaks into the replacement container:

```mermaid
stateDiagram-v2
    [*] --> InitialBoot: Container 1 created (ContainerID=aaa)
    InitialBoot --> SteadyState: startupProbe succeeds (Started=true)
    SteadyState --> LivenessFailed: livenessProbe hits failureThreshold
    LivenessFailed --> KillAndRecreate: SyncPod kills aaa and starts bbb

    KillAndRecreate --> ExpectedGating: Fixed kubelet (ContainerID mismatch)
    ExpectedGating --> ReplacementWarmup: Started=false, Ready=false
    ReplacementWarmup --> ReplacementHealthy: startupProbe passes on bbb (Started=true)
    ReplacementHealthy --> SteadyState: liveness and readiness resume

    KillAndRecreate --> BrokenInheritance: Bug #141155 (Name match only)
    BrokenInheritance --> PrematureProbes: Started=true inherited from aaa
    PrematureProbes --> LivenessDeathSpiral: liveness runs before startup and kills bbb
    PrematureProbes --> LateReset: startup worker eventually writes Unknown (Started=false)
    LateReset --> ReplacementWarmup
```

---

## Root Cause of Kubernetes Issue #141155

Why would a brand-new replacement container ever show up with `Started=true`? Tracing the exact call path in `v1.37.3` reveals a clean, deterministic five-step chain.

### Step 1: `SyncPod` kills and recreates the container in one pass

When `liveness` fails on Container #1 (`containerd://aaa`), `worker.doProbe` calls `livenessManager.Set("aaa", results.Failure, pod)` and notifies kubelet's sync loop (`pkg/kubelet/kubelet.go`, line 2809). Inside `kubeGenericRuntimeManager.computePodActions` ([`pkg/kubelet/kuberuntime/kuberuntime_manager.go`, lines 1447-1477](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go)), kubelet sees the liveness failure and schedules **both** actions inside the same `SyncPod` invocation:

- Adds `containerd://aaa` to `changes.ContainersToKill` (killed in Step 3, lines 1620-1629).
- Appends the container index to `changes.ContainersToStart` (replacement `containerd://bbb` created and started in Step 9, lines 1954-1955).

Because Container #1 was still running at the start of `syncPod`, `statusManager` never recorded an intermediate non-running status with `Started=false`. Its cached `oldPodStatus` still holds `{Name: "app", ContainerID: "containerd://aaa", Started: true}`.

### Step 2: `convertToAPIContainerStatuses` copies `Started` by container name alone

On the next pod sync after Container #2 (`containerd://bbb`) starts running, `generateAPIPodStatus` calls `convertToAPIContainerStatuses` ([`pkg/kubelet/kubelet_pods.go`, lines 2703-2710](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet_pods.go)):

```go
status := convertContainerStatus(cStatus, oldStatusPtr)
if !utilfeature.DefaultFeatureGate.Enabled(features.ChangeContainerStatusOnKubeletRestart) {
    if cStatus.State == kubecontainer.ContainerStateRunning {
        if oldStatus, ok := oldStatuses[status.Name]; ok && oldStatus.Started != nil {
            status.Started = oldStatus.Started
        }
    }
}
```

In Kubernetes `v1.35`, the feature gate `ChangeContainerStatusOnKubeletRestart` was introduced as `Deprecated` with `Default: false` (keeping `Default: true` only for emulated pre-1.35 versions; [`pkg/features/kube_features.go`, lines 1407-1410](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/features/kube_features.go)). The code above was added so a kubelet restart would not wipe `Started=true` on already-running containers. The flaw is obvious once you see it: `oldStatuses[status.Name]` looks up the previous container by **container name** without checking whether `oldStatus.ContainerID == status.ContainerID`. Replacement container `containerd://bbb` inherits `Started=true` directly from dead container `containerd://aaa`.

### Step 3: `isContainerStarted` trusts the inherited `Started=true`

Immediately afterward, `generateAPIPodStatus` calls `kl.probeManager.UpdatePodStatus(ctx, pod, s)`, which runs `isContainerStarted` ([`pkg/kubelet/prober/prober_manager.go`, lines 287-308](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober_manager.go)):

```go
func (m *manager) isContainerStarted(logger klog.Logger, pod *v1.Pod, containerStatus *v1.ContainerStatus) bool {
    if containerStatus.State.Running == nil {
        return false
    }

    if result, ok := m.startupManager.Get(kubecontainer.ParseContainerID(logger, containerStatus.ContainerID)); ok {
        return result == results.Success
    }

    if !utilfeature.DefaultFeatureGate.Enabled(features.ChangeContainerStatusOnKubeletRestart) && containerStatus.Started != nil && *containerStatus.Started {
        return true
    }

    if _, exists := m.getWorker(pod.UID, containerStatus.Name, startup); exists {
        return false
    }

    return true
}
```

Because the `startup` worker has not ticked yet for `containerd://bbb`, `m.startupManager.Get("bbb")` misses (`ok == false`). Execution falls straight into line 296, sees `containerStatus.Started == true` (just copied from `containerd://aaa`), and returns **`true`**.

### Step 4: `UpdatePodStatus` unlocks readiness immediately

Look at what happens right below `isContainerStarted` in `UpdatePodStatus` (`prober_manager.go`, lines 347-370):

- Because `started` is `true`, kubelet does **not** skip the readiness block.
- If the container defines a `readinessProbe`, kubelet pushes into `w.manualTriggerCh` to force an **immediate** readiness probe run without even waiting for the readiness ticker.
- If the container has **no** `readinessProbe` (only `startupProbe` + `livenessProbe`), `ready = !exists` evaluates to **`true`**, marking the replacement container `Ready=true` and admitting live Service traffic while the process is still booting.

### Step 5: Independent probe tickers race during the stale `Started=true` window

Until the `startup` worker finishes its current `periodSeconds` sleep, notices the new `ContainerID`, calls `startupManager.Set("bbb", results.Unknown, pod)`, and kubelet's sync loop calls `statusManager.SetContainerStartup(..., false)` (`kubelet.go`, lines 2822-2824), the pod status keeps publishing `Started=true` for `containerd://bbb`.

During that entire window - which can last up to a full `startupProbe.periodSeconds` (10 to 30 seconds in real workloads) - the `liveness` and `readiness` workers tick, reset `w.onHold = false` on the new `ContainerID`, see `c.Started == true`, and execute probes against the uninitialized replacement container.

```mermaid
sequenceDiagram
    participant L as Liveness Worker (1s)
    participant K as Kubelet SyncPod / ProbeManager
    participant S as StatusManager
    participant R as Readiness Worker (1s)
    participant ST as Startup Worker (10s)

    L->>K: livenessManager.Set(aaa, Failure)
    K->>K: Kill aaa and Start bbb in one SyncPod
    K->>K: convertToAPIContainerStatuses(bbb)
    Note over K,S: Bug #141155 - copies Started=true from aaa (name match only)
    K->>K: isContainerStarted(bbb) misses startupManager, returns true
    K-->>R: UpdatePodStatus pushes manualTriggerCh
    K->>S: SetPodStatus(bbb, Started=true)
    R->>R: Sees new ID bbb and Started=true, probes /readyz early
    L->>L: Next 1s tick sees bbb, onHold=false, Started=true, probes /livez early
    Note over L: If /livez fails, kills bbb before startup ever runs
    ST->>ST: Later 10s tick sees bbb, writes Unknown to startupManager
    ST->>S: SetContainerStartup(bbb, false) finally closes gate
```

### The Upstream Fix (PR #141342) and Version Exposure

[Pull request `kubernetes/kubernetes#141342`](https://github.com/kubernetes/kubernetes/pull/141342) fixes this in `pkg/kubelet/kubelet_pods.go` by scoping `Started` inheritance to the exact same `ContainerID`:

```go
if !utilfeature.DefaultFeatureGate.Enabled(features.ChangeContainerStatusOnKubeletRestart) {
    if cStatus.State == kubecontainer.ContainerStateRunning {
        if oldStatus, ok := oldStatuses[status.Name]; ok && oldStatus.Started != nil {
            // A kubelet restart loses in-memory probe results, so preserve Started
            // for the same container. A replacement must pass its own startup probe.
            // See https://github.com/kubernetes/kubernetes/issues/141155
            if oldStatus.ContainerID == status.ContainerID {
                status.Started = oldStatus.Started
            }
        }
    }
}
```

A related follow-up, [issue `#141473`](https://github.com/kubernetes/kubernetes/issues/141473), covered the readiness-only equivalent when both the container and kubelet restart while the API server status is outdated, and was resolved in `v1.38` (`master`) via [PR `#141487`](https://github.com/kubernetes/kubernetes/pull/141487).

Because the PR `#141342` cherry-picks targeting `v1.37` (`#142041`), `v1.36` (`#142042`), and `v1.35` (`#142043`) are tracked separately from `master` (and remain unmerged as of `v1.37.3`, `v1.36.7`, and `v1.35.11`), always verify your actual node kubelet version empirically rather than assuming a patch release contains the fix.

### Kubernetes Version Exposure Matrix (Verified Against Upstream Source Tags)

| Kubernetes Branch / Tag | `ChangeContainerStatusOnKubeletRestart` Default | `ContainerID` Guard Present in `kubelet_pods.go` | Exposed to `#141155` by Default? |
| :--- | :--- | :--- | :--- |
| `<= v1.34.13` | Gate not present (pre-1.35 behavior) | N/A (`Started` not copied across restarts) | No |
| `v1.35.0` - `v1.35.11` | `false` (`Deprecated`) | No (absent in `v1.35.11` source) | Yes (unless backport `#142043` merged in later patch) |
| `v1.36.0` - `v1.36.7` | `false` (`Deprecated`) | No (absent in `v1.36.7` source) | Yes (unless backport `#142042` merged in later patch) |
| `v1.37.0` - `v1.37.3` | `false` (`Deprecated`) | No (absent in `v1.37.3` source) | Yes (unless backport `#142041` merged in later patch) |
| `v1.38+` (`master`) | `false` (`Deprecated`) | Yes (merged via PR `#141342`) | No |

---

## Diagnostic Decision Tree: Kubelet Bug vs. Probe Misconfiguration

Before blaming kubelet, rule out configuration errors that produce identical symptoms on any Kubernetes version. Use this decision tree whenever a restarted container dies again during warmup:

```mermaid
flowchart TD
    A["Replacement container killed or receives traffic too early"] --> B{"Did app logs record /livez or /readyz BEFORE first /startup 200 on new boot?"}
    B -->|Yes| C{"Was containerStatuses.started=true right after containerID changed?"}
    C -->|Yes| D["Kubelet #141155 stale Started inheritance"]
    C -->|No| E{"Does the container actually define a startupProbe in pod.spec?"}
    E -->|No| F["Missing startupProbe: add startupProbe instead of relying on initialDelaySeconds"]
    E -->|Yes| G["External client or Service traffic hitting probe path, not kubelet"]
    B -->|No| H{"Did /startup return HTTP 200 before caches or warmup completed?"}
    H -->|Yes| I["Premature /startup 200: gate /startup on real initialization state"]
    H -->|No| J{"Check lastState.terminated.reason and Events"}
    J -->|Startup probe failed| K["startupProbe budget too small: increase failureThreshold * periodSeconds"]
    J -->|OOMKilled Exit 137| L["Memory spike during cold boot: increase memory limits or tune heap"]
    J -->|Error or CrashLoopBackOff| M["Process exited on its own during boot; inspect kubectl logs --previous"]
```

### Symptom-to-Root-Cause Quick Reference

| Observable Symptom After Liveness Restart | Most Likely Root Cause | Where to Confirm |
| :--- | :--- | :--- |
| `started: true` immediately after `containerID` changes, before `startupProbe` passes | Kubelet issue `#141155` | `kubectl get pod -o jsonpath` + app probe access logs |
| `Warning Unhealthy: Liveness probe failed` timestamp earlier than first `/startup` `200` on new PID/boot | Kubelet issue `#141155` or missing `startupProbe` | Correlate `kubectl get events` with container boot log |
| `Warning Unhealthy: Startup probe failed` followed by `Killing` | `startupProbe` budget (`failureThreshold * periodSeconds`) shorter than post-crash cold recovery | `kubectl describe pod` Events section |
| `/startup` returns `200` within 1s, then `/livez` fails 10s later | Startup endpoint checks socket bind only, not warm state | App HTTP access logs ordered by boot ID |
| `lastState.terminated.reason: OOMKilled`, `exitCode: 137` with no `Unhealthy` event | Memory exhaustion during restart warmup | `kubectl get pod -o jsonpath='{.status.containerStatuses[0].lastState}'` |
| Replacement container receives live Service traffic while `/startup` still returns `503` | Kubelet `#141155` with no `readinessProbe` (sets `Ready=true` when `Started=true`) | `kubectl get endpoints` + ingress/app logs |

---

## Empirical Verification Harness: Prove Gating on Any Cluster

Never rely on version strings alone - cloud providers backport kubelet patches on their own schedules. Instead, run a self-contained verification pod that forces a real liveness-triggered restart and records every single probe hit across both container instances.

### Design Choices That Make This Test Reliable

1. **Zero custom Docker image required**: The probe recorder uses only the Python standard library (`http.server`, `json`, `pathlib`, `signal`, `uuid`) mounted from a `ConfigMap` into `python:3.12-slim`.
2. **Pod-scoped `emptyDir` audit log (`/state/probes.jsonl`)**: Survives container replacement inside the same pod, recording each boot's monotonic `boot_index`, unique `boot_id`, PID, timestamp, probe path, and HTTP status.
3. **Asymmetric probe periods (`startupProbe.periodSeconds: 10` vs. `livenessProbe`/`readinessProbe.periodSeconds: 1`)**: Mirrors the upstream Node Conformance test added in PR `#141342`. A 10-second startup period creates a wide, deterministic window so an affected kubelet's 1-second liveness and readiness workers will reliably expose any stale `Started=true` inheritance instead of slipping past by timing luck.
4. **Non-destructive default mode (`FAIL_LIVEZ_DURING_WARMUP=false`)**: On `boot_index >= 2`, `/livez` logs `detail: "premature-hit-during-warmup"` and returns `200` so the replacement container stays running while your CI script pulls `/state/probes.jsonl` via `kubectl exec`. Flip `FAIL_LIVEZ_DURING_WARMUP=true` if you also want to observe the restart death spiral directly.

### Step 1: Deploy the Probe-Recorder ConfigMap and Pod

Save the following manifest as `verify-startup-gating.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: probe-gating-verifier
data:
  probe_recorder.py: |
    #!/usr/bin/env python3
    """Minimal HTTP probe recorder that persists probe events across container restarts."""

    from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
    from pathlib import Path
    import json
    import os
    import signal
    import threading
    import time
    import uuid

    STATE_DIR = Path(os.environ.get("STATE_DIR", "/state"))
    PORT = int(os.environ.get("PORT", "8080"))
    INITIAL_WARMUP_SECONDS = float(os.environ.get("INITIAL_WARMUP_SECONDS", "0"))
    REPLACEMENT_WARMUP_SECONDS = float(os.environ.get("REPLACEMENT_WARMUP_SECONDS", "25"))
    FAIL_LIVEZ_DURING_WARMUP = os.environ.get("FAIL_LIVEZ_DURING_WARMUP", "false").lower() == "true"

    STATE_DIR.mkdir(parents=True, exist_ok=True)
    BOOT_COUNTER_FILE = STATE_DIR / "boot_count"
    LOG_FILE = STATE_DIR / "probes.jsonl"

    log_lock = threading.Lock()

    def next_boot_index() -> int:
        current = 0
        if BOOT_COUNTER_FILE.exists():
            raw = BOOT_COUNTER_FILE.read_text(encoding="utf-8").strip()
            if raw.isdigit():
                current = int(raw)
        updated = current + 1
        BOOT_COUNTER_FILE.write_text(f"{updated}\n", encoding="utf-8")
        return updated

    BOOT_INDEX = next_boot_index()
    BOOT_ID = f"boot-{BOOT_INDEX}-{uuid.uuid4().hex[:8]}"
    BOOT_MONOTONIC = time.monotonic()
    WARMUP_SECONDS = INITIAL_WARMUP_SECONDS if BOOT_INDEX == 1 else REPLACEMENT_WARMUP_SECONDS
    FAIL_LIVENESS = threading.Event()

    def record_event(event: str, path: str = "", status: int = 0, detail: str = "") -> None:
        now = time.time()
        entry = {
            "ts": time.strftime("%Y-%m-%dT%H:%M:%S", time.gmtime(now)) + f".{int((now % 1) * 1000):03d}Z",
            "boot_index": BOOT_INDEX,
            "boot_id": BOOT_ID,
            "pid": os.getpid(),
            "uptime_s": round(time.monotonic() - BOOT_MONOTONIC, 3),
            "event": event,
            "path": path,
            "status": status,
            "detail": detail,
        }
        line = json.dumps(entry, separators=(",", ":"))
        with log_lock:
            with LOG_FILE.open("a", encoding="utf-8") as fh:
                fh.write(line + "\n")
                fh.flush()
        print(line, flush=True)

    class ProbeHandler(BaseHTTPRequestHandler):
        def log_message(self, format: str, *args) -> None:
            return

        def _reply(self, status: int, body: dict) -> None:
            payload = json.dumps(body).encode("utf-8")
            self.send_response(status)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(payload)))
            self.end_headers()
            self.wfile.write(payload)

        def _warmed_up(self) -> bool:
            return (time.monotonic() - BOOT_MONOTONIC) >= WARMUP_SECONDS

        def do_GET(self) -> None:
            warmed = self._warmed_up()

            if self.path == "/startup":
                status = 200 if warmed else 503
                detail = "warmed" if warmed else f"warming ({WARMUP_SECONDS}s)"
                record_event("probe", "/startup", status, detail)
                self._reply(status, {"boot_id": BOOT_ID, "boot_index": BOOT_INDEX, "ok": warmed})
                return

            if self.path == "/livez":
                if FAIL_LIVENESS.is_set():
                    status, detail = 500, "forced-liveness-failure"
                elif not warmed and FAIL_LIVEZ_DURING_WARMUP:
                    status, detail = 503, "not-warmed-yet"
                elif not warmed:
                    status, detail = 200, "premature-hit-during-warmup"
                else:
                    status, detail = 200, "alive"
                record_event("probe", "/livez", status, detail)
                self._reply(status, {"boot_id": BOOT_ID, "boot_index": BOOT_INDEX, "detail": detail})
                return

            if self.path == "/readyz":
                status = 200 if (warmed and not FAIL_LIVENESS.is_set()) else 503
                detail = "ready" if status == 200 else "not-ready"
                record_event("probe", "/readyz", status, detail)
                self._reply(status, {"boot_id": BOOT_ID, "boot_index": BOOT_INDEX, "detail": detail})
                return

            self._reply(404, {"error": "not found"})

        def do_POST(self) -> None:
            if self.path == "/admin/fail-liveness":
                FAIL_LIVENESS.set()
                record_event("control", "/admin/fail-liveness", 200, "liveness-poisoned")
                self._reply(200, {"boot_id": BOOT_ID, "fail_liveness": True})
                return

            self._reply(404, {"error": "not found"})

    def main() -> None:
        server = ThreadingHTTPServer(("0.0.0.0", PORT), ProbeHandler)

        def handle_term(signum, _frame) -> None:
            def _shutdown() -> None:
                record_event("signal", "", 0, f"received-signal-{signum}")
                server.shutdown()

            threading.Thread(target=_shutdown, daemon=True).start()

        record_event("boot", "", 0, f"warmup={WARMUP_SECONDS}s")
        signal.signal(signal.SIGTERM, handle_term)
        signal.signal(signal.SIGINT, handle_term)
        try:
            server.serve_forever()
        finally:
            server.server_close()

    if __name__ == "__main__":
        main()
---
apiVersion: v1
kind: Pod
metadata:
  name: probe-gating-verifier
  labels:
    app: probe-gating-verifier
spec:
  restartPolicy: Always
  terminationGracePeriodSeconds: 2
  volumes:
    - name: scripts
      configMap:
        name: probe-gating-verifier
        defaultMode: 0555
    - name: state
      emptyDir: {}
  containers:
    - name: app
      image: python:3.12-slim
      command: ["python3", "/scripts/probe_recorder.py"]
      ports:
        - name: http
          containerPort: 8080
      env:
        - name: STATE_DIR
          value: /state
        - name: INITIAL_WARMUP_SECONDS
          value: "0"
        - name: REPLACEMENT_WARMUP_SECONDS
          value: "25"
        - name: FAIL_LIVEZ_DURING_WARMUP
          value: "false"
      volumeMounts:
        - name: scripts
          mountPath: /scripts
          readOnly: true
        - name: state
          mountPath: /state
      startupProbe:
        httpGet:
          path: /startup
          port: http
        periodSeconds: 10
        failureThreshold: 30
      livenessProbe:
        httpGet:
          path: /livez
          port: http
        periodSeconds: 1
        failureThreshold: 1
      readinessProbe:
        httpGet:
          path: /readyz
          port: http
        periodSeconds: 1
        failureThreshold: 1
```

### Step 2: Save the Invariant Checker (`verify_gating.py`)

This script inspects `/state/probes.jsonl` and fails with exit code `1` if any replacement container (`boot_index >= 2`) receives `/livez` or `/readyz` before its own `/startup` probe returns `200`:

```python
#!/usr/bin/env python3
"""Verify that startupProbe strictly gates livenessProbe and readinessProbe after restart."""

import json
import sys
from pathlib import Path


def check_log(path: Path) -> int:
    if not path.exists():
        print(f"ERROR: probe log not found at {path}", file=sys.stderr)
        return 2

    events = []
    for line_no, raw in enumerate(path.read_text(encoding="utf-8").splitlines(), start=1):
        raw = raw.strip()
        if not raw:
            continue
        try:
            events.append(json.loads(raw))
        except json.JSONDecodeError as exc:
            print(f"ERROR: invalid JSON on line {line_no}: {exc}", file=sys.stderr)
            return 2

    boots = {}
    for idx, ev in enumerate(events, start=1):
        if not isinstance(ev, dict) or "boot_index" not in ev:
            print(f"ERROR: event #{idx} missing required 'boot_index' field", file=sys.stderr)
            return 2
        boots.setdefault(ev["boot_index"], []).append(ev)

    if 1 not in boots or 2 not in boots:
        print(
            f"ERROR: expected at least 2 container boots, found boot indexes {sorted(boots)}",
            file=sys.stderr,
        )
        return 2

    violations = []
    for boot_index in sorted(idx for idx in boots if idx >= 2):
        startup_passed = False
        startup_probes = 0
        for ev in boots[boot_index]:
            if ev.get("event") != "probe":
                continue
            p = ev.get("path")
            st = ev.get("status")
            if p == "/startup":
                startup_probes += 1
                if st == 200:
                    startup_passed = True
            elif p in ("/livez", "/readyz") and not startup_passed:
                violations.append(
                    f"VIOLATION boot_index={boot_index} ({ev['boot_id']}): "
                    f"{p} returned {st} at {ev['ts']} (uptime={ev['uptime_s']}s) "
                    f"BEFORE /startup succeeded (startup_probes_seen={startup_probes})"
                )

        if startup_probes == 0:
            violations.append(
                f"VIOLATION boot_index={boot_index}: zero /startup probes recorded"
            )
        elif not startup_passed:
            violations.append(
                f"VIOLATION boot_index={boot_index}: /startup never returned 200 "
                f"(saw {startup_probes} probe(s))"
            )

    if violations:
        print("STARTUP-PROBE GATING CHECK: FAILED")
        for v in violations:
            print("  -", v)
        return 1

    print(f"STARTUP-PROBE GATING CHECK: PASSED across boots {sorted(boots)}")
    for boot_index in sorted(boots):
        probe_seq = [
            f"{e['path']}:{e['status']}"
            for e in boots[boot_index]
            if e.get("event") == "probe"
        ]
        print(f"  boot_index={boot_index}: {' -> '.join(probe_seq)}")
    return 0


if __name__ == "__main__":
    target = Path(sys.argv[1]) if len(sys.argv) > 1 else Path("/state/probes.jsonl")
    sys.exit(check_log(target))
```

### Step 3: Run the Automated End-to-End Cluster Harness (`verify-startup-gating.sh`)

Run this script against any cluster (staging, canary node pool, or post-upgrade CI gate). It checks both the Kubernetes API status (`started` and `ready` right after `containerID` flips) and the ground-truth probe audit log inside `/state/probes.jsonl`:

```bash
#!/usr/bin/env bash
set -euo pipefail

NAMESPACE="${NAMESPACE:-default}"
POD="probe-gating-verifier"
MANIFEST="${MANIFEST:-verify-startup-gating.yaml}"
TMP_LOG="$(mktemp)"

cleanup() {
  rm -f "$TMP_LOG"
  kubectl -n "$NAMESPACE" delete -f "$MANIFEST" --ignore-not-found >/dev/null 2>&1 || true
}
trap cleanup EXIT

echo "[1/6] Deploying $POD in namespace $NAMESPACE..."
kubectl -n "$NAMESPACE" apply -f "$MANIFEST" >/dev/null

echo "[2/6] Waiting for initial container (boot 1) to become started=true and ready=true..."
kubectl -n "$NAMESPACE" wait "pod/$POD" \
  --for=jsonpath='{.status.containerStatuses[0].started}'=true \
  --timeout=120s >/dev/null
kubectl -n "$NAMESPACE" wait "pod/$POD" \
  --for=condition=Ready \
  --timeout=120s >/dev/null

FIRST_ID="$(kubectl -n "$NAMESPACE" get pod "$POD" -o jsonpath='{.status.containerStatuses[0].containerID}')"
echo "      Initial containerID: $FIRST_ID"
sleep 2

echo "[3/6] Poisoning /livez on boot 1 to force a liveness-triggered restart..."
kubectl -n "$NAMESPACE" exec "$POD" -- python3 -c \
  "import urllib.request; urllib.request.urlopen(urllib.request.Request('http://127.0.0.1:8080/admin/fail-liveness', method='POST')).read()"

echo "[4/6] Waiting for replacement containerID..."
SECOND_ID="$FIRST_ID"
for _ in $(seq 1 300); do
  SECOND_ID="$(kubectl -n "$NAMESPACE" get pod "$POD" -o jsonpath='{.status.containerStatuses[0].containerID}')"
  if [[ -n "$SECOND_ID" && "$SECOND_ID" != "$FIRST_ID" ]]; then
    break
  fi
  sleep 0.2
done

if [[ "$SECOND_ID" == "$FIRST_ID" || -z "$SECOND_ID" ]]; then
  echo "ERROR: container did not restart within timeout" >&2
  exit 2
fi
echo "      Replacement containerID: $SECOND_ID"

echo "[5/6] Sampling API status during replacement warmup window (10s)..."
STATUS_VIOLATION=0
for i in $(seq 1 10); do
  SNAP="$(kubectl -n "$NAMESPACE" get pod "$POD" \
    -o jsonpath='started={.status.containerStatuses[0].started} ready={.status.containerStatuses[0].ready} restarts={.status.containerStatuses[0].restartCount}')"
  echo "      sample $i: $SNAP"
  if [[ "$SNAP" == *"started=true"* ]]; then
    STATUS_VIOLATION=1
  fi
  sleep 1
done

echo "[6/6] Waiting for replacement container warmup (25s) to finish and auditing /state/probes.jsonl..."
kubectl -n "$NAMESPACE" wait "pod/$POD" \
  --for=condition=Ready \
  --timeout=90s >/dev/null

kubectl -n "$NAMESPACE" exec "$POD" -- cat /state/probes.jsonl > "$TMP_LOG"

LOG_RC=0
python3 verify_gating.py "$TMP_LOG" || LOG_RC=$?

if [[ "$STATUS_VIOLATION" -ne 0 ]]; then
  echo "API STATUS CHECK: FAILED (observed started=true during replacement warmup)" >&2
  exit 1
fi

exit "$LOG_RC"
```

### Local Verification Results vs. Live Cluster Execution

To make sure the probe-recorder server and invariant checker behave accurately before deploying them to a cluster, both `probe_recorder.py` and `verify_gating.py` were executed locally against real HTTP requests, `SIGTERM` shutdowns, and a shared `STATE_DIR` across two boots, and the YAML manifests and Bash harness were syntax-checked locally. (Actually reproducing kubelet's status inheritance requires running the manifest above against a live Kubernetes node.)

On a **compliant cluster** (Kubernetes `<= v1.34`, `v1.38+`, or a patched node), `verify_gating.py` exits `0`:

```text
STARTUP-PROBE GATING CHECK: PASSED across boots [1, 2]
  boot_index=1: /startup:200 -> /livez:200 -> /readyz:200 -> /livez:500
  boot_index=2: /startup:503 -> /startup:200 -> /livez:200 -> /readyz:200
```

On an **affected cluster hitting `#141155`** (unpatched Kubernetes `v1.35` - `v1.37`), `verify_gating.py` exits `1` and pinpoints the exact premature requests:

```text
STARTUP-PROBE GATING CHECK: FAILED
  - VIOLATION boot_index=2 (boot-2-e2b009ea): /livez returned 200 at 2026-12-06T22:37:03.265Z (uptime=0.052s) BEFORE /startup succeeded (startup_probes_seen=0)
  - VIOLATION boot_index=2 (boot-2-e2b009ea): /readyz returned 503 at 2026-12-06T22:37:03.266Z (uptime=0.053s) BEFORE /startup succeeded (startup_probes_seen=0)
```

### Lightweight Air-Gapped Alternative (BusyBox `exec` Probe)

If your cluster cannot pull `python:3.12-slim` or only allows a minimal BusyBox utility image, you can use the `exec`-probe pattern from the upstream `#141155` reproducer and `#141342` Node Conformance test. Any file touched at `/state/liveness-ran-on-replacement` or `/state/readiness-ran-on-replacement` while `startupProbe` is still failing proves the kubelet broke gating:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-gating-busybox
spec:
  restartPolicy: Always
  terminationGracePeriodSeconds: 2
  volumes:
    - name: state
      emptyDir: {}
  containers:
    - name: test
      image: busybox:1.36
      command:
        - /bin/sh
        - -c
        - |
          instance=initial
          if [ -f /state/container-seen ]; then
            instance=replacement
          else
            touch /state/container-seen
          fi
          echo "$instance" > /state/instance
          exec sleep 3600
      volumeMounts:
        - name: state
          mountPath: /state
      startupProbe:
        exec:
          command:
            - /bin/sh
            - -c
            - test "$(cat /state/instance)" = "initial"
        periodSeconds: 10
        failureThreshold: 100
      livenessProbe:
        exec:
          command:
            - /bin/sh
            - -c
            - |
              if [ "$(cat /state/instance)" = "replacement" ]; then
                touch /state/liveness-ran-on-replacement
                exit 0
              fi
              test ! -f /state/fail-liveness
        periodSeconds: 1
        failureThreshold: 1
      readinessProbe:
        exec:
          command:
            - /bin/sh
            - -c
            - |
              if [ "$(cat /state/instance)" = "replacement" ]; then
                touch /state/readiness-ran-on-replacement
              fi
              exit 0
        periodSeconds: 1
        failureThreshold: 1
```

Trigger the restart with `kubectl exec probe-gating-busybox -- touch /state/fail-liveness`, wait 5 seconds after `restartCount` hits `1`, and check `kubectl exec probe-gating-busybox -- ls -la /state`. Neither `liveness-ran-on-replacement` nor `readiness-ran-on-replacement` should exist.

---

## Inspecting Live Clusters with `kubectl`, Kubelet Metrics, and Prometheus

During a live incident, you cannot always swap out the workload image. Use these three read-only inspection paths to confirm whether a production pod experienced premature post-restart probing.

### 1. Inspect Container Status Transitions and Events with `kubectl`

```bash
# Watch containerID, restartCount, started, ready, and running start time live
kubectl -n production get pod my-slow-api-7f9b4c-xk2lm -w \
  -o custom-columns='NAME:.metadata.name,CID:.status.containerStatuses[0].containerID,RESTARTS:.status.containerStatuses[0].restartCount,STARTED:.status.containerStatuses[0].started,READY:.status.containerStatuses[0].ready,STARTED_AT:.status.containerStatuses[0].state.running.startedAt'

# Correlate Unhealthy, Killing, and Started events in strict chronological order
kubectl -n production get events \
  --field-selector involvedObject.name=my-slow-api-7f9b4c-xk2lm \
  --sort-by='.lastTimestamp' \
  -o custom-columns='LAST_SEEN:.lastTimestamp,TYPE:.type,REASON:.reason,COUNT:.count,MESSAGE:.message'

# Check the exact node kubelet version running the pod
NODE="$(kubectl -n production get pod my-slow-api-7f9b4c-xk2lm -o jsonpath='{.spec.nodeName}')"
kubectl get node "$NODE" -o jsonpath='{.metadata.name} {.status.nodeInfo.kubeletVersion}{"\n"}'
```

### Timeline Markers to Cross-Check After a Liveness Restart

| Signal / Field | Compliant Kubelet Behavior | Affected `#141155` Behavior |
| :--- | :--- | :--- |
| `containerStatuses[0].started` right after `containerID` changes | `false` until `startupProbe` succeeds | `true` immediately, then flips to `false` after one `startupProbe.periodSeconds` |
| `containerStatuses[0].ready` right after `containerID` changes | `false` until `startupProbe` and `readinessProbe` both succeed | `true` immediately if no `readinessProbe` exists, or probed early via `manualTriggerCh` |
| `Unhealthy` events right after `Started container` | Only `Startup probe failed` (if slow) until warmup finishes | `Liveness probe failed` or `Readiness probe failed` within 1-2s of `Started container` |
| `lastState.terminated.startedAt` vs `finishedAt` on second restart | Replacement lives at least `startupProbe.failureThreshold * periodSeconds` | Replacement killed in seconds, far shorter than `startupProbe` budget |

### 2. Query Kubelet Probe Metrics in Prometheus

Kubelet exposes `prober_probe_total` ([`pkg/kubelet/prober/prober_manager.go`, lines 42-55 and 156-173](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober_manager.go)) with exact labels `probe_type` (capitalized: `Startup`, `Liveness`, `Readiness`), `result` (`successful`, `failed`, `unknown`), `container`, `pod`, `namespace`, and `pod_uid`.

Notice an important metric limitation before writing alerts: `prober_probe_total` labels by `pod_uid`, **not** `container_id`. A naive query checking whether both `Liveness` and `Startup` failed in the same 2-minute window will false-positive on a completely healthy cluster whenever Container #1 dies from a normal liveness failure and Container #2 legitimately fails `/startup` a few times while warming up.

Instead, pair `prober_probe_total` with `kube-state-metrics` (`kube_pod_container_status_restarts_total`) to isolate containers with a `startupProbe` that are restarting repeatedly alongside `Liveness` failures **without** any replacement ever completing `Startup` (`result="successful"`):

```promql
# 1. Pods experiencing liveness probe failures alongside active container restarts
(
  sum by (namespace, pod, container) (
    increase(prober_probe_total{probe_type="Liveness", result="failed"}[5m])
  ) > 0
)
and on (namespace, pod, container)
(
  sum by (namespace, pod, container) (
    increase(kube_pod_container_status_restarts_total[5m])
  ) >= 2
)

# 2. Startup-gated containers restarting repeatedly with Liveness failures
#    while zero replacement boots complete Startup (result="successful")
(
  sum by (namespace, pod, container) (
    increase(prober_probe_total{probe_type="Liveness", result="failed"}[5m])
  ) > 0
)
and on (namespace, pod, container)
(
  sum by (namespace, pod, container) (
    increase(kube_pod_container_status_restarts_total[5m])
  ) >= 2
)
and on (namespace, pod, container)
(
  sum by (namespace, pod, container) (
    increase(prober_probe_total{probe_type="Startup", result="successful"}[5m])
  ) == 0
)
```

Because `prober_probe_total{probe_type="Startup", result="successful"}` only exists for containers that configure a `startupProbe` and passed it on initial boot, requiring its 5-minute increase to equal `0` avoids false positives from healthy single restarts or compliant multi-restart cycles where each replacement passes startup. For definitive per-container probe ordering, corroborate any alert with `kubectl get events` or the `/state/probes.jsonl` harness above.

### 3. Alert on Post-Restart Liveness Loops with `PrometheusRule`

Deploy a `PrometheusRule` to flag rapid post-restart liveness kills before `CrashLoopBackOff` backoff delays take over (see [How to Measure Liveness Recovery Time When CrashLoopBackOff Dominates](https://oneuptime.com/blog/post/2026-12-03-liveness-recovery-time-crashloopbackoff-dominates/view)):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: kubelet-startup-gating-alerts
  namespace: monitoring
spec:
  groups:
    - name: kubelet.probe.gating
      rules:
        - alert: LivenessRestartsWithoutStartupCompletion
          expr: |
            (
              sum by (namespace, pod, container) (
                increase(prober_probe_total{probe_type="Liveness", result="failed"}[5m])
              ) > 0
            )
            and on (namespace, pod, container)
            (
              sum by (namespace, pod, container) (
                increase(kube_pod_container_status_restarts_total[5m])
              ) >= 2
            )
            and on (namespace, pod, container)
            (
              sum by (namespace, pod, container) (
                increase(prober_probe_total{probe_type="Startup", result="successful"}[5m])
              ) == 0
            )
          for: 1m
          labels:
            severity: critical
          annotations:
            summary: "Repeated restarts with liveness failures and no startup completion on {{ $labels.namespace }}/{{ $labels.pod }} ({{ $labels.container }})"
            description: "Container {{ $labels.container }} restarted at least twice in 5m alongside Liveness probe failures while Startup never succeeded again. Check whether the node kubelet is affected by Kubernetes issue #141155 or if replacement containers are crashing during warmup."

        - alert: RapidLivenessRestartLoop
          expr: |
            (
              sum by (namespace, pod, container) (
                increase(kube_pod_container_status_restarts_total[10m])
              ) >= 3
            )
            and on (namespace, pod, container)
            (
              sum by (namespace, pod, container) (
                increase(prober_probe_total{probe_type="Liveness", result="failed"}[10m])
              ) >= 2
            )
          for: 2m
          labels:
            severity: warning
          annotations:
            summary: "Repeated liveness-triggered restarts on {{ $labels.namespace }}/{{ $labels.pod }}"
            description: "Container {{ $labels.container }} restarted at least 3 times in 10m alongside liveness probe failures. Verify startupProbe gating and post-restart warmup budgets."
```

---

## Remediation and Production Hardening

If your verification harness fails on a cluster running an unpatched Kubernetes `v1.35`, `v1.36`, or `v1.37` node, you have three layers of defense - from immediate pod-spec protection to node upgrades.

```mermaid
flowchart TD
    subgraph Loop ["Without Protection (Unpatched v1.35-v1.37)"]
        L1["Boot 2 starts (Started=true inherited)"] --> L2["1s livenessProbe fires immediately"]
        L2 --> L3["Slow-warming app returns 503 on /livez"]
        L3 --> L4["Kubelet kills Boot 2; Boot 3 inherits Started=true"]
        L4 --> L1
    end

    subgraph Fixed ["With Defense-in-Depth or PR #141342 Fix"]
        F1["Boot 2 starts"] --> F2{"Kubelet patched with #141342?"}
        F2 -->|Yes| F3["Started=false immediately on new ContainerID"]
        F2 -->|No| F4["liveness/readiness initialDelaySeconds exceeds startup.periodSeconds"]
        F4 --> F5["Startup worker ticks once and sets Started=false"]
        F5 --> F3
        F3 --> F6["App warms up cleanly, /startup returns 200, liveness and readiness begin"]
    end
```

### 1. Immediate Pod-Spec Workaround (Zero Cluster Changes Required)

Revisit `worker.go`, line 331 from earlier:

```go
// Probe disabled for InitialDelaySeconds.
if int32(time.Since(c.State.Running.StartedAt.Time).Seconds()) < w.spec.InitialDelaySeconds {
    return true
}
```

Kubelet checks `InitialDelaySeconds` against the **replacement container's own `State.Running.StartedAt`** **before** checking `c.Started` at line 335. Even on an unpatched node where `c.Started` is falsely inherited as `true`, setting `livenessProbe.initialDelaySeconds` and `readinessProbe.initialDelaySeconds` to `startupProbe.periodSeconds + 5` guarantees that:

1. Neither `livenessProbe` nor `readinessProbe` (even when poked via `manualTriggerCh`) can execute during the stale `Started=true` window.
2. Within `startupProbe.periodSeconds`, the `startup` worker ticks at least once, registers `results.Unknown` for the new `ContainerID`, and flips `Started` back to `false`.
3. Once `initialDelaySeconds` expires, `c.Started` is already `false`, so standard `startupProbe` gating takes over for the entire remaining warmup period - even if warmup takes several minutes.
4. Always define an explicit `readinessProbe` alongside `startupProbe` so kubelet cannot set `Ready=true` via `ready = !exists` (`prober_manager.go`, line 362) while `Started` is momentarily `true`.

Here is a hardened probe specification for a slow-starting service (for deeper sizing formulas, see [How to Use Startup Probes for Slow-Starting Applications on Kubernetes](https://oneuptime.com/blog/post/2026-02-09-startup-probes-slow-starting/view)):

```yaml
containers:
  - name: order-engine
    image: registry.example.com/order-engine:2.14.0
    ports:
      - name: http
        containerPort: 8080
    startupProbe:
      httpGet:
        path: /startup
        port: http
      initialDelaySeconds: 0
      periodSeconds: 10
      timeoutSeconds: 3
      # 30 * 10s = 300s (5 minutes) maximum cold-start or post-restart warmup budget
      failureThreshold: 30
    livenessProbe:
      httpGet:
        path: /livez
        port: http
      # Shields against #141155: strictly greater than startupProbe.periodSeconds + sync margin
      initialDelaySeconds: 15
      periodSeconds: 10
      timeoutSeconds: 3
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /readyz
        port: http
      # Explicit readinessProbe prevents Ready=true during stale Started=true window
      initialDelaySeconds: 15
      periodSeconds: 5
      timeoutSeconds: 2
      failureThreshold: 3
```

### 2. Upgrade Kubelet or Evaluate the Feature-Gate Tradeoff

- **Preferred long-term fix**: Upgrade nodes to a Kubernetes patch release that includes the backport of [PR `#141342`](https://github.com/kubernetes/kubernetes/pull/141342) (or Kubernetes `v1.38+`), then re-run `verify-startup-gating.sh` against a canary node pool to confirm `PASSED`.
- **Temporary kubelet flag fallback (use with caution)**: On self-managed clusters where you cannot immediately update workloads or upgrade kubelet, setting `--feature-gates=ChangeContainerStatusOnKubeletRestart=true` on kubelet disables the `Started` inheritance path in `kubelet_pods.go`. Check the [Kubernetes Feature Gates reference](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) for your exact minor version and weigh the tradeoff carefully: re-enabling that deprecated gate restores pre-1.35 behavior where healthy containers can briefly flap `Ready=false` when kubelet itself restarts.

### 3. Route Probe-Gating Alerts into OneUptime

When you run multiple clusters or managed node pools across different Kubernetes patch levels, a kubelet upgrade can silently introduce or regress probe gating behavior. Wire the `PrometheusRule` alerts above into OneUptime using the [OneUptime Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager):

```yaml
receivers:
  - name: oneuptime-webhook
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/<YOUR_SECRET_KEY>"
        send_resolved: true

route:
  receiver: oneuptime-webhook
  group_by: ["alertname", "namespace", "pod"]
  routes:
    - matchers:
        - alertname=~"LivenessRestartsWithoutStartupCompletion|RapidLivenessRestartLoop"
      receiver: oneuptime-webhook
```

Pair Alertmanager webhook routing with the [OneUptime Kubernetes Agent](https://oneuptime.com/docs/en/telemetry/kubernetes-agent) or [OneUptime Kubernetes Monitor](https://oneuptime.com/docs/en/monitor/kubernetes-monitor) to correlate `Unhealthy` pod events, container restart spikes, and node `kubeletVersion` metadata in a single incident timeline - making it immediately obvious when a specific node pool starts failing post-restart startup gating.

---

## Summary Checklist

- **Verify empirically, never assume by version string**: Run `verify-startup-gating.sh` with `startupProbe.periodSeconds` longer than `livenessProbe.periodSeconds` whenever you upgrade nodes into or within Kubernetes `v1.35` - `v1.37`.
- **Check both ground-truth layers**: Confirm `status.containerStatuses[0].started` resets to `false` immediately after `containerID` changes **and** that zero `/livez` or `/readyz` requests arrive before `/startup` returns `200` on the replacement boot.
- **Harden slow-warming workloads today**: Set `livenessProbe.initialDelaySeconds` and `readinessProbe.initialDelaySeconds` to at least `startupProbe.periodSeconds + 5`, and always pair `startupProbe` with an explicit `readinessProbe`.
- **Alert on restart loops without startup completion**: Monitor `prober_probe_total{probe_type="Liveness", result="failed"}` and `prober_probe_total{probe_type="Startup", result="successful"}` alongside `kube_pod_container_status_restarts_total` so post-restart gating regressions page on-call before `CrashLoopBackOff` spreads across replicas.
