# How to Reproduce Kubelet memory.available from Cgroup Statistics When free Shows Spare RAM

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Reconcile kubelet memory.available with cgroup working sets, matching scopes, and the Kubernetes 1.37 huge-page adjustment.

`free` and the kubelet can disagree without either command being broken. Linux's available-memory estimate and Kubernetes' eviction signal use different accounting. Start with the kubelet's own sample, then reconstruct the working-set calculation from the same cgroup scope and sampling window.

This guide checks Linux behavior against Kubernetes **v1.37.3**. It also accounts for the huge-page adjustment enabled by default in Kubernetes 1.37. Do not apply a node-level correction to an unrelated pod or container cgroup.

## Capture the signal the kubelet reports

Choose the affected node and save its summary, configuration, and Node object while the incident is happening:

```bash
node=worker-1
kubectl get --raw "/api/v1/nodes/$node/proxy/stats/summary" > summary.json
kubectl get --raw "/api/v1/nodes/$node/proxy/configz" > configz.json
kubectl get node "$node" -o json > node.json
jq '.node.memory' summary.json
jq '.kubeletconfig | {evictionHard, evictionSoft, featureGates}' configz.json
```

These read-only requests require permission to access the node proxy. The [Summary API documentation](https://kubernetes.io/docs/reference/instrumentation/node-metrics/) describes the stats endpoint. Check the sample's `time`, `usageBytes`, `workingSetBytes`, and `availableBytes`; a missing field is not a zero measurement.

Use `.node.memory.availableBytes` when comparing the node's memory signal with its configured threshold. Do not replace it with Node allocatable memory, a container limit, or the available column from `free`. Those answer different questions. The [eviction implementation](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/helpers.go) also distinguishes the node signal from allocatable-memory observations taken from the pod cgroup.

## Match the cgroup before comparing numbers

On the node, identify the cgroup version and the path whose stats you are examining. The relevant counter names differ:

| Accounting | Usage file | Inactive file-cache counter |
| --- | --- | --- |
| Cgroup v1 memory controller | `memory.usage_in_bytes` | `total_inactive_file` in `memory.stat` |
| Cgroup v2 | `memory.current` | `inactive_file` in `memory.stat` |

The [official eviction guide](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/#memory-signals) links reproduction scripts, but their scopes matter: the v1 example describes the root cgroup, while the v2 example uses `kubepods.slice`. Comparing a pod subtree with the node summary includes different processes and can produce a large discrepancy. Some v2 root controller files are absent; that is not a reason to substitute a convenient child cgroup and call it node memory.

Record the actual cgroup path with the captured counters. Compare a container or pod subtree with the corresponding summary entry, and use the node summary as the primary evidence for the node-level eviction decision.

## Reconstruct the working set from a saved snapshot

The working-set calculation subtracts inactive file-backed pages, with a floor of zero. It does not subtract all page cache. Save this script as `reconstruct_memory.py`:

```python
import pathlib
import sys

mode, directory, capacity_text, huge_text = sys.argv[1:]
root = pathlib.Path(directory)
capacity, huge = int(capacity_text), int(huge_text)
if mode not in {"v1", "v2"} or capacity < 0 or huge < 0:
    raise ValueError("Use v1/v2 and nonnegative byte counts")
usage_file = "memory.usage_in_bytes" if mode == "v1" else "memory.current"
inactive_key = "total_inactive_file" if mode == "v1" else "inactive_file"
usage = int((root / usage_file).read_text().strip())
stats = dict(line.split() for line in (root / "memory.stat").read_text().splitlines())
inactive = int(stats[inactive_key])
working = max(usage - inactive, 0)
if working > capacity:
    raise ValueError("Working set exceeds supplied capacity; check scope and inputs")
raw_available = capacity - working
print("working_set_bytes", working)
print("unadjusted_available_bytes", raw_available)
print("node_available_with_hugepage_adjustment", max(raw_available - huge, 0))
```

Supply the capacity appropriate to the scope. For the root/node reproduction, that is the node memory capacity used by the stats provider. Supply the total huge-page capacity only for the node adjustment when the relevant feature is enabled; otherwise pass `0`. The script deliberately fails on missing files or counters instead of treating incomplete evidence as zero usage.

For example, a synthetic 16 GiB node with 15 GiB usage, 2 GiB inactive file cache, and 2 GiB huge-page capacity gives a 13 GiB working set, 3 GiB unadjusted availability, and 1 GiB after adjustment. The arithmetic and both counter layouts were tested with saved fixtures, including missing counters and the zero clamp; no live node was stressed for this guide.

To run that synthetic example, prepare a saved counter directory for either layout. `snapshot-v1` must contain `memory.usage_in_bytes` with `16106127360` and `memory.stat` with `total_inactive_file 2147483648`. Alternatively, `snapshot-v2` must contain `memory.current` with `16106127360` and `memory.stat` with `inactive_file 2147483648`. These are fixture values, not measurements from your node. Run the command for the layout you saved:

```bash
python3 reconstruct_memory.py v1 ./snapshot-v1 17179869184 2147483648
python3 reconstruct_memory.py v2 ./snapshot-v2 17179869184 2147483648
```

Either command prints:

```text
working_set_bytes 13958643712
unadjusted_available_bytes 3221225472
node_available_with_hugepage_adjustment 1073741824
```

## Account for huge pages exactly once

In v1.37.3, the [summary provider](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/server/stats/summary.go) subtracts the Node's total huge-page capacity from node `availableBytes` when `HugepageAwareEviction` is enabled. The result is clamped at zero. The cgroup memory controller does not include hugetlb allocations in the same working-set accounting.

The summary value is **already adjusted**. Do not subtract huge pages again from `.node.memory.availableBytes`. The adjustment explains why the simple capacity-minus-working-set calculation can exceed the reported value on these nodes. Check the actual kubelet version and feature-gate configuration before applying this explanation to an older release.

The [stats conversion code](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/stats/helper.go) documents the underlying limit-minus-working-set calculation. Keep raw reconstruction and already processed summary values in separate columns during the investigation.

## Explain the remaining gap before tuning thresholds

Collect several closely timed samples. Cgroup counters, the Summary API, and `free` are not an atomic snapshot. Active file cache, system daemons outside the pod subtree, different cgroup scopes, and huge-page reservations can all explain apparent spare RAM.

Then compare the kubelet's reported value with the actual soft or hard threshold and inspect its eviction logs. A memory graph above zero does not establish that the configured headroom is sufficient. Resolve the accounting mismatch first; changing the threshold to match a different metric can merely delay eviction until the kernel has less room to recover.
