# How to Recover from Stale CSI Attach Limits with Mutable `CSINode` Allocatable Counts

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, CSI, Storage, Troubleshooting

Description: Diagnose stale CSI attachment limits, configure allocatable refreshes, inspect structured ResourceExhausted errors, and verify replacement Pods use refreshed node limits.

---

A Pod can be scheduled successfully and then wait for a volume attachment that the node cannot accommodate. One possible cause is a stale CSI volume limit: the scheduler's recorded maximum no longer matches what the storage driver can support on that node.

Mutable allocatable counts let kubelet refresh that maximum and provide a recovery path for recognized capacity failures. Recovery requires a working driver, a configured refresh period, and a compatible attachment-error reporting path. It does not create additional attachment capacity.

This guide follows Kubernetes 1.36.0. `MutableCSINodeAllocatableCount` is stable and locked on in 1.36; the [pinned feature table](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go) shows beta disabled by default in 1.34 and enabled by default in 1.35. Check both control-plane and node versions when diagnosing an older or mixed-version cluster.

## Separate the limit from free slots and storage bytes

Three objects describe different parts of the problem:

| Object | Relevant field | Meaning |
| --- | --- | --- |
| `CSIDriver` | `spec.nodeAllocatableUpdatePeriodSeconds` | Refresh interval for this driver |
| `CSINode` | `spec.drivers[].allocatable.count` | Maximum unique volumes usable on this node for this driver |
| `VolumeAttachment` | `status.attachError.errorCode` | Structured attachment failure code |

The count is a total limit, not remaining free slots or disk capacity. A volume shared by several Pods on the same node counts once. An absent count means unbounded from this scheduler limit's perspective, provided the driver entry actually exists. These semantics are defined in the [storage API types](https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/storage/v1/types.go).

## Capture the failed placement

Replace the example names and CSI driver with your workload's values. Capture the Pod before a controller removes its failed instance:

```bash
set -euo pipefail
NAMESPACE=apps
POD=payments-7b9d8c6f5-example
DRIVER=example.csi.driver
kubectl get pod -n "$NAMESPACE" "$POD" -o json > pod.json
NODE=$(jq -r '.spec.nodeName // empty' pod.json)
test -n "$NODE"
kubectl get csidriver "$DRIVER" -o json > driver.json
kubectl get csinode "$NODE" -o json > csinode-before.json
kubectl get volumeattachments -o json > attachments.json
```

If `NODE` is empty, the Pod has not been assigned a node; investigate scheduling events before treating this as an attachment failure. Confirm the driver by following the Pod's PVC to its bound PV and reading `spec.csi.driver`.

Inspect the refresh configuration and recorded maximum:

```bash
jq '{driver: .metadata.name,
     updatePeriodSeconds: .spec.nodeAllocatableUpdatePeriodSeconds}' driver.json
jq --arg driver "$DRIVER" '
  [.spec.drivers[]? | select(.name == $driver)] as $matches |
  {node: .metadata.name, registered: ($matches | length > 0),
   count: ($matches[0].allocatable.count // null)}' csinode-before.json
```

Keep zero, absent count, and missing driver registration distinct. A registered driver's count of zero is not the same as an absent count. If `registered` is false, investigate CSI node-plugin registration first.

Now inspect attachment records for that driver and node:

```bash
jq --arg driver "$DRIVER" --arg node "$NODE" '
  [.items[]? |
   select(.spec.attacher == $driver and .spec.nodeName == $node) |
   {attachment: .metadata.name, pv: .spec.source.persistentVolumeName,
    attached: .status.attached, errorCode: .status.attachError.errorCode,
    message: .status.attachError.message}]' attachments.json
```

Match the reported PV to the workload. These records can include other Pods and incomplete or detaching operations, so their raw count is not a reliable measure of remaining slots. Compare driver logs and the provider's actual attachment constraints with the recorded maximum.

## Enable refresh through the driver configuration

The driver must return an accurate, current maximum from CSI `NodeGetInfo`. Kubelet cannot derive the right limit from an error message or compensate for a driver that keeps reporting a stale value.

