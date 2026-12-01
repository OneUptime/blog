# How to Explain DiskPressure That Persists After Freeing Disk Space on a Kubernetes Node

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Distinguish a lingering pressure transition window from wrong-mount cleanup, inode exhaustion, and unmet minimum reclaim targets.

You remove several gigabytes from a node, `df` improves, and `DiskPressure` remains `True`. That does not immediately mean the cleanup failed. The kubelet may be observing another filesystem, an inode shortage, an unmet reclaim target, or its pressure transition window.

Treat these as separate hypotheses. A node condition is a decision with history; it is not a direct rendering of the latest `df -h` output.

## Capture what the kubelet sees

Save the node, effective configuration, and filesystem summary together:

```bash
node=worker-1
kubectl get node "$node" -o json > node.json
kubectl get --raw "/api/v1/nodes/$node/proxy/configz" > configz.json
kubectl get --raw "/api/v1/nodes/$node/proxy/stats/summary" > summary.json
jq '.status.conditions[] | select(.type == "DiskPressure")' node.json
jq '.kubeletconfig | {
  evictionHard, evictionSoft, evictionSoftGracePeriod,
  evictionMinimumReclaim, evictionPressureTransitionPeriod
}' configz.json
jq '.node | {nodefs: .fs, imagefs: .runtime.imageFs,
             containerfs: .runtime.containerFs}' summary.json
```

The proxy endpoints require appropriate access. If they are unavailable, collect the same information through your platform's node diagnostics process. Keep the sample timestamps and node identity with the evidence.

The [Summary API](https://kubernetes.io/docs/reference/instrumentation/node-metrics/) exposes the kubelet's observations, while the [stats types](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/kubelet/pkg/apis/stats/v1alpha1/types.go) define filesystem byte and inode fields. Missing `containerFs` is not a measurement of zero free space; support depends on runtime, feature configuration, and layout.

## Check every disk signal

The [node-pressure documentation](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/) maps byte and inode signals for `nodefs`, `imagefs`, and supported `containerfs` layouts to the same `DiskPressure` condition. Freeing space on `/` cannot resolve a separate full image filesystem. Removing one large file might recover bytes while leaving an inode shortage caused by millions of small files.

For each reported filesystem, compare:

```text
byte availability fraction = availableBytes / capacityBytes
inode availability fraction = inodesFree / inodes
```

Require the fields to exist and the denominator to be nonzero. Compare the result with every configured hard and soft threshold for that signal. A soft threshold can keep the pressure condition true even before its hold period permits an eviction.

On the node, use the actual kubelet, log, and runtime storage paths:

```bash
df -h /var/lib/kubelet /var/log
df -i /var/lib/kubelet /var/log
```

These are common paths, not a guarantee about your installation. Include the verified runtime storage root and map each path to its host mount. Do not assume three logical filesystem names mean three separate disks.

## Check the recovery target, not only the trigger

If `evictionMinimumReclaim` is configured, a threshold that already triggered eviction can remain unresolved until the kubelet recovers the additional margin.

For example, on a filesystem with 100 GiB capacity, a `nodefs.available` threshold of 10% triggers below 10 GiB. With a 2 GiB minimum reclaim, the recovery target is 12 GiB available. At 11 GiB, the original trigger is no longer breached, but the previously active reclaim target remains unmet.

The [v1.37.3 eviction manager](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/eviction_manager.go) merges these unresolved thresholds into its observations before updating pressure-condition timing. This matters: “the disk passed 10% at 12:01” is not sufficient evidence that the recovery timer started then.

## Measure from the last pressure observation

The default `evictionPressureTransitionPeriod` is five minutes. In the [pinned helper implementation](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/helpers.go), a condition remains present while the elapsed time since its last observation is less than that period.

An illustrative timeline with no minimum reclaim:

| Time | Observation | Expected interpretation |
| --- | --- | --- |
| 12:00 | Disk threshold crossed | Pressure is observed |
| 12:01 | Cleanup restores enough capacity | Future healthy samples can begin recovery |
| 12:03 | Another brief threshold crossing | Last-observed pressure time moves to 12:03 |
| 12:07 | Healthy | Still inside the five-minute window |
| 12:08 or later | Healthy | Eligible to clear at a subsequent evaluation and status update |

The Node condition's `lastTransitionTime` records a condition transition; it is not the time of every pressure observation. Repeated samples and kubelet logs are needed to reconstruct a reset of the window. Collection intervals, status propagation, and stale or failed stats collection can further affect when the API shows recovery.

Do not shorten the transition period merely to make the condition disappear. That can reintroduce rapid scheduling and eviction cycles if consumption repeatedly crosses the threshold.

## Confirm the cleanup released real capacity

An unlinked file can still consume blocks while a process holds it open. In that case a directory listing or `du` can improve without the corresponding filesystem availability improving. Investigate open deleted files and have the owning application close or reopen them using its supported procedure.

Likewise, image cleanup only helps the filesystem containing those images. Workload-generated logs, scratch files, or system processes may immediately consume the recovered space. Compare availability over several samples instead of relying on the cleanup command's success message.

Once all relevant signals and reclaim targets are healthy, observe a full transition window and confirm the condition and associated taint clear through their normal controllers. Manually removing the taint does not fix the underlying observation. If the condition persists beyond that evidence, inspect kubelet health, configuration loading, and stats collection errors before assuming the timer is wrong.

The timeline and reclaim arithmetic were checked with offline fixtures against Kubernetes 1.37.3 source. They illustrate decision boundaries; they are not measurements from a live node.
