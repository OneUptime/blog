# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, CoreDNS, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://coredns.io/plugins/forward/
- https://github.com/coredns/coredns/blob/v1.13.0/plugin/forward/forward.go
- https://github.com/coredns/coredns/blob/v1.13.0/plugin/forward/metrics.go
- https://coredns.io/plugins/metrics/
- https://coredns.io/plugins/log/
- https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/
- https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility
- https://prometheus.io/docs/prometheus/latest/querying/functions/#rate
- https://raw.githubusercontent.com/coredns/coredns/v1.13.0/plugin/forward/forward.go
- https://raw.githubusercontent.com/coredns/coredns/v1.13.0/plugin/forward/metrics.go
- https://raw.githubusercontent.com/coredns/coredns/v1.13.0/plugin/pkg/proxy/metrics.go
- https://curl.se/docs/manpage.html

## Review and checks

- Four exact Bash blocks passed bash -n.
- Bounded local UDP DNS fixture verified the displayed REFUSED and NOERROR response codes, server and query time using the article dig options; both dig processes exited zero, reinforcing response-header inspection.
- Metadata, existing tags, balanced fences and README-only folder verified.
- Official source confirms local admission returns before upstream selection and rejection counter has no zone/upstream labels in v1.13.0.
- Independent official-source review confirms admission rejection increments the process-wide unlabeled counter and returns REFUSED before selecting an upstream; failover cannot rescue this path.
- Checked dedicated counter and proxy histogram-count metric names/labels and PromQL rate semantics against official metric declarations and documentation.
- Independent bounded UDP fixture verified that the article dig display options show REFUSED and NOERROR headers, server, and query time; both dig invocations exited zero.
- Exact scoped title, author/metadata, existing Tags.md entries, balanced fences and README-only directory verified.

## Limitations

- No live CoreDNS concurrency saturation, Kubernetes, upstream or Prometheus testing.
- PromQL expressions checked against current metric declarations and official rate documentation, not executed against Prometheus.
- Corefile mutation and rollout are left to the reader; the article contains no claimed live configuration test.
- No live CoreDNS concurrency saturation, Kubernetes, upstream, or Prometheus test.
- PromQL expressions checked against official declarations/semantics, not executed against Prometheus.
- The local DNS fixture verifies diagnostic display, not CoreDNS admission or failover behavior.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `d8bb23d61efbc7907546f90f6ce4a364e6f59629fbd736d86a19d07cccaa27b6`