In 1.36, an unset `nodeAllocatableUpdatePeriodSeconds` disables **both** periodic refresh and refresh on recognized capacity failures. The minimum allowed interval is ten seconds. Sixty seconds is an example polling choice, not a universal recommendation; use the driver's supported configuration and account for its query cost. The [volume-limit documentation](https://v1-36.docs.kubernetes.io/docs/concepts/storage/storage-limits/) describes the periodic `NodeGetInfo` refresh.

For an administrator-managed `CSIDriver`, save this as `allocatable-refresh.patch.json`:

```json
{
  "spec": {
    "nodeAllocatableUpdatePeriodSeconds": 60
  }
}
```

Preview and apply the change:

```bash
kubectl patch csidriver "$DRIVER" --type=merge \
  --patch-file allocatable-refresh.patch.json --dry-run=server -o yaml
kubectl patch csidriver "$DRIVER" --type=merge \
  --patch-file allocatable-refresh.patch.json
```

If Helm, an operator, or a managed add-on owns the object, make the equivalent change in its supported source of truth. Verify the field persists. Directly editing `CSINode.allocatable.count` does not repair the driver's reporting path and can be overwritten by a refresh.

## Understand what triggers recovery

The attachment driver must report gRPC `ResourceExhausted`, and the external-attacher must persist numeric `8` in `VolumeAttachment.status.attachError.errorCode`. For example, external-attacher v4.12.0 enables its corresponding feature by default and [copies the structured gRPC code into status](https://github.com/kubernetes-csi/external-attacher/blob/v4.12.0/pkg/controller/csi_handler.go). Check the deployed sidecar and its configuration; do not assume the Kubernetes version upgrades it automatically.

In the [1.36 CSI implementation](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/volume/csi/csi_plugin.go), `VerifyExhaustedResource` first requires a configured update period. It then recognizes the structured code, attempts a fresh `NodeGetInfo` update, and reports the exhausted-resource condition. Text containing `ResourceExhausted` without numeric `errorCode: 8` does not satisfy that check.

This check runs through the [volume manager's failed attach-and-mount wait](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/kubelet/volumemanager/volume_manager.go); it is not a promise that the Pod fails at the instant the CSI RPC returns. [Kubelet marks](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/kubelet/kubelet.go) the affected Pod `Failed` with reason `VolumeAttachmentLimitExceeded`. A workload controller can create a replacement, which is then scheduled using the available scheduling information. The original bound Pod is not moved to another node.

## Verify both the refresh and the replacement

Read a fresh snapshot after allowing the refresh to run:

```bash
kubectl get csinode "$NODE" -o json > csinode-after.json
jq -s --arg driver "$DRIVER" '
  map({resourceVersion: .metadata.resourceVersion,
       count: ([.spec.drivers[]? | select(.name == $driver) |
                .allocatable.count] | first)})' \
  csinode-before.json csinode-after.json
```

A changed resource version alone does not prove the limit changed. An unchanged count can also be correct if the driver reports the same maximum. Check the actual value and driver/kubelet logs. In 1.36, a refresh error is logged but the exhausted-resource check can still return true, so a failed Pod is not proof that `CSINode` was successfully updated.

For a controller-managed workload, use its actual label selector to inspect old and replacement instances:

```bash
kubectl get pods -n "$NAMESPACE" -l app=payments -o json > workload-pods.json
jq '[.items[]? | {pod: .metadata.name, uid: .metadata.uid,
     owners: .metadata.ownerReferences, node: .spec.nodeName,
     phase: .status.phase, reason: .status.reason}]' workload-pods.json
```

Verify a replacement UID, a successful attachment, and application readiness. A standalone Pod has no controller to replace it; Job retry limits and other controller policies also affect recovery. If no compatible node has capacity, the replacement can legitimately remain Pending. Repair the reporting path and address the real capacity or placement constraint before treating repeated retries as progress.

The exact snapshot queries and merge patch were tested locally. An isolated copy of the pinned structured-error predicate was exercised with Kubernetes v0.36.0 API types. No live CSI RPC, API-server mutation, kubelet refresh, attachment, or replacement scheduling was executed.
