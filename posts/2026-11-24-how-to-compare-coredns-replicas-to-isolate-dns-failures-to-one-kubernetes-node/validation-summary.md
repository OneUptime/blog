# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, CoreDNS, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/
- https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/
- https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/
- https://bind9.readthedocs.io/en/v9.20.15/manpages.html#dig-dns-lookup-utility
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/
- https://coredns.io/plugins/log/

## Review and checks

- Independently read the complete README and official references. Confirmed Service/EndpointSlice inventory, nodeName and address-family details, NodeLocal iptables-mode Service-IP interception, kubectl exec/log flags, dig transport/response-display flags, and CoreDNS log fields.
- All three exact Bash blocks passed bash -n in a separate review fixture directory.
- Reviewed and independently reran the local DNS transport fixture with DiG 9.10.6: +notcp +ignore kept a truncated response on UDP; +tcp obtained a complete response; the +noignore control retried via TCP.
- Confirmed title matches scope, tags exist in Tags.md, code fences are balanced, README is the only file in its post directory, and the final hash matches the writer hash.
- Confirmed diagnostic matrix patterns are presented as investigation leads, not proof of node failure; explicit controls address policy context, replica placement, cache hits, and missing query logs.
- Three Bash blocks passed bash -n.
- Local UDP/TCP DNS fixture with DiG 9.10.6 confirmed that +notcp +ignore preserves a truncated UDP response without TCP retry; explicit +tcp returned a complete answer; the +noignore control retried over TCP.
- Verified all article tags exist in Tags.md, exact scoped title, and balanced code fences.
- Read official references for EndpointSlice node topology, NodeLocal Service-IP interception, kubectl exec/log flags, dig transport flags, and CoreDNS query logging.

## Limitations

- No live Kubernetes, CoreDNS, CNI, NodeLocal, Service-forwarding, or node-failure experiment was performed.
- kubectl commands were documentation- and syntax-reviewed, not executed against a cluster.
- Transport behavior was tested using local fixture DNS responses, not a deployed CoreDNS process.
- No live Kubernetes, CoreDNS, CNI, service forwarding, or node fault experiment performed.
- Bash syntax and real dig transport behavior checked locally; kubectl commands are documentation-reviewed and were not run against a cluster.
- Diagnostic matrix patterns are explicitly leads for investigation, not proof of a specific root cause.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `6c09b36f18ad1e9abcb0b69ce53f3d6f78adac4d77e09a894a0098ea5d67b340`
