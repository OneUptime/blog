# How to Stage K3s System Images Before an Offline system-upgrade-controller Rollout

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, Air-Gapped, Upgrade, System Upgrade Controller

Description: Stage target-release system images and upgrade-job dependencies on every K3s node before allowing an offline system-upgrade-controller rollout to begin.

An offline upgrade can replace the K3s binary successfully and still leave CoreDNS, storage provisioning, or other packaged workloads unable to start. The `k3s-upgrade` image carries the upgrade machinery and binary; it does not replace the target release's system image archive. Prepare both before submitting a Plan.

This workflow assumes a self-managed Linux K3s cluster using embedded containerd. For Rancher-managed version upgrades, use the managing system's workflow instead. The [automated upgrade documentation](https://docs.k3s.io/upgrades/automated) explains that distinction and requires servers to upgrade before agents.

## Separate the three image inventories

Maintain an artifact list with exact versions, digests, platforms, and destinations:

| Inventory | Examples | Where it must be available |
|---|---|---|
| Upgrade orchestration | system-upgrade-controller image | Every node eligible to host the controller |
| Upgrade Jobs | k3s-upgrade prepare/upgrade image, kubectl helper image | Every node targeted by the Plans |
| Post-upgrade runtime | Target K3s air-gap bundle, overridden add-ons, application images | Every eligible node for those components |

Do not infer the kubectl helper tag from the K3s version. Inspect the pinned controller release's manifest, configuration, and generated Job behavior. The [controller Job source](https://github.com/rancher/system-upgrade-controller/blob/master/pkg/upgrade/job/job.go) uses a separately configured kubectl image for cordon/drain operations. Custom prepare containers introduce additional dependencies.

Upstream [issue 12022](https://github.com/k3s-io/k3s/issues/12022) describes the missing-system-image failure and confirms that operators must separately provide the images required after upgrade. A private registry preloaded with all artifacts is one option; copying archives to every node is another.

## Acquire the exact target bundle

On a connected staging machine, choose a supported upgrade target consistent with Kubernetes version skew. The following version is an illustrative pinned artifact, not a recommendation to downgrade or skip intermediate minors:

```bash
set -euo pipefail
K3S_VERSION='v1.35.1+k3s1'
ARCH=amd64
mkdir -p "bundle-$ARCH"
cd "bundle-$ARCH"
curl -fL -O "https://github.com/k3s-io/k3s/releases/download/${K3S_VERSION}/k3s-airgap-images-${ARCH}.tar.zst"
curl -fL -O "https://github.com/k3s-io/k3s/releases/download/${K3S_VERSION}/sha256sum-${ARCH}.txt"
sha256sum --check "sha256sum-${ARCH}.txt" --ignore-missing
```

Run this Linux checksum example for each required architecture using the actual asset names published by the release. Verify the checksum check names the archive you intended to transfer. Record the archive hash in your transfer inventory and verify it again inside the isolated environment.

The [air-gap installation guide](https://docs.k3s.io/installation/airgap) requires the archive to match both K3s version and architecture. Also transfer the pinned controller manifests, CRD, upgrade images, and any OS packages required by your platform. Save complete image archives or mirror complete platform manifests and layers, rather than relying on a tag list alone.

## Stage before the Plan becomes actionable

Do not apply an upgrade Plan while distributing images: the controller can begin as soon as it resolves the version. On each node, transfer the complete archive to a staging directory outside the watched images directory, verify it, then publish it under a unique final filename:

```bash
set -euo pipefail
images_dir=/var/lib/rancher/k3s/agent/images
archive=k3s-airgap-images-amd64-v1.35.1+k3s1.tar.zst
sudo mkdir -p "$images_dir"
sudo install -m 0644 /var/tmp/verified-k3s-images.tar.zst "$images_dir/.pending"
sudo mv "$images_dir/.pending" "$images_dir/$archive"
sudo k3s ctr --namespace k8s.io images list
sudo k3s crictl images
```

This example assumes the staged file is already verified for an amd64 node and the chosen version. Use one staging operation per node at a time. The temporary filename is not an image archive suffix, and the rename publishes the completed file.

On supported releases K3s imports archives while running; older installations may require a planned restart. Check the [import mechanism](https://docs.k3s.io/add-ons/import-images) for your installed release, and inspect the service journal for completed imports. Use `k3s-agent` rather than `k3s` when inspecting worker service logs. A file's presence is not proof of successful import.

Conditional import caches need attention when reusing an unchanged archive after pruning. Use a verified reimport or a stopped-service cache reset rather than assuming the existing `.cache.json` proves coverage.

## Verify the orchestration path too

Inspect the selected controller deployment and configuration before applying the Plans:

```bash
kubectl -n system-upgrade get deployment system-upgrade-controller -o yaml
kubectl -n system-upgrade get configmap system-upgrade-controller-config -o yaml
kubectl get nodes -L kubernetes.io/arch,node-role.kubernetes.io/control-plane
```

Use the actual ConfigMap name if your manifest differs. Check controller and Job pull policies: an `Always` policy still requires registry access, even when layers are local. Verify every selected node has the exact prepare, upgrade, and helper references, with its platform content. In a mixed-architecture cluster, repeat this check separately for each architecture.

Once coverage is complete, release the server Plan with concurrency one. Confirm server versions, node readiness, CoreDNS, and other system workloads before allowing the agent rollout. Keep the agent prepare dependency on the server Plan as an additional ordering guard.

Inspect generated Jobs and their Pod events during the first rollout. A Job's successful binary replacement is only one milestone: the practical completion criterion is that the restarted node and its required system components operate using the staged release without an internet dependency.
