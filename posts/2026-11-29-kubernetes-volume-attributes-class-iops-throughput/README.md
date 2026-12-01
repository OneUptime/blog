# How to Change PVC IOPS or Throughput In Place with `VolumeAttributesClass`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Storage, AWS, EBS, Performance

Description: Change an existing EBS-backed PVC's IOPS and throughput with VolumeAttributesClass, then verify both Kubernetes reconciliation and cloud-side progress.

A database can outgrow its volume's IOPS budget while still having plenty of free space. With a CSI driver that supports volume modification, you can point the existing PersistentVolumeClaim at a `VolumeAttributesClass` describing the desired performance. The controller asks the driver to modify the backing volume without replacing the claim or copying its data.

This guide targets Kubernetes 1.36 and the standard AWS EBS CSI driver, using parameter names checked against driver v1.68.0. The example keeps an existing **gp3** volume as gp3 and requests 6,000 IOPS and 250 MiB/s. Verify that those settings fit your volume, instance, service limits, and budget before applying them.

## Check the API and driver prerequisites

`VolumeAttributesClass` uses `storage.k8s.io/v1` and is stable from Kubernetes 1.34. In the [1.36 feature table](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go), the feature gate is locked on. CSI support remains a separate requirement: the driver must implement `ControllerModifyVolume`, and the installation needs a compatible external-resizer sidecar configured to reconcile these requests.

Check API discovery:

```bash
kubectl api-resources --api-group=storage.k8s.io
kubectl explain volumeattributesclass --api-version=storage.k8s.io/v1
```

Use your installed driver's supported deployment configuration, including its sidecars and AWS permissions. The [EBS driver's modification guide](https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/v1.68.0/docs/modify-volume.md) documents its supported mechanism. A successful Kubernetes patch does not prove that the driver can perform the cloud operation.

The example below is for `ebs.csi.aws.com`. [EKS Auto Mode uses a different driver name](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html), and other CSI drivers have their own parameter vocabulary. Do not copy these parameters into an unrelated driver's class.

## Identify and record the existing volume

Assume the existing claim is `data-postgres-0` in `default`. Replace that name and namespace with your workload's values. Confirm that it is already `Bound`, then save its current configuration and backing PV:

```bash
kubectl get pvc data-postgres-0 -n default -o wide
kubectl get pvc data-postgres-0 -n default -o json > pvc-before.json
pv_name=$(jq -r '.spec.volumeName' pvc-before.json)
kubectl get pv "$pv_name" -o json > pv-before.json
jq '{pv: .metadata.name,
     driver: .spec.csi.driver,
     volumeID: .spec.csi.volumeHandle,
     storageClass: .spec.storageClassName}' pv-before.json
```

Require `driver: ebs.csi.aws.com` for this example. Record the PVC's existing `spec.volumeAttributesClassName`, if any, along with its UID, PV name, and capacity. The PV's `volumeHandle` identifies the EBS volume; use the matching AWS account and region when inspecting it:

```bash
volume_id=$(jq -r '.spec.csi.volumeHandle' pv-before.json)
aws ec2 describe-volumes --volume-ids "$volume_id" --output json |
  jq '.Volumes[] | {VolumeId, VolumeType, Size, Iops, Throughput}'
```

Check that the provider reports `gp3`, and record the original IOPS and throughput for rollback planning. Changing a StorageClass's parameters does not send a performance update to this existing volume. Increasing the PVC's storage request is also a different operation; this procedure leaves the requested capacity unchanged.

## Define the desired performance as a new class

Save this as `gp3-6000-250.yaml`:

```yaml
apiVersion: storage.k8s.io/v1
kind: VolumeAttributesClass
metadata:
  name: gp3-6000-250
driverName: ebs.csi.aws.com
parameters:
  type: "gp3"
  iops: "6000"
  throughput: "250"
```

The EBS modification parser accepts `type`, `iops`, and `throughput`; the latter two are integer strings. For gp3, throughput is expressed in MiB/s, so use `"250"`, not a Kubernetes quantity such as `"250Mi"`. These are driver parameters, not portable Kubernetes resource names. See the [pinned modification parser](https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/v1.68.0/pkg/driver/controller_modify_volume.go) and [EBS parameter units](https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/v1.68.0/docs/parameters.md).

