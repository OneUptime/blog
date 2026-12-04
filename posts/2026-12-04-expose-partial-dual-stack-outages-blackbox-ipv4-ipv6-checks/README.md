# Expose Partial Dual-Stack Outages with Separate Blackbox IPv4 and IPv6 Checks

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, IPv6, Networking, Observability

Description: Configure strict IPv4 and IPv6 Blackbox Exporter modules, PromQL partial-outage alerts, and IPv6 egress canaries so dual-stack failures never hide behind fallback.

---

Dual-stack services fail in halves far more often than teams expect. A load balancer listener drops its IPv6 target group, a firewall rule blocks `::/0`, an `AAAA` record vanishes during a DNS cutover, or an IPv4 NAT pool saturates while IPv6 stays clean. Yet most Prometheus Blackbox Exporter setups stay completely blind to half of those failures - or page the wrong severity - for two opposite reasons:

- **Default single-probe blind spots:** Blackbox Exporter defaults to `preferred_ip_protocol: "ip6"` and `ip_protocol_fallback: true`. On a dual-stack prober, an IPv4-only outage stays green (`probe_success 1`) because Blackbox keeps probing IPv6, and a deleted `AAAA` record stays green because DNS resolution silently falls back to IPv4. Meanwhile, an IPv6-only outage looks identical to a total outage because Blackbox does not fall back on connect failure.
- **The IPv4-pinning trap:** Teams running Blackbox Exporter on an IPv4-only host or container hit `probe_success 0` (`connect: network is unreachable`), switch their single `http_2xx` module to `preferred_ip_protocol: "ip4"`, and restore green dashboards. From that point on, every IPv6 outage is invisible to Prometheus while desktop browsers mask the breakage via [Happy Eyeballs (RFC 8305)](https://www.rfc-editor.org/rfc/rfc8305) until IPv6-only mobile carriers or enterprise networks start failing hard.

The fix is straightforward in design but has subtle traps in practice: run **separate strict IPv4 and IPv6 Blackbox modules** (`ip_protocol_fallback: false`), scrape the same target list with distinct `ip_family` labels, evaluate a four-state PromQL truth table guarded by `up == 1`, and add a prober-level IPv6 egress canary so a broken prober pod never triggers false target outages.

Everything in this guide was verified live against **Blackbox Exporter v0.29.1**, **Prometheus v3.16.0**, and **Prometheus Operator v0.95.2** configuration schemas and source code.

## How `chooseProtocol` Actually Works (and Why Fallback Is DNS-Only)

A common misconception is that `ip_protocol_fallback: true` behaves like a browser and retries over IPv4 when an IPv6 TCP connection fails. Inspecting [Blackbox Exporter v0.29.1 `prober/utils.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/utils.go) (`chooseProtocol`, lines 33-132) and [`CONFIGURATION.md`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md) (lines 28-54) shows why that is not true:

1. **Defaults in [`config/config.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go) (lines 56-91):** Every network prober (`http`, `tcp`, `icmp`, `dns`, `grpc`, `websocket`) initializes `IPProtocolFallback: true`. In `chooseProtocol` (`prober/utils.go`, lines 53-59), when `preferred_ip_protocol` is `"ip6"` or omitted (`""`), Blackbox sets `IPProtocol = "ip6"` and `fallbackProtocol = "ip4"`. Any other non-empty value sets `IPProtocol = "ip4"` and `fallbackProtocol = "ip6"`.
2. **Strict mode (`ip_protocol_fallback: false`, lines 70-82):** Blackbox calls `resolver.LookupIP(ctx, IPProtocol, target)` for only `"ip4"` or `"ip6"`. If DNS returns no record in that family, `chooseProtocol` logs `Resolution with IP protocol failed` and returns an error immediately. Because `probe_ip_protocol` and `probe_ip_addr_hash` were already registered with default value `0`, the failed scrape exports `probe_success 0`, `probe_ip_protocol 0`, and `probe_ip_addr_hash 0`.
3. **Fallback mode (`ip_protocol_fallback: true`, lines 84-131):** Blackbox calls `resolver.LookupIPAddr(ctx, target)` to fetch both `A` and `AAAA` records. It scans the list for the first IP matching `preferred_ip_protocol`, storing any non-matching IP as `fallback`. Only if **zero** records exist in the preferred family does it select `fallback` and set `probe_ip_protocol` to the fallback family (`4` or `6`).
4. **No connect-time retry:** Once `chooseProtocol` returns a single `*net.IPAddr`, the prober dials only that single IP. If DNS returned both `AAAA` and `A`, `preferred_ip_protocol` is `"ip6"`, and the IPv6 TCP port refuses connections or drops packets, Blackbox fails the probe immediately without ever trying the IPv4 address.

```mermaid
flowchart TD
    A["chooseProtocol(IPProtocol, fallbackIPProtocol, target)"] --> B{"IPProtocol is empty or 'ip6'?"}
    B -->|"Yes"| C["Primary: ip6 / Fallback: ip4"]
    B -->|"No"| D["Primary: ip4 / Fallback: ip6"]

    C --> E{"ip_protocol_fallback == false?"}
    D --> E

    E -->|"Yes (strict)"| F["resolver.LookupIP(ctx, primary, target)"]
    F -->|"Record found"| G["Pick first IP / Set probe_ip_protocol (4 or 6) and hash"]
    F -->|"No record / DNS error"| H["Fail immediately: probe_success=0, probe_ip_protocol=0"]

    E -->|"No (fallback enabled)"| I["resolver.LookupIPAddr(ctx, target) (A + AAAA)"]
    I -->|"Primary family record exists"| J["Pick first primary IP / Set probe_ip_protocol (4 or 6)"]
    I -->|"Only opposite family exists"| K["Silent DNS fallback / Set probe_ip_protocol to opposite family"]
    I -->|"DNS error / no records"| H

    G --> L["Single dial attempt to chosen IP (NO connect-time fallback)"]
    J --> L
    K --> L
    L -->|"Connect + check OK"| M["probe_success=1"]
    L -->|"Connect / TLS / HTTP error"| N["probe_success=0 (probe_ip_protocol stays 4 or 6)"]
```

Putting all five real-world dual-stack states side by side makes the monitoring blind spots unmistakable:

| Real Target State (DNS + Listeners) | Default Single Probe (`ip6`, `fallback: true`) | IPv4-Pinned Single Probe (`ip4`, `fallback: true`) | Separate Strict IPv4 + IPv6 Probes (`fallback: false`) |
|---|---|---|---|
| Both `A` + `AAAA` healthy | `probe_success 1`, `probe_ip_protocol 6` | `probe_success 1`, `probe_ip_protocol 4` | `ipv4=1 (proto 4)`, `ipv6=1 (proto 6)` -> Healthy |
| IPv4 down, IPv6 healthy (`A` + `AAAA` exist) | `probe_success 1`, `probe_ip_protocol 6` (**IPv4 outage hidden**) | `probe_success 0`, `probe_ip_protocol 4` (looks like total outage) | `ipv4=0 (proto 4)`, `ipv6=1 (proto 6)` -> **Partial IPv4-only alert** |
| IPv6 down, IPv4 healthy (`A` + `AAAA` exist) | `probe_success 0`, `probe_ip_protocol 6` (**looks like total outage**) | `probe_success 1`, `probe_ip_protocol 4` (**IPv6 outage hidden**) | `ipv4=1 (proto 4)`, `ipv6=0 (proto 6)` -> **Partial IPv6-only alert** |
| `AAAA` deleted, `A` healthy | `probe_success 1`, `probe_ip_protocol 4` (**missing AAAA hidden**) | `probe_success 1`, `probe_ip_protocol 4` (**missing AAAA hidden**) | `ipv4=1 (proto 4)`, `ipv6=0 (proto 0)` -> **Partial IPv6-only alert** |
| Both IPv4 and IPv6 down | `probe_success 0`, `probe_ip_protocol 6` | `probe_success 0`, `probe_ip_protocol 4` | `ipv4=0`, `ipv6=0` -> **Total dual-stack outage (critical)** |

## Reproduce the Dual-Stack States Locally

You can reproduce the dual-stack healthy, partial-outage, and missing-`AAAA` truth-table states in under a minute with `quay.io/prometheus/blackbox-exporter:v0.29.1` and tiny Python HTTP/1.1 listeners on `127.0.0.1` and `[::1]` (stopping both listeners reproduces the fifth row, total dual-stack outage).

First, create a minimal `blackbox.yml` comparing the default module against strict `http_2xx_ipv4` and `http_2xx_ipv6` modules:

```yaml
# blackbox-lab.yml
modules:
  http_2xx_default:
    prober: http
    timeout: 5s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      method: GET
      # Implicit defaults: preferred_ip_protocol: "ip6", ip_protocol_fallback: true

  http_2xx_ipv4:
    prober: http
    timeout: 5s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      method: GET
      preferred_ip_protocol: "ip4"
      ip_protocol_fallback: false

  http_2xx_ipv6:
    prober: http
    timeout: 5s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      method: GET
      preferred_ip_protocol: "ip6"
      ip_protocol_fallback: false
```

Start Blackbox Exporter v0.29.1 with `--log.prober=debug` and a custom `/etc/hosts` mapping `both-up.test`, `v4-down.test`, and `v6-down.test` to both `127.0.0.1` and `::1`, while `no-aaaa.test` maps only to `127.0.0.1` (simulating a deleted `AAAA` record):

```bash
# Run on a host with IPv6 loopback enabled (::1)
docker run -d --name bbx-dualstack-lab --network host \
  -v "$PWD/blackbox-lab.yml:/etc/blackbox_exporter/config.yml:ro" \
  -v "$PWD/hosts:/etc/hosts:ro" \
  quay.io/prometheus/blackbox-exporter:v0.29.1 \
  --config.file=/etc/blackbox_exporter/config.yml \
  --web.listen-address=127.0.0.1:19115 \
  --log.prober=debug

for target in \
  "http://both-up.test:18081/healthz" \
  "http://v4-down.test:18082/healthz" \
  "http://v6-down.test:18083/healthz" \
  "http://no-aaaa.test:18084/healthz"; do
  echo "--- TARGET: $target ---"
  for mod in http_2xx_default http_2xx_ipv4 http_2xx_ipv6; do
    curl -sS "http://127.0.0.1:19115/probe?module=$mod&target=$target" \
      | grep -E '^(probe_success|probe_ip_protocol|probe_ip_addr_hash|probe_http_status_code) ' \
      | tr '\n' ' '
    echo " [$mod]"
  done
done
```

Observed live output from Blackbox Exporter v0.29.1:

```text
--- TARGET: http://both-up.test:18081/healthz ---
probe_http_status_code 200 probe_ip_addr_hash 1.751717746e+09 probe_ip_protocol 6 probe_success 1  [http_2xx_default]
probe_http_status_code 200 probe_ip_addr_hash 3.668918509e+09 probe_ip_protocol 4 probe_success 1  [http_2xx_ipv4]
probe_http_status_code 200 probe_ip_addr_hash 1.751717746e+09 probe_ip_protocol 6 probe_success 1  [http_2xx_ipv6]

--- TARGET: http://v4-down.test:18082/healthz ---
probe_http_status_code 200 probe_ip_addr_hash 1.751717746e+09 probe_ip_protocol 6 probe_success 1  [http_2xx_default]
probe_http_status_code 0   probe_ip_addr_hash 3.668918509e+09 probe_ip_protocol 4 probe_success 0  [http_2xx_ipv4]
probe_http_status_code 200 probe_ip_addr_hash 1.751717746e+09 probe_ip_protocol 6 probe_success 1  [http_2xx_ipv6]

--- TARGET: http://v6-down.test:18083/healthz ---
probe_http_status_code 0   probe_ip_addr_hash 1.751717746e+09 probe_ip_protocol 6 probe_success 0  [http_2xx_default]
probe_http_status_code 200 probe_ip_addr_hash 3.668918509e+09 probe_ip_protocol 4 probe_success 1  [http_2xx_ipv4]
probe_http_status_code 0   probe_ip_addr_hash 1.751717746e+09 probe_ip_protocol 6 probe_success 0  [http_2xx_ipv6]

--- TARGET: http://no-aaaa.test:18084/healthz ---
probe_http_status_code 200 probe_ip_addr_hash 3.668918509e+09 probe_ip_protocol 4 probe_success 1  [http_2xx_default]
probe_http_status_code 200 probe_ip_addr_hash 3.668918509e+09 probe_ip_protocol 4 probe_success 1  [http_2xx_ipv4]
probe_http_status_code 0   probe_ip_addr_hash 0               probe_ip_protocol 0 probe_success 0  [http_2xx_ipv6]
```

Inspecting `&debug=true` makes the difference between silent DNS fallback (`utils.go:130`), strict DNS failure (`utils.go:80`), and single-IP connect failure (`http.go:584`) crystal clear:

```text
# no-aaaa.test with http_2xx_default (silent DNS fallback to IPv4):
level=DEBUG source=utils.go:61  msg="Resolving target address" target=no-aaaa.test ip_protocol=ip6
level=DEBUG source=utils.go:130 msg="Resolved target address"  target=no-aaaa.test ip=127.0.0.1
level=DEBUG source=http.go:199  msg="Making HTTP request"      url=http://127.0.0.1:18084/healthz host=no-aaaa.test:18084
level=DEBUG source=handler.go:138 msg="Probe succeeded"

# no-aaaa.test with http_2xx_ipv6 (strict failure, probe_ip_protocol=0):
level=DEBUG source=utils.go:61  msg="Resolving target address" target=no-aaaa.test ip_protocol=ip6
level=ERROR source=utils.go:80  msg="Resolution with IP protocol failed" target=no-aaaa.test ip_protocol=ip6 err="address no-aaaa.test: no suitable address found"
level=ERROR source=handler.go:140 msg="Probe failed"

# v6-down.test with http_2xx_default (AAAA exists -> dials ::1 only -> NO fallback to 127.0.0.1):
level=DEBUG source=utils.go:107 msg="Resolved target address"  target=v6-down.test ip=::1
level=ERROR source=http.go:584  msg="Error for HTTP request"   err="Get \"http://[::1]:18083/healthz\": dial tcp [::1]:18083: connect: connection refused"
level=ERROR source=handler.go:140 msg="Probe failed"
```

Notice one practical v0.29.1 flag detail: in [`main.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go) (line 55), `--log.prober` defaults to `info`. If you query `/probe?...&debug=true` against a default deployment without `--log.prober=debug`, you will see `INFO` and `ERROR` lines, but not the `DEBUG` lines showing which exact IP `chooseProtocol` resolved.

Compare that with running `http_2xx_ipv6` from an **IPv4-only Docker bridge container** (no IPv6 default route) against a dual-stack hostname resolving to `2001:db8::10`:

```text
level=ERROR source=http.go:584 msg="Error for HTTP request" module=http_2xx_ipv6 target=http://dualstack-ext.test/ err="Get \"http://[2001:db8::10]/\": dial tcp [2001:db8::10]:80: connect: network is unreachable"
```

That `connect: network is unreachable` error is the classic signature of a missing IPv6 route on the **prober**, not on the target. We will guard against it with an IPv6 egress canary in the alerting section below.

## Prober Support Matrix and Three Subtle v0.29.1 Caveats

Before writing production modules, check how each Blackbox Exporter v0.29.1 prober actually uses the IP returned by `chooseProtocol`:

| Prober | `preferred_ip_protocol` & `ip_protocol_fallback` | `source_ip_address` | Transport Pinned Strictly to Resolved IP? | Verified v0.29.1 Source Behavior |
|---|---|---|---|---|
| `http` (HTTP/1.1 & HTTP/2) | Yes | No | **Initial hop only** | [`prober/http.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go) lines 403-540 rewrite `targetURL.Host` to the literal IP and preserve `Host` + TLS SNI. Redirect hops bypass `chooseProtocol`. |
| `http` (`enable_http3: true`) | Yes (DNS check only) | No | **No** | `prober/http.go` line 503 skips IP rewriting when `httpConfig.UseHTTP3` is true; `quic-go` resolves the hostname itself. |
| `tcp` | Yes | Yes | **Yes** (`tcp4` / `tcp6`) | [`prober/tcp.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/tcp.go) lines 38-86 dial `tcp4` or `tcp6` directly to `ip.String()` and set `tlsConfig.ServerName = targetAddress`. |
| `icmp` | Yes | Yes | **Yes** (`udp4`/`ip4` or `udp6`/`ip6`) | [`prober/icmp.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/icmp.go) lines 86-185 select ICMPv4 vs ICMPv6 echo sockets directly for `dstIPAddr`. |
| `dns` | Yes | Yes | **Yes** (`udp4`/`udp6`/`tcp4`/`tcp6`) | [`prober/dns.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/dns.go) lines 198-264 set `client.Net = transport + "4"|"6"` and send the DNS exchange to `ip.String()`. |
| `websocket` | Yes | No | **Yes** | [`prober/websocket.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/websocket.go) lines 71-101 dial `ip.String()` inside a custom `NetDialContext` closure. |
| `grpc` | Yes (DNS check only) | No | **No (v0.29.1 caveat)** | [`prober/grpc.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/grpc.go) lines 152-187 run `chooseProtocol`, write the IP to `targetURL.Host`, then pass `targetHost + ":" + targetPort` to `grpc.NewClient(...)`, letting gRPC re-resolve the hostname. |
| `unix` | No | No | N/A | Local Unix domain sockets only (`config/config.go` lines 374-379). |

Three edge cases deserve explicit attention because they silently invalidate strict dual-stack checks if overlooked:

### 1. HTTP Redirects Can Silently Cross Address Families

In [`prober/http.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go) (lines 403-411, 488-514, and 211-223), Blackbox calls `chooseProtocol` once for the initial target URL and rewrites `targetURL.Host` to the resolved IP literal (`[::1]:18085`). When the initial endpoint returns a `301`/`302` redirect to a hostname (for example `http://example.com` redirecting to `https://www.example.com/healthz`), Go's `http.Client` follows the `Location` header using `NoServerNameTransport` backed by Go's standard `net.Dialer` - which has RFC 6555/8305 dual-stack fallback enabled by default.

We confirmed this live against Blackbox Exporter v0.29.1 by pointing `http_2xx_ipv6` (`ip_protocol_fallback: false`) at `http://redirect.test:18085/start` (listening on IPv6), which redirected to `http://v6-down.test:18083/healthz` (listening **only** on IPv4 `127.0.0.1`, refusing IPv6):

```text
# Metrics returned by http_2xx_ipv6:
probe_http_redirects 1
probe_http_status_code 200
probe_ip_protocol 6
probe_success 1

# &debug=true excerpt:
level=DEBUG source=utils.go:74  msg="Resolved target address" target=redirect.test ip=::1
level=DEBUG source=http.go:199  msg="Making HTTP request"     url=http://[::1]:18085/start host=redirect.test:18085
level=INFO  source=http.go:489  msg="Received redirect"       location=http://v6-down.test:18083/healthz
level=DEBUG source=http.go:199  msg="Making HTTP request"     url=http://v6-down.test:18083/healthz host=""
level=DEBUG source=http.go:589  msg="Received HTTP response"  status_code=200
level=DEBUG source=handler.go:138 msg="Probe succeeded"
```

Even with `ip_protocol_fallback: false`, the probe reported `probe_success 1` and `probe_ip_protocol 6` even though the redirect destination was completely dead on IPv6.

**Mitigation:** Always probe the canonical final URL directly (for example `https://api.example.com/healthz`) for strict dual-stack checks. If you also need to monitor an HTTP-to-HTTPS redirector over both address families, probe it with a dedicated `follow_redirects: false` module (and `valid_status_codes: [301, 302]`), as covered in [Separate Redirect Availability from Final-Page Latency in Blackbox](https://oneuptime.com/blog/post/2026-12-02-blackbox-redirect-availability-latency/view).

### 2. HTTP Proxies with `skip_resolve_phase_with_proxy: true`

In `prober/http.go` (lines 403 and 799-802), setting `skip_resolve_phase_with_proxy: true` alongside `proxy_url` or `proxy_from_environment: true` skips `chooseProtocol` entirely. Neither `preferred_ip_protocol` nor `ip_protocol_fallback` applies, and `probe_ip_protocol` is not exported because the upstream proxy decides whether to dial IPv4 or IPv6.

### 3. Raw IP Literals in a Shared Dual-Stack Target List

Never put a raw IP literal such as `http://203.0.113.10/healthz` into a target list shared by both IPv4 and IPv6 jobs. In v0.29.1, `http_2xx_ipv6` passes `127.0.0.1` to `resolver.LookupIP(ctx, "ip6", "127.0.0.1")`, which fails deterministically with `address 127.0.0.1: no suitable address found` (`probe_ip_protocol 0`, `probe_success 0`). Always probe DNS hostnames in dual-stack jobs.

## Production `blackbox.yml` with Strict IPv4 and IPv6 Modules

Define dedicated paired modules for every protocol you probe, explicitly setting both `preferred_ip_protocol` and `ip_protocol_fallback: false` on every module:

```yaml
# blackbox.yml
modules:
  http_2xx_ipv4:
    prober: http
    timeout: 8s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      valid_status_codes: [] # Defaults to 2xx
      method: GET
      preferred_ip_protocol: "ip4"
      ip_protocol_fallback: false

  http_2xx_ipv6:
    prober: http
    timeout: 8s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      valid_status_codes: [] # Defaults to 2xx
      method: GET
      preferred_ip_protocol: "ip6"
      ip_protocol_fallback: false

  # Optional: test HTTP->HTTPS redirectors without crossing IP families on hop 2
  http_redirect_ipv4:
    prober: http
    timeout: 8s
    http:
      valid_status_codes: [301, 302, 308]
      method: GET
      follow_redirects: false
      preferred_ip_protocol: "ip4"
      ip_protocol_fallback: false

  http_redirect_ipv6:
    prober: http
    timeout: 8s
    http:
      valid_status_codes: [301, 302, 308]
      method: GET
      follow_redirects: false
      preferred_ip_protocol: "ip6"
      ip_protocol_fallback: false

  tcp_connect_ipv4:
    prober: tcp
    timeout: 5s
    tcp:
      preferred_ip_protocol: "ip4"
      ip_protocol_fallback: false

  tcp_connect_ipv6:
    prober: tcp
    timeout: 5s
    tcp:
      preferred_ip_protocol: "ip6"
      ip_protocol_fallback: false

  icmp_ipv4:
    prober: icmp
    timeout: 5s
    icmp:
      preferred_ip_protocol: "ip4"
      ip_protocol_fallback: false

  icmp_ipv6:
    prober: icmp
    timeout: 5s
    icmp:
      preferred_ip_protocol: "ip6"
      ip_protocol_fallback: false
```

Keep module `timeout` below your Prometheus `scrape_timeout` minus Blackbox's `--timeout-offset` (default `0.5s`) so slow endpoints produce `up == 1` with `probe_success == 0` instead of aborting the scrape (see [Align Blackbox Probe Deadlines with Prometheus Scrape Timeouts](https://oneuptime.com/blog/post/2026-12-02-align-blackbox-probe-deadlines/view)).

Validate `blackbox.yml` before deploying:

```bash
docker run --rm \
  -v "$PWD/blackbox.yml:/etc/blackbox_exporter/config.yml:ro" \
  quay.io/prometheus/blackbox-exporter:v0.29.1 \
  --config.file=/etc/blackbox_exporter/config.yml --config.check
```

Observed output:

```text
time=2026-12-04T18:16:15.163Z level=INFO source=main.go:99 msg="Starting blackbox_exporter" version="(version=0.29.1, branch=HEAD, revision=ad91668339ca265f460c23fc422a27ba6d788db9)"
time=2026-12-04T18:16:15.166Z level=INFO source=config.go:144 msg="Configuration file change detected, reloading the configuration."
time=2026-12-04T18:16:15.166Z level=INFO source=main.go:108 msg="Config file is ok exiting..."
```

## Prometheus Scrape Configs and Kubernetes Operator `Probe` CRDs

To join IPv4 and IPv6 probe results cleanly in PromQL without creating duplicate-series collisions, both jobs must read the **same target list** and attach consistent target labels in `relabel_configs` (never `metric_relabel_configs`, so `up` and `probe_success` carry identical join labels):

```mermaid
flowchart LR
    SD["Shared Target File (dualstack-http.yml)"] --> J4["Job: blackbox-http-ipv4 (ip_family='ipv4', probe_group='http-dualstack')"]
    SD --> J6["Job: blackbox-http-ipv6 (ip_family='ipv6', probe_group='http-dualstack')"]
    CN["2+ Independent IPv6 References"] --> JC["Job: blackbox-egress-canary-ipv6 (probe_group='egress-canary')"]

    J4 -->|"GET /probe?module=http_2xx_ipv4"| BB["Dual-Stack Blackbox Exporter Pod"]
    J6 -->|"GET /probe?module=http_2xx_ipv6"| BB
    JC -->|"GET /probe?module=tcp_connect_ipv6"| BB

    BB -->|"Strict IPv4 (A record)"| T4["Target IPv4 Path"]
    BB -->|"Strict IPv6 (AAAA record)"| T6["Target IPv6 Path"]
    BB -->|"Strict IPv6 Egress Check"| TC["Canary IPv6 Endpoints"]

    BB -->|"probe_success + probe_ip_protocol"| PR["Prometheus (adds up + evaluates Dual-Stack Rules)"]
    PR --> AM["Alertmanager / OneUptime"]
```

### Standard Prometheus (`prometheus.yml` + Shared `file_sd_configs`)

Store your dual-stack target URLs once in `/etc/prometheus/targets/dualstack-http.yml` so IPv4 and IPv6 target lists can never drift out of sync:

```yaml
# /etc/prometheus/targets/dualstack-http.yml
- targets:
    - https://api.example.com/healthz
    - https://checkout.example.com/healthz
    - https://status.example.com/
  labels:
    service_tier: critical
```

Reference that shared file from both `blackbox-http-ipv4` and `blackbox-http-ipv6`, and add a third job probing at least two independent IPv6 egress canaries (in air-gapped clusters, point these at two independent dual-stack internal infrastructure services across separate failure domains):

```yaml
# prometheus.yml
global:
  scrape_interval: 30s
  evaluation_interval: 30s

rule_files:
  - /etc/prometheus/dualstack-alerts.yml

scrape_configs:
  - job_name: blackbox-http-ipv4
    metrics_path: /probe
    scrape_interval: 30s
    scrape_timeout: 10s
    params:
      module: [http_2xx_ipv4]
    file_sd_configs:
      - files:
          - /etc/prometheus/targets/dualstack-http.yml
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: ip_family
        replacement: ipv4
      - target_label: module
        replacement: http_2xx_ipv4
      - target_label: probe_group
        replacement: http-dualstack
      - target_label: prober
        replacement: blackbox-us-east
      - target_label: __address__
        replacement: blackbox-exporter.monitoring.svc:9115

  - job_name: blackbox-http-ipv6
    metrics_path: /probe
    scrape_interval: 30s
    scrape_timeout: 10s
    params:
      module: [http_2xx_ipv6]
    file_sd_configs:
      - files:
          - /etc/prometheus/targets/dualstack-http.yml
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: ip_family
        replacement: ipv6
      - target_label: module
        replacement: http_2xx_ipv6
      - target_label: probe_group
        replacement: http-dualstack
      - target_label: prober
        replacement: blackbox-us-east
      - target_label: __address__
        replacement: blackbox-exporter.monitoring.svc:9115

  - job_name: blackbox-egress-canary-ipv6
    metrics_path: /probe
    scrape_interval: 30s
    scrape_timeout: 10s
    params:
      module: [tcp_connect_ipv6]
    static_configs:
      - targets:
          - one.one.one.one:443
          - dns.google:443
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: ip_family
        replacement: ipv6
      - target_label: module
        replacement: tcp_connect_ipv6
      - target_label: probe_group
        replacement: egress-canary
      - target_label: prober
        replacement: blackbox-us-east
      - target_label: __address__
        replacement: blackbox-exporter.monitoring.svc:9115
```

Validate the Prometheus configuration with `promtool`:

```bash
docker run --rm \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  -v "$PWD/dualstack-alerts.yml:/etc/prometheus/dualstack-alerts.yml:ro" \
  -v "$PWD/dualstack-http.yml:/etc/prometheus/targets/dualstack-http.yml:ro" \
  --entrypoint promtool \
  quay.io/prometheus/prometheus:v3.16.0 \
  check config /etc/prometheus/prometheus.yml
```

### Kubernetes Prometheus Operator `Probe` CRDs (`v0.95.2`)

If you use kube-prometheus-stack or Prometheus Operator, watch one subtle detail verified in [Prometheus Operator v0.95.2 `pkg/prometheus/promcfg.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go) (lines 1746-1865): a `Probe` CRD puts `spec.module` into the HTTP query parameter `params: { module: [...] }`, **not** into a scraped metric label. If you set the same `spec.jobName` on two `Probe` CRDs without distinct `staticConfig.labels`, both probes produce identical label sets and collide in TSDB.

Leaving `spec.jobName` unset (so each `Probe` gets its own `job="probe/<namespace>/<name>"`) and attaching `ip_family`, `module`, `probe_group`, and `prober` in `staticConfig.labels` keeps series cleanly separated and lets the **exact same PromQL rules** work across vanilla Prometheus and Kubernetes:

```yaml
# probes-dualstack.yaml (validated against monitoring.coreos.com/v1 Probe CRD v0.95.2)
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: dualstack-http-ipv4
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  interval: 30s
  scrapeTimeout: 10s
  module: http_2xx_ipv4
  prober:
    url: blackbox-exporter.monitoring.svc:9115
    path: /probe
  targets:
    staticConfig:
      static:
        - https://api.example.com/healthz
        - https://checkout.example.com/healthz
        - https://status.example.com/
      labels:
        ip_family: ipv4
        module: http_2xx_ipv4
        probe_group: http-dualstack
        prober: blackbox-us-east
---
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: dualstack-http-ipv6
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  interval: 30s
  scrapeTimeout: 10s
  module: http_2xx_ipv6
  prober:
    url: blackbox-exporter.monitoring.svc:9115
    path: /probe
  targets:
    staticConfig:
      static:
        - https://api.example.com/healthz
        - https://checkout.example.com/healthz
        - https://status.example.com/
      labels:
        ip_family: ipv6
        module: http_2xx_ipv6
        probe_group: http-dualstack
        prober: blackbox-us-east
---
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: egress-canary-ipv6
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  interval: 30s
  scrapeTimeout: 10s
  module: tcp_connect_ipv6
  prober:
    url: blackbox-exporter.monitoring.svc:9115
    path: /probe
  targets:
    staticConfig:
      static:
        - one.one.one.one:443
        - dns.google:443
      labels:
        ip_family: ipv6
        module: tcp_connect_ipv6
        probe_group: egress-canary
        prober: blackbox-us-east
```

### Kubernetes Dual-Stack Networking Prerequisites for Blackbox Pods

Running `http_2xx_ipv6` from a Kubernetes cluster requires checking two distinct layers described in the [Kubernetes IPv4/IPv6 Dual-Stack documentation](https://kubernetes.io/docs/concepts/services-networking/dual-stack/):

1. **Pod outbound IPv6 connectivity (required for probing any IPv6 target):** Your Blackbox Exporter Pod must receive both an IPv4 and an IPv6 Pod IP from the CNI, and its node/VPC must route IPv6 egress. Verify directly before enabling IPv6 alerts:

```bash
# Confirm the Blackbox Pod has both an IPv4 and an IPv6 address
kubectl get pods -n monitoring -l app.kubernetes.io/name=prometheus-blackbox-exporter \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIPs}{"\n"}{end}'
```

2. **Service `ipFamilyPolicy: RequireDualStack` (required for IPv6 scraping and in-cluster dual-stack targets):** Setting `ipFamilyPolicy: RequireDualStack` on the Blackbox Exporter `Service` lets Prometheus scrape it over either IP family, and setting `ipFamilyPolicy: RequireDualStack` on **in-cluster target Services** ensures CoreDNS serves both `A` and `AAAA` records for those Services:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: blackbox-exporter
  namespace: monitoring
spec:
  type: ClusterIP
  ipFamilyPolicy: RequireDualStack
  ipFamilies:
    - IPv4
    - IPv6
  selector:
    app.kubernetes.io/name: prometheus-blackbox-exporter
  ports:
    - name: http
      port: 9115
      targetPort: 9115
```

If your cluster runs mixed IPv4-only and dual-stack node pools, pin the Blackbox Exporter Deployment to dual-stack nodes with a `nodeSelector` so a reschedule never silently lands the prober on an IPv4-only node.

## PromQL Alerts That Separate Partial, Total, and Prober-Egress Failures

Every Blackbox dual-stack dashboard and alert relies on a small set of metrics emitted by `prober/handler.go` and `prober/utils.go`:

| Metric | Labels / Values | What It Tells You |
|---|---|---|
| `up` | `0` or `1` (Prometheus scrape metric) | Whether Prometheus successfully scraped `/probe` (HTTP 200). Always guard target alerts with `up == 1`. |
| `probe_success` | `0` or `1` | Whether the synthetic probe succeeded over the chosen IP family. |
| `probe_ip_protocol` | `0`, `4`, or `6` | `0` when DNS failed before selecting an IP; `4` for IPv4; `6` for IPv6. Detects silent fallback and DNS vs connect errors. |
| `probe_ip_addr_hash` | 32-bit FNV-1a hash (or `0` on DNS failure) | Tracks which specific IPv4 or IPv6 backend IP answered; spikes in `changes(probe_ip_addr_hash[15m])` highlight round-robin DNS flapping. |
| `probe_dns_lookup_time_seconds` | Seconds (gauge) | Latency spent inside `chooseProtocol` resolving `A` / `AAAA` records. |
| `probe_http_duration_seconds` | `phase="resolve\|connect\|tls\|processing\|transfer"` | Isolates whether IPv6 degradation is happening in DNS, TCP handshake (MTU/routing), TLS, or origin processing. |

Always keep scrape-layer failures (`up == 0`) separate from target-layer failures (`probe_success == 0 and up == 1`), as detailed in [Alert Separately on Blackbox Scrape Failures and Target Probe Failures](https://oneuptime.com/blog/post/2026-12-04-alert-separately-blackbox-scrape-vs-target-probe-failures/view). Once `up == 1` is verified, route every dual-stack probe outcome through a single non-overlapping decision flow:

```mermaid
flowchart TD
    S{"Scrape succeeded? (up == 1)"} -->|"No (up == 0)"| S0["Handled by Blackbox scrape/exporter alerts (not a target outage)"]
    S -->|"Yes (up == 1)"| T{"Target IPv4 + IPv6 probe_success pair"}
    S -->|"Yes (up == 1)"| EC{"All IPv6 egress canaries on prober failed?"}
    S -->|"Yes (up == 1)"| F{"Any passing probe has probe_ip_protocol != expected?"}

    T -->|"ipv4 == 0 AND ipv6 == 0"| A1["Fire DualStackTotalOutage (critical - App On-Call)"]
    T -->|"ipv4 == 0 AND ipv6 == 1"| A3["Fire DualStackIPv4OnlyDown (warning - App/Net On-Call)"]
    T -->|"ipv4 == 1 AND ipv6 == 0"| C{"Prober IPv6 egress lost?"}
    T -->|"ipv4 == 1 AND ipv6 == 1"| OK["Healthy dual-stack target - no outage alert"]

    C -->|"Yes (unless on prober)"| SUP["Suppress DualStackIPv6OnlyDown for this prober"]
    C -->|"No"| A2["Fire DualStackIPv6OnlyDown (warning - App/Net On-Call)"]

    EC -->|"Yes (max by prober == 0)"| E["Fire BlackboxProberIPv6EgressLost (critical - Platform)"]
    EC -->|"No"| ECOK["Prober IPv6 egress healthy"]

    F -->|"Yes (ipv6!=6 or ipv4!=4)"| A4["Fire BlackboxUnexpectedIPProtocolFallback (warning - Config Drift)"]
    F -->|"No"| FOK["Strict family isolation confirmed"]
```

Notice two intentional design choices in the alert rules below:

1. **`DualStackTotalOutage` aggregates with `max by (instance, prober, probe_group)`** so the firing alert does not inherit a misleading `ip_family="ipv4"` label from the left-hand side of the join.
2. **`BlackboxProberIPv6EgressLost` uses `max by (prober) (...) == 0` across 2+ independent IPv6 canaries.** If one external reference has a transient blip, `max` stays `1`, so real IPv6 alerts keep firing. If **all** canaries fail from `blackbox-us-east`, `max` drops to `0`, paging platform/network engineers once and suppressing per-target `DualStackIPv6OnlyDown` alerts **only** for `prober="blackbox-us-east"` while `blackbox-eu-west` continues alerting normally.

```yaml
# dualstack-alerts.yml
groups:
  - name: blackbox-dualstack-alerts
    rules:
      # 1. Prober-level IPv6 egress self-check
      - alert: BlackboxProberIPv6EgressLost
        expr: |
          max by (prober) (
            probe_success{probe_group="egress-canary", ip_family="ipv6"}
            and up == 1
          ) == 0
        for: 1m
        labels:
          severity: critical
          component: blackbox-prober-network
        annotations:
          summary: "Blackbox prober {{ $labels.prober }} lost IPv6 egress"
          description: "All IPv6 egress canary probes from {{ $labels.prober }} failed while scrapes succeeded. Per-target DualStackIPv6OnlyDown alerts from this prober are suppressed until IPv6 egress is restored."

      # 2. Total dual-stack outage (BOTH IPv4 and IPv6 failed)
      - alert: DualStackTotalOutage
        expr: |
          (
            max by (instance, prober, probe_group) (
              probe_success{probe_group="http-dualstack", ip_family="ipv4"} == 0
              and up == 1
            )
          )
          and
          (
            max by (instance, prober, probe_group) (
              probe_success{probe_group="http-dualstack", ip_family="ipv6"} == 0
              and up == 1
            )
          )
        for: 2m
        labels:
          severity: critical
          component: target-probe
          outage_scope: total-dualstack
        annotations:
          summary: "Total dual-stack outage for {{ $labels.instance }}"
          description: "Both strict IPv4 and strict IPv6 probes failed for {{ $labels.instance }} from {{ $labels.prober }}."

      # 3. Partial outage: IPv6 only down (IPv4 healthy, prober IPv6 egress healthy)
      - alert: DualStackIPv6OnlyDown
        expr: |
          (
            probe_success{probe_group="http-dualstack", ip_family="ipv6"} == 0
            and up == 1
          )
          and on (instance, prober, probe_group)
          (
            probe_success{probe_group="http-dualstack", ip_family="ipv4"} == 1
            and up == 1
          )
          unless on (prober)
          (
            max by (prober) (
              probe_success{probe_group="egress-canary", ip_family="ipv6"}
              and up == 1
            ) == 0
          )
        for: 3m
        labels:
          severity: warning
          component: target-probe
          outage_scope: ipv6-only
        annotations:
          summary: "Partial dual-stack outage (IPv6 down, IPv4 up) for {{ $labels.instance }}"
          description: "Strict IPv6 probe ({{ $labels.module }}) failed for {{ $labels.instance }} from {{ $labels.prober }} while IPv4 remains healthy. Check AAAA DNS records, IPv6 listener bindings, and IPv6 routing."

      # 4. Partial outage: IPv4 only down (IPv6 healthy)
      - alert: DualStackIPv4OnlyDown
        expr: |
          (
            probe_success{probe_group="http-dualstack", ip_family="ipv4"} == 0
            and up == 1
          )
          and on (instance, prober, probe_group)
          (
            probe_success{probe_group="http-dualstack", ip_family="ipv6"} == 1
            and up == 1
          )
        for: 3m
        labels:
          severity: warning
          component: target-probe
          outage_scope: ipv4-only
        annotations:
          summary: "Partial dual-stack outage (IPv4 down, IPv6 up) for {{ $labels.instance }}"
          description: "Strict IPv4 probe ({{ $labels.module }}) failed for {{ $labels.instance }} from {{ $labels.prober }} while IPv6 remains healthy. A default preferred_ip_protocol=ip6 check would have missed this outage."

      # 5. Config drift / silent fallback guard
      - alert: BlackboxUnexpectedIPProtocolFallback
        expr: |
          (
            probe_success{probe_group="http-dualstack", ip_family="ipv6"} == 1
            and up == 1
            and probe_ip_protocol{probe_group="http-dualstack", ip_family="ipv6"} != 6
          )
          or
          (
            probe_success{probe_group="http-dualstack", ip_family="ipv4"} == 1
            and up == 1
            and probe_ip_protocol{probe_group="http-dualstack", ip_family="ipv4"} != 4
          )
        for: 2m
        labels:
          severity: warning
          component: blackbox-config
        annotations:
          summary: "Unexpected IP protocol fallback on {{ $labels.instance }} ({{ $labels.module }})"
          description: "Module {{ $labels.module }} expected {{ $labels.ip_family }} for {{ $labels.instance }} from {{ $labels.prober }} but resolved to the opposite IP family. Verify ip_protocol_fallback: false in blackbox.yml."
```

If you still run a legacy single-probe module (`module="http_2xx"`) during a gradual migration, add one extra migration guard watching `probe_ip_protocol{module="http_2xx"} == 4 and probe_success == 1` on dual-stack targets to catch silent `AAAA` deletions before cutover is finished. And if you operate IPv6-primary clusters where IPv4 egress can break independently (for example NAT64 or NAT44 egress pool exhaustion), mirror `egress-canary` with `tcp_connect_ipv4` and add the same `unless on (prober)` clause to `DualStackIPv4OnlyDown`.

## Unit-Test All Seven Dual-Stack Scenarios with `promtool`

Never deploy multi-vector PromQL joins without automated unit tests. The test suite below verifies all four truth-table states, prober-scoped IPv6 egress suppression (confirming `blackbox-eu-west` still alerts when `blackbox-us-east` loses IPv6 egress), single-canary blip resilience, `up == 0` scrape failure isolation, and protocol fallback config drift:

```yaml
# dualstack-alerts-test.yml
rule_files:
  - dualstack-alerts.yml

evaluation_interval: 30s

tests:
  - name: both-stacks-healthy
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'probe_ip_protocol{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '4+0x12'
      - series: 'up{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
      - series: 'probe_ip_protocol{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '6+0x12'
      - series: 'up{job="blackbox-egress-canary-ipv6",instance="one.one.one.one:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-egress-canary-ipv6",instance="one.one.one.one:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '1+0x12'
    alert_rule_test:
      - eval_time: 5m
        alertname: DualStackTotalOutage
        exp_alerts: []
      - eval_time: 5m
        alertname: DualStackIPv6OnlyDown
        exp_alerts: []
      - eval_time: 5m
        alertname: DualStackIPv4OnlyDown
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxProberIPv6EgressLost
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxUnexpectedIPProtocolFallback
        exp_alerts: []

  - name: partial-outage-ipv6-only-with-one-canary-blip
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'up{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '0+0x12'
      - series: 'up{job="blackbox-egress-canary-ipv6",instance="one.one.one.one:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-egress-canary-ipv6",instance="one.one.one.one:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '1+0x12'
      - series: 'up{job="blackbox-egress-canary-ipv6",instance="dns.google:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-egress-canary-ipv6",instance="dns.google:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '0+0x12'
    alert_rule_test:
      - eval_time: 5m
        alertname: DualStackIPv6OnlyDown
        exp_alerts:
          - exp_labels:
              severity: warning
              component: target-probe
              outage_scope: ipv6-only
              job: blackbox-http-ipv6
              instance: https://api.example.com/healthz
              prober: blackbox-us-east
              probe_group: http-dualstack
              ip_family: ipv6
              module: http_2xx_ipv6
            exp_annotations:
              summary: "Partial dual-stack outage (IPv6 down, IPv4 up) for https://api.example.com/healthz"
              description: "Strict IPv6 probe (http_2xx_ipv6) failed for https://api.example.com/healthz from blackbox-us-east while IPv4 remains healthy. Check AAAA DNS records, IPv6 listener bindings, and IPv6 routing."
      - eval_time: 5m
        alertname: DualStackTotalOutage
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxProberIPv6EgressLost
        exp_alerts: []

  - name: partial-outage-ipv4-only
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '0+0x12'
      - series: 'up{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
    alert_rule_test:
      - eval_time: 5m
        alertname: DualStackIPv4OnlyDown
        exp_alerts:
          - exp_labels:
              severity: warning
              component: target-probe
              outage_scope: ipv4-only
              job: blackbox-http-ipv4
              instance: https://api.example.com/healthz
              prober: blackbox-us-east
              probe_group: http-dualstack
              ip_family: ipv4
              module: http_2xx_ipv4
            exp_annotations:
              summary: "Partial dual-stack outage (IPv4 down, IPv6 up) for https://api.example.com/healthz"
              description: "Strict IPv4 probe (http_2xx_ipv4) failed for https://api.example.com/healthz from blackbox-us-east while IPv6 remains healthy. A default preferred_ip_protocol=ip6 check would have missed this outage."
      - eval_time: 5m
        alertname: DualStackTotalOutage
        exp_alerts: []

  - name: total-dualstack-outage
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '0+0x12'
      - series: 'up{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '0+0x12'
    alert_rule_test:
      - eval_time: 5m
        alertname: DualStackTotalOutage
        exp_alerts:
          - exp_labels:
              severity: critical
              component: target-probe
              outage_scope: total-dualstack
              instance: https://api.example.com/healthz
              prober: blackbox-us-east
              probe_group: http-dualstack
            exp_annotations:
              summary: "Total dual-stack outage for https://api.example.com/healthz"
              description: "Both strict IPv4 and strict IPv6 probes failed for https://api.example.com/healthz from blackbox-us-east."
      - eval_time: 5m
        alertname: DualStackIPv6OnlyDown
        exp_alerts: []
      - eval_time: 5m
        alertname: DualStackIPv4OnlyDown
        exp_alerts: []

  - name: prober-ipv6-egress-lost-scoped-suppression
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-egress-canary-ipv6",instance="one.one.one.one:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-egress-canary-ipv6",instance="one.one.one.one:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '0+0x12'
      - series: 'up{job="blackbox-egress-canary-ipv6",instance="dns.google:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-egress-canary-ipv6",instance="dns.google:443",prober="blackbox-us-east",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '0+0x12'
      - series: 'up{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'up{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '0+0x12'
      - series: 'up{job="blackbox-egress-canary-ipv6",instance="one.one.one.one:443",prober="blackbox-eu-west",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-egress-canary-ipv6",instance="one.one.one.one:443",prober="blackbox-eu-west",probe_group="egress-canary",ip_family="ipv6",module="tcp_connect_ipv6"}'
        values: '1+0x12'
      - series: 'up{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-eu-west",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-eu-west",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'up{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-eu-west",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-eu-west",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '0+0x12'
    alert_rule_test:
      - eval_time: 5m
        alertname: BlackboxProberIPv6EgressLost
        exp_alerts:
          - exp_labels:
              severity: critical
              component: blackbox-prober-network
              prober: blackbox-us-east
            exp_annotations:
              summary: "Blackbox prober blackbox-us-east lost IPv6 egress"
              description: "All IPv6 egress canary probes from blackbox-us-east failed while scrapes succeeded. Per-target DualStackIPv6OnlyDown alerts from this prober are suppressed until IPv6 egress is restored."
      - eval_time: 5m
        alertname: DualStackIPv6OnlyDown
        exp_alerts:
          - exp_labels:
              severity: warning
              component: target-probe
              outage_scope: ipv6-only
              job: blackbox-http-ipv6
              instance: https://api.example.com/healthz
              prober: blackbox-eu-west
              probe_group: http-dualstack
              ip_family: ipv6
              module: http_2xx_ipv6
            exp_annotations:
              summary: "Partial dual-stack outage (IPv6 down, IPv4 up) for https://api.example.com/healthz"
              description: "Strict IPv6 probe (http_2xx_ipv6) failed for https://api.example.com/healthz from blackbox-eu-west while IPv4 remains healthy. Check AAAA DNS records, IPv6 listener bindings, and IPv6 routing."

  - name: scrape-failure-does-not-trigger-target-outage
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv4",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv4",module="http_2xx_ipv4"}'
        values: '1+0x12'
      - series: 'up{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '0+0x12'
      - series: 'probe_success{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '0+0x12'
    alert_rule_test:
      - eval_time: 5m
        alertname: DualStackIPv6OnlyDown
        exp_alerts: []
      - eval_time: 5m
        alertname: DualStackTotalOutage
        exp_alerts: []

  - name: unexpected-protocol-fallback
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
      - series: 'probe_success{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '1+0x12'
      - series: 'probe_ip_protocol{job="blackbox-http-ipv6",instance="https://api.example.com/healthz",prober="blackbox-us-east",probe_group="http-dualstack",ip_family="ipv6",module="http_2xx_ipv6"}'
        values: '4+0x12'
    alert_rule_test:
      - eval_time: 5m
        alertname: BlackboxUnexpectedIPProtocolFallback
        exp_alerts:
          - exp_labels:
              severity: warning
              component: blackbox-config
              job: blackbox-http-ipv6
              instance: https://api.example.com/healthz
              prober: blackbox-us-east
              probe_group: http-dualstack
              ip_family: ipv6
              module: http_2xx_ipv6
            exp_annotations:
              summary: "Unexpected IP protocol fallback on https://api.example.com/healthz (http_2xx_ipv6)"
              description: "Module http_2xx_ipv6 expected ipv6 for https://api.example.com/healthz from blackbox-us-east but resolved to the opposite IP family. Verify ip_protocol_fallback: false in blackbox.yml."
```

Run both lint and unit tests in CI with Prometheus v3.16.0:

```bash
docker run --rm -v "$PWD:/work:ro" --entrypoint promtool \
  quay.io/prometheus/prometheus:v3.16.0 check rules /work/dualstack-alerts.yml

docker run --rm -v "$PWD:/work:ro" --entrypoint promtool \
  quay.io/prometheus/prometheus:v3.16.0 test rules /work/dualstack-alerts-test.yml
```

Observed output:

```text
Checking /work/dualstack-alerts.yml
  SUCCESS: 5 rules found

Processing test file: /work/dualstack-alerts-test.yml
  SUCCESS
```

## Troubleshooting Dual-Stack Blackbox Signatures

When a partial dual-stack alert fires, query `/probe?module=<mod>&target=<url>&debug=true` directly against the Blackbox Exporter pod and match the metric + log signature:

| Metric & `&debug=true` Signature | Root Cause | Action |
|---|---|---|
| `probe_success 0`, `probe_ip_protocol 0`, `no suitable address found` | Missing `AAAA` (or `A`) DNS record, OR a raw IP literal was placed in a dual-stack target list | Run `dig +short AAAA <host>` from the prober pod; restore DNS records or remove IP literals from dual-stack lists |
| `probe_success 0`, `probe_ip_protocol 6`, `connect: network is unreachable` | Blackbox host, container, or Kubernetes Pod lacks an IPv6 address or default IPv6 route | Verify `status.podIPs`, `ip -6 route`, and dual-stack CNI/egress gateway; check `BlackboxProberIPv6EgressLost` |
| `probe_success 0`, `probe_ip_protocol 6`, `connect: connection refused` or `i/o timeout` (while IPv4 returns `1`) | Real target-side IPv6 outage (load balancer listener, security group, IPv6 BGP/firewall drop, or path MTU blackhole) | Inspect target ingress/LB IPv6 bindings, firewall rules, and `probe_http_duration_seconds{phase="connect"}` |
| `probe_success 1`, `probe_ip_protocol 4` on `http_2xx_ipv6` | Config drift: `ip_protocol_fallback: false` was removed or flipped to `true` and the target has no `AAAA` record | Restore `ip_protocol_fallback: false` in `blackbox.yml`, reload Blackbox, and fix the missing `AAAA` record |
| `probe_success 1`, `probe_ip_protocol 6`, `probe_http_redirects >= 1` while redirect target's IPv6 is dead | HTTP redirect bypassed `chooseProtocol` on hop 2+ and fell back to IPv4 via Go's dialer | Probe the canonical final URL directly, or split redirect testing into a `follow_redirects: false` module |
| `&debug=true` omits `Resolving target address` and `Resolved target address` lines | `--log.prober` defaults to `info` in v0.29.1 (`main.go:55`), suppressing `DEBUG` probe logs | Run Blackbox with `--log.prober=debug` (or reproduce against a temporary debug container) to see exact IP selection |

## Routing Partial vs. Total Dual-Stack Alerts into OneUptime

Once Prometheus distinguishes `outage_scope="total-dualstack"`, `outage_scope=~"ipv4-only|ipv6-only"`, and `component="blackbox-prober-network"`, forward Alertmanager webhooks into [OneUptime's Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager) or an [Incoming Request Monitor](https://oneuptime.com/docs/en/monitor/incoming-request-monitor):

- Route `outage_scope="total-dualstack"` (`severity="critical"`) to open a major customer-facing incident and update public status pages immediately.
- Route `outage_scope=~"ipv4-only|ipv6-only"` (`severity="warning"`) to a degraded-performance alert for the owning service/network team so IPv6-only or IPv4-only users are protected without falsely declaring total downtime.
- Route `component="blackbox-prober-network"` directly to platform/infrastructure on-call so a broken prober pod never pages application teams.

To catch ISP-specific or transit-provider IPv6 routing failures outside your own VPC, pair in-cluster dual-stack Blackbox Exporter checks with external [OneUptime Website Monitors](https://oneuptime.com/docs/en/monitor/website-monitor) and regional [Custom Probes](https://oneuptime.com/docs/en/probe/custom-probe) deployed across both IPv4-only and dual-stack networks.

## Summary

1. **Never rely on a single default Blackbox module for dual-stack services:** `ip_protocol_fallback: true` only falls back at DNS resolution time, hiding missing `AAAA` records and IPv4-only outages while making IPv6-only outages look like total outages.
2. **Define paired strict modules (`ip_protocol_fallback: false`):** Use dedicated `http_2xx_ipv4` / `http_2xx_ipv6` (and `tcp`/`icmp` pairs) so every probe tests exactly one address family and exports `probe_ip_protocol 0` on missing DNS records.
3. **Probe canonical URLs directly:** In Blackbox Exporter v0.29.1, HTTP redirect hops after hop 0 bypass `chooseProtocol` and can silently fall back to the opposite IP family.
4. **Share one target list with explicit `ip_family`, `module`, `probe_group`, and `prober` labels:** Keep IPv4 and IPv6 target lists synchronized via `file_sd_configs` or paired `Probe` CRDs without risking TSDB series collisions.
5. **Alert on the full dual-stack truth table with a prober IPv6 egress canary:** Separate `DualStackTotalOutage`, `DualStackIPv6OnlyDown`, `DualStackIPv4OnlyDown`, `BlackboxUnexpectedIPProtocolFallback`, and `BlackboxProberIPv6EgressLost`, and guard all of them with `up == 1` and `promtool test rules` in CI.
