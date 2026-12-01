# How to Configure DRA Prioritized Alternatives When the Preferred GPU or Device Class Is Unavailable

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, GPU, DRA

Description: Configure ordered DRA device alternatives, distinguish exhausted capacity from a missing DeviceClass, and verify which GPU request Kubernetes allocated.

A training workload might prefer one large GPU but also run on two smaller GPUs. With Dynamic Resource Allocation (DRA), you can express those choices in one request using `firstAvailable`. The scheduler tries the alternatives in their listed order when finding an allocation that satisfies the workload.

There is an important boundary: **all referenced DeviceClass objects must exist**. An existing class with no allocatable matching devices can lead to a fallback. A missing class object blocks scheduling, even when another alternative could supply devices. This distinction matters when deploying the same workload across clusters with different hardware catalogs.

## Check the cluster and classes first

This guide targets Kubernetes 1.36 and the `resource.k8s.io/v1` API. Prioritized lists became stable and enabled by default in 1.36; they were beta and enabled by default in 1.34–1.35. Check the API server and scheduler configuration if an upgraded cluster explicitly disabled `DRAPrioritizedList`. These versions and defaults are recorded in the [1.36 feature definitions](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go).

You need an installed DRA driver that publishes your devices and prepares them for containers. A traditional GPU device plugin alone does not provide the ResourceSlices used by this workflow. Start with:

```bash
kubectl version
kubectl api-resources --api-group=resource.k8s.io
kubectl get deviceclasses
kubectl get resourceslices
```

For this example, assume your administrator provides two classes:

| DeviceClass | Workload's intended use |
| --- | --- |
| `gpu-premium.example.com` | One GPU that can run the preferred configuration |
| `gpu-standard.example.com` | Two GPUs that can run an acceptable alternate configuration |

These are example names, not built-in Kubernetes classes. Substitute real classes and inspect their selectors and driver configuration:

```bash
kubectl get deviceclass gpu-premium.example.com gpu-standard.example.com -o yaml
```

A class name does not establish memory size, interconnect topology, or application compatibility. Confirm those properties against the driver's published inventory. Two smaller GPUs are useful only if your application can distribute its work across them; listing them does not combine their memory into one larger GPU.

## Put alternatives inside a single request

Save the following as `flexible-gpu-claim.yaml`, replacing the class names as needed:

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: flexible-gpu-v1
  namespace: default
spec:
  spec:
    devices:
      requests:
      - name: compute
        firstAvailable:
        - name: premium
          deviceClassName: gpu-premium.example.com
          allocationMode: ExactCount
          count: 1
        - name: standard-pair
          deviceClassName: gpu-standard.example.com
          allocationMode: ExactCount
          count: 2
```

`compute` is one request with two mutually exclusive alternatives. Kubernetes selects one alternative; it does not allocate both. Putting these choices into two separate entries under `requests` would require satisfying both requests instead.

Use `firstAvailable` in place of `exactly` for this request. Each alternative has its own class, count, and optional selectors. If both options belong to the same DeviceClass, you can repeat that class and add different selectors using attributes documented by your driver. Class selectors still apply to each alternative.

Kubernetes 1.36 permits at most eight alternatives, with unique subrequest names. `ExactCount` requires a positive count; `count: 0` is not a way to request CPU-only fallback. These rules are enforced by the [resource API validation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/resource/validation/validation.go). For a manually managed ResourceClaim, put the same `devices` structure under `spec.devices`; the extra `spec` nesting here belongs to the template.

## Connect the template to the container

Save this as `flexible-gpu-pod.yaml`. Replace the image with your own application image, built and tested for both device configurations:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: flexible-gpu-worker
  namespace: default
spec:
  restartPolicy: Never
  resourceClaims:
  - name: accelerator
    resourceClaimTemplateName: flexible-gpu-v1
  containers:
  - name: trainer
    image: registry.example.com/ml/trainer:1.0
    resources:
      claims:
      - name: accelerator
        request: compute
```

