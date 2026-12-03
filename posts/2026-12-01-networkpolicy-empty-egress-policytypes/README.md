# NetworkPolicy: Empty Egress Rules and policyTypes Explained

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Network Policies, Networking, Troubleshooting

Description: Understand empty versus omitted egress rules, inspect Kubernetes policyTypes defaults, and verify outbound isolation with a disposable TCP connectivity lab.

You add `egress: []` to a Kubernetes NetworkPolicy and expect outbound connections to stop. They keep working. The missing piece may be `policyTypes`: an empty list of allowed connections does not, by itself, enable isolation in that direction.

This tutorial covers native `networking.k8s.io/v1` NetworkPolicy. CNI-specific policy resources have their own schemas and defaults.

## Separate the direction from its allow rules

`policyTypes` determines which directions the policy isolates. The `ingress` and `egress` lists describe allowed connections within those directions. With `Egress` explicitly selected, omitted `egress` and `egress: []` both supply zero allow rules. The Kubernetes [API reference](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/) documents this separation.

When `policyTypes` is omitted or set to `[]` on creation, Kubernetes starts with `Ingress` and adds `Egress` only when the egress list contains at least one rule. The [defaulting implementation](https://github.com/kubernetes/kubernetes/blob/master/pkg/apis/networking/v1/defaults.go) checks both lists' lengths. An empty egress list therefore behaves like an omitted egress list for this calculation.

```mermaid
flowchart TD
    A[Create a NetworkPolicy] --> B{Any policyTypes entries?}
    B -->|Yes| C[Use the specified directions]
    B -->|No| D[Include Ingress]
    D --> E{Any egress rule entries?}
    E -->|No| F[Ingress only]
    E -->|Yes| G[Ingress and Egress]
```

Assume the policy selects the Pod, no other policies select it, and `ingress` is omitted. The following table describes new TCP connections covered by NetworkPolicy:

| Submitted `policyTypes` | Submitted `egress` | Effective directions | New incoming connections | New outgoing connections |
| --- | --- | --- | --- | --- |
| Omitted | Omitted | Ingress | Denied | Not isolated |
| Omitted | `[]` | Ingress | Denied | Not isolated |
| Omitted | `[{}]` | Ingress, Egress | Denied | All allowed |
| `[Egress]` | Omitted or `[]` | Egress | Not isolated | Denied |
| `[Egress]` | `[{}]` | Egress | Not isolated | All allowed |
| `[Ingress, Egress]` | Omitted or `[]` | Ingress, Egress | Denied | Denied |

`[]` contains zero rules. `[{}]` contains one rule without destination or port restrictions, so it allows every destination and port. Egress isolation is still enabled in that case; the allow rule simply permits everything.

NetworkPolicies combine allowed connections additively. Another selecting policy can allow traffic that this policy does not. Return traffic for an allowed connection is implicitly permitted, so denying new ingress to a client does not prevent replies to its allowed outbound requests. See the [Kubernetes isolation model](https://kubernetes.io/docs/concepts/services-networking/network-policies/#the-two-sorts-of-pod-isolation).

## Inspect creation defaults before testing traffic

Use a disposable IPv4 test cluster with a NetworkPolicy-capable CNI, Linux workers, and permission to create the following resources. Use ordinary Pod networking without sidecar injection. The test namespace should have no automatically generated policies or additional cluster-wide restrictions.

```bash
kubectl create namespace policy-empty-lab
kubectl -n policy-empty-lab get networkpolicy
```

This comparison needs local Python 3 and `kubectl`. Each case submits a fresh object through server dry run:

```bash
for variant in omitted empty explicit allow-all; do
  python3 - "$variant" <<'PY' | kubectl create --dry-run=server -f - \
    -o jsonpath='{.metadata.name}{"\t"}{.spec.policyTypes}{"\n"}'
import json
import sys

variant = sys.argv[1]
spec = {"podSelector": {"matchLabels": {"app": "probe"}}}
if variant != "omitted":
    spec["egress"] = [{}] if variant == "allow-all" else []
if variant == "explicit":
    spec["policyTypes"] = ["Egress"]
print(json.dumps({
    "apiVersion": "networking.k8s.io/v1",
    "kind": "NetworkPolicy",
    "metadata": {
        "name": "check-" + variant,
        "namespace": "policy-empty-lab"
    },
    "spec": spec
}))
PY
done
```

Compare the returned directions with the table. [Server dry run](https://kubernetes.io/docs/reference/using-api/api-concepts/#dry-run) performs defaulting, admission, and validation without persisting the objects. Admission can mutate or reject them; inspect any unexpected result rather than assuming the local YAML is the final object.

Use creation for this comparison. Editing an existing policy can retain its previously defaulted `policyTypes`, even when your edited source does not spell that field out. Always inspect the stored object when troubleshooting an update.

## Prove the difference with fresh TCP connections

Create a listener and a separate client as Deployments. The [Python HTTP server](https://docs.python.org/3.13/library/http.server.html) provides a disposable TCP listener, not a production service.

```bash
kubectl -n policy-empty-lab create deployment target \
  --image=python:3.13-alpine -- \
  python -m http.server 8080 --bind 0.0.0.0 --directory /tmp

kubectl -n policy-empty-lab create deployment probe \
  --image=python:3.13-alpine -- \
  python -c 'import time; time.sleep(86400)'

kubectl -n policy-empty-lab rollout status deployment/target --timeout=120s
kubectl -n policy-empty-lab rollout status deployment/probe --timeout=120s

target_ip=$(kubectl -n policy-empty-lab get pod -l app=target \
  -o jsonpath='{.items[0].status.podIP}')

probe() {
  kubectl -n policy-empty-lab exec deployment/probe -- python -c '
import socket
import sys
try:
    with socket.create_connection((sys.argv[1], 8080), timeout=3):
        print("TCP connect succeeded")
except OSError as exc:
    print("TCP connect failed:", exc)
    sys.exit(1)
' "$target_ip"
}

probe
```

Require a successful baseline before continuing. Each invocation opens and closes a new socket using Python's [connection helper](https://docs.python.org/3.13/library/socket.html#socket.create_connection). The literal Pod IP removes DNS and Service translation from this experiment. If the target Pod is replaced, refresh `target_ip`.

Now create the ambiguous policy:

```bash
kubectl create -f - <<'YAML'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: outbound-test
  namespace: policy-empty-lab
spec:
  podSelector:
    matchLabels:
      app: probe
  egress: []
YAML

kubectl -n policy-empty-lab get networkpolicy outbound-test -o yaml
probe
```

The stored `policyTypes` should contain only `Ingress`, and the outbound probe should still succeed. The target is not selected by this policy.

```mermaid
flowchart LR
    X[Another Pod] -. New inbound connection denied .-> P[Probe Pod]
    P -->|New outbound TCP connection allowed| T[Target Pod port 8080]
    T -->|Reply traffic allowed| P
```

Change the direction explicitly:

```bash
kubectl -n policy-empty-lab patch networkpolicy outbound-test \
  --type=merge -p '{"spec":{"policyTypes":["Egress"],"egress":[]}}'

kubectl -n policy-empty-lab get networkpolicy outbound-test -o yaml
probe || true
```

After the CNI processes the change, fresh TCP connections should fail. `|| true` lets an interactive shell continue after this expected failure; read the probe's printed result. Policy propagation is asynchronous, and established connections have implementation-dependent behavior. Repeat fresh probes and use your CNI's enforcement diagnostics if results do not settle. These limitations are documented under [Pod lifecycle](https://kubernetes.io/docs/concepts/services-networking/network-policies/#pod-lifecycle) and [NetworkPolicy's impact on existing connections](https://kubernetes.io/docs/concepts/services-networking/network-policies/#networkpolicy-s-impact-on-existing-connections).

Finally, test the difference between an empty list and an empty rule:

```bash
kubectl -n policy-empty-lab patch networkpolicy outbound-test \
  --type=merge -p '{"spec":{"egress":[{}]}}'

probe
```

After convergence, the same connection should succeed again. If it does not, check the target listener and other enforcement layers before blaming empty-list semantics.

## Make the production intent explicit

For default-deny egress, specify `policyTypes: [Egress]` and supply no egress allow rules. Add separate, narrowly scoped allowances for DNS and required dependencies before rolling out affected applications. Review every selecting policy: a broad `[{}]` allowance elsewhere defeats the intended restriction.

Inspect the rendered manifest, the API's stored directions, and fresh allowed and denied connections as separate checks. A successful API request confirms acceptance of the object; it does not confirm that the CNI has finished enforcing it.

Remove only the disposable namespace when finished:

```bash
kubectl delete namespace policy-empty-lab
```
