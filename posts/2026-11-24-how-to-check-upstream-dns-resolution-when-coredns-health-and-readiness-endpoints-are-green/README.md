# How to Check Upstream DNS Resolution When CoreDNS Health and Readiness Endpoints Are Green

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CoreDNS, Troubleshooting

Description: Separate CoreDNS process readiness from successful upstream DNS answers, then compare the same replica, query, and network path to locate resolution failures.

An application cannot resolve its API hostname, yet CoreDNS answers `OK` on both HTTP endpoints. That is possible without a broken probe: those endpoints do not perform the application's DNS lookup. Start by recording exactly what succeeded, then test the name, record type, and forwarding path that failed.

## Understand what green means

The [`health` plugin](https://coredns.io/plugins/health/) reports process health through `/health`, normally on port 8080. Its self-check measures the local HTTP endpoint; it does not prove that a recursive resolver can answer a particular name.

The [`ready` plugin](https://coredns.io/plugins/ready/) combines readiness signals from participating plugins, normally on port 8181. Its default `until-ready` mode stops checking a plugin after it reports ready. `monitor continuously` rechecks those signals, but does not turn them into application-specific DNS queries. For example, the [Kubernetes plugin](https://coredns.io/plugins/kubernetes/#ready) reports readiness after API synchronization; that is a different dependency from external DNS forwarding.

Even the forwarder's own health checks answer a narrower question. The [`forward` plugin](https://coredns.io/plugins/forward/) starts checks after an exchange error and normally asks for `. IN NS`. A DNS response such as `SERVFAIL` or `REFUSED` still demonstrates a reachable upstream for this mechanism. Changing the health-check name does not make its success criteria require a useful application answer.

Keep these signals, but add a DNS test with a known expected result.

## Pin the HTTP observation to one replica

Replace the example Pod name and inspect the Corefile actually configured for that deployment. These commands assume the usual ConfigMap name and HTTP ports; adjust them to the installation:

```bash
NS=kube-system
POD=coredns-example

kubectl -n "$NS" get pod "$POD" -o wide
kubectl -n "$NS" get configmap coredns   -o jsonpath='{.data.Corefile}{"\n"}'
kubectl -n "$NS" port-forward "pod/$POD" 18080:8080 18181:8181
```

Leave the port-forward running. In another terminal:

```bash
curl --fail --silent --show-error --max-time 2   --write-out '\nhttp=%{http_code}\n' http://127.0.0.1:18080/health
curl --fail --silent --show-error --max-time 2   --write-out '\nhttp=%{http_code}\n' http://127.0.0.1:18181/ready
```

Using a named Pod avoids comparing one replica's health with another replica's DNS response. This administrative tunnel tests the HTTP endpoints, not the application's network path. Stop it with Ctrl-C when finished. [Port-forward reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/).

## Query the failing name through that replica

From the affected application Pod, or an approved diagnostic container with the same relevant network conditions, run `dig`. Copy the chosen CoreDNS Pod IP into this shell; replace the example hostname with the actual failing name and use your cluster domain:

```bash
DNS_IP=10.244.2.15
TARGET=api.example.net.

# Cluster-local control, normally handled by the Kubernetes plugin.
dig @"$DNS_IP" kubernetes.default.svc.cluster.local. A   +time=2 +tries=1 +noall +comments +answer +stats

# Actual name and record types used by the application.
dig @"$DNS_IP" "$TARGET" A   +time=2 +tries=1 +noall +comments +answer +stats
dig @"$DNS_IP" "$TARGET" AAAA   +time=2 +tries=1 +noall +comments +answer +stats
```

The trailing dot removes search-suffix expansion from this comparison. Keep the response code, answers, and elapsed query time rather than using only `+short`. A `NOERROR` reply without the requested address is not equivalent to a usable address; determine whether that record type should exist. Repeat through the Pod's normally configured resolver afterward to include Service or NodeLocal DNSCache behavior. [dig options](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility) and [Kubernetes DNS diagnostics](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/).

## Compare the configured upstreams

Find the server block and `forward` rule that match the failing name. A split-DNS zone may use different resolvers from the default rule. If the rule reads `/etc/resolv.conf`, inspect the file visible to the CoreDNS process, not an unrelated application's file.

For **plain DNS on port 53**, repeat the same query against each configured upstream from the CoreDNS Pod's network context using your approved diagnostic tooling:

```bash
UPSTREAM_IP=10.0.0.53
TARGET=api.example.net.

dig @"$UPSTREAM_IP" "$TARGET" A   +time=2 +tries=1 +noall +comments +answer +stats
dig @"$UPSTREAM_IP" "$TARGET" A +tcp   +time=2 +tries=1 +noall +comments +answer +stats
```

A separate diagnostic Pod may have different egress permissions or resolver access controls. Treat its result accordingly. For TLS or HTTPS forwarding, test the configured transport, certificate name, and endpoint with a compatible client; a plain UDP query is not the same experiment. Do not substitute a public resolver for a private zone and call the result equivalent.

| Result | Next investigation |
| --- | --- |
| Cluster-local answer works; forwarded name fails | Matching forward rule, upstream answers, or outbound transport |
| Same query fails directly at every intended upstream | Upstream recursion, zone data, access controls, or reachability |
| Upstreams answer correctly; chosen CoreDNS replica fails | Effective configuration, cache state, plugin processing, and replica logs |
| Direct replica works; normal resolver path fails | Service routing, NodeLocal DNSCache, or the client resolver path |

These comparisons narrow the search; they do not identify a root cause by themselves.

## Account for caching before declaring recovery

A warm answer may conceal an upstream outage. Conversely, cached failures can briefly outlast recovery. Inspect the configured [`cache` settings](https://coredns.io/plugins/cache/), including failure caching and `serve_stale`, and repeat after the relevant windows. For a controlled staging test, a separate canary without response caching can isolate forwarding; do not flush production caches merely to make a test clearer.

Finish by repeating the actual application lookup through its normal resolver and checking the expected record type and answer. Keep HTTP process checks alongside a bounded synthetic DNS query. That combination distinguishes a running DNS process from a DNS service that can resolve the names your application needs.
