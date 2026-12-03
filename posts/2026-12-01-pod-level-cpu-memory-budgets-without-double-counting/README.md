# Set Pod CPU and Memory Budgets Without Double-Counting

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Resource Management, Kubernetes Scheduling, Observability

Description: Set pod-level CPU and memory budgets, understand container request precedence, and check scheduling and dashboards without counting the same resources twice.

A Pod runs an application and a helper container. You want to reserve enough resources for the pair while letting them share unused capacity. After adding `spec.resources`, your capacity spreadsheet suddenly says the Pod needs the pod request **plus** every container request.

That calculation counts the same budget twice. A pod-level request replaces the container-derived request for that resource. Container settings still matter, but they describe allocations and restrictions inside the Pod's budget.

Let's work through a small example, including the checks that catch admission defaults and misleading dashboards.

## Check support before changing manifests

Pod-level resources became beta and enabled by default in Kubernetes 1.34. Use Linux nodes, and verify that `PodLevelResources` is enabled across the control plane and nodes. CPU, memory, and huge pages are supported at the Pod level; this article covers CPU and memory. See the [official pod-level resource guide](https://kubernetes.io/docs/tasks/configure-pod-container/assign-pod-level-resources/).

```bash
kubectl version
kubectl get nodes -o wide
kubectl explain pod.spec.resources
```

Schema discovery alone does not prove that every node has the feature enabled. Check your cluster's configuration or managed-service documentation as well. The examples below create a new Pod; changing the resources of an existing Pod introduces separate, version-dependent resize requirements.

## Calculate one request for each resource

For a newly created Pod, think of scheduling requests in this order:

```mermaid
flowchart TD
    A[Choose a resource: CPU or memory] --> B[Read the admitted Pod specification]
    B --> C{Pod-level request present?}
    C -->|Yes| D[Use that pod-level request]
    C -->|No| E[Calculate the effective container request]
    D --> F[Add Pod overhead once, if present]
    E --> F
    F --> G[Request used for node capacity accounting]
```

This selection happens **per resource**. A pod-level CPU request does not replace the memory calculation. Kubernetes' [resource calculation implementation](https://github.com/kubernetes/kubernetes/blob/v1.34.0/staging/src/k8s.io/component-helpers/resource/helpers.go) aggregates container requests first, replaces the entries declared at Pod level, and then adds overhead.

For two ordinary containers with no init containers or overhead:

| Admitted configuration | Effective CPU request | Effective memory request |
| --- | --- | --- |
| Containers request `500m` + `200m`, and `256Mi` + `128Mi`; no pod-level requests | `700m` | `384Mi` |
| Same containers; pod-level requests are `1` CPU and `512Mi` | `1` | `512Mi` |
| Same containers; pod-level CPU request is `1`, memory is derived from containers | `1` | `384Mi` |

The second row is not `1700m` and `896Mi`. The container requests are already inside the overall Pod allocation.

## Create a Pod with a shared budget

Save this as `budget-demo.yaml`. These two idle containers make it easy to inspect resource configuration without generating load. They are a resource-accounting example, not an application benchmark.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: budget-demo
  namespace: pod-budget-demo
spec:
  nodeSelector:
    kubernetes.io/os: linux
  resources:
    requests:
      cpu: "1"
      memory: 512Mi
    limits:
      cpu: "2"
      memory: 1Gi
  containers:
    - name: application
      image: busybox:1.37.0
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: 500m
          memory: 256Mi
        limits:
          cpu: 1500m
          memory: 768Mi
    - name: helper
      image: busybox:1.37.0
      command: ["sleep", "3600"]
```

The declared Pod budget covers both containers. The application has its own smaller limits; the helper has no explicit container budget. Assuming admission does not change these fields, the Pod requests `1` CPU and `512Mi`, before any overhead.

```mermaid
flowchart TB
    subgraph P["Shared Pod limits: 2 CPUs and 1 GiB"]
        A["Application<br/>Own limits: 1.5 CPUs and 768 MiB"]
        H["Helper<br/>No explicit container limits"]
    end
    R["Pod request: 1 CPU and 512 MiB"] --> P
    A -.-> S["Both containers compete for capacity<br/>within the shared Pod limits"]
    H -.-> S
```

The [Kubernetes feature introduction](https://kubernetes.io/blog/2025/09/22/kubernetes-v1-34-pod-level-resources/) explains how container requests and limits can coexist with a Pod budget. Sharing does not remove an explicit container limit: the application cannot borrow its way past its own CPU limit just because the helper is idle.

CPU limits constrain CPU time through throttling. Memory limits are enforced reactively and can lead to OOM termination; they do not behave like a CPU quota. A request is also not a measurement of present usage. These distinctions matter when diagnosing a slow or restarting workload. See [resource requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#requests-and-limits).

## Validate the object Kubernetes will actually admit

Create the namespace, inspect policies, and ask the API server to process the manifest without saving the Pod:

```bash
kubectl create namespace pod-budget-demo
kubectl get limitrange,resourcequota -n pod-budget-demo
kubectl create --dry-run=server -f budget-demo.yaml -o yaml
```

Read both `spec.resources` and every container's `resources` in the returned YAML. A [LimitRange](https://kubernetes.io/docs/concepts/policy/limit-range/) can inject container defaults or impose constraints. Admission policies can therefore change the assumptions behind a hand calculation.

Do not remove all requests and expect limits to be ignored for scheduling. In the [pod defaulting implementation](https://github.com/kubernetes/kubernetes/blob/v1.34.0/pkg/apis/core/v1/defaults.go), container limits can supply missing container requests. In this Kubernetes 1.34 implementation, pod request defaulting runs when at least one pod-level limit is set. Missing CPU and memory requests are then derived from effective container requests; if a resource has no such requests but has a pod limit, its pod request defaults to that limit. Explicit requests make your intent much easier to review.

The API also checks consistency. For CPU and memory, these examples illustrate the rules checked by [pod resource validation](https://github.com/kubernetes/kubernetes/blob/v1.34.0/pkg/apis/core/validation/validation.go):

| Configuration | Result |
| --- | --- |
| Pod requests `500m`; ordinary container requests total `600m` | Rejected: container requests exceed the pod request |
| Pod CPU limit is `2`; an ordinary container CPU limit is `3` | Rejected: an individual container limit exceeds the pod limit |
| Pod request is `1`, limit is `2`; two containers each explicitly request `500m` and limit `1500m` | These CPU values satisfy the consistency checks |
| Pod requests `3` CPUs but limits itself to `2` | Rejected: request exceeds limit |

In the third row, the container limits total `3` CPUs, but the Pod's combined CPU usage remains subject to its `2`-CPU limit. Container limits are individual ceilings, not simultaneous capacity reservations. Other admission policies can still reject the object.

After reviewing the dry-run result, create the Pod:

```bash
kubectl create -f budget-demo.yaml
kubectl wait -n pod-budget-demo --for=condition=Ready pod/budget-demo --timeout=120s
kubectl get pod budget-demo -n pod-budget-demo -o yaml
kubectl describe pod budget-demo -n pod-budget-demo
```

If it stays Pending, inspect its scheduling events. Adding a pod request can legitimately increase the reservation above the previous container total, so a node that fitted the old manifest might not fit the new one.

## Include startup requirements and runtime overhead

The easy arithmetic above deliberately uses ordinary containers only. Without pod-level overrides, regular init containers contribute through the maximum of the startup requirement and the sum of application-container requirements. Restartable init containers, used as native sidecars, need additional accounting because they overlap with later containers. Follow the [init-container resource rules](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/#resource-sharing-within-containers) and [sidecar accounting](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/#resource-sharing-within-containers), rather than summing every container listed in the manifest.

An explicit pod request must still accommodate that effective container requirement. For example, an init container requesting `1500m` cannot fit inside a `1`-CPU pod request simply because the application later requests only `500m`.

Pod overhead is different: it represents resources used by the Pod infrastructure. Admission populates `spec.overhead` from a RuntimeClass that declares overhead. Inspect the admitted value instead of inventing or manually setting it. See [Pod overhead](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-overhead/).

```bash
kubectl get pod budget-demo -n pod-budget-demo \
  -o jsonpath='{.spec.overhead}{"\n"}'
```

As an arithmetic example, a Pod requesting `1` CPU and `512Mi` with admitted overhead of `50m` and `64Mi` consumes `1050m` and `576Mi` in scheduling accounting. Do not add the application container's `500m` and `256Mi` again.

## Keep requests and usage separate in dashboards

The most useful comparison has three distinct views:

```mermaid
flowchart LR
    A[Admitted resource configuration] --> R[Effective request and configured limits]
    B[Container usage measurements] --> U[Observed CPU and memory usage]
    C[Pod events and container state] --> E[Scheduling failures and restarts]
    R --> D[Capacity and health dashboard]
    U --> D
    E --> D
```

If Metrics Server is available, inspect usage with:

```bash
kubectl top pod budget-demo -n pod-budget-demo
kubectl top pod budget-demo -n pod-budget-demo --containers
```

These commands show usage metrics, not scheduling reservations. New Pods may need time before metrics appear. See the [`kubectl top pod` reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_top/kubectl_top_pod/).

Before adapting an existing dashboard, check the meaning and version support of its exported metrics. A query that sums only container request fields can understate the effective request when the Pod declares a larger budget. Adding a pod request to that sum creates the opposite error. Build a small fixture like this Pod and compare your dashboard's result with the admitted configuration before rolling out the query broadly.

Also inspect the assigned QoS class:

```bash
kubectl get pod budget-demo -n pod-budget-demo \
  -o jsonpath='{.status.qosClass}{"\n"}'
```

With the example's unchanged resources, expect `Burstable`: the CPU and memory requests differ from their limits. Pod-level resources affect QoS classification, so an old check that examines only container fields can misclassify the workload. The [QoS documentation](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) describes the pod-level criteria.

When finished, remove the demo namespace and its Pod:

```bash
kubectl delete namespace pod-budget-demo
```

For a real rollout, keep the reviewed manifest, admitted resource values, and dashboard calculation together. That gives the next developer a straightforward way to explain where the Pod's reservation came from and why it differs from the container sum.
