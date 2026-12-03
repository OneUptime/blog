# Validation Summary: Fix Named-Port NetworkPolicy Rules That Match Only Some Pods

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes (`networking.k8s.io/v1` NetworkPolicy, `apps/v1` Deployment, `v1` Pod, `v1` Service)
- `kubectl` (apply, rollout status, wait, get with `--sort-by` and JSONPath, JSON patch, label, exec)
- Cilium (named-port egress policy resolution)
- Calico (named-port per-endpoint mapping)
- Python 3.13 (`http.server` in `python:3.13-alpine`)
- BusyBox 1.37.0 (`wget` in `busybox:1.37.0`)

## Sources Consulted
- https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/ - Verified `NetworkPolicyPort`, `NetworkPolicyIngressRule`, and `NetworkPolicyEgressRule` semantics for named Pod ports, destination port matching in ingress and egress rules, and protocol matching.
- https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/#ContainerPort - Verified `#ContainerPort` anchor, Pod-unique port name requirement, informational nature of `containers[].ports`, and immutability ("Cannot be updated") of container port definitions.
- https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports - Verified `#field-spec-ports` anchor and distinction between Service `spec.ports[].name` and named `targetPort` referencing a Pod container port.
- https://kubernetes.io/docs/concepts/services-networking/network-policies/#the-two-sorts-of-pod-isolation - Verified `#the-two-sorts-of-pod-isolation` anchor, independent ingress/egress isolation behavior, and additive combination of standard NetworkPolicies.
- https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment - Verified `#updating-a-deployment` anchor and Deployment rollout behavior on `.spec.template` changes.
- https://docs.python.org/3.13/library/http.server.html and https://raw.githubusercontent.com/python/cpython/3.13/Lib/http/server.py - Verified `http.server` production warning and CLI argument parsing for `8080 --bind 0.0.0.0 --directory /tmp`.
- https://raw.githubusercontent.com/docker-library/python/master/Dockerfile-linux.template and Docker Hub API (`library/python:3.13-alpine`, `library/busybox:1.37.0`) - Verified both container image tags exist and `python` is symlinked to `python3` in the official Python image.
- https://raw.githubusercontent.com/mirror/busybox/master/networking/wget.c and https://raw.githubusercontent.com/docker-library/busybox/master/latest/musl/Dockerfile.builder - Verified BusyBox `wget` supports `-qO-` and `-T SEC` (`CONFIG_FEATURE_WGET_TIMEOUT` enabled by default in `defconfig`) with timeout applied to both socket connect and reads.
- https://learn.microsoft.com/en-us/azure/aks/migrate-from-npm-to-cilium-network-policy#networkpolicy-with-named-ports - Verified URL, `#networkpolicy-with-named-ports` anchor, documented Cilium named-port limitation, and link to upstream Cilium issue `#30003`.
- https://github.com/cilium/cilium/issues/30003 and https://github.com/cilium/cilium/pull/44429 - Verified egress named-port reproduction in `#30003` and confirmed PR `#44429` ("policy: Resolve named ports for egress policies based on destination identities") merged on March 12, 2026 (`2026-03-12T22:58:04Z`), closing `#30003`.
- https://docs.tigera.io/calico/latest/reference/resources/networkpolicy#named-ports - Verified URL, `#named-ports` anchor, and Calico's support for per-endpoint numeric port mappings behind a single named port.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 10 external URLs return HTTP 200 and all 6 fragment anchors match exact HTML IDs on their target pages; no relative internal blog links exist.
- Validated both YAML manifests (`lab.yaml`, `allow-web.yaml`), the RFC 6902 JSON Patch against `api-b`, and both `kubectl` JSONPath expressions (including negative index `.items[-1]` and nested `{range}` over containers with and without `ports`) offline with `kubectl v1.34.1` (`KUBECONFIG=/dev/null`).
- Checked all 5 Bash code blocks with `bash -n`, confirmed clean ASCII formatting with no em dashes, valid heading hierarchy, language tags on all fenced code blocks, and valid Mermaid syntax in both diagrams.