A VolumeAttributesClass is cluster-scoped. Its `driverName` and parameters are immutable, so create another named class for another performance profile rather than editing this one. Classes can be shared by multiple claims; changing which class one PVC references does not retarget the other PVCs.

```bash
kubectl apply --dry-run=server -f gp3-6000-250.yaml
kubectl apply -f gp3-6000-250.yaml
```

Keep the relevant performance parameters explicit. Omitting a parameter is not a portable instruction to retain its old value; behavior depends on the driver and storage service.

## Update only the PVC's class reference

Preview the patch, then submit it:

```bash
kubectl patch pvc data-postgres-0 -n default --type=merge \
  --patch '{"spec":{"volumeAttributesClassName":"gp3-6000-250"}}' \
  --dry-run=server -o yaml

kubectl patch pvc data-postgres-0 -n default --type=merge \
  --patch '{"spec":{"volumeAttributesClassName":"gp3-6000-250"}}'
```

The PVC field is mutable even though the referenced class's parameters are not. The [PVC API](https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/core/v1/types.go) describes this as the desired class. The patch does not request a new volume size, filesystem expansion, or a replacement Pod.

Plan and observe the change as a storage operation. In-place modification avoids a data migration, but it does not promise instant convergence or unchanged application latency throughout the provider's transition.

## Distinguish requested, applied, and still running

Inspect the claim's desired and current class together:

```bash
kubectl get pvc data-postgres-0 -n default -o json |
  jq '{requested: .spec.volumeAttributesClassName,
       applied: .status.currentVolumeAttributesClassName,
       modification: .status.modifyVolumeStatus,
       conditions: .status.conditions}'
```

The modification status can report:

| State | What to investigate |
| --- | --- |
| `Pending` | An unmet prerequisite, such as a missing class |
| `InProgress` | The controller is working on the modification |
| `Infeasible` | The CSI driver rejected the request as invalid; select a valid class |

These meanings come from the [Kubernetes status definitions](https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/core/v1/types.go). Also inspect PVC events and the CSI controller's external-resizer and driver logs. Permission errors, unsupported operations, or provider limits will not be resolved merely by repeating the same patch.

For this target, one check that the PVC has reached the requested class is:

```bash
kubectl get pvc data-postgres-0 -n default -o json |
  jq -e '.spec.volumeAttributesClassName == "gp3-6000-250"
    and .status.currentVolumeAttributesClassName == "gp3-6000-250"
    and .status.modifyVolumeStatus == null'
```

An absent modification status alone is insufficient: it can also mean no modification is being attempted. Inspect the fields together. A `Bound` PVC or a displayed requested class is not, by itself, proof that the new performance has been delivered.

## Verify the provider and the workload

Using the same `volume_id` captured earlier, inspect EBS progress:

```bash
aws ec2 describe-volumes-modifications --volume-ids "$volume_id" --output json |
  jq '.VolumesModifications[] |
    {VolumeId, ModificationState, Progress, TargetIops, TargetThroughput}'
aws ec2 describe-volumes --volume-ids "$volume_id" --output json |
  jq '.Volumes[] | {VolumeId, VolumeType, Size, Iops, Throughput}'
```

EBS distinguishes `modifying`, `optimizing`, and `completed`. During optimization, performance can still be transitioning. The [AWS monitoring documentation](https://docs.aws.amazon.com/ebs/latest/userguide/monitoring-volume-modifications.html) explains those states. An empty modification list is not proof of a successful request; correlate it with PVC events, current volume properties, and the correct account and region.

Verify that the PVC UID, PV name, volume ID, and capacity still match your baseline. Then compare application latency, queue depth, observed IOPS, and throughput against the pre-change workload. A higher provisioned limit cannot remove an instance bandwidth bottleneck or make a workload generate more I/O than it needs.

## Recover by requesting a known valid profile

If a request is infeasible, create a corrected class or select an existing valid one. For a performance rollback after a successful change, request a class that explicitly describes the previously recorded settings. If the claim already used a previous class, retain that class so it can be selected again when appropriate.

Clearing the class reference is not an instruction to restore the original cloud performance. Kubernetes 1.36 has cancellation handling for an infeasible request, including restoring a previous unset value in that case; cancellation and undoing an already-applied cloud change are different operations.

Respect [provider modification limits](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modify-volume.html) and wait for ongoing operations rather than rapidly switching targets. Keep the PVC and PV intact while diagnosing the modification, and verify both controller status and provider state after each deliberate change.
