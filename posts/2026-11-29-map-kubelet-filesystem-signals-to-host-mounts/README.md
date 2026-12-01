# How to Map Kubelet nodefs, imagefs, and containerfs Signals to the Correct Host Mounts

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Map nodefs, imagefs, and containerfs observations to runtime storage paths and actual host filesystems before diagnosing DiskPressure.

An eviction message mentioning `imagefs.available` does not tell you to clean `/var/lib/containerd` on every node. Runtime roots can be relocated, mounts can be shared, and the same disk can appear under several kubelet filesystem identifiers.

Build a mapping from the observed signal to runtime-reported paths and then to host mounts. This read-only workflow uses Kubernetes 1.37 and `crictl` 1.37 as its reference.

## Start with the three logical roles

| Identifier | Role |
| --- | --- |
| `nodefs` | The node filesystem observed for kubelet-managed local data such as logs and disk-backed `emptyDir` |
| `imagefs` | Image-layer storage reported by the runtime; it can also contain writable container layers |
| `containerfs` | Writable-layer storage when exposed through the supported filesystem reporting path |

The [Kubernetes filesystem documentation](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/#eviction-signals) describes three common layouts:

| Layout | Shared identities |
| --- | --- |
| Single filesystem | `nodefs = imagefs = containerfs` |
| Separate runtime disk | `imagefs = containerfs`, separate from `nodefs` |
| Split image storage | `nodefs = containerfs`, separate from read-only `imagefs` |

These are supported arrangements to recognize, not a reason to invent a third filesystem. In Kubernetes 1.37, split image storage requires `KubeletSeparateDiskGC`; the documentation lists CRI-O 1.29 or later for `containerfs` support. Verify the exact runtime and release rather than assuming that installing a newer kubelet creates the feature on any runtime.

## Save the kubelet's filesystem observations

With permission to access the node proxy:

```bash
node=worker-1
kubectl get --raw "/api/v1/nodes/$node/proxy/stats/summary" > summary.json
jq '.node | {
  nodefs: .fs,
  imagefs: .runtime.imageFs,
  containerfs: .runtime.containerFs
}' summary.json
```

Record sample times, capacity, available bytes, total inodes, and free inodes. Keep the underlying JSON because omitted fields are meaningful. A missing `containerFs` section is not an empty filesystem or zero capacity.

The [Summary API types](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/kubelet/pkg/apis/stats/v1alpha1/types.go) distinguish runtime usage from whole-filesystem availability. In particular, image or writable-layer `usedBytes` need not account for every consumer on the filesystem. Do not derive available space as capacity minus image usage when an explicit availability measurement exists.

The Summary API does not provide a complete mount-path inventory. Equal capacities are only a clue: two separate disks can have the same size.

## Ask the runtime for its filesystem paths

On the affected node, use a `crictl` configuration that points to the same runtime and image service as the kubelet:

```bash
crictl version
crictl imagefsinfo -o table
```

The [official crictl command](https://github.com/kubernetes-sigs/cri-tools/blob/v1.37.0/cmd/crictl/image.go) prints image and container filesystem information, including mountpoint identifiers when supplied. The [CRI API](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/cri-api/pkg/apis/runtime/v1/api.proto) makes the container filesystem list optional.

Inspect all returned entries. If the runtime returns no container filesystem, do not create a `containerfs` mount association from its absence. Check runtime support, effective feature gates, and kubelet filesystem-detection logs.

Also identify the configured kubelet root, Pod log directory, and runtime storage directories from service arguments and platform configuration. `/var/lib/kubelet` and `/var/log/pods` are common examples, not universal facts. The runtime's socket path is not its storage root.

## Resolve each path in the host mount namespace

For every verified path, run host-side tools such as:

```bash
storage_path=/var/lib/kubelet # Replace with a path established above.
findmnt --target "$storage_path" --output TARGET,SOURCE,FSTYPE,MAJ:MIN
df -B1 "$storage_path"
df -i "$storage_path"
```

[`findmnt --target`](https://man7.org/linux/man-pages/man8/findmnt.8.html) finds the filesystem containing a file or directory, so the path does not need to be a mountpoint itself. Explicit output columns make the result easier to compare across samples.

Run this in the host mount namespace. A container's `/` and `/var/lib/kubelet` can refer to entirely different mounts. The Linux [`mountinfo` interface](https://man7.org/linux/man-pages/man5/proc_pid_mountinfo.5.html) records mount IDs, device numbers, and bind-mount roots for a specific process's namespace. Use it when bind mounts, overlay mounts, or namespace differences make a simple path comparison ambiguous.

For overlay-based storage, identify the backing storage from the runtime's configuration and filesystem identifiers. A container's overlay mount is not automatically a separately reclaimable physical disk. Bind mounts can have different paths and mount IDs while sharing the same underlying filesystem.

## Write down a concrete mapping

An illustrative separate-runtime-disk result could look like this:

| Signal group | Evidence path | Host filesystem | Recovery focus |
| --- | --- | --- | --- |
| `nodefs` | Verified kubelet and log roots | `/dev/nvme0n1p2`, mounted at `/` | Local scratch, logs, other node consumers |
| `imagefs` | Runtime-reported storage path | `/dev/nvme1n1`, mounted at `/runtime` | Image and writable-layer storage |
| `containerfs`, if reported as shared | Same runtime filesystem | `/dev/nvme1n1` | Same physical capacity as `imagefs` |

This table is an example, not expected output. Store real mount identity, paths, timestamps, runtime version, and the corresponding Summary fields for each node pool. Repeated logical identifiers must not become duplicate physical-capacity totals in a dashboard.

## Use the mapping before cleanup

Check bytes and inodes on the mapped filesystem. Clearing images cannot fix a different filesystem full of logs. Increasing a disk byte request does not reserve inodes. A nearly empty directory does not rule out space held by deleted open files or another consumer on the same filesystem.

Kubernetes only accounts for [supported local-storage layouts](https://kubernetes.io/docs/concepts/storage/ephemeral-storage/). Adding arbitrary mounts beneath kubelet or runtime directories can break the correspondence between physical usage and reported ephemeral-storage accounting. Resolve such a layout issue before relying on a Pod limit as protection.

The summary projection and shared-filesystem mapping were checked with offline fixtures. The Linux mount commands and `crictl` options were verified against their documentation and versioned source; they were not run against a live node or runtime. The outcome to seek is a defensible signal-to-mount map, then a cleanup or capacity change that affects that exact filesystem.
