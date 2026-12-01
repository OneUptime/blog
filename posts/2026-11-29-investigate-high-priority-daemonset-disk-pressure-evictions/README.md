# How to Investigate High-Priority DaemonSet Evictions During Kubernetes Disk Pressure

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Distinguish DaemonSet admission rejection, ordinary disk-pressure victim ranking, and built-in critical Pod handling before changing priority.

A log collector or network agent can have a high PriorityClass and still fail during disk pressure. The first question is whether the running Pod was selected for eviction, or whether a replacement Pod was rejected when the kubelet tried to admit it.

Those paths can both produce an `Evicted` reason. DaemonSet ownership and a disk-pressure toleration do not answer which path occurred.

This guide uses Kubernetes 1.37.3 source for the detailed behavior. It distinguishes ordinary custom high priorities from Kubernetes' built-in critical priority handling.

## Capture the original Pod before it disappears

Save the failing Pod and the DaemonSet template:

```bash
namespace=observability
pod=node-agent-abc
kubectl -n "$namespace" get pod "$pod" -o json > victim.json
kubectl -n "$namespace" get daemonset node-agent -o json > daemonset.json
jq '{
  uid: .metadata.uid,
  owners: .metadata.ownerReferences,
  node: .spec.nodeName,
  priorityClass: .spec.priorityClassName,
  priority: .spec.priority,
  tolerations: .spec.tolerations,
  reason: .status.reason,
  message: .status.message,
  containers: .status.containerStatuses
}' victim.json
```

Use the actual owner reference rather than assuming a Pod with a familiar prefix belongs to the intended DaemonSet. The current template can differ from the Pod created before a rollout. Read the numeric priority from the Pod itself.

An absent container status is a clue that the Pod may never have started, but it is not sufficient proof. Correlate its UID with events and kubelet logs:

```bash
uid=$(jq -r '.metadata.uid' victim.json)
kubectl -n "$namespace" get events \
  --field-selector "involvedObject.uid=$uid" \
  --sort-by=.metadata.creationTimestamp
node=$(jq -r '.spec.nodeName' victim.json)
kubectl get node "$node" -o json > node.json
jq '.status.conditions[] | select(.type == "DiskPressure")' node.json
```

## Separate admission rejection from victim selection

The [DaemonSet documentation](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#taints-and-tolerations) describes the controller's automatic `node.kubernetes.io/disk-pressure:NoSchedule` toleration. That allows scheduling past that taint. Kubelet admission is a later decision.

In the [v1.37.3 eviction manager's admission code](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/eviction_manager.go), a non-critical Pod can be rejected when the node has `DiskPressure`, with a message describing the node condition. Raising an ordinary priority or adding the same toleration again does not remove that admission check.

A running victim instead has an eviction message describing the resource shortage and may include observed usage and requests. Examine the full message and history. A DaemonSet repeatedly replacing an admission-rejected Pod creates a different incident from a running collector repeatedly growing its buffer until it becomes an eviction candidate.

## Identify what “high priority” means

Custom PriorityClasses and built-in critical classes are materially different. The [priority reference](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass) limits user-defined values to at most 1,000,000,000. Kubernetes 1.37 uses 2,000,000,000 for `system-cluster-critical` and 2,000,001,000 for `system-node-critical`.

The pinned [critical-Pod helper](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/types/pod_update.go) recognizes priorities at or above the system-critical threshold. The eviction manager admits critical Pods under its pressure admission check and skips them in its `evictPod` path. Static and mirror Pods also have special recognition in that helper, although an ordinary DaemonSet Pod is neither.

Therefore, if a supposedly system-critical DaemonSet was removed, verify the actual Pod priority, kubelet version, and cause before explaining it as ordinary ranking. An OOM kill, application failure, another deletion actor, or a Pod from an older template can produce an outage without contradicting this particular eviction guard. The guard is not a guarantee that the process or node stays alive.

Reserve built-in critical classes for components that your platform design treats as essential. Promoting every monitoring workload can shift pressure onto applications and leave the underlying capacity problem unresolved.

## Reconstruct an ordinary running Pod's disk ranking

For byte pressure and complete usable statistics, the [ranking implementation](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/helpers.go) considers whether measured usage exceeds requests before comparing priority. A collector requesting no `ephemeral-storage` but using 300 MiB is above its request. A lower-priority application requesting 2 GiB and using 500 MiB can remain in the below-request group.

That explains how an ordinary high-priority collector can rank ahead of a lower-priority application. A CPU/memory Guaranteed QoS classification does not establish a disk request. Missing statistics and filesystem-specific accounting can further change the comparison.

Capture the summary with appropriate node-proxy access:

```bash
kubectl get --raw "/api/v1/nodes/$node/proxy/stats/summary" > summary.json
jq --arg uid "$uid" '.pods[] | select(.podRef.uid == $uid) |
  {podRef, containers, volume, ephemeral: .["ephemeral-storage"]}' summary.json
jq '.spec.containers[] | {name, resources}' victim.json
```

Match the pressured signal to the node's storage layout. Logs, disk-backed local volumes, and writable layers can be on different filesystems. A single aggregate number cannot always reproduce the kubelet's ranking input. Inode pressure is also different: there is no inode request resource, so do not assume a larger byte request solves millions of tiny files.

## Fix the pressure and the agent's behavior

For a collector, inspect persistent queues, retry buffers, temporary files, and its own logs. A failed telemetry destination can turn an otherwise small agent into a large disk writer. Bound retention and queue size, and measure expected storage before setting requests and limits.

Inventory any host paths the agent writes separately. Do not assume every host file is reliably attributed to the Pod's ephemeral-storage total. Avoid deleting runtime or kubelet state to recover space. Use the owning component's supported cleanup and rotation mechanism.

After remediation, verify node byte and inode availability, the pressure condition's normal recovery window, and a replacement Pod that both starts and remains healthy. A newly created object is not evidence that admission or buffering is fixed.

The JSON projections and priority/ranking examples were checked offline against representative Pod and summary fixtures and the pinned source guards. No live DaemonSet, priority, or node configuration was changed.
