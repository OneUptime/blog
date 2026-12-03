# Validation Summary: Retry a Failed PVC Expansion with a Smaller Valid Request

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes (v1.34+ `RecoverVolumeExpansionFailure` GA)
- Kubernetes Storage (`PersistentVolumeClaim`, `PersistentVolume`, `StorageClass`, ResourceQuota)
- Container Storage Interface (CSI) and `external-resizer`
- `kubectl` (`patch` with RFC 6902 JSON Patch and `--dry-run=server`, `get --watch -o custom-columns`, `exec`)

## Sources Consulted
- https://kubernetes.io/blog/2025/09/19/kubernetes-v1-34-recover-expansion-failure/ - Verified GA graduation of `RecoverVolumeExpansionFailure` in Kubernetes 1.34, `ClaimResourceStatus` values (`ControllerResizeInfeasible`, `NodeResizeInfeasible`), and PVC error conditions (`ControllerResizeError`, `NodeResizeError`).
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.34.0/staging/src/k8s.io/api/core/v1/types.go - Verified `PersistentVolumeClaimStatus` fields (`allocatedResources`, `allocatedResourceStatuses`), exact `ClaimResourceStatus` enum constants (`ControllerResizeInProgress`, `ControllerResizeInfeasible`, `NodeResizePending`, `NodeResizeInProgress`, `NodeResizeInfeasible`), and the stale doc comment that still mentions `ControllerResizeFailed`/`NodeResizeFailed`.
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.34.0/pkg/apis/core/validation/validation.go - Verified `ValidatePersistentVolumeClaimUpdate` requires Bound claims and strictly `newSize > status.capacity` (`newSize.Cmp(statusSize) <= 0` is forbidden), and verified `ValidatePersistentVolumeClaimStatusUpdate` enforces `resizeStatusSet` containing only `*Infeasible` (not `*Failed`).
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.34.0/pkg/features/kube_features.go - Verified `RecoverVolumeExpansionFailure` feature gate lifecycle (Alpha 1.23, Beta 1.32, GA 1.34).
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.34.0/pkg/quota/v1/evaluator/core/persistent_volume_claims.go - Verified storage quota accounting uses `max(spec.resources.requests.storage, status.allocatedResources.storage)`.
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.34.0/pkg/registry/core/persistentvolumeclaim/strategy.go and https://raw.githubusercontent.com/kubernetes/kubernetes/v1.34.0/staging/src/k8s.io/apiserver/pkg/endpoints/handlers/patch.go - Verified RFC 6902 JSON Patch evaluates `test` operations against the full stored object (including `/status/...`) while `PrepareForUpdate` keeps `status` unmodified on non-subresource PVC patches.
- https://raw.githubusercontent.com/kubernetes-csi/external-resizer/master/pkg/controller/expand_and_recover.go and https://raw.githubusercontent.com/kubernetes-csi/external-resizer/master/pkg/controller/resize_status.go - Verified `external-resizer` sets `ControllerResizeInfeasible` and `ControllerResizeError` on infeasible gRPC errors (`INVALID_ARGUMENT`, `OUT_OF_RANGE`, `NOT_FOUND`) and reconciles reduced PVC requests.
- https://kubernetes.io/docs/concepts/storage/persistent-volumes/ - Verified `#recovering-from-failure-when-expanding-volumes` and `#expanding-persistent-volumes-claims` anchors and guidance (including PV capacity editing warning and online expansion behavior).
- https://kubernetes.io/docs/concepts/storage/storage-classes/ - Verified `#allow-volume-expansion` anchor and `allowVolumeExpansion: true` semantics.
- https://kubernetes.io/docs/reference/kubernetes-api/core/persistent-volume-claim-v1/ - Verified URL validity and PVC API reference definitions.
- https://kubernetes-csi.github.io/docs/volume-expansion.html - Verified CSI controller/node expansion stages and no-op controller expansion for node-only drivers.
- https://github.com/kubernetes-csi/external-resizer - Verified URL validity and feature table listing `RecoverVolumeExpansionFailure` as Stable/On.
- https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/1790-recover-resize-failure/README.md - Verified KEP-1790 controller+node and node-only recovery flows and quota protection design.
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/ - Verified `--type=json`, `--patch-file`, `--dry-run=server`, and `-o yaml` flags.

## Issues Found
- **Outdated `ClaimResourceStatus` values (`ControllerResizeFailed` / `NodeResizeFailed`) in prose and JSON Patch**: In Kubernetes v1.31 (prior to Beta in v1.32 and GA in v1.34), the `ClaimResourceStatus` constants in `k8s.io/api/core/v1/types.go` were renamed from `ControllerResizeFailed` and `NodeResizeFailed` to `ControllerResizeInfeasible` and `NodeResizeInfeasible`, and API validation (`resizeStatusSet` in `pkg/apis/core/validation/validation.go`) rejects the old `*Failed` strings. (The upstream Go doc comment on `AllocatedResourceStatuses` was never updated, so the generated PVC API reference page still mentions the old names.) Using `"value": "ControllerResizeFailed"` in `retry-size.json` would cause the JSON Patch `test` precondition to always fail against a Kubernetes 1.34+ cluster. Fixed all three occurrences in `README.md` (lines 70, 118, and 157) to use `ControllerResizeInfeasible` and `NodeResizeInfeasible`, with a concise note explaining the discrepancy in the upstream API reference prose and noting the `ControllerResizeError`/`NodeResizeError` conditions.

## Review Notes
- All 11 unique URLs (including 3 fragment anchors) resolve cleanly with HTTP 200 and match their referenced sections.
- All `bash` blocks pass `bash -n` syntax checks, the `retry-size.json` block is valid RFC 6902 JSON Patch, and both `mermaid` diagrams use valid `flowchart LR` syntax.
- Formatting verified: no em dashes, valid heading hierarchy, all fenced code blocks have language tags, no relative internal blog links, and front matter preserved unchanged.
