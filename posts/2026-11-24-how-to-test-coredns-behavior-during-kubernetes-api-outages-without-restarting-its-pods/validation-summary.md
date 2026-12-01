# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, CoreDNS, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://coredns.io/plugins/kubernetes/
- https://raw.githubusercontent.com/coredns/coredns/v1.14.7/plugin/kubernetes/controller.go
- https://raw.githubusercontent.com/coredns/coredns/v1.14.7/plugin/kubernetes/ready.go
- https://coredns.io/plugins/ready/
- https://coredns.io/plugins/cache/
- https://kubernetes.io/docs/concepts/services-networking/network-policies/
- https://kubernetes.io/docs/concepts/services-networking/service/#externalname
- https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/
- https://github.com/coredns/coredns/blob/v1.14.7/plugin/kubernetes/controller.go
- https://github.com/coredns/coredns/blob/v1.14.7/plugin/kubernetes/ready.go

## Review and checks

- Independently verified v1.14.7 Service/EndpointSlice index lookup and HasSynced-based readiness against official source.
- Verified startup synchronization timeout, response-cache expiration/stale behavior, and ExternalName CNAME semantics against official documentation.
- Verified NetworkPolicy enforcement prerequisite, additive egress rules, same-node exception, and implementation-defined treatment of established connections. Article explicitly requires proving interruption of the existing API watch.
- Two exact Bash blocks passed bash -n.
- Two YAML examples parsed with PyYAML; checked isolated canary selector, Egress-only policy, allowed resolver CIDR and DNS TCP/UDP ports, and ExternalName fields.
- Exact jq process-identity filter passed independent fixtures for absent status, original process with restartCount zero, in-place container restart, and replacement Pod identity.
- Metadata, existing tags, balanced code fences, and README-only post directory verified.
- Two Bash blocks passed bash -n; repeated syntax checks after final prose edits.
- Both YAML examples parsed with PyYAML; asserted canary-only selector, Egress-only policy, DNS-only TCP/UDP ports, and ExternalName Service fields.
- Exact jq identity filter passed three fixtures for missing status, original process, and restarted process; preserved zero restart count and detected changed identity.
- Verified metadata, existing Tags.md entries, balanced fences, and README-only directory.
- Checked Kubernetes plugin v1.14.7 source for watched indexes and synchronization-based readiness; official NetworkPolicy docs explicitly confirm implementation-defined effects on established connections.

## Limitations

- No live Kubernetes, CNI, CoreDNS, API-watch interruption or recovery experiment was run.
- The NetworkPolicy is explicitly illustrative and must be adapted to the real canary networking path and existing policies.
- Source-supported continued-serving behavior is framed as a hypothesis to test, not a universal result across every plugin configuration or vendor build.
- No live CoreDNS, Kubernetes, CNI enforcement, API interruption, or recovery test was executed.
- Illustrative policy requires adaptation to the staging CNI and actual upstream DNS resolver; its creation alone does not prove watch interruption.
- API-object continuity behavior is a source-supported test hypothesis to measure; the article does not guarantee every plugin configuration or vendor build produces identical responses.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `edd81afeb55c5acd97efb35bfddfc20ec1a759b4451fefed67d9d145dfba44e5`
