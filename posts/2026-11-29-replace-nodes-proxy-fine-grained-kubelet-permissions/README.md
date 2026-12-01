# How to Replace Broad `nodes/proxy` RBAC with Fine-Grained Kubelet Permissions—and What Still Requires Proxy Access

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Kubelet, RBAC, Kubernetes Security

Description: Replace broad node proxy grants with endpoint-specific kubelet RBAC, verify direct HTTPS access, and identify routes that still need proxy authorization.

---

A monitoring agent that reads kubelet health or Pod inventory should not need permission to reach container execution APIs. Granting only `get` on `nodes/proxy` does not establish that boundary: some streaming operations start with HTTP GET. Kubernetes explicitly warns about this in its [kubelet authorization guidance](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/).

Kubernetes 1.36 makes `KubeletFineGrainedAuthz` stable and locked on. It was alpha in 1.32 and enabled by default in beta from 1.33. The [pinned feature definitions](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go) establish that version boundary. The migration still requires changing client access and removing old grants; upgrading alone does not narrow existing permissions.

## Separate the direct and proxied routes

There are two authorization boundaries to distinguish:

| Request route | Identity and authorization |
| --- | --- |
| Client → `https://node:10250/healthz` | Kubelet authenticates the client and, in Webhook mode, submits authorization attributes such as `get nodes/healthz` for that node. |
| Client → API server `/api/v1/nodes/worker-01/proxy/healthz` | The API server first authorizes the client's `get nodes/proxy`. Its subsequent kubelet connection uses the API server's configured kubelet client identity. |

Giving a client `nodes/healthz` does **not** authorize the second URL. A tool that only supports API-server proxy access cannot shed `nodes/proxy` merely by adding finer permissions. It needs a supported direct-kubelet mode or a different collection architecture. The [node proxy implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/registry/core/node/rest/proxy.go) forwards that route through the API server's kubelet transport.

Direct access needs a network route, a trusted kubelet serving certificate, and appropriate client authentication. For bearer tokens, kubelet's authentication webhook must be enabled; authorization must use `Webhook`, not `AlwaysAllow`. Check the effective configuration through the mechanism that manages your nodes. Do not open port 10250 broadly to make the migration work.

## Map the paths the client actually uses

For GET requests, these are the relevant mappings in the [v1.36.0 request-attribute implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/server/auth.go):

| Direct kubelet path | Authorization subresource | Proxy fallback |
| --- | --- | --- |
| `/healthz` and its child paths | `nodes/healthz` | Yes |
| `/pods`, `/runningpods/` and their child paths | `nodes/pods` | Yes |
| `/configz` and its child paths | `nodes/configz` | Yes |
| `/stats/*` | `nodes/stats` | No |
| `/metrics/*` | `nodes/metrics` | No |
| `/logs/*` | `nodes/log` | No |
| `/checkpoint/*`, `/statusz`, `/flagz` | `nodes/checkpoint`, `nodes/statusz`, `nodes/configz`, respectively | No |

This table describes authorization mapping, not a promise that every handler is enabled or supports every HTTP method. In particular, checkpoint operations use their own operation and verb; the table does not turn them into a monitoring permission. Use the exact path spelling: the pinned server's Pod-inventory handler constant is `/runningpods/`, with a lowercase `p`.

For the three new endpoint groups, kubelet first tries the specific subresource, then `nodes/proxy` if the first decision does not allow access. Any allow decision is sufficient; an authorization error returns an error response instead of authorizing the request. The [authorization filter](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/server/server.go) implements that sequence.

Other enabled paths default to `nodes/proxy`, including direct kubelet execution, attach, port-forward, and container-log routes. `nodes/log` applies to the system-log endpoint, not every URL containing the word “log.” Inventory the client's real URLs before choosing its role.

## Create a narrowly scoped canary identity

