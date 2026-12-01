# Verify NetworkPolicy endPort Range Enforcement

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Network Policies, Networking, Troubleshooting

Description: Check whether NetworkPolicy port ranges are enforced by validating numeric bounds, checking provider support, and testing allowed and denied destination ports.

Your policy allows TCP ports 8080 through 8082. Kubernetes accepts the YAML, but only 8080 works. Before changing application settings or opening every port, check whether the network-policy implementation supports `endPort`.

The field became stable in Kubernetes 1.25, but API support and network enforcement are separate requirements. Kubernetes documents that an implementation without range support applies only the starting `port`. A successful `kubectl apply` does not establish that all three ports are allowed. See the [Kubernetes 1.25 release announcement](https://kubernetes.io/blog/2022/08/23/kubernetes-v1-25-release/#promoted-endport-in-network-policy-to-stable).

```mermaid
flowchart LR
    Y["Policy: TCP 8080 through 8082"] --> A["API validation and storage"]
    A --> P["Network-policy implementation"]
    P --> S{"Range supported?"}
    S -- Yes --> R["Allow 8080, 8081, and 8082"]
    S -- No --> O["Only starting port 8080 applies"]
```

## Check the resource and numeric bounds

For a native `networking.k8s.io/v1` NetworkPolicy, this is a valid range:

```yaml
ports:
  - protocol: TCP
    port: 8080
    endPort: 8082
```

Both ends are inclusive. `port` must be present and numeric, and `endPort` must be greater than or equal to it. A named value such as `port: web` cannot be combined with `endPort`. Use YAML integers for numeric bounds, rather than quoting them as strings. These rules come from the [NetworkPolicyPort API](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/#NetworkPolicyPort).

Check `apiVersion` and `kind` before copying examples. Cilium's separate `CiliumNetworkPolicy` API uses a string `port` inside `toPorts`; that schema is different from the native resource used here. See [Cilium's Layer 4 policy documentation](https://docs.cilium.io/en/stable/security/policy/layer4/#example-port-ranges).

Inspect the installed environment:

```bash
kubectl version
kubectl explain networkpolicy.spec.egress.ports.endPort
kubectl get daemonsets -A \
  -o 'custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,IMAGES:.spec.template.spec.containers[*].image'
```

The DaemonSet list helps identify network-agent images, but managed platforms may package or hide implementation details. Check the provider's support documentation for the actual cluster version and dataplane.

For example, Google documents that **GKE Dataplane V2 supports these ranges from GKE 1.32 onward**; earlier versions ignore `endPort`. Its troubleshooting instructions also recommend reading the stored object back to check whether the field survived. This is a specific platform limit, not a universal Kubernetes version requirement. See [GKE's port-range troubleshooting guidance](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/dataplane-v2#port_ranges_for_network_policies_dont_take_effect).

## Create listeners on both sides of the boundary

A failed connection to an unused port proves little. This lab deliberately listens on 8079, 8080, 8081, 8082, and 8083 before applying policy.

Use an IPv4 Linux test cluster with NetworkPolicy enforcement, a new namespace, ordinary Pods, and no service-mesh injection. Cluster-wide policies may still affect the experiment. The server uses Python's [HTTP server classes](https://docs.python.org/3.13/library/http.server.html) for a disposable test, not production traffic.

Save as `lab.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: range-server
  labels:
    app: range-server
spec:
  containers:
    - name: server
      image: python:3.13-alpine
      command:
        - python
        - -u
        - -c
        - |
          import threading
          from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

          class Handler(BaseHTTPRequestHandler):
              def do_GET(self):
                  self.send_response(200)
                  self.end_headers()
                  self.wfile.write(b"ok\n")

          servers = [
              ThreadingHTTPServer(("0.0.0.0", port), Handler)
              for port in range(8079, 8084)
          ]
          for server in servers:
              threading.Thread(target=server.serve_forever, daemon=True).start()
          threading.Event().wait()
      readinessProbe:
        httpGet:
          path: /
          port: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: range-client
  labels:
    app: range-client
spec:
  containers:
    - name: client
      image: busybox:1.37.0
      command: ["sleep", "3600"]
```

Create the Pods and define a reusable test:

```bash
kubectl create namespace endport-lab
kubectl -n endport-lab apply -f lab.yaml
kubectl -n endport-lab wait pods --all --for=condition=Ready --timeout=120s

probe_ports() {
  server_ip=$(kubectl -n endport-lab get pod range-server \
    -o jsonpath='{.status.podIP}')
  for test_port in 8079 8080 8081 8082 8083; do
    printf '%s: ' "$test_port"
    if kubectl -n endport-lab exec range-client -- \
      wget -qO- -T 3 "http://${server_ip}:${test_port}/" >/dev/null; then
      printf 'reachable\n'
    else
      printf 'request failed\n'
    fi
  done
}
probe_ports
```

All five ports must work before proceeding. Each test opens a fresh TCP connection to the Pod IP, avoiding DNS and Service translation. If any baseline request fails, fix that problem first.

## Apply the range and read it back

Save as `allow-range.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-range
  namespace: endport-lab
spec:
  podSelector:
    matchLabels:
      app: range-client
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: range-server
      ports:
        - protocol: TCP
          port: 8080
          endPort: 8082
```

```bash
kubectl apply --dry-run=server -f allow-range.yaml
kubectl apply -f allow-range.yaml
kubectl -n endport-lab get networkpolicy allow-range -o yaml
probe_ports
```

Confirm the stored policy contains both numeric fields. Readback establishes what Kubernetes stored; the connection tests establish behavior on this traffic path. Allow time for policy convergence and repeat fresh requests before drawing conclusions.

| Destination port | Before policy | Correct range enforcement | Starting port only |
| --- | --- | --- | --- |
| 8079 | Reachable | Blocked | Blocked |
| 8080 | Reachable | Reachable | Reachable |
| 8081 | Reachable | Reachable | Blocked |
| 8082 | Reachable | Reachable | Blocked |
| 8083 | Reachable | Blocked | Blocked |

These are expected outcomes, not captured output. Testing the interior port catches implementations that mishandle ranges, while testing immediately outside both boundaries catches accidentally broad rules.

## Interpret failures without broadening access

```mermaid
flowchart TD
    T["Repeat five-port test after convergence"] --> R{"Observed pattern"}
    R -- "Only 8080 works" --> E["Check stored endPort and implementation support"]
    R -- "All five work" --> A["Check selected client, other allows, and enforcement"]
    R -- "All five fail" --> B["Check listener, destination selection, and other policies"]
    R -- "Only 8080 through 8082 work" --> V["Range boundaries behave as intended"]
```

NetworkPolicy allows are additive. Another policy permitting all client egress can invalidate the negative tests. In a real application path, destination ingress restrictions must also allow the connection; this lab leaves server ingress unrestricted. These semantics are explained in the [Kubernetes NetworkPolicy guide](https://kubernetes.io/docs/concepts/services-networking/network-policies/#the-two-sorts-of-pod-isolation).

For a small range, compare explicit numeric ports while preserving the same destination selector. This patch replaces the range in the existing lab policy:

```bash
kubectl -n endport-lab patch networkpolicy allow-range --type=json \
  -p='[{"op":"replace","path":"/spec/egress/0/ports","value":[{"protocol":"TCP","port":8080},{"protocol":"TCP","port":8081},{"protocol":"TCP","port":8082}]}]'
probe_ports
```

If individual ports work but the range did not, that supports investigating range handling. Confirm the cause with the network agent's policy verdicts or logs; a timeout alone cannot identify the component that dropped traffic.

For production, commit the explicit-port workaround to your configuration or move to a supported implementation release, then rerun both allowed and denied tests. Avoid replacing a narrow range with an unrestricted `ports` rule. This TCP experiment also does not establish UDP or SCTP behavior; test the protocol your application actually uses.

Clean up the lab:

```bash
kubectl delete namespace endport-lab
```
