# How to Compare CoreDNS Replicas to Isolate DNS Failures to One Kubernetes Node

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CoreDNS, Troubleshooting

Description: Compare DNS queries from affected and healthy nodes against individual CoreDNS replicas to separate client-node, server-node, and Service-path failures.

DNS works from one application Pod and times out from another. Both use the same DNS Service, and every CoreDNS Pod reports Ready. Restarting the DNS Deployment might temporarily change the symptom, but it also destroys the placement evidence you need.

Build a small comparison matrix instead: two source nodes, every CoreDNS replica, and the normal resolver path. This distinguishes a failure that follows the client node from one that follows a DNS destination.

## Record the actual topology

Use two existing diagnostic Pods with `dig`: one on the affected node and one on a healthy node. Match their namespace, labels, DNS configuration, and relevant network-policy or mesh context. Different policy selection invalidates the control. The examples assume both have a container named `tools`; replace all example identifiers.

```bash
NS=payments
BAD=dns-check-affected
GOOD=dns-check-healthy
CONTAINER=tools

kubectl get pods -n "$NS" "$BAD" "$GOOD" -o wide
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl get service kube-dns -n kube-system -o yaml
kubectl get endpointslices -n kube-system \
  -l kubernetes.io/service-name=kube-dns -o yaml

kubectl exec -n "$NS" "$BAD" -c "$CONTAINER" -- cat /etc/resolv.conf
kubectl exec -n "$NS" "$GOOD" -c "$CONTAINER" -- cat /etc/resolv.conf
```

Confirm the labels and Service name used by your distribution. Record each DNS Pod's name, IP, node, readiness, and restart count. EndpointSlices show Service membership and can include the endpoint's `nodeName`; inspect every slice, including the relevant address family. [DNS debugging](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/) and [EndpointSlice topology](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/).

Check for NodeLocal DNSCache or a mesh DNS proxy. With NodeLocal, the resolver can be a local address; in iptables mode the local agent can also listen on the CoreDNS Service IP. Therefore, querying that Service IP does not always bypass the local cache. Keep it as a distinct matrix column. [NodeLocal DNSCache architecture](https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/).

## Query every destination from both sources

Run this in Bash on your administration machine. Replace `SERVERS` with the DNS Service IP and **all current CoreDNS replica IPs** from the inventory. Add the configured local resolver address when different. Use addresses reachable in the tested IP family, and repeat separately for another family.

Start with a known existing cluster Service name, using your cluster domain and a trailing dot:

```bash
SERVERS='10.96.0.10 10.244.1.12 10.244.2.19'
NAME=kubernetes.default.svc.cluster.local.

for pod in "$BAD" "$GOOD"; do
  for server in $SERVERS; do
    for transport in udp tcp; do
      opts=(+notcp +ignore)
      if [ "$transport" = tcp ]; then opts=(+tcp); fi
      date -u '+%Y-%m-%dT%H:%M:%SZ'
      printf 'source=%s destination=%s transport=%s\n' \
        "$pod" "$server" "$transport"
      kubectl exec -n "$NS" "$pod" -c "$CONTAINER" -- \
        dig "@$server" "$NAME" A +time=2 +tries=1 "${opts[@]}" \
        +noall +comments +answer +stats
    done
  done
done
```

`+ignore` keeps a truncated UDP response from silently becoming a TCP retry; inspect the `tc` flag before interpreting an incomplete answer. The TCP pass tests that transport explicitly. Read the DNS status, answer, responding server, and timing—not merely the command's exit code. These options are documented in the [BIND dig reference](https://bind9.readthedocs.io/en/v9.20.15/manpages.html#dig-dns-lookup-utility). [`kubectl exec`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) runs each query in the selected container.

Repeat a small number of times, then test the failing external name and relevant record type. Keep the question identical across destinations. A cache hit can mask an upstream problem, so record TTLs and compare repeated observations rather than restarting every replica to clear caches.

## Read the pattern before changing anything

These patterns identify the next investigation, not a proven root cause:

| Observation | Investigate next |
| --- | --- |
| Only the affected source fails against every replica | That source node's Pod networking, policy, routing, and DNS interception |
| Both sources fail against one replica IP | That replica, its hosting node, and paths into that node |
| Replica IPs work but the normal resolver or Service path fails | NodeLocal/proxy behavior and Service forwarding on the affected source |
| Only cross-node pairs fail | The network path between nodes, including CNI routing and filtering |
| UDP fails while TCP works | Transport-specific filtering, packet loss, truncation, or connection tracking |
| Internal names work but external names fail on one replica | That replica's forwarding configuration and access to upstream resolvers |

One failing replica does not establish that its entire node is broken. Multiple independent destinations or workloads on that node provide stronger evidence. Likewise, two differently labeled source Pods can produce a policy difference that resembles a node fault.

## Correlate with the selected replica

Read logs from the replica you actually queried, replacing this example name and container:

```bash
kubectl logs -n kube-system coredns-example -c coredns \
  --since=10m --timestamps --prefix
```

[`kubectl logs`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/) preserves Pod attribution with `--prefix`. Query logs exist only if configured. If needed, temporarily enable the CoreDNS `log` plugin through your normal configuration workflow; it can record the query name, type, transport, client address, response code, and duration. Logging adds overhead, so bound the observation window and restore the prior configuration. [CoreDNS log plugin](https://coredns.io/plugins/log/).

A missing log line is not proof that the request never arrived: logging selection, interception, or the wrong replica can explain it. After a targeted fix, repeat the same matrix and the original application lookup. Refresh the inventory if any Pod moved; otherwise you may compare different paths while believing only one setting changed.
