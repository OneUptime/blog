# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, CoreDNS, DNS, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/coredns/coredns/pull/8528
- https://github.com/coredns/coredns/releases/tag/v1.14.7
- https://coredns.io/plugins/autopath/
- https://coredns.io/plugins/log/
- https://coredns.io/plugins/cache/
- https://pkg.go.dev/net
- https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/
- https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility
- https://github.com/coredns/coredns/issues/8390

## Review and checks

- Independently checked merged upstream PR 8528: historical-tag table reproduces expanded-A NXDOMAIN/IPv6-only lookup in 1.14.3 and 1.14.6, passes in 1.14.7, and attributes the fixed path to the autopath-before-cache ordering change. Release notes independently link the ordering fix.
- Checked Go LookupIPAddr and GODEBUG resolver-selection documentation; canary preserves DefaultResolver and accurately says combined results do not identify per-query DNS response codes.
- Checked CoreDNS autopath client-IP/search-path dependency, log placeholders and classes, and cache prefetch/stale/denial behavior against official plugin documentation.
- Checked dig response-section, transport, timeout and tries options against official BIND documentation.
- Compiled exact Go fence independently with Go 1.25.3 darwin/arm64 and network dependency resolution disabled; executed IPv4 literal, IPv6 literal, localhost and invalid-count cases successfully.
- Both exact Bash fences passed bash -n.
- Checked exact title, author, description, existing tags, balanced fences, README-only directory and git diff --check.
- Compiled exact Go block with Go 1.25.3 darwin/arm64, GOPROXY=off and GOTOOLCHAIN=local; no dependencies required.
- Executed exact program with -n 1 for IPv4 literal, IPv6 literal and localhost; verified expected address-family counts and nil errors.
- Invalid lookup count -n 0 rejected with a nonzero exit status.
- All Bash fences passed bash -n.
- Tags exist in Tags.md, all fences balanced, 887 whitespace-delimited words; git diff --check passed and only assigned README added.

## Limitations

- No live Kubernetes, CoreDNS, upstream-DNS, packet-capture, application-concurrency or autopath/cache regression test was performed.
- Local Go checks verify program behavior and address-family classification with literals/localhost, not reproduction of the historical CoreDNS fault.
- Historical regression conclusions are attributed to upstream test evidence; the article correctly does not generalize that cause to every production IPv6-only result.
- Corefile logging syntax and dig options were source-checked rather than exercised against a running CoreDNS deployment.
- No live Kubernetes, CoreDNS, upstream DNS, packet capture, autopath/cache regression or runtime concurrency test was performed.
- Local Go execution tested program behavior with literals/localhost, not reproduction of the reported DNS failure.
- Historical 1.14.3/1.14.6 regression and 1.14.7 resolution are attributed to merged upstream regression evidence; not newly reproduced here.
- dig commands and Corefile directive checked against official documentation rather than a running CoreDNS deployment.
- The Go canary applies directly only to matching net.DefaultResolver behavior; custom resolvers and other runtimes require equivalent application hooks.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `fecd9b08d4ff0c05ebb0642b689888b253f5bb3d7ca6a7ab4bb2f98417df91e8`
