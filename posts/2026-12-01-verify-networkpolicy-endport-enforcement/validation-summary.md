# Validation Summary: Verify NetworkPolicy endPort Range Enforcement

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes (`networking.k8s.io/v1` `NetworkPolicy` and `NetworkPolicyPort.endPort`)
- `kubectl` (`version`, `explain`, `get`, `create`, `apply --dry-run=server`, `wait`, `exec`, `patch --type=json`, `delete`)
- GKE Dataplane V2
- Cilium (`CiliumNetworkPolicy` Layer 4 port ranges)
- Python 3.13 (`http.server` `ThreadingHTTPServer`, `BaseHTTPRequestHandler`)
- BusyBox (`wget`)

## Sources Consulted
- https://kubernetes.io/blog/2022/08/23/kubernetes-v1-25-release/#promoted-endport-in-network-policy-to-stable - Verified `endPort` graduation to stable in Kubernetes 1.25 and documented fallback behavior (single `port` applied when unsupported by the NetworkPolicy provider).
- https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/#NetworkPolicyPort - Verified `NetworkPolicyPort` schema, inclusive range semantics, `port` requirement, numeric-only requirement, `endPort >= port`, and protocol defaults.
- https://raw.githubusercontent.com/kubernetes/kubernetes/master/pkg/apis/networking/validation/validation.go - Verified `ValidateNetworkPolicyPort` server-side validation rules for numeric `IntOrString` `port`, `endPort >= port`, and rejection of `endPort` with named/string or omitted `port`.
- https://kubernetes.io/docs/concepts/services-networking/network-policies/#the-two-sorts-of-pod-isolation - Verified additive NetworkPolicy semantics, source egress and destination ingress requirements, and the "Targeting a range of ports" section.
- https://docs.cilium.io/en/stable/security/policy/layer4/#example-port-ranges - Verified `CiliumNetworkPolicy` (`cilium.io/v2`) uses string `port` values alongside numeric `endPort` under `toPorts`.
- https://docs.cloud.google.com/kubernetes-engine/docs/how-to/dataplane-v2#network-policy-dataplane - Verified GKE Dataplane V2 `endPort` support starting in GKE 1.32, readback troubleshooting guidance, and the actual page fragment ID (`#network-policy-dataplane`).
- https://docs.python.org/3.13/library/http.server.html - Verified `ThreadingHTTPServer`, `BaseHTTPRequestHandler`, and non-production guidance in Python 3.13.
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_explain/ - Verified `kubectl explain` field path syntax (`networkpolicy.spec.egress.ports.endPort`).
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/ - Verified `kubectl wait pods --all --for=condition=Ready --timeout=120s` syntax.
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/ - Verified `kubectl apply --dry-run=server` flag.
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/ - Verified `kubectl patch --type=json` RFC 6902 patch syntax.
- https://raw.githubusercontent.com/mirror/busybox/master/networking/wget.c - Verified BusyBox `wget` supports `-qO-` and `-T SEC` (`CONFIG_FEATURE_WGET_TIMEOUT` defaults to enabled and covers connect and read timeouts).
- https://hub.docker.com/v2/repositories/library/python/tags/3.13-alpine and https://hub.docker.com/v2/repositories/library/busybox/tags/1.37.0 - Verified both container image tags referenced in `lab.yaml` exist on Docker Hub.
- https://raw.githubusercontent.com/mermaid-js/mermaid/develop/packages/mermaid/src/diagrams/flowchart/parser/flow.jison - Verified both Mermaid flowchart diagrams conform to Mermaid grammar.

## Issues Found
- **Broken URL anchor in GKE documentation link (line 48)**: The link pointed to `https://docs.cloud.google.com/kubernetes-engine/docs/how-to/dataplane-v2#port_ranges_for_network_policies_dont_take_effect`, but that fragment ID does not exist on the page. Updated the anchor in `README.md` to `#network-policy-dataplane`, which is the actual heading ID for "Port ranges for network policies don't take effect" on Google Cloud's published GKE Dataplane V2 documentation.

## Review Notes
- All three YAML blocks parsed cleanly; `allow-range.yaml` matches `networking.k8s.io/v1` `NetworkPolicy` schema and aligns with the RFC 6902 JSON patch path `/spec/egress/0/ports`.
- Extracted and executed the Python HTTP server snippet from `lab.yaml` locally in an isolated scratch directory (`KUBECONFIG=/dev/null`); confirmed it binds and returns HTTP `200` (`ok`) across ports 8079 through 8083.
- All five `bash` blocks passed `bash -n` syntax validation.
- Formatting checks passed: no em dashes, all fenced code blocks have language tags, valid heading hierarchy (`#` -> `##`), no unclosed fences, no HTML-tag-like generics, and all external URLs and fragment anchors verified live.
