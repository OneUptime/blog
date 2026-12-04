# Update Terminating-Pod Alerts for Sparse kube_pod_status_reason in KSM 2.20

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Kube-state-metrics, Prometheus, Alerting, Observability

Description: Fix terminating-pod alerts, changes() queries, and Grafana No Data panels after kube-state-metrics v2.20 makes kube_pod_status_reason sparse.

You upgrade `kube-state-metrics` to `v2.20.0`, watch your Prometheus active series count drop, and mark the maintenance ticket done. Two weeks later, a deployment rollout stalls because a pod has been stuck in `Terminating` for forty minutes behind an orphaned finalizer - and your `PodsBlockedInTerminatingState` alert never fired.

You open Prometheus. The alerting rule has zero syntax errors, zero evaluation failures, and sits calmly in `Inactive` state.

The culprit is a one-line query that Kubernetes teams copied for years from StackOverflow #53817837 and from `kube-state-metrics`'s own `pod-metrics.md` documentation through `v2.19.1`:

```promql
count(kube_pod_deletion_timestamp) by (namespace, pod)
*
count(kube_pod_status_reason{reason="NodeLost"} == 0) by (namespace, pod) > 0
```

In [`kube-state-metrics v2.20.0`](https://github.com/kubernetes/kube-state-metrics/releases/tag/v2.20.0) (PR [`#3089`](https://github.com/kubernetes/kube-state-metrics/pull/3089)), `kube_pod_status_reason` switched from dense emission to sparse emission. It no longer outputs `reason="NodeLost" 0` rows for pods that are not on an unreachable node. The instant those zero-value rows vanish, `kube_pod_status_reason{reason="NodeLost"} == 0` evaluates to an empty vector, multiplying by it returns empty, and your terminating-pod alert silently goes blind forever.

Worse, terminating-pod alerts are only the first casualty. `changes()`, `delta()`, and `increase()` queries miss first-time evictions on sparse series, Grafana panels drop to `No Data`, catch-all `kube_pod_status_reason == 1` rules suddenly start firing on a brand-new `reason="Other"` label, and even the updated `v2.20.0` docs query (`unless count(kube_pod_status_reason{reason="NodeLost"})`) silently breaks on `v2.19.x` clusters during a rolling fleet upgrade if you omit `== 1`.

Here is exactly what changed in `kube-state-metrics v2.20.0`, how Kubernetes represents terminating pods and grace periods under the hood, every PromQL pattern that breaks, production `PrometheusRule` alerts tested live against Prometheus `v3.16.0` and `prometheus-operator v0.95.2`, and an audit script to scan your cluster before you upgrade.

---

## What Changed in `kube-state-metrics v2.20.0`

Through `v2.19.1`, `kube_pod_status_reason` emitted one time series per pod for every entry in the hardcoded 8-element `podStatusReasons` slice - whether the pod ever hit any of those reasons or not. A healthy pod running in a 5,000-pod cluster permanently occupied 8 all-zero series, burning 40,000 TSDB series that almost never changed from `0`.

In `v2.20.0`, [PR `#3089`](https://github.com/kubernetes/kube-state-metrics/pull/3089) (resolving [issue `#3004`](https://github.com/kubernetes/kube-state-metrics/issues/3004)) rewrote [`createPodStatusReasonFamilyGenerator()` in `internal/store/pod.go`](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/internal/store/pod.go) (`podStatusReasons` at lines 40-45, generator at lines 1699-1733, and helper `hasPodStatusReason()` at lines 1735-1750):

```go
// internal/store/pod.go (lines 40-45, excerpted)
var (
	descPodLabelsDefaultLabels = []string{"namespace", "pod", "uid"}
	podStatusReasons           = []string{
		"Evicted",
		"NodeAffinity",
		"NodeLost",
		"PreemptionByScheduler",
		"SchedulingGated",
		"Shutdown",
		"TerminationByKubelet",
		"UnexpectedAdmissionError",
	}
)

// internal/store/pod.go (lines 1699-1733)
func createPodStatusReasonFamilyGenerator() generator.FamilyGenerator {
	return *generator.NewFamilyGeneratorWithStability(
		"kube_pod_status_reason",
		"The pod status reasons",
		metric.Gauge,
		basemetrics.ALPHA,
		"",
		wrapPodFunc(func(p *v1.Pod) *metric.Family {
			ms := []*metric.Metric{}

			for _, reason := range podStatusReasons {
				if !hasPodStatusReason(p, reason) {
					continue
				}
				ms = append(ms, &metric.Metric{
					LabelKeys:   []string{"reason"},
					LabelValues: []string{reason},
					Value:       1,
				})
			}

			if p.Status.Reason != "" && !slices.Contains(podStatusReasons, p.Status.Reason) {
				ms = append(ms, &metric.Metric{
					LabelKeys:   []string{"reason"},
					LabelValues: []string{"Other"},
					Value:       1,
				})
			}

			return &metric.Family{
				Metrics: ms,
			}
		}),
	)
}
```

Four implementation details in that Go code matter directly for your alerts:

1. **Zero rows are completely gone, with no CLI opt-out:** If `hasPodStatusReason(p, reason)` returns `false`, `continue` skips emitting the sample entirely. There is no CLI flag in `v2.20.0` to restore dense zero-rows.
2. **Why this shipped in a minor release:** `kube_pod_status_reason` is registered with stability `basemetrics.ALPHA` (`EXPERIMENTAL`), not `STABLE`. By contrast, `kube_pod_status_phase` (`internal/store/pod.go` lines 1502-1544) is `STABLE` and remains dense - it still emits all 5 phase series (`Pending`, `Running`, `Succeeded`, `Failed`, `Unknown`) with value `0` or `1` for every pod.
3. **Unrecognized `pod.status.reason` values now emit `reason="Other"`:** Previously, a pod with `pod.status.reason: "OutOfcpu"` or `"MatchNodeSelector"` emitted 8 zero rows. In `v2.20.0`, any non-empty `p.Status.Reason` outside `podStatusReasons` emits `kube_pod_status_reason{...,reason="Other"} 1`. Unrecognized condition reasons and container-terminated reasons are not mapped to `Other`.
4. **Companion sparse metric added in the same release:** [PR `#3088`](https://github.com/kubernetes/kube-state-metrics/pull/3088) added `kube_pod_status_disruption_reason` (`internal/store/pod.go` lines 1752-1782), which is also sparse from day one. It watches the `DisruptionTarget` pod condition and emits `reason` values `PreemptionByScheduler`, `DeletionByTaintManager`, `EvictionByEvictionAPI`, `DeletionByPodGC`, `TerminationByKubelet`, or `Other` - finally giving visibility into pods evicted via the Eviction API (`kubectl drain`, PDB-aware drains, Karpenter, and Cluster Autoscaler), which `kube_pod_status_reason` never captured.

### Raw `/metrics` Output Before and After `v2.20.0`

For one healthy running pod (`checkout-6c8f9`) and one pod on an unreachable node (`ledger-0`), here is the exact difference on `kube-state-metrics`'s `/metrics` endpoint:

```text
# kube-state-metrics v2.19.1 (dense: 16 series for 2 pods)
kube_pod_status_reason{namespace="payments",pod="checkout-6c8f9",uid="u1",reason="Evicted"} 0
kube_pod_status_reason{namespace="payments",pod="checkout-6c8f9",uid="u1",reason="NodeAffinity"} 0
kube_pod_status_reason{namespace="payments",pod="checkout-6c8f9",uid="u1",reason="NodeLost"} 0
kube_pod_status_reason{namespace="payments",pod="checkout-6c8f9",uid="u1",reason="PreemptionByScheduler"} 0
kube_pod_status_reason{namespace="payments",pod="checkout-6c8f9",uid="u1",reason="SchedulingGated"} 0
kube_pod_status_reason{namespace="payments",pod="checkout-6c8f9",uid="u1",reason="Shutdown"} 0
kube_pod_status_reason{namespace="payments",pod="checkout-6c8f9",uid="u1",reason="TerminationByKubelet"} 0
kube_pod_status_reason{namespace="payments",pod="checkout-6c8f9",uid="u1",reason="UnexpectedAdmissionError"} 0
kube_pod_status_reason{namespace="payments",pod="ledger-0",uid="u2",reason="Evicted"} 0
kube_pod_status_reason{namespace="payments",pod="ledger-0",uid="u2",reason="NodeAffinity"} 0
kube_pod_status_reason{namespace="payments",pod="ledger-0",uid="u2",reason="NodeLost"} 1
kube_pod_status_reason{namespace="payments",pod="ledger-0",uid="u2",reason="PreemptionByScheduler"} 0
kube_pod_status_reason{namespace="payments",pod="ledger-0",uid="u2",reason="SchedulingGated"} 0
kube_pod_status_reason{namespace="payments",pod="ledger-0",uid="u2",reason="Shutdown"} 0
kube_pod_status_reason{namespace="payments",pod="ledger-0",uid="u2",reason="TerminationByKubelet"} 0
kube_pod_status_reason{namespace="payments",pod="ledger-0",uid="u2",reason="UnexpectedAdmissionError"} 0

# kube-state-metrics v2.20.0 (sparse: 1 series for 2 pods)
kube_pod_status_reason{namespace="payments",pod="ledger-0",uid="u2",reason="NodeLost"} 1
```

| Dimension | `kube-state-metrics <= v2.19.1` | `kube-state-metrics v2.20.0` (PR `#3089`) |
| :--- | :--- | :--- |
| Series emitted per healthy pod | `8` (all value `0`) | `0` (only `# HELP` / `# TYPE` header if cluster-wide empty) |
| Series emitted when a reason matches | `8` (`1` matching + `7` zeros) | `1` per matching reason (always value `1`) |
| 1,000-pod cluster baseline series | `8,000` | `0` to a few dozen |
| 5,000-pod cluster baseline series | `40,000` | `0` to a few dozen |
| 20,000-pod cluster baseline series | `160,000` | `0` to a few hundred |
| Unknown `pod.status.reason` (e.g. `OutOfcpu`) | Ignored (all 8 rows stay `0`) | Emits `reason="Other" 1` |
| `kube_pod_status_reason{reason="NodeLost"} == 0` | Matches every non-NodeLost pod | Always returns empty vector `{}` |
| `kube_pod_status_phase` behavior | Dense (5 rows per pod) | Unchanged (`STABLE`, still dense 5 rows per pod) |
| Eviction API / drain visibility | Not exposed | New sparse `kube_pod_status_disruption_reason` (PR `#3088`) |

Here is how that emission change ripples through every PromQL operator that assumes dense zero-value series:

```mermaid
flowchart TD
    Pod["Kubernetes Pod (Stuck Terminating, Not NodeLost)"]
    KSM19["KSM v2.19.1 and earlier (Dense Emitter)"]
    KSM20["KSM v2.20.0 (Sparse Emitter, PR #3089)"]

    Emit19["Emits 8 series: NodeLost=0, Evicted=0, ..."]
    Emit20["Emits 0 kube_pod_status_reason series"]

    OldEq0["Legacy: deletion_timestamp * (NodeLost == 0)"]
    NaiveUnless["v2.20 Doc: deletion_timestamp unless count(NodeLost)"]
    FixedUnless["Version-Agnostic: deletion_timestamp unless (NodeLost == 1)"]

    Res19Old["v2.19.1: FIRES (NodeLost=0 exists)"]
    Res20Old["v2.20.0: SILENTLY EMPTY (Blind Spot!)"]

    Res19Naive["v2.19.1: SILENTLY EMPTY (count of 0-row is 1!)"]
    Res20Naive["v2.20.0: FIRES (No NodeLost row)"]

    ResBoth["Both v2.19.1 and v2.20.0: FIRES RELIABLY"]

    Pod --> KSM19
    Pod --> KSM20
    KSM19 --> Emit19
    KSM20 --> Emit20

    Emit19 --> OldEq0
    Emit20 --> OldEq0
    OldEq0 -- "v2.19.1" --> Res19Old
    OldEq0 -- "v2.20.0" --> Res20Old

    Emit19 --> NaiveUnless
    Emit20 --> NaiveUnless
    NaiveUnless -- "v2.19.1" --> Res19Naive
    NaiveUnless -- "v2.20.0" --> Res20Naive

    Emit19 --> FixedUnless --> ResBoth
    Emit20 --> FixedUnless --> ResBoth
```

---

## How Kubernetes Actually Represents a Terminating Pod

To write terminating-pod alerts that neither miss stuck pods nor false-page on normal drains, you need two facts from upstream Kubernetes source code.

### 1. `Terminating` Is Synthesized by `kubectl`, Not Stored in `pod.status.phase`

Kubernetes `v1.PodPhase` only defines five phases: `Pending`, `Running`, `Succeeded`, `Failed`, and `Unknown`. When you run `kubectl get pods`, the `STATUS` column computes `Terminating` and `Unknown` in [`pkg/printers/internalversion/printers.go` lines 1061-1065](https://github.com/kubernetes/kubernetes/blob/v1.36.3/pkg/printers/internalversion/printers.go) (`v1.36.3`):

```go
if pod.DeletionTimestamp != nil && pod.Status.Reason == node.NodeUnreachablePodReason {
	reason = "Unknown"
} else if pod.DeletionTimestamp != nil && !podutilv1.IsPodPhaseTerminal(apiv1.PodPhase(podPhase)) {
	reason = "Terminating"
}
```

In [`pkg/util/node/node.go` line 30](https://github.com/kubernetes/kubernetes/blob/v1.36.3/pkg/util/node/node.go), `NodeUnreachablePodReason` is `"NodeLost"`. That explains why `kube-state-metrics`'s [`pod-metrics.md`](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/docs/metrics/workload/pod-metrics.md) combines `kube_pod_deletion_timestamp` with `kube_pod_status_reason{reason="NodeLost"}`:

- `deletionTimestamp != nil` **and** `reason="NodeLost"` means the node controller lost contact with the kubelet and tainted/marked the pod for eviction, so `kubectl` displays **`Unknown`** (an infrastructure/node failure).
- `deletionTimestamp != nil` **without** `reason="NodeLost"` (and not already `Succeeded` or `Failed`) means the pod is actively **`Terminating`** (graceful shutdown, finalizer cleanup, or volume unmount).

### 2. `kube_pod_deletion_timestamp` Is the Grace-Period Deadline, Not the Delete Request Time

This detail trips up almost every first-draft terminating-pod alert. Look at [`staging/src/k8s.io/apiserver/pkg/registry/rest/delete.go` lines 163-165](https://github.com/kubernetes/kubernetes/blob/v1.36.3/staging/src/k8s.io/apiserver/pkg/registry/rest/delete.go) and [`apimachinery/pkg/apis/meta/v1/types.go` lines 210-229](https://github.com/kubernetes/apimachinery/blob/v0.36.3/pkg/apis/meta/v1/types.go):

```go
requestedDeletionTimestamp := metav1.NewTime(metav1Now().Add(time.Second * time.Duration(*options.GracePeriodSeconds)))
objectMeta.SetDeletionTimestamp(&requestedDeletionTimestamp)
objectMeta.SetDeletionGracePeriodSeconds(options.GracePeriodSeconds)
```

When a pod with `terminationGracePeriodSeconds: 600` (common for PostgreSQL, Kafka, or long-draining gRPC servers) receives `kubectl delete` at `t = 1000`, Kubernetes sets `metadata.deletionTimestamp = 1600`. `kube-state-metrics` exports that exact Unix timestamp in `kube_pod_deletion_timestamp` (`internal/store/pod.go` lines 615-638).

That means:

- While a pod is legitimately draining inside its grace period, **`time() - kube_pod_deletion_timestamp` is negative** (`< 0`).
- The exact second the grace period expires and kubelet should have sent `SIGKILL` and removed the pod, **`time() - kube_pod_deletion_timestamp` crosses `0` and turns positive**.

A naive alert checking `count(kube_pod_deletion_timestamp)` with `for: 5m` will false-page every time a stateful pod with a 10-minute grace period performs a clean rolling restart. Checking `(time() - kube_pod_deletion_timestamp) > 120` automatically honors every workload's declared `terminationGracePeriodSeconds` without hardcoding per-namespace exceptions.

```mermaid
flowchart LR
    Healthy["1. Healthy Running Pod (deletionTimestamp: nil, no NodeLost)"]
    DeleteReq["2. kubectl delete / Rollout (t = 0, grace = G sec)"]
    Draining["3. Graceful Termination (deletion_timestamp = t + G, time() below deadline)"]
    CleanExit["4a. Clean Exit (Pod removed from etcd, series go stale)"]
    StuckTerm["4b. Grace Period Expired (time() past deadline, no NodeLost - Finalizer / CSI / CRI hang)"]
    NodeLost["4c. Node Unreachable (deletion_timestamp set + reason=NodeLost - kubectl Unknown)"]

    Healthy --> DeleteReq
    DeleteReq --> Draining
    Draining -- "Containers stop and finalizers clear" --> CleanExit
    Draining -- "Still present past t + G" --> StuckTerm
    Healthy -- "Kubelet heartbeat lost" --> NodeLost
    Draining -- "Node dies mid-drain" --> NodeLost
```

### KSM `v2.20.0` Pod Termination and Disruption Metric Reference

| Metric Name | Stability | Emission Shape in `v2.20.0` | Key Labels | Operational Role |
| :--- | :--- | :--- | :--- | :--- |
| `kube_pod_deletion_timestamp` | `EXPERIMENTAL` | Sparse (only when `deletionTimestamp != nil`) | `namespace`, `pod`, `uid` | Unix timestamp of `requestTime + deletionGracePeriodSeconds` |
| `kube_pod_status_reason` | `EXPERIMENTAL` | Sparse (changed in `v2.20.0`, PR `#3089`) | `namespace`, `pod`, `uid`, `reason` | Active pod reason (`NodeLost`, `Evicted`, `Shutdown`, `Other`, etc.); always `1` when present |
| `kube_pod_status_disruption_reason` | `EXPERIMENTAL` | Sparse (new in `v2.20.0`, PR `#3088`) | `namespace`, `pod`, `uid`, `reason` | Active `DisruptionTarget` condition (`EvictionByEvictionAPI`, `PreemptionByScheduler`, `DeletionByTaintManager`, `DeletionByPodGC`, `TerminationByKubelet`, `Other`) |
| `kube_pod_status_phase` | `STABLE` | Dense (5 rows per pod: `0` or `1`) | `namespace`, `pod`, `uid`, `phase` | Identifies `Unknown` pods and terminal `Succeeded`/`Failed` phases |
| `kube_pod_info` | `STABLE` | Dense (1 row per pod: always `1`) | `namespace`, `pod`, `uid`, `node`, `created_by_kind`, `created_by_name`, ... | Enriches alerts via `group_left` and provides active namespaces for zero-fill dashboards |

---

## Five PromQL Patterns Broken by Sparse `kube_pod_status_reason`

Before editing your `PrometheusRule` manifests, check your alerts, recording rules, and Grafana dashboards against all five failure modes introduced by sparse emission.

### 1. Multiplying by `reason="NodeLost" == 0` (Silent Alert Blackout)

```promql
# BROKEN in KSM v2.20.0 - evaluates to {} forever because NodeLost=0 rows no longer exist
count(kube_pod_deletion_timestamp) by (namespace, pod)
*
count(kube_pod_status_reason{reason="NodeLost"} == 0) by (namespace, pod) > 0
```

Because `kube_pod_status_reason` never emits `0` in `v2.20.0`, `== 0` (and `!= 1` or `< 1`) matches zero series. Any inner join (`*` or `and`) with an empty vector drops every pod on the left-hand side.

### 2. The Mixed-Fleet Trap: `unless` Without `== 1`

`kube-state-metrics v2.20.0` updated its `pod-metrics.md` example to:

```promql
# WATCH OUT: Works on KSM v2.20.0, but SILENTLY BREAKS on KSM <= v2.19.1!
count(kube_pod_deletion_timestamp) by (namespace, pod)
unless
count(kube_pod_status_reason{reason="NodeLost"}) by (namespace, pod)
```

If you manage multiple clusters from a shared GitOps rules repository and deploy that rule **before** every cluster is upgraded to `v2.20.0`, every `v2.19.x` cluster immediately goes blind! On `v2.19.1`, a normal terminating pod still emits `kube_pod_status_reason{reason="NodeLost"} 0`. `count(...)` counts the number of series regardless of value, returns `1`, and `unless` suppresses the alert.

Adding `== 1` inside the right-hand side makes the rule **version-agnostic**:

```promql
# VERSION-AGNOSTIC: Identical behavior on BOTH KSM <= v2.19.1 (dense) AND >= v2.20.0 (sparse)
count by (namespace, pod, uid) (kube_pod_deletion_timestamp)
unless
max by (namespace, pod, uid) (kube_pod_status_reason{reason="NodeLost"} == 1)
```

- On `v2.19.1`: `reason="NodeLost" == 1` filters out the `0` row, leaving the RHS empty so `unless` keeps the terminating pod.
- On `v2.20.0`: no `reason="NodeLost"` row exists, leaving the RHS empty so `unless` keeps the terminating pod.
- On both versions: if the pod genuinely has `reason="NodeLost" 1`, the RHS matches and `unless` excludes it.

Using `(namespace, pod, uid)` instead of `(namespace, pod)` also prevents a stale `NodeLost` series from a force-deleted StatefulSet pod (`postgres-0`, old `uid`) from masking a newly recreated `postgres-0` (new `uid`) within Prometheus's 5-minute staleness window.

### 3. `changes()`, `delta()`, and `increase()` Miss the First Appearance

Pre-2.20 dashboards and eviction alerts often tracked transitions from `0` to `1`:

```promql
# BROKEN in KSM v2.20.0 - returns 0 when a sparse series appears straight at 1!
changes(kube_pod_status_reason{reason="Evicted"}[10m]) > 0
increase(kube_pod_status_reason{reason="Evicted"}[10m]) > 0
delta(kube_pod_status_reason{reason="Evicted"}[10m]) > 0
```

On `v2.19.1`, a pod's series transitioned `0 -> 0 -> 0 -> 1 -> 1 -> 1`. Prometheus saw a real value transition (`changes() == 1`, `increase() == 1`).

On `v2.20.0`, the series does not exist while the pod is healthy. When kubelet evicts the pod, the series appears for the first time at `1` and stays `1` (`absent -> 1 -> 1 -> 1`) until garbage collection removes the pod. Because every recorded sample has value `1`, `changes()`, `delta()`, and `increase()` all evaluate to **`0`** (and `delta()`/`increase()` return empty when only a single sample exists).

Replace edge-detection functions with `max_over_time(...[window]) == 1`:

```promql
# FIXED: Detects sparse first appearance immediately, survives pod GC for 15m,
# and deduplicates KSM pod rollouts inside the 15m lookback window
count by (namespace) (
  max by (namespace, pod, uid) (
    max_over_time(kube_pod_status_reason{reason="Evicted"}[15m]) == 1
  )
)
```

To also catch PDB-aware drains, `kubectl drain`, and autoscaler consolidations in `v2.20.0`, add a companion query against `kube_pod_status_disruption_reason{reason="EvictionByEvictionAPI"}`.

### 4. Grafana `No Data` Panels and Broken Thresholds

Previously, `sum by (namespace) (kube_pod_status_reason{reason="Evicted"})` returned `0` for every namespace that contained at least one pod. In `v2.20.0`, when zero pods are evicted, the query returns an empty vector, turning Grafana stat panels into `No Data` and breaking Grafana alert rules configured to alert on `NoData`.

For a cluster-wide total, deduplicate by `(namespace, pod, uid)` and append `or vector(0)`:

```promql
count(max by (namespace, pod, uid) (kube_pod_status_reason{reason="Evicted"} == 1)) or vector(0)
```

For a per-namespace breakdown that still prints `0` for every active namespace (using `kube_pod_info`, which remains dense at 1 series per pod):

```promql
(
  count by (namespace) (
    max by (namespace, pod, uid) (kube_pod_status_reason{reason="Evicted"} == 1)
  )
)
or
(count by (namespace) (kube_pod_info) * 0)
```

PromQL's `or` operator preserves the real evicted count for any namespace present on the left-hand side and fills `0` for every remaining namespace that has pods on the right-hand side.

### 5. Catch-All `kube_pod_status_reason == 1` Rules Bursting on `reason="Other"`

If you have a generic alert written as:

```promql
kube_pod_status_reason == 1
```

Expect new alerts right after upgrading to `v2.20.0`. Because PR `#3089` maps any non-empty `pod.status.reason` outside the 8 hardcoded names to `reason="Other"`, pods with reasons such as `OutOfcpu`, `OutOfmemory`, `OutOfpods`, `PodFailed`, or `MatchNodeSelector` now emit `reason="Other" 1` where `v2.19.1` emitted all zeros. Either filter explicitly (`reason=~"Evicted|NodeLost|UnexpectedAdmissionError"`) or exclude `Other` (`reason!="Other"`) until you verify what `pod.status.reason` values appear in your cluster.

### Broken vs. Fixed PromQL Pattern Matrix

| Legacy Pattern | Failure Mode in KSM `v2.20.0` | Mixed `v2.19` / `v2.20` Safe? | Recommended Replacement |
| :--- | :--- | :--- | :--- |
| `count(kube_pod_deletion_timestamp) by (namespace, pod) * count(kube_pod_status_reason{reason="NodeLost"} == 0) by (namespace, pod) > 0` | Evaluates to `{}` forever; alert silently stops firing | No | `count by (namespace, pod, uid) (kube_pod_deletion_timestamp) unless max by (namespace, pod, uid) (kube_pod_status_reason{reason="NodeLost"} == 1)` |
| `count(kube_pod_deletion_timestamp) by (namespace, pod) unless count(kube_pod_status_reason{reason="NodeLost"}) by (namespace, pod)` | Works on `v2.20`, but **silently breaks on `v2.19.x`** | No | Add `== 1` inside the `unless` RHS selector |
| `changes(kube_pod_status_reason{reason="Evicted"}[10m]) > 0` | Evaluates to `0` on `absent -> 1 -> 1`; misses all evictions | No | `max_over_time(kube_pod_status_reason{reason="Evicted"}[10m]) == 1` |
| `increase(kube_pod_status_reason{reason="Evicted"}[15m]) > 0` | Evaluates to `0` (or empty on 1 sample); misses evictions | No | `count by (namespace) (max by (namespace, pod, uid) (max_over_time(kube_pod_status_reason{reason="Evicted"}[15m]) == 1))` |
| `sum by (namespace) (kube_pod_status_reason{reason="Evicted"})` | Returns `No Data` on healthy namespaces | No | `(count by (namespace) (max by (namespace, pod, uid) (kube_pod_status_reason{reason="Evicted"} == 1))) or (count by (namespace) (kube_pod_info) * 0)` |
| `kube_pod_status_reason == 1` | Newly fires on `reason="Other"` for unrecognized `pod.status.reason` | Changes alert volume | Scope explicitly with `reason=~"..."` or `reason!="Other"` |

---

## Production-Ready `PrometheusRule` Manifest for KSM `v2.20.0`

The manifest below replaces the brittle legacy terminating-pod alert with a five-rule suite that is safe across mixed `v2.19.x` and `v2.20.0` fleets. Every rule was validated against the `prometheus-operator v0.95.2` `monitoring.coreos.com/v1` `PrometheusRule` OpenAPI v3 CRD schema and unit-tested with `promtool` (`quay.io/prometheus/prometheus:v3.16.0`).

Key design choices built into these expressions:

- **Resilient to duplicate KSM scrapes and rollouts:** Aggregating with `group by (namespace, pod, uid)` / `max by (namespace, pod, uid)` strips transient scrape `instance` labels before `* on (namespace, pod, uid) group_left (...)` joins (preventing `many-to-many matching not allowed` errors) and before `count by (namespace)` in `PodEvictionBurst` and `PodDisruptionEvictionBurst` (preventing a KSM rollout inside the `[15m]` lookback window from double-counting evicted pods). In multi-cluster Thanos, Mimir, or federated Prometheus setups, add `cluster` to every `by (...)` and `on (...)` clause.
- **Actionable routing labels:** Joining `kube_pod_info` attaches `node`, `created_by_kind`, and `created_by_name` directly to the alert payload so on-call responders immediately know which workload and host to inspect.
- **Matches `kubectl` terminal-phase filtering:** Excluding `kube_pod_status_phase{phase=~"Succeeded|Failed"} == 1` matches `printers.go`'s `!IsPodPhaseTerminal` check. If you also want to catch finalizer leaks preventing completed `Job` pods from being garbage-collected, drop that `unless` clause in a separate low-severity rule.
- **Separates long graceful drains from genuinely stuck pods:** `PodsBlockedInTerminatingState` (`warning`) flags any pod terminating longer than `5m`, while `PodTerminationGracePeriodExceeded` (`critical`) waits until `time() - kube_pod_deletion_timestamp > 120` for `3m` so a database with a 10-minute `terminationGracePeriodSeconds` does not page on-call during a routine rollout.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: kubernetes-pod-termination-ksm-220
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: kubernetes-pod-termination
      interval: 30s
      rules:
        - alert: PodsBlockedInTerminatingState
          expr: |
            (
              (
                group by (namespace, pod, uid) (kube_pod_deletion_timestamp)
                unless
                max by (namespace, pod, uid) (kube_pod_status_reason{reason="NodeLost"} == 1)
              )
              unless
              max by (namespace, pod, uid) (kube_pod_status_phase{phase=~"Succeeded|Failed"} == 1)
            )
            * on (namespace, pod, uid) group_left (node, created_by_kind, created_by_name)
            max by (namespace, pod, uid, node, created_by_kind, created_by_name) (kube_pod_info)
          for: 5m
          labels:
            severity: warning
            component: kubernetes-workloads
          annotations:
            summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} is stuck in Terminating state"
            description: >-
              Pod {{ $labels.namespace }}/{{ $labels.pod }} (owner {{ $labels.created_by_kind }}/{{ $labels.created_by_name }}
              on node {{ $labels.node }}) has been Terminating for more than 5 minutes without NodeLost.
              Inspect pod finalizers, preStop hooks, and CSI volume detachment.

        - alert: PodTerminationGracePeriodExceeded
          expr: |
            (
              (
                (time() - max by (namespace, pod, uid) (kube_pod_deletion_timestamp)) > 120
                unless
                max by (namespace, pod, uid) (kube_pod_status_reason{reason="NodeLost"} == 1)
              )
              unless
              max by (namespace, pod, uid) (kube_pod_status_phase{phase=~"Succeeded|Failed"} == 1)
            )
            * on (namespace, pod, uid) group_left (node, created_by_kind, created_by_name)
            max by (namespace, pod, uid, node, created_by_kind, created_by_name) (kube_pod_info)
          for: 3m
          labels:
            severity: critical
            component: kubernetes-workloads
          annotations:
            summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} exceeded its termination grace period"
            description: >-
              Pod {{ $labels.namespace }}/{{ $labels.pod }} on node {{ $labels.node }}
              is {{ $value | humanizeDuration }} past its scheduled deletionTimestamp deadline.
              Graceful termination failed; inspect pod finalizers, container runtime, and kubelet logs.

        - alert: PodUnknownNodeLost
          expr: |
            (
              max by (namespace, pod, uid) (kube_pod_status_phase{phase="Unknown"} == 1)
              or
              (
                (max by (namespace, pod, uid) (kube_pod_deletion_timestamp) > 0) * 0 + 1
                and
                max by (namespace, pod, uid) (kube_pod_status_reason{reason="NodeLost"} == 1)
              )
            )
            * on (namespace, pod, uid) group_left (node, created_by_kind, created_by_name)
            max by (namespace, pod, uid, node, created_by_kind, created_by_name) (kube_pod_info)
          for: 5m
          labels:
            severity: critical
            component: kubernetes-nodes
          annotations:
            summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} is Unknown due to unreachable node {{ $labels.node }}"
            description: >-
              Pod {{ $labels.namespace }}/{{ $labels.pod }} on node {{ $labels.node }} has status Unknown or
              deletionTimestamp with reason=NodeLost for over 5 minutes. Investigate node health and kubelet connectivity
              before force-deleting StatefulSet pods.

        - alert: PodEvictionBurst
          expr: |
            count by (namespace) (
              max by (namespace, pod, uid) (
                max_over_time(kube_pod_status_reason{reason="Evicted"}[15m]) == 1
              )
            ) >= 5
          for: 2m
          labels:
            severity: warning
            component: kubernetes-nodes
          annotations:
            summary: "Namespace {{ $labels.namespace }} had {{ $value }} kubelet-evicted pods in the last 15m"
            description: >-
              At least {{ $value }} distinct pods in namespace {{ $labels.namespace }} entered
              kube_pod_status_reason{reason="Evicted"} within 15 minutes. Check node memory, ephemeral-storage,
              and disk pressure conditions.

        - alert: PodDisruptionEvictionBurst
          expr: |
            count by (namespace, reason) (
              max by (namespace, pod, uid, reason) (
                max_over_time(kube_pod_status_disruption_reason{reason=~"EvictionByEvictionAPI|PreemptionByScheduler|DeletionByTaintManager"}[15m]) == 1
              )
            ) >= 10
          for: 2m
          labels:
            severity: info
            component: kubernetes-scheduling
          annotations:
            summary: "Namespace {{ $labels.namespace }} had {{ $value }} {{ $labels.reason }} pod disruptions in 15m"
            description: >-
              {{ $value }} pods in namespace {{ $labels.namespace }} received a DisruptionTarget condition
              with reason={{ $labels.reason }} in the last 15 minutes. Confirm whether an expected node drain,
              autoscaler consolidation, or preemption wave is underway.
```

---

## Live Unit Testing Dense vs. Sparse Behavior with `promtool`

Never rely on eyeballing PromQL before upgrading an alerting dependency. You can prove every failure mode and verify your replacement rules offline in CI with `promtool test rules`.

Save the extracted `spec.groups` from the `PrometheusRule` above as `prod-rules.yaml`, save the two broken comparison rules as `comparison-rules.yaml`:

```yaml
groups:
  - name: comparison-rules
    interval: 1m
    rules:
      - alert: LegacyTerminatingEqZero
        expr: |
          (
            count(kube_pod_deletion_timestamp) by (namespace, pod)
            *
            count(kube_pod_status_reason{reason="NodeLost"} == 0) by (namespace, pod)
          ) > 0
        for: 5m

      - alert: NaiveV220UnlessNoValueCheck
        expr: |
          count(kube_pod_deletion_timestamp) by (namespace, pod)
          unless
          count(kube_pod_status_reason{reason="NodeLost"}) by (namespace, pod)
        for: 5m
```

Then run this unit test suite (`rules-test.yaml`):

```yaml
rule_files:
  - comparison-rules.yaml
  - prod-rules.yaml

evaluation_interval: 1m

tests:
  # 1. Dense KSM <= v2.19.1 input: proves naive `unless` without `== 1` silently fails,
  #    while our version-agnostic PodsBlockedInTerminatingState fires cleanly.
  - name: "KSM v2.19.1 dense mode - naive unless without == 1 breaks"
    interval: 1m
    input_series:
      - series: 'kube_pod_deletion_timestamp{namespace="payments",pod="checkout-stuck",uid="u1"}'
        values: '30x10'
      - series: 'kube_pod_status_reason{namespace="payments",pod="checkout-stuck",uid="u1",reason="NodeLost"}'
        values: '0x10'
      - series: 'kube_pod_status_phase{namespace="payments",pod="checkout-stuck",uid="u1",phase="Running"}'
        values: '1x10'
      - series: 'kube_pod_info{namespace="payments",pod="checkout-stuck",uid="u1",node="node-a",created_by_kind="ReplicaSet",created_by_name="checkout-7f9d"}'
        values: '1x10'
    alert_rule_test:
      - eval_time: 6m
        alertname: NaiveV220UnlessNoValueCheck
        exp_alerts: []
      - eval_time: 6m
        alertname: PodsBlockedInTerminatingState
        exp_alerts:
          - exp_labels:
              severity: warning
              component: kubernetes-workloads
              namespace: payments
              pod: checkout-stuck
              uid: u1
              node: node-a
              created_by_kind: ReplicaSet
              created_by_name: checkout-7f9d
            exp_annotations:
              summary: "Pod payments/checkout-stuck is stuck in Terminating state"
              description: "Pod payments/checkout-stuck (owner ReplicaSet/checkout-7f9d on node node-a) has been Terminating for more than 5 minutes without NodeLost. Inspect pod finalizers, preStop hooks, and CSI volume detachment."

  # 2. Sparse KSM v2.20.0 input: proves legacy `== 0` silently fails, grace-period
  #    protection avoids paging on postgres-0 at 7m, and NodeLost routes to PodUnknownNodeLost.
  - name: "KSM v2.20.0 sparse mode - legacy == 0 fails, grace-aware and NodeLost rules fire"
    interval: 1m
    input_series:
      # 30s grace period -> deletionTimestamp = 30 (no NodeLost row emitted in v2.20!)
      - series: 'kube_pod_deletion_timestamp{namespace="payments",pod="checkout-stuck",uid="u1"}'
        values: '30x18'
      - series: 'kube_pod_status_phase{namespace="payments",pod="checkout-stuck",uid="u1",phase="Running"}'
        values: '1x18'
      - series: 'kube_pod_info{namespace="payments",pod="checkout-stuck",uid="u1",node="node-a",created_by_kind="ReplicaSet",created_by_name="checkout-7f9d"}'
        values: '1x18'
      # 600s grace period -> deletionTimestamp = 600 (still draining at 7m, overdue past 12m!)
      - series: 'kube_pod_deletion_timestamp{namespace="db",pod="postgres-0",uid="u3"}'
        values: '600x18'
      - series: 'kube_pod_status_phase{namespace="db",pod="postgres-0",uid="u3",phase="Running"}'
        values: '1x18'
      - series: 'kube_pod_info{namespace="db",pod="postgres-0",uid="u3",node="node-b",created_by_kind="StatefulSet",created_by_name="postgres"}'
        values: '1x18'
      # Unreachable node -> reason="NodeLost" 1 IS emitted
      - series: 'kube_pod_deletion_timestamp{namespace="payments",pod="dead-node-pod",uid="u2"}'
        values: '30x18'
      - series: 'kube_pod_status_reason{namespace="payments",pod="dead-node-pod",uid="u2",reason="NodeLost"}'
        values: '1x18'
      - series: 'kube_pod_status_phase{namespace="payments",pod="dead-node-pod",uid="u2",phase="Running"}'
        values: '1x18'
      - series: 'kube_pod_info{namespace="payments",pod="dead-node-pod",uid="u2",node="node-dead",created_by_kind="StatefulSet",created_by_name="ledger"}'
        values: '1x18'
    alert_rule_test:
      - eval_time: 7m
        alertname: LegacyTerminatingEqZero
        exp_alerts: []
      - eval_time: 7m
        alertname: PodTerminationGracePeriodExceeded
        exp_alerts:
          - exp_labels:
              severity: critical
              component: kubernetes-workloads
              namespace: payments
              pod: checkout-stuck
              uid: u1
              node: node-a
              created_by_kind: ReplicaSet
              created_by_name: checkout-7f9d
            exp_annotations:
              summary: "Pod payments/checkout-stuck exceeded its termination grace period"
              description: "Pod payments/checkout-stuck on node node-a is 6m 30s past its scheduled deletionTimestamp deadline. Graceful termination failed; inspect pod finalizers, container runtime, and kubelet logs."
      - eval_time: 7m
        alertname: PodUnknownNodeLost
        exp_alerts:
          - exp_labels:
              severity: critical
              component: kubernetes-nodes
              namespace: payments
              pod: dead-node-pod
              uid: u2
              node: node-dead
              created_by_kind: StatefulSet
              created_by_name: ledger
            exp_annotations:
              summary: "Pod payments/dead-node-pod is Unknown due to unreachable node node-dead"
              description: "Pod payments/dead-node-pod on node node-dead has status Unknown or deletionTimestamp with reason=NodeLost for over 5 minutes. Investigate node health and kubelet connectivity before force-deleting StatefulSet pods."

  # 3. Sparse edge-detection proof: changes(), delta(), increase() all return 0 on absent -> 1 -> 1,
  #    while zero-fill fallback preserves 0 on healthy namespaces.
  - name: "Sparse first-appearance edge-detection traps vs max_over_time"
    interval: 1m
    input_series:
      - series: 'kube_pod_status_reason{namespace="dense-ns",pod="evicted-dense",uid="d1",reason="Evicted"}'
        values: '0 0 0 1 1 1'
      - series: 'kube_pod_status_reason{namespace="sparse-ns",pod="evicted-sparse",uid="s1",reason="Evicted"}'
        values: '_ _ _ 1 1 1'
      - series: 'kube_pod_info{namespace="healthy-ns",pod="web-1",uid="h1",node="node-a"}'
        values: '1x6'
      - series: 'kube_pod_info{namespace="sparse-ns",pod="evicted-sparse",uid="s1",node="node-a"}'
        values: '1x6'
    promql_expr_test:
      - expr: 'changes(kube_pod_status_reason{reason="Evicted"}[10m])'
        eval_time: 5m
        exp_samples:
          - labels: '{namespace="dense-ns",pod="evicted-dense",uid="d1",reason="Evicted"}'
            value: 1
          - labels: '{namespace="sparse-ns",pod="evicted-sparse",uid="s1",reason="Evicted"}'
            value: 0
      - expr: 'increase(kube_pod_status_reason{reason="Evicted"}[10m])'
        eval_time: 5m
        exp_samples:
          - labels: '{namespace="dense-ns",pod="evicted-dense",uid="d1",reason="Evicted"}'
            value: 1
          - labels: '{namespace="sparse-ns",pod="evicted-sparse",uid="s1",reason="Evicted"}'
            value: 0
      - expr: '(count by (namespace) (max by (namespace, pod, uid) (kube_pod_status_reason{reason="Evicted"} == 1))) or (count by (namespace) (kube_pod_info) * 0)'
        eval_time: 5m
        exp_samples:
          - labels: '{namespace="dense-ns"}'
            value: 1
          - labels: '{namespace="sparse-ns"}'
            value: 1
          - labels: '{namespace="healthy-ns"}'
            value: 0

  # 4. KSM rollout deduplication proof: 3 evicted pods scraped across two KSM pod
  #    instances inside [15m] must count as 3 (not 6) and must NOT false-fire >= 5.
  - name: "KSM rollout inside 15m window does not double-count PodEvictionBurst"
    interval: 1m
    input_series:
      - series: 'kube_pod_status_reason{instance="10.0.0.1:8080",namespace="payments",pod="p1",uid="u1",reason="Evicted"}'
        values: '1 1 1 _ _ _ _'
      - series: 'kube_pod_status_reason{instance="10.0.0.2:8080",namespace="payments",pod="p1",uid="u1",reason="Evicted"}'
        values: '_ _ 1 1 1 1 1'
      - series: 'kube_pod_status_reason{instance="10.0.0.1:8080",namespace="payments",pod="p2",uid="u2",reason="Evicted"}'
        values: '1 1 1 _ _ _ _'
      - series: 'kube_pod_status_reason{instance="10.0.0.2:8080",namespace="payments",pod="p2",uid="u2",reason="Evicted"}'
        values: '_ _ 1 1 1 1 1'
      - series: 'kube_pod_status_reason{instance="10.0.0.1:8080",namespace="payments",pod="p3",uid="u3",reason="Evicted"}'
        values: '1 1 1 _ _ _ _'
      - series: 'kube_pod_status_reason{instance="10.0.0.2:8080",namespace="payments",pod="p3",uid="u3",reason="Evicted"}'
        values: '_ _ 1 1 1 1 1'
    promql_expr_test:
      - expr: 'count by (namespace) (max by (namespace, pod, uid) (max_over_time(kube_pod_status_reason{reason="Evicted"}[15m]) == 1))'
        eval_time: 5m
        exp_samples:
          - labels: '{namespace="payments"}'
            value: 3
    alert_rule_test:
      - eval_time: 5m
        alertname: PodEvictionBurst
        exp_alerts: []
```

Run both syntax validation and unit tests using the official Prometheus container image (`v3.16.0`):

```bash
docker run --rm -v "$PWD":/rules:ro --entrypoint promtool \
  quay.io/prometheus/prometheus:v3.16.0 check rules /rules/prod-rules.yaml

docker run --rm -v "$PWD":/rules:ro --entrypoint promtool \
  quay.io/prometheus/prometheus:v3.16.0 test rules /rules/rules-test.yaml
```

Verified output:

```text
Checking /rules/prod-rules.yaml
  SUCCESS: 5 rules found

Processing test file: /rules/rules-test.yaml
  SUCCESS
```

Notice how cleanly Test 3 confirms the math: at `t=5m`, `changes()` and `increase()` evaluate to `1` on the dense `0 0 0 1 1 1` series (`v2.19.1`), and to **`0`** on the sparse `_ _ _ 1 1 1` series (`v2.20.0`). Meanwhile, in Test 2, `postgres-0` (with `deletionTimestamp = 600`) stays silent at `t=7m` while still draining, and only fires `PodTerminationGracePeriodExceeded` if it remains stuck past its 600s deadline plus 120s grace buffer plus the `3m` `for:` window.

---

## Auditing Existing Cluster Rules Before Upgrading to KSM `v2.20.0`

Because version-agnostic rules (`unless ... (kube_pod_status_reason{...} == 1)` and `max_over_time(... == 1)`) work identically on both `v2.19.x` and `v2.20.0`, always migrate and verify your alerts **before** bumping the `kube-state-metrics` image tag.

```mermaid
flowchart TD
    Export["1. Export cluster PrometheusRules or point at GitOps rules dir"]
    Audit["2. Run audit_ksm_220_rules.py (flag == 0, changes(), missing == 1, unscoped Other)"]
    Rewrite["3. Update rules to version-agnostic PromQL (unless + == 1, max_over_time, zero-fill)"]
    Test["4. Validate with promtool check rules and promtool test rules"]
    DeployRules["5. Roll out updated PrometheusRules while still on KSM v2.19.x"]
    UpgradeKSM["6. Upgrade kube-state-metrics to v2.20.0"]
    Verify["7. Verify /metrics cardinality drop and test Grafana panels for No Data"]

    Export --> Audit --> Rewrite --> Test --> DeployRules --> UpgradeKSM --> Verify
```

Save this Python 3 audit script (`audit_ksm_220_rules.py`, requiring only `PyYAML`) to scan a GitOps directory of YAML manifests, a saved cluster dump, or stdin (`-`) piped straight from `kubectl get prometheusrules -A -o yaml`:

```python
#!/usr/bin/env python3
"""Audit PrometheusRule manifests and Prometheus rule files for KSM v2.20 sparse kube_pod_status_reason hazards."""
import re
import sys
from pathlib import Path
import yaml

METRIC = r"(?<![A-Za-z0-9_:])kube_pod_status_reason(?![A-Za-z0-9_:])"
EDGE_FUNCS = ("changes", "resets", "delta", "idelta", "increase", "rate", "irate", "deriv")
EDGE_OPEN_RE = re.compile(r"\b(?:" + "|".join(EDGE_FUNCS) + r")\s*\(", re.IGNORECASE)
SELECTOR_RE = re.compile(
    METRIC + r"(\s*\{[^}]*\})?(\s*(?:==|!=|<=|>=|<|>)\s*(?:(?i:bool)\s+)?[0-9.]+)?"
)


def strip_promql(expr: str):
    """Return (masked, uncommented) where # comments are stripped and masked blanks quoted literals."""
    masked, uncommented = [], []
    i, n = 0, len(expr)
    while i < n:
        ch = expr[i]
        if ch == "#":
            while i < n and expr[i] != "\n":
                i += 1
            masked.append(" ")
            uncommented.append(" ")
        elif ch in ('"', "'"):
            quote = ch
            masked.append(quote)
            uncommented.append(quote)
            i += 1
            while i < n and expr[i] != quote:
                if expr[i] == "\\" and i + 1 < n:
                    uncommented.append(expr[i : i + 2])
                    i += 2
                else:
                    uncommented.append(expr[i])
                    i += 1
            if i < n:
                masked.append(quote)
                uncommented.append(quote)
                i += 1
        elif ch == "`":
            masked.append("`")
            uncommented.append("`")
            i += 1
            while i < n and expr[i] != "`":
                uncommented.append(expr[i])
                i += 1
            if i < n:
                masked.append("`")
                uncommented.append("`")
                i += 1
        else:
            masked.append(ch)
            uncommented.append(ch)
            i += 1
    return " ".join("".join(masked).split()), " ".join("".join(uncommented).split())


def has_edge_func_on_metric(masked: str) -> bool:
    """Return True if kube_pod_status_reason appears inside a balanced edge-detection call."""
    for m in EDGE_OPEN_RE.finditer(masked):
        depth, i = 1, m.end()
        while i < len(masked) and depth > 0:
            if masked[i] == "(":
                depth += 1
            elif masked[i] == ")":
                depth -= 1
            i += 1
        if re.search(METRIC, masked[m.end() : i]):
            return True
    return False


def parse_cmp(raw_cmp: str):
    """Parse comparison clause into (operator, has_bool, numeric_value)."""
    m = re.match(r"\s*(==|!=|<=|>=|<|>)\s*(bool\s+)?([0-9.]+)", raw_cmp or "", re.IGNORECASE)
    if not m:
        return None, False, None
    try:
        return m.group(1), bool(m.group(2)), float(m.group(3))
    except ValueError:
        return None, False, None


def iter_rules(doc):
    """Yield (source_name, group_name, rule_name, rule_kind, expr) from PrometheusRule or raw rule files."""
    if not isinstance(doc, dict):
        return
    kind = doc.get("kind")
    if kind in ("List", "PrometheusRuleList"):
        for item in doc.get("items") or []:
            yield from iter_rules(item)
        return
    if kind == "PrometheusRule":
        meta = doc.get("metadata") if isinstance(doc.get("metadata"), dict) else {}
        spec = doc.get("spec") if isinstance(doc.get("spec"), dict) else {}
        src = f"{meta.get('namespace', 'default')}/{meta.get('name', 'unnamed')}"
        groups = spec.get("groups") or []
    elif "groups" in doc:
        src = "raw-rules"
        groups = doc.get("groups") or []
    else:
        return

    for group in groups:
        if not isinstance(group, dict):
            continue
        gname = group.get("name", "unnamed-group")
        for rule in group.get("rules") or []:
            if not isinstance(rule, dict):
                continue
            raw_expr = rule.get("expr")
            expr = "" if raw_expr is None else str(raw_expr)
            if "alert" in rule:
                yield src, gname, rule["alert"], "alert", expr
            elif "record" in rule:
                yield src, gname, rule["record"], "record", expr


def audit_expr(raw_expr: str, rkind: str):
    masked, uncommented = strip_promql(raw_expr)
    hits = []
    if has_edge_func_on_metric(masked):
        hits.append((
            "HIGH",
            "EDGE_FUNC_ON_SPARSE",
            "Sparse series appear straight at 1 with no 0->1 edge; replace with 'max_over_time(kube_pod_status_reason{...}[window]) == 1'.",
        ))

    for m in SELECTOR_RE.finditer(masked):
        labels = m.group(1) or ""
        op, has_bool, val = parse_cmp(m.group(2))
        prefix = masked[: m.start()]

        if (op == "==" and val == 0.0) or (op == "!=" and val == 1.0) or (op == "<" and val == 1.0):
            hits.append((
                "HIGH",
                "EQ_ZERO_OR_NEQ_ONE",
                "Zero-rows are no longer emitted in KSM v2.20; replace '== 0' / '!= 1' with 'unless ... (kube_pod_status_reason{...} == 1)'.",
            ))

        is_filtering_eq_one = op == "==" and not has_bool and val == 1.0
        if re.search(r"\bunless\b", prefix, re.IGNORECASE) and not is_filtering_eq_one:
            hits.append((
                "MEDIUM",
                "UNLESS_WITHOUT_EQ_ONE",
                "Add '== 1' on kube_pod_status_reason inside 'unless' so the rule works on both KSM <= v2.19 (dense) and >= v2.20 (sparse).",
            ))

        if not re.search(r"\breason\s*[=!~]", labels):
            hits.append((
                "MEDIUM",
                "UNSCOPED_REASON_OTHER",
                "KSM v2.20 emits reason='Other' for unrecognized pod.status.reason values; add an explicit reason matcher if unintended.",
            ))

    if rkind == "record" and re.search(METRIC, masked):
        if re.search(r"\b(?:sum|count)\b", masked, re.IGNORECASE) and not re.search(r"\bor\b", masked, re.IGNORECASE):
            hits.append((
                "LOW",
                "RECORD_NO_ZERO_FILL",
                "Recording rule aggregates sparse kube_pod_status_reason without an 'or' zero-fill fallback; dashboards may show No Data.",
            ))

    if re.search(r"(?<![A-Za-z0-9_:])kube_pod_deletion_timestamp(?![A-Za-z0-9_:])", masked):
        if "NodeLost" not in uncommented:
            hits.append((
                "INFO",
                "DELETION_TS_NO_NODELOST",
                "kube_pod_deletion_timestamp does not exclude reason='NodeLost'; unreachable-node pods will trigger Terminating alerts.",
            ))

    return hits


def audit_stream(text: str, label: str):
    findings = []
    for doc in yaml.safe_load_all(text):
        for src, gname, rname, rkind, expr in iter_rules(doc):
            for sev, code, hint in audit_expr(expr, rkind):
                findings.append((sev, code, label, f"{src}::{gname}::{rname}", hint))
    return findings


def main(paths):
    all_findings = []
    errors = 0
    for raw in paths:
        if raw == "-":
            try:
                all_findings.extend(audit_stream(sys.stdin.read(), "<stdin>"))
            except yaml.YAMLError as exc:
                print(f"[ERROR] Failed to parse YAML from stdin: {exc}", file=sys.stderr)
                errors += 1
            continue

        p = Path(raw)
        if not p.exists():
            print(f"[ERROR] Path not found: {p}", file=sys.stderr)
            errors += 1
            continue

        files = sorted(p.rglob("*.y*ml")) if p.is_dir() else [p]
        for f in files:
            try:
                text = f.read_text(encoding="utf-8")
                all_findings.extend(audit_stream(text, str(f)))
            except (OSError, yaml.YAMLError) as exc:
                print(f"[ERROR] Skipping {f}: {exc}", file=sys.stderr)
                errors += 1

    if not all_findings and not errors:
        print("OK: 0 KSM v2.20 kube_pod_status_reason hazards found.")
        return 0

    for sev, code, fpath, loc, hint in all_findings:
        print(f"[{sev}] {code} | {fpath} | {loc}\n  -> {hint}")
    high_or_med = sum(1 for f in all_findings if f[0] in ("HIGH", "MEDIUM"))
    if all_findings:
        print(f"\nSummary: {len(all_findings)} finding(s) ({high_or_med} HIGH/MEDIUM).")
    if errors:
        return 2
    return 1 if high_or_med else 0


if __name__ == "__main__":
    if len(sys.argv) < 2:
        print(f"Usage: {sys.argv[0]} <rule-file-or-dir|-> [...]", file=sys.stderr)
        sys.exit(2)
    sys.exit(main(sys.argv[1:]))
```

Run it against live cluster rules or your GitOps repository:

```bash
kubectl get prometheusrules -A -o yaml | python3 audit_ksm_220_rules.py -
```

Sample output on a legacy rule set versus our updated manifest:

```text
[HIGH] EQ_ZERO_OR_NEQ_ONE | legacy-broken-rules.yaml | monitoring/legacy-pod-alerts::legacy-pod-state::PodsBlockedInTerminatingState
  -> Zero-rows are no longer emitted in KSM v2.20; replace '== 0' / '!= 1' with 'unless ... (kube_pod_status_reason{...} == 1)'.
[MEDIUM] UNLESS_WITHOUT_EQ_ONE | legacy-broken-rules.yaml | monitoring/legacy-pod-alerts::legacy-pod-state::MixedFleetTrapTerminating
  -> Add '== 1' on kube_pod_status_reason inside 'unless' so the rule works on both KSM <= v2.19 (dense) and >= v2.20 (sparse).
[HIGH] EDGE_FUNC_ON_SPARSE | legacy-broken-rules.yaml | monitoring/legacy-pod-alerts::legacy-pod-state::PodEvictedEdgeBroken
  -> Sparse series appear straight at 1 with no 0->1 edge; replace with 'max_over_time(kube_pod_status_reason{...}[window]) == 1'.
[MEDIUM] UNSCOPED_REASON_OTHER | legacy-broken-rules.yaml | monitoring/legacy-pod-alerts::legacy-pod-state::AnyPodStatusReasonUnscoped
  -> KSM v2.20 emits reason='Other' for unrecognized pod.status.reason values; add an explicit reason matcher if unintended.
[LOW] RECORD_NO_ZERO_FILL | legacy-broken-rules.yaml | monitoring/legacy-pod-alerts::legacy-pod-state::namespace:kube_pod_evicted:count
  -> Recording rule aggregates sparse kube_pod_status_reason without an 'or' zero-fill fallback; dashboards may show No Data.

Summary: 5 finding(s) (4 HIGH/MEDIUM).
```

After updating the rules to the `PrometheusRule` manifest above, the script exits `0`:

```text
OK: 0 KSM v2.20 kube_pod_status_reason hazards found.
```

Also scan your Grafana dashboard JSON exports for any panel referencing `kube_pod_status_reason`:

```bash
grep -rn "kube_pod_status_reason" ./dashboards/
```

---

## Triaging Firing Terminating-Pod Alerts

Once your alerts are firing reliably again, responders need a clear path from the alert labels (`namespace`, `pod`, `node`, `created_by_kind`, `created_by_name`) to root cause without running destructive `--force` deletes prematurely on stateful workloads.

```mermaid
flowchart TD
    Alert["Alert Fires (PodsBlockedInTerminatingState / PodTerminationGracePeriodExceeded / PodUnknownNodeLost)"]
    IsNodeLost{"Alert is PodUnknownNodeLost or node NotReady?"}
    CheckNode["Inspect node and kubelet: kubectl describe node"]
    CheckFin{"Pod has non-empty metadata.finalizers?"}
    FixFin["Check owning controller/operator logs before removing orphaned finalizer"]
    CheckEvents["Check kubectl describe pod: FailedKillPod / preStop / VolumeAttachment"]
    CheckCSI{"Volume unmount / CSI detach error?"}
    FixCSI["Inspect CSI node plugin and VolumeAttachment objects"]
    FixRuntime["Inspect containerd/CRI and kubelet logs on the node"]

    Alert --> IsNodeLost
    IsNodeLost -- "Yes" --> CheckNode
    IsNodeLost -- "No" --> CheckFin
    CheckFin -- "Yes" --> FixFin
    CheckFin -- "No" --> CheckEvents
    CheckEvents --> CheckCSI
    CheckCSI -- "Yes" --> FixCSI
    CheckCSI -- "No" --> FixRuntime
```

| Alert Name | Severity | Owner Team | First Diagnostic Command | Safe Remediation |
| :--- | :--- | :--- | :--- | :--- |
| `PodsBlockedInTerminatingState` | `warning` | App / Workload | `kubectl get pod <pod> -n <ns> -o jsonpath='{.metadata.finalizers} {.spec.terminationGracePeriodSeconds}'` | Confirm if inside a long grace window; inspect `preStop` hook or controller finalizer |
| `PodTerminationGracePeriodExceeded` | `critical` | App / Platform | `kubectl describe pod <pod> -n <ns>` and `kubectl get volumeattachments` | Fix crashed finalizer controller (see [finalizer troubleshooting guide](https://oneuptime.com/blog/post/2026-02-09-pod-stuck-terminating-finalizer/view)) or resolve CSI detach hang |
| `PodUnknownNodeLost` | `critical` | Infrastructure / SRE | `kubectl get node <node>` and check cloud instance / kubelet health | Fence or recover the node first; never blindly `--force` delete StatefulSet pods while the old node may still write to shared storage |
| `PodEvictionBurst` | `warning` | Infrastructure / SRE | `kubectl get nodes -o custom-columns='NAME:.metadata.name,ACTIVE_CONDITIONS:.status.conditions[?(@.status=="True")].type'` | Relieve node memory or ephemeral-storage pressure; tighten pod resource limits |
| `PodDisruptionEvictionBurst` | `info` | Platform / Scheduling | `kubectl get events -n <ns> --sort-by='.lastTimestamp'` | Correlate `Preempted`, `TaintManagerEviction`, and `Killing` events with cluster upgrades, Karpenter consolidation, or PDB-aware node drains |

---

## Routing Updated KSM `v2.20` Alerts into OneUptime

Splitting `PodUnknownNodeLost` (`component="kubernetes-nodes"`) from `PodsBlockedInTerminatingState` and `PodTerminationGracePeriodExceeded` (`component="kubernetes-workloads"`) lets Alertmanager route infrastructure incidents and application finalizer hangs to separate on-call policies automatically.

With OneUptime's [Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager), create two **Incoming Request** monitors (one for Kubernetes workloads, one for Kubernetes nodes) with:

- **Offline criteria:** Request Body contains `"status":"firing"`, with **Group incidents and alerts by a payload field** set to `requestBody.alerts[*].fingerprint`, recovery field `requestBody.alerts[*].status`, and recovery value `resolved`.
- **Online criteria:** Request Body contains `"status":"resolved"`.

Then point Alertmanager at each monitor's heartbeat webhook URL (verified with `amtool check-config` from `quay.io/prometheus/alertmanager:v0.35.1`):

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: oneuptime-workloads
  group_by: ["alertname", "namespace", "pod"]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers:
        - alertname="PodUnknownNodeLost"
      receiver: oneuptime-infra-nodes
      group_by: ["alertname", "node"]
    - matchers:
        - alertname=~"PodsBlockedInTerminatingState|PodTerminationGracePeriodExceeded|PodEvictionBurst"
      receiver: oneuptime-workloads
      group_by: ["alertname", "namespace", "pod"]

receivers:
  - name: oneuptime-workloads
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/YOUR_WORKLOADS_MONITOR_SECRET"
        send_resolved: true
  - name: oneuptime-infra-nodes
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/YOUR_INFRA_NODES_MONITOR_SECRET"
        send_resolved: true
```

Each firing pod alert opens its own incident keyed by Alertmanager's `fingerprint` (so two pods stuck simultaneously in different namespaces track independently) and auto-resolves as soon as the pod finishes terminating and its `kube_pod_deletion_timestamp` series disappears. If you ship `kube-state-metrics` directly into OneUptime over an [OpenTelemetry Collector pipeline](https://oneuptime.com/docs/en/telemetry/open-telemetry), you can evaluate these same sparse-safe queries inside [OneUptime Metrics Monitors](https://oneuptime.com/docs/en/monitor/metrics-monitor) without maintaining a separate Alertmanager cluster.

If you are auditing the rest of your `kube-state-metrics` configuration during your `v2.20` upgrade, check out our related guides on [restoring missing node labels with `--metric-labels-allowlist`](https://oneuptime.com/blog/post/2026-12-04-restore-missing-node-labels-kube-state-metrics-allowlist/view) and [measuring Kubernetes pod pending time with kube-state-metrics](https://oneuptime.com/blog/post/2026-11-15-how-to-measure-kubernetes-pod-pending-time-with-kube-state-metrics/view).
