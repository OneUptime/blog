# How to Investigate Blackbox HTTP 403s That Change with the Target Hostname

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Synthetic Monitoring, HTTP, Debugging, SRE

Description: Track down why Prometheus Blackbox Exporter returns HTTP 403 on one hostname and 200 on another, from IPv6 defaults and SNI drift to redirect auth stripping.

You add a new hostname to your Prometheus Blackbox Exporter target list using the exact same `http_2xx` module that already monitors twenty other endpoints. `https://api.example.com/health` stays green with `200 OK`, while `https://app.example.com/health` immediately fails with `probe_http_status_code 403` - even though both resolve to the same load balancer tier and `curl` from your workstation returns `200` on both.

When an HTTP `403 Forbidden` flips based on the target hostname, the culprit is rarely random. Changing the hostname changes what Blackbox Exporter puts on the wire (address family, TLS SNI, `Host` header, redirect chain, or proxy tunnel) and changes which edge security policy (WAF, CDN, Ingress vhost, or egress proxy allowlist) evaluates the request.

This guide traces every place in [`prometheus/blackbox_exporter` `v0.30.0`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/http.go) and [`prometheus/common` `v0.74.0`](https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go) where a hostname change alters the request, reproduces all six failure modes live against the `v0.30.0` binary, and gives you a copy-pasteable differential script, validated `blackbox.yml` fixes, and Prometheus alerting rules routed cleanly into OneUptime.

---

## Why Changing the Target Hostname Flips a 200 into a 403

A Blackbox HTTP probe does not simply pass a URL string to Go's `http.Get`. Between parsing `target=...` and reading the status code, `ProbeHTTP` resolves DNS itself, rewrites the URL to an IP literal, chooses TLS `ServerName`, injects default headers, negotiates HTTP/2, and runs custom redirect and transport wrappers. A different hostname can take a completely different path through that pipeline - or hit a stricter policy on the receiving edge.

```mermaid
flowchart LR
    T1["Target A (api.example.com)"] --> DNS1["chooseProtocol: A only -> IPv4"]
    DNS1 --> W1["SNI = api.example.com, Host = api.example.com"]
    W1 --> H1["UA: Blackbox-Exporter/0.30.0, no Accept"]
    H1 --> R1["Direct 200 (allowlisted IPv4, relaxed vhost)"]
    R1 --> OK["probe_http_status_code = 200"]

    T2["Target B (app.example.com)"] --> DNS2["AAAA present -> unallowlisted IPv6 egress"]
    DNS2 --> W2["Or SNI vs Host drift / strict CDN edge"]
    W2 --> H2["Or WAF flags UA, missing Accept, or H2 JA4"]
    H2 --> R2["Or absolute 302 strips Authorization header"]
    R2 --> ERR["probe_http_status_code = 403"]
```

Every hostname-dependent `403` in practice falls into one of six mechanisms.

### 1. Default IPv6 Preference Hits an Unallowlisted Egress Prefix

In [`config/config.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/config/config.go) (`DefaultHTTPProbe`, lines 56-59) and [`prober/utils.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/utils.go) (`chooseProtocol`, lines 53-59), Blackbox Exporter defaults to `preferred_ip_protocol: ip6` with `ip_protocol_fallback: true`:

```go
if IPProtocol == "ip6" || IPProtocol == "" {
    IPProtocol = "ip6"
    fallbackProtocol = "ip4"
} else {
    IPProtocol = "ip4"
    fallbackProtocol = "ip6"
}
```

When `ip_protocol_fallback` is `true`, `chooseProtocol` calls `resolver.LookupIPAddr` and selects the first IPv6 (`AAAA`) address if one exists, falling back to IPv4 (`A`) only when no `AAAA` record is returned (`prober/utils.go`, lines 84-131).

This creates an instant hostname split:

- **Hostname A** (`api-legacy.example.com`) publishes only an `A` record. Blackbox falls back to IPv4, egresses through your NAT Gateway's allowlisted IPv4 CIDR, and receives `200`.
- **Hostname B** (`app.example.com`) sits behind a dual-stack ALB, CloudFront distribution, or Cloudflare proxy with an `AAAA` record. Blackbox picks IPv6 (`probe_ip_protocol 6`), egresses over your cluster's IPv6 prefix (which nobody added to the WAF or Ingress IP allowlist), and receives `403`.

