# How to Reduce Repeated Node-Pressure Evictions by Configuring Minimum Resource Reclaim

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Set a practical kubelet evictionMinimumReclaim margin and verify that it reduces repeated pressure episodes without excessive disruption.

A node can repeatedly evict Pods when each cleanup recovers only a small amount of space. Availability rises just above the trigger, a replacement workload writes more data, and the node crosses the same threshold again.

`evictionMinimumReclaim` adds a recovery margin to an eviction threshold. It can reduce this cycle, but the tradeoff is that an episode may reclaim more resources and evict additional Pods. Choose the margin from the workload's consumption pattern and verify the result on a staging node pool.

## Understand the target

For a byte-availability signal, the useful model is:

```text
trigger when available < threshold
once eviction is active, recovery target = threshold + minimum reclaim
```

The minimum reclaim is not simply the number of bytes freed since the first bad sample. Suppose `nodefs.available` has a 10 GiB threshold and a 2 GiB reclaim margin. If the first observation is 8 GiB, reaching 12 GiB requires a net gain of 4 GiB. Ongoing writes can make the gross cleanup larger still.

This follows the [Kubernetes 1.37.3 threshold comparison](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/helpers.go), which adds the reclaim quantity when evaluating an already active threshold. The [eviction manager](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/eviction_manager.go) carries unresolved thresholds between evaluations. It does not wait until one Pod alone can provide the entire margin.

| Available space | Fresh 10 GiB trigger | Previously active target of 12 GiB |
| ---: | --- | --- |
| 8 GiB | Breached | Unresolved |
| 10 GiB | Not breached | Unresolved |
| 11 GiB | Not breached | Unresolved |
| 12 GiB | Not breached | Resolved for this signal |

These comparisons do not guarantee a particular victim count or exact recovery time. Garbage collection, eligible victims, measurements, and concurrent writes determine what can actually be recovered.

## Configure a bounded margin

Merge this example into the configuration managed by your node provisioning system:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
mergeDefaultEvictionSettings: true
evictionHard:
  nodefs.available: "10%"
evictionMinimumReclaim:
  nodefs.available: "2Gi"
```

On a filesystem with 100 GiB capacity, 10% corresponds to 10 GiB, so the target is 12 GiB. On a 500 GiB filesystem, the same settings yield a 50 GiB trigger and a 52 GiB recovery target. The absolute 2 GiB margin stays the same while the percentage threshold changes with capacity.

The [configuration reference](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/) defines the map by signal name. Only signals with applicable eviction thresholds gain a useful reclaim policy. Preserving defaults avoids accidentally removing other hard thresholds while customizing `nodefs.available`.

Choose a target that fits within the real filesystem capacity and leaves room for normal workload operation. A margin larger than the recoverable data can prolong disruption without solving the capacity problem. Do not use a large value as a substitute for fixing an unbounded writer.

For supported split image/container storage, Kubernetes 1.37 derives `containerfs` thresholds from the appropriate node or image filesystem settings. The [filesystem threshold implementation](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/helpers.go) also copies their reclaim settings. Do not assume an independent custom `containerfs` override will take effect.

## Size the margin from observed bursts

Measure the write rate after recovery, the delay before new capacity can be added, and the normal size of cleanup operations. A starting planning estimate is:

```text
recovery margin ≈ expected net consumption during the desired quiet interval
```

For example, 8 MiB/s of sustained net consumption over three minutes is 1,440 MiB. A 2 GiB margin would last about 256 seconds at that rate if nothing else changed. This is capacity planning arithmetic, not a kubelet guarantee: image pulls, large logs, and multiple replacement Pods can consume it much faster.

Review eviction counts per episode as well as time between episodes. If a larger margin reduces event frequency by terminating several useful workloads each time, it may be a poor tradeoff. Consider reducing job concurrency, bounding scratch storage and logs, expanding the correct filesystem, or reserving more capacity instead.

## Verify the effective policy and recovery

After deploying through your supported configuration mechanism, inspect what the kubelet actually loaded:

```bash
node=worker-1
kubectl get --raw "/api/v1/nodes/$node/proxy/configz" |
  jq '.kubeletconfig | {evictionHard, evictionSoft,
                        evictionMinimumReclaim, mergeDefaultEvictionSettings}'
kubectl get --raw "/api/v1/nodes/$node/proxy/stats/summary" |
  jq '.node | {nodefs: .fs, imagefs: .runtime.imageFs,
               containerfs: .runtime.containerFs}'
```

These commands require node-proxy access. Check every node pool that receives the change, especially if sizes or runtime storage layouts differ. Use filesystem `availableBytes` and its matching capacity, not directory size or an unrelated mount.

During a controlled staging incident, record the threshold crossing, node-level garbage collection, each eviction, availability after cleanup, and the next consumption burst. Confirm that recovery approaches the configured target and that fewer repeated incidents occur under comparable load. Preserve evidence if the target cannot be reached.

## Keep the other timers separate

Minimum reclaim controls a resource margin. `evictionSoftGracePeriod` controls how long a soft threshold must remain breached before eviction. `evictionPressureTransitionPeriod` controls how long the pressure condition persists after its last relevant observation. None of these creates storage capacity.

Even when the reclaim target is reached, `DiskPressure` can remain true for its transition window. Conversely, a long transition window does not mean the kubelet will reclaim extra bytes. Diagnose the resource trajectory and condition timing separately.

The configuration was parsed and its examples checked offline, including percentage thresholds on two capacities and exact recovery boundaries. No live node was filled or evicted. Before a broad rollout, use a staging workload representative of the write bursts that caused the original cycle.
