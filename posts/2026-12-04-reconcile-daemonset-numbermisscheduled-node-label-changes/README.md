# How to Reconcile DaemonSet numberMisscheduled After Node Label Changes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Scheduling, Troubleshooting, Observability

Description: Diagnose and clear Kubernetes DaemonSet status.numberMisscheduled after node label or taint changes using controller internals, jq audits, and PromQL alerts.

You relabel a pool of worker nodes to pull them out of a GPU or ingress cohort. Five minutes later, Prometheus or OneUptime pages on `kube_daemonset_status_number_misscheduled > 0`. You run `kubectl get daemonset -A` and everything looks green: `DESIRED`, `CURRENT`, `READY`, and `AVAILABLE` all match.

That first surprise is built into `kubectl`: the default table printer in Kubernetes (`pkg/printers/internalversion/printers.go` in `v1.37.3`) displays `DESIRED`, `CURRENT`, `READY`, `UP-TO-DATE`, `AVAILABLE`, `NODE SELECTOR`, and `AGE` - it omits `status.numberMisscheduled` completely. Unless you run `kubectl describe ds` or inspect `.status.numberMisscheduled` explicitly, the cluster looks healthy while your alerting rules keep firing.

Worse, teams often misread what `numberMisscheduled > 0` actually means and restart `kube-controller-manager` or force-delete pods blindly. Depending on whether you changed a node label, applied a `NoSchedule` taint, hit a stuck finalizer, or triggered a `maxSurge` rolling update, the DaemonSet controller is either already deleting the pod, deliberately leaving it running, or stuck on a real reconciliation edge case.

This guide walks through the exact controller source code in Kubernetes `v1.37.3`, maps every condition that drives `status.numberMisscheduled`, gives you a tested `kubectl` + `jq` audit script that pinpoints the offending pods and root causes, and finishes with noise-free PromQL alerts.

## Why kubectl get ds Hides status.numberMisscheduled

Before changing any pods or labels, expose the counter directly across your cluster:

```bash
kubectl get daemonsets -A -o custom-columns=\
NAMESPACE:.metadata.namespace,\
NAME:.metadata.name,\
DESIRED:.status.desiredNumberScheduled,\
CURRENT:.status.currentNumberScheduled,\
READY:.status.numberReady,\
MISSCHEDULED:.status.numberMisscheduled,\
GEN:.metadata.generation,\
OBS_GEN:.status.observedGeneration
```

You can also read the line in `kubectl describe daemonset <name> -n <namespace>`:

```text
Desired Number of Nodes Scheduled: 2
Current Number of Nodes Scheduled: 2
Number of Nodes Scheduled with Up-to-date Pods: 2
Number of Nodes Scheduled with Available Pods: 2
Number of Nodes Misscheduled: 4
```

