# How to Confirm Which DaemonSet Pods Remain After kubectl drain --ignore-daemonsets

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Troubleshooting

Description: Inventory the Pods left on a drained Kubernetes node, identify DaemonSet ownership precisely, and distinguish expected agents from unfinished workload evacuation.

---

A successful drain can leave networking, storage, and observability agents running on the node. That is expected with `--ignore-daemonsets`: the flag lets drain skip DaemonSet-managed Pods. It does not delete those Pods or stop their controllers.

Before maintenance, make the remaining population explicit. “The node is drained” and “the node has no running processes” are different operational claims.

## Start with the drain result

For a maintenance operation already planned for `worker-a`, a bounded command is:

```bash
kubectl drain worker-a --ignore-daemonsets --timeout=10m
```

Read the exit status and output. A timeout or eviction error means drain did not finish its eligible workload evacuation. Do not classify all remaining Pods as expected just because a few are recognizable agents.

The [kubectl drain reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_drain/) documents additional cases, including unmanaged Pods, mirror Pods, and local `emptyDir` data. Resolve those cases deliberately. Adding `--force`, `--delete-emptydir-data`, or `--disable-eviction` changes behavior; none is a general-purpose fix for an unclear inventory.

## Capture all Pods assigned to the node

Use a field selector, not a text search of wide output:

```bash
node=worker-a
kubectl get pods --all-namespaces \
  --field-selector "spec.nodeName=$node" -o json > remaining-pods.json

jq -r '.items[] |
  ([.metadata.ownerReferences[]? | select(.controller == true)] | first) as $owner |
  [.metadata.namespace, .metadata.name, .metadata.uid,
   ($owner.kind // "NO_CONTROLLER"), ($owner.name // "-"),
   (.status.phase // "UNKNOWN"), (.metadata.deletionTimestamp // "-"),
   (if .metadata.annotations["kubernetes.io/config.mirror"] != null
    then "MIRROR" else "-" end)] | @tsv' remaining-pods.json
```

This produces namespace, name, UID, controller kind, controller name, phase, deletion timestamp, and a mirror-Pod marker. It requires permission to list Pods across namespaces. If you can only inspect some namespaces, state that limitation rather than treating the partial list as complete.

The owner reference is more reliable than a naming convention. A Pod named `node-agent-abc` is not proven to belong to a DaemonSet until its controller reference says so.

## Extract the DaemonSet remainder

```bash
jq -r '.items[] |
  . as $pod |
  .metadata.ownerReferences[]? |
  select(.controller == true and .kind == "DaemonSet") |
  [$pod.metadata.namespace, $pod.metadata.name, .name, .uid,
   ($pod.status.phase // "UNKNOWN")] | @tsv' remaining-pods.json
```

For each listed controller, confirm that it still exists and that its current UID matches the reference. For example:

```bash
kubectl -n observability get daemonset node-agent \
  -o jsonpath='{.metadata.uid}{"\n"}'
```

A stale owner reference or a missing controller deserves separate investigation. The namespaced name can be reused after deletion; the UID distinguishes the new object from the old one.

Now classify the remainder:

| Remaining object | Interpretation |
| --- | --- |
| Pod owned by a live DaemonSet | Expected to be skipped by this drain mode |
| Mirror Pod for a static Pod | Not removed through ordinary API Pod eviction |
| Ordinary workload with deletion timestamp | Termination is still in progress; inspect the drain result |
| Ordinary workload without deletion timestamp | Check drain errors, filters, new scheduling, or direct node binding |

Phase alone is insufficient. A Pod can remain `Running` while it has a deletion timestamp, and a completed Pod object is not evidence that its process is still executing.

## Why deleting an agent may not remove it

The [node-drain task](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/) explains that DaemonSet Pods tolerate the unschedulable taint. Their controller can recreate a missing Pod on a cordoned node. Repeatedly deleting the agent can therefore produce replacement Pods with new UIDs instead of an empty node.

If the maintenance procedure requires a particular optional agent to stop, use that component's supported maintenance mechanism or deliberately change its node eligibility. Network and storage agents may still be needed while ordinary workloads terminate; removing them prematurely can interrupt that termination.

Drain also does not stop system services, host processes, or containers outside Kubernetes management. Use the node's maintenance procedure when those must be quiesced.

## Record a fresh inventory before proceeding

The saved JSON is a snapshot. Capture it again immediately before the maintenance step and compare Pod UIDs and owners. An agent rollout, another controller, or a Pod explicitly bound through `nodeName` can change the population after the original drain completes.

Keep the drain outcome, remaining-controller list, and node identity together in the maintenance record. After maintenance, verify node health and required agents before uncordoning. This turns the expected DaemonSet remainder into an explicit operational check instead of a surprise in the middle of a reboot or storage repair.
