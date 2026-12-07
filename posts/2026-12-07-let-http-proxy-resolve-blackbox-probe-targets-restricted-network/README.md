# How to Let an HTTP Proxy Resolve Blackbox Probe Targets in a Restricted Network

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Synthetic Monitoring, Networking, Kubernetes, SRE

Description: Configure Blackbox Exporter with skip_resolve_phase_with_proxy so egress proxies resolve target hostnames in restricted networks without local DNS failures.

You deploy Prometheus Blackbox Exporter inside a restricted VPC or private Kubernetes cluster with no direct internet egress and no public DNS recursion. From the same pod, `curl -x http://egress-proxy.corp.internal:3128 https://api.partner.example/health` returns `200 OK` immediately. You add `proxy_url: "http://egress-proxy.corp.internal:3128"` to `blackbox.yml`, reload the exporter, and every probe still fails in milliseconds with `Error resolving address ... no such host` - and your proxy access logs show zero incoming requests.

Or worse: your internal DNS *can* resolve the public hostname, so the lookup succeeds, yet the corporate egress proxy rejects the probe with `403 Forbidden` even though `api.partner.example` is on the proxy domain allowlist.

Both failures stem from the same default behavior inside Blackbox Exporter's HTTP prober. By default, Blackbox Exporter resolves the target hostname locally and rewrites the request URL to the resolved IP address *before* handing the request to Go's HTTP proxy transport. Adding `skip_resolve_phase_with_proxy: true` fixes both failure modes, but it also changes which metrics are emitted, how redirects behave, how `no_proxy` works, and how proxy failures surface in Prometheus alerts.

This guide traces the exact execution path in `prometheus/blackbox_exporter` (`v0.30.0`) and `prometheus/common` (`v0.74.0`), reproduces every failure mode and fix against a live `blackbox_exporter v0.30.0` binary, and gives you production-tested Kubernetes, Alertmanager, and verification configs.

## Why Blackbox Exporter Fails Before Reaching Your Proxy

Unlike `curl` or a web browser, Blackbox Exporter is a network diagnostic tool designed to test a single deterministic IP address (IPv4 or IPv6) rather than using happy-eyeballs fallback. To enforce `preferred_ip_protocol` and record DNS timing metrics (`probe_dns_lookup_time_seconds`, `probe_ip_protocol`, `probe_ip_addr_hash`), `ProbeHTTP` resolves the target hostname *itself* before creating the HTTP request.

In [`prober/http.go` (`v0.30.0`)](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/http.go), the probe executes two steps in sequence:

```go
// prober/http.go (prometheus/blackbox_exporter v0.30.0, lines 407-416)
var ip *net.IPAddr
if shouldResolveDNSWithProxy(module.HTTP) {
	var lookupTime float64
	ip, lookupTime, err = chooseProtocol(ctx, module.HTTP.IPProtocol, module.HTTP.IPProtocolFallback, targetHost, registry, logger)
	durationGaugeVec.WithLabelValues("resolve").Add(lookupTime)
	if err != nil {
		logger.Error("Error resolving address", "err", err)
		return false
	}
}
```

And if `ip` is non-nil (lines 507-519), Blackbox Exporter replaces the hostname in `targetURL.Host` with the resolved IP literal while preserving the original `Host` header:

```go
// prober/http.go (prometheus/blackbox_exporter v0.30.0, lines 507-519)
origHost := targetURL.Host
if ip != nil && !httpConfig.UseHTTP3 {
	// Replace the host field in the URL with the IP we resolved if not using HTTP/3.
	if targetPort == "" {
		if strings.Contains(ip.String(), ":") {
			targetURL.Host = "[" + ip.String() + "]"
		} else {
			targetURL.Host = ip.String()
		}
	} else {
		targetURL.Host = net.JoinHostPort(ip.String(), targetPort)
	}
}
```

Whether that local lookup runs is controlled by `shouldResolveDNSWithProxy` (lines 818-821):

```go
// prober/http.go (prometheus/blackbox_exporter v0.30.0, lines 818-821)
func shouldResolveDNSWithProxy(httpProbe config.HTTPProbe) bool {
	proxySet := httpProbe.HTTPClientConfig.ProxyURL.URL != nil || httpProbe.HTTPClientConfig.ProxyFromEnvironment
	return !httpProbe.SkipResolvePhaseWithProxy || !proxySet
}
```

Because `skip_resolve_phase_with_proxy` defaults to `false`, configuring `proxy_url` or `proxy_from_environment: true` alone triggers two distinct failures in enterprise networks:

```mermaid
flowchart LR
    Target["Target URL: https://api.partner.example/health"] --> Check{"skip_resolve_phase_with_proxy: true AND proxy configured?"}

    Check -->|"No (default)"| LocalDNS["chooseProtocol(): Local OS / CoreDNS lookup"]
    LocalDNS -->|"Restricted DNS (NXDOMAIN / timeout)"| FailDNS["Probe aborts before contacting proxy (Error resolving address)"]
    LocalDNS -->|"Local DNS returns IP (e.g. 203.0.113.10)"| Rewrite["Rewrite URL host to raw IP: https://203.0.113.10/health"]
    Rewrite --> ProxyIP["Send CONNECT 203.0.113.10:443 to egress proxy"]
    ProxyIP -->|"Domain allowlist proxy (Squid / Envoy)"| Fail403["Proxy rejects raw IP with 403 Forbidden (probe_http_status_code 0)"]

    Check -->|"Yes"| KeepHost["Keep hostname intact: https://api.partner.example/health"]
    KeepHost --> ProxyDial["Go Transport dials proxy and sends CONNECT api.partner.example:443"]
    ProxyDial --> ProxyDNS["Egress proxy resolves api.partner.example and opens tunnel"]
    ProxyDNS --> OriginTLS["End-to-end TLS + SNI handshake and HTTP GET (probe_success 1)"]
```

### Failure Mode 1: Local DNS Aborts Before Touching the Proxy

In a restricted cluster where CoreDNS only answers internal zones (`.cluster.local`, `.corp.internal`) and cannot resolve public domains, calling `/probe?debug=true` with `proxy_url` set and `skip_resolve_phase_with_proxy: false` produces this exact output on `blackbox_exporter v0.30.0`:

```text
Logs for the probe:
time=2026-12-07T06:58:53.640Z level=DEBUG source=handler.go:130 msg="Beginning probe" module=http_proxy_default_broken target=https://unresolvable-external.invalid:18443/health probe=http timeout_seconds=5
time=2026-12-07T06:58:53.640Z level=DEBUG source=utils.go:61 msg="Resolving target address" module=http_proxy_default_broken target=https://unresolvable-external.invalid:18443/health target=unresolvable-external.invalid ip_protocol=ip6
time=2026-12-07T06:58:53.666Z level=ERROR source=utils.go:86 msg="Resolution with IP protocol failed" module=http_proxy_default_broken target=https://unresolvable-external.invalid:18443/health target=unresolvable-external.invalid err="lookup unresolvable-external.invalid: no such host"
time=2026-12-07T06:58:53.666Z level=ERROR source=http.go:413 msg="Error resolving address" module=http_proxy_default_broken target=https://unresolvable-external.invalid:18443/health err="lookup unresolvable-external.invalid: no such host"
time=2026-12-07T06:58:53.666Z level=ERROR source=handler.go:145 msg="Probe failed" module=http_proxy_default_broken target=https://unresolvable-external.invalid:18443/health duration_seconds=0.025587958

Metrics that would have been returned:
probe_dns_lookup_time_seconds 0.02517525
probe_http_duration_seconds{phase="resolve"} 0.02517525
probe_http_status_code 0
probe_ip_addr_hash 0
probe_ip_protocol 0
probe_success 0
```