The Pod alias `accelerator` connects the container to the generated claim. `request: compute` selects whichever subrequest the scheduler allocates. Do not hard-code `compute/premium` in the container: the top-level request is the reference that covers either choice. Kubernetes documents the Pod-to-claim wiring in [Allocate Devices to Workloads with DRA](https://kubernetes.io/docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra/).

Validate the manifests against your cluster, then create the template before the Pod:

```bash
kubectl apply --dry-run=server -f flexible-gpu-claim.yaml
kubectl apply --dry-run=server -f flexible-gpu-pod.yaml
kubectl apply -f flexible-gpu-claim.yaml
kubectl apply -f flexible-gpu-pod.yaml
```

A successful server dry run checks API admission; it does not demonstrate that suitable devices exist, that allocation succeeds, or that the application works on the fallback hardware.

## Read the alternative that was actually allocated

The generated ResourceClaim name is recorded in the Pod's status. Capture it without assuming that it equals the template name:

```bash
NS=default
POD=flexible-gpu-worker
kubectl get pod "$POD" -n "$NS" -o json > pod.json
jq -r '.status.resourceClaimStatuses[]?
       | select(.name == "accelerator")
       | .resourceClaimName // empty' pod.json
```

If this prints nothing, inspect `kubectl describe pod "$POD" -n "$NS"` for claim creation problems and try again after the controller has created the claim. Otherwise, copy the printed name into `CLAIM`:

```bash
CLAIM=replace-with-generated-claim-name
kubectl get resourceclaim "$CLAIM" -n "$NS" -o json > claim.json
jq '[.status.allocation.devices.results[]?
     | {request, driver, pool, device}]' claim.json
```

For the preferred allocation, expect one result with `request: "compute/premium"`. For the fallback, expect two results with `request: "compute/standard-pair"`. The allocation API records subrequests as `<request>/<subrequest>`; `driver`, `pool`, and `device` identify each allocated device. See the [versioned resource API types](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/resource/v1/types.go).

An empty array means this snapshot has no allocation results. It does not prove that the fallback branch was selected or that there are zero devices in the cluster.

## Understand what preference does—and does not—guarantee

Within an allocation attempt, the list orders acceptable choices. Across eligible nodes, the chosen alternative's rank contributes to the DRA scheduling score. Other scheduling constraints and scores also influence placement, so this is not an absolute guarantee that every Pod receives the cluster's most preferred GPU. Replicas can receive different alternatives, as the [DRA prioritized-list documentation](https://v1-36.docs.kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/#prioritized-list) explains.

This is an allocation-time preference. It does not wait a configurable interval for premium hardware, migrate a running workload when premium hardware becomes free, or retry a different GPU after the application's process crashes. Design application startup to discover its actual devices and choose a compatible execution mode.

## Diagnose a Pod that still cannot run

Inspect the Pod and the generated claim together:

```bash
kubectl describe pod "$POD" -n "$NS"
kubectl describe resourceclaim "$CLAIM" -n "$NS"
kubectl get resourceslices -o yaml
```

Work through the failure according to where it occurs:

| Observation | Next check |
| --- | --- |
| A named DeviceClass does not exist | Install the intended class or deploy a template containing only classes this cluster provides. |
| Both classes exist, but the claim remains unallocated | Check matching inventory, other allocations, selectors, and whether the required device count can be satisfied on an eligible node. |
| Fallback hardware exists only on excluded nodes | Inspect node affinity, node selectors, taints, and the Pod's other resource requirements. |
| The claim is allocated, but the container cannot start | Inspect kubelet and DRA driver preparation errors, then image and application startup errors. |

In Kubernetes 1.36, the scheduler validates every subrequest's DeviceClass before allocation. Even a missing lower-priority class can block use of an otherwise valid preferred class. This behavior is visible in the [scheduler's class validation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/scheduler/framework/plugins/dynamicresources/dynamicresources.go). Deleting a class is therefore not a useful way to test capacity fallback.

ResourceClaim and ResourceClaimTemplate specifications are immutable. To change class names, preference order, or counts, create a replacement template such as `flexible-gpu-v2`, then deliberately replace the workload to use it. Existing allocated claims do not change when a new template is created.

Before rollout, exercise both configurations in a test environment: one with allocatable preferred devices, another where those devices cannot satisfy the claim while sufficient fallback devices remain. Inspect the selected request and run the actual application in both cases. Successful allocation establishes device assignment; only the workload test establishes that the fallback is useful.
