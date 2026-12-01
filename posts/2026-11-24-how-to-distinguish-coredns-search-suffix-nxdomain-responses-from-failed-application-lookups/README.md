# How to Distinguish CoreDNS Search-Suffix NXDOMAIN Responses from Failed Application Lookups

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CoreDNS, DNS, Troubleshooting

Description: Separate expected search-path NXDOMAIN responses from application DNS failures by comparing resolver behavior, full query logs, and the final lookup result.

A CoreDNS log containing `NXDOMAIN` does not necessarily mean an application failed to resolve its destination. One application lookup can produce several DNS questions. A resolver may try names with search suffixes, receive negative answers, and then successfully resolve the intended absolute name.

The useful question is whether the application obtained the address it needed, within its deadline. Investigate the complete lookup sequence before treating every negative DNS response as an outage.

## Start in the affected container

Replace these identifiers with an affected Pod and container:

```bash
NS=production
POD=checkout-example
CONTAINER=app

kubectl exec -n "$NS" "$POD" -c "$CONTAINER" -- cat /etc/resolv.conf
```

A Linux Pod might show:

```text
nameserver 10.96.0.10
search production.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

Kubernetes configures this file from the Pod's DNS settings. Read the actual file: the cluster domain, search list, resolver, or `ndots` value can differ from an example. [Kubernetes Pod DNS configuration](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/).

With a search-aware resolver and this configuration, `api.example.com` has fewer than five dots, so search candidates can be tried before the absolute name. This **illustrative A-query sequence** can end successfully:

| Question name | Response |
| --- | --- |
| `api.example.com.production.svc.cluster.local.` | NXDOMAIN |
| `api.example.com.svc.cluster.local.` | NXDOMAIN |
| `api.example.com.cluster.local.` | NXDOMAIN |
| `api.example.com.` | NOERROR with the expected address |

The first three names are different from the destination. Their absence does not contradict the final answer. Exact ordering and A/AAAA behavior depend on the resolver; this table is not a required packet trace for every runtime.

## Compare expanded and absolute queries

If BIND `dig` is available in that container, substitute a real destination whose expected records you know:

```bash
kubectl exec -n "$NS" "$POD" -c "$CONTAINER" -- \
  dig +search +showsearch api.example.com A

kubectl exec -n "$NS" "$POD" -c "$CONTAINER" -- \
  dig api.example.com. A +noall +comments +answer

kubectl exec -n "$NS" "$POD" -c "$CONTAINER" -- \
  dig api.example.com. AAAA +noall +comments +answer
```

`dig` does not use the search list by default. `+search` enables it, and `+showsearch` displays intermediate results. The trailing dot makes the comparison name absolute. Keep response headers and answers visible; a terse address-only output hides useful distinctions. [BIND dig reference](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility).

Then reproduce the lookup through the application's own runtime or normal request path. A successful `dig` request is a DNS-server check, not proof that a JVM cache, custom resolver, or application deadline behaves identically. If the image lacks tools, use your approved debugging workflow and document that the diagnostic container may use a different resolver implementation.

## Capture the successful responses too

A log configuration restricted to denials can show every unsuccessful search candidate while hiding the successful final query. During a short diagnostic window, add or adjust the following **directive inside the existing matching Corefile server block**, preserving its other plugins:

```text
log . "client={remote} type={type} name={name} rcode={rcode} duration={duration}" {
    class all
}
```

The log plugin supports these fields and writes query logs to standard output. Its `denial` class includes both NXDOMAIN and NODATA; NODATA has response code NOERROR. Consequently, neither a denial-only view nor NOERROR alone establishes that an address was returned. Logging has overhead, so restore the previous setting after collecting the evidence. [CoreDNS log plugin](https://coredns.io/plugins/log/).

Use the normal deployment mechanism for your CoreDNS configuration and verify it was loaded before reproducing the request. Kubernetes documents enabling query logging as a way to check which questions CoreDNS receives. [DNS debugging workflow](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/).

Collect a bounded snapshot across matching replicas:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns \
  --all-containers=true --prefix=true --timestamps=true \
  --since=2m --tail=-1 > coredns-window.log
```

Adjust the namespace and selector for your deployment. Prefixes identify the source Pod/container; timestamps help reconstruct the window. Output from several replicas should not be assumed to be one perfectly ordered stream. [kubectl logs reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/).

## Decide whether there is an application failure

Compare the query name, record type, client, and observation window with the application result. If NodeLocal DNSCache or another forwarding layer sits between the application and CoreDNS, the client address and visible query set can reflect that layer rather than an individual application lookup. [NodeLocal DNSCache architecture](https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/).

Expected search-suffix NXDOMAIN responses followed by the required final answer and a successful application lookup indicate search overhead, not a failed lookup. An NXDOMAIN for the intended absolute name warrants investigating that name, DNS view, or cached negative answer. A timeout or SERVFAIL needs a different diagnosis. A missing AAAA record does not by itself prove failure when the application successfully uses an A record.

Even successful resolution can be too slow. Measure application lookup latency before changing `ndots` or adopting absolute names, then test internal short names as well as external destinations in staging. Keep application DNS failures and latency separate from raw NXDOMAIN counts in monitoring: the latter describe individual DNS responses, not completed application operations.
