# Validation Summary: NetworkPolicy: Empty Egress Rules and policyTypes Explained

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes (`networking.k8s.io/v1` `NetworkPolicy`, API defaulting, server-side dry-run, `kubectl`)
- Python 3.13 (`http.server`, `socket.create_connection`, `python:3.13-alpine` container image)
- Mermaid flowcharts

## Sources Consulted
- https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/ - Verified `NetworkPolicySpec` (`podSelector`, `ingress`, `egress`, `policyTypes`) and `NetworkPolicyEgressRule` semantics.
- https://github.com/kubernetes/kubernetes/blob/master/pkg/apis/networking/v1/defaults.go - Verified `SetDefaults_NetworkPolicy` checks `len(obj.Spec.PolicyTypes) == 0` and `len(obj.Spec.Egress) != 0`, defaulting empty/omitted `egress` with omitted/`[]` `policyTypes` to `["Ingress"]` only.
- https://raw.githubusercontent.com/kubernetes/api/master/networking/v1/types.go - Verified `NetworkPolicySpec`, `NetworkPolicyEgressRule`, and `json:"egress,omitempty"` field definitions.
- https://raw.githubusercontent.com/kubernetes/kubernetes/master/pkg/registry/networking/networkpolicy/strategy.go - Verified create and update strategy behavior for `NetworkPolicy`.
- https://raw.githubusercontent.com/kubernetes/kubernetes/master/pkg/apis/networking/validation/validation.go - Verified `ValidateNetworkPolicySpec` rules for `policyTypes`, `ingress`, and `egress`.
- https://kubernetes.io/docs/concepts/services-networking/network-policies/ - Verified `#the-two-sorts-of-pod-isolation`, `#default-policies`, `#pod-lifecycle`, and `#networkpolicy-s-impact-on-existing-connections` behavior and anchors.
- https://kubernetes.io/docs/reference/using-api/api-concepts/#dry-run - Verified server-side dry-run runs defaulting, admission, and validation without persistence.
- https://kubernetes.io/docs/reference/kubectl/jsonpath/ - Verified `kubectl -o jsonpath` escape sequences (`"\t"`, `"\n"`) and array rendering syntax.
- https://docs.python.org/3.13/library/http.server.html and https://raw.githubusercontent.com/python/cpython/3.13/Lib/http/server.py - Verified `python -m http.server 8080 --bind 0.0.0.0 --directory /tmp` flags, positional argument parsing, and clean EOF handling on connect-and-close TCP probes.
- https://docs.python.org/3.13/library/socket.html#socket.create_connection - Verified `socket.create_connection` signature, timeout handling, and context manager usage.
- https://raw.githubusercontent.com/docker-library/python/master/3.13/alpine3.23/Dockerfile and https://hub.docker.com/v2/repositories/library/python/tags/3.13-alpine - Verified `python:3.13-alpine` image availability and `/usr/local/bin/python` symlink.
- https://raw.githubusercontent.com/mermaid-js/mermaid/develop/packages/mermaid/src/docs/syntax/flowchart.md - Verified Mermaid `flowchart TD`/`flowchart LR` and dotted edge label (`-. text .->`) syntax.

## Issues Found
- Line 161 linked `[Pod lifecycle and existing connections]` only to `#pod-lifecycle`, whereas the Kubernetes Network Policies documentation covers asynchronous propagation under `#pod-lifecycle` and existing-connection semantics in a separate heading (`#networkpolicy-s-impact-on-existing-connections`). Updated line 161 in `README.md` to link both `[Pod lifecycle]` and `[NetworkPolicy's impact on existing connections]` directly to their respective anchors.

## Review Notes
- All six rows of the `policyTypes` / `egress` behavior table match `SetDefaults_NetworkPolicy`, `NetworkPolicyEgressRule`, and the Kubernetes isolation model.
- Tested the bash/zsh heredoc-with-pipe loop (`python3 - "$variant" <<'PY' | ...`), `kubectl create deployment` auto-labeling (`app=target`, `app=probe`), Python 3.13 `http.server` argument order, and JSON Merge Patch payloads offline.
- Confirmed all URLs return HTTP 200 and all HTML anchors exist, with no em dashes, valid heading hierarchy, language tags on all fenced code blocks, and valid Mermaid diagrams.
