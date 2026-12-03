# Validation Summary: Does NetworkPolicy ipBlock Include Cluster Traffic?

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes (`networking.k8s.io/v1` NetworkPolicy, Node `spec.podCIDRs`, Services, `kubectl`)
- Google Kubernetes Engine (GKE Dataplane V2 and Calico network policy)
- Cilium (`policyCIDRMatchMode` / `--policy-cidr-match-mode`)
- Python 3.13 (`http.server` CLI, `python:3.13-alpine`)
- BusyBox (`busybox:1.37.0`, `wget`)

## Sources Consulted
- https://docs.cloud.google.com/kubernetes-engine/docs/how-to/network-policy#ipblock-pod-ips - Verified GKE Dataplane V2 vs. Calico `ipBlock` Pod IP matching behavior and confirmed the live heading fragment ID (`#ipblock-pod-ips`).
- https://docs.cilium.io/en/stable/network/kubernetes/policy/ - Verified default Cilium `NetworkPolicy` `ipBlock` exclusion of intra-cluster Pod and Node IPs and `--policy-cidr-match-mode` / `policyCIDRMatchMode` (`pods`, `nodes`).
- https://docs.cilium.io/en/stable/security/policy/layer3/#cidr-select-nodes - Verified Cilium CIDR matching behavior for pods and nodes.
- https://docs.cilium.io/en/stable/cmdref/cilium-agent/ - Verified `--policy-cidr-match-mode` flag values (`nodes`, `pods`).
- https://raw.githubusercontent.com/cilium/cilium/main/pkg/option/config.go - Verified `PolicyCIDRMatchesNodes()` and `PolicyCIDRMatchesPods()` are independent checks on `PolicyCIDRMatchMode`.
- https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/ - Verified `NetworkPolicy`, `NetworkPolicyPeer`, `IPBlock` (`cidr`, `except`), `egress`, and `policyTypes` specifications.
- https://kubernetes.io/docs/concepts/services-networking/network-policies/#behavior-of-to-and-from-selectors - Verified `to`/`from` selector behavior, address-rewriting/translation caveats, local-node exception, `hostNetwork` caveats, and valid `#behavior-of-to-and-from-selectors` anchor.
- https://raw.githubusercontent.com/kubernetes/kubernetes/master/pkg/apis/networking/validation/validation.go - Verified `ValidateIPBlock` validation rules requiring `except` CIDRs to fall strictly within `cidr`.
- https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/node-v1/ - Verified `spec.podCIDRs` field on Node v1.
- https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/ - Verified Service debugging documentation URL and content.
- https://docs.python.org/3.13/library/http.server.html - Verified `python -m http.server` CLI flags (`--bind`, `--directory`, positional port).
- https://raw.githubusercontent.com/docker-library/python/master/Dockerfile-linux.template and Docker Hub API - Verified `python:3.13-alpine` (including `/usr/local/bin/python` symlink) and `busybox:1.37.0` tags exist.
- https://raw.githubusercontent.com/mirror/busybox/master/networking/wget.c - Verified BusyBox `wget` flags (`-q`, `-O-`, `-T`).

## Issues Found
- Broken URL fragment anchor on line 25: `https://docs.cloud.google.com/kubernetes-engine/docs/how-to/network-policy#inclusion_of_pod_ip_ranges_in_ipblock_rules` did not match any element ID on the GKE documentation page. Updated the fragment to `#ipblock-pod-ips` (`<h2 id="ipblock-pod-ips">Inclusion of Pod IP ranges in ipBlock rules</h2>`) in `README.md`.

## Review Notes
- All technical claims regarding GKE Calico, GKE Dataplane V2, upstream Cilium (`policyCIDRMatchMode`), Kubernetes `NetworkPolicy` `ipBlock`/`except` semantics, Service address translation ordering, and node/`hostNetwork` exceptions align with official documentation and upstream source code.
- All three YAML blocks and the RFC 6902 JSON Patch (`kubectl patch --type=json`) are syntactically valid and conform to `networking.k8s.io/v1`.
- All `kubectl` commands, flags, `jsonpath` expressions, `custom-columns` paths, container image tags (`python:3.13-alpine`, `busybox:1.37.0`), Python `http.server` flags, and BusyBox `wget` flags were verified.
- Formatting checks passed: no em dashes (`—`), balanced fenced code blocks with language tags, valid heading hierarchy, no forbidden generic tags, no relative internal blog links, and valid Mermaid syntax in both flowcharts.
