# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, CoreDNS, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://coredns.io/plugins/forward/
- https://github.com/coredns/coredns/releases/tag/v1.13.0
- https://github.com/coredns/coredns/pull/7458
- https://github.com/coredns/coredns/issues/7118
- https://raw.githubusercontent.com/coredns/coredns/v1.13.0/plugin/forward/forward.go
- https://raw.githubusercontent.com/coredns/coredns/v1.13.0/plugin/forward/setup.go
- https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/
- https://kubernetes.io/docs/reference/kubectl/jsonpath/
- https://coredns.io/plugins/reload/
- https://coredns.io/plugins/cache/
- https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility
- https://raw.githubusercontent.com/coredns/coredns/v1.12.4/plugin/forward/setup.go

## Review and checks

- Both exact Bash blocks passed bash -n.
- A bounded local UDP DNS fixture verified the documented dig display flags preserve NOERROR answers, SERVFAIL, NXDOMAIN, server identity and query timing. Only port/address/name were adapted for the fixture.
- Official release, merged PR, versioned parser and forwarding implementation confirm support and the distinction among sequential ordering, health checks, failover and next.
- Metadata, existing tags, balanced code fences, README-only directory, and 861-word draft checked.
- Independently verified documented failover syntax and version boundary against v1.13.0 release and versioned parser; v1.12.4 parser lacks the option.
- Checked versioned forwarding loop: sequential controls upstream order, failover RCODE continues within the pool, next delegates only to a subsequent forward handler, and health checks operate on exchange errors.
- Checked reload rejection behavior, zone-specific forwarding, cache masking of repeated tests, and dig options against official documentation.
- Independent bounded local UDP DNS fixture passed NOERROR, SERVFAIL and NXDOMAIN display checks using the article options, adapting only local address/port/name. Verified response code, server identity, timing and expected answer.
- Exact scoped H1, author, existing tags, balanced fences, README-only post directory and unchanged writer SHA256 verified.

## Limitations

- No CoreDNS executable was available; no live Corefile parse, CoreDNS failover execution, Kubernetes deployment or upstream pool was tested.
- Local DNS fixture tests diagnostic response display only, not CoreDNS retry behavior.
- All-upstreams-failing behavior and latency are deliberately left as a verification case for the installed release; historical implementation behavior is not generalized.
- No CoreDNS binary available: no live Corefile parse, failover runtime or Kubernetes deployment was executed.
- Local fixture verifies diagnostic response display only, not CoreDNS retry behavior.
- All-upstreams-failing historical behavior was source-reviewed; article correctly leaves observed latency/retry verification to the installed build.
- PR 7458 web fetch timed out during independent review; the release and versioned parser/implementation provided sufficient independent evidence.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `e9fab482940755934aae721aa7ba9a0c0ac35f57892e7084e6a2f8b3632c5b9d`
