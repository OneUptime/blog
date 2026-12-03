# Validation Summary: Set Pod CPU and Memory Budgets Without Double-Counting

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes (v1.34+ `PodLevelResources` feature gate, Pod scheduling, admission defaulting and validation, Pod overhead, QoS classes)
- `kubectl` CLI (`version`, `get`, `explain`, `create --dry-run=server`, `wait`, `describe`, `top pod`, `delete`)
- Kubernetes Pod YAML manifest (`v1/Pod`, `spec.resources`, `spec.nodeSelector`)
- Mermaid flowcharts

## Sources Consulted
- https://kubernetes.io/docs/tasks/configure-pod-container/assign-pod-level-resources/ - Verified `PodLevelResources` beta/default-enabled status since Kubernetes v1.34, supported resource types (CPU, memory, huge pages), Linux-only requirement, control-plane/node enablement requirement, and in-place resize limitations.
- https://kubernetes.io/blog/2025/09/22/kubernetes-v1-34-pod-level-resources/ - Verified Kubernetes v1.34 beta announcement, pod-level vs. container-level request/limit precedence, and shared-budget behavior.
- https://github.com/kubernetes/kubernetes/blob/v1.34.0/staging/src/k8s.io/component-helpers/resource/helpers.go - Verified `PodRequests`, `AggregateContainerRequests`, `PodLimits`, and `IsSupportedPodLevelResource` per-resource replacement and single Pod overhead addition.
- https://github.com/kubernetes/kubernetes/blob/v1.34.0/pkg/apis/core/v1/defaults.go - Verified `SetDefaults_Pod` container limit-to-request defaulting and `defaultPodRequests` behavior when pod-level limits are specified.
- https://github.com/kubernetes/kubernetes/blob/v1.34.0/pkg/apis/core/validation/validation.go - Verified `validatePodResources`, `validatePodResourceConsistency`, `validateResourceRequirements`, and resize rejection checks in v1.34.0.
- https://github.com/kubernetes/kubernetes/blob/v1.34.0/pkg/apis/core/v1/helper/qos/qos.go - Verified `ComputePodQOS` uses pod-level resources when `PodLevelResources` is enabled and classifies the example Pod as `Burstable`.
- https://github.com/kubernetes/kubernetes/blob/v1.34.0/staging/src/k8s.io/api/core/v1/types.go - Verified JSON field names `spec.resources`, `spec.overhead`, and `status.qosClass`.
- https://github.com/kubernetes/kubernetes/blob/v1.34.0/pkg/features/kube_features.go - Verified `PodLevelResources` graduated to Beta with `Default: true` in Kubernetes 1.34.
- https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#requests-and-limits - Verified CPU throttling vs. reactive memory OOM enforcement descriptions and confirmed `#requests-and-limits` anchor exists.
- https://kubernetes.io/docs/concepts/policy/limit-range/ and https://github.com/kubernetes/kubernetes/blob/v1.34.0/plugin/pkg/admission/limitranger/admission.go - Verified `LimitRange` admission defaulting and constraint enforcement behavior.
- https://kubernetes.io/docs/concepts/workloads/pods/init-containers/#resource-sharing-within-containers and https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/#resource-sharing-within-containers - Verified init container and native sidecar resource calculation rules and exact heading anchor IDs (`#resource-sharing-within-containers`).
- https://kubernetes.io/docs/concepts/resource-management/effective-pod-requests-limits/ - Cross-checked effective Pod request/limit formulas across init, sidecar, and regular containers.
- https://kubernetes.io/docs/concepts/scheduling-eviction/pod-overhead/ - Verified RuntimeClass admission populates `spec.overhead` and manual specification is rejected.
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_top/kubectl_top_pod/ - Verified `kubectl top pod` syntax, `--containers` flag, and metrics delay note.
- https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/ - Verified pod-level QoS class criteria (`Guaranteed`, `Burstable`, `BestEffort`).
- https://hub.docker.com/v2/repositories/library/busybox/tags/1.37.0 - Verified the `busybox:1.37.0` container image tag used in `budget-demo.yaml` exists and is active.

## Issues Found
- Broken URL fragment anchors on line 145: both `https://kubernetes.io/docs/concepts/workloads/pods/init-containers/#resource-requests-and-limits` and `https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/#resource-requests-and-limits` referenced `#resource-requests-and-limits`, which does not exist in either page's HTML (the "Resource requests and limits" section on both pages uses the explicit anchor `#resource-sharing-within-containers`). Fixed both links in `README.md` to use `#resource-sharing-within-containers`.

## Review Notes
- All technical claims regarding Kubernetes v1.34 `PodLevelResources` scheduling precedence, per-resource override semantics, defaulting (`defaultPodRequests`), consistency validation (`validatePodResourceConsistency`), Pod overhead accounting, init/sidecar container interaction, and QoS classification match the official documentation and pinned Kubernetes v1.34.0 Go source code.
- Validated YAML syntax of `budget-demo.yaml`, shell syntax (`bash -n`) of all 7 bash blocks, and Mermaid flowchart grammar for all 3 Mermaid diagrams.
- Verified formatting compliance: no em dashes, all fenced code blocks have language tags, no unclosed code fences, valid heading hierarchy (single H1 followed by H2 sections), no HTML-conflicting `<S>`/`<B>`/`<I>`/`<U>` generics, and front matter (`# Title`, `Author:`, `Tags:`, `Description:`) left untouched.
