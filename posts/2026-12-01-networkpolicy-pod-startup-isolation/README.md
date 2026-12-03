# Prevent NetworkPolicy Gaps During Pod Startup

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Network Policies, Networking, Troubleshooting

Description: Understand NetworkPolicy startup timing, configure supported default-deny initialization, and test early init-container traffic without trusting Pod readiness.

A Pod can make an outbound request long before it becomes Ready. If your deployment creates the workload and its NetworkPolicy together, the first request may happen before the network plugin handles the policy.

Closing that gap requires knowing your implementation's startup behavior. Creating a deny policy and waiting a fixed number of seconds is not a portable enforcement guarantee.

## Separate policy propagation from Pod initialization

Kubernetes documents two stages. A newly created policy takes time to reach the network implementation. A Pod created before that processing completes can start unprotected. Once a conformant implementation has handled the policy, newly selected Pods must be isolated before any container starts, including init containers. Allow rules can arrive later, temporarily blocking legitimate dependencies. Kubernetes exposes no generic API signal telling you exactly when policy handling completed. See [NetworkPolicy and the Pod lifecycle](https://kubernetes.io/docs/concepts/services-networking/network-policies/#pod-lifecycle).

```mermaid
sequenceDiagram
    participant D as Deployment pipeline
    participant A as Kubernetes API
    participant N as Network implementation
    participant P as New Pod
    D->>A: Create NetworkPolicy
    A-->>D: Object accepted
    A-->>N: Deliver policy asynchronously
    D->>A: Create workload
    A->>P: Schedule and start
    Note over N,P: Startup safety depends on policy processing and implementation
    N->>P: Install isolation and allowed paths
```

Provision namespace policies before admitting workloads, and use the network implementation's documented mechanism for denying traffic during initialization. Resource ordering reduces one race; it does not turn API acceptance into an enforcement acknowledgment.

Readiness is not an outbound firewall. Even `PodReadyToStartContainers` describes sandbox and network setup, not acknowledgment that every desired NetworkPolicy has converged. See [Pod readiness to start containers](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-ready-to-start-containers).

## Configure the actual implementation

For Amazon EKS with the Amazon VPC CNI, AWS explicitly documents these startup modes:

| Mode | Initial traffic behavior |
| --- | --- |
| `standard` | Allows traffic until policies are configured for the new Pod |
| `strict` | Starts with default deny, then configures policy permissions |

The setting belongs to the `aws-node` container:

```yaml
env:
  - name: NETWORK_POLICY_ENFORCING_MODE
    value: "strict"
```

Network-policy enforcement must also be enabled; the EKS add-on configuration uses `"enableNetworkPolicy": "true"`. Persist both settings through your installation's supported add-on or infrastructure configuration. This is a node-agent rollout, not a namespace-local toggle. AWS documents the configuration in [policy enforcement at Pod startup](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy-configure.html#cni-network-policy-configure-policy).

Before that rollout, install and validate policies allowing required DNS and bootstrap traffic, including CoreDNS's own dependencies. Account for the actual resolver path, API access where needed, and application dependencies. AWS excludes host-network Pods from this startup default deny. Do not confuse this variable with `POD_SECURITY_GROUP_ENFORCING_MODE`, which configures a [different security-groups feature](https://docs.aws.amazon.com/eks/latest/best-practices/sgpp.html).

Scope matters: the VPC CNI policy feature applies to supported EC2 Linux configurations, not Fargate or Windows. AWS also documents that the VPC CNI network policy agent groups Pods on the same node by namespace and the name prefix before the last hyphen (`-`), so directly created standalone Pods with overlapping prefixes can share rules unexpectedly unless each prefix is unique or workloads are controller-managed. Use controller-managed test workloads and check the current [AWS prerequisites](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy-configure.html#cni-network-policy-prereqs) and [considerations](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html#cni-network-policy-considerations). Other CNIs require their own documented startup controls.

## Test from an init container

Use a disposable IPv4 namespace with no mesh injection. This experiment sends harmless HTTP requests to a target you create. It uses Deployments for both workloads and numeric Pod addresses to keep DNS out of the measurement.

First create the target:

```bash
kubectl create namespace startup-lab
kubectl -n startup-lab create deployment probe-target \
  --image=python:3.13-alpine -- \
  python -m http.server 8080 --bind 0.0.0.0 --directory /tmp
kubectl -n startup-lab rollout status deployment/probe-target --timeout=120s
target_ip=$(kubectl -n startup-lab get pods -l app=probe-target \
  -o jsonpath='{.items[0].status.podIP}')
```

Save as `baseline-policy.yaml`. The target accepts the test client; the client's initial egress allow provides a positive control, including when strict mode is enabled.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: target-ingress
  namespace: startup-lab
spec:
  podSelector:
    matchLabels:
      app: probe-target
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: startup-probe
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: probe-egress
  namespace: startup-lab
spec:
  podSelector:
    matchLabels:
      app: startup-probe
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: probe-target
      ports:
        - protocol: TCP
          port: 8080
```

Apply the policy, then generate `probe.yaml` using the target address:

```bash
kubectl apply -f baseline-policy.yaml
cat > probe.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: startup-probe
  namespace: startup-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: startup-probe
  template:
    metadata:
      labels:
        app: startup-probe
    spec:
      initContainers:
        - name: probe
          image: python:3.13-alpine
          env:
            - name: TARGET_IP
              value: "$target_ip"
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
          command:
            - python
            - -u
            - -c
            - |
              import os, time, urllib.request
              opener = urllib.request.build_opener(urllib.request.ProxyHandler({}))
              started = time.monotonic()
              for attempt in range(20):
                  url = ("http://" + os.environ["TARGET_IP"] + ":8080/?pod="
                         + os.environ["POD_NAME"] + "&attempt=" + str(attempt))
                  try:
                      with opener.open(url, timeout=0.5) as response:
                          print(round(time.monotonic() - started, 3), "REACHED", response.status)
                  except OSError as error:
                      print(round(time.monotonic() - started, 3), "FAILED", type(error).__name__)
                  time.sleep(0.05)
              print("FINISHED")
      containers:
        - name: hold
          image: busybox:1.37.0
          command: ["sleep", "3600"]
EOF
kubectl apply -f probe.yaml
kubectl -n startup-lab rollout status deployment/startup-probe --timeout=120s
kubectl -n startup-lab logs deployment/startup-probe -c probe --timestamps
```

Require successful `REACHED 200` baseline observations before continuing. Investigate failures rather than treating an unreachable target as isolation. The helper disables proxies and uses [urllib's bounded requests](https://docs.python.org/3.13/library/urllib.request.html), which close their HTTP connections. Each iteration therefore tests a new connection.

## Remove the allow before recreating the client

```bash
kubectl -n startup-lab patch networkpolicy probe-egress --type=merge \
  -p='{"spec":{"egress":[]}}'

kubectl -n startup-lab exec deployment/startup-probe -c hold -- \
  wget -qO- -T 2 "http://${target_ip}:8080/"
```

Wait for policy convergence, confirm fresh requests from the existing client fail, and inspect the implementation's policy state or verdicts. An immediate restart after the patch would mix policy-update propagation with Pod-startup behavior.

Then create a new Pod through a rollout:

```bash
kubectl -n startup-lab rollout restart deployment/startup-probe
kubectl -n startup-lab rollout status deployment/startup-probe --timeout=120s
probe_pod=$(kubectl -n startup-lab get pods -l app=startup-probe \
  --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].metadata.name}')
kubectl -n startup-lab logs "$probe_pod" -c probe --timestamps
kubectl -n startup-lab logs deployment/probe-target --since=5m
```

Correlate target requests with the new Pod's name. Any `REACHED` result during this denied phase needs investigation: check competing allow policies, node placement, policy convergence, and startup mode.

```mermaid
flowchart TD
    B["Allowed baseline reaches target"] --> D["Remove client egress allow"]
    D --> V["Verify steady-state denial and policy state"]
    V --> N["Roll out a fresh client Pod"]
    N --> I["Inspect init-container and target logs"]
    I --> R{"Any denied-phase request reached target?"}
    R -- Yes --> F["Investigate early access and applicable policies"]
    R -- No --> C["Repeat across relevant node and rollout scenarios"]
```

No finite canary proves that every possible startup interval is closed. Interpreter startup and sampling can miss brief gaps. Repeat across nodes and node-agent upgrades, and retain the implementation's documented guarantee as the foundation. If the target Pod changes, refresh its address and regenerate `probe.yaml` before repeating.

Applications should retry permitted bootstrap connections because allow rules may arrive after isolation. Such retries improve availability; they do not enforce isolation. Keep baseline policies and startup-mode configuration under deployment control, then clean up:

```bash
kubectl delete namespace startup-lab
```
