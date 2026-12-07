# How to Debug a Blackbox Body Match When Probe Logs Do Not Include the Response

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Synthetic Monitoring, Debugging, SRE

Description: Debug failing Prometheus Blackbox Exporter body regex checks without response bodies in probe logs using debug metrics, wire-identical curl replay, and a Go RE2 tester.

Your Prometheus alert fires on `probe_success == 0` with `probe_failed_due_to_regex == 1`. You query `/probe?target=...&module=...&debug=true` expecting to see the failing payload, and Blackbox Exporter gives you this:

```text
level=DEBUG source=http.go:607 msg="Received HTTP response" status_code=200
level=ERROR source=http.go:65 msg="Body did not match regular expression" regexp="\"service\":\\s*\"payments-api\".*\"status\":\\s*\"ok\""
level=ERROR source=handler.go:145 msg="Probe failed" duration_seconds=0.000815375
```

Status code `200`. Zero bytes of the response body. Then you run `curl -s https://api.example.com/health` from your laptop, see clean JSON with `"status": "ok"`, and wonder whether Blackbox Exporter is losing its mind.

It is not. Blackbox Exporter intentionally refuses to print HTTP response bodies in `/probe?debug=true`, and there are six specific reasons why its HTTP client and Go `RE2` matcher see something completely different from what your terminal `curl` sees. This guide walks through the exact `v0.30.0` response pipeline, shows how to read the clues Blackbox Exporter *does* emit, and gives you a wire-identical `curl` replay plus a zero-dependency Go `RE2` tester to pinpoint any body-match failure in minutes.

## Why Probe Logs Never Include the Response Body

