# Validation Summary: Prevent NetworkPolicy Gaps During Pod Startup

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes NetworkPolicy (`networking.k8s.io/v1`) and Pod lifecycle (`PodReadyToStartContainers`)
- Amazon EKS with Amazon VPC CNI (`aws-node` / `aws-network-policy-agent`)
- `kubectl` CLI (`create deployment`, `apply`, `patch`, `exec`, `rollout`, `logs`, JSONPath)
- Python 3.13 (`http.server`, `urllib.request`) and BusyBox 1.37.0 (`wget`)

## Sources Consulted
- https://kubernetes.io/docs/concepts/services-networking/network-policies/#pod-lifecycle - Verified two-stage NetworkPolicy propagation vs. Pod initialization guarantees, init-container isolation before startup, and absence of a generic API convergence signal.
- https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-ready-to-start-containers - Verified `PodReadyToStartContainers` semantics (runtime sandbox + network setup) and confirmed the live heading anchor `#pod-ready-to-start-containers`.
- https://kubernetes.io/docs/reference/kubernetes-api/policy-resources/network-policy-v1/ - Verified `NetworkPolicySpec` semantics for `policyTypes: [Egress]` with empty `egress: []` denying all outbound traffic.
- https://kubernetes.io/docs/reference/kubectl/jsonpath/ - Verified `kubectl` JSONPath support for negative list indexing (`{.items[-1].metadata.name}`).
- https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy-configure.html - Verified `NETWORK_POLICY_ENFORCING_MODE` (`standard` vs. `strict`) on the `aws-node` container, `"enableNetworkPolicy": "true"` add-on config, CoreDNS policy requirement, hostNetwork exclusion, and exact anchors `#cni-network-policy-configure-policy` and `#cni-network-policy-prereqs`.
- https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html - Verified EC2 Linux scope (not Fargate or Windows), current standalone Pod identifier prefix-sharing behavior before the last hyphen (`-`), and exact anchor `#cni-network-policy-considerations`.
- https://docs.aws.amazon.com/eks/latest/userguide/network-policies-troubleshooting.html - Verified standalone Pod naming prefix behavior and controller recommendation (`#network-policies-troubleshooting-standalone-pods`).
- https://docs.aws.amazon.com/eks/latest/best-practices/sgpp.html - Verified `POD_SECURITY_GROUP_ENFORCING_MODE` belongs to Security Groups per Pod.
- https://raw.githubusercontent.com/aws/amazon-vpc-cni-k8s/master/charts/aws-vpc-cni/values.yaml and `templates/daemonset.yaml` - Confirmed `NETWORK_POLICY_ENFORCING_MODE` is configured under the `aws-node` container and `enableNetworkPolicy` uses string `"true"`/`"false"`.
- https://raw.githubusercontent.com/aws/aws-network-policy-agent/main/controllers/policyendpoints_controller.go and `pkg/ebpf/bpf_client.go` - Verified `DEFAULT_DENY` baseline in strict mode and `POLICIES_APPLIED` behavior for the positive-control baseline policies.
- https://docs.python.org/3.13/library/urllib.request.html and CPython 3.13 `Lib/urllib/request.py` / `Lib/http/server.py` - Verified `ProxyHandler({})`, `Connection: close` default header, `OSError` exception hierarchy (`URLError`, `HTTPError`, `TimeoutError`, `RemoteDisconnected`), `--bind`/`--directory` flags, and unbuffered line-flushed stderr request logging.
- https://raw.githubusercontent.com/mirror/busybox/master/networking/wget.c - Verified `wget -qO- -T 2` flags and `alarm()`-based timeout across socket connect and read operations.
- Docker Hub (`library/python:3.13-alpine`, `library/busybox:1.37.0`) - Verified both container image tags exist.

## Issues Found
- **Broken Kubernetes documentation anchor (line 34)**: `https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-network-readiness` pointed to a nonexistent anchor (`#pod-network-readiness` is absent from the page). Updated the link and text to `[Pod readiness to start containers](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-ready-to-start-containers)`, which is the live section documenting `PodReadyToStartContainers`.
- **Broken AWS EKS documentation anchor (line 53)**: `https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy-configure.html#network-policy-enforcing-mode` used a nonexistent fragment ID. Updated to `#cni-network-policy-configure-policy`, matching `Step 1: Set up policy enforcement at Pod startup`.
- **Broken AWS EKS documentation anchor and outdated standalone-Pod description (line 57)**: `#network-policy-considerations` did not exist on `cni-network-policy.html` (the live anchor is `#cni-network-policy-considerations`), and prerequisites live on `cni-network-policy-configure.html#cni-network-policy-prereqs`. Additionally, current AWS documentation clarifies that VPC CNI network policies apply to directly created standalone Pods as well as controller-managed Pods, but the agent identifies Pods on the same node by namespace and name prefix before the last hyphen (`-`), causing Pods with overlapping prefixes to share rules unexpectedly unless prefixes are unique or workloads are controller-managed. Updated the text and split the links to point accurately to both `#cni-network-policy-prereqs` and `#cni-network-policy-considerations`.

## Review Notes
- Dry-ran `kubectl create deployment probe-target` to confirm it sets `app: probe-target` matching the `NetworkPolicy` selectors and verified all `kubectl` subcommands/flags (`patch --type=merge`, `exec deployment/... -c hold`, `rollout restart`, `rollout status --timeout=120s`, `logs ... -c probe --timestamps`, `logs ... --since=5m`, and `--sort-by=.metadata.creationTimestamp`).
- Executed the Python 3.13 `http.server` and init-container probe script locally in an isolated temporary directory (subsequently deleted) to verify request output (`REACHED 200`, `FAILED URLError`, `FINISHED`) and immediate stderr logging on `probe-target`.
- Confirmed formatting compliance: no em dashes, all fenced code blocks have language tags and are properly closed, heading hierarchy is valid, both Mermaid diagrams use valid syntax, and front matter lines were left unchanged.
