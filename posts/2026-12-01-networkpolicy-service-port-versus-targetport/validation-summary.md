# Validation Summary: NetworkPolicy: Service Port or Target Port?

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes NetworkPolicy (`networking.k8s.io/v1`)
- Kubernetes Service (`v1`) and Pod (`v1`) port definitions
- Kubernetes EndpointSlices (`discovery.k8s.io/v1`)
- `kubectl` CLI (`create`, `apply`, `run`, `wait`, `get`, `exec`, `describe`, `patch`, `delete`)
- Python 3.13 `http.server` (`python:3.13-alpine`)
- BusyBox `wget` (`busybox:1.37.0`)
- Calico Enterprise NetworkPolicy troubleshooting

## Sources Consulted
- https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports - Verified Service `ports[].port`, `ports[].targetPort`, named container port mapping, and the live `#field-spec-ports` anchor for the "Port definitions" section.
- https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/ - Verified `NetworkPolicy` v1 schema (`podSelector`, `policyTypes`, `ingress`, `NetworkPolicyPort`), confirming `port` refers to a numeric or named port on a Pod rather than a Service port name.
- https://kubernetes.io/docs/concepts/services-networking/network-policies/#behavior-of-to-and-from-selectors - Verified `#behavior-of-to-and-from-selectors` anchor, ingress isolation semantics, additive policy rules, implementation-defined ordering of address rewriting vs. NetworkPolicy enforcement (including `ipBlock`), and impact on existing connections.
- https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/ - Verified `kubernetes.io/service-name` label and how EndpointSlices group endpoints by IP family, protocol, port number, and Service name.
- https://kubernetes.io/docs/reference/kubernetes-api/service-resources/endpoint-slice-v1/ - Verified `EndpointPort.name` maps to `Service.ports[].name` while `EndpointPort.port` holds the resolved backend target port.
- https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/ - Verified `ContainerPort` and `TCPSocketAction.port` (accepts numeric or named Pod port for `readinessProbe`).
- https://kubernetes.io/docs/reference/kubernetes-api/service-resources/service-v1/ - Verified `ServicePort` (`name`, `port`, `targetPort`, `protocol`).
- https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/ - Verified URL and Service vs. Pod debugging separation.
- https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/ - Verified URL and allow-list NetworkPolicy isolation walkthrough.
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_run/ - Verified `--image`, `--restart=Never`, `--labels`, and `--command --` flags.
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/ - Verified `--for=condition=Ready`, `pod --all`, and `--timeout` flags.
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/ - Verified `--type=json` and `-p` RFC 6902 JSON Patch usage.
- https://raw.githubusercontent.com/kubernetes/apimachinery/master/pkg/util/strategicpatch/patch.go - Verified `kubectl apply` three-way merge restores `port: 8080` from `allow-backend.yaml` after `kubectl patch` changes the live port to `80`.
- https://docs.tigera.io/calico-enterprise/latest/network-policy/policy-troubleshooting - Verified URL and the documented DNS port 53 to 5353 post-DNAT egress policy failure example.
- https://docs.python.org/3.13/library/http.server.html and https://raw.githubusercontent.com/python/cpython/3.13/Lib/http/server.py - Verified `python -m http.server` CLI options (`--bind`, `--directory`, positional `port`), `argparse` handling of options after positional `port`, and `python` symlink in `python:3.13-alpine`.
- https://raw.githubusercontent.com/mirror/busybox/master/networking/wget.c - Verified BusyBox `wget` flags (`-q`, `-O-`, `-T 3`) apply timeout to both TCP connect and network read.
- https://hub.docker.com/v2/repositories/library/busybox/tags/1.37.0 and https://hub.docker.com/v2/repositories/library/python/tags/3.13-alpine - Verified both container image tags exist on Docker Hub.
- https://raw.githubusercontent.com/mermaid-js/mermaid/develop/packages/mermaid/src/docs/syntax/flowchart.md - Verified Mermaid `flowchart LR` and `flowchart TD` syntax (including `{...}` decision nodes with `?`).

## Issues Found
- **Em dash in prose (line 11)**: Replaced the em dash (`U+2014`) between `listening port` and `the number` with ` - ` (`listening port - the number`) to comply with the formatting rule against em dashes.
- **Broken fragment anchor on Service documentation link (line 15)**: Updated `https://kubernetes.io/docs/concepts/services-networking/service/#port-definitions` to `https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports`. The live Kubernetes Service documentation page has no `#port-definitions` anchor; the "Port definitions" heading uses `id="field-spec-ports"`.

## Review Notes
- All Kubernetes manifests (`backend.yaml` and `allow-backend.yaml`) parse as valid YAML and conform to the `v1` Pod/Service and `networking.k8s.io/v1` NetworkPolicy API schemas.
- Technical explanations of Service `port` vs. `targetPort` vs. container `containerPort`, EndpointSlice port name vs. numeric port, Pod-scoped named ports in `NetworkPolicyPort`, egress post-DNAT vs. CNI-dependent address rewriting behavior, additive policy evaluation, existing connections, and why `kubectl port-forward` does not test the Service/NetworkPolicy path are accurate and well-scoped.
- All remaining external links, anchors, code fences (all tagged with `mermaid`, `bash`, or `yaml`), heading hierarchy, and Mermaid diagrams passed validation.
