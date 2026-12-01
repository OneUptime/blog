# How to Verify Air-Gap Image Coverage Before Rescheduling K3s Pods to Another Node

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, Air-Gapped, Troubleshooting

Description: Build a node-by-node image coverage check before moving K3s workloads, accounting for exact references, init containers, architectures, and offline pull policies.

A Pod running successfully on one K3s node proves little about its replacement on another node. The destination may lack an init-container image, contain a different tag, or have only the wrong architecture's layers. These failures often appear during a drain, precisely when spare capacity matters most.

Before rescheduling, verify image coverage for all eligible destination nodes. This guide assumes Linux nodes with embedded containerd and local image archives. If you depend on an internal registry or an explicitly configured distributed mirror, include that dependency in the check.

## Define the destination set

Collect node identities and architecture labels:

```bash
kubectl get nodes -o wide
kubectl get nodes -L kubernetes.io/arch,kubernetes.io/os
kubectl -n production get deployment payments -o yaml
```

Review node selectors, required affinity, taints and tolerations, topology rules, and storage constraints. [Kubernetes scheduling rules](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) determine where a replacement may run. Include schedulable servers as well as workers. A node that is not selected today can become eligible after a label or affinity change.

Write down each eligible node and its architecture. Check every member of this set, not just the node you expect the scheduler to pick. An image check is separate from available CPU, memory, volume access, and disruption-budget checks.

## Build a complete requirement list

Record fully qualified image references from the desired manifests. Include ordinary containers, init containers, sidecars, relevant DaemonSets, and any Jobs or hooks that the operation creates. Running Pods alone miss scaled-to-zero Deployments, future CronJobs, and upgrade Jobs.

Keep a simple file for each workload group, with one exact reference per line:

```text
registry.example.com/payments/api:2.4.1
registry.example.com/payments/migrate:2.4.1
registry.example.com/platform/proxy:1.8.0
```

Save it as `required-images.txt`. For digest-pinned workloads, use their exact `repository@sha256:...` references. Normalize short names explicitly when building the file; the comparison below deliberately does not guess that two different strings identify the same image.

System coverage needs its own inventory: the pause image, enabled packaged components, storage/network add-ons, Helm job images, and any system-upgrade-controller, drain, prepare, or upgrade images needed during maintenance. The K3s release archive and application archive serve different purposes. Review custom component overrides against the manifests actually installed.

## Capture runtime inventory on every node

On each eligible node, run:

```bash
sudo k3s crictl images -o json > node-images.json
sudo k3s ctr --namespace k8s.io images list
```

Keep each result under a distinct node name when collecting it centrally. The bundled `crictl` queries the CRI image service used by K3s. Its [image command implementation](https://github.com/kubernetes-sigs/cri-tools/blob/master/cmd/crictl/image.go) supports JSON output containing repository tags and digests.

Save this comparison as `check-images.py`:

```python
import json
import pathlib
import sys

required_path, inventory_path = map(pathlib.Path, sys.argv[1:3])
required = {line.strip() for line in required_path.read_text().splitlines()
            if line.strip() and not line.lstrip().startswith("#")}
if not required:
    raise SystemExit("Requirement list is empty")
inventory = json.loads(inventory_path.read_text())
available = set()
for image in inventory["images"]:
    available.update(image.get("repoTags") or [])
    available.update(image.get("repoDigests") or [])
missing = sorted(required - available)
for reference in missing:
    print("MISSING", reference)
print(f"{len(required) - len(missing)}/{len(required)} references found")
sys.exit(1 if missing else 0)
```

Run it once per node:

```bash
python3 check-images.py required-images.txt worker-b-images.json
```

A nonzero result blocks your coverage check. A successful result establishes only that the references were reported by CRI at collection time. It does not validate every layer, architecture, registry credential, or application startup path.

## Verify platforms and pull behavior

Use the architecture-specific K3s archive matching each node's release. For application images, verify that your transferred artifact includes the required platform content; a multi-platform index can exist without every referenced layer being present. Check platform information in `ctr images list` and validate an actual container start on a maintenance candidate of each architecture.

[Kubernetes image policies](https://kubernetes.io/docs/concepts/containers/images/) determine whether preloading is sufficient. `Never` requires the local image, `IfNotPresent` uses it when present, and `Always` still requires registry resolution. Avoid unqualified or mutable tags in an offline release process. Explicitly preserve or change pull policy in the reviewed workload configuration.

Also check kubelet credential-verification policy on releases supporting `KubeletEnsureSecretPulledImages`. A local private image can still require credential verification under a stricter policy. Test with the actual Pod service account and image pull secrets; do not treat inventory presence as an authentication bypass.

The [embedded K3s registry mirror](https://docs.k3s.io/installation/registry-mirror) is disabled by default. Peer sharing requires both cluster-level enablement and registry mirroring configuration, plus working node connectivity. Do not assume a healthy image on worker A is automatically available to worker B.

## Repair gaps before moving workloads

Stage the missing architecture-specific archives on each affected node and verify successful import. With conditional imports, an unchanged archive can be skipped after its images were pruned; recover the missing images explicitly and rerun the inventory comparison.

Perform a controlled replacement on a prepared node before draining a larger group. Inspect Pod events, init-container completion, readiness, and the reported image IDs. Keep the original healthy capacity until that check passes. Refresh the coverage inventory after pruning or bundle changes so the next maintenance operation starts with current evidence.
