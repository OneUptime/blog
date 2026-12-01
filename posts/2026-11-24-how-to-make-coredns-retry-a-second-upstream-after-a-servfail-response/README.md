# How to Make CoreDNS Retry a Second Upstream After a SERVFAIL Response

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CoreDNS, Troubleshooting

Description: Configure CoreDNS response-code failover, distinguish it from upstream ordering and health checks, and verify that a SERVFAIL response reaches the second resolver.

Your first DNS resolver answers `SERVFAIL`. The second resolver can answer the same question, but CoreDNS returns the failure immediately. Setting `policy sequential` alone does not solve this: an unsuccessful DNS answer is still a response. You need an explicit response-code retry policy as well as the intended upstream order.

Use this approach when both resolvers are valid destinations for the same names. If one serves private zones and the other serves unrelated public zones, configure domain-specific forwarding instead of treating them as interchangeable backups. Kubernetes documents that arrangement in its [custom DNS configuration guide](https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/#configuration-of-stub-domain-and-upstream-nameserver-using-coredns).

## Check the installed release and active configuration

The `failover` option was introduced in the [CoreDNS 1.13.0 release](https://github.com/coredns/coredns/releases/tag/v1.13.0). That is a feature boundary, not a recommendation to deploy that historical release today. Confirm support in the exact supported build you use, including any vendor packaging.

These commands assume the usual Deployment and ConfigMap names; adjust them for your installation:

```bash
kubectl -n kube-system get deployment coredns \
  -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.image}{"\n"}{end}'
kubectl -n kube-system get configmap coredns \
  -o jsonpath='{.data.Corefile}{"\n"}' > Corefile.before
```

Check the running replicas' image versions too during an upgrade. Find the server block and `forward` directive that match the failing name; a private-zone block can have different settings from the default block. Keep the previous configuration available for rollback.

Do not paste a new directive into an old build and assume a ConfigMap update proves adoption. An unsupported property can fail parsing. When `reload` is enabled, a rejected candidate can leave the old configuration serving requests; inspect each replica's reload messages and behavior. [Reload documentation](https://coredns.io/plugins/reload/).

## Add response-code failover to the existing pool

Replace the example addresses with two approved resolvers. This is a **Corefile fragment** for the existing server block, not a replacement for its Kubernetes, health, or other plugins:

```text
forward . 10.0.0.53 10.0.0.54 {
    policy sequential
    failover SERVFAIL
}
```

The two settings do different jobs. `policy sequential` orders eligible upstreams; `failover SERVFAIL` allows a matching response to advance to another upstream. Health state can still make CoreDNS skip an unavailable resolver. The [forward plugin reference](https://coredns.io/plugins/forward/) documents the syntax and default retry behavior.

Do not substitute `max_fails` for this setting. That option controls failed upstream health checks. Receiving `SERVFAIL` does not itself mean the DNS transport is broken, and a health-check response can establish reachability without providing a useful application answer.

Also distinguish `failover` from `next`. `failover` tries another upstream in this pool; `next` passes a matching response to a subsequent `forward` handler in the plugin chain. Adding `next SERVFAIL` to a single pool is not the same configuration. The [versioned forward implementation](https://github.com/coredns/coredns/blob/v1.13.0/plugin/forward/forward.go) shows those separate paths.

Start with the response code you intend to retry. With only `SERVFAIL` configured, an `NXDOMAIN` answer does not trigger this response-code retry. Do not broaden the policy just to hide inconsistent zone data or access-control decisions between resolvers.

## Prove the behavior with controlled upstream responses

Use a staging canary running the target CoreDNS build and two controlled DNS upstreams. Keep both reachable and configure the first to return `SERVFAIL` for one known test name while the second returns its expected address. Observe that name in the upstreams' query logs; unrelated health-check traffic is not evidence that the application query reached the second resolver.

From the relevant diagnostic network context, compare each upstream with the canary. The examples use plain DNS on port 53; replace the addresses and test name:

```bash
DNS_FIRST=10.0.0.53
DNS_SECOND=10.0.0.54
DNS_CANARY=10.244.2.15
TARGET=failover-test.example.internal.

for resolver in "$DNS_FIRST" "$DNS_SECOND" "$DNS_CANARY"; do
  dig @"$resolver" "$TARGET" A \
    +time=10 +tries=1 +noall +comments +answer +stats
done
```

Keep the response code, answer, server address, and query time. A short address-only output hides the distinction between an error and an empty answer. The trailing dot avoids search-suffix expansion. These are bounded diagnostic timeouts, not proposed application settings. [dig reference](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility).

Run this small matrix with cold responses:

| First upstream | Second upstream | What to verify |
| --- | --- | --- |
| `SERVFAIL` | Expected address | Without `failover`, failure; with it, the expected address and a matching second-upstream query |
| Expected address | Any response | No unnecessary second-upstream query for that name |
| `NXDOMAIN` | Expected address | No SERVFAIL-policy retry merely because the name is absent |
| `SERVFAIL` | `SERVFAIL` | Failure remains visible; record client latency and the installed build's retry behavior |

A warm cache can bypass forwarding entirely, and cached failures can obscure recovery. Prepare the canary without response caching before the experiment, or wait through its configured cache windows. Do not flush production caches to simplify a test. [Cache behavior](https://coredns.io/plugins/cache/).

After the canary passes, deploy through your normal configuration workflow. Verify every updated replica, then repeat the application's lookup through its normal resolver path. Watch error rates and latency: retries can rescue an answer, but they also add upstream work and cannot repair a resolver pool whose members all fail.
