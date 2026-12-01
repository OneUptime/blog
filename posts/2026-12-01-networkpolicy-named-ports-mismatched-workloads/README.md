# Fix Named-Port NetworkPolicy Rules That Match Only Some Pods

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Network Policies, Networking, Troubleshooting

Description: Diagnose named-port NetworkPolicy failures by comparing Pod port declarations, testing real listeners, and checking the network plugin's installed version.

Two Deployments listen on TCP 8080. Both have the labels selected by your NetworkPolicy. One accepts requests; the other times out. The difference can be a single field: one Pod declares `name: web`, while the other declares `name: http`.

A named port is a reference to Pod metadata. The network plugin must resolve that reference before enforcing the rule. Checking the listener alone misses half the problem.

## Understand which port the policy names

In a standard `networking.k8s.io/v1` NetworkPolicy, `port: web` means a named **Pod port**. An ingress rule resolves it on the destination Pods selected by the policy. An egress rule describes destination ports too; it does not name the client's ephemeral source port. Protocol also matters: `TCP` and `UDP` are different matches. See the [NetworkPolicy API reference](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/).

```mermaid
flowchart LR
    P["Ingress rule: TCP / web"] --> A["Pod A: web = TCP 8080"]
    P --> B["Pod B: http = TCP 8080"]
    A --> Y["Named-port match for TCP 8080"]
    B --> N["No web declaration to match"]
```

