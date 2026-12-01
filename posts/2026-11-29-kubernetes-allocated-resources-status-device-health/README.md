# How to Diagnose Unhealthy GPUs and DRA Devices from `allocatedResourcesStatus` in Pod Status

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, GPU, DRA, Troubleshooting

Description: Inspect per-container device health in Kubernetes Pod status, resolve DRA claim aliases, and distinguish unhealthy hardware reports from missing or stale health information.

A GPU workload can be running while its allocated device reports a fault. Conversely, a crashing application can have a healthy device. `allocatedResourcesStatus` connects a container to the health reports for its assigned resources, giving you a concrete device identifier to investigate alongside application and driver logs.

This guide uses Kubernetes 1.36 behavior. `ResourceHealthStatus` is beta and enabled by default in 1.36, after being alpha and disabled by default from 1.31. The separate `ResourceHealthStatusMessage` gate is also beta and enabled by default in 1.36. Verify the actual control-plane and kubelet versions and configuration when diagnosing an upgraded or mixed-version cluster. See the [pinned feature definitions](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go).

## Capture the Pod and inspect every reported device

Replace the namespace and Pod name, then save a snapshot before restarting or replacing anything:

```bash
NS=ml
POD=trainer-0
kubectl get pod "$POD" -n "$NS" -o json > pod.json
```

Use `jq` to inspect all regular container statuses and all devices within each resource group:

```bash
jq '[
  .status.containerStatuses[]? as $container
  | $container.allocatedResourcesStatus[]? as $allocation
  | $allocation.resources[]?
  | {
      container: $container.name,
      resource: $allocation.name,
      resourceID: .resourceID,
      health: (.health // "NotReported"),
      message: (.message // null)
    }
]' pod.json
```

This preserves the resource name and ID exactly as reported. It does not assume the first container or first GPU is the failing one. `NotReported` is this query's display label for an absent health field, not a Kubernetes health enum. An empty result means this snapshot has no matching device-health records; it does not mean all devices are healthy. Optional iteration and fallback handling follow the [jq manual](https://jqlang.org/manual/v1.7/).

Interpret the actual health values conservatively:

| Health | Useful interpretation |
| --- | --- |
| `Healthy` | The reporting component considers the device healthy; application correctness is a separate question. |
| `Unhealthy` | A device fault was reported. This does not distinguish temporary from permanent failure or prove the application's root cause. |
| `Unknown` | Current health cannot be determined; investigate the reporting path as well as the device. |

The [Pod API types](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/core/v1/types.go) define these states. A missing optional message is not evidence of recovery. In 1.36, DRA messages require both the message feature and a message supplied by the driver.

## Identify which allocation path produced the record

For a traditional device plugin, a resource group can be named `nvidia.com/gpu`, with `resourceID` holding the plugin's device ID. Keep the node identity with that ID when consulting plugin logs or hardware metrics. When a plugin reports an unhealthy device, the kubelet reduces its allocatable count for new scheduling; existing Pods remain assigned to their devices. The [device-plugin documentation](https://v1-36.docs.kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/#device-plugin-and-unhealthy-devices) explains this distinction.

For DRA, an illustrative allocation entry might look like this:

```json
{
  "name": "claim:accelerator/compute",
  "resources": [
    {
      "resourceID": "gpu.example.com/gpu=device-0",
      "health": "Unhealthy",
      "message": "Device health check reported an error"
    }
  ]
}
```

Here, `accelerator` is the Pod/container claim alias, not necessarily a ResourceClaim object's name. In the 1.36.0 kubelet implementation, the name is `claim:<alias>` when the container's claim reference has no request, and `claim:<alias>/<request>` when it specifies one. The same implementation uses the first CDI device ID when available, otherwise falling back to `driver/pool/device`. Treat `resourceID` as an opaque identifier; do not split every ID into three slash-separated parts. These details are visible in the [DRA manager implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/cm/dra/manager.go).

## Resolve the alias to a ResourceClaim

For explicit claims and templates listed on this Pod, display the binding and any generated claim name:

```bash
jq '. as $pod | [
  ($pod.spec.resourceClaims // [])[]
  | . as $binding
  | {
      alias: .name,
      claim: (
        .resourceClaimName //
        ([$pod.status.resourceClaimStatuses[]?
          | select(.name == $binding.name)
          | .resourceClaimName][0]) // null
      ),
      template: (.resourceClaimTemplateName // null)
    }
]' pod.json
```

Match `accelerator` to the `alias` column, then use its `claim` value. A template name is not the generated ResourceClaim name. If `claim` is null, inspect claim creation and Pod events before attempting a lookup.

For example, if the resolved name is `training-gpu-xyz`:

```bash
CLAIM=training-gpu-xyz
kubectl get resourceclaim "$CLAIM" -n "$NS" -o json > claim.json
```

Inspect the allocated devices:

```bash
jq '[.status.allocation.devices.results[]?
     | {request, driver, pool, device}]' claim.json
```

Use these allocation tuples with the driver inventory and logs to identify the hardware behind the reported ID, particularly when the health record uses a CDI name. Allocation metadata identifies what was assigned; it is not itself a fresh health report. Driver-specific `ResourceClaim.status.devices` information is also separate from the Pod's health entries. The [ResourceClaim API types](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/resource/v1/types.go) describe the allocation structure.

## Investigate absent or stale reports before taking action

DRA health reporting requires a driver that implements the `DRAResourceHealth` gRPC service. Merely installing a driver that allocates devices is insufficient. If updates stop, Kubernetes can report `Unknown`: the default DRA health timeout is 30 seconds, but drivers can specify a different timeout per device. Health status stops updating after the Pod terminates, so a failed Pod's last snapshot cannot establish that a device has since recovered. These limits are documented under [DRA device health monitoring](https://v1-36.docs.kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/#device-health-monitoring).

Capture the node, Pod events, and application logs; select the container named in the health result:

```bash
kubectl get pod "$POD" -n "$NS" -o wide
kubectl describe pod "$POD" -n "$NS"
kubectl logs "$POD" -n "$NS" -c trainer --timestamps
```

Correlate those timestamps with the device plugin or DRA driver's logs, kubelet logs, and hardware telemetry. For `Unknown` or missing entries, check feature availability, driver health-service support, registration, and report delivery. For `Unhealthy`, establish the device fault and application impact before choosing checkpoint/retry, workload replacement, or node maintenance through your existing recovery procedure. A restart alone does not establish that the underlying device is healthy.

The exact queries were exercised locally with synthetic Pod and ResourceClaim snapshots covering multiple containers and devices, missing fields, all three health states, and direct versus template-generated claim bindings. Fixtures were decoded with Kubernetes 1.36.0 API types. No live GPU, DRA service, kubelet health stream, or cluster recovery action was exercised; the commands above provide the read-only checks to complete against your environment.
