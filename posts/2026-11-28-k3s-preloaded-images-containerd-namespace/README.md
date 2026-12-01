# How to Find Preloaded K3s Images Missing from the Kubernetes Containerd Namespace

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, Containerd, Troubleshooting

Description: Locate preloaded images by node, containerd socket, namespace, and exact reference before repairing K3s image availability without another registry pull.

Seeing an image in `docker images` or `ctr images list` does not establish that a K3s Pod can use it. You must inspect the runtime on the destination node, connect to the right containerd socket, and select the Kubernetes containerd namespace. A mismatch at any one of these levels can make a successful preload invisible to the kubelet.

The examples assume Linux with embedded K3s containerd. If K3s uses Docker or an external CRI endpoint, inspect that runtime instead; the default K3s socket is not the appropriate target.

## Follow the Pod to its node

Start with the failed workload:

```bash
kubectl -n production get pod api-0 -o wide
kubectl -n production describe pod api-0
```

Record the node, full image reference, and pull policy. Perform the remaining checks on that node. Importing into a server does not automatically import into workers, and a workstation Docker daemon is a separate image store.

The [K3s import guide](https://docs.k3s.io/add-ons/import-images) describes images as cached locally on each node. Treat node identity as part of every import command's context, especially when an SSH session or automation inventory can target more than one machine.

## Separate socket selection from namespace selection

On the node, compare these inventories:

```bash
sudo k3s ctr version
sudo k3s ctr namespaces list
sudo k3s ctr --namespace default images list
sudo k3s ctr --namespace k8s.io images list
sudo k3s crictl images
```

The [K3s ctr wrapper](https://github.com/k3s-io/k3s/blob/main/pkg/ctr/main.go) defaults to `/run/k3s/containerd/containerd.sock` and `k8s.io`. Ordinary upstream `ctr` defaults to the namespace named `default`; it may also target a different daemon. Using the bundled wrapper avoids relying on a system-wide CLI configuration.

For an explicit socket check:

```bash
sudo k3s ctr \
  --address /run/k3s/containerd/containerd.sock \
  --namespace k8s.io images list
```

Place these global options before `images`. If you use a custom runtime endpoint, verify it from K3s's service configuration and the generated runtime configuration rather than guessing a socket path.

[Containerd namespaces](https://github.com/containerd/containerd/blob/main/docs/namespaces.md) separate image names and metadata even when underlying content is shared. The containerd namespace `k8s.io` is unrelated to a Kubernetes namespace such as `production` or `default`. Creating a Kubernetes namespace cannot move an image record between containerd namespaces.

| Observation | Likely next check |
|---|---|
| Present in K3s `default`, absent in `k8s.io` | Reimport into `k8s.io` |
| Present only in another daemon | Export from that daemon, import into K3s |
| Present on another node | Stage on the actual destination node |
| Present in `k8s.io`, absent from CRI inventory | Check image metadata, runtime health, and import completion |
| Present under another tag or registry prefix | Match the Pod's exact reference |

## Repair the import in the correct namespace

If you retained a verified archive for this node's architecture, importing it directly is usually simplest:

```bash
sudo k3s ctr --namespace k8s.io images import /var/tmp/api-2.4.1.tar
sudo k3s ctr --namespace k8s.io images list
sudo k3s crictl images
```

This example uses an uncompressed Docker or OCI archive. Check `sudo k3s ctr images import --help` for the embedded containerd version before adding platform or compression-related options. Do not assume that an image index proves every architecture's layers were included.

If the only copy is in the wrong namespace of the same K3s daemon, export it first and then import the resulting archive:

```bash
set -euo pipefail
image=registry.example.com/team/api:2.4.1
archive=/var/tmp/api-namespace-recovery.tar
sudo k3s ctr --namespace default images export "$archive" "$image"
sudo k3s ctr --namespace k8s.io images import "$archive"
sudo k3s crictl images
```

Choose an unused scratch filename and ensure adequate space. The [containerd export command](https://github.com/containerd/containerd/blob/v2.0.5/cmd/ctr/commands/images/export.go) takes the output path followed by image references. Export can fail if required content is incomplete; stop there and obtain a complete archive. For another daemon, use its verified socket for the export and the K3s socket for the import.

Leave the original image in place until the workload is validated. Deleting image stores or namespaces is unnecessary for this repair.

## Verify what the kubelet will actually request

Compare the final reference with the Pod specification, including registry hostname, repository path, tag or digest. Direct `ctr` imports do not run K3s's additional registry aliasing, so a deployment expecting a rewritten system reference may still need the normal K3s archive import path.

Finally, [image pull policy](https://kubernetes.io/docs/concepts/containers/images/) matters even when the image is local. `IfNotPresent` can use a matching local image, `Never` requires one, and `Always` still asks the registry to resolve the reference. Diagnose the policy instead of repeatedly importing the same bytes.

Wait for the workload retry and check container status and events. Repeat the inventory check on every node eligible to run the Pod before rescheduling or rolling out additional replicas.