Container port declarations describe endpoints; they do not start a server. Conversely, an application can listen on a port absent from `containers[].ports`. A named rule needs the declaration, while actual connectivity still needs a listener. Port names must be unique within a Pod. These constraints are documented in the [Pod API](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/#ContainerPort).

A Service's `spec.ports[].name` does not create a Pod port name. A Service can use a named `targetPort` to refer to a container port, but its own port name is a separate field. Inspect the Pods behind the Service, as described in the [Service documentation](https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports).

## Reproduce the mismatch with two Deployments

Use a disposable namespace on an IPv4 Linux cluster with NetworkPolicy enforcement. Avoid sidecar injection and host networking. Cluster-wide policies can still affect these tests. The example uses Python's [HTTP test server](https://docs.python.org/3.13/library/http.server.html), which is unsuitable for production serving.

Save this as `lab.yaml`. Both servers listen on 8080; only their port names differ.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-a
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api-a
  template:
    metadata:
      labels:
        app: api-a
        role: api
    spec:
      containers:
        - name: server
          image: python:3.13-alpine
          command: ["python", "-m", "http.server", "8080", "--bind", "0.0.0.0", "--directory", "/tmp"]
          ports:
            - name: web
              containerPort: 8080
              protocol: TCP
          readinessProbe:
            tcpSocket:
              port: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-b
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api-b
  template:
    metadata:
      labels:
        app: api-b
        role: api
    spec:
      containers:
        - name: server
          image: python:3.13-alpine
          command: ["python", "-m", "http.server", "8080", "--bind", "0.0.0.0", "--directory", "/tmp"]
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          readinessProbe:
            tcpSocket:
              port: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: probe
  labels:
    access: allowed
spec:
  containers:
    - name: client
      image: busybox:1.37.0
      command: ["sleep", "3600"]
```

Create the resources, then establish a working baseline:

```bash
kubectl create namespace named-port-lab
kubectl -n named-port-lab apply -f lab.yaml
kubectl -n named-port-lab rollout status deployment/api-a --timeout=120s
kubectl -n named-port-lab rollout status deployment/api-b --timeout=120s
kubectl -n named-port-lab wait pod/probe --for=condition=Ready --timeout=120s

probe_backends() {
  for backend in api-a api-b; do
    backend_ip=$(kubectl -n named-port-lab get pods -l "app=$backend" \
      --sort-by=.metadata.creationTimestamp \
      -o jsonpath='{.items[-1].status.podIP}')
    printf '%s: ' "$backend"
    if kubectl -n named-port-lab exec probe -- \
      wget -qO- -T 3 "http://${backend_ip}:8080/" >/dev/null; then
      printf 'reachable\n'
    else
      printf 'request failed\n'
    fi
  done
}
probe_backends
```

Both requests should work before continuing. Each invocation opens fresh connections and fetches the newest Pod's IP after rollout completion, avoiding DNS and Service translation during this experiment.

## Apply the named-port rule

Save as `allow-web.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web
  namespace: named-port-lab
spec:
  podSelector:
    matchLabels:
      role: api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              access: allowed
      ports:
        - protocol: TCP
          port: web
```

```bash
kubectl apply -f allow-web.yaml
probe_backends
```

After policy convergence, expect `api-a` to remain reachable and `api-b` to fail. This policy isolates ingress to both servers; the client remains unrestricted for egress in this lab. If an existing client egress policy applies in your real namespace, it must also allow the connection. Standard policies are additive, so another broad ingress allow can hide the mismatch. See [Kubernetes policy isolation and combination rules](https://kubernetes.io/docs/concepts/services-networking/network-policies/#the-two-sorts-of-pod-isolation).

Inspect the actual Pods, including every container:

```bash
kubectl -n named-port-lab get pods -l role=api \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{range .spec.containers[*]}{"  "}{.name}{": "}{range .ports[*]}{.name}{"="}{.containerPort}{"/"}{.protocol}{" "}{end}{"\n"}{end}{end}'
```

For production troubleshooting, also compare the live Deployment templates, rollout revisions, and application listener configuration. An old ReplicaSet can leave differently named ports running during a rollout.

## Correct the declaration and verify the boundary

Pod container ports cannot be edited in place. Change the Deployment's Pod template so Kubernetes replaces the Pods through a [Deployment rollout](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment):

```bash
kubectl -n named-port-lab patch deployment api-b --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/ports/0/name","value":"web"}]'
kubectl -n named-port-lab rollout status deployment/api-b --timeout=120s
probe_backends

# Negative control: the same client should now be unauthorized.
kubectl -n named-port-lab label pod probe access=denied --overwrite
probe_backends

# Restore the allowed identity and confirm connectivity returns.
kubectl -n named-port-lab label pod probe access=allowed --overwrite
probe_backends
```

Wait for policy updates to converge before interpreting each result. Update `lab.yaml` too if you intend to reapply it; otherwise it restores the original mismatch.

| Test stage | api-a | api-b |
| --- | --- | --- |
| Before policy | Reachable | Reachable |
| Named policy, original declarations | Reachable | Blocked |
| Both declare `web`, allowed client | Reachable | Reachable |
| Client label changed to `denied` | Blocked | Blocked |

These are expected results, not captured cluster output. A timeout alone does not identify the dropping component; compare the baseline and network-plugin flow verdicts.

## Separate configuration mistakes from plugin limitations

```mermaid
flowchart TD
    A["Named-port request fails"] --> B{"Numeric-port baseline works?"}
    B -- No --> C["Check listener, routing, and both policy directions"]
    B -- Yes --> D{"Destination declares matching name and protocol?"}
    D -- No --> E["Correct the workload template and roll out"]
    D -- Yes --> F["Inspect installed CNI version and named-port resolution"]
    E --> G["Retest allowed and denied clients"]
    F --> G
```

In this disposable lab, temporarily replace `port: web` with numeric `port: 8080` in the same policy to compare behavior. Keep the selectors unchanged. Creating an extra permissive policy would obscure what the named rule does.

Check ingress and egress separately. For example, [Microsoft's AKS migration guidance](https://learn.microsoft.com/en-us/azure/aks/migrate-from-npm-to-cilium-network-policy#networkpolicy-with-named-ports) documents Cilium failures when a name maps to different numbers. The linked [upstream issue](https://github.com/cilium/cilium/issues/30003) identifies an **egress** resolution problem and was closed after a fix merged on March 12, 2026. Check your installed release and vendor backports before assuming that historical limitation still applies.

Different numbers behind one name are a legitimate abstraction; [Calico's named-port documentation](https://docs.tigera.io/calico/latest/reference/resources/networkpolicy#named-ports) explicitly describes per-endpoint mappings. Where your deployed implementation cannot handle the mapping, use destination-specific numeric rules while planning a supported upgrade. Keep each destination selector paired with its required port instead of allowing every backend every port.

Remove the disposable resources when finished:

```bash
kubectl delete namespace named-port-lab
```

Before promoting the fix, retain both checks: an authorized client reaches each intended backend, and an unauthorized client cannot. That verifies the port-name correction without quietly broadening access.