This example grants only health checks and Pod inventory on the Node object named `worker-01`. Save it as `kubelet-observer.yaml`, replacing the node name with the exact Kubernetes Node name:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: observability
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: kubelet-observer
  namespace: observability
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kubelet-observer
rules:
  - apiGroups: [""]
    resources: ["nodes/healthz", "nodes/pods"]
    resourceNames: ["worker-01"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kubelet-observer
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: kubelet-observer
subjects:
  - kind: ServiceAccount
    name: kubelet-observer
    namespace: observability
```

```bash
kubectl apply -f kubelet-observer.yaml
```

Nodes are cluster-scoped, so this uses a ClusterRoleBinding. The ServiceAccount's namespace does not restrict the kubelet's Pod inventory to that namespace: `nodes/pods` can reveal workloads from every namespace on the authorized node. `resourceNames` restricts the node, not the Pods within it. These distinctions follow the [RBAC resource and binding model](https://v1-36.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/).

Add `nodes/stats` or `nodes/metrics` only if the client's direct requests require them. This role deliberately grants neither Node-object discovery nor configuration, logs, proxy, or write operations. Use a fresh canary identity or confirm that the chosen name has no existing bindings.

Check the intended identity, including its normal ServiceAccount groups, from an administrator context allowed to impersonate them:

```bash
SUBJECT=system:serviceaccount:observability:kubelet-observer
IMPERSONATE=(
  --as="$SUBJECT"
  --as-group=system:serviceaccounts
  --as-group=system:serviceaccounts:observability
  --as-group=system:authenticated
)
kubectl auth can-i get nodes/worker-01 --subresource=healthz "${IMPERSONATE[@]}"
kubectl auth can-i get nodes/worker-01 --subresource=pods "${IMPERSONATE[@]}"
kubectl auth can-i get nodes/worker-01 --subresource=proxy "${IMPERSONATE[@]}"
```

Expected results are `yes`, `yes`, and `no`; `no` has a nonzero exit status. An API or impersonation error is not a successful denial test. These reviews check authorization policy, not TLS reachability or kubelet handler availability. The [can-i reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/) documents named resources and subresources.

## Test a benign direct request

Use Bash and a curl version supporting `--fail-with-body` (7.76.0 or later). Set the hostname to one present in the kubelet serving certificate and use its trusted CA file; that CA may differ from the API server's CA. Run from an approved client network:

```bash
set -euo pipefail
KUBELET_URL=https://worker-01.example.net:10250
KUBELET_CA=./kubelet-serving-ca.pem
umask 077
work=$(mktemp -d)
trap 'rm -rf -- "$work"' EXIT

kubectl -n observability create token kubelet-observer --duration=10m > "$work/token.jwt"
IFS= read -r token < "$work/token.jwt"
printf 'Authorization: Bearer %s\n' "$token" > "$work/auth.header"
unset token

if curl --silent --show-error --fail-with-body \
  --connect-timeout 5 --max-time 15 \
  --cacert "$KUBELET_CA" \
  --header "@$work/auth.header" \
  --output "$work/health.txt" \
  --write-out '%{http_code}\n' \
  "$KUBELET_URL/healthz"; then
  cat "$work/health.txt"
else
  curl_status=$?
  if [ -f "$work/health.txt" ]; then cat "$work/health.txt" >&2; fi
  exit "$curl_status"
fi
```

The expected response is HTTP 200 with a healthy response body. The token is read from a protected header file rather than placed in curl's command-line arguments. The temporary credentials are removed when this shell exits. [curl's option documentation](https://curl.se/docs/manpage.html) covers header files, CA verification, and HTTP error handling.

A TLS error indicates a trust or name problem. A 401 points to authentication, including token validity and audience; a 403 points to authorization. A 500 can indicate authorization-service failure or a failing health check, so inspect the body and server logs. Do not use a container execution endpoint as the denial test.

## Remove the broad grant and verify the real agent

Once the canary works, configure the actual agent to use the direct endpoint and the intended credential. Apply the narrow policy to its real identity, then remove its broad proxy grants through the configuration source that owns those bindings.

RBAC permissions are additive. A narrower role cannot cancel `nodes/proxy` granted by another role, a group binding, or a wildcard resource rule. Inspect all applicable ClusterRoleBindings and referenced or aggregated ClusterRoles. Repeat the authorization checks with the real identity and groups after removal, and confirm that an untargeted node is denied when using `resourceNames`.

Account for kubelet's authorization webhook caches before interpreting an immediate retry. The effective authorized and unauthorized cache TTLs determine when changed policy is rechecked; a fresh `kubectl auth can-i` result does not flush the kubelet's cache. Check actual collection after the cache window. The [delegated authentication and authorization setup](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/cmd/kubelet/app/auth.go) wires those cache settings into kubelet.

## Keep proxy access only where the route requires it

API-server node-proxy clients still need `nodes/proxy`. Direct clients of kubelet endpoints that retain the proxy mapping also need it. Keep those identities separate from routine observers and scope node access where practical.

Do not strip permissions from the API server's kubelet client identity just because a monitoring agent no longer needs them. Control-plane operations still depend on that identity's access. Likewise, normal `kubectl logs` and `kubectl exec` use Pod subresource authorization at the API server; they are separate from granting an agent direct kubelet access.

The migration is complete when the actual agent uses the intended route, its required requests work, and its effective policy no longer grants the unwanted proxy capability. Fine-grained permissions provide the boundary only after the old grants are gone.
