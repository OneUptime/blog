# Does NetworkPolicy ipBlock Include Cluster Traffic?

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Network Policies, Networking, Troubleshooting

Description: Understand why a broad NetworkPolicy ipBlock behaves differently across network plugins, then test Pod and Service access before relying on CIDR exclusions.

An egress policy allows `0.0.0.0/0`, so you expect it to allow every destination. On one cluster, that includes other Pods. On another, the same YAML permits external traffic but blocks Pod connections.

Both observations are possible. `0.0.0.0/0` describes the entire IPv4 address space, but a network-policy implementation can treat cluster identities differently from CIDR destinations. It also says nothing about IPv6; `::/0` is the corresponding IPv6 range.

Do not read a broad CIDR as “the internet.” Numerically, it also contains private, node, Pod, Service, and link-local IPv4 addresses. Which traffic an `ipBlock` actually matches requires checking the implementation and packet path.

## Compare documented behavior

Google explicitly documents different Pod matching behavior for its two network-policy implementations:

| Implementation | Does a broad `ipBlock` cover ordinary Pod traffic? |
| --- | --- |
| Calico network policy on GKE | Yes; exclude Pod ranges if that is not intended |
| GKE Dataplane V2 | No; use Pod or namespace selectors to allow Pod traffic |
| Upstream Cilium defaults | Intra-cluster Pod and node IPs are excluded by default; configuration can change this |

