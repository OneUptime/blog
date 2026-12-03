# Retry a Failed PVC Expansion with a Smaller Valid Request

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Kubernetes Storage, PersistentVolumeClaim, Troubleshooting

Description: Recover from an oversized PVC expansion request by checking resize state, selecting a valid smaller target, and verifying backend and filesystem completion.

You intended to grow a database volume from `100Gi` to `200Gi`, but requested `1Ti`. The storage system rejected the expansion, and Kubernetes keeps trying. You can correct the request without deleting the claim, provided the larger expansion has not already happened.

Recovery from volume expansion failure became generally available in Kubernetes 1.34. This guide assumes Kubernetes 1.34 or later, a Bound PVC, and a CSI installation that supports the recovery behavior. On older clusters, check the version-specific `RecoverVolumeExpansionFailure` requirements. See the [Kubernetes recovery announcement](https://kubernetes.io/blog/2025/09/19/kubernetes-v1-34-recover-expansion-failure/).

The operation changes an unsuccessful **target size**. It does not shrink an existing volume.

## Establish which expansion step failed

For a typical CSI volume that needs both controller and node expansion, the process looks like this:

```mermaid
flowchart LR
    A[PVC requests more storage] --> B[Controller expands backing volume]
    B -->|Success| C[Node completes expansion if required]
    C --> D[PVC reports expanded capacity]
    B -->|Failure before expansion succeeds| E[Consider a smaller valid target]
    C -->|Failure| F[Investigate node or filesystem expansion]
```

CSI drivers can implement controller expansion, node expansion, or both. Node expansion commonly grows the filesystem, and online expansion depends on driver capabilities. The [CSI volume expansion documentation](https://kubernetes-csi.github.io/docs/volume-expansion.html) describes these separate steps.

Start by selecting the existing claim. Replace these example names:

```bash
storage_namespace=database
storage_claim=data-postgres-0

kubectl version
kubectl get pvc "$storage_claim" -n "$storage_namespace" -o yaml
kubectl describe pvc "$storage_claim" -n "$storage_namespace"

storage_pv=$(kubectl get pvc "$storage_claim" -n "$storage_namespace" \
  -o jsonpath='{.spec.volumeName}')
storage_class=$(kubectl get pvc "$storage_claim" -n "$storage_namespace" \
  -o jsonpath='{.spec.storageClassName}')

kubectl get pv "$storage_pv" -o yaml
kubectl get storageclass "$storage_class" -o yaml
```

The StorageClass must permit expansion through `allowVolumeExpansion: true`. That setting does not add capabilities to a driver that lacks expansion support. Check the class's provisioner and the driver's documentation before changing anything. See [StorageClass expansion settings](https://kubernetes.io/docs/concepts/storage/storage-classes/#allow-volume-expansion).

Also verify the deployed CSI external-resizer version and configuration against its release documentation. Updating the Kubernetes API server alone does not update CSI sidecars. The [external-resizer documentation](https://github.com/kubernetes-csi/external-resizer) tracks recovery support separately.

## Read requested, allocated, and completed capacity separately

These values answer different questions:

| Field | What it tells you |
| --- | --- |
| PVC `spec.resources.requests.storage` | The desired minimum capacity |
| PVC `status.capacity.storage` | Capacity currently reported for the claim |
| PVC `status.allocatedResources.storage` | Capacity tracked by resize and quota accounting; it can exceed completed capacity |
| PVC `status.allocatedResourceStatuses.storage` | The resize operation's current stage |
| PV `spec.capacity.storage` | Capacity recorded on the backing Kubernetes volume object |

The [PVC API reference](https://kubernetes.io/docs/reference/kubernetes-api/core/persistent-volume-claim-v1/) defines the status fields. In particular, `allocatedResources` is not proof that storage was successfully provisioned.

For the example in this article, confirm all of the following:

- The requested size is `1Ti`, but PVC capacity is still `100Gi`.
- The controller has reported `ControllerResizeInfeasible` in `status.allocatedResourceStatuses.storage`.
- The PV and storage provider still report `100Gi`; the backend is not completing the larger expansion.
- The provider can satisfy a new `200Gi` request.

Use PVC events and CSI controller/resizer logs to identify the actual cause. A smaller target can address a capacity constraint. It will not fix broken credentials, missing permissions, or a driver outage.

If the PV reports a larger size while the PVC still reports the old size, investigate the driver and node expansion before using this controller-failure workflow. For a node-only expansion driver, the controller step can be a no-op that updates the PV before the storage actually grows. If the provider confirms that the backend has already grown, lowering the request cannot undo that growth. The [recovery design](https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/1790-recover-resize-failure/README.md) documents the separate controller-and-node and node-only recovery paths.

## Choose a target that is still an expansion

The new request must remain greater than the claim's current `status.capacity`, while being smaller than the failed request. It must also be a size the storage provider can deliver. Kubernetes documents this distinction in [recovery from expansion failure](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#recovering-from-failure-when-expanding-volumes).

For the confirmed `100Gi` volume and failed `1Ti` target:

| Proposed target | Interpretation |
| --- | --- |
| `50Gi` | Would require shrinking; invalid for this recovery |
| `100Gi` | Does not satisfy the documented requirement to stay above current capacity |
| `200Gi` | A smaller expansion target, subject to provider support |
| `1Ti` | Keeps the original failing target |

```mermaid
flowchart LR
    A["Completed: 100 GiB"] -->|Grow| B["Corrected target: 200 GiB"]
    C["Failed request: 1024 GiB"] -->|Correct the target| B
```

This comparison assumes the backend has not grown beyond `100Gi`. Always recheck the actual state before applying the example.

## Patch the request with explicit preconditions

Save the following as `retry-size.json`. Its tests deliberately match only the scenario above:

```json
[
  {
    "op": "test",
    "path": "/spec/resources/requests/storage",
    "value": "1Ti"
  },
  {
    "op": "test",
    "path": "/status/capacity/storage",
    "value": "100Gi"
  },
  {
    "op": "test",
    "path": "/status/allocatedResourceStatuses/storage",
    "value": "ControllerResizeInfeasible"
  },
  {
    "op": "replace",
    "path": "/spec/resources/requests/storage",
    "value": "200Gi"
  }
]
```

The patch changes only the desired request. The status fields are tested, not overwritten. JSON Patch compares the stored values exactly, so use the quantities actually returned by the API. If a test fails, read the claim again and investigate; do not simply remove the test.

First run server validation:

```bash
kubectl patch pvc "$storage_claim" -n "$storage_namespace" \
  --type=json --patch-file=retry-size.json --dry-run=server -o yaml
```

Then submit the same patch:

```bash
kubectl patch pvc "$storage_claim" -n "$storage_namespace" \
  --type=json --patch-file=retry-size.json
```

[`kubectl patch`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/) supports both JSON Patch and server dry runs. A successful dry run validates the API change; it does not contact the storage system to prove that expansion will succeed. These tests also cannot cancel an operation already running in the provider.

Update the workload's source configuration or operator setting that owns this request so reconciliation does not restore the accidental target.

## Verify completion at every layer

Watch the claim and inspect its events again:

```bash
kubectl get pvc "$storage_claim" -n "$storage_namespace" --watch \
  -o custom-columns='NAME:.metadata.name,REQUEST:.spec.resources.requests.storage,CAPACITY:.status.capacity.storage,ALLOCATED:.status.allocatedResources.storage,RESIZE:.status.allocatedResourceStatuses.storage'
```

For a two-stage expansion, progress can pass through `ControllerResizeInProgress`, `NodeResizePending`, and `NodeResizeInProgress`. `ControllerResizeInfeasible` and `NodeResizeInfeasible` indicate terminal infeasible failures at different stages (older PVC API reference prose still mentions the pre-v1.31 names `ControllerResizeFailed` and `NodeResizeFailed`, while Kubernetes 1.34+ reports the `*Infeasible` status values alongside `ControllerResizeError` or `NodeResizeError` conditions); transient or non-infeasible errors do not necessarily set an infeasible status. An empty resize status alone is insufficient evidence of success. Compare capacity, conditions, and events using the [PVC status definitions](https://kubernetes.io/docs/reference/kubernetes-api/core/persistent-volume-claim-v1/).

For a filesystem volume, check the mounted filesystem from the application container. Replace the example names and mount path:

```bash
storage_pod=postgres-0
storage_container=postgres
storage_mount=/var/lib/postgresql/data

kubectl exec -n "$storage_namespace" "$storage_pod" \
  -c "$storage_container" -- df -h "$storage_mount"
```

Provider rounding and filesystem overhead mean these numbers need not display exactly `200Gi`. Verify that the backend and claim meet the requested capacity and the application can use the additional space. A raw block volume needs device/application checks instead of `df`.

If filesystem expansion is pending, follow the driver's online expansion or remount procedure. Do not assume every such state requires deleting a Pod. Do not edit PV capacity to make the objects appear consistent: Kubernetes explicitly warns that this can prevent automatic resize. See [filesystem expansion and PV capacity cautions](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#expanding-persistent-volumes-claims).

Finally, inspect namespace quota. Quota accounting uses the larger of the requested and allocated amounts, so lowering the request does not immediately guarantee released quota. Let the controllers reconcile it; do not patch resize status or allocated resources manually. These rules are defined in the [PVC API](https://kubernetes.io/docs/reference/kubernetes-api/core/persistent-volume-claim-v1/).

Keep the original PVC and PV in place throughout this recovery. The useful end state is a corrected request, completed expansion, and an application that sees its new capacity.