Operators periodically ask for a flag to print the response body when `debug=true` is passed. In [`prometheus/blackbox_exporter#1536`](https://github.com/prometheus/blackbox_exporter/issues/1536), maintainers closed the request for an `include_response_body` option and pointed back to [`prometheus/blackbox_exporter#840`](https://github.com/prometheus/blackbox_exporter/issues/840):

> The blackbox exporter can send requests to arbitrary endpoints. If it is also able to print out the response, it really becomes an open proxy, which is a really bad idea.

Because `/probe` takes an arbitrary `target=` query parameter, returning response bodies would turn Blackbox Exporter into a server-side request forgery (SSRF) proxy capable of reading cloud metadata endpoints (`169.254.169.254`), internal admin APIs, or cluster secrets.

You can see that design enforced directly in Blackbox Exporter `v0.30.0`:

- In [`prober/http.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/http.go), `matchRegularExpressions` reads the body into memory with `io.ReadAll(reader)`, checks `fail_if_body_matches_regexp` and `fail_if_body_not_matches_regexp`, and logs only the error message and the compiled pattern - never a single byte of the body.
- Immediately after body validation, `ProbeHTTP` drains any remaining bytes into `io.Copy(io.Discard, byteCounter)` so the connection closes cleanly and the byte count is recorded.
- In [`prober/handler.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/handler.go), `DebugOutput` emits exactly three sections: `Logs for the probe:`, `Metrics that would have been returned:`, and `Module configuration:`.

Understanding the exact order of operations inside `ProbeHTTP` explains almost every mysterious `probe_failed_due_to_regex 1` failure:

```mermaid
flowchart TD
    A["HTTP /probe?target=...&module=..."] --> B["chooseProtocol (DNS lookup, default preferred_ip_protocol: ip6)"]
    B --> C["client.Do(request): DisableCompression=true, User-Agent: Blackbox-Exporter/0.30.0, fresh cookiejar, up to 10 redirects"]
    C --> D{"Status code valid (default 2xx)?"}
    D -- "No" --> F1["probe_success = 0, probe_failed_due_to_regex = 0"]
    D -- "Yes" --> E{"Header regex checks pass?"}
    E -- "No" --> F2["probe_success = 0, probe_failed_due_to_regex = 1"]
    E -- "Yes" --> G{"compression configured?"}
    G -- "Yes (gzip/br/deflate)" --> H["Wrap resp.Body in getDecompressionReader (error sets probe_success = 0, regex skipped)"]
    G -- "No (empty)" --> I["Keep raw wire bytes in resp.Body"]
    H --> J{"body_size_limit > 0?"}
    I --> J
    J -- "Yes" --> K["Wrap resp.Body in http.MaxBytesReader (post-decompression)"]
    J -- "No" --> L["Wrap resp.Body in byteCounter"]
    K --> L
    L --> M["matchRegularExpressions: io.ReadAll + Go RE2 Match"]
    M -- "MaxBytesError or regex mismatch" --> F3["Log pattern or error ONLY (no body), probe_failed_due_to_regex = 1"]
    M -- "Match OK" --> N["Optional CEL check (if body regex unused), then io.Copy(io.Discard, byteCounter)"]
    N --> O["Export metrics: probe_http_content_length, probe_http_uncompressed_body_length, probe_success = 1"]
```

Notice three non-obvious details in that pipeline:

1. **Blackbox Exporter sets `DisableCompression: true` on its HTTP transport** (inherited from [`prometheus/common/config/http_config.go`](https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go)). Unlike Go's default `http.Transport`, Blackbox sends no `Accept-Encoding` header by default and never transparently decompresses `gzip`.
2. **`body_size_limit` uses `http.MaxBytesReader`, not `io.LimitReader`.** When a response exceeds `body_size_limit`, `io.ReadAll` inside `matchRegularExpressions` returns `http: request body too large`, which still sets `probe_failed_due_to_regex 1` even though the regex engine never ran.
3. **`probe_failed_due_to_regex 1` covers both headers and bodies.** Both `fail_if_header_*` and `fail_if_body_*` flip the same gauge.

## Step 1: Read Every Clue in `/probe?debug=true` First

Before opening `curl`, pull the full debug output from Blackbox Exporter with URL-encoded query parameters so query strings inside `target` do not get mangled:

```bash
curl -sG "http://localhost:9115/probe" \
  --data-urlencode "module=http_api_health" \
  --data-urlencode "target=https://api.example.com/health" \
  --data-urlencode "debug=true"
```

Even without the response body, the debug trace contains eight high-signal fields. Compare them carefully before making any assumptions:

| Debug Signal | Where to Look | What It Tells You |
| :--- | :--- | :--- |
| `msg="Resolved target address" ip=...` | Probe logs (`utils.go`) | The exact IPv4 or IPv6 address Blackbox pinned and dialed (no Happy Eyeballs TCP retries). |
| `msg="Received redirect" location=...` | Probe logs (`http.go:494`) | Whether Blackbox followed a `301`/`302` onto a login or error page. |
| `msg="Error reading HTTP body" err=...` | Probe logs (`http.go:54`) | `http: request body too large` means `body_size_limit` cut off the read before regex matching. |
| `msg="Body did not match regular expression" regexp=...` | Probe logs (`http.go:65`) | The exact Go-quoted pattern Blackbox evaluated (watch for single vs double backslashes). |
| `probe_http_status_code` | Metrics section | Status code of the *final* response after any redirects. |
| `probe_http_redirects` | Metrics section | Non-zero on an API endpoint almost always points to an auth or HTTP-to-HTTPS redirect. |
| `probe_http_content_length` | Metrics section | Wire `Content-Length` header value, or `-1` when `Transfer-Encoding: chunked` is used. |
| `probe_http_uncompressed_body_length` | Metrics section | Total bytes read through `byteCounter` after decompression and `body_size_limit`. |

Use this decision tree to turn those debug signals into a root-cause hypothesis in under 30 seconds:

```mermaid
flowchart TD
    S["probe_success = 0 and probe_failed_due_to_regex = 1"] --> Q1{"Log says Header matched/did not match or Missing required header?"}
    Q1 -- "Yes" --> R0["Header regex failure (check response headers, not body)"]
    Q1 -- "No" --> Q2{"Log says Error reading HTTP body: http: request body too large?"}
    Q2 -- "Yes" --> R1["Culprit 2: body_size_limit is smaller than uncompressed body"]
    Q2 -- "No" --> Q3{"probe_http_redirects > 0?"}
    Q3 -- "Yes" --> R2["Culprit 4: Redirect landed on SSO/login or different HTML page"]
    Q3 -- "No" --> Q4{"probe_http_content_length differs from expected curl size?"}
    Q4 -- "Yes" --> R3["Culprit 3 or 5: Raw gzip/br bytes OR WAF/CDN challenge on UA or IPv6"]
    Q4 -- "No" --> Q5{"Module config regex has double quotes or unescaped control escapes?"}
    Q5 -- "Yes" --> R4["Culprit 6: YAML double-quote escaping mangled the regex"]
    Q5 -- "No" --> R5["Culprit 1: Go RE2 dotall (?s), case (?i), or schema mismatch"]
```

## Step 2: Replay the Exact Wire Request Blackbox Sent

Plain `curl https://api.example.com/health` from your workstation is a poor reproducer because at least five request properties diverge from `blackbox_exporter v0.30.0`:

```mermaid
sequenceDiagram
    participant Dev as Developer laptop
    participant BB as Blackbox Exporter v0.30.0
    participant Edge as CDN / WAF / Target API

    Dev->>Edge: IPv4, User-Agent curl/8.x, no -L redirect
    Edge-->>Dev: 200 OK, application/json, 40 bytes

    BB->>Edge: IPv6 default, User-Agent Blackbox-Exporter/0.30.0, follow_redirects true
    Edge-->>BB: 302 to /login OR 200 WAF challenge OR gzip bytes
    Note over BB: Body discarded after RE2 check; probe_failed_due_to_regex = 1
```

To capture the exact bytes Blackbox fed into `matchRegularExpressions`:

1. Run the replay **from the same network vantage point** as Blackbox Exporter (for example, an ephemeral debug container in the same Kubernetes namespace via `kubectl debug` or the same monitoring VM) if internal DNS, split-horizon routing, or IPv6 egress differ from your laptop.
2. Pin the exact IP from `msg="Resolved target address" ip=...` using `curl --resolve`.
3. Send Blackbox's exact `User-Agent` (`Blackbox-Exporter/0.30.0` unless overridden in `headers:`), exact `Accept-Encoding` (omit it unless configured in the module), an empty in-memory cookie jar (`-b ""`), and matching redirect behavior (`-L --max-redirs 10` when `follow_redirects: true`, or drop `-L` when `follow_redirects: false`).
4. Do **not** pass `--compressed` to `curl` - you want the raw response bytes written to disk unchanged.

Save this helper script as `replay-blackbox.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Match the exact target URL, resolved IP, headers, and redirect policy from /probe?debug=true
TARGET_URL="${1:?usage: replay-blackbox.sh <url> <resolved-ip> [user-agent] [accept-encoding]}"
RESOLVED_IP="${2:?usage: replay-blackbox.sh <url> <resolved-ip> [user-agent] [accept-encoding]}"
USER_AGENT="${3:-Blackbox-Exporter/0.30.0}"
ACCEPT_ENCODING="${4:-}"

SCHEME="${TARGET_URL%%://*}"
REST="${TARGET_URL#*://}"
HOSTPORT="${REST%%[/?#]*}"

# Bracket bare IPv6 addresses for curl --resolve
if [[ "${RESOLVED_IP}" == *:* && "${RESOLVED_IP}" != \[*\] ]]; then
  RESOLVE_ADDR="[${RESOLVED_IP}]"
else
  RESOLVE_ADDR="${RESOLVED_IP}"
fi

# Remove -L if your blackbox.yml module sets follow_redirects: false
CURL_ARGS=(
  -sS
  -L
  --max-redirs 10
  -b ""
  -A "${USER_AGENT}"
  -D /tmp/bb-headers.txt
  -o /tmp/bb-body.bin
  -w "final_url=%{url_effective}\nhttp_code=%{http_code}\nnum_redirects=%{num_redirects}\nsize_download=%{size_download}\nremote_ip=%{remote_ip}\n"
)

# Only pin DNS with --resolve for hostnames (skip bracketed IPv6 literal URLs)
if [[ "${HOSTPORT}" != \[* ]]; then
  HOST="${HOSTPORT%%:*}"
  if [[ "${HOSTPORT}" == *:* ]]; then
    PORT="${HOSTPORT##*:}"
  elif [[ "${SCHEME}" == "https" || "${SCHEME}" == "HTTPS" ]]; then
    PORT="443"
  else
    PORT="80"
  fi
  CURL_ARGS+=(--resolve "${HOST}:${PORT}:${RESOLVE_ADDR}")
fi

if [[ -n "${ACCEPT_ENCODING}" ]]; then
  CURL_ARGS+=(-H "Accept-Encoding: ${ACCEPT_ENCODING}")
fi

curl "${CURL_ARGS[@]}" "${TARGET_URL}"
echo "--- response headers (/tmp/bb-headers.txt) ---"
cat /tmp/bb-headers.txt
```

Now verify parity before checking any regex: `http_code` should equal `probe_http_status_code`, `num_redirects` should equal `probe_http_redirects`, and `size_download` should match `probe_http_content_length` (or `probe_http_uncompressed_body_length` when uncompressed and chunked). If those numbers already differ from `/probe?debug=true`, you have a network, header, or auth mismatch between your shell and the Blackbox Exporter host (see [How to Diagnose a Blackbox Probe When curl Succeeds](https://oneuptime.com/blog/post/2026-11-15-how-to-diagnose-a-blackbox-probe-when-curl-succeeds/view)).

## Step 3: Pipe the Raw Bytes Into a Parity-Exact Go RE2 Tester

Do not test Blackbox patterns in `grep -P`, Python `re`, or a PCRE browser tool. Blackbox compiles patterns with Go's standard `regexp` package ([`regexp/syntax`](https://pkg.go.dev/regexp/syntax), RE2), which behaves differently from PCRE:

- `.` does **not** match `\n` unless `(?s)` is enabled.
- Lookaheads `(?=...)`, negative lookaheads `(?!...)`, and backreferences (`\1`) are rejected at config load time.
- Decompression (`gzip`/`deflate`) runs before `http.MaxBytesReader`, which runs before `regexp.Match`.

This flow mirrors `prober/http.go` locally and immediately tells you *why* the match failed:

```mermaid
flowchart LR
    D["/probe?debug=true (resolved IP, redirects, lengths, compiled regexp)"] --> C["replay-blackbox.sh (curl --resolve saving /tmp/bb-body.bin + /tmp/bb-headers.txt)"]
    C --> G["check-re2.go (optional decompression + MaxBytesReader + Go RE2 Match)"]
    G --> H["Immediate diagnosis: match offset OR gzip magic / (?s) hint / control byte / body preview"]
```

Save this stdlib-only Go utility as `check-re2.go` (requires Go 1.21+ and zero external dependencies):

```go
package main

import (
	"bytes"
	"compress/flate"
	"compress/gzip"
	"errors"
	"flag"
	"fmt"
	"io"
	"net/http"
	"os"
	"regexp"
	"strings"
	"unicode/utf8"
)

func main() {
	pattern := flag.String("regex", "", "Go RE2 regular expression (exact string from blackbox.yml)")
	compression := flag.String("compression", "", "Decompression algorithm: gzip, deflate, or empty")
	sizeLimit := flag.Int64("body-size-limit", 0, "Maximum uncompressed bytes (mirrors body_size_limit; 0 = unlimited)")
	previewBytes := flag.Int("preview", 400, "Maximum bytes of decoded body preview to print on mismatch")
	flag.Parse()

	if *pattern == "" {
		fmt.Fprintln(os.Stderr, "usage: check-re2 -regex '<pattern>' [-compression gzip|deflate] [-body-size-limit N] < body.bin")
		os.Exit(2)
	}

	re, err := regexp.Compile(*pattern)
	if err != nil {
		fmt.Fprintf(os.Stderr, "ERROR: Go RE2 failed to compile pattern %q: %v\n", *pattern, err)
		os.Exit(2)
	}

	var reader io.ReadCloser = io.NopCloser(os.Stdin)
	switch strings.ToLower(*compression) {
	case "":
		// Raw bytes, matching Blackbox Exporter when compression is unset.
	case "gzip":
		gz, err := gzip.NewReader(reader)
		if err != nil {
			fmt.Fprintf(os.Stderr, "FAIL: gzip.NewReader failed: %v\n", err)
			os.Exit(1)
		}
		defer gz.Close()
		reader = gz
	case "deflate":
		fl := flate.NewReader(reader)
		defer fl.Close()
		reader = fl
	default:
		fmt.Fprintf(os.Stderr, "ERROR: unsupported -compression %q (use gzip, deflate, or empty)\n", *compression)
		os.Exit(2)
	}

	if *sizeLimit > 0 {
		reader = http.MaxBytesReader(nil, reader, *sizeLimit)
	}

	body, err := io.ReadAll(reader)
	if err != nil {
		var maxErr *http.MaxBytesError
		if errors.As(err, &maxErr) {
			fmt.Fprintf(os.Stderr, "FAIL: body exceeded body_size_limit=%d bytes (%v)\n", *sizeLimit, err)
			fmt.Fprintf(os.Stderr, "HINT: Blackbox Exporter logs 'Error reading HTTP body' and sets probe_failed_due_to_regex=1.\n")
			os.Exit(1)
		}
		fmt.Fprintf(os.Stderr, "FAIL: error reading body: %v\n", err)
		os.Exit(1)
	}

	fmt.Printf("Pattern (Go-quoted): %q\n", *pattern)
	fmt.Printf("Body length read:    %d bytes\n", len(body))

	if loc := re.FindIndex(body); loc != nil {
		fmt.Printf("MATCH: bytes [%d:%d] -> %q\n", loc[0], loc[1], string(body[loc[0]:loc[1]]))
		return
	}

	fmt.Println("NO MATCH")

	// Diagnostic hint 1: detect raw gzip magic bytes when compression was omitted.
	if len(body) >= 2 && body[0] == 0x1f && body[1] == 0x8b {
		fmt.Println("HINT: Body starts with gzip magic bytes (1f 8b). Set compression: gzip in blackbox.yml or drop Accept-Encoding.")
	} else if !utf8.Valid(body) {
		fmt.Println("HINT: Body contains non-UTF-8 binary bytes (possible brotli/deflate/gzip payload without matching compression config).")
	}

	// Diagnostic hint 2: test whether dotall (?s) or case-insensitive (?i) fixes the match.
	if sRe, err := regexp.Compile("(?s)" + *pattern); err == nil && sRe.Match(body) {
		fmt.Println("HINT: Adding (?s) makes the pattern match! Go RE2 '.' does not match '\\n' by default.")
	}
	if iRe, err := regexp.Compile("(?i)" + *pattern); err == nil && iRe.Match(body) {
		fmt.Println("HINT: Adding (?i) makes the pattern match! Check letter casing in the response.")
	}

	// Diagnostic hint 3: detect YAML-mangled control characters in the pattern.
	for _, r := range *pattern {
		if r < 0x20 && r != '\n' && r != '\r' && r != '\t' {
			fmt.Printf("HINT: Pattern contains ASCII control byte 0x%02x (common when YAML double-quotes parse \\b as backspace).\n", r)
			break
		}
	}

	limit := min(len(body), max(0, *previewBytes))
	if bytes.ContainsAny(body[:limit], "\x00\x01\x02\x03\x04\x05\x06\x07\x08") || !utf8.Valid(body) {
		fmt.Printf("Body preview (hex, first %d bytes): %x\n", min(limit, 32), body[:min(limit, 32)])
	} else {
		for limit > 0 && !utf8.Valid(body[:limit]) {
			limit--
		}
		fmt.Printf("Body preview (first %d of %d bytes):\n---\n%s\n---\n", limit, len(body), strings.TrimSuffix(string(body[:limit]), "\n"))
	}
	os.Exit(1)
}
```

If your server sends Brotli (`Content-Encoding: br`), `check-re2.go` flags the non-UTF-8 binary payload immediately because Go's standard library does not include a Brotli decoder (`blackbox_exporter` bundles `github.com/andybalholm/brotli`). Pipe through `brotli -d` locally to inspect the plaintext, and set `compression: br` in `blackbox.yml`.

## The 6 Silent Culprits Behind `probe_failed_due_to_regex == 1`

Running `replay-blackbox.sh` into `check-re2.go` against real `blackbox_exporter v0.30.0` probes exposes six recurring root causes:

| # | Silent Culprit | Exact `/probe?debug=true` Clues | Fix in `blackbox.yml` |
| :- | :--- | :--- | :--- |
| 1 | Multiline JSON or HTML without `(?s)` | `status_code=200`, `redirects=0`, lengths match `curl`, `Body did not match regular expression` | Prefix regex with `(?s)` or use `fail_if_body_json_not_matches_cel` |
| 2 | `body_size_limit` exceeded | `msg="Error reading HTTP body" err="http: request body too large"`, `uncompressed_body_length` capped at limit, `probe_failed_due_to_regex 1` | Raise `body_size_limit` above max uncompressed size (or set `0`) |
| 3 | Compressed body without matching `compression:` | `status_code=200`, `content_length == uncompressed_body_length` (compressed size), `Body did not match regular expression` | Pair `headers: { Accept-Encoding: gzip }` with `compression: gzip` (or `br`/`deflate`) |
| 4 | `302` redirect to SSO/login returning `200` HTML | `msg="Received redirect" location="/login..."`, `probe_http_redirects 1`, `status_code=200`, `probe_failed_due_to_regex 1` | Set `follow_redirects: false` and `valid_status_codes: [200]`, or configure auth |
| 5 | WAF / CDN bot challenge on default `User-Agent` or IPv6 | `status_code=200`, `redirects=0`, `content_length` differs from `curl`, `probe_ip_protocol 6` | Allowlist a dedicated probe `User-Agent`/header in WAF or pin `preferred_ip_protocol: ip4` |
| 6 | YAML double-quote backslash mangling (`"\bok\b"`) | `--config.check` succeeds, logs show `regexp="\bok\b"` (single backslash!), `probe_failed_due_to_regex 1` | Single-quote regexes in YAML (`'\bok\b'`) |

Let's verify each one with real `v0.30.0` probe behavior and exact fixes.

### 1. Multiline JSON or HTML Without `(?s)`

Pretty-printed JSON breaks any regex using `.*` across two fields:

```bash
go run check-re2.go -regex '"service":\s*"payments-api".*"status":\s*"ok"' < /tmp/bb-body.bin
```

```text
Pattern (Go-quoted): "\"service\":\\s*\"payments-api\".*\"status\":\\s*\"ok\""
Body length read:    109 bytes
NO MATCH
HINT: Adding (?s) makes the pattern match! Go RE2 '.' does not match '\n' by default.
Body preview (first 109 of 109 bytes):
---
{
  "service": "payments-api",
  "status": "ok",
  "checks": {
    "database": "ok",
    "redis": "ok"
  }
}
---
```

Prefixing the pattern with `(?s)` enables dotall mode in Go RE2 so `.` matches `\n`:

```bash
go run check-re2.go -regex '(?s)"service":\s*"payments-api".*"status":\s*"ok"' < /tmp/bb-body.bin
```

```text
Pattern (Go-quoted): "(?s)\"service\":\\s*\"payments-api\".*\"status\":\\s*\"ok\""
Body length read:    109 bytes
MATCH: bytes [4:47] -> "\"service\": \"payments-api\",\n  \"status\": \"ok\""
```

Even better: for JSON endpoints in Blackbox Exporter `v0.30.0`, replace fragile regexes with `fail_if_body_json_not_matches_cel` so whitespace and key ordering never matter (see [Validate JSON Health Responses with Blackbox Exporter CEL](https://oneuptime.com/blog/post/2026-12-02-blackbox-json-health-cel/view)). Avoid combining body regex and body CEL checks in the same module, because `matchRegularExpressions` drains `byteCounter` to EOF before `matchCELExpressions` reads it.

### 2. `body_size_limit` Exceeding `http.MaxBytesReader`

A common misconception is that `body_size_limit` silently truncates the body and runs the regex on the prefix. In `v0.30.0` ([`prober/http.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/http.go)), `body_size_limit` wraps `resp.Body` in `http.MaxBytesReader` *after* decompression. When a 2,174-byte health payload hits `body_size_limit: 1KB`, Blackbox logs:

```text
level=ERROR source=http.go:54 msg="Error reading HTTP body" err="http: request body too large"
level=ERROR source=http.go:687 msg="Failed to read HTTP response body" err="http: request body too large"
probe_failed_due_to_regex 1
probe_http_content_length 2174
probe_http_uncompressed_body_length 1024
probe_http_status_code 200
probe_success 0
```

Look closely at those metrics: `probe_failed_due_to_regex` is `1` even though regex evaluation never ran, and `probe_http_uncompressed_body_length` is pinned to exactly `1024` while `probe_http_content_length` is `2174`. Running `check-re2.go -body-size-limit 1024` reproduces the exact error:

```text
FAIL: body exceeded body_size_limit=1024 bytes (http: request body too large)
HINT: Blackbox Exporter logs 'Error reading HTTP body' and sets probe_failed_due_to_regex=1.
```

Raise `body_size_limit` above the worst-case **uncompressed** response size (for example, `64KB` or `1MB`), because compressed `gzip`/`br` payloads expand before `MaxBytesReader` counts bytes.

### 3. Compression Mismatch (`DisableCompression: true`)

Because Blackbox Exporter's HTTP client disables Go's automatic gzip handling (`DisableCompression: true`), two opposite misconfigurations bite teams in production:

- **`headers: { Accept-Encoding: gzip }` without `compression: gzip`**: The server returns gzipped bytes, Blackbox feeds raw binary bytes (`1f 8b 08 ...`) directly to RE2, and the probe fails with `probe_failed_due_to_regex 1` while `probe_http_content_length` equals `probe_http_uncompressed_body_length`. The same failure occurs if an upstream proxy forces `Content-Encoding: gzip` or `br` regardless of `Accept-Encoding`.
- **`compression: gzip` without `headers: { Accept-Encoding: gzip }`**: Blackbox sends no `Accept-Encoding` header, the server returns plaintext JSON, and `getDecompressionReader` fails immediately with `msg="Failed to get decompressor for HTTP response body" err="gzip: invalid header"`, setting `probe_success 0` and `probe_failed_due_to_regex 0` (with `probe_http_uncompressed_body_length` dropping to `0` on responses up to 4 KiB, or 4,096 bytes below `probe_http_content_length` on larger ones because `gzip.NewReader` buffers the first 4 KiB before rejecting the header).

When you test the raw bytes from `replay-blackbox.sh`:

```bash
go run check-re2.go -regex '"status":\s*"ok"' < /tmp/bb-body.bin
```

```text
Pattern (Go-quoted): "\"status\":\\s*\"ok\""
Body length read:    64 bytes
NO MATCH
HINT: Body starts with gzip magic bytes (1f 8b). Set compression: gzip in blackbox.yml or drop Accept-Encoding.
Body preview (hex, first 32 bytes): 1f8b08000000000000ffaa562a4e2d2acb4c4e55b2522a48accc4dcd2b29d64d
```

Always pair `Accept-Encoding` and `compression` explicitly (note that [`config/config.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/config/config.go) validates via `isCompressionAcceptEncodingValid` that any configured `Accept-Encoding` permits the chosen `compression` algorithm, and rejects conflicting pairs like `compression: gzip` with `Accept-Encoding: br, identity`).

### 4. `302` Redirect to an SSO or Login Page Returning `200 OK`

When a health route gets placed behind SSO or session middleware, Blackbox follows redirects by default (`follow_redirects: true`, up to 10 hops). The final response is `200 OK`, so only the debug log and redirect counter expose what happened:

```text
level=INFO source=http.go:494 msg="Received redirect" location="/login?next=%2Fapi%2Fhealth"
level=DEBUG source=http.go:607 msg="Received HTTP response" status_code=200
level=ERROR source=http.go:65 msg="Body did not match regular expression" regexp="\"status\":\\s*\"ok\""
probe_failed_due_to_regex 1
probe_http_redirects 1
probe_http_status_code 200
```

`replay-blackbox.sh` immediately shows `final_url=https://api.example.com/login?next=%2Fapi%2Fhealth`, and `check-re2.go` prints the HTML login page. For API health checks, set `follow_redirects: false` and `valid_status_codes: [200]` so unexpected redirects fail as status-code errors instead of silently fetching login pages (see [Catch Login Redirects That Make Synthetic HTTP Checks Report False Success](https://oneuptime.com/blog/post/2026-12-04-catch-login-redirects-synthetic-http-checks-false-success/view)).

### 5. WAF or CDN Bot Challenge on Default `User-Agent` or IPv6

Many WAF and CDN rulesets treat `User-Agent: Blackbox-Exporter/0.30.0` (or traffic arriving over IPv6, since `preferred_ip_protocol` defaults to `ip6`) as an unverified bot and serve a `200 OK` HTML JavaScript challenge instead of `403`. In `/probe?debug=true`, you see `probe_http_status_code 200`, `probe_http_redirects 0`, and a `probe_http_content_length` that does not match your `curl` response.

Replaying with `replay-blackbox.sh` using `-A "Blackbox-Exporter/0.30.0"` and the resolved IP prints the challenge HTML immediately:

```text
Body preview (first 140 of 140 bytes):
---
<!doctype html><html><head><title>Just a moment...</title></head><body><p>Checking your browser before accessing the API.</p></body></html>
---
```

Fix this properly by allowing a dedicated probe `User-Agent` or secret header (`http_headers` with `secrets:` in `v0.30.0`) in your WAF rule, and separate dual-stack probes if IPv4 and IPv6 route to different edge policies (see [Expose Partial Dual-Stack Outages with Separate Blackbox IPv4 and IPv6 Checks](https://oneuptime.com/blog/post/2026-12-04-expose-partial-dual-stack-outages-blackbox-ipv4-ipv6-checks/view)).

### 6. YAML Double-Quote Backslash Mangling (The Silent `\b` Trap)

YAML double-quoted strings interpret backslash escapes *before* Blackbox Exporter passes the string to `regexp.Compile`. That creates two very different failure modes:

- Escapes like `"\s"` or `"\d"` fail loudly at config load time: `yaml: line 6: found unknown escape character`.
- Escapes that happen to be valid YAML control codes - especially `\b` (ASCII `0x08` backspace), `\t`, `\n`, `\r`, `\f`, `\v`, and `\0` - **pass `blackbox_exporter --config.check` cleanly** and compile into a regex looking for literal control bytes!

Worse, when Blackbox logs a failing double-quoted `"\bok\b"` in `v0.30.0`, `slog` re-quotes the ASCII `0x08` byte back as `"\bok\b"`:

```text
# MANGLED: YAML double-quoted "\bok\b" -> literal backspace 0x08!
level=ERROR source=http.go:65 msg="Body did not match regular expression" regexp="\bok\b"
probe_failed_due_to_regex 1
```

With `slog`'s text handler, a genuine word boundary `\b` logs **unquoted** when the pattern has no spaces or quotes (`regexp=\bok\b`), or **quoted with two backslashes** when quoting is required (`regexp="\\bstatus ok\\b"`). By contrast, a YAML-mangled `0x08` backspace always logs **double-quoted with a single backslash** (`regexp="\bok\b"`), and in the `Module configuration:` block at the bottom of `/probe?debug=true` it renders double-quoted (`- "\bok\b"`) instead of unquoted (`- \bok\b`).

Use this quoting reference whenever you write regexes in `blackbox.yml`:

| Goal | Broken YAML | Working YAML | Compiled Go RE2 Pattern |
| :--- | :--- | :--- | :--- |
| Match JSON key/value with whitespace | `"\"status\":\s*\"ok\""` (YAML parse error) | `'"status":\s*"ok"'` | `"status":\s*"ok"` |
| Match word boundary around `ok` | `"\bok\b"` (silent ASCII `0x08`!) | `'\bok\b'` | `\bok\b` |
| Match across newlines | `'"service":.*"status":"ok"'` (fails on `\n`) | `'(?s)"service":.*"status":"ok"'` | `(?s)"service":.*"status":"ok"` |
| Case-insensitive match | `'"status":"ok"'` (misses `"OK"`) | `'(?i)"status":\s*"ok"'` | `(?i)"status":\s*"ok"` |
| Match string containing single quote `'` | `'it's ok'` (YAML parse error) | `'it''s ok'` (double single-quote) | `it's ok` |
| Negative match (`status` not `error`) | `'"status":\s*"(?!error)'` (RE2 rejects `(?!...)`) | Use `fail_if_body_matches_regexp: ['"status":\s*"error"']` | `"status":\s*"error"` |

## Putting the Fixes Together in `blackbox.yml`

Here is a hardened `blackbox.yml` verified with `blackbox_exporter v0.30.0 --config.check` showing both the regex module and the JSON CEL alternative:

```yaml
modules:
  http_api_health_regex:
    prober: http
    timeout: 5s
    http:
      preferred_ip_protocol: ip4
      follow_redirects: false
      valid_status_codes: [200]
      body_size_limit: 64KB
      headers:
        User-Agent: "payments-health-monitor/1.0"
        Accept-Encoding: gzip
      compression: gzip
      fail_if_body_not_matches_regexp:
        - '(?s)"service":\s*"payments-api".*"status":\s*"ok"'
        - '\bhealthy\b'

  http_api_health_cel:
    prober: http
    timeout: 5s
    http:
      preferred_ip_protocol: ip4
      follow_redirects: false
      valid_status_codes: [200]
      body_size_limit: 64KB
      headers:
        User-Agent: "payments-health-monitor/1.0"
      fail_if_body_json_not_matches_cel: 'body.service == "payments-api" && body.status == "ok"'
```

Always validate config changes before reloading Blackbox Exporter:

```bash
blackbox_exporter --config.file=/etc/blackbox_exporter/blackbox.yml --config.check
```

## Alert Cleanly on Regex Failures in Prometheus and OneUptime

Grouping `probe_failed_due_to_regex == 1` separately from transport or status-code failures saves on-call responders from paging the network team when an API schema or WAF rule changed. Pair these rules with separate scrape-health alerts as described in [Alert Separately on Blackbox Scrape Failures and Target Probe Failures](https://oneuptime.com/blog/post/2026-12-04-alert-separately-blackbox-scrape-vs-target-probe-failures/view):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: blackbox-body-match-alerts
  namespace: monitoring
spec:
  groups:
    - name: blackbox.body-match
      interval: 30s
      rules:
        - alert: BlackboxBodyOrHeaderRegexFailed
          expr: probe_success == 0 and probe_failed_due_to_regex == 1
          for: 2m
          labels:
            severity: warning
            failure_class: regex_or_body_limit
          annotations:
            summary: "Blackbox regex check failed for {{ $labels.instance }}"
            description: >-
              Probe returned probe_failed_due_to_regex=1 for {{ $labels.instance }}
              (job {{ $labels.job }}). Run /probe?target={{ $labels.instance }}&module=<module>&debug=true
              to inspect status_code, redirects, body_size_limit errors, and the compiled regexp.

        - alert: BlackboxProbeFailedNonRegex
          expr: probe_success == 0 and probe_failed_due_to_regex == 0
          for: 2m
          labels:
            severity: critical
            failure_class: transport_status_or_decompression
          annotations:
            summary: "Blackbox HTTP probe failed for {{ $labels.instance }}"
            description: >-
              Probe failed before or outside regex evaluation (DNS, TCP/TLS, HTTP status code,
              decompression, or CEL expression error) for {{ $labels.instance }} (job {{ $labels.job }}).
```

Route those alerts into OneUptime via Alertmanager's webhook receiver using an Incoming Request monitor URL (see the [OneUptime Prometheus Alertmanager documentation](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager)):

```yaml
route:
  receiver: oneuptime
  group_by: ["alertname", "instance"]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: oneuptime
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/<secret-key>"
        send_resolved: true
```

If your team routinely needs synthetic HTTP checks where failed probes record response status codes, headers, and body assertions without exposing an open proxy endpoint, you can also run [OneUptime API Monitors](https://oneuptime.com/docs/en/monitor/api-monitor) or [Website Monitors](https://oneuptime.com/docs/en/monitor/website-monitor) alongside Prometheus Blackbox Exporter. Each check evaluates body criteria inside authenticated probes and stores the check result with your incident timeline.

## End-to-End Verification Checklist

After applying your fix to `blackbox.yml`, verify all three layers before closing the incident:

1. **Validate syntax and RE2 compilation** before reloading:
   ```bash
   blackbox_exporter --config.file=/etc/blackbox_exporter/blackbox.yml --config.check
   ```
   Confirm `msg="Config file is ok exiting..."`.
2. **Confirm local parity** with `replay-blackbox.sh` and `check-re2.go`:
   ```bash
   ./replay-blackbox.sh "https://api.example.com/health" "203.0.113.10" "payments-health-monitor/1.0" "gzip"
   go run check-re2.go -compression gzip -body-size-limit 65536 -regex '(?s)"service":\s*"payments-api".*"status":\s*"ok"' < /tmp/bb-body.bin
   ```
   Confirm `MATCH: bytes [...]` and exit status `0`.
3. **Verify the live Blackbox Exporter probe**:
   ```bash
   curl -sG "http://localhost:9115/probe" \
     --data-urlencode "module=http_api_health_regex" \
     --data-urlencode "target=https://api.example.com/health" \
     --data-urlencode "debug=true" | grep -E 'Probe succeeded|probe_failed_due_to_regex|probe_http_status_code|probe_http_redirects|probe_http_content_length|probe_http_uncompressed_body_length|probe_success'
   ```
   Confirm `msg="Probe succeeded"`, `probe_failed_due_to_regex 0`, `probe_http_redirects 0`, and `probe_success 1`.

## Summary

- Blackbox Exporter omits response bodies from `/probe?debug=true` by design ([`#1536`](https://github.com/prometheus/blackbox_exporter/issues/1536), [`#840`](https://github.com/prometheus/blackbox_exporter/issues/840)) so an open `/probe?target=` endpoint cannot act as an SSRF proxy.
- Always mine `/probe?debug=true` first: `Resolved target address`, `Received redirect`, `Error reading HTTP body`, `probe_http_content_length`, `probe_http_uncompressed_body_length`, `probe_http_redirects`, and the post-parse `Module configuration:` block usually point straight at the cause.
- Replay the exact wire request with `curl --resolve`, Blackbox's `User-Agent`, exact `Accept-Encoding`, and no `--compressed`, then pipe `/tmp/bb-body.bin` into `check-re2.go` to test decompression, `http.MaxBytesReader`, and Go RE2 matching identically to [`prober/http.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/http.go).
- Single-quote regexes in `blackbox.yml`, add `(?s)` for multiline matches (or switch JSON checks to `fail_if_body_json_not_matches_cel`), pair `Accept-Encoding` with `compression`, set `follow_redirects: false` on APIs, and size `body_size_limit` for uncompressed payloads.
