# How to Fix Kubernetes 1.36 Rejections of Non-Canonical IP Addresses and CIDRs

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Networking, CIDR, Troubleshooting

Description: Diagnose Kubernetes 1.36 IP and CIDR validation failures, correct manifests without changing network intent, and distinguish legacy update allowances from new-object validation.

A manifest that worked before an upgrade can fail because Kubernetes now rejects an ambiguous address representation. In Kubernetes 1.36, `StrictIPCIDRValidation` is beta and enabled by default; it entered alpha in 1.33 with a default of false. The change applies to affected API fields, so identify the field in the rejection before changing a cluster setting. The versioned [feature-gate documentation](https://v1-36.docs.kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) records that transition.

## Start with the actual API response

Check the server version and submit the rendered manifest for server-side validation:

```bash
kubectl version -o yaml
kubectl apply --dry-run=server -f networkpolicy.yaml
```

Use the same context, namespace, and rendered input as the failing deployment. A server dry run sends the request to the API server without persisting it; client-only validation does not establish whether this server will accept the value. The `--validate` option controls schema checking, including unknown or duplicate fields; turning it off does not disable semantic IP/CIDR validation. Authentication, admission policies, and unrelated validation can still reject the request. See the [kubectl apply reference](https://v1-36.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/).

For a NetworkPolicy, an error can point at `spec.ingress[0].from[0].ipBlock.cidr` and report `must not have bits set beyond the prefix length`. Read that path literally: changing a Service address or CNI setting will not repair the CIDR inside this policy.

## Match the representation to the intended network

These examples describe the Kubernetes 1.36 legacy IP/CIDR validators with strict validation enabled and no allowance for an old value:

| Input | Result or repair |
| --- | --- |
| `192.000.002.017` | Rejected for leading zeros. Use `192.0.2.17` after confirming that decimal interpretation is intended. |
| `::ffff:192.0.2.17` | Rejected as IPv4-mapped IPv6. Use the intended IPv4 address, `192.0.2.17`. |
| `192.0.2.0/024` | Rejected for a leading zero in the prefix length; use `/24`. |
| `192.0.2.17/24` | Rejected because host bits are set. Choose `192.0.2.0/24` for the subnet or `192.0.2.17/32` for one address. |
| `2001:DB8:0:0::/64` | Accepted by the legacy validator, with a canonical-format warning; prefer `2001:db8::/64`. |

That last distinction matters. Legacy fields do not reject every noncanonical IPv6 spelling. New fields using the strict `IsValidIP` or `IsValidCIDR` helpers also require canonical spelling. The exact behavior comes from the [v1.36.0 IP/CIDR validators](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/apimachinery/pkg/util/validation/ip.go).

Do not globally remove zeros or silently mask every CIDR. A host address with `/24` leaves the intended scope ambiguous. Python can show both interpretations without modifying a manifest:

```bash
python3 - <<'PY'
import ipaddress

value = ipaddress.ip_interface("192.0.2.17/24")
print("Subnet:", value.network)
print("Single address:", f"{value.ip}/{value.ip.max_prefixlen}")
print("IPv6:", ipaddress.ip_network("2001:DB8:0:0::/64"))
PY
```

This prints `192.0.2.0/24`, `192.0.2.17/32`, and `2001:db8::/64`. Choose according to the access requirement. Python's [ipaddress documentation](https://docs.python.org/3/library/ipaddress.html) distinguishes interface addresses from networks; successful Python parsing alone is not Kubernetes validation.

## Repair a NetworkPolicy at its source

Suppose the intended rule allows a subnet, except for its upper half. Save this as `networkpolicy.yaml`, replacing the documentation addresses, namespace, and pod labels with the intended environment values:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-office-https
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Ingress
  ingress:
    - from:
        - ipBlock:
            cidr: "192.0.2.0/24"
            except:
              - "192.0.2.128/25"
      ports:
        - protocol: TCP
          port: 443
```

Both `cidr` and every `except` entry pass through CIDR validation. Each exception must also be a strict subset of the parent CIDR; fixing its spelling cannot fix an out-of-range exception. The [v1.36.0 NetworkPolicy validation implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/networking/validation/validation.go) checks these separately.

Correct the Helm value, Kustomize input, or application generator that produced the invalid string, then render again. Re-run the server dry run on that exact output. Once it passes, deploy through the usual delivery workflow. NetworkPolicy enforcement still depends on the network plugin, and allowed traffic is additive across applicable policies; API acceptance does not prove the intended connectivity. Test allowed and excluded sources as described in the [NetworkPolicy documentation](https://v1-36.docs.kubernetes.io/docs/concepts/services-networking/network-policies/).

## Explain why an old object can still update

Kubernetes does not automatically rewrite existing stored addresses. In the 1.36 NetworkPolicy update path, validation collects CIDR strings from the old policy and allows those exact strings during the update. An unrelated edit can therefore succeed while creating a new policy containing the same invalid CIDR fails. Newly introduced invalid strings do not acquire that allowance merely because the object already exists.

Inspect the existing object when an update behaves differently from a create:

```bash
kubectl get networkpolicy allow-office-https -n default -o yaml
```

Compare the stored strings with the rendered desired state. Keep the field-specific rules in mind: this NetworkPolicy behavior does not promise identical allowances everywhere, and validation compatibility does not remove immutability restrictions. For example, an invalid immutable Service `clusterIP` does not become freely editable just because its corrected representation looks equivalent. The [KEP's compatibility and non-goal sections](https://www.kubernetes.dev/resources/keps/4858/) explain these limits.

Prefer correcting the generating configuration and verifying the affected requests. Disabling `StrictIPCIDRValidation` changes API-server behavior for affected legacy fields and does not repair the underlying ambiguous data or relax every newer field validator. Any temporary gate change belongs in the control-plane operator's upgrade procedure, with a plan to fix the inputs and re-enable validation.

The examples were checked against the Kubernetes 1.36.0 validation helpers from `k8s.io/apimachinery v0.36.0`, including rejection cases, canonical replacements, legacy IPv6 warnings, and exact-old-value allowances. The Python example ran locally. These checks did not run a Kubernetes API server, admission webhooks, or CNI traffic tests; use the server dry run and connectivity checks in your own environment to complete verification.
