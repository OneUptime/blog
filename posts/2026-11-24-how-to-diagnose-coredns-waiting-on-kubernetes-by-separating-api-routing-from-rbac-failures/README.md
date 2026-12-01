# How to Diagnose CoreDNS Waiting on Kubernetes by Separating API Routing from RBAC Failures

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CoreDNS, Troubleshooting

Description: Separate CoreDNS API connectivity, certificate, authentication, and RBAC problems before changing permissions or restarting DNS.

CoreDNS reporting that it is waiting on Kubernetes does not identify one specific fault. Its Kubernetes plugin needs to synchronize API watches before it has the objects required for service discovery. A blocked connection and a rejected list request can both prevent that synchronization, but they need different fixes.

The plugin normally waits up to five seconds during startup, then serves DNS while synchronization continues. Unsynchronized Kubernetes records can return `SERVFAIL`. Increasing `startup_timeout` changes the waiting window; it does not repair connectivity or permissions. [CoreDNS Kubernetes plugin](https://coredns.io/plugins/kubernetes/).

## Capture one replica's actual failure

These examples use the usual `kube-system` namespace. Replace the Pod and container names with values from your deployment; run the administrative commands against the affected cluster. They require `kubectl` and `jq`.

```bash
NS=kube-system
POD=coredns-example
CONTAINER=coredns

kubectl -n "$NS" get pod "$POD" -o json > coredns-pod.json
jq '{name: .metadata.name, node: .spec.nodeName,
     serviceAccount: .spec.serviceAccountName,
     containers: [.spec.containers[] | {name, image, args}]}' \
       coredns-pod.json

kubectl -n "$NS" logs "$POD" -c "$CONTAINER" \
  --timestamps --since=10m
```

Read the reflector/list/watch errors around the waiting message, including their destination URL, resource, and identity. Collect the same evidence from another replica if only one node is affected. Avoid restarting first: that discards useful state and repeats the initial synchronization requirement. [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/).

| Observed error | Next investigation |
| --- | --- |
| Dial timeout, refused connection, or no route | Pod-to-API transport and Service routing |
| Certificate authority or hostname validation failure | API endpoint identity and CA configuration |
| `Unauthorized` from the API | Credentials, token availability, and authentication |
| `Forbidden` naming CoreDNS' identity and a resource/verb | Authorization for that exact operation |

An unauthenticated diagnostic request returning 403 is different from a CoreDNS reflector error naming its service account.

## Test the network path separately

Inspect the mounted Corefile and deployment configuration to identify the actual API target. The plugin normally uses in-cluster credentials, but `endpoint` or `kubeconfig` can change that. Do not assume your workstation's kubeconfig endpoint is the address CoreDNS uses. [Plugin connection options](https://coredns.io/plugins/kubernetes/).

Use an approved diagnostic container sharing the affected Pod's network namespace if its image lacks tools. Kubernetes documents [ephemeral containers](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/#ephemeral-container) for this situation. A separate debug Pod can have different policies or routing, so label its result accordingly.

From that diagnostic environment, substitute the actual API URL and a trusted cluster CA file:

```bash
API_URL=https://10.96.0.1:443
API_CA=/path/to/cluster-ca.crt

curl --silent --show-error --connect-timeout 3 --max-time 5 \
  --cacert "$API_CA" --output /dev/null \
  --write-out 'HTTP %{http_code}
' "$API_URL/version"
```

This request sends no service-account token. A valid TLS exchange followed by an HTTP response establishes reachability to that endpoint at that moment; it does not prove CoreDNS can list resources. A 401 or 403 is still an HTTP response. A certificate error requires a trust/identity investigation, not a broad RBAC grant. The bounded timeouts and CA option are documented in the [curl manual](https://curl.se/docs/manpage.html).

If the destination is the Kubernetes Service IP, inspect its backing addresses from your administrative terminal:

```bash
kubectl -n default get service kubernetes -o wide
kubectl -n default get endpointslice   -l kubernetes.io/service-name=kubernetes -o yaml
```

Compare the Service path with an approved direct API-endpoint test, preserving the expected TLS identity. If an endpoint is reachable from the same source but the Service IP is not, investigate the Service dataplane, CNI, and applicable policies. If both fail, examine their shared path. These are isolation clues, not proof of a particular component failure.

## Check permissions using the right identity

For in-cluster service-account authentication in a standard cluster-wide deployment, check both list and watch. If CoreDNS uses an explicit kubeconfig or client certificate, investigate that configured identity instead. Include the service account's groups so group-based bindings are represented:

```bash
SA=$(jq -r '.spec.serviceAccountName' coredns-pod.json)
IDENTITY="system:serviceaccount:$NS:$SA"

for resource in services endpoints endpointslices.discovery.k8s.io pods namespaces; do
  for verb in list watch; do
    printf '%s %s: ' "$verb" "$resource"
    kubectl auth can-i "$verb" "$resource" --all-namespaces \
      --as="$IDENTITY" \
      --as-group=system:serviceaccounts \
      --as-group="system:serviceaccounts:$NS" \
      --as-group=system:authenticated
  done
done
```

The caller must be permitted to impersonate this identity and groups. An impersonation error is not a negative CoreDNS authorization result. Service-account names and groups are defined by [Kubernetes authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/); command behavior is documented in [kubectl auth can-i](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/).

This check uses your administrative connection. A `yes` does not validate the Pod's token, CA mount, or network path. For custom scoped installations, match the resources and namespace scope to their actual watches.

Inspect the relevant binding's subjects and `roleRef`, then repair the owning chart or deployment configuration. The standard role is commonly `system:coredns`; its EndpointSlice rule includes:

```yaml
# Fragment within the ClusterRole's rules list
- apiGroups: [discovery.k8s.io]
  resources: [endpointslices]
  verbs: [list, watch]
```

Preserve the other required rules. Kubernetes' [DNS debugging guide](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/#does-coredns-have-sufficient-permissions) lists the standard permissions, including legacy Endpoints. Do not replace the role with this fragment or grant cluster-admin to conceal the failure.

After the targeted fix, confirm reflector errors stop, synchronization completes, and known Service queries succeed through each affected replica and the normal client path. That verifies the original failure rather than merely producing a green permission check.
