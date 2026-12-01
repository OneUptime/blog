# How to Pin Offline K3s Upgrade Plans Without Depending on an Internet Release Channel

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, Air-Gapped, Upgrade, System Upgrade Controller

Description: Pin K3s upgrade Plans to a specific version, verify generated image tags, and enforce server-before-agent ordering without an external release channel.

An offline upgrade Plan should describe a release you already possess. A `channel` URL asks the controller to resolve a release remotely; that dependency is unnecessary when your approved bundle already identifies the target. Set `spec.version`, omit `spec.channel`, and stage every required image before making the Plan active.

These examples assume a self-managed Linux K3s cluster, a pinned system-upgrade-controller already installed in `system-upgrade`, and standard server role labels. Rancher-managed upgrades should follow Rancher's version-management workflow. Replace the example target with a supported next release for your cluster; it is not a recommendation to install this historical version.

## Distinguish the version from the image tag

The [Plan API](https://github.com/rancher/system-upgrade-controller/blob/master/pkg/apis/upgrade.cattle.io/v1/types.go) gives `version` precedence over channel resolution. Omitting the channel also makes the intent clear to future operators. When changing an existing Plan, remove its stored channel field explicitly and inspect the resulting object; do not assume an omitted field in an unrelated manifest removes existing configuration.

For K3s, the release version and container tag have different spelling:

| Purpose | Example |
|---|---|
| Plan `spec.version` | `v1.35.1+k3s1` |
| Release archive version | `v1.35.1+k3s1` |
| Resolved upgrade image tag | `v1.35.1-k3s1` |
| Full preloaded image reference | `docker.io/rancher/k3s-upgrade:v1.35.1-k3s1` |

The controller [normalizes `+` to `-`](https://github.com/rancher/system-upgrade-controller/blob/master/pkg/upgrade/plan/plan.go). Its [container construction](https://github.com/rancher/system-upgrade-controller/blob/master/pkg/upgrade/container/container.go) appends the resolved tag only when the image has no explicit tag or digest. An explicitly tagged old image will not become the new binary merely because you changed `spec.version`.

The examples use an untagged image repository so version resolution supplies the tag. If using an internal registry, substitute that repository consistently in both prepare and upgrade containers, and stage the corresponding tag for every target architecture.

## Create the server Plan

Save this as `offline-servers.yaml` after selecting the approved target:

```yaml
apiVersion: upgrade.cattle.io/v1
kind: Plan
metadata:
  name: offline-servers
  namespace: system-upgrade
spec:
  version: v1.35.1+k3s1
  concurrency: 1
  serviceAccountName: system-upgrade
  nodeSelector:
    matchExpressions:
      - key: node-role.kubernetes.io/control-plane
        operator: In
        values: ["true"]
  drain:
    ignoreDaemonSets: true
    deleteEmptydirData: false
  upgrade:
    image: rancher/k3s-upgrade
```

The drain settings intentionally do not authorize deletion of `emptyDir` data or force eviction of unmanaged Pods. A blocked drain needs workload-specific review. Drain also cordons the node. Add only the tolerations required by your nodes' actual taints.

Verify the selector includes every server that must upgrade. Dedicated server roles or custom labels may require a different selector and ordering procedure. The examples assume all servers carry the standard control-plane label; an agent selector must not accidentally include an unlabeled server.

## Define the agent dependency

Save this as `offline-agents.yaml`:

```yaml
apiVersion: upgrade.cattle.io/v1
kind: Plan
metadata:
  name: offline-agents
  namespace: system-upgrade
spec:
  version: v1.35.1+k3s1
  concurrency: 1
  serviceAccountName: system-upgrade
  nodeSelector:
    matchExpressions:
      - key: node-role.kubernetes.io/control-plane
        operator: DoesNotExist
  prepare:
    image: rancher/k3s-upgrade
    args: [prepare, offline-servers]
  drain:
    ignoreDaemonSets: true
    deleteEmptydirData: false
  upgrade:
    image: rancher/k3s-upgrade
```

The dependency is implemented by the [k3s-upgrade prepare script](https://github.com/rancher/k3s-upgrade/blob/master/scripts/upgrade.sh), not a generic controller dependency graph. It checks the referenced server Plan and control-plane versions. The Plan name, namespace, target version, and prepare image must agree.

Before applying either file, stage the controller image, upgrade/prepare image, controller-configured kubectl helper image, and target K3s system archive. Include application and add-on images needed after draining. Verify every selected node and CPU architecture; one cached copy on another node is insufficient without a working, explicitly configured mirror.

## Release and inspect the rollout

The [K3s upgrade guide](https://docs.k3s.io/upgrades/automated) requires servers before agents and warns that the controller does not enforce Kubernetes version-skew safety. Check the upgrade path and backups before making a Plan actionable.

```bash
kubectl apply --dry-run=server -f offline-servers.yaml
kubectl apply --dry-run=server -f offline-agents.yaml
kubectl apply -f offline-servers.yaml
kubectl -n system-upgrade get plans,jobs,pods
kubectl -n system-upgrade wait --for=condition=Complete plan/offline-servers --timeout=30m
kubectl get nodes -o wide
```

The dry runs contact your local Kubernetes API and validate the installed CRD; they do not test image availability. After server completion, verify node versions, system workloads, and workload health, then apply the agent Plan:

```bash
kubectl apply -f offline-agents.yaml
kubectl -n system-upgrade get plans,jobs,pods
```

Inspect a generated Job's Pod template for both init-container and main-container image references and pull policies. If an image uses `Always`, ensure an internal registry can resolve it. Controller environment settings, including its kubectl helper image and Job pull policy, are separate from Plan version pinning.

When a Job stalls, separate failed version resolution, image pull failures, blocked drains, and prepare waits. A pinned version removes release-channel discovery; successful offline operation still depends on matching artifacts, usable credentials where required, and healthy cluster APIs.
