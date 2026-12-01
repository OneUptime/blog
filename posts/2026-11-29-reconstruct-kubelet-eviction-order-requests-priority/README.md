# How to Reconstruct Kubelet Eviction Order from Resource Requests and Pod Priority

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Reconstruct memory-pressure candidate order from working sets, effective requests, priorities, and the kubelet comparator instead of QoS guesses.

A high-priority Pod was evicted while a lower-priority Pod survived. Before changing PriorityClasses, check whether the victim exceeded its request for the resource under pressure. For ordinary candidates with usable memory statistics, that comparison happens before priority.

Reconstructing an eviction means recovering the inputs the kubelet had at the time, then applying the comparator for the actual resource. A current dashboard and a list of QoS classes are insufficient.

This guide pins implementation details to Kubernetes 1.37.3. Its worked example covers memory pressure and ordinary, non-critical Pods with complete statistics.

## Preserve the candidate set

Save the victim and every Pod assigned to its node while the original objects still exist:

```bash
namespace=batch
pod=worker-abc
kubectl -n "$namespace" get pod "$pod" -o json > victim.json
node=$(jq -r '.spec.nodeName' victim.json)
kubectl get pods -A --field-selector "spec.nodeName=$node" -o json > candidates.json
kubectl get --raw "/api/v1/nodes/$node/proxy/stats/summary" > summary.json
jq '{uid: .metadata.uid, node: .spec.nodeName,
     reason: .status.reason, message: .status.message,
     priority: .spec.priority}' victim.json
```

The summary request requires node-proxy permission. Preserve kubelet logs and historical metrics if the incident already passed. A replacement Pod can reuse a name while having a new UID, new usage, and different admission-time defaults.

Confirm that the event was kubelet node-pressure eviction. An OOM kill, Pod storage-limit violation, scheduler preemption, or administrative deletion requires a different reconstruction.

## Recover three values for memory pressure

For each candidate, collect the numeric `.spec.priority`, the memory request used by the kubelet, and its memory working set at the relevant time.

The [ranking source](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/helpers.go) uses Pod summary memory `workingSetBytes` and joins summary records by Pod UID. Do not substitute process RSS or a sum of unrelated container samples without documenting the difference.

The [request helper](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/api/v1/resource/helpers.go) delegates request accounting to Kubernetes resource helpers and considers Pod-level resources and applicable overhead. For a simple Pod with ordinary containers, no init containers, no Pod-level resource specification, and no overhead, summing container memory requests is straightforward. For other Pods, use the version's actual accounting rules rather than blindly summing every container entry.

Read requests from admitted Pod objects, not only the Deployment manifest. Defaults and mutations may have changed them. Convert quantities to a common unit and keep missing statistics distinct from zero usage.

## Apply the comparisons in order

For complete memory statistics, the ordering is:

1. Candidates using more than their request come first.
2. Within the same above-request group, lower numeric priority comes first.
3. Within the same group and priority, larger `usage - request` comes first.

The final comparison is an absolute difference, not `usage / request`. It also applies to candidates below their requests, where the difference can be negative. Equality with the request is not an exceedance.

Consider these illustrative values, all in MiB:

| Pod | Request | Working set | Priority | Usage minus request |
| --- | ---: | ---: | ---: | ---: |
| A | 400 | 500 | 1000 | 100 |
| B | 1000 | 900 | -10 | -100 |
| C | 100 | 200 | 0 | 100 |
| D | 1000 | 1300 | 0 | 300 |

The candidate order is **D, C, A, B**. D and C exceed requests and have lower priority than A. D precedes C because its absolute excess is larger, even though C has the larger usage/request ratio. B is below its request, so its low priority does not put it ahead of these three above-request candidates.

This small Python example makes the ordering explicit:

```python
pods = [
    {"name": "A", "request": 400, "usage": 500, "priority": 1000},
    {"name": "B", "request": 1000, "usage": 900, "priority": -10},
    {"name": "C", "request": 100, "usage": 200, "priority": 0},
    {"name": "D", "request": 1000, "usage": 1300, "priority": 0},
]

def memory_key(pod):
    if pod["usage"] is None or pod["request"] is None:
        raise ValueError("This example requires complete memory data")
    excess = pod["usage"] - pod["request"]
    return (0 if excess > 0 else 1, pod["priority"], -excess)

ordered = sorted(pods, key=memory_key)
print([pod["name"] for pod in ordered])
```

This is an explanatory model, not a full kubelet simulator. Exact ties do not provide a meaningful predicted victim from these keys alone; do not use Python's stable ordering as evidence of a kubelet tie-breaking guarantee.

## Account for exceptions before claiming a mismatch

The source favors candidates whose entire Pod stats record is unavailable in its first memory comparison. That is different from a present stats record with a missing memory field. Treat either as incomplete evidence in an incident reconstruction, and inspect the pinned implementation rather than replacing both with zero in your spreadsheet.

Candidate ranking is also separate from actual eviction. The [eviction manager](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/eviction_manager.go) attempts node-level reclamation, checks candidate eligibility, and stops after a successful Pod eviction in that pass. Its critical-Pod handling can skip a candidate. New observations on the next pass can change the order.

If the first-ranked ordinary Pod has already terminated, or usage changes while shutdown completes, a later incident can have a different order. Preserve the original timestamps and eligibility evidence.

## Use the correct resource comparator

For disk byte pressure, usage depends on the affected filesystem layout: local volumes, logs, and writable layers do not always belong to the same accounting scope. Use the source's filesystem mapping before comparing usage with `ephemeral-storage` requests.

There are no Pod requests for inodes or PIDs. Those pressure paths cannot be reconstructed by copying the memory example with another unit. Consult their priority and usage comparisons separately. QoS names are based on CPU and memory and are not the disk-pressure sorting key.

The [Pod priority documentation](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/) explains scheduler behavior, but scheduler preemption and kubelet eviction are distinct decisions. A higher priority can reduce eviction risk within the relevant comparison group; it does not turn an ordinary Pod into a node-capacity guarantee.

The Python example was executed against the worked table and additional equality, below-request, missing-data, and ratio-versus-difference fixtures. No live eviction was induced. A useful incident conclusion states the selected resource, candidate UID, request, usage, priority, and sample time—and identifies any missing input that prevents an exact reconstruction.
