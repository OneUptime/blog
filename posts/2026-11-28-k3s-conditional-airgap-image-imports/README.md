# How to Reduce Air-Gapped K3s Restart Delays with Conditional Image Imports

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, Air-Gapped, Troubleshooting

Description: Reduce repeated K3s image archive processing with the conditional import cache, measure the improvement, and preserve an explicit image recovery procedure.

A K3s node can spend much of its restart importing image archives that have not changed. On slow edge storage, that work can delay the kubelet and make an otherwise healthy restart look stalled. Conditional image imports let K3s remember archives it has already processed across restarts. The cache is an optimization, so pair it with a separate check that the required images remain available.

This guide assumes Linux nodes using K3s's embedded containerd, the default data directory, and systemd. Substitute your actual data directory and service name when these differ. Server nodes normally run the agent components too and need the same image preparation as workers.

## Establish that archive processing is the delay

On one maintenance candidate, collect the version and startup journal:

```bash
sudo k3s --version
sudo journalctl -u k3s -b -o short-monotonic --no-pager
sudo ls -lh /var/lib/rancher/k3s/agent/images/
sudo k3s ctr --namespace k8s.io images list
```

For a worker, use `k3s-agent` in the journal command. Look for the interval around `Importing images from` and the corresponding completion message. Compare that with when the node becomes Ready. A delay before containerd starts, a datastore problem, or a missing registry dependency will need a different fix.

Keep a baseline for the same node and archive set. Record archive sizes, startup duration, storage type, and whether images were already present. Comparing a cold installation against a warm restart will exaggerate the cache's benefit.

## Check feature support

Conditional imports were introduced in the May 2025 release cycle; the upstream backport tracking explicitly identifies [v1.33.1+k3s1](https://github.com/k3s-io/k3s/issues/12268). Check the release branch you actually deploy rather than assuming an older binary understands this file.

The [image import documentation](https://docs.k3s.io/add-ons/import-images) explains the key behavior: without a persistent cache, K3s processes archives at startup; with the cache, unchanged archives can be skipped. Archive size and modification time drive that decision. It is not a content checksum or a complete inventory of containerd.

```mermaid
flowchart LR
    A[Node starts] --> B[Read image archive metadata]
    B --> C{Previously processed and unchanged?}
    C -->|Yes| D[Skip archive import]
    C -->|No| E[Import archive]
    E --> F[Persist cache metadata]
    D --> G[Continue startup]
    F --> G
```

Newer implementations also retain image names for pinning. That does not turn the cache into a guarantee that deleted image content will be restored. The [upstream watcher](https://github.com/k3s-io/k3s/blob/main/pkg/agent/containerd/watcher.go) still decides whether to import from file state.

## Enable the cache on one node

First confirm the correct archive for the installed release and CPU architecture is present. Keep the original archive: the optimization does not replace your offline recovery material.

```bash
sudo mkdir -p /var/lib/rancher/k3s/agent/images
sudo touch /var/lib/rancher/k3s/agent/images/.cache.json
```

Creating the file opts into persistence. Do not fill it with invented entries or copy a cache from another node. An empty file is valid; K3s populates it when archives are processed. Plan a restart within your normal availability procedure:

```bash
sudo systemctl restart k3s
sudo journalctl -u k3s --since '10 minutes ago' --no-pager
sudo cat /var/lib/rancher/k3s/agent/images/.cache.json
```

The first pass can still take the full import time. After it completes, compare a subsequent restart with the baseline. Check node readiness and image inventory as well as elapsed time. Repeat the rollout node by node, preserving server quorum and workload capacity.

Do not set a fixed expected speedup. Archives, compression, disk throughput, existing content, and other startup work determine how much time is saved.

## Keep cache misses and missing images separate

If an unchanged archive is unexpectedly imported, capture the cache before and after a restart, plus its size and timestamp. Upstream [issue 15026](https://github.com/k3s-io/k3s/issues/15026) reported a startup cache race on v1.35.8+k3s1 and was closed through a code fix. That report is a useful diagnostic lead, not proof that every later release has the problem. Check whether your deployed release includes the fix.

If an image was pruned, a fast restart can instead skip the archive that contains it. Recover by explicitly importing that archive, or stop the service, empty `.cache.json`, and start the service so it rebuilds its import state. Merely touching an archive is version-sensitive: compare the installed release's watcher behavior before relying on it.

The [air-gap installation guide](https://docs.k3s.io/installation/airgap) describes these recovery options and requires image distribution to each node when using local archives. Verify workload images separately from the bundled system archive, including every architecture on which the workload can run.

A useful operating rule is to recheck image coverage after pruning, bundle replacement, and node reprovisioning. Conditional imports can remove repeated work from a restart; your inventory and recovery procedure keep that faster restart dependable.
