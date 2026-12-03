# NetworkPolicy: Service Port or Target Port?

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Network Policies, Networking, Troubleshooting

Description: Debug NetworkPolicy port mismatches by tracing Service ports to backend ports, inspecting EndpointSlices, and testing direct Pod and Service connections.

Your Service listens on port `80`, forwards to port `8080`, and worked until you added a NetworkPolicy allowing port `80`. The application still listens on `8080`; an ingress policy selecting its Pods must allow that backend port.

For ordinary Pod ingress, match the destination Pod's listening port - the number resolved from the Service's `targetPort`. For egress through Service IPs, also check your network plugin's translation and enforcement behavior. Copying the client-facing port into every policy is not a reliable rule.

## Trace the port mapping

Kubernetes Services can map one port to another, and `targetPort` can name a port declared by a container. See the [Service port definitions](https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports).

```mermaid
flowchart LR
    C[Client Pod] -->|Connect to port 80| S[Service virtual IP]
    S -->|Forward to port 8080| P[Backend Pod]
    N[Pod ingress policy allows TCP 8080] -.-> P
```

Keep these three fields separate:

| Field | Example | Meaning |
| --- | --- | --- |
| Service `ports[].port` | `80` | Port clients use with the Service address |
| Service `ports[].targetPort` | `web` | Backend port number or container port name |
| Container `ports[].containerPort` | `8080`, named `web` | Declared Pod port; the application must actually listen there |

A NetworkPolicy port refers to a numeric or named **Pod port**. It does not refer to a Service port by its name. This is specified in the [NetworkPolicy API](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/).

## Build a small test case

Use a disposable namespace on an IPv4 cluster with NetworkPolicy enforcement. This lab assumes ordinary Pod networking, no service mesh injection, and no additional cluster-wide policy affecting the test. It intentionally tests IP addresses so DNS permissions cannot confuse the result.

```bash
kubectl create namespace np-port-lab
```

Save this as `backend.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: backend
  namespace: np-port-lab
  labels:
    role: backend
spec:
  containers:
    - name: http
      image: python:3.13-alpine
      command: ["python", "-m", "http.server", "8080"]
      args: ["--bind", "0.0.0.0", "--directory", "/tmp"]
      ports:
        - name: web
          containerPort: 8080
      readinessProbe:
        tcpSocket:
          port: web
---
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: np-port-lab
spec:
  selector:
    role: backend
  ports:
    - name: http
      port: 80
      targetPort: web
      protocol: TCP
```

Python's [`http.server`](https://docs.python.org/3.13/library/http.server.html) provides the test listener; use your real application server in production.

```bash
kubectl apply -f backend.yaml
kubectl run client -n np-port-lab --image=busybox:1.37.0 \
  --restart=Never --labels=role=client --command -- sleep 3600
kubectl run stranger -n np-port-lab --image=busybox:1.37.0 \
  --restart=Never --labels=role=stranger --command -- sleep 3600
kubectl wait -n np-port-lab --for=condition=Ready pod --all --timeout=120s
```

Inspect the Service and its actual endpoints:

```bash
kubectl get service backend -n np-port-lab -o yaml
kubectl get endpointslice -n np-port-lab \
  -l kubernetes.io/service-name=backend -o yaml
```

The EndpointSlice should contain the backend address and port `8080`. Its port **name** can still be the Service port name `http`; inspect the numeric `port` too. Named targets can resolve to different numbers across backend Pods, so check every relevant slice. The [EndpointSlice documentation](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) explains how endpoints are grouped by port and protocol.

Capture the addresses and establish a working baseline:

```bash
backend_ip=$(kubectl get pod backend -n np-port-lab \
  -o jsonpath='{.status.podIP}')
service_ip=$(kubectl get service backend -n np-port-lab \
  -o jsonpath='{.spec.clusterIP}')

kubectl exec -n np-port-lab client -- \
  wget -qO- -T 3 "http://${backend_ip}:8080/"
kubectl exec -n np-port-lab client -- \
  wget -qO- -T 3 "http://${service_ip}:80/"
```

Both requests should succeed before adding the policy. If they do not, fix the listener, readiness, selectors, or Service routing first. Kubernetes' [Service debugging guide](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/) follows this separation between backend connectivity and Service connectivity.

## Allow the backend port

Save the following as `allow-backend.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client
  namespace: np-port-lab
spec:
  podSelector:
    matchLabels:
      role: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: client
      ports:
        - protocol: TCP
          port: 8080
```

This selects backend Pods and permits TCP `8080` from client Pods in the same namespace. An ingress policy isolates the selected Pods for ingress; no separate default-deny policy is needed for this example. The [Kubernetes policy walkthrough](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/) demonstrates this allow-list behavior.

```bash
kubectl apply -f allow-backend.yaml
kubectl describe networkpolicy allow-client -n np-port-lab
```

Repeat the two client requests. Then test the disallowed client:

```bash
kubectl exec -n np-port-lab stranger -- \
  wget -qO- -T 3 "http://${service_ip}:80/"
```

Expect the allowed client to work and the stranger to fail after policy enforcement has converged. Successful requests from both clients mean this experiment has not demonstrated isolation; check enforcement and other matching policies.

To reproduce the original mistake **only in this lab**, temporarily change the rule to port `80`:

```bash
kubectl patch networkpolicy allow-client -n np-port-lab --type=json \
  -p='[{"op":"replace","path":"/spec/ingress/0/ports/0/port","value":80}]'
```

Repeat the direct Pod and Service requests with fresh connections. Both should now fail under the lab assumptions. Restore the reviewed configuration:

```bash
kubectl apply -f allow-backend.yaml
```

Alternatively, this ingress policy can use `port: web`, matching the container's named port. Using `port: http` would refer to a Pod port named `http`; the Service's port name does not create one.

## Diagnose egress and translation separately

The example leaves client egress unrestricted. If your actual client is egress-isolated, its egress rules must also allow the connection. For a Pod-selector rule targeting this backend, the destination port is `8080` in the usual post-translation path. Tigera documents a concrete [Calico Enterprise port-translation failure](https://docs.tigera.io/calico-enterprise/latest/network-policy/policy-troubleshooting) where a Service's client-facing DNS port differs from the port policy actually sees.

Do not extend that example into a universal rule for every Service-IP or `ipBlock` policy. Kubernetes explicitly leaves the ordering of address rewriting and policy processing dependent on the network plugin, Service implementation, and provider. Inspect your installed implementation's documentation and flow verdicts when these paths behave differently. See [NetworkPolicy behavior around address rewriting](https://kubernetes.io/docs/concepts/services-networking/network-policies/#behavior-of-to-and-from-selectors).

```mermaid
flowchart TD
    A[Fresh request from the affected client] --> B{Direct Pod port works?}
    B -->|No| C[Check listener and both policy directions]
    B -->|Yes| D{Service IP and port work?}
    D -->|No| E[Check EndpointSlices and translation path]
    D -->|Yes| F{Service name works?}
    F -->|No| G[Check DNS resolution and DNS egress]
    F -->|Yes| H[Compare with the original application request]
```

NetworkPolicies are additive, and changes may take time to reach the data plane. Existing connections may also behave differently after a policy update, depending on the plugin. Use new requests and inspect every policy selecting the source and destination. Do not use `kubectl port-forward` as a substitute for the client-to-Service path: it exercises a different route.

When the lab is complete:

```bash
kubectl delete namespace np-port-lab
```

For the production fix, keep a record of the client address and port, the resolved backend address and port, and the policy verdict. Those three observations show exactly which rule needs to change.