The GKE distinction comes from its [Pod IP range guidance](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/network-policy#inclusion_of_pod_ip_ranges_in_ipblock_rules). It is a reason to retest policies during a data-plane migration.

Cilium's current documentation also describes `policyCIDRMatchMode`: `pods` and `nodes` enable matching for those respective identity classes. Enabling node matching does not imply enabling Pod matching. Check the documentation and effective configuration for your installed release; managed GKE behavior should be read from GKE's own documentation. See [Cilium NetworkPolicy support](https://docs.cilium.io/en/stable/network/kubernetes/policy/).

```mermaid
flowchart TD
    A["Rule contains 0.0.0.0/0"] --> B{Destination is a Pod IP}
    B --> C[Implementation includes Pod traffic in CIDR matching]
    B --> D[Implementation excludes Pod identities from CIDR matching]
    C --> E[This rule can allow the connection]
    D --> F[An explicit Pod allowance may be needed]
```

## Run a controlled Pod and Service experiment

Use an IPv4 test cluster with NetworkPolicy enforcement and a new namespace. Avoid service mesh injection and `hostNetwork` Pods for this experiment. Cluster-wide policies may still affect the result.

```bash
kubectl create namespace cidr-policy-lab
kubectl run server -n cidr-policy-lab --image=python:3.13-alpine \
  --restart=Never --labels=role=server --port=8080 \
  --command -- python -m http.server 8080 --bind 0.0.0.0 --directory /tmp
kubectl run probe -n cidr-policy-lab --image=busybox:1.37.0 \
  --restart=Never --labels=role=probe --command -- sleep 3600
kubectl expose pod server -n cidr-policy-lab \
  --name=server --port=8080 --target-port=8080
kubectl wait -n cidr-policy-lab --for=condition=Ready pod --all --timeout=120s
```

The [Python HTTP server](https://docs.python.org/3.13/library/http.server.html) is a temporary test listener. Pod readiness without a readiness probe does not prove its listener is ready, so establish successful requests before applying policy:

```bash
server_ip=$(kubectl get pod server -n cidr-policy-lab \
  -o jsonpath='{.status.podIP}')
service_ip=$(kubectl get service server -n cidr-policy-lab \
  -o jsonpath='{.spec.clusterIP}')

kubectl exec -n cidr-policy-lab probe -- \
  wget -qO- -T 3 "http://${server_ip}:8080/"
kubectl exec -n cidr-policy-lab probe -- \
  wget -qO- -T 3 "http://${service_ip}:8080/"
```

If either request fails, first fix the listener, Service endpoints, or existing restrictions. The [Kubernetes Service debugging guide](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/) explains how to separate endpoint failures from Service routing failures.

Save this as `cidr-policy.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: probe-egress
  namespace: cidr-policy-lab
spec:
  podSelector:
    matchLabels:
      role: probe
  policyTypes:
    - Egress
  egress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
      ports:
        - protocol: TCP
          port: 8080
```

```bash
kubectl apply -f cidr-policy.yaml
kubectl describe networkpolicy probe-egress -n cidr-policy-lab
```

Repeat both requests with fresh connections after enforcement converges. Record the network plugin/version, policy configuration, destination IP, destination port, and result. The direct Pod test isolates Pod-address matching; the Service test adds address translation.

As a negative control, temporarily replace this policy's egress list with no allowances:

```bash
kubectl patch networkpolicy probe-egress -n cidr-policy-lab --type=json \
  -p='[{"op":"replace","path":"/spec/egress","value":[]}]'
```

Both requests should then fail under the lab assumptions. If they still work, inspect other policies and enforcement before interpreting the CIDR experiment. Restore the saved policy afterward:

```bash
kubectl apply -f cidr-policy.yaml
```

This tests a specific TCP path. It does not establish a complete isolation boundary or verify every address family.

## Use selectors for intended Pod access

If the probe should reach the server regardless of whether CIDR rules include Pods, add a separate egress peer using its labels. In this fragment, `podSelector` selects Pods in the policy's namespace:

```yaml
egress:
  - to:
      - podSelector:
          matchLabels:
            role: server
    ports:
      - protocol: TCP
        port: 8080
```

Use `namespaceSelector` together with `podSelector` when targeting another namespace. The [NetworkPolicy API](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/) defines these peer-selection rules. Destination ingress must also permit the connection if it is isolated.

## Understand what `except` can and cannot exclude

On an implementation where broad CIDRs include Pod traffic, a rule can exclude the cluster's Pod ranges:

```yaml
ipBlock:
  cidr: 0.0.0.0/0
  except:
    - 10.32.0.0/16
    - 10.48.0.0/16
```

Those are example ranges. Obtain all actual ranges from your cluster and IPAM configuration; additional node pools or address pools can introduce more. Node `spec.podCIDRs` can help with discovery, but do not assume every CNI allocates exclusively from those fields:

```bash
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,POD_CIDRS:.spec.podCIDRs'
```

An exception subtracts addresses from **this CIDR allowance**. It is not a deny rule that overrides other policies. Another matching allowance can still grant access. The exception CIDRs must fall within the parent CIDR, as described by the [IPBlock API](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/).

Excluding only RFC 1918 ranges is not a substitute for discovering Pod ranges. Nor does excluding Pod ranges produce a complete external-only policy: node, Service, metadata, and other internal destinations require separate analysis.

## Inspect the address seen at enforcement

A Service address may be translated to a Pod address before the relevant policy decision. Excluding a Service CIDR therefore does not universally exclude the backend connection. Kubernetes leaves the ordering of address rewriting and policy processing implementation-dependent. See the [NetworkPolicy translation caveats](https://kubernetes.io/docs/concepts/services-networking/network-policies/#behavior-of-to-and-from-selectors).

```mermaid
flowchart LR
    P[Probe Pod] --> S[Service IP]
    S --> T[Service implementation translates destination]
    T --> B[Backend Pod IP]
    E[Enforcement location depends on implementation] -.-> S
    E -.-> B
```

Compare direct Pod, Service, and controlled external endpoint tests, using the actual application protocol. If results differ, inspect CNI flow logs or policy verdicts rather than assuming a timeout proves one specific rule dropped the request. Node-origin traffic and `hostNetwork` workloads have additional exceptions; the ordinary-Pod experiment does not establish their behavior.

Remove the test resources when finished:

```bash
kubectl delete namespace cidr-policy-lab
```

Keep Pod access explicit with selectors, document CIDR exceptions as address inventories that need maintenance, and rerun the experiment when the data plane or its matching configuration changes.