If you want explicit dual-stack visibility instead of silent fallback, see [Expose Partial Dual-Stack Outages with Separate Blackbox IPv4 and IPv6 Checks](https://oneuptime.com/blog/post/2026-12-04-expose-partial-dual-stack-outages-blackbox-ipv4-ipv6-checks/view).

### 2. Default `User-Agent`, Missing `Accept`, and Disabled Compression

Look at what Blackbox Exporter `v0.30.0` sends when a module configures no custom headers:

- **`User-Agent`**: [`prober/http.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/http.go) (lines 292 and 571-574) sets `User-Agent: Blackbox-Exporter/0.30.0` whenever `request.Header["User-Agent"]` is absent. (Releases prior to `v0.20.0` omitted `User-Agent`, causing Go's `net/http` to emit `Go-http-client/1.1` or `Go-http-client/2.0`, while `v0.20.0` through `v0.27.0` sent `Blackbox Exporter/<version>` with a space before `v0.28.0` hyphenated it to `Blackbox-Exporter/<version>`; many WAF rules still match all three patterns.)
- **No `Accept` header**: Unlike `curl` (which sends `Accept: */*`) and browsers (which send a full `Accept: text/html,...` list), Blackbox sends no `Accept` header at all.
- **No `Accept-Encoding` header**: [`prometheus/common/config/http_config.go`](https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go) (line 659) hardcodes `DisableCompression: true` on `http.Transport`, preventing Go from injecting `Accept-Encoding: gzip`.

An internal API hostname (`internal.example.com`) rarely cares about missing browser headers, so it returns `200`. A public hostname behind Cloudflare, AWS WAF, Akamai, or ModSecurity (`www.example.com`) frequently triggers bot-signature or malformed-client rules on `Blackbox-Exporter/*` or missing `Accept`, returning `403`.

One subtle config constraint from [`prometheus/common/config/headers.go`](https://github.com/prometheus/common/blob/v0.74.0/config/headers.go) (lines 27-50 and 72-79): `http_headers` (the secret-aware header block) explicitly rejects `ReservedHeaders` including `User-Agent`, `Host`, `Authorization`, and `Accept-Encoding` at config load time. Set `User-Agent` and `Accept` under `http.headers`, and use `http.http_headers` for custom WAF bypass tokens loaded from files or secrets.

### 3. Hardcoded `tls_config.server_name` or `headers.Host` Drift

When a team creates a custom module to probe an origin behind a specific hostname and later reuses that module for a second target, [`prober/http.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/http.go) (lines 419-432 and 558-569) creates subtle SNI vs `Host` mismatches:

```go
if len(httpClientConfig.TLSConfig.ServerName) == 0 {
    httpClientConfig.TLSConfig.ServerName = targetHost
    for name, value := range httpConfig.Headers {
        if textproto.CanonicalMIMEHeaderKey(name) == "Host" {
            httpClientConfig.TLSConfig.ServerName = value
        }
    }
}
```

Three hostname-specific failure patterns fall straight out of those 13 lines:

1. **`tls_config.server_name` hardcoded in a shared module**: If `server_name: a.example.com` is set, the `if len(...) == 0` block is skipped. Probing `https://a.example.com` sends SNI `a.example.com` and `Host: a.example.com` (`200`), while probing `https://b.example.com` sends **SNI `a.example.com` with `Host: b.example.com`**. CDNs and proxies enforcing domain-fronting protection (CloudFront, Cloudflare, Envoy, NGINX) reject the mismatch with `403 Forbidden` (or `421 Misdirected Request`).
2. **`headers.Host` hardcoded in a shared module**: If `headers.Host: a.example.com` is set and `tls_config.server_name` is unset, Blackbox sends both SNI and `Host` as `a.example.com` to `b.example.com`'s IP address. If `b.example.com` lives on a different tenant distribution or vhost pool, that edge rejects the foreign hostname with `403`.
3. **`headers.Host` containing `:port`**: Notice line 429 copies `value` verbatim into `TLSConfig.ServerName` without stripping a port suffix. Setting `Host: pinned.example.com:8443` fails TLS verification completely (`probe_http_status_code 0`, certificate not valid for `pinned.example.com:8443`).

On redirects, `prober/http.go` (lines 198-224 and 468-477) tracks `t.firstHost` (which is the rewritten resolved IP, e.g. `[::1]:443`). When an absolute redirect points to a different `req.URL.Host`, Blackbox switches to `NoServerNameTransport` (`TLSConfig.ServerName = ""`) so Go derives SNI from the redirect destination's hostname, while Go's `net/http` resets `req.Host` to match the destination URL. Two exceptions remain: on **relative** redirects (`Location: /next`), Go preserves the custom `req.Host` and Blackbox stays on the initial `Transport`; and when **`enable_http3: true`**, `NoServerNameTransport` is `nil` (`prober/http.go`, lines 215-221 and 436-458), so Blackbox keeps sending the initial `TLSConfig.ServerName` across cross-host redirects.

| Module Configuration | Target & Redirect Case | TLS SNI Sent | HTTP `Host` Sent | Typical Result |
| --- | --- | --- | --- | --- |
| Default (neither set) | Direct `https://b.example.com/` | `b.example.com` | `b.example.com` | `200` (SNI matches `Host`) |
| `tls_config.server_name: a.example.com` | Direct `https://b.example.com/` | `a.example.com` | `b.example.com` | `403` or `421` (domain-fronting mismatch) |
| `headers.Host: a.example.com` | Direct `https://b.example.com/` | `a.example.com` | `a.example.com` | `403` if `b`'s edge does not serve `a` |
| `headers.Host: a.example.com` | Relative `302 Location: /next` | `a.example.com` | `a.example.com` | Preserved on hop 2 (`Transport` reused) |
| `headers.Host: a.example.com` | Absolute `302 Location: https://c.example.com/next` | `c.example.com` | `c.example.com` | Switches to `NoServerNameTransport`, `req.Host` reset |
| `headers.Host: a.example.com:8443` | Direct `https://b.example.com:8443/` | `a.example.com:8443` | `a.example.com:8443` | Status `0` (x509 rejects `:port` in SNI) |
| `enable_http3: true` + `server_name` | Absolute `302 Location: https://c.example.com/next` | Initial `server_name` | `c.example.com` | TLS verify failure or `403` (`NoServerNameTransport` is `nil`) |

### 4. Redirects Stripping Credentials - Including Same-Host Absolute Redirects

This is the most surprising hostname-dependent `403` in `blackbox_exporter v0.30.0` + `prometheus/common v0.74.0`, and it explains why `curl -L -H "Authorization: Bearer ..."` can return `200` while Blackbox returns `403` on the exact same URL.

Before executing `client.Do(request)`, `prober/http.go` (lines 507-519) rewrites `targetURL.Host` from the hostname to the resolved IP literal (`127.0.0.1:443` or `[::1]:443`) and stores the original hostname only in `request.Host`:

```go
origHost := targetURL.Host
if ip != nil && !httpConfig.UseHTTP3 {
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

Now trace what happens when the probe carries credentials via `authorization:`, `basic_auth:`, `oauth2:`, or `headers.Authorization`:

- **True cross-host redirect** (`legacy.example.com` -> `https://api.example.com/health`): Both Go's `net/http` (`shouldCopyHeaderOnRedirect`) and `prometheus/common`'s [`isCrossHostRedirect`](https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go) (lines 873, 911, 1070, 1158-1177, 1200) deliberately withhold `Authorization`, `Cookie`, `Www-Authenticate`, and `Proxy-Authorization` on cross-domain redirects. The destination rejects the unauthenticated hop with `403` (or `401`).
- **Same-host absolute redirect** (`http://app.example.com/health` -> `https://app.example.com/health`, or `https://app.example.com/start` -> `https://app.example.com/protected`): Because Blackbox rewrote hop 1's `req.URL.Host` to the resolved IP (e.g. `[::1]:443`), `originalRequestHost(req)` returns `::1` while hop 2's `req.URL.Hostname()` is `app.example.com`! `isDomainOrSubdomain("app.example.com", "::1")` returns `false`. Both Go's `net/http` and `prometheus/common` treat the same-host absolute redirect as a **cross-host redirect** and strip `Authorization` and `basic_auth` on hop 2.

```mermaid
sequenceDiagram
    participant BB as Blackbox Exporter v0.30.0
    participant REL as redir-rel.localhost (relative 302)
    participant ABS as redir-abs.localhost (absolute 302)

    Note over BB: Hop 1 rewrites targetURL.Host to [::1]:18443
    BB->>REL: GET /start (URL host=[::1], Host=redir-rel.localhost, Auth=Bearer)
    REL-->>BB: 302 Location: /protected
    Note over BB: Relative URL keeps req.URL.Hostname() == ::1 (same host)
    BB->>REL: GET /protected (URL host=[::1], Host=redir-rel.localhost, Auth=Bearer)
    REL-->>BB: 200 OK

    BB->>ABS: GET /start (URL host=[::1], Host=redir-abs.localhost, Auth=Bearer)
    ABS-->>BB: 302 Location: https://redir-abs.localhost:18443/protected
    Note over BB: isCrossHostRedirect compares redir-abs.localhost vs ::1 -> TRUE!
    BB->>ABS: GET /protected (URL host=redir-abs.localhost, Auth STRIPPED)
    ABS-->>BB: 403 Forbidden
```

Look closely at the consequence: if Hostname A serves directly (or emits relative redirects like `Location: /protected`) while Hostname B upgrades `http://` to `https://` or emits an absolute `Location: https://host-b.example.com/protected`, Blackbox returns `200` on Hostname A and `403` on Hostname B - even though `curl -L` succeeds on both.

### 5. HTTP/2 Negotiation and Go TLS Fingerprinting (JA3/JA4)

[`prometheus/common/config/http_config.go`](https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go) (lines 49-52 and 665-670) enables HTTP/2 by default (`enable_http2: true`). Hostname A may terminate on an internal proxy negotiating HTTP/1.1 (`probe_http_version 1.1`), whereas Hostname B sits behind Cloudflare, Akamai, or CloudFront negotiating ALPN `h2` (`probe_http_version 2`) with bot-management scoring.

Go's `crypto/tls` ClientHello (JA3/JA4) and `net/http` HTTP/2 frame settings have a distinct non-browser fingerprint. Worse, spoofing a Chrome `User-Agent` while sending a Go TLS + HTTP/2 fingerprint often triggers a **higher** bot score (for example Cloudflare returning `HTTP/2 403` with `cf-mitigated: challenge`). Toggling `enable_http2: false` helps isolate HTTP/2-specific proxy/WAF rules, while true bot-management blocks should be solved with explicit authentication (scoped header token, mTLS, or dedicated probe IP allowlisting) rather than User-Agent spoofing.

### 6. Egress Proxy Domain Allowlist (`403` vs `0`)

If Blackbox routes through `proxy_url` or `proxy_from_environment: true`, an egress proxy domain allowlist behaves differently by scheme:

- **Plain `http://` target not on the allowlist**: The proxy replies directly with `HTTP/1.1 403 Forbidden`, so Blackbox records `probe_http_status_code 403`.
- **`https://` target not on the allowlist**: The proxy rejects `CONNECT host:443` with `403 Forbidden`. Go's `http.Transport` returns a transport error with `resp == nil` (`prober/http.go`, lines 599-603), so Blackbox records **`probe_http_status_code 0`** and logs `err="Get \"https://...\": Forbidden"`.
- **Hidden proxy trap**: When `skip_resolve_phase_with_proxy` is `false` (the default), Blackbox resolves the hostname locally and sends `CONNECT [::1]:443` or `CONNECT 203.0.113.10:443` to the proxy, causing hostname-based proxy allowlists to reject even allowlisted domains. For the full proxy DNS fix, see [How to Let an HTTP Proxy Resolve Blackbox Probe Targets in a Restricted Network](https://oneuptime.com/blog/post/2026-12-07-let-http-proxy-resolve-blackbox-probe-targets-restricted-network/view).

---

## Diagnostic Triage Matrix and 5-Minute Decision Tree

Before changing `blackbox.yml`, compare the working hostname and failing hostname side by side using `/probe?debug=true` and single-variable `curl` toggles.

```mermaid
flowchart TD
    S["Blackbox fails on Host B (403 or Forbidden), 200 on Host A"] --> Q1{"Run /probe?debug=true on both. Is status_code == 0 with err Forbidden?"}
    Q1 -->|Yes| F1["Egress proxy rejected HTTPS CONNECT (check allowlist + skip_resolve_phase_with_proxy: true)"]
    Q1 -->|"No, status is 403"| Q2{"Does probe_ip_protocol differ (4 vs 6), or does curl -4 flip 403 -> 200?"}
    Q2 -->|Yes| F2["IPv6 egress not allowlisted on Host B WAF/Ingress (allowlist IPv6 or split ip4/ip6 modules)"]
    Q2 -->|No| Q3{"Is probe_http_redirects > 0 with auth configured?"}
    Q3 -->|Yes| F3["Redirect stripped Authorization/basic_auth (probe canonical post-redirect URL + follow_redirects: false)"]
    Q3 -->|No| Q4{"Does toggling User-Agent, Accept, or --http1.1 in curl flip 403 -> 200?"}
    Q4 -->|Yes| F4["WAF header or H2 rule on Host B (set headers.User-Agent, Accept, http_headers token, or enable_http2: false)"]
    Q4 -->|No| Q5{"Does curl get 200 with identical Blackbox headers?"}
    Q5 -->|Yes| F5["Check module tls_config.server_name / headers.Host drift, or WAF JA3/JA4 TLS bot scoring"]
    Q5 -->|No| F6["Inspect 403 response headers (CF-Ray, Server, X-Cache): Host B WAF/origin blocks probe egress IP or requires mTLS/token"]
```

Use this lookup table to map the exact Blackbox trace clue to its upstream mechanism and remediation:

| Culprit | Exact Upstream Source | `/probe?debug=true` & Metric Clue | Single `curl` Lever That Flips `403 -> 200` | Production Fix |
| --- | --- | --- | --- | --- |
| 1. IPv6 egress not allowlisted | `prober/utils.go:53-59`, `84-131` | `probe_ip_protocol 6`, `Resolved target address ip=2001:...` | `curl -4` flips `403 -> 200`, `curl -6` stays `403` | Allowlist probe IPv6 CIDR on WAF/Ingress, or separate `ip4`/`ip6` modules |
| 2. Default UA / missing `Accept` | `prober/http.go:292`, `571-574`; `http_config.go:659` | `status_code=403`, `redirects=0`, WAF response headers | `-A "Synthetic-Probe/1.0"` or `-H "Accept: ..."` | Set `headers.User-Agent` and `headers.Accept` (never spoof browser UA against bot WAFs) |
| 3. `server_name` or `headers.Host` drift | `prober/http.go:419-432`, `558-569` | `Making HTTP request ... host=...` mismatches module `server_name` | Standard `curl` succeeds (`200`) while Blackbox gets `403` | Remove hardcoded `server_name`/`Host` from shared modules; split per-vhost modules |
| 4. Redirect stripping auth (incl. same-host absolute) | `prober/http.go:508-519`; `http_config.go:1158-1177` | `probe_http_redirects 1` + `Address does not match first address` | `curl -L -H "Authorization: ..."` returns `200`, Blackbox returns `403` | Target canonical post-redirect `https://` URL directly with `follow_redirects: false` |
| 5. HTTP/2 or Go JA3/JA4 WAF rule | `http_config.go:49-52`, `665-670` | `probe_http_version 2`, `cf-mitigated: challenge` | `--http1.1` flips `403 -> 200` (H2 bug), or `curl` succeeds (JA4) | Add scoped WAF skip rule (probe token via `http_headers`, static IP, or mTLS), or `enable_http2: false` |
| 6. Egress proxy allowlist | `prober/http.go:408-416`, `599-603` | Plain HTTP -> `status_code=403`; HTTPS -> `status_code=0` + `Forbidden` | Direct `curl` bypasses proxy; `curl -x` reproduces `403` | Allowlist target hostname on proxy + set `skip_resolve_phase_with_proxy: true` |

For additional techniques when `curl` passes and Blackbox fails (including body-match debugging without response bodies in logs), check [How to Diagnose a Blackbox Probe When curl Succeeds](https://oneuptime.com/blog/post/2026-11-15-how-to-diagnose-a-blackbox-probe-when-curl-succeeds/view) and [How to Debug a Blackbox Body Match When Probe Logs Do Not Include the Response](https://oneuptime.com/blog/post/2026-12-07-debug-blackbox-body-match-without-response-in-logs/view).

---

## Automated Differential Investigator (`diff-blackbox-403.sh`)

Run this script **from the same host, pod, or VPC subnet as your Blackbox Exporter** so DNS resolution and egress IPs match. It pulls `/probe?debug=true` metrics from Blackbox Exporter (comparing your working and failing hostnames if both are provided), then runs a single-variable `curl` matrix starting from a baseline that replicates Blackbox Exporter's exact wire defaults (`User-Agent: Blackbox-Exporter/0.30.0`, no `Accept`, no `Accept-Encoding`).

Save it as `diff-blackbox-403.sh` and make it executable (`chmod +x diff-blackbox-403.sh`). It is tested on both macOS `/bin/bash` (Bash 3.2) and Linux Bash 4/5 with zero `shellcheck` warnings:

```bash
#!/usr/bin/env bash
# diff-blackbox-403.sh - Single-variable differential investigator for
# Prometheus Blackbox Exporter HTTP 403s that vary by target hostname.
# Tested on macOS Bash 3.2+ and Linux Bash 4/5+.

set -euo pipefail

BLACKBOX_URL=""
MODULE="http_2xx"
WORKING_TARGET=""
FAILING_TARGET=""
CUSTOM_UA="Synthetic-Probe/1.0"
EXTRA_HEADER=""
CACERT_FILE=""
TIMEOUT=10

usage() {
  cat <<'USAGE'
Usage: diff-blackbox-403.sh -t <failing_url> [options]

Options:
  -t URL     Failing target URL (required), e.g. https://app.example.com/health
  -w URL     Working baseline target URL (optional), e.g. https://api.example.com/health
  -b URL     Blackbox Exporter base URL (optional), e.g. http://127.0.0.1:9115
  -m MODULE  Blackbox module name (default: http_2xx)
  -u UA      Custom User-Agent to test (default: Synthetic-Probe/1.0)
  -H HEADER  Candidate header to test, e.g. "X-Probe-Token: secret" (optional)
  -c FILE    CA certificate bundle for curl --cacert (optional)
  -T SECS    Per-request timeout in seconds (default: 10)
  -h         Show this help
USAGE
  exit 1
}

while getopts "t:w:b:m:u:H:c:T:h" opt; do
  case "$opt" in
    t) FAILING_TARGET="$OPTARG" ;;
    w) WORKING_TARGET="$OPTARG" ;;
    b) BLACKBOX_URL="${OPTARG%/}" ;;
    m) MODULE="$OPTARG" ;;
    u) CUSTOM_UA="$OPTARG" ;;
    H) EXTRA_HEADER="$OPTARG" ;;
    c) CACERT_FILE="$OPTARG" ;;
    T) TIMEOUT="$OPTARG" ;;
    h) usage ;;
    *) usage ;;
  esac
done

if [ -z "$FAILING_TARGET" ]; then
  echo "Error: -t <failing_url> is required." >&2
  usage
fi

for bin in curl awk grep sed tr; do
  if ! command -v "$bin" >/dev/null 2>&1; then
    echo "Error: required binary not found: $bin" >&2
    exit 2
  fi
done

TMPDIR_WORK=$(mktemp -d "${TMPDIR:-/tmp}/bb403-diff.XXXXXX")
trap 'rm -rf "$TMPDIR_WORK"' EXIT

BASELINE_CODE=""

probe_blackbox() {
  local label="$1"
  local target="$2"
  local out_file="$TMPDIR_WORK/bb_${label}.txt"
  local err_file="$TMPDIR_WORK/bb_${label}.err"
  local http_code

  printf "  %-10s target=%s\n" "[$label]" "$target"

  if ! http_code=$(curl -sS -G --max-time "$TIMEOUT" -o "$out_file" -w "%{http_code}" \
    "${BLACKBOX_URL}/probe" \
    --data-urlencode "module=${MODULE}" \
    --data-urlencode "target=${target}" \
    --data-urlencode "debug=true" 2>"$err_file"); then
    printf "             error: failed to reach %s/probe (%s)\n" \
      "$BLACKBOX_URL" "$(head -n 1 "$err_file" | tr -d '\r')"
    return 0
  fi

  if [ "$http_code" != "200" ]; then
    printf "             error: Blackbox returned HTTP %s: %s\n" \
      "$http_code" "$(head -n 1 "$out_file" | tr -d '\r')"
    return 0
  fi

  local ok code ipver httpver redir tlsver resolved_ip
  ok=$(awk '/^probe_success /{print $2}' "$out_file")
  code=$(awk '/^probe_http_status_code /{print $2}' "$out_file")
  ipver=$(awk '/^probe_ip_protocol /{print $2}' "$out_file")
  httpver=$(awk '/^probe_http_version /{print $2}' "$out_file")
  redir=$(awk '/^probe_http_redirects /{print $2}' "$out_file")
  tlsver=$(awk -F'"' '/^probe_tls_version_info\{/{print $2; exit}' "$out_file")
  resolved_ip=$(awk 'match($0, /msg="Resolved target address".* ip=([^ ]+)/) {
    s = substr($0, RSTART, RLENGTH); sub(/.* ip=/, "", s); print s; exit
  }' "$out_file")

  printf "             success=%s status=%s ip_proto=%s resolved_ip=%s http=%s redirects=%s tls=%s\n" \
    "${ok:-?}" "${code:-?}" "${ipver:--}" "${resolved_ip:--}" "${httpver:--}" "${redir:-0}" "${tlsver:--}"

  grep -E 'msg="Received redirect"|msg="Address does not match first address|level=ERROR' "$out_file" \
    | sed 's/^/             trace: /' || true
}

run_curl_case() {
  local name="$1"
  shift
  local hdr_file="$TMPDIR_WORK/hdr_${name}.txt"
  local meta

  local ca_args=()
  if [ -n "$CACERT_FILE" ]; then
    ca_args=(--cacert "$CACERT_FILE")
  fi

  meta=$(curl -sS -o /dev/null -D "$hdr_file" --max-time "$TIMEOUT" \
    ${ca_args[@]+"${ca_args[@]}"} \
    -w "%{http_code}|%{http_version}|%{remote_ip}|%{num_redirects}|%{url_effective}" \
    "$@" "$FAILING_TARGET" 2>"$TMPDIR_WORK/err_${name}.txt") || true

  local code h_ver r_ip n_redir eff_url
  IFS='|' read -r code h_ver r_ip n_redir eff_url <<EOF_META
${meta:-000|-|-|0|-}
EOF_META

  if [ "$name" = "01_blackbox_baseline" ]; then
    BASELINE_CODE="$code"
  fi

  local marker=""
  case "$code" in
    2*)
      if [ "$name" = "01_blackbox_baseline" ]; then
        marker="  <-- ALREADY 2xx IN CURL (check Blackbox config/JA4/redirects)"
      elif [ "${BASELINE_CODE#2}" = "$BASELINE_CODE" ]; then
        marker="  <-- FLIPPED TO 2xx!"
      fi
      ;;
  esac

  printf "  %-28s status=%-3s http=%-4s remote=%-15s redir=%-2s%s\n" \
    "$name" "$code" "$h_ver" "$r_ip" "$n_redir" "$marker"

  if [ "${n_redir:-0}" != "0" ] && [ -n "$eff_url" ]; then
    printf "                               effective_url: %s\n" "$eff_url"
  fi
  if [ "$code" = "000" ] && [ -s "$TMPDIR_WORK/err_${name}.txt" ]; then
    printf "                               curl_err: %s\n" \
      "$(head -n 1 "$TMPDIR_WORK/err_${name}.txt" | tr -d '\r')"
  fi
}

echo "================================================================"
echo "Blackbox HTTP 403 Differential Investigator"
echo "Failing target : $FAILING_TARGET"
if [ -n "$WORKING_TARGET" ]; then
  echo "Working target : $WORKING_TARGET"
fi
echo "================================================================"

if [ -n "$BLACKBOX_URL" ]; then
  echo ""
  echo "[1/3] Blackbox Exporter /probe?debug=true comparison (module=${MODULE})"
  if [ -n "$WORKING_TARGET" ]; then
    probe_blackbox "WORKING" "$WORKING_TARGET"
  fi
  probe_blackbox "FAILING" "$FAILING_TARGET"
fi

echo ""
echo "[2/3] Single-variable curl matrix (baseline mimics Blackbox wire defaults)"
run_curl_case "01_blackbox_baseline" \
  -L -A "Blackbox-Exporter/0.30.0" -H "Accept:"

run_curl_case "02_force_ipv4" \
  -4 -L -A "Blackbox-Exporter/0.30.0" -H "Accept:"

run_curl_case "03_force_ipv6" \
  -6 -L -A "Blackbox-Exporter/0.30.0" -H "Accept:"

run_curl_case "04_custom_user_agent" \
  -L -A "$CUSTOM_UA" -H "Accept:"

run_curl_case "05_add_accept_header" \
  -L -A "Blackbox-Exporter/0.30.0" -H "Accept: application/json, text/html;q=0.9, */*;q=0.8"

run_curl_case "06_force_http11" \
  --http1.1 -L -A "Blackbox-Exporter/0.30.0" -H "Accept:"

run_curl_case "07_no_follow_redirects" \
  -A "Blackbox-Exporter/0.30.0" -H "Accept:"

if [ -n "$EXTRA_HEADER" ]; then
  run_curl_case "08_extra_header_only" \
    -L -A "Blackbox-Exporter/0.30.0" -H "Accept:" -H "$EXTRA_HEADER"
  run_curl_case "09_extra_header_plus_accept" \
    -L -A "$CUSTOM_UA" -H "Accept: application/json, text/html;q=0.9, */*;q=0.8" -H "$EXTRA_HEADER"
fi

echo ""
echo "[3/3] 403 Response header forensics (from 01_blackbox_baseline)"
if [ -s "$TMPDIR_WORK/hdr_01_blackbox_baseline.txt" ]; then
  grep -iE '^(HTTP/|server:|via:|cf-ray:|cf-mitigated:|x-cache:|x-amz-cf-id:|x-waf|x-proxy|location:|www-authenticate:|content-type:)' \
    "$TMPDIR_WORK/hdr_01_blackbox_baseline.txt" | tr -d '\r' | sed 's/^/  /' || true
fi
```

### Reading the Output Live Against `blackbox_exporter v0.30.0`

Running `diff-blackbox-403.sh` against a local dual-stack Go HTTPS test server and the real `blackbox_exporter v0.30.0` binary pinpoints each culprit immediately.

Here is the actual output when IPv6 egress is blocked by a WAF allowlist (`ipv6-deny.localhost`) while the baseline host (`ok.localhost`) passes:

```text
[1/3] Blackbox Exporter /probe?debug=true comparison (module=http_default)
  [WORKING]  target=https://ok.localhost:18443/
             success=1 status=200 ip_proto=6 resolved_ip=::1 http=2 redirects=0 tls=TLS 1.3
  [FAILING]  target=https://ipv6-deny.localhost:18443/
             success=0 status=403 ip_proto=6 resolved_ip=::1 http=2 redirects=0 tls=TLS 1.3
             trace: time=2026-12-07T07:47:52.154Z level=ERROR source=http.go:619 msg="Invalid HTTP response status code, wanted 2xx" module=http_default target=https://ipv6-deny.localhost:18443/ status_code=403

[2/3] Single-variable curl matrix (baseline mimics Blackbox wire defaults)
  01_blackbox_baseline         status=403 http=2    remote=::1             redir=0
  02_force_ipv4                status=200 http=2    remote=127.0.0.1       redir=0   <-- FLIPPED TO 2xx!
  03_force_ipv6                status=403 http=2    remote=::1             redir=0
  04_custom_user_agent         status=403 http=2    remote=::1             redir=0
  05_add_accept_header         status=403 http=2    remote=::1             redir=0
  06_force_http11              status=403 http=1.1  remote=::1             redir=0
  07_no_follow_redirects       status=403 http=2    remote=::1             redir=0
```

Now compare that against the **same-host absolute redirect** trap, where `redir-rel.localhost` returns `302 Location: /protected` (`200`) and `redir-abs.localhost` returns `302 Location: https://redir-abs.localhost:18443/protected` (`403` in Blackbox, `200` in `curl`):

```text
[1/3] Blackbox Exporter /probe?debug=true comparison (module=http_bearer_auth)
  [WORKING]  target=https://redir-rel.localhost:18443/start
             success=1 status=200 ip_proto=6 resolved_ip=::1 http=2 redirects=1 tls=TLS 1.3
             trace: time=2026-12-07T07:49:02.186Z level=INFO source=http.go:494 msg="Received redirect" module=http_bearer_auth target=https://redir-rel.localhost:18443/start location=/protected
  [FAILING]  target=https://redir-abs.localhost:18443/start
             success=0 status=403 ip_proto=6 resolved_ip=::1 http=2 redirects=1 tls=TLS 1.3
             trace: time=2026-12-07T07:49:02.227Z level=INFO source=http.go:494 msg="Received redirect" module=http_bearer_auth target=https://redir-abs.localhost:18443/start location=https://redir-abs.localhost:18443/protected
             trace: time=2026-12-07T07:49:02.227Z level=DEBUG source=http.go:214 msg="Address does not match first address, not sending TLS ServerName" module=http_bearer_auth target=https://redir-abs.localhost:18443/start first=[::1]:18443 address=redir-abs.localhost:18443
             trace: time=2026-12-07T07:49:02.228Z level=ERROR source=http.go:619 msg="Invalid HTTP response status code, wanted 2xx" module=http_bearer_auth target=https://redir-abs.localhost:18443/start status_code=403

[2/3] Single-variable curl matrix (baseline mimics Blackbox wire defaults)
  07_no_follow_redirects       status=302 http=2    remote=::1             redir=0
  08_extra_header_only         status=200 http=2    remote=::1             redir=1   <-- FLIPPED TO 2xx!
                               effective_url: https://redir-abs.localhost:18443/protected
```

Look at that `http.go:214` trace line: `first=[::1]:18443 address=redir-abs.localhost:18443`. That single line confirms that Blackbox's IP rewrite turned a same-host absolute redirect into a cross-host redirect inside `net/http` and `prometheus/common`, dropping the Bearer token before hop 2.

### Full Live Lab Verification Matrix (`blackbox_exporter v0.30.0`)

Every scenario below was executed live against `blackbox_exporter v0.30.0` (`darwin/arm64`) and a dual-stack Go test server logging the exact wire protocol, source IP, TLS SNI, `Host`, `User-Agent`, `Accept`, and `Authorization` headers:

| Test Scenario | Module Config | `probe_success` | `status_code` | `ip_protocol` | `http_version` | `redirects` | Wire Observation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline `ok.localhost` | `http_default` | `1` | `200` | `6` | `2` | `0` | `remote=::1`, `ua=Blackbox-Exporter/0.30.0`, `accept=""` |
| UA WAF block (before) | `http_default` | `0` | `403` | `6` | `2` | `0` | WAF rejected `Blackbox-Exporter/0.30.0` |
| UA WAF block (fixed) | `http_custom_ua` | `1` | `200` | `6` | `2` | `0` | Custom `User-Agent` passed WAF |
| IPv6 allowlist gap (before) | `http_default` | `0` | `403` | `6` | `2` | `0` | Default `ip6` connected from `::1` |
| IPv6 allowlist gap (fixed) | `http_ipv4_only` | `1` | `200` | `4` | `2` | `0` | `preferred_ip_protocol: ip4` connected from `127.0.0.1` |
| Hardcoded `server_name` on wrong host | `http_hardcoded_sni` | `0` | `403` | `6` | `2` | `0` | `sni="ok.localhost"` != `host="sni-strict.localhost:18443"` |
| Hardcoded `headers.Host` with `:port` | `http_hardcoded_host_with_port` | `0` | `0` | `6` | `0` | `0` | x509 rejected `pinned.localhost:18443` in `ServerName` |
| Bearer auth + relative `302` | `http_bearer_auth` | `1` | `200` | `6` | `2` | `1` | Hop 1 & Hop 2 both sent `auth_present=true` |
| Bearer / Basic / Header auth + same-host absolute `302` | `http_bearer_auth` / `http_basic_auth` / `http_header_auth` | `0` | `403` | `6` | `2` | `1` | Hop 1 `auth_present=true`, Hop 2 **`auth_present=false`** |
| Bearer auth + `http://` -> `https://` same host | `http_bearer_auth` | `0` | `403` | `6` | `2` | `1` | Hop 1 `auth_present=true`, Hop 2 **`auth_present=false`** |
| Bearer auth + cross-host `302` | `http_bearer_auth` | `0` | `403` | `6` | `2` | `1` | Hop 2 to `dest.localhost` sent `auth_present=false` |
| Token + `Accept` WAF (before) | `http_default` | `0` | `403` | `6` | `2` | `0` | Missing `Accept` and `X-Probe-Token` |
| Token + `Accept` WAF (fixed) | `http_token_waf` | `1` | `200` | `6` | `2` | `0` | `headers.Accept` + `http_headers.X-Probe-Token.files` |
| HTTP/2 WAF quirk (before) | `http_default` | `0` | `403` | `6` | `2` | `0` | Negotiated `HTTP/2.0` |
| HTTP/2 WAF quirk (fixed) | `http_h1_only` | `1` | `200` | `6` | `1.1` | `0` | `enable_http2: false` negotiated `HTTP/1.1` |
| Proxy allowlist, default DNS | `http_via_proxy_default` | `0` | `0` | `6` | `0` | `0` | Proxy saw `CONNECT [::1]:18443` (IP denied) |
| Proxy allowlist, plain HTTP blocked | `http_via_proxy_skip_resolve` | `0` | `403` | - | `1.1` | `0` | Proxy returned HTTP `403` directly |
| Proxy allowlist, HTTPS blocked | `http_via_proxy_skip_resolve` | `0` | `0` | - | `0` | `0` | Proxy rejected `CONNECT blocked.localhost:18443` |

---

## Concrete `blackbox.yml` Fixes for Production

All four modules below are validated with `blackbox_exporter v0.30.0 --config.check` and follow the schema in [`CONFIGURATION.md`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/CONFIGURATION.md):

```yaml
modules:
  # 1. WAF-fronted public hostnames over IPv4 with explicit identity and secret token file
  http_2xx_waf_ipv4:
    prober: http
    timeout: 10s
    http:
      preferred_ip_protocol: ip4
      ip_protocol_fallback: false
      follow_redirects: false  # Prevent forwarding X-Synthetic-Probe-Token on redirects
      method: GET
      headers:
        User-Agent: "Acme-Synthetic-Probe/1.0 (+https://status.example.com)"
        Accept: "application/json, text/html;q=0.9, */*;q=0.8"
      http_headers:
        X-Synthetic-Probe-Token:
          files:
            - /etc/blackbox_exporter/secrets/waf-probe-token

  # 2. Dedicated IPv6 module so IPv6 WAF allowlist drift surfaces explicitly
  http_2xx_waf_ipv6:
    prober: http
    timeout: 10s
    http:
      preferred_ip_protocol: ip6
      ip_protocol_fallback: false
      follow_redirects: false  # Prevent forwarding X-Synthetic-Probe-Token on redirects
      method: GET
      headers:
        User-Agent: "Acme-Synthetic-Probe/1.0 (+https://status.example.com)"
        Accept: "application/json, text/html;q=0.9, */*;q=0.8"
      http_headers:
        X-Synthetic-Probe-Token:
          files:
            - /etc/blackbox_exporter/secrets/waf-probe-token

  # 3. Authenticated health checks: target the canonical HTTPS URL directly
  #    and disable redirects so credentials are never dropped or forwarded elsewhere
  http_2xx_auth_no_redirect:
    prober: http
    timeout: 10s
    http:
      follow_redirects: false
      authorization:
        type: Bearer
        credentials_file: /etc/blackbox_exporter/secrets/health-bearer-token
      headers:
        User-Agent: "Acme-Synthetic-Probe/1.0 (+https://status.example.com)"
        Accept: "application/json"

  # 4. HTTP/1.1 fallback module for edges with HTTP/2 WAF or proxy quirks
  http_2xx_http11:
    prober: http
    timeout: 10s
    http:
      enable_http2: false
      preferred_ip_protocol: ip4
      headers:
        User-Agent: "Acme-Synthetic-Probe/1.0 (+https://status.example.com)"
        Accept: "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8"
```

Validate your file before reloading Blackbox Exporter:

```bash
blackbox_exporter --config.file=/etc/blackbox_exporter/blackbox.yml --config.check
```

### WAF Allowlisting: Anti-Patterns vs Safe Patterns

Once you know a WAF or CDN caused the hostname-dependent `403`, avoid brittle workarounds that break on the next WAF ruleset update or weaken security:

| Approach | Risk / Failure Mode | Recommended Alternative |
| --- | --- | --- |
| Spoofing a Chrome `User-Agent` | Fails JA3/JA4 TLS + HTTP/2 fingerprint checks on Cloudflare/Akamai, increasing bot score | Send an honest `User-Agent` paired with a verified allowlist signal |
| Broad cloud-region CIDR allowlist | Lets any attacker in the same AWS/GCP region bypass your WAF | Allowlist only dedicated static NAT/probe egress IPs (IPv4 **and** IPv6) |
| Plaintext bypass token in `headers:` | Exposed in `/config` endpoint and Git history; forwarded on redirects unless `follow_redirects: false` | Load token via `http_headers.<Header>.files` or `secrets`, scope WAF skip rule to `GET /health` + probe IP + token, and set `follow_redirects: false` |
| Setting `insecure_skip_verify: true` for SNI errors | Hides expired certificates and MITM issues without fixing SNI != `Host` | Remove hardcoded `tls_config.server_name` and `headers.Host` from shared modules |
| Shared single module with `ip_protocol_fallback: true` | Silently masks IPv4-only vs IPv6-only WAF rule regressions | Run explicit `ip4` and `ip6` probe modules with `ip_protocol_fallback: false` |

---

## Separate 403 Policy Alerts from 5xx Outages and Route to OneUptime

A WAF rule rollout that starts returning `403` to Blackbox Exporter is very different from a `503` customer outage: customers may still be served normally while synthetic monitoring is locked out, or only one IP family may be affected. Splitting `403` alerts from `5xx`/transport alerts keeps your on-call rotation sane and puts the IP protocol right in the alert summary.

```mermaid
flowchart LR
    BB["Blackbox Exporter (ip4 + ip6 modules)"] --> PROM["Prometheus Rules"]
    PROM -->|"status == 403 (warning)"| AM["Alertmanager"]
    PROM -->|"status == 0 or >= 500 (critical)"| AM
    AM -->|"Webhook JSON (fingerprint)"| OU_IR["OneUptime Incoming Request Monitor"]
    OU_IR -->|"Warning -> Ticket / Slack"| ENG["Platform / Security Queue"]
    OU_IR -->|"Critical -> On-Call Page"| SRE["SRE On-Call"]
    OU_API["OneUptime API & Website Monitors (static probe IPs)"] -->|"Scoped WAF allowlist"| EDGE["Public CDN / WAF Edge"]
```

### Prometheus Alerting Rules (Validated with `promtool v3.16.0`)

These rules include `probe_ip_protocol` in the `403` alert (and still fire cleanly as `proxy-resolved` when `skip_resolve_phase_with_proxy: true` omits `probe_ip_protocol`). Notice they intentionally use full-label matching (`and` / `unless` without `on(job, instance)`): because Blackbox emits `probe_ip_protocol`, `probe_success`, and `probe_http_status_code` with identical target labels in each scrape, full-label matching prevents a failing `http_2xx_waf_ipv6` probe from triggering a false `403` alert on a healthy `http_2xx_waf_ipv4` probe sharing the same `job` and `instance`. For more status-code alert patterns, see [How to Include HTTP Status Codes in Blackbox Probe Alerts](https://oneuptime.com/blog/post/2026-11-15-how-to-include-http-status-codes-in-blackbox-probe-alerts/view).

```yaml
groups:
  - name: blackbox-http-triage
    rules:
      - alert: BlackboxProbeHTTP403Forbidden
        expr: |
          (
            probe_ip_protocol
            and (probe_success == 0)
            and (probe_http_status_code == 403)
          )
          or (
            (probe_success == 0 and probe_http_status_code == 403)
            unless probe_ip_protocol
          )
        for: 3m
        labels:
          severity: warning
          failure_class: http_403_policy_or_waf
        annotations:
          summary: >-
            HTTP 403 Forbidden on {{ $labels.instance }}
            ({{ if eq $value 0.0 }}proxy-resolved{{ else }}IPv{{ $value }}{{ end }})
          description: >-
            Blackbox probe {{ $labels.job }} received HTTP 403 from {{ $labels.instance }}
            ({{ if eq $value 0.0 }}DNS delegated to proxy{{ else }}IPv{{ $value }}{{ end }}).
            Run diff-blackbox-403.sh or inspect /probe?debug=true for IPv6 egress allowlist
            drift, WAF User-Agent/header rules, SNI/Host mismatch, or redirect auth stripping.

      - alert: BlackboxProbeOutage5xxOrTransport
        expr: |
          (
            probe_http_status_code == 0
            or probe_http_status_code >= 500
          )
          and (probe_success == 0)
        for: 2m
        labels:
          severity: critical
          failure_class: outage_5xx_or_transport
        annotations:
          summary: "Endpoint outage on {{ $labels.instance }} (HTTP {{ $value }})"
          description: >-
            Blackbox probe {{ $labels.job }} failed on {{ $labels.instance }} with HTTP
            status {{ $value }} (status 0 indicates DNS, TCP, TLS, or HTTPS proxy CONNECT
            failure rather than an origin HTTP response).
```

Verify both syntax and alert evaluation with `promtool`:

```bash
promtool check rules blackbox-403-rules.yml
promtool test rules blackbox-403-rules-test.yml
```

### Routing Alertmanager and Running Clean External Probes with OneUptime

You can route these Prometheus alerts straight into OneUptime without installing an agent by using an Incoming Request Monitor as documented in the [OneUptime Prometheus Alertmanager integration guide](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager):

```yaml
route:
  receiver: oneuptime-critical
  group_by: [alertname, job]
  routes:
    - matchers:
        - failure_class="http_403_policy_or_waf"
      receiver: oneuptime-waf-warning

receivers:
  - name: oneuptime-critical
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/<critical-monitor-secret-key>"
        send_resolved: true

  - name: oneuptime-waf-warning
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/<warning-monitor-secret-key>"
        send_resolved: true
```

In OneUptime's Incoming Request Monitor criteria, group incidents by `requestBody.alerts[*].fingerprint` and auto-resolve when `requestBody.alerts[*].status` equals `resolved` so each failing hostname gets its own incident lifecycle.

If you also want external synthetic checks from outside your VPC without maintaining custom Blackbox probe clusters per region, [OneUptime API Monitors](https://oneuptime.com/docs/en/monitor/api-monitor) (which support custom request headers, methods, and monitor secrets) and [OneUptime Website Monitors](https://oneuptime.com/docs/en/monitor/website-monitor) (for standard page availability and response-header checks) run from a published set of static probe IPs that you can pull programmatically for Terraform or WAF allowlists:

```bash
curl -s https://oneuptime.com/ip-whitelist | jq -r '.ipWhitelist[]'
```

---

## End-to-End Verification Checklist

Before closing the incident, confirm all four checks pass from the Blackbox Exporter pod or host:

1. **Debug probe returns `200` on the target hostname**:
   ```bash
   curl -sG "http://127.0.0.1:9115/probe" \
     --data-urlencode "module=http_2xx_waf_ipv4" \
     --data-urlencode "target=https://app.example.com/health" \
     --data-urlencode "debug=true" | grep -E '^(probe_success|probe_http_status_code|probe_ip_protocol|probe_http_version|probe_http_redirects) '
   ```
2. **Both IP families (if dual-stack) are intentionally tested**: Verify `http_2xx_waf_ipv4` reports `probe_ip_protocol 4` and `http_2xx_waf_ipv6` reports `probe_ip_protocol 6` with `probe_success 1`.
3. **No unintended redirect chain on authenticated probes**: Confirm `probe_http_redirects 0` on modules carrying `authorization:` or `basic_auth:`.
4. **WAF logs confirm the allowlist hit, not a blanket bypass**: Check your CDN/WAF access log for the exact matched skip rule (scoped to your probe path, method, and static IP or rotated secret header).

---

## Summary

Hostname-dependent Blackbox `403`s stop feeling mysterious the moment you treat the probe as a deterministic Go HTTP pipeline rather than a black box. In `blackbox_exporter v0.30.0`, changing the target hostname can silently switch egress from IPv4 to IPv6 (`preferred_ip_protocol: ip6`), expose `User-Agent: Blackbox-Exporter/0.30.0` and missing `Accept` headers to a stricter WAF vhost, clash with a hardcoded `tls_config.server_name` or `headers.Host`, or trigger credential stripping on an **absolute same-host redirect** because Blackbox rewrote the initial URL to a resolved IP literal.

Run `diff-blackbox-403.sh` from the Blackbox network namespace to isolate which single lever flips `403` back to `200`, fix the exact layer in `blackbox.yml` or your WAF allowlist, and split `403` policy alerts from `5xx` outages so your team investigates WAF drift without waking on-call for a phantom downtime event.
