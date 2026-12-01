# How to Identify Active Page Cache Behind MemoryPressure During Disk-Intensive Kubernetes Jobs

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Attribute MemoryPressure during storage-heavy jobs to active file cache using cgroup snapshots, kubelet signals, and workload evidence.

A batch job can read or write a lot of data, build a large active page cache, and trigger `MemoryPressure` while its application heap stays almost flat. Restarting the job as a suspected memory leak can simply repeat the same sequence.

The useful question is whether file-backed memory is contributing to the kubelet's working-set signal at the time of eviction. This guide uses Linux cgroup v2 and Kubernetes 1.37 as its reference. It collects evidence without deliberately filling memory or changing reclaim settings.

## Establish the node-level symptom

Save the kubelet summary and the node's condition history while the problem is happening:

```bash
node=worker-1
kubectl get --raw "/api/v1/nodes/$node/proxy/stats/summary" > summary.json
kubectl get node "$node" -o json > node.json
jq '.node.memory' summary.json
jq '.status.conditions[] | select(.type == "MemoryPressure")' node.json
kubectl get pods -A --field-selector "spec.nodeName=$node" -o wide
```

The summary endpoint needs permission to access the node proxy. Use an approved node diagnostics route if that permission is unavailable. Save timestamps and the kubelet's effective eviction configuration alongside these snapshots. A healthy reading collected after an eviction cannot explain the earlier victim selection.

The Linux kubelet working-set calculation excludes `inactive_file`, but retains active file-backed pages. Kubernetes documents the resulting [interaction with storage-heavy workloads](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/#active-file-memory-is-not-considered-as-available-memory). This is a particular accounting rule; it does not mean the kernel can never reclaim an active page.

For the actual node eviction signal, use `.node.memory.availableBytes`. Do not replace it with `free` output or infer it by subtracting the memory of one job from node capacity. On Kubernetes 1.37, huge-page reservations can also affect that field. The [summary implementation](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/server/stats/summary.go) applies that node adjustment before returning it.

## Locate the workload's cgroup

On the node, obtain the workload process PID through your container runtime's inspection tooling. Then inspect its host cgroup membership:

```bash
pid=12345 # Replace with a verified host PID for the running container.
cat "/proc/$pid/cgroup"
```

In a unified hierarchy, a line beginning `0::` gives the cgroup path relative to the cgroup mount. Resolve it using the host's mount layout. A container's own mount namespace can expose a different root, so do not join a container-visible path to an arbitrary host mount.

For the remainder of the example, set `cg` to that verified directory. Confirm that it contains the expected process or descendants and record the container ID. A replacement Pod has a different cgroup. For a multi-container job, inspect each relevant container or its common Pod ancestor; avoid summing an ancestor together with its children.

```bash
cg=/sys/fs/cgroup/replace-with-verified-cgroup
cat "$cg/memory.current"
cat "$cg/memory.stat"
cat "$cg/memory.events"
cat "$cg/io.stat"
cat "$cg/memory.pressure"
```

The [cgroup v2 memory interface](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory) distinguishes type-based counters from reclaim-list counters. These are overlapping views, not independent columns to add into a total.

## Compare repeated samples

Save this as `cache-snapshot.py` and run it with the verified cgroup path. It reads required counters strictly and marks optional counters as unavailable. Missing data must not silently become zero.

```python
import json
from pathlib import Path
import sys
import time

root = Path(sys.argv[1])
values = {
    key: int(value)
    for key, value in (line.split() for line in (root / "memory.stat").read_text().splitlines())
}
usage = int((root / "memory.current").read_text().strip())
result = {
    "timestamp": time.time(),
    "cgroup": str(root),
    "usage_bytes": usage,
    "working_set_estimate_bytes": max(usage - values["inactive_file"], 0),
}
for key in ("anon", "file", "shmem", "active_file", "inactive_file",
            "file_dirty", "file_writeback", "workingset_refault_file"):
    result[key] = values.get(key)
print(json.dumps(result))
```

Run it at representative stages: before I/O starts, during the busiest phase, after I/O subsides, and after the job becomes idle. The two reads are not an atomic snapshot, so small discrepancies are expected. This is an estimate for the selected cgroup, not a reconstruction of the node's complete eviction signal.

Consider this illustrative pair, in GiB:

| Measurement | Before scan | During scan |
| --- | ---: | ---: |
| Cgroup usage | 3 | 9 |
| Anonymous memory | 2 | 2 |
| Active file pages | 0.5 | 6.5 |
| Inactive file pages | 0.5 | 0.5 |
| Estimated working set | 2.5 | 8.5 |

A stable anonymous component and growing active file component support a cache explanation. They do not prove that all growth is harmless. Check whether the job's behavior and the node signal move together, whether other workloads contribute, and whether the cache shrinks or changes lists after the workload settles.

## Distinguish three different problems

A rising `anon` value across repeated, comparable job runs suggests investigating retained application allocations. A rising `shmem` value points toward tmpfs or shared memory, which needs different ownership analysis. An increase in `file_dirty` or `file_writeback` suggests that writeback progress may be relevant; inspect storage throughput and latency before changing memory settings.

Use `workingset_refault_file` as a cumulative counter. Its increase between samples can reveal that recently reclaimed file pages were needed again. Do not interpret its absolute value as current cache size.

Read `memory.events` to distinguish a cgroup limit or OOM event from node-pressure eviction. For application impact, correlate memory and I/O [Pressure Stall Information](https://docs.kernel.org/accounting/psi.html) with job duration and request latency. PSI percentages describe stalled time; they are not percentages of RAM used.

## Change workload behavior with evidence

Reduce concurrent scans or write buffers when they create avoidable bursts. Consider spreading storage-heavy jobs across nodes and measuring their full charged memory, including file cache, before setting requests and limits.

The Kubernetes documentation suggests equal memory requests and limits for workloads affected by active file cache. Treat that as a sizing decision to validate: a limit that is too small can produce cgroup OOM kills, and a request that is too large can prevent scheduling. Memory equality alone also does not establish Guaranteed QoS, which has CPU requirements. No QoS class gives unconditional protection from node-pressure eviction.

Do not use a node-wide cache drop as the diagnosis. It changes every workload's I/O behavior and can hide the original timing. Prefer a controlled workload comparison on an appropriate test node, then check that both eviction frequency and application performance improve.

The parser above was checked with synthetic cgroup files, including missing optional counters and changing inactive-file values. Those checks verify the example's arithmetic and missing-data behavior; they do not reproduce a live kernel reclaim or kubelet eviction.