In [`pkg/apis/apps/types.go` (v1.37.3, lines 727-735)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/apps/types.go#L727-L735), Kubernetes defines `NumberMisscheduled` concisely:

```go
type DaemonSetStatus struct {
	// The number of nodes that are running at least 1
	// daemon pod and are supposed to run the daemon pod.
	CurrentNumberScheduled int32

	// The number of nodes that are running the daemon pod, but are
	// not supposed to run the daemon pod.
	NumberMisscheduled int32
```

Two implementation details in [`pkg/controller/daemon/daemon_controller.go` (v1.37.3, lines 1208-1255)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/daemon_controller.go#L1208-L1255) explain almost every production surprise around this metric:

```go
for _, node := range nodeList {
	shouldRun, _ := nodeShouldRunDaemonPod(logger, node, ds, tolerations, requiredNodeAffinity)
	scheduled := len(nodeToDaemonPods[node.Name]) > 0

	if shouldRun {
		desiredNumberScheduled++
		if !scheduled {
			continue
		}
		currentNumberScheduled++
		// ... update numberReady, numberAvailable, updatedNumberScheduled
	} else {
		if scheduled {
			numberMisscheduled++
		}
	}
}
```

Look closely at what `updateDaemonSetStatus` counts and ignores:

1. **It checks only `shouldRun`, never `shouldContinueRunning`.** Any node where `shouldRun` is `false` and `nodeToDaemonPods[node.Name]` is non-empty increments `numberMisscheduled` - even when the controller intentionally leaves the pod running.
2. **Terminating and Pending pods still count as `scheduled`.** `getNodesToDaemonPods(ctx, ds, false)` ([`daemon_controller.go`, lines 793-819](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/daemon_controller.go#L793-L819)) skips a pod only when it is both terminal (`Failed` or `Succeeded`) and has `metadata.deletionTimestamp != nil`. A `Running` pod waiting out `terminationGracePeriodSeconds` or blocked on a finalizer remains in `nodeToDaemonPods`.
3. **Unscheduled `Pending` pods count too.** `util.GetTargetNodeName(pod)` ([`pkg/controller/daemon/util/daemonset_util.go`, lines 226-260](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/util/daemonset_util.go#L226-L260)) falls back to the injected `metadata.name` `nodeAffinity` `matchFields` entry when `spec.nodeName` is empty, so a stuck `Pending` DaemonSet pod still increments `numberMisscheduled` for its target node.

## Inside nodeShouldRunDaemonPod: The Two Booleans That Control Everything

Every reconciliation loop in the DaemonSet controller revolves around [`nodeShouldRunDaemonPod()` (`daemon_controller.go`, lines 1410-1444)](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/daemon_controller.go#L1410-L1444), which returns two distinct booleans:

- **`shouldRun`**: Should a DaemonSet pod be created on this node if none exists yet?
- **`shouldContinueRunning`**: Should an already existing DaemonSet pod be allowed to remain on this node?

Here is the exact decision logic inside `v1.37.3`:

```mermaid
flowchart TD
    Start["nodeShouldRunDaemonPod(node, ds)"] --> NameCheck{"spec.template.spec.nodeName set and != node.Name?"}
    NameCheck -->|Yes| RetFF1["Return (shouldRun=false, shouldContinueRunning=false)"]
    NameCheck -->|No| AffCheck{"nodeSelector AND requiredDuringSchedulingIgnoredDuringExecution match node?"}
    AffCheck -->|No| RetFF2["Return (shouldRun=false, shouldContinueRunning=false)"]
    AffCheck -->|Yes| TaintAll{"Any untolerated NoExecute or NoSchedule taint?"}
    TaintAll -->|No| RetTT["Return (shouldRun=true, shouldContinueRunning=true)"]
    TaintAll -->|Yes| TaintNoExec{"Any untolerated NoExecute taint?"}
    TaintNoExec -->|Yes| RetFF3["Return (shouldRun=false, shouldContinueRunning=false)"]
    TaintNoExec -->|No, only NoSchedule| RetFT["Return (shouldRun=false, shouldContinueRunning=true)"]

    RetFF1 --> ActDel["manage(): DeletePod on node; numberMisscheduled > 0 until pod disappears"]
    RetFF2 --> ActDel
    RetFF3 --> ActDel
    RetFT --> ActKeep["manage(): Keep running pod; status sets numberMisscheduled++ indefinitely"]
    RetTT --> ActOK["manage(): Create or keep pod; desired++ and numberMisscheduled stays 0"]
```

Three behaviors in that flowchart regularly catch experienced Kubernetes operators off guard:

### 1. requiredDuringSchedulingIgnoredDuringExecution Is Not Ignored During Execution for DaemonSets

For Deployments and standalone Pods, `requiredDuringSchedulingIgnoredDuringExecution` means the scheduler evaluates node labels once at scheduling time and existing Pods stay put if labels later change. **DaemonSets do not work that way.**

`NewRequiredNodeAffinity(ds.Spec.Template.Spec.NodeSelector, ds.Spec.Template.Spec.Affinity)` evaluates both `nodeSelector` and `affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution`. When either stops matching a node's labels, `fitsNodeAffinity` becomes `false` and `nodeShouldRunDaemonPod` returns `(false, false)`. In `podsShouldBeOnNode` ([`daemon_controller.go`, lines 957-965](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/daemon_controller.go#L957-L965)), `!shouldContinueRunning && exists` immediately schedules every non-deleting pod on that node for deletion.

### 2. OnDelete Does Not Prevent Deletion After a Node Label Change

A common myth is that removing a node label leaves DaemonSet pods behind when `spec.updateStrategy.type: OnDelete` is set. Look at `updateDaemonSet()` ([`daemon_controller.go`, lines 970-987](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/daemon_controller.go#L970-L987)): `dsc.manage()` executes **before** the `UpdateStrategy` switch. Deleting pods where `shouldContinueRunning == false` happens identically under `OnDelete` and `RollingUpdate`. (If you are specifically auditing stale container images left behind by `OnDelete`, see [Find DaemonSet Pods with Old Images Under OnDelete](https://oneuptime.com/blog/post/2026-12-01-how-to-find-daemonset-pods-still-running-an-old-image-under-the-ondelete-strategy/view).)

### 3. PodDisruptionBudgets Do Not Block DaemonSet Deletions, and Cordon Does Not Trigger Misscheduled

`syncNodes` deletes pods via `RealPodControl.DeletePod()`, which calls the Pods `Delete` API directly - not the `Eviction` subresource - so a PodDisruptionBudget cannot hold a DaemonSet pod on an ineligible node.

Meanwhile, running `kubectl cordon` sets `node.spec.unschedulable=true` and adds taint `node.kubernetes.io/unschedulable:NoSchedule`. Because `AddOrUpdateDaemonPodTolerations` ([`daemonset_util.go`, lines 48-102](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/util/daemonset_util.go#L48-L102)) automatically injects tolerations for `not-ready:NoExecute`, `unreachable:NoExecute`, `disk-pressure:NoSchedule`, `memory-pressure:NoSchedule`, `pid-pressure:NoSchedule`, `unschedulable:NoSchedule`, and (when `hostNetwork: true`) `network-unavailable:NoSchedule`, cordoning a node keeps `(shouldRun=true, shouldContinueRunning=true)` and does not increment `numberMisscheduled`. For keeping an optional agent off a maintenance node properly, see [How to Keep a DaemonSet Off a Maintenance Node When Cordon Alone Does Not Work](https://oneuptime.com/blog/post/2026-12-01-how-to-keep-a-daemonset-off-a-maintenance-node-when-cordon-alone-does-not-work/view).

### Complete Eligibility and Misscheduled Matrix

| Trigger / Scheduling Change | `shouldRun` | `shouldContinueRunning` | `manage()` Action on Existing Pod | `status.numberMisscheduled` Effect |
| --- | --- | --- | --- | --- |
| Node label changed - `nodeSelector` no longer matches | `false` | `false` | Calls `DeletePod` immediately (both `RollingUpdate` and `OnDelete`) | Increments while pod is terminating; drops to `0` once pod is gone or terminal + deleted |
| Node label changed - `requiredDuringSchedulingIgnoredDuringExecution` no longer matches | `false` | `false` | Calls `DeletePod` immediately | Increments while pod is terminating; drops to `0` once pod is gone or terminal + deleted |
| Node label changed - `preferredDuringSchedulingIgnoredDuringExecution` no longer matches | `true` | `true` | Keeps pod (soft affinity is ignored by `nodeShouldRunDaemonPod`) | Stays `0` |
| `spec.template.spec.nodeName` does not match node | `false` | `false` | Calls `DeletePod` immediately | Increments while terminating; drops to `0` once gone |
| Untolerated `NoExecute` taint added to node | `false` | `false` | Calls `DeletePod` (and taint eviction controller evicts) | Increments while terminating; drops to `0` once gone |
| Untolerated `NoSchedule` taint added to node (or toleration removed from DS) | `false` | `true` | Keeps existing pod running | Increments on next DS sync and stays `> 0` until pod is deleted, tainted `NoExecute`, or rotated out by a `RollingUpdate` |
| Untolerated `PreferNoSchedule` taint added to node | `true` | `true` | Keeps pod (`predicates()` only checks `NoSchedule` and `NoExecute`) | Stays `0` |
| `kubectl cordon` (`node.kubernetes.io/unschedulable:NoSchedule`) | `true` | `true` | Keeps pod (auto-tolerated by DaemonSet default tolerations) | Stays `0` |

## Trace the Timeline: Label Removal vs NoSchedule Taint

Watching the control-plane sequence side by side explains why two visually identical alerts (`numberMisscheduled = 1`) behave completely differently:

```mermaid
sequenceDiagram
    participant Ops as Operator
    participant API as kube-apiserver
    participant DSC as DaemonSet Controller
    participant Kubelet as Node Kubelet

    Note over Ops,Kubelet: Path A - Node label removed (nodeSelector or required nodeAffinity breaks)
    Ops->>API: kubectl label node worker-03 workload=general --overwrite
    API-->>DSC: Node update event (Labels changed -> nodeUpdateQueue)
    DSC->>DSC: syncNodeUpdate(): shouldRun=false, shouldContinueRunning=false
    DSC->>API: DeletePod(agent-term03) -> sets metadata.deletionTimestamp
    DSC->>API: UpdateStatus(numberMisscheduled=1) while pod is still Running
    alt Normal graceful shutdown
        Kubelet->>API: Pod exits and is removed after terminationGracePeriodSeconds
        API-->>DSC: Pod delete event -> syncDaemonSet()
        DSC->>API: UpdateStatus(numberMisscheduled=0)
    else Stuck finalizer or unreachable Kubelet
        Kubelet--xAPI: Pod remains Running with deletionTimestamp != nil
        DSC->>DSC: podsShouldBeOnNode() skips pod with deletionTimestamp != nil
        Note over DSC,API: numberMisscheduled stays 1 indefinitely
    end

    Note over Ops,Kubelet: Path B - Custom NoSchedule taint added (labels still match)
    Ops->>API: kubectl taint nodes gpu-node-05 maintenance=firmware:NoSchedule
    API-->>DSC: Node update event (Taints changed -> nodeUpdateQueue)
    DSC->>DSC: syncNodeUpdate(): shouldRun=false, shouldContinueRunning=true
    Note over DSC,API: syncNodeUpdate() leaves pod running - on next DS sync status sets numberMisscheduled=1
```

Notice a subtle timing detail in Path B inside `v1.37.3` ([`daemon_controller.go`, lines 1564-1585](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/daemon_controller.go#L1564-L1585)):

```go
if (shouldRun && !scheduled) || (!shouldContinueRunning && scheduled) || (scheduled && ds.Status.NumberMisscheduled > 0) {
	dsc.enqueueDaemonSet(ds)
}
```

When a node already has a running pod (`scheduled == true`) and `ds.Status.NumberMisscheduled == 0`, applying a brand-new untolerated `NoSchedule` taint produces `shouldRun = false, shouldContinueRunning = true` - so none of those three enqueue clauses fire right away. The counter flips from `0` to `1` only on the next DaemonSet sync (for example, a pod status update, another node changing, or a DaemonSet edit), which is why `numberMisscheduled` alerts can sometimes surface minutes after a taint was applied.

## Two Real Kubernetes Bugs That Keep numberMisscheduled Stuck

If you have verified your node labels and taints and the behavior still looks impossible, check your cluster minor version against two well-documented upstream DaemonSet controller bugs.

| Upstream Issue / PR | Affected Versions | Fixed In | Exact Failure Mode |
| --- | --- | --- | --- |
| [kubernetes/kubernetes#118823](https://github.com/kubernetes/kubernetes/issues/118823) / [PR #119317](https://github.com/kubernetes/kubernetes/pull/119317) | `< v1.29` (with `maxSurge > 0` / `maxUnavailable: 0`) | `v1.29+` | Updating a DaemonSet to drop a `NoSchedule` toleration caused the `maxSurge` rollout loop to create a new `Pending` surge pod pinned via `metadata.name` `nodeAffinity` onto the untolerated node. The surge budget deadlocked and `numberMisscheduled` stayed `> 0`. |
| [kubernetes/kubernetes#132459](https://github.com/kubernetes/kubernetes/issues/132459) / [PR #132477](https://github.com/kubernetes/kubernetes/pull/132477) | Early `v1.33` and `v1.34` (after `nodeUpdateQueue` landed) | `v1.35+` and patched `v1.33` ([PR #133992](https://github.com/kubernetes/kubernetes/pull/133992)) / `v1.34` ([PR #133749](https://github.com/kubernetes/kubernetes/pull/133749)) | After a node temporarily carried an untolerated taint (such as during node bootstrap) and then cleared it, `syncNodeUpdate` checked only `(shouldRun && !scheduled) || (!shouldContinueRunning && scheduled)`. Because the pod was now valid again, the DaemonSet never re-enqueued and `status.numberMisscheduled` stayed permanently stale at `> 0`. |

Even on `v1.29+` (including `v1.37.3`), there is one intentional `maxSurge > 0` behavior in [`pkg/controller/daemon/update.go`, lines 180-255](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/controller/daemon/update.go#L180-L255) worth recognizing:

```go
// With maxSurge, the application owner expects 100% availability.
// When the scheduling constraint change from node A to node B, we do not want the application to stay
// without any available pods. Only delete a pod on node A when a pod on node B becomes available.
if deletablePodsNumber := numAvailable - desiredNumberScheduled; deletablePodsNumber > 0 {
```

When you shift a `maxSurge > 0` DaemonSet off `NoSchedule`-tainted nodes onto a new node cohort and the new pods are failing readiness probes or stuck in `ImagePullBackOff`, `numAvailable <= desiredNumberScheduled`. The controller intentionally delays deleting available old pods in `shouldNotRunPodsToDelete` until replacement pods become available, keeping `numberMisscheduled > 0` until the new cohort turns healthy.

## Run a Local jq Audit to Pinpoint Every Misscheduled Pod

Instead of manually cross-referencing `kubectl get nodes --show-labels`, taints, `nodeAffinity` terms, default DaemonSet tolerations, and pod finalizers, run a single read-only script that implements `nodeShouldRunDaemonPod()` and `getNodesToDaemonPods()` in `jq`.

Save the script below as `audit-daemonset-misscheduled.sh` and make it executable (`chmod +x audit-daemonset-misscheduled.sh`):

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -lt 2 ]]; then
  echo "Usage: $0 <namespace> <daemonset-name>" >&2
  exit 1
fi

NS="$1"
DS_NAME="$2"

DS_JSON="$(kubectl -n "$NS" get daemonset "$DS_NAME" -o json)"
PODS_JSON="$(kubectl -n "$NS" get pods -o json)"
NODES_JSON="$(kubectl get nodes -o json)"

RESULT_JSON="$(jq -cn --argjson ds "$DS_JSON" --argjson pods "$PODS_JSON" --argjson nodes "$NODES_JSON" '
  def default_tolerations($hostNetwork):
    [
      {key: "node.kubernetes.io/not-ready", operator: "Exists", effect: "NoExecute"},
      {key: "node.kubernetes.io/unreachable", operator: "Exists", effect: "NoExecute"},
      {key: "node.kubernetes.io/disk-pressure", operator: "Exists", effect: "NoSchedule"},
      {key: "node.kubernetes.io/memory-pressure", operator: "Exists", effect: "NoSchedule"},
      {key: "node.kubernetes.io/pid-pressure", operator: "Exists", effect: "NoSchedule"},
      {key: "node.kubernetes.io/unschedulable", operator: "Exists", effect: "NoSchedule"}
    ] + (if $hostNetwork then
      [{key: "node.kubernetes.io/network-unavailable", operator: "Exists", effect: "NoSchedule"}]
    else [] end);

  def tolerates_taint($taint; $tols):
    any($tols[];
      (if (.operator // "") == "" then "Equal" else .operator end) as $op |
      ((.effect // "") == "" or .effect == $taint.effect) and
      (
        ((.key // "") == "" and $op == "Exists") or
        (.key == $taint.key and (
          ($op == "Exists") or
          ($op == "Equal" and ((.value // "") == ($taint.value // "")))
        ))
      )
    );

  def expr_matches($expr; $labels):
    ($labels[$expr.key]) as $val |
    if $expr.operator == "In" then ($val != null and (($expr.values // []) | index($val) != null))
    elif $expr.operator == "NotIn" then ($val == null or (($expr.values // []) | index($val) == null))
    elif $expr.operator == "Exists" then ($val != null)
    elif $expr.operator == "DoesNotExist" then ($val == null)
    elif $expr.operator == "Gt" then
      ($val != null and (($expr.values // []) | length) == 1 and
       ($val | test("^-?[0-9]+$")) and ($expr.values[0] | test("^-?[0-9]+$")) and
       ($val | tonumber) > ($expr.values[0] | tonumber))
    elif $expr.operator == "Lt" then
      ($val != null and (($expr.values // []) | length) == 1 and
       ($val | test("^-?[0-9]+$")) and ($expr.values[0] | test("^-?[0-9]+$")) and
       ($val | tonumber) < ($expr.values[0] | tonumber))
    else false
    end;

  def field_matches($expr; $node):
    if (($expr.values // []) | length) != 1 then false
    else
      (if $expr.key == "metadata.name" then ($node.metadata.name // "") else "" end) as $val |
      if $expr.operator == "In" then ($val == $expr.values[0])
      elif $expr.operator == "NotIn" then ($val != $expr.values[0])
      else false
      end
    end;

  def matches_node_selector($node; $sel):
    if ($sel | length) == 0 then true
    else all($sel | to_entries[]; ($node.metadata.labels // {})[.key] == .value)
    end;

  def matches_node_affinity($node; $aff):
    ($aff.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution // null) as $req |
    if $req == null then true
    else
      ($req.nodeSelectorTerms // []) as $terms |
      if ($terms | length) == 0 then false
      else
        any($terms[];
          ((((.matchExpressions // []) | length) > 0) or (((.matchFields // []) | length) > 0)) and
          all((.matchExpressions // [])[]; expr_matches(.; ($node.metadata.labels // {}))) and
          all((.matchFields // [])[]; field_matches(.; $node))
        )
      end
    end;

  def target_node_name($pod):
    if (($pod.spec.nodeName // "") | length) > 0 then $pod.spec.nodeName
    else
      ([
        $pod.spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms[]?.matchFields[]?
        | select(.key == "metadata.name" and .operator == "In" and (.values | length) == 1)
        | .values[0]
      ][0] // "<unassigned>")
    end;

  ($ds.spec.template.spec) as $tpl |
  (($tpl.tolerations // []) + default_tolerations($tpl.hostNetwork // false)) as $allTols |
  ($nodes.items | map({key: .metadata.name, value: .}) | from_entries) as $nodeMap |
  ([
    $pods.items[]
    | select(any(.metadata.ownerReferences[]?; .controller == true and .kind == "DaemonSet" and .uid == $ds.metadata.uid))
    | select(((.status.phase == "Failed" or .status.phase == "Succeeded") and .metadata.deletionTimestamp != null) | not)
  ]) as $activePods |
  ([
    $activePods[]
    | . as $pod
    | target_node_name($pod) as $nodeName
    | ($nodeMap[$nodeName] // null) as $node
    | if $node == null then
        {
          pod: $pod.metadata.name,
          node: $nodeName,
          phase: ($pod.status.phase // "Unknown"),
          terminating: ($pod.metadata.deletionTimestamp != null),
          finalizers: (if (($pod.metadata.finalizers // []) | length) > 0 then ($pod.metadata.finalizers | join(",")) else "-" end),
          should_continue: false,
          reason: "NODE_NOT_FOUND",
          action: "DELETE_ORPHAN_PENDING_POD_OR_WAIT_PODGC"
        }
      else
        (($tpl.nodeName // "") == "" or $tpl.nodeName == $nodeName) as $okName |
        matches_node_selector($node; ($tpl.nodeSelector // {})) as $okSel |
        matches_node_affinity($node; ($tpl.affinity // {})) as $okAff |
        ([($node.spec.taints // [])[] | select(.effect == "NoExecute") | select(tolerates_taint(.; $allTols) | not)]) as $badNoExec |
        ([($node.spec.taints // [])[] | select(.effect == "NoSchedule") | select(tolerates_taint(.; $allTols) | not)]) as $badNoSched |
        if ($okName and $okSel and $okAff and ($badNoExec | length) == 0 and ($badNoSched | length) == 0) then
          empty
        else
          (
            if ($okName | not) then "NODE_NAME_MISMATCH"
            elif ($okSel | not) then "LABEL_MISMATCH_NODE_SELECTOR"
            elif ($okAff | not) then "LABEL_MISMATCH_NODE_AFFINITY"
            elif ($badNoExec | length) > 0 then "UNTOLERATED_NOEXECUTE:" + ($badNoExec | map(.key) | join(","))
            else "UNTOLERATED_NOSCHEDULE:" + ($badNoSched | map(.key) | join(","))
            end
          ) as $reason |
          ($okName and $okSel and $okAff and ($badNoExec | length) == 0) as $shouldContinue |
          (
            if ($pod.metadata.deletionTimestamp != null and (($pod.metadata.finalizers // []) | length) > 0) then
              "INSPECT_FINALIZERS_STUCK_TERMINATING"
            elif ($pod.metadata.deletionTimestamp != null) then
              "WAIT_GRACEFUL_TERMINATION_OR_CHECK_KUBELET"
            elif ($pod.status.phase == "Pending" and ($pod.spec.nodeName // "") == "") then
              "DELETE_STUCK_PENDING_SURGE_POD_CHECK_K8S_118823"
            elif $shouldContinue then
              "INTENTIONAL_NOSCHEDULE_RETAINED_DELETE_POD_OR_ADD_NOEXECUTE"
            else
              "CHECK_CONTROLLER_MANAGER_RECONCILIATION"
            end
          ) as $action |
          {
            pod: $pod.metadata.name,
            node: $nodeName,
            phase: ($pod.status.phase // "Unknown"),
            terminating: ($pod.metadata.deletionTimestamp != null),
            finalizers: (if (($pod.metadata.finalizers // []) | length) > 0 then ($pod.metadata.finalizers | join(",")) else "-" end),
            should_continue: $shouldContinue,
            reason: $reason,
            action: $action
          }
        end
      end
  ]) as $misscheduled |
  {
    namespace: $ds.metadata.namespace,
    name: $ds.metadata.name,
    generation: ($ds.metadata.generation // 0),
    observedGeneration: ($ds.status.observedGeneration // 0),
    desired: ($ds.status.desiredNumberScheduled // 0),
    current: ($ds.status.currentNumberScheduled // 0),
    reportedMisscheduled: ($ds.status.numberMisscheduled // 0),
    computedMisscheduledNodes: ([$misscheduled[] | select(.reason != "NODE_NOT_FOUND") | .node] | unique | length),
    misscheduled: $misscheduled
  }
')"

jq -r '
  "DaemonSet: \(.namespace)/\(.name) (gen=\(.generation) observedGen=\(.observedGeneration))",
  "Reported status: desired=\(.desired) current=\(.current) misscheduled=\(.reportedMisscheduled) computedMisscheduledNodes=\(.computedMisscheduledNodes)"
' <<<"$RESULT_JSON"

COUNT="$(jq -r '.misscheduled | length' <<<"$RESULT_JSON")"
REPORTED="$(jq -r '.reportedMisscheduled' <<<"$RESULT_JSON")"

if [[ "$COUNT" -eq 0 && "$REPORTED" -gt 0 ]]; then
  echo "DIAGNOSIS: STALE_STATUS - 0 pods are actually misscheduled right now, but status.numberMisscheduled=$REPORTED. Check Kubernetes #132459 or controller-manager health."
elif [[ "$COUNT" -eq 0 ]]; then
  echo "DIAGNOSIS: CLEAN - 0 misscheduled pods."
else
  jq -r '
    "POD\tNODE\tPHASE\tTERMINATING\tFINALIZERS\tSHOULD_CONTINUE\tREASON\tRECOMMENDED_ACTION",
    (.misscheduled[] | "\(.pod)\t\(.node)\t\(.phase)\t\(.terminating)\t\(.finalizers)\t\(.should_continue)\t\(.reason)\t\(.action)")
  ' <<<"$RESULT_JSON" | column -t -s $'\t'
fi
```

Running this script against mock Kubernetes JSON fixtures (verified locally with `bash -n` and `jq`, covering a healthy eligible node, a cordoned node, a terminal deleted pod, an unrelated ReplicaSet pod, and four distinct misscheduled states) produces:

```text
DaemonSet: observability/gpu-telemetry-agent (gen=5 observedGen=5)
Reported status: desired=2 current=2 misscheduled=4 computedMisscheduledNodes=4
POD                          NODE                 PHASE    TERMINATING  FINALIZERS                         SHOULD_CONTINUE  REASON                                                        RECOMMENDED_ACTION
gpu-telemetry-agent-term03   worker-03-relabeled  Running  true         -                                  false            LABEL_MISMATCH_NODE_SELECTOR                                  WAIT_GRACEFUL_TERMINATION_OR_CHECK_KUBELET
gpu-telemetry-agent-stuck04  worker-04-finalizer  Running  true         telemetry.example.io/flush-buffer  false            LABEL_MISMATCH_NODE_AFFINITY                                  INSPECT_FINALIZERS_STUCK_TERMINATING
gpu-telemetry-agent-taint05  gpu-node-05-tainted  Running  false        -                                  true             UNTOLERATED_NOSCHEDULE:maintenance                            INTENTIONAL_NOSCHEDULE_RETAINED_DELETE_POD_OR_ADD_NOEXECUTE
gpu-telemetry-agent-surge06  control-plane-01     Pending  false        -                                  true             UNTOLERATED_NOSCHEDULE:node-role.kubernetes.io/control-plane  DELETE_STUCK_PENDING_SURGE_POD_CHECK_K8S_118823
```

And when every running pod is actually eligible again while `.status.numberMisscheduled` is stuck from the `#132459` race, the script flags it immediately:

```text
DaemonSet: observability/gpu-telemetry-agent (gen=5 observedGen=5)
Reported status: desired=2 current=2 misscheduled=1 computedMisscheduledNodes=0
DIAGNOSIS: STALE_STATUS - 0 pods are actually misscheduled right now, but status.numberMisscheduled=1. Check Kubernetes #132459 or controller-manager health.
```

> Note on taint comparison operators: the `jq` filter evaluates standard `Equal` and `Exists` toleration operators. If your cluster enables Kubernetes `v1.35+` numeric `TaintTolerationComparisonOperators` (`Gt`/`Lt` on taint values), cross-check those taints directly with `kubectl describe node`.

## Reconcile Each Root Cause Cleanly

Once the audit script classifies every misscheduled pod, follow the branch that matches its diagnosis rather than taking destructive shortcuts:

```mermaid
flowchart LR
    Alert["Alert: kube_daemonset_status_number_misscheduled > 0"] --> Audit["Run audit-daemonset-misscheduled.sh"]
    Audit --> B1["TERMINATING=true, no finalizer"]
    Audit --> B2["TERMINATING=true, finalizers present"]
    Audit --> B3["SHOULD_CONTINUE=true (NoSchedule taint)"]
    Audit --> B4["PHASE=Pending, no spec.nodeName"]
    Audit --> B5["computedMisscheduledNodes=0 (STALE_STATUS)"]

    B1 --> F1["Wait out terminationGracePeriodSeconds or inspect node kubelet"]
    B2 --> F2["Fix owning controller or patch finalizers after verifying container stop"]
    B3 --> F3["Delete pod manually, upgrade taint to NoExecute, or restore toleration"]
    B4 --> F4["Delete Pending surge pod; upgrade to v1.29+ (#118823) or unblock new cohort"]
    B5 --> F5["Trigger safe DS metadata annotation resync; upgrade to a release with #132477"]
```

### Case 1: Active Graceful Shutdown or Unreachable Kubelet

If `TERMINATING=true` and `FINALIZERS=-`, the DaemonSet controller already called `DeletePod`. Check `terminationGracePeriodSeconds`, `preStop` hooks, and node readiness before intervening:

```bash
kubectl -n observability get pod gpu-telemetry-agent-term03 \
  -o jsonpath='phase={.status.phase} grace={.spec.terminationGracePeriodSeconds} deletedAt={.metadata.deletionTimestamp}{"\n"}'

kubectl get node worker-03-relabeled \
  -o jsonpath='{range .status.conditions[?(@.type=="Ready")]}{.type}={.status} reason={.reason} msg={.message}{"\n"}{end}'
```

If the node is `Ready=True` and the container is simply flushing buffers or running a `preStop` hook, wait for the grace period to finish. Only if the node itself is permanently dead (`Ready=Unknown` / terminated instance) and you have confirmed the workload is stopped on the host should you force-delete the stuck Pod object:

```bash
kubectl -n observability delete pod gpu-telemetry-agent-term03 --grace-period=0 --force
```

### Case 2: Stuck Terminating Pod Blocked on Finalizers

If `TERMINATING=true` and `FINALIZERS` is non-empty, `podsShouldBeOnNode` skips pods that already have `deletionTimestamp != nil` (`daemon_controller.go:960`), so the controller cannot clear the pod until the finalizer owner removes it.

First check why the controller responsible for that finalizer has not cleared it (for example, a stopped operator or a stuck CSI volume unmount). Once you have confirmed cleanup is safe or the owning controller is decommissioned, clear the finalizer explicitly:

```bash
kubectl -n observability patch pod gpu-telemetry-agent-stuck04 \
  --type=json \
  -p='[{"op":"remove","path":"/metadata/finalizers"}]'
```

### Case 3: Intentional NoSchedule Retention (`shouldContinueRunning = true`)

When the node still matches `nodeSelector` and `nodeAffinity` but carries an untolerated `NoSchedule` taint, the DaemonSet controller will **not** delete the running pod on its own. Choose the remediation that matches your intent:

- **Remove the single leftover pod cleanly** (it will not be recreated while the `NoSchedule` taint remains):

  ```bash
  kubectl -n observability delete pod gpu-telemetry-agent-taint05
  ```

- **Evict all untolerated pods automatically on that node** by switching the taint effect from `NoSchedule` to `NoExecute`:

  ```bash
  kubectl taint nodes gpu-node-05-tainted maintenance=firmware:NoExecute
  kubectl taint nodes gpu-node-05-tainted maintenance:NoSchedule-
  ```

- **Keep the agent on the node** by either removing the `NoSchedule` taint or adding a matching toleration to `spec.template.spec.tolerations`.

### Case 4: Stuck Pending Surge Pod or Unready Replacement Cohort (`maxSurge > 0`)

If `PHASE=Pending` with an empty `spec.nodeName` and a `metadata.name` `nodeAffinity` pointing at an untolerated node, check the DaemonSet's update strategy and cluster version:

```bash
kubectl -n kube-system get daemonset dns-default -o jsonpath='{.spec.updateStrategy}{"\n"}'
kubectl version --short 2>/dev/null || kubectl version
```

- On clusters **older than `v1.29`** hitting [#118823](https://github.com/kubernetes/kubernetes/issues/118823), switch `maxSurge` temporarily to `0` (`maxUnavailable: 1`) or delete the `Pending` pod and any leftover pods on the untolerated nodes, then plan an upgrade to a supported release containing [PR #119317](https://github.com/kubernetes/kubernetes/pull/119317).
- On **`v1.29+`**, if `shouldNotRunPodsToDelete` is holding old pods on `NoSchedule`-tainted nodes during a `maxSurge > 0` migration, inspect the newly scheduled pods on the target node pool (`kubectl -n <namespace> get pods -l <selector> -o wide`). Once those replacements become Ready and pass `minReadySeconds`, `numAvailable - desiredNumberScheduled` turns positive and the controller deletes the sunsetted pods automatically.

### Case 5: Stale `status.numberMisscheduled` (`computedMisscheduledNodes = 0`)

If the audit script reports `STALE_STATUS` (`computedMisscheduledNodes=0` while `status.numberMisscheduled > 0`), first compare `metadata.generation` against `status.observedGeneration`.

- If `observedGeneration < generation`, `kube-controller-manager` is lagging, partitioned, or losing leader election. Check controller-manager logs and health before touching workloads (see also [How to Diagnose a DaemonSet with DESIRED Zero Before Restarting Controllers](https://oneuptime.com/blog/post/2026-12-01-how-to-diagnose-a-daemonset-with-desired-zero-before-restarting-controllers/view)).
- If `observedGeneration == generation` on an unpatched `v1.33`/`v1.34` cluster affected by [#132459](https://github.com/kubernetes/kubernetes/issues/132459), updating a harmless metadata annotation on the DaemonSet triggers `updateDaemonset` -> `syncDaemonSet` -> `updateDaemonSetStatus` **without** modifying `spec.template` or restarting any pods:

  ```bash
  kubectl -n observability annotate daemonset gpu-telemetry-agent \
    reconcile.oneuptime.com/status-resync="$(date -u +%Y-%m-%dT%H:%M:%SZ)" --overwrite
  ```

Verify immediately afterward that `status.numberMisscheduled` drops to `0`:

```bash
kubectl -n observability get daemonset gpu-telemetry-agent \
  -o jsonpath='desired={.status.desiredNumberScheduled} current={.status.currentNumberScheduled} misscheduled={.status.numberMisscheduled}{"\n"}'
```

### Summary Remediation Table

| Audit Diagnosis | Root Cause | Safe Remediation | Verification Signal |
| --- | --- | --- | --- |
| `LABEL_MISMATCH_*` + `TERMINATING=true`, `FINALIZERS=-` | Controller already deleted pod; waiting for graceful shutdown or dead kubelet | Wait out `terminationGracePeriodSeconds`; only force-delete if node is confirmed dead | Pod disappears; `numberMisscheduled` returns to `0` |
| `LABEL_MISMATCH_*` + `TERMINATING=true`, `FINALIZERS!= -` | Finalizer controller has not released the pod | Repair finalizer owner or remove stale finalizer after confirming safe teardown | Pod disappears; `numberMisscheduled` returns to `0` |
| `UNTOLERATED_NOSCHEDULE` + `SHOULD_CONTINUE=true` | `NoSchedule` blocks new pods but leaves existing pods running | Delete pod manually, switch taint to `NoExecute`, or add toleration | Pod removed (or tolerated); `numberMisscheduled` returns to `0` |
| `PHASE=Pending` + empty `spec.nodeName` | Pre-`v1.29` `maxSurge` bug (`#118823`) or unready surge target cohort | Delete stuck `Pending` pod / fix new-cohort readiness; upgrade to `v1.29+` | `updatedNumberScheduled == desiredNumberScheduled`, `numberMisscheduled == 0` |
| `STALE_STATUS` (`computedMisscheduledNodes=0`) | Pre-`#132477` node-taint status bug (`#132459`) or controller-manager lag | Check `kube-controller-manager`; annotate DS metadata to force status resync | `status.numberMisscheduled == 0` with zero pod restarts |

## Alert on Sustained Misscheduled Pods Without Paging on Normal Relabeling

Because `numberMisscheduled` legitimately ticks above `0` during every node relabeling graceful shutdown window, alerting on `kube_daemonset_status_number_misscheduled > 0` with `for: 0m` or `for: 1m` guarantees false pages during routine node pool maintenance.

Instead, split your `kube-state-metrics` alerts into three actionable signals (if you also correlate node labels in Prometheus queries and notice missing `kube_node_labels` series, see [Restore Missing Node Labels in kube-state-metrics Without Enabling All Labels](https://oneuptime.com/blog/post/2026-12-04-restore-missing-node-labels-kube-state-metrics-allowlist/view)):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: daemonset-misscheduled-alerts
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: kubernetes-daemonset-misscheduled
      rules:
        - alert: KubeDaemonSetMisscheduledSustained
          expr: |
            kube_daemonset_status_number_misscheduled > 0
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "DaemonSet {{ $labels.namespace }}/{{ $labels.daemonset }} has {{ $value }} misscheduled node(s)"
            description: "DaemonSet {{ $labels.namespace }}/{{ $labels.daemonset }} has reported status.numberMisscheduled > 0 for more than 10 minutes. Check for stuck Terminating pods, untolerated NoSchedule taints, or stale controller status."

        - alert: KubeDaemonSetMisscheduledBlockingRollout
          expr: |
            (kube_daemonset_status_number_misscheduled > 0)
            and on(namespace, daemonset)
            (
              kube_daemonset_status_updated_number_scheduled
              < kube_daemonset_status_desired_number_scheduled
            )
          for: 10m
          labels:
            severity: critical
          annotations:
            summary: "DaemonSet {{ $labels.namespace }}/{{ $labels.daemonset }} rollout stalled alongside misscheduled pods"
            description: "DaemonSet {{ $labels.namespace }}/{{ $labels.daemonset }} has {{ $value }} misscheduled node(s) while updated_number_scheduled lags desired_number_scheduled. On clusters using maxSurge > 0, check for Pending surge pods on untolerated nodes (Kubernetes #118823) or unavailable replacement pods holding back sunset deletion."

        - alert: KubeDaemonSetGenerationLagWithMisscheduled
          expr: |
            (kube_daemonset_status_number_misscheduled > 0)
            and on(namespace, daemonset)
            (
              kube_daemonset_metadata_generation
              != kube_daemonset_status_observed_generation
            )
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "DaemonSet {{ $labels.namespace }}/{{ $labels.daemonset }} status is lagging behind spec generation"
            description: "DaemonSet {{ $labels.namespace }}/{{ $labels.daemonset }} has misscheduled pods while observedGeneration lags metadata.generation for 5m. Inspect kube-controller-manager health and API server watch latency."
```

Route these Alertmanager rules directly into [OneUptime via the Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager) or pair them with the [OneUptime Kubernetes Agent](https://oneuptime.com/docs/en/monitor/kubernetes-agent) so on-call responders see the DaemonSet status counters, pod termination timestamps, and node label/taint changes in one incident timeline instead of chasing invisible columns in `kubectl get ds`.

## Verification Notes

Every controller behavior and line reference in this article was verified directly against pinned Kubernetes `v1.37.3` source files (`pkg/apis/apps/types.go`, `pkg/controller/daemon/daemon_controller.go`, `pkg/controller/daemon/update.go`, `pkg/controller/daemon/util/daemonset_util.go`, `pkg/printers/internalversion/printers.go`, and `staging/src/k8s.io/component-helpers/scheduling/corev1/nodeaffinity/nodeaffinity.go`), upstream issues `#118823` and `#132459` (with merged PRs `#119317`, `#132477`, `#133749`, and `#133992`), and `kube-state-metrics` `internal/store/daemonset.go`. The `audit-daemonset-misscheduled.sh` script was syntax-checked (`bash -n`) and executed locally against mock Kubernetes JSON fixtures covering all five root causes plus cordoned and terminal-deleted control cases; the `PrometheusRule` manifest was validated with Python `yaml.safe_load` and tested via `promtool check rules` and `promtool test rules` using `quay.io/prometheus/prometheus:v3.16.0` (no live Kubernetes cluster was mutated during testing).
