# Validation Summary: Why Ping Is a Poor Test for Kubernetes NetworkPolicy

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes (`networking.k8s.io/v1` NetworkPolicy, `kubectl`)
- Netshoot (`ghcr.io/nicolaka/netshoot:v0.16`)
- Python 3.13 (`python:3.13-alpine`, `http.server`)
- curl
- iputils `ping`
- BIND 9 `dig`
- Calico NetworkPolicy API
- ICMP / ICMPv6 (RFC 4890)

## Sources Consulted
- https://kubernetes.io/docs/concepts/services-networking/network-policies/#network-traffic-filtering - Verified NetworkPolicy covers TCP, UDP, and optionally SCTP, while ICMP behavior is undefined and plugin-dependent under both allow and deny rules.
- https://kubernetes.io/docs/concepts/services-networking/network-policies/#the-two-sorts-of-pod-isolation - Verified ingress/egress pod isolation independence and additive NetworkPolicy evaluation.
- https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/#NetworkPolicyPort - Verified `NetworkPolicyPort.protocol` accepts only `TCP`, `UDP`, and `SCTP` (defaulting to `TCP`), confirming `ICMP` is invalid in native NetworkPolicy.
- https://kubernetes.io/docs/reference/networking/service-protocols/#protocol-sctp - Verified SCTP service/CNI plugin considerations and confirmed the actual page heading anchor is `#protocol-sctp`.
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_run/, https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/, https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/ - Verified `kubectl run` (`--image`, `--labels`, `--command`), `kubectl wait` (`--all`, `--for`, `--timeout`), and `kubectl exec --` syntax.
- https://raw.githubusercontent.com/iputils/iputils/master/doc/ping.xml - Verified iputils `ping` socket/capability requirements (`CAP_NET_RAW` / ICMP datagram sockets) and `-n`, `-c`, `-W` flags.
- https://raw.githubusercontent.com/nicolaka/netshoot/v0.16/Dockerfile and GHCR OCI manifest for `ghcr.io/nicolaka/netshoot:v0.16` - Verified image tag exists and includes `curl`, `iputils` (which provides `/bin/ping` in Alpine), and `bind-tools` (`dig`).
- https://raw.githubusercontent.com/alpinelinux/aports/master/main/iputils/APKBUILD - Verified Alpine's `iputils` package installs iputils `ping` at `/bin/ping`.
- https://docs.python.org/3.13/library/http.server.html, https://raw.githubusercontent.com/python/cpython/3.13/Lib/http/server.py, and https://raw.githubusercontent.com/docker-library/python/master/3.13/alpine3.24/Dockerfile - Verified `python:3.13-alpine` exists, symlinks `/usr/local/bin/python`, supports `python -m http.server 8080 --bind 0.0.0.0 --directory /tmp`, and is documented as not for production.
- https://curl.se/docs/manpage.html - Verified `--noproxy '*'`, `--http1.1`, `--connect-timeout`, `--max-time`, `--fail`, `--silent`, and `--show-error` behavior.
- https://bind9.readthedocs.io/en/stable/manpages.html#dig-dns-lookup-utility and https://gitlab.isc.org/isc-projects/bind9/-/raw/bind-9.20/bin/dig/dig.c - Verified `dig` options `-r`, `+notcp`, `+tcp`, `+ignore`, `+tries=1`, and `+time=2` (accepted as an unambiguous prefix abbreviation of `+timeout=T` via `FULLCHECK("timeout")`).
- https://docs.tigera.io/calico/latest/reference/resources/networkpolicy#rule - Verified Calico `Rule` supports `protocol: ICMP` / `ICMPv6` and `icmp` (`type`/`code`) match criteria.
- https://www.rfc-editor.org/rfc/rfc4890 - Verified ICMPv6 firewall filtering guidance, including Section 4.3.1 requiring `Packet Too Big` (Type 2) messages for Path MTU Discovery not to be dropped.

## Issues Found
- Broken anchor fragment in line 157 of `README.md`: `[Protocols for Services](https://kubernetes.io/docs/reference/networking/service-protocols/#sctp)` pointed to `#sctp`, which does not exist on the target page. Updated the fragment to `#protocol-sctp` to match the official Kubernetes documentation heading ID (`<h3 id=protocol-sctp>`).

## Review Notes
- All YAML (`allow-http.yaml`) and Bash code snippets parsed cleanly (`ruby -ryaml`, `bash -n`) and match the documented Kubernetes `networking.k8s.io/v1` API and CLI specifications.
- Verified `dig +time=2` works across both BIND 9.18 and BIND 9.20+/main because BIND 9 `dig` supports unambiguous keyword abbreviations (`FULLCHECK("timeout")` accepts `time`).
- Formatting checks passed: pure ASCII (no em dashes), valid heading hierarchy, all fenced code blocks carry language tags and are properly closed, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and both Mermaid flowcharts use valid syntax with quoted node labels.
- Front matter (`# Title`, `Author:`, `Tags:`, `Description:`) was preserved unchanged.