Notice two telling clues in those metrics: `probe_http_duration_seconds` only emits `{phase="resolve"}` (it never reached `connect`, `tls`, `processing`, or `transfer`), and the proxy receives zero connections.

### Failure Mode 2: Domain-Allowlist Proxies Reject the Rewritten IP

Even when the Blackbox Exporter host *can* resolve external DNS, rewriting `targetURL.Host` breaks corporate egress proxies (such as Squid or Envoy) that enforce domain-name allowlists instead of volatile IP allowlists, as reported in [blackbox_exporter#877](https://github.com/prometheus/blackbox_exporter/issues/877). Look at the `url=` field in the `v0.30.0` debug log when `skip_resolve_phase_with_proxy` is left at `false`:

```text
time=2026-12-07T06:58:53.706Z level=DEBUG source=utils.go:96 msg="Resolved target address" module=http_allowlist_default target=https://localhost:18443/health target=localhost ip=127.0.0.1
time=2026-12-07T06:58:53.706Z level=DEBUG source=http.go:199 msg="Making HTTP request" module=http_allowlist_default target=https://localhost:18443/health url=https://127.0.0.1:18443/health host=localhost:18443
time=2026-12-07T06:58:53.707Z level=ERROR source=http.go:602 msg="Error for HTTP request" module=http_allowlist_default target=https://localhost:18443/health err="Get \"https://127.0.0.1:18443/health\": Forbidden"
```

Because Blackbox Exporter rewrote the request URL to `https://127.0.0.1:18443/health`, Go sent `CONNECT 127.0.0.1:18443` instead of `CONNECT localhost:18443`. The allowlist proxy blocked the raw IP with `403 Forbidden`, and because the rejection occurred during `CONNECT` setup rather than from the origin server, Blackbox Exporter reported `probe_http_status_code 0`.

### Version History Watchout (`v0.24.0` to `v0.26.0` Bug)

Check your deployed Blackbox Exporter version before relying on `proxy_from_environment: true`:

- **`v0.22.0`** ([PR #944](https://github.com/prometheus/blackbox_exporter/pull/944)): Introduced `skip_resolve_phase_with_proxy` for `proxy_url`.
- **`v0.24.0` through `v0.26.0`** ([Issue #1154](https://github.com/prometheus/blackbox_exporter/issues/1154)): Added `proxy_from_environment`, but with an inverted boolean guard (`!SkipResolvePhaseWithProxy || ProxyURL.URL == nil || ProxyFromEnvironment`). Setting `proxy_from_environment: true` alongside `skip_resolve_phase_with_proxy: true` still forced a local DNS lookup.
- **`v0.27.0` and later (including `v0.30.0`)** ([PR #1272](https://github.com/prometheus/blackbox_exporter/pull/1272)): Fixed the condition in `shouldResolveDNSWithProxy`. Both `proxy_url` and `proxy_from_environment: true` now properly skip local target resolution when `skip_resolve_phase_with_proxy: true` is set.
- **No proxy configured**: If neither `proxy_url` nor `proxy_from_environment: true` is set, `shouldResolveDNSWithProxy` returns `true` and `skip_resolve_phase_with_proxy: true` acts as a safe no-op.

## What Actually Changes Under the Hood (Metrics, Phases, Redirects, and Protocols)

Once `skip_resolve_phase_with_proxy: true` is enabled on a proxied module, `chooseProtocol` is skipped entirely. `targetURL.Host` retains the original hostname, and Go's `net/http.Transport` handles proxy connection setup.

```mermaid
sequenceDiagram
    participant BB as Blackbox Exporter (v0.30.0)
    participant DNS as Internal CoreDNS
    participant Proxy as Egress Proxy (corp:3128)
    participant ExtDNS as Proxy External DNS
    participant TargetA as Origin A (api.partner.example)
    participant TargetB as Origin B (redirect.partner.example)

    Note over BB: skip_resolve_phase_with_proxy: true - skips chooseProtocol()
    BB->>DNS: Lookup egress-proxy.corp.internal
    DNS-->>BB: 10.20.30.10
    BB->>Proxy: TCP connect + CONNECT api.partner.example:443 HTTP/1.1
    Proxy->>ExtDNS: Resolve api.partner.example
    ExtDNS-->>Proxy: 203.0.113.10
    Proxy->>TargetA: TCP connect 203.0.113.10:443
    Proxy-->>BB: HTTP/1.1 200 Connection Established
    BB->>TargetA: TLS 1.3 handshake via tunnel (SNI: api.partner.example)
    BB->>TargetA: GET /redirect (HTTP/2 over TLS)
    TargetA-->>BB: 302 Found (Location: https://redirect.partner.example/final)
    Note over BB: Host changed - switches to NoServerNameTransport (new conn, no keep-alive)
    BB->>DNS: Lookup egress-proxy.corp.internal (recorded as phase=resolve on roundtrip 1!)
    DNS-->>BB: 10.20.30.10
    BB->>Proxy: TCP connect + CONNECT redirect.partner.example:443 HTTP/1.1
    Proxy->>ExtDNS: Resolve redirect.partner.example
    ExtDNS-->>Proxy: 203.0.113.20
    Proxy->>TargetB: TCP connect 203.0.113.20:443
    Proxy-->>BB: HTTP/1.1 200 Connection Established
    BB->>TargetB: TLS 1.3 handshake via tunnel (SNI: redirect.partner.example)
    BB->>TargetB: GET /final
    TargetB-->>BB: 200 OK (probe_success 1, probe_http_redirects 1)
```

### Live `v0.30.0` Output: Fixed HTTPS Probe and Cross-Host Redirect

Probing `https://unresolvable-external.invalid:18443/health` (a domain that does not exist in local DNS and is resolved only by the proxy) with `proxy_url: "http://localhost:13128"` and `skip_resolve_phase_with_proxy: true` yields:

```text
Logs for the probe:
time=2026-12-07T06:58:53.682Z level=DEBUG source=handler.go:130 msg="Beginning probe" module=http_proxy_skip_resolve target=https://unresolvable-external.invalid:18443/health probe=http timeout_seconds=5
time=2026-12-07T06:58:53.684Z level=DEBUG source=http.go:199 msg="Making HTTP request" module=http_proxy_skip_resolve target=https://unresolvable-external.invalid:18443/health url=https://unresolvable-external.invalid:18443/health host=unresolvable-external.invalid:18443
time=2026-12-07T06:58:53.692Z level=DEBUG source=http.go:607 msg="Received HTTP response" module=http_proxy_skip_resolve target=https://unresolvable-external.invalid:18443/health status_code=200
time=2026-12-07T06:58:53.692Z level=DEBUG source=http.go:729 msg="Response timings for roundtrip" module=http_proxy_skip_resolve target=https://unresolvable-external.invalid:18443/health roundtrip=0 start=2026-12-07T06:58:53.685Z dnsDone=2026-12-07T06:58:53.686Z connectDone=2026-12-07T06:58:53.686Z gotConn=2026-12-07T06:58:53.691Z responseStart=2026-12-07T06:58:53.692Z tlsStart=2026-12-07T06:58:53.687Z tlsDone=2026-12-07T06:58:53.690Z end=2026-12-07T06:58:53.692Z
time=2026-12-07T06:58:53.692Z level=DEBUG source=handler.go:143 msg="Probe succeeded" module=http_proxy_skip_resolve target=https://unresolvable-external.invalid:18443/health duration_seconds=0.009654291

Metrics that would have been returned:
probe_duration_seconds 0.009654291
probe_http_duration_seconds{phase="connect"} 0.000478208
probe_http_duration_seconds{phase="processing"} 0.000659292
probe_http_duration_seconds{phase="tls"} 0.003038125
probe_http_duration_seconds{phase="transfer"} 6.6875e-05
probe_http_redirects 0
probe_http_ssl 1
probe_http_status_code 200
probe_http_version 2
probe_ssl_earliest_cert_expiry 1.797922731e+09
probe_ssl_last_chain_info{fingerprint_sha256="9a15b92c...",issuer="CN=Test Restricted CA",serialnumber="02",subject="CN=unresolvable-external.invalid",subjectalternative="unresolvable-external.invalid,redirect-target.invalid,localhost"} 1
probe_success 1
probe_tls_version_info{version="TLS 1.3"} 1
```

Now look closely at what happens on a `302 Found` redirect from `https://unresolvable-external.invalid:18443/redirect` to a *second* unresolvable external hostname `https://redirect-target.invalid:18443/final`:

```text
time=2026-12-07T06:58:53.746Z level=INFO source=http.go:494 msg="Received redirect" ... location=https://redirect-target.invalid:18443/final
time=2026-12-07T06:58:53.746Z level=DEBUG source=http.go:199 msg="Making HTTP request" ... url=https://redirect-target.invalid:18443/final host=""
time=2026-12-07T06:58:53.746Z level=DEBUG source=http.go:214 msg="Address does not match first address, not sending TLS ServerName" ... first=unresolvable-external.invalid:18443 address=redirect-target.invalid:18443
time=2026-12-07T06:58:53.748Z level=DEBUG source=http.go:607 msg="Received HTTP response" ... status_code=200

Metrics that would have been returned:
probe_http_duration_seconds{phase="connect"} 0.0005650830000000001
probe_http_duration_seconds{phase="processing"} 0.000620999
probe_http_duration_seconds{phase="resolve"} 0.000339667
probe_http_duration_seconds{phase="tls"} 0.001688541
probe_http_duration_seconds{phase="transfer"} 5.6667e-05
probe_http_redirects 1
probe_success 1
```

Redirects work cleanly without touching local DNS for `redirect-target.invalid`: Blackbox Exporter switches to `NoServerNameTransport` (which clears the pinned initial `ServerName` so Go sends `redirect-target.invalid` as SNI over the second `CONNECT` tunnel), and the proxy resolves both hostnames.

### Exact Metric and Timing Differences

Testing all four probe modes against `blackbox_exporter v0.30.0` exposes several subtle metric behaviors that frequently trip up dashboards and alerting rules:

| Metric / Behavior | Direct Probe (no proxy) | Proxy + `skip_resolve: false` (default) | Proxy + `skip_resolve: true` (0 redirects) | Proxy + `skip_resolve: true` (1+ redirects) |
| --- | --- | --- | --- | --- |
| `probe_dns_lookup_time_seconds` | Exported (target local DNS) | Exported (fails if target not in local DNS) | **Absent** (`chooseProtocol` skipped) | **Absent** (`chooseProtocol` skipped) |
| `probe_ip_protocol` / `probe_ip_addr_hash` | Exported (`4` or `6` + FNV hash) | Exported (`0` on DNS failure) | **Absent** | **Absent** |
| `probe_http_duration_seconds{phase="resolve"}` | Exported (target local DNS) | Exported (target local DNS) | **Absent** (even if proxy hostname was resolved) | **Reappears** (local DNS of the *proxy* hostname on roundtrip 1+, or `0` for IP-literal proxies) |
| `probe_http_duration_seconds{phase="connect"}` | TCP connect to origin | TCP connect to proxy (0 if CONNECT fails) | TCP connect to **proxy** only (not proxy-to-origin dial) | Sum of TCP connects to proxy across roundtrips |
| `probe_http_duration_seconds{phase="tls"}` | Origin TLS handshake | Origin TLS handshake (0 if CONNECT rejected) | End-to-end origin TLS handshake inside `CONNECT` tunnel | Sum of origin TLS handshakes across roundtrips |
| `probe_ssl_earliest_cert_expiry` & `probe_tls_*` | Origin leaf/chain cert | Origin cert (if CONNECT allowed) | Full origin cert metrics (or proxy MITM CA if TLS-intercepting) | Final redirect target's cert metrics |
| `preferred_ip_protocol` / `ip_protocol_fallback` | Enforced by `chooseProtocol` | Enforced locally on target | **Ignored** (proxy chooses origin IP family) | **Ignored** |

Look closely at three details from that table:

1. **Why `probe_dns_lookup_time_seconds`, `probe_ip_protocol`, and `probe_ip_addr_hash` disappear**: As confirmed in [`prober/utils.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/utils.go) and [blackbox_exporter#1454](https://github.com/prometheus/blackbox_exporter/issues/1454), those three gauges are only registered inside `chooseProtocol`. Because the proxy performs target DNS resolution outside the exporter, Blackbox has no target IP or lookup time to report. Update dashboards or SLO rules that previously joined on `probe_dns_lookup_time_seconds`, and if you need external DNS latency visibility, monitor the proxy's upstream DNS resolver or run a `dns` module where external DNS is reachable.
2. **Why `phase="resolve"` disappears on 0-redirect probes and reappears on redirects**: In `prober/http.go` line 742, Blackbox Exporter assumes roundtrip `0` DNS duration was already added by `chooseProtocol` and only records Go's `httptrace` DNS duration (`trace.dnsDone.Sub(trace.start)`) when `i != 0`. With `skip_resolve_phase_with_proxy: true`, roundtrip `0` never records `phase="resolve"` even when Go resolves `egress-proxy.corp.internal`. On a redirect (`i >= 1`), Blackbox opens a fresh proxy connection (keep-alives are disabled via `WithKeepAlivesDisabled()`), Go resolves the proxy hostname again, and `if i != 0` emits `phase="resolve"` for that *proxy* lookup.
3. **Where proxy-side DNS and proxy-to-origin connect time go**: For HTTPS targets (`trace.tls == true`), `phase="connect"` computes `connectDone - dnsDone` (the local TCP handshake to the proxy). The time the proxy spends resolving the external hostname, connecting to the origin, and returning `200 Connection Established` sits in the gap between `connectDone` and `tlsStart` - it counts toward `probe_duration_seconds`, not `phase="connect"`. For plain HTTP targets, proxy-side DNS, upstream connect, and origin TTFB are all rolled into `phase="processing"`.

### Protocol Edge Cases Verified Against Upstream Source

- **Plain `http://` vs `https://` targets**: For plain HTTP targets, Go's `net/http.Transport` sends an absolute-form request (`GET http://api.partner.example/health HTTP/1.1`) to the proxy instead of `CONNECT`. With `skip_resolve_phase_with_proxy: true`, the hostname stays intact and the proxy resolves it normally.
- **SOCKS5 (`socks5://` and `socks5h://`)**: Go's [`net/http.Transport.Proxy`](https://pkg.go.dev/net/http#Transport) supports `"http"`, `"https"`, `"socks5"`, and `"socks5h"`, treating `"socks5"` identically to `"socks5h"` by sending the target hostname (`ATYP=0x03`) inside the SOCKS5 `CONNECT` request. Tested live against `blackbox_exporter v0.30.0`, `proxy_url: "socks5://127.0.0.1:11080"` with `skip_resolve_phase_with_proxy: true` passes `atyp=0x03 target=unresolvable-external.invalid:18443` directly to the SOCKS5 proxy and returns `probe_success 1`.
- **HTTP/2 works end-to-end; HTTP/3 does not use proxies**: Inside an HTTPS `CONNECT` tunnel, Blackbox Exporter negotiates HTTP/2 (`probe_http_version 2`) end-to-end with the origin. However, when `enable_http3: true` is configured, `prober/http.go` (lines 450-458) constructs a standalone `quic-go` `&http3.Transport{}` directly without `pconfig.NewClientFromConfig`, so `ProxyConfig` is completely bypassed.
- **CRL revocation checks (`check_revoked: true`)**: In [`prober/crl.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/crl.go), Blackbox clones Go's default transport and attaches the probe's `ProxyConfig` (`Proxy` and `ProxyConnectHeader`), so CRL downloads follow the same egress proxy.
- **OAuth2 token endpoints (`oauth2:`)**: In [`prometheus/common/config/http_config.go` (`v0.74.0`)](https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go), the `oauth2:` block embeds its *own* `ProxyConfig`. If your probe fetches an external OAuth2 token in a restricted network, you must configure `proxy_url` or `proxy_from_environment: true` inside `oauth2:` as well as on the outer `http:` block.
- **Use `http://` for the proxy hop itself when possible**: Even when probing `https://` targets, corporate proxies inside a private network normally listen on `http://egress-proxy.corp.internal:3128` because `CONNECT` still establishes end-to-end TLS directly to the origin. If you point `proxy_url` at an `https://` proxy, note that `prober/http.go` line 422 populates `TLSConfig.ServerName = targetHost`, and Go's `persistConn.addTLS` reuses that same `TLSClientConfig` for the TLS handshake to the proxy, causing an x509 hostname mismatch against the proxy's certificate.

## Configuring Blackbox Exporter for Proxy Resolution

All proxy fields in `blackbox.yml` are validated by `ProxyConfig.Validate()` in [`prometheus/common/config/http_config.go` (`v0.74.0`)](https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go) at startup and on `--config.check`. Violating the mutual-exclusion rules - such as combining `proxy_url` and `proxy_from_environment: true`, which happened in [blackbox_exporter#1158](https://github.com/prometheus/blackbox_exporter/issues/1158) - prevents Blackbox Exporter from loading the config at all.

| Option | Purpose | Validation & Interaction Rules (`v0.30.0` / `common v0.74.0`) |
| --- | --- | --- |
| `proxy_url` | Static proxy URL (`http://`, `https://`, `socks5://`, `socks5h://`) | Mutually exclusive with `proxy_from_environment: true`. Password in `user:pass@host` is redacted as `xxxxx` on `/config`. |
| `proxy_from_environment` | Reads `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` (and lowercase variants) | Mutually exclusive with both `proxy_url` and YAML `no_proxy`. Requires `v0.27.0+` to skip local DNS reliably. |
| `no_proxy` | Comma-separated IPs, CIDRs, or domain suffixes that bypass `proxy_url` | Valid *only* when `proxy_url` is set. Targets matching `no_proxy` bypass the proxy, but still skip `chooseProtocol` when `skip_resolve_phase_with_proxy: true`. |
| `proxy_connect_header` | Map of header name to secret list sent during HTTPS `CONNECT` | Requires `proxy_url` or `proxy_from_environment: true`. Sent *only* on HTTPS `CONNECT` requests, never on plain `http://` targets. Values redact to `<secret>` on `/config`. |
| `skip_resolve_phase_with_proxy` | Skips `chooseProtocol()` local target DNS and URL IP rewrite | Defaults to `false`. Only takes effect when `proxy_url` or `proxy_from_environment: true` is configured; otherwise a no-op. |

Running `blackbox_exporter --config.check` catches the two most common validation mistakes immediately:

```text
# Both proxy_url and proxy_from_environment set:
level=ERROR source=main.go:110 msg="Error loading config" err="error parsing config file: if proxy_from_environment is configured, proxy_url must not be configured"

# Both proxy_from_environment and YAML no_proxy set:
level=ERROR source=main.go:110 msg="Error loading config" err="error parsing config file: if proxy_from_environment is configured, no_proxy must not be configured"
```

### Pattern 1: Dedicated External Proxy Module + Separate Direct Internal Module (Recommended)

A subtle side effect of `no_proxy` (whether via YAML `no_proxy` or `NO_PROXY` env var) is that `shouldResolveDNSWithProxy` checks only module-level configuration, not per-target `no_proxy` matching. In our live `v0.30.0` test, an internal target (`http://127.0.0.1:18081/internal`) bypassed the proxy cleanly via `NO_PROXY`, **but still lost `probe_dns_lookup_time_seconds`, `probe_ip_protocol`, `probe_ip_addr_hash`, and `preferred_ip_protocol` enforcement**.

For clean metrics and strict IPv4/IPv6 checks on internal services, separate external proxied targets and internal direct targets into distinct modules:

```yaml
# blackbox.yml - validated with blackbox_exporter v0.30.0 --config.check
modules:
  # External HTTPS/HTTP targets reachable only via the corporate egress proxy.
  http_2xx_via_proxy:
    prober: http
    timeout: 10s
    http:
      valid_status_codes: [200]
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      method: GET
      follow_redirects: true
      proxy_url: "http://egress-proxy.corp.internal:3128"
      skip_resolve_phase_with_proxy: true

  # Direct internal module - keeps local DNS metrics and strict IP protocol pinning.
  http_2xx_direct:
    prober: http
    timeout: 5s
    http:
      valid_status_codes: [200]
      preferred_ip_protocol: "ip4"
      ip_protocol_fallback: false

  # Dedicated TCP liveness probe for the egress proxy itself.
  tcp_connect:
    prober: tcp
    timeout: 3s
    tcp:
      preferred_ip_protocol: "ip4"
```

### Pattern 2: Authenticated Proxies and Secret Hygiene

If your corporate egress proxy requires authentication (`407 Proxy Authentication Required`), there are two critical implementation constraints verified in [`prometheus/common/config/config.go`](https://github.com/prometheus/common/blob/v0.74.0/config/config.go) and [`headers.go`](https://github.com/prometheus/common/blob/v0.74.0/config/headers.go):

1. `proxy_connect_header` does **not** support `_file` credential loading, and `http_headers` explicitly forbids `Proxy-Authorization` in `ReservedHeaders`.
2. Go's `net/http.Transport` sends `ProxyConnectHeader` **only** during `CONNECT` requests (HTTPS targets). If you put `Proxy-Authorization` in `proxy_connect_header` and probe a plain `http://` target, Go omits the header and the proxy returns `407 Proxy Authentication Required` (verified live on `v0.30.0`).

Compare the three authentication approaches before choosing one:

| Auth Pattern | Works on HTTPS (`CONNECT`) | Works on Plain HTTP (`GET http://...`) | Custom Proxy Headers (e.g. `X-Proxy-Tenant`) | Keeps Secrets Out of Git / ConfigMap |
| --- | --- | --- | --- | --- |
| `proxy_from_environment: true` + K8s `Secret` (`HTTP_PROXY`/`HTTPS_PROXY`) | Yes (`Proxy-Authorization: Basic`) | Yes (`Proxy-Authorization: Basic`) | No | Yes (via `envFrom.secretRef`) |
| `proxy_url: "http://user:pass@proxy:3128"` in Secret-backed `blackbox.yml` | Yes | Yes | No | Only if `blackbox.yml` is a Kubernetes `Secret` |
| `proxy_connect_header` in Secret-backed `blackbox.yml` | Yes | **No** (returns HTTP `407`) | Yes | Only if `blackbox.yml` is a Kubernetes `Secret` |

For most Kubernetes clusters, `proxy_from_environment: true` combined with a Kubernetes `Secret` is the cleanest pattern because credentials never enter `blackbox.yml` and Basic proxy auth works for both HTTP and HTTPS targets:

```yaml
modules:
  http_2xx_proxy_env:
    prober: http
    timeout: 10s
    http:
      valid_status_codes: [200]
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      method: GET
      follow_redirects: true
      proxy_from_environment: true
      skip_resolve_phase_with_proxy: true
```

If your proxy requires custom `CONNECT` headers (such as a tenant token or non-Basic proxy token), add `fail_if_not_ssl: true` to guard against plain HTTP targets and store `blackbox.yml` inside an externally managed Kubernetes `Secret` (for example via External Secrets Operator and Helm's `configExistingSecretName`):

```yaml
modules:
  http_2xx_proxy_connect_auth:
    prober: http
    timeout: 10s
    http:
      valid_status_codes: [200]
      method: GET
      fail_if_not_ssl: true
      proxy_url: "http://egress-proxy.corp.internal:3128"
      skip_resolve_phase_with_proxy: true
      proxy_connect_header:
        Proxy-Authorization:
          - "Basic cHJvYmU6cmVwbGFjZS13aXRoLXJlYWwtc2VjcmV0"
        X-Proxy-Tenant:
          - "platform-sre"
```

Note that if your egress proxy performs **TLS inspection (SSL bump / MITM)** using an internal enterprise CA, Blackbox Exporter will fail with `x509: certificate signed by unknown authority` unless you mount that CA bundle and configure `tls_config.ca_file` inside the module. See [Fix Blackbox Exporter `x509: Certificate Signed by Unknown Authority`](https://oneuptime.com/blog/post/2026-08-26-blackbox-exporter-x509-unknown-authority-private-ca/view) and [How to Keep Blackbox Exporter TLS Settings Separate from Probe Target mTLS](https://oneuptime.com/blog/post/2026-12-06-keep-blackbox-exporter-tls-separate-from-probe-target-mtls/view) for mounting CA bundles without leaking client certs onto `/probe` itself.

## Production Kubernetes Deployment with Restricted Egress

In a locked-down cluster, Blackbox Exporter only needs network egress to two destinations: cluster CoreDNS (to resolve the internal proxy hostname) and the corporate egress proxy IP and port.

```mermaid
flowchart TD
    Prom["Prometheus (monitoring namespace)"] -->|"GET /probe?module=http_2xx_proxy_env"| BB["Blackbox Exporter v0.30.0 (port 9115)"]
    Prom -->|"Alert rules fire"| AM["Alertmanager"]

    subgraph RestrictedPod ["NetworkPolicy: blackbox-exporter-restricted-egress"]
        BB
    end

    BB -->|"UDP/TCP 53 (resolve proxy host)"| CoreDNS["CoreDNS (kube-system)"]
    BB -->|"TCP 3128 (CONNECT target:443)"| Proxy["Corporate Egress Proxy (10.20.30.10:3128)"]
    AM -->|"POST webhook via http_config.proxy_url"| Proxy

    Proxy -->|"External DNS + HTTPS"| Partner["External Targets (api.partner.example)"]
    Proxy -->|"HTTPS webhook"| OU["OneUptime Incoming Request Monitor"]
```

### Helm Values for `prometheus-blackbox-exporter`

First create the Kubernetes `Secret` holding your proxy environment variables (avoid hardcoding credentials in Git):

```bash
kubectl create secret generic blackbox-egress-proxy-env \
  --namespace monitoring \
  --from-literal=HTTP_PROXY='http://probe-user:replace-me@egress-proxy.corp.internal:3128' \
  --from-literal=HTTPS_PROXY='http://probe-user:replace-me@egress-proxy.corp.internal:3128' \
  --from-literal=NO_PROXY='127.0.0.1,localhost,.svc,.cluster.local,.corp.internal'
```

Then deploy the official `prometheus-community/prometheus-blackbox-exporter` chart using these values (validated with `helm template`):

```yaml
# values-restricted-proxy.yaml
image:
  tag: "v0.30.0"

extraEnvFrom:
  - secretRef:
      name: blackbox-egress-proxy-env

config:
  modules:
    http_2xx_proxy_env:
      prober: http
      timeout: 10s
      http:
        valid_status_codes: [200]
        valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
        method: GET
        follow_redirects: true
        proxy_from_environment: true
        skip_resolve_phase_with_proxy: true
    http_2xx_direct:
      prober: http
      timeout: 5s
      http:
        valid_status_codes: [200]
        preferred_ip_protocol: "ip4"
        ip_protocol_fallback: false
    tcp_connect:
      prober: tcp
      timeout: 3s
      tcp:
        preferred_ip_protocol: "ip4"
```

### Strict Kubernetes `NetworkPolicy`

Lock ingress on port `9115` to Prometheus (which also keeps `/config` unreachable from unrelated pods) and lock egress strictly to CoreDNS and the corporate egress proxy IP:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: blackbox-exporter-restricted-egress
  namespace: monitoring
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: prometheus-blackbox-exporter
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
          podSelector:
            matchLabels:
              app.kubernetes.io/name: prometheus
      ports:
        - protocol: TCP
          port: 9115
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
    - to:
        - ipBlock:
            cidr: 10.20.30.10/32
      ports:
        - protocol: TCP
          port: 3128
```

Two practical cluster caveats to check before applying this `NetworkPolicy`:

- **Non-root CoreDNS pods**: Kubernetes `NetworkPolicy` evaluates the pod's post-DNAT `targetPort`, not the `kube-dns` Service port. If your cluster runs CoreDNS as non-root on port `5353`, change the DNS egress ports above from `53` to `5353`.
- **Direct internal modules (`http_2xx_direct`)**: Because this policy allows egress *only* to CoreDNS and the egress proxy IP, any `http_2xx_direct` probe targeting internal cluster services will be blocked unless you add matching internal egress rules (or run a separate Blackbox Exporter Deployment for internal targets so the external-proxy instance keeps minimal egress).

### Prometheus Scrape Configuration

Keep the proxied external probes and the egress proxy TCP liveness check in separate scrape jobs, and ensure your Prometheus `scrape_timeout` leaves headroom above the module `timeout` (see [Align Blackbox Probe Deadlines with Prometheus Scrape Timeouts](https://oneuptime.com/blog/post/2026-12-02-align-blackbox-probe-deadlines/view)):

```yaml
scrape_configs:
  - job_name: blackbox-external-via-proxy
    scrape_interval: 30s
    scrape_timeout: 15s
    metrics_path: /probe
    params:
      module: [http_2xx_proxy_env]
    static_configs:
      - targets:
          - https://api.partner.example/health
          - https://status.vendor.example/readyz
          - https://hooks.saas.example/ping
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - source_labels: [__param_module]
        target_label: module
      - target_label: __address__
        replacement: prometheus-blackbox-exporter.monitoring.svc.cluster.local:9115

  - job_name: blackbox-egress-proxy-tcp
    scrape_interval: 30s
    scrape_timeout: 10s
    metrics_path: /probe
    params:
      module: [tcp_connect]
    static_configs:
      - targets:
          - egress-proxy.corp.internal:3128
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - source_labels: [__param_module]
        target_label: module
      - target_label: __address__
        replacement: prometheus-blackbox-exporter.monitoring.svc.cluster.local:9115
```

## Separating Proxy Failures from Target Outages in Alerts and Diagnostics

When a proxied probe flips to `probe_success 0`, there is a major asymmetry between HTTPS and plain HTTP targets that you must understand before writing alerts:

- **On HTTPS targets**, any non-`200` proxy response to `CONNECT` (`403 Forbidden`, `407 Proxy Authentication Required`, `502 Bad Gateway` from proxy-side DNS failure) aborts Go's `dialConn` before an HTTP response struct exists. Blackbox Exporter emits **`probe_http_status_code 0`** and **`probe_http_duration_seconds{phase="connect"} 0`** for all of them.
- **On plain HTTP targets**, the proxy returns its own HTTP error response directly to Go, so Blackbox Exporter emits `probe_http_status_code 407`, `403`, or `502` with non-zero `connect` and `processing` timings.

Use this decision tree when triaging a failing proxied probe with `/probe?debug=true`:

```mermaid
flowchart TD
    Start["probe_success == 0 on proxied module"] --> Status{"probe_http_status_code > 0?"}

    Status -->|"Yes (407)"| AuthHTTP["Proxy rejected auth on plain HTTP (or proxy_connect_header used on HTTP)"]
    Status -->|"Yes (403 / 5xx)"| OriginOrHTTPProxy["HTTPS: Origin returned 403/5xx; Plain HTTP: Origin OR proxy (403 allowlist / 502 upstream DNS)"]
    Status -->|"No (status_code == 0)"| DebugLog["Inspect /probe?debug=true error line"]

    DebugLog -->|"source=http.go:413 Error resolving address"| FixSkip["skip_resolve_phase_with_proxy is false (or v0.24-v0.26 env bug)"]
    DebugLog -->|"dial tcp: lookup {target} (no proxyconnect)"| FixEnv["No proxy matched: check HTTPS_PROXY env var or NO_PROXY rule"]
    DebugLog -->|"proxyconnect tcp: dial tcp: lookup {proxy}"| FixCoreDNS["Internal CoreDNS failed to resolve proxy hostname"]
    DebugLog -->|"proxyconnect tcp: connection refused / timeout"| FixNetPol["Proxy down, wrong port, or NetworkPolicy blocking proxy CIDR:3128"]
    DebugLog -->|"Get https://{ip}...: Forbidden"| FixAllow["Raw IP sent to allowlist proxy - enable skip_resolve_phase_with_proxy: true"]
    DebugLog -->|"Proxy Authentication Required / Bad Gateway"| FixProxyLayer["Proxy rejected CONNECT (407 auth) or failed upstream DNS/dial (502)"]
```

### Diagnostic Matrix (Live `v0.30.0` Signatures)

| `/probe?debug=true` Error Signature | Key Metrics | Exact Root Cause | Fix |
| --- | --- | --- | --- |
| `source=http.go:413 msg="Error resolving address" err="lookup {target}: no such host"` | `probe_dns_lookup_time_seconds > 0`, `probe_http_status_code 0` | Local `chooseProtocol` ran before proxy | Set `skip_resolve_phase_with_proxy: true` (upgrade to `>= v0.27.0` if using `proxy_from_environment: true`) |
| `source=http.go:602 ... err="Get ...: dial tcp: lookup {target}: no such host"` | No `probe_dns_lookup_time_seconds`, no `proxyconnect` | `skip_resolve_phase_with_proxy: true` ran, but no proxy matched the request | Inject `HTTP_PROXY`/`HTTPS_PROXY` env vars or verify `NO_PROXY` is not matching the target |
| `source=http.go:602 ... err="Get ...: proxyconnect tcp: dial tcp: lookup {proxy}: no such host"` | `probe_http_status_code 0`, `phase="connect" 0` | Internal DNS cannot resolve the proxy hostname | Fix CoreDNS/search domains or verify egress UDP/TCP 53 in `NetworkPolicy` |
| `source=http.go:602 ... err="Get ...: proxyconnect tcp: dial tcp {ip}:{port}: connect: connection refused"` | `probe_http_status_code 0`, `phase="connect" 0` | Proxy unreachable or blocked | Check proxy health, port, and `NetworkPolicy` egress CIDR/port |
| `url=https://{ip}... host={target}` + `err="Get \"https://{ip}...\": Forbidden"` | `probe_ip_protocol` `4` or `6`, `probe_http_status_code 0` | Domain-allowlist proxy rejected raw IP `CONNECT` | Enable `skip_resolve_phase_with_proxy: true` |
| `err="Get ...: Proxy Authentication Required"` (HTTPS) or `status_code=407` (HTTP) | `probe_http_status_code 0` (HTTPS) or `407` (HTTP) | Missing/invalid proxy credentials, or `proxy_connect_header` used on plain HTTP | Fix credentials in `HTTPS_PROXY`/`HTTP_PROXY` or avoid `proxy_connect_header` on `http://` targets |
| `err="Get ...: Bad Gateway"` (HTTPS) or `status_code=502` (HTTP) | `probe_http_status_code 0` (HTTPS) or `502` (HTTP) | Proxy could not resolve external target DNS or reach origin | Check proxy upstream DNS and firewall egress from the proxy host |

### `PrometheusRule` Alerts Separating Proxy Outages from Target Outages

Instead of paging 20 service teams simultaneously when the egress proxy goes down or credentials expire, alert on the proxy TCP probe and correlated fleet-wide transport failures (`probe_http_status_code == 0`), then inhibit individual target alerts in Alertmanager (validated with `promtool check rules`):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: blackbox-egress-proxy-rules
  namespace: monitoring
spec:
  groups:
    - name: blackbox-proxy-alerts
      interval: 30s
      rules:
        - alert: BlackboxEgressProxyTCPUnreachable
          expr: |
            probe_success{job="blackbox-egress-proxy-tcp", module="tcp_connect"} == 0
          for: 1m
          labels:
            severity: critical
            layer: egress-proxy
          annotations:
            summary: "Egress proxy {{ $labels.instance }} is unreachable over TCP"
            description: "Blackbox Exporter cannot open a TCP connection to the egress proxy. External proxied probes will fail until proxy connectivity is restored."

        - alert: BlackboxEgressProxyPathDown
          expr: |
            (
              avg by (job, module) (probe_success{job="blackbox-external-via-proxy"}) == 0
            )
            and
            (
              count by (job, module) (probe_http_status_code{job="blackbox-external-via-proxy"} == 0) >= 3
            )
          for: 2m
          labels:
            severity: critical
            layer: egress-proxy
          annotations:
            summary: "All proxied Blackbox targets in {{ $labels.job }} failed at the transport layer"
            description: "Every target using module {{ $labels.module }} returned probe_success=0 and at least 3 failed with probe_http_status_code=0. Check proxy DNS, proxy auth (CONNECT 407), or proxy upstream DNS before paging service owners."

        - alert: BlackboxProxyAuthRejectedHTTP
          expr: |
            probe_http_status_code{job="blackbox-external-via-proxy"} == 407
          for: 1m
          labels:
            severity: critical
            layer: egress-proxy
          annotations:
            summary: "Egress proxy rejected credentials (HTTP 407) for {{ $labels.instance }}"
            description: "The proxy returned 407 Proxy Authentication Required. Verify HTTP_PROXY/HTTPS_PROXY credentials or avoid proxy_connect_header for plain HTTP targets."

        - alert: BlackboxProxiedTargetDown
          expr: |
            probe_success{job="blackbox-external-via-proxy"} == 0
          for: 3m
          labels:
            severity: warning
            layer: target
          annotations:
            summary: "External target {{ $labels.instance }} failed via egress proxy"
            description: "Probe failed for {{ $labels.instance }} (module={{ $labels.module }}). Run /probe?debug=true to inspect CONNECT, TLS, and HTTP response details."
```

For separating Blackbox scrape failures (`up == 0`) from target probe failures (`probe_success == 0`), combine these rules with the pattern in [Alert Separately on Blackbox Scrape Failures and Target Probe Failures](https://oneuptime.com/blog/post/2026-12-04-alert-separately-blackbox-scrape-vs-target-probe-failures/view). Adjust the `>= 3` floor in `BlackboxEgressProxyPathDown` if your `blackbox-external-via-proxy` job monitors fewer than 3 targets.

### Routing Alerts Through the Same Egress Proxy to OneUptime

In a restricted network, Alertmanager also needs `http_config.proxy_url` to send webhook notifications out to an incident management platform. With [OneUptime's Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager), you point a webhook receiver at an Incoming Request Monitor URL (`https://oneuptime.com/heartbeat/<secret-key>`) and inhibit individual target alerts whenever the egress proxy itself is down:

```yaml
# alertmanager.yml
route:
  receiver: oneuptime
  group_by: ["alertname", "instance"]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

inhibit_rules:
  - source_matchers:
      - layer="egress-proxy"
    target_matchers:
      - layer="target"

receivers:
  - name: oneuptime
    webhook_configs:
      - url_file: /etc/alertmanager/secrets/oneuptime-webhook-url
        send_resolved: true
        http_config:
          proxy_url: "http://egress-proxy.corp.internal:3128"
```

Notice that `equal:` is intentionally omitted from `inhibit_rules` above because the TCP proxy probe (`blackbox-egress-proxy-tcp`) and the proxied HTTP targets (`blackbox-external-via-proxy`) have different `job`, `module`, and `instance` labels. If a single Alertmanager serves multiple clusters or multiple egress proxies, attach a shared label (such as `cluster` or `egress_proxy`) to both scrape jobs and add `equal: ["egress_proxy"]` so an outage in one proxy does not silence unrelated clusters.

If you want managed synthetic checks, SSL monitoring, and status pages from inside a private network without maintaining a separate Prometheus and Blackbox Exporter stack, you can also run a [OneUptime Custom Probe](https://oneuptime.com/docs/en/probe/custom-probe) inside the VPC. The probe initiates outbound HTTPS polling to OneUptime (with zero inbound firewall rules) while checking private and partner endpoints from inside your network boundary.

## End-to-End Verification Script

Before promoting a `blackbox.yml` or proxy Secret change to production, run this verification script (validated with `bash -n`, `shellcheck -s bash`, and live execution against `blackbox_exporter v0.30.0`). It confirms exporter health, TCP reachability to the proxy, successful external probing *without* local target DNS resolution, and optional redirect or internal bypass checks:

```bash
#!/usr/bin/env bash
set -euo pipefail

BLACKBOX_URL="${BLACKBOX_URL:-http://127.0.0.1:9115}"
PROXY_MODULE="${PROXY_MODULE:-http_2xx_via_proxy}"
INTERNAL_MODULE="${INTERNAL_MODULE:-${PROXY_MODULE}}"
EXTERNAL_TARGET="${EXTERNAL_TARGET:-https://api.partner.example/health}"
REDIRECT_TARGET="${REDIRECT_TARGET:-}"
INTERNAL_TARGET="${INTERNAL_TARGET:-}"
PROXY_TCP_TARGET="${PROXY_TCP_TARGET:-}"

probe_metrics() {
  local module="$1"
  local target="$2"
  curl -fsSG "${BLACKBOX_URL}/probe" \
    --data-urlencode "module=${module}" \
    --data-urlencode "target=${target}"
}

probe_debug() {
  local module="$1"
  local target="$2"
  curl -fsSG "${BLACKBOX_URL}/probe" \
    --data-urlencode "module=${module}" \
    --data-urlencode "target=${target}" \
    --data-urlencode "debug=true"
}

metric_val() {
  local payload="$1"
  local metric="$2"
  awk -v m="$metric" '$1 == m { print $2; exit }' <<< "$payload"
}

echo "[1/4] Checking Blackbox Exporter health..."
curl -fsS "${BLACKBOX_URL}/-/healthy" > /dev/null

if [[ -n "${PROXY_TCP_TARGET}" ]]; then
  echo "[2/4] Checking TCP connectivity to egress proxy (${PROXY_TCP_TARGET})..."
  tcp_out="$(probe_metrics "tcp_connect" "${PROXY_TCP_TARGET}")"
  if [[ "$(metric_val "${tcp_out}" "probe_success")" != "1" ]]; then
    echo "FAIL: Cannot reach egress proxy over TCP." >&2
    probe_debug "tcp_connect" "${PROXY_TCP_TARGET}" >&2
    exit 1
  fi
else
  echo "[2/4] Skipping proxy TCP check (PROXY_TCP_TARGET not set)."
fi

echo "[3/4] Probing external target via proxy (${EXTERNAL_TARGET})..."
ext_out="$(probe_metrics "${PROXY_MODULE}" "${EXTERNAL_TARGET}")"
if [[ "$(metric_val "${ext_out}" "probe_success")" != "1" ]]; then
  echo "FAIL: External proxied probe failed." >&2
  probe_debug "${PROXY_MODULE}" "${EXTERNAL_TARGET}" >&2
  exit 1
fi

if grep -q '^probe_dns_lookup_time_seconds ' <<< "${ext_out}"; then
  echo "FAIL: probe_dns_lookup_time_seconds was emitted - local DNS resolution was NOT skipped!" >&2
  exit 1
fi
echo "OK: External probe succeeded without local target DNS lookup (status=$(metric_val "${ext_out}" "probe_http_status_code"), ssl=$(metric_val "${ext_out}" "probe_http_ssl"))."

if [[ -n "${REDIRECT_TARGET}" ]]; then
  echo "[4/4] Checking cross-host redirect via proxy (${REDIRECT_TARGET})..."
  redir_out="$(probe_metrics "${PROXY_MODULE}" "${REDIRECT_TARGET}")"
  if [[ "$(metric_val "${redir_out}" "probe_success")" != "1" ]]; then
    echo "FAIL: Redirect probe failed." >&2
    probe_debug "${PROXY_MODULE}" "${REDIRECT_TARGET}" >&2
    exit 1
  fi
  if grep -q '^probe_dns_lookup_time_seconds ' <<< "${redir_out}"; then
    echo "FAIL: Redirect probe emitted probe_dns_lookup_time_seconds - local DNS was NOT skipped!" >&2
    exit 1
  fi
  redirects="$(metric_val "${redir_out}" "probe_http_redirects")"
  if [[ -z "${redirects}" || "${redirects}" == "0" ]]; then
    echo "FAIL: Expected redirect target to follow at least 1 redirect (probe_http_redirects=${redirects:-missing})." >&2
    exit 1
  fi
  echo "OK: Redirect probe succeeded (redirects=${redirects})."
fi

if [[ -n "${INTERNAL_TARGET}" ]]; then
  echo "[4/4] Checking internal target (${INTERNAL_TARGET}, module=${INTERNAL_MODULE})..."
  int_out="$(probe_metrics "${INTERNAL_MODULE}" "${INTERNAL_TARGET}")"
  if [[ "$(metric_val "${int_out}" "probe_success")" != "1" ]]; then
    echo "FAIL: Internal target probe failed." >&2
    probe_debug "${INTERNAL_MODULE}" "${INTERNAL_TARGET}" >&2
    exit 1
  fi
  echo "OK: Internal target probe succeeded."
fi

if [[ -z "${REDIRECT_TARGET}" && -z "${INTERNAL_TARGET}" ]]; then
  echo "[4/4] All requested proxy checks passed."
fi
```

Run it against a port-forwarded pod (`kubectl -n monitoring port-forward svc/prometheus-blackbox-exporter 9115:9115`) before rolling out to production:

```bash
BLACKBOX_URL="http://127.0.0.1:9115" \
PROXY_MODULE="http_2xx_proxy_env" \
PROXY_TCP_TARGET="egress-proxy.corp.internal:3128" \
EXTERNAL_TARGET="https://api.partner.example/health" \
REDIRECT_TARGET="https://api.partner.example/redirect" \
bash verify-blackbox-proxy.sh
```

Expected output when proxy DNS resolution is working end-to-end:

```text
[1/4] Checking Blackbox Exporter health...
[2/4] Checking TCP connectivity to egress proxy (egress-proxy.corp.internal:3128)...
[3/4] Probing external target via proxy (https://api.partner.example/health)...
OK: External probe succeeded without local target DNS lookup (status=200, ssl=1).
[4/4] Checking cross-host redirect via proxy (https://api.partner.example/redirect)...
OK: Redirect probe succeeded (redirects=1).
```

## Summary

- **Enable `skip_resolve_phase_with_proxy: true`** on any Blackbox Exporter HTTP module that routes through an HTTP or SOCKS5 egress proxy (`proxy_url` or `proxy_from_environment: true`). This prevents premature local DNS failures in restricted networks and stops domain-allowlist proxies from rejecting raw-IP `CONNECT` requests with `403 Forbidden`.
- **Run `blackbox_exporter v0.27.0` or newer** (ideally `v0.30.0`) if you use `proxy_from_environment: true`, so you avoid the `v0.24.0` to `v0.26.0` inverted boolean bug ([PR #1272](https://github.com/prometheus/blackbox_exporter/pull/1272)).
- **Respect `ProxyConfig` mutual-exclusion rules**: never mix `proxy_from_environment: true` with YAML `proxy_url` or YAML `no_proxy`, and remember that `proxy_connect_header` only fires on HTTPS `CONNECT` tunnels, not plain `http://` targets.
- **Adjust metrics and modules accordingly**: expect `probe_dns_lookup_time_seconds`, `probe_ip_protocol`, and `probe_ip_addr_hash` to disappear on proxied modules, keep internal direct targets in a separate non-proxy module so they retain DNS metrics and IP protocol pinning, and pair a proxy TCP probe with Alertmanager inhibition rules so a proxy outage never pages every external service owner.

### Related Reading

- [How to Keep Blackbox Exporter TLS Settings Separate from Probe Target mTLS](https://oneuptime.com/blog/post/2026-12-06-keep-blackbox-exporter-tls-separate-from-probe-target-mtls/view)
- [How to Debug a Blackbox Body Match When Probe Logs Do Not Include the Response](https://oneuptime.com/blog/post/2026-12-07-debug-blackbox-body-match-without-response-in-logs/view)
- [Alert Separately on Blackbox Scrape Failures and Target Probe Failures](https://oneuptime.com/blog/post/2026-12-04-alert-separately-blackbox-scrape-vs-target-probe-failures/view)
- [Align Blackbox Probe Deadlines with Prometheus Scrape Timeouts](https://oneuptime.com/blog/post/2026-12-02-align-blackbox-probe-deadlines/view)
- [Fix Blackbox Exporter `x509: Certificate Signed by Unknown Authority`](https://oneuptime.com/blog/post/2026-08-26-blackbox-exporter-x509-unknown-authority-private-ca/view)
