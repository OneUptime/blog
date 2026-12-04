# Catch Login Redirects That Make Synthetic HTTP Checks Report False Success

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Synthetic Monitoring, HTTP, Playwright, Authentication, Observability

Description: Stop synthetic HTTP and browser monitors from reporting green on 302 login redirects, SSO hops, and HTTP 200 auth walls using curl, Blackbox Exporter, Playwright, and OneUptime.

Your status page is green, every uptime check is returning `200 OK`, and Slack just lit up with customers unable to open the dashboard. When you finally inspect the synthetic check response body, it is not the dashboard at all - it is your `/login` form or your Okta/Entra SSO page answering `200 OK` after a silent `302 Found`.

Almost every HTTP monitoring tool follows redirects by default and treats any final `2xx` status as healthy. The moment a session cookie expires, a JWT signing key rotates, an auth proxy misconfigures its upstream cookie domain, or a Playwright `storageState` file stops attaching to requests, the application bounces the probe to a healthy sign-in page and your synthetic monitor proudly reports 100% availability for the entire outage.

```mermaid
sequenceDiagram
    participant Probe as Synthetic HTTP Monitor
    participant App as app.example.com
    participant IdP as sso.idp.example

    Probe->>App: GET /dashboard (Cookie or Authorization header)
    App-->>Probe: 302 Found (Location: https://sso.idp.example/oauth2/authorize)
    Note over Probe: Auto-follow enabled - strips Authorization and Cookie on cross-origin hop
    Probe->>IdP: GET /oauth2/authorize (unauthenticated)
    IdP-->>Probe: 200 OK (HTML Single Sign-On login form)
    Note over Probe: Final status is 200 OK - Monitor reports UP while users are locked out
```

Fixing this is more subtle than flipping `follow_redirects: false` everywhere. Disabling all redirects breaks legitimate canonical hops like `http://` to `https://` or `/dashboard` to `/dashboard/`, and it completely misses client-side SPA redirects and HTTP `200` soft login walls that emit zero `3xx` responses.

Below is how to classify all four real-world auth redirect failure modes and build a three-layer check across `curl`, Prometheus Blackbox Exporter `v0.29.1`, Playwright `v1.65.2`, and OneUptime `18.3.0`.

## The 4 Redirect and Login-Wall Failure Modes That Fake `200 OK`

When an authenticated route fails silently in synthetic monitoring, it almost always falls into one of four patterns. Each one breaks naive HTTP checks differently.

```mermaid
flowchart TD
    Req["Synthetic Monitor Requests /dashboard"] --> M1["1. Same-Origin 302/303/307"]
    Req --> M2["2. Cross-Origin 302 to IdP"]
    Req --> M3["3. HTTP 200 SPA JS Redirect"]
    Req --> M4["4. HTTP 200 Soft Login Wall"]

    M1 --> R1["Location: /login -> 200 OK HTML"]
    M2 --> R2["Location: sso.idp.example/oauth2/authorize -> 200 OK"]
    M3 --> R3["index.html 200 OK -> JS pushes /login in browser"]
    M4 --> R4["0 redirects -> 200 OK with password form"]

    R1 --> C1["Caught by: No-redirect check OR path+body assertion"]
    R2 --> C2["Caught by: No-redirect check OR origin+body assertion"]
    R3 --> C3["Caught by: Browser synthetic OR authenticated JSON API check"]
    R4 --> C4["Caught by: Authenticated marker + login-form deny check"]
```

### 1. Same-Origin `302`/`303`/`307` to `/login` Returning `200 OK`

Your backend middleware detects a missing, expired, or invalid session and replies `302 Found` with `Location: /login?next=%2Fdashboard`. Any HTTP probe that auto-follows redirects requests `/login`, gets `200 OK`, and records a successful check. Worse, response latency often drops because `/login` skips database queries and renders a lightweight template.

### 2. Cross-Origin OAuth2, OIDC, or SAML Redirect to an Identity Provider

Behind an auth gateway (oauth2-proxy, Envoy ext_authz, ALB OIDC, Cloudflare Access, or Spring Security), an unauthenticated request to `app.example.com/dashboard` returns `302 Found` pointing to `sso.idp.example/oauth2/authorize` (Okta, Microsoft Entra ID, Keycloak, Cognito).

Two things happen simultaneously on that hop:

- Standard HTTP clients (`curl`, Go's `net/http`, Playwright's `APIRequestContext`, and OneUptime's `HttpMonitorRequest`) strip `Authorization` and host-scoped `Cookie` headers whenever a redirect crosses origins, preventing credential leakage.
- The IdP is usually a high-availability SaaS endpoint that responds `200 OK` with a sign-in page even when your application's token validation or session store is completely broken.

You end up monitoring whether your identity provider's login form is reachable instead of whether your application is working.

### 3. HTTP `200 OK` SPA / Client-Side Redirect (JavaScript or Meta Refresh)

Single-page applications hosted on a CDN or Nginx return `index.html` with `HTTP 200 OK` and `0` HTTP redirects for every route. Only after the browser executes the JavaScript bundle - calling `/api/v1/session`, getting `401` or `{ "authenticated": false }`, and running `window.location.replace('/login')` or React Router navigation - does the user get bounced to the sign-in screen. The same blind spot applies to `<meta http-equiv="refresh" content="0;url=/login">` responses.

Because pure HTTP clients (`curl`, Blackbox Exporter, API monitors) do not execute JavaScript, they see `HTTP 200`, `0` redirects, and the exact same static shell HTML (`<div id="root"></div>`) whether authentication works or not. Catching this requires either a real browser synthetic check or a direct probe against the authenticated JSON API backing the SPA.

### 4. HTTP `200 OK` Soft Login Wall (Zero Redirects)

Some legacy portals, reverse-proxy error interceptors, and SSR frameworks render the login form inline at the requested URL with `HTTP 200 OK` and no `Location` header at all. Even a strict `follow_redirects: false` check reports green here because the first and only response is `200 OK`.

### Failure Mode Detection Matrix

Testing a synthetic endpoint against all six realistic outcomes (two healthy, four failing) shows why no single check property is sufficient on its own:

| Scenario | Final HTTP Status (Followed) | Redirect Hops | Default HTTP (`follow=true`, `2xx`) | No-Redirect Only (`status == 200`) | Hardened HTTP (Origin + Path + Positive/Negative Body) | Authenticated JSON API Probe | Browser Synthetic (Playwright) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1. Healthy authenticated `/dashboard/` | `200` | `0` | Pass | Pass | Pass | Pass | Pass |
| 2. Canonical redirect (`301` `/dashboard` -> `/dashboard/`) | `200` | `1` | Pass | False Fail | Pass (when allowlisted) | Pass (or target canonical URL) | Pass |
| 3. Same-origin `302` -> `/login` -> `200` | `200` | `1` | False Pass | Caught (`302`) | Caught | Caught (`401`/`302`/JSON) | Caught |
| 4. Cross-origin `302` -> `sso.idp.example` -> `200` | `200` | `1` | False Pass | Caught (`302`) | Caught | Caught (`302`/off-origin) | Caught |
| 5. HTTP `200` SPA shell -> JS redirect to `/login` | `200` | `0` | False Pass | False Pass | False Pass on CSR shell; Caught on SSR | Caught (probes `/api/v1/session`) | Caught |
| 6. HTTP `200` inline soft login wall | `200` | `0` | False Pass | False Pass | Caught | Caught | Caught |

## Separating Legitimate Canonical Redirects from Auth Redirects

Blindly forbidding every `3xx` response causes noisy false positives on endpoints that legitimately redirect before serving content. Before tightening your monitors, classify redirects explicitly:

| Redirect Category | Example | Should Monitor Allow? | Policy |
| --- | --- | --- | --- |
| Scheme upgrade | `http://app.example.com/dashboard` -> `301`/`308` -> `https://app.example.com/dashboard` | Only on a dedicated redirect check | Point authenticated checks directly at `https://` so scheme upgrades never consume redirect budget |
| Trailing slash / canonical path | `https://app.example.com/dashboard` -> `301` -> `https://app.example.com/dashboard/` | Optional (prefer monitoring the canonical URL) | Allow only if same-origin, status `301`/`308`, and target path matches an explicit allowlist |
| Canonical host | `example.com` -> `301` -> `www.example.com` | Only on a public marketing redirect check | Never mix apex-to-`www` checks with authenticated checks because host-only cookies and `Authorization` headers drop across hosts |
| Same-origin login bounce | `/dashboard` -> `302`/`303`/`307` -> `/login?next=/dashboard` | Never | Fail immediately on hop status, path regex, and missing authenticated payload |
| Cross-origin SSO / OIDC / SAML | `app.example.com/dashboard` -> `302` -> `idp.example.com/oauth2/authorize` | Never (for post-auth checks) | Fail immediately on origin change; monitor the interactive SSO flow in a separate browser journey |

Whenever possible, split your monitoring into two dedicated checks rather than overloading one probe: point your authenticated check directly at the final canonical `https://` URL with redirects disabled, and monitor your `http://` -> `https://` or apex -> `www` redirect in its own probe (see [Separate Redirect Availability from Final-Page Latency in Blackbox](https://oneuptime.com/blog/post/2026-12-02-blackbox-redirect-availability-latency/view)).

## The 3-Layer Defense-in-Depth Assertion Gate

Every reliable authenticated synthetic check enforces three sequential gates, regardless of whether it runs in `curl`, Blackbox Exporter, Playwright, or OneUptime:

```mermaid
flowchart LR
    Start["Request Protected Route"] --> G1{"Gate 1: Status & Redirect Policy"}
    G1 -->|"Non-200 or disallowed 3xx"| Fail1["FAIL: Non-200 or Unexpected Redirect"]
    G1 -->|"301/308 matches canonical allowlist"| Hop["Follow Allowed Hop"] --> G1
    G1 -->|"200 OK"| G2{"Gate 2: Final Origin & Path"}
    G2 -->|"Off-origin OR matches /login /oauth /saml"| Fail2["FAIL: Auth URL Drift"]
    G2 -->|"Expected origin & path"| G3{"Gate 3: Authenticated Content / DOM"}
    G3 -->|"Missing auth marker OR login form present"| Fail3["FAIL: Soft Login Wall / SPA Bounce"]
    G3 -->|"Auth marker verified"| Pass["PASS: Truly Authenticated"]
```

## Tool-by-Tool Defaults and Exact Hardened Settings

Default redirect behavior differs subtly across monitoring tools. Every option below is verified against pinned upstream releases: `curl 8.5.0`, Prometheus Blackbox Exporter `v0.29.1`, Playwright `v1.65.2`, and OneUptime `18.3.0`.

| Tool / Monitor Type | Default Redirect Behavior | Cross-Origin Credential Handling | Exact Config / API to Catch Login Redirects | Critical Gotcha |
| --- | --- | --- | --- | --- |
| `curl` (`8.5.0`) | Does not follow unless `-L` / `--location` is passed | Strips `Authorization` and `-u` on different host/port (unless `--location-trusted`) | Omit `-L` (or cap `--max-redirs`), inspect `%{http_code}`, `%{url_effective}`, `%{redirect_url}`, plus body assertions | `curl -fsSL` exits `0` on `302 -> /login 200`; `read -r` under `set -e` fails if `--write-out` lacks trailing `\n` |
| Blackbox Exporter (`v0.29.1`) | `follow_redirects: true` (up to 10 hops) | Go `net/http` strips `Authorization` and `Cookie` on cross-host hops | `follow_redirects: false`, `valid_status_codes: [200]`, `fail_if_body_not_matches_regexp`, `fail_if_body_matches_regexp`, `fail_if_body_json_not_matches_cel` | Legacy `no_follow_redirects` is deprecated; `probe_http_redirects` still reports `1` on an unfollowed `302` (`prober/http.go`) |
| Playwright API (`v1.65.2`) | `maxRedirects: 20` | Strips `authorization` on `locationURL.origin !== url.origin`, reloads jar cookies (`fetch.ts`) | `request.get(url, { maxRedirects: 0 })` returns raw `3xx` `APIResponse` without throwing | `maxRedirects: 1` throws `Max redirect count exceeded` on hop 2, while `maxRedirects: 0` resolves with the `3xx` response |
| Playwright Browser (`v1.65.2`) | Browser follows all HTTP and JS redirects | Browser drops host-only / `SameSite=Strict` cookies across sites | Walk `response.request().redirectedFrom()`, `expect(page).toHaveURL(...)`, plus authenticated-only DOM locator | `storageState` excludes `sessionStorage` and defaults `indexedDB: false`; stale state silently bounces to `/login` |
| OneUptime Website & API Monitor (`18.3.0`) | Follows up to `10` hops (`doNotFollowRedirects` defaults to `false`) | Strips all request headers and mTLS client cert on cross-origin hop (`HttpMonitorRequest.ts`) | Enable **Do not follow redirects** (`doNotFollowRedirects: true`) AND tighten status criteria to `== 200` + Body/JS Expression check | Default Website/API criteria treat **all `2xx` and `3xx` (`>= 200 && < 400`)** as Online - toggling no-redirect alone still marks `302` Online! |
| OneUptime Custom Code Monitor (`18.3.0`) | Sandbox `axios` enforces `maxRedirects = 0` (`VMHttpBridge.ts`) | Never follows redirects automatically | Catch `error.response` on `3xx`, inspect `headers.location`, follow only allowlisted canonical hops, validate body | Non-2xx statuses throw `AxiosError` with `error.response`; do not pass function `validateStatus` across the sandbox |
| OneUptime Synthetic Monitor (`18.3.0`) | Browser follows all HTTP and JS redirects; sandbox `axios` defaults `maxRedirects: 5` (configurable `0..5`) | Browser standard rules; sandbox `axios` routes through egress proxy | Combine optional `axios.get(url, { maxRedirects: 0 })` pre-check with `page.goto()`, `response.status()`, `page.url()`, and `page.getByTestId(...).waitFor()` | Worker RPC sandbox disables `page.on(...)`, `page.request`, and `request.redirectedFrom()`; assert `page.url()` + DOM + `axios` pre-check instead |

## 1. Hardened `curl` Synthetic Redirect Checker (CI and Shell Probes)

Running `curl -fsSL https://app.example.com/dashboard/` in a cron job or CI smoke test is one of the most common sources of false green deploys. Against a local test harness with six routes (`/dashboard/`, `/canonical/dashboard`, `/same-origin-login`, `/cross-origin-sso`, `/spa-js-redirect`, and `/soft-login-wall`), `curl -fsSL` returned exit code `0` on every single failing route:

```text
/dashboard/          -> exit=0 status=200 redirects=0 effective=http://127.0.0.1:18081/dashboard/
/canonical/dashboard -> exit=0 status=200 redirects=1 effective=http://127.0.0.1:18081/dashboard/
/same-origin-login   -> exit=0 status=200 redirects=1 effective=http://127.0.0.1:18081/login?next=%2Fdashboard%2F
/cross-origin-sso    -> exit=0 status=200 redirects=1 effective=http://127.0.0.1:18082/oauth2/authorize?client_id=acme-web&redirect_uri=...
/spa-js-redirect     -> exit=0 status=200 redirects=0 effective=http://127.0.0.1:18081/spa-js-redirect
/soft-login-wall     -> exit=0 status=200 redirects=0 effective=http://127.0.0.1:18081/soft-login-wall
```

Notice also what happened when sending `-H "Authorization: Bearer synthetic-probe-token"` with `curl -L` against `/cross-origin-sso`: `curl` stripped the header on the port change (cross-origin hop) and the IdP responded `200 OK`:

```text
HTTP/1.1 302 Found
Location: http://127.0.0.1:18082/oauth2/authorize?client_id=acme-web&redirect_uri=http%3A%2F%2F127.0.0.1%3A18081%2Fcallback
HTTP/1.1 200 OK
X-IdP-Saw-Auth-Header: false
```

The script below fixes all three gates using `curl` `--write-out` metadata ([curl manpage](https://curl.se/docs/manpage.html)). Note the trailing `\n` in `--write-out` and `mapfile -t`: omitting the newline causes `read -r` under `set -e` to exit `1` on EOF before any assertion runs.

```bash
#!/usr/bin/env bash
# check-auth-endpoint.sh
# Usage:
#   ./check-auth-endpoint.sh <url> [allow_canonical_redirects=0|1] [expected_marker]
set -euo pipefail

TARGET_URL="${1:?Usage: $0 <url> [allow_canonical_redirects=0|1] [expected_marker]}"
ALLOW_CANONICAL="${2:-0}"
EXPECTED_MARKER="${3:-data-testid=\"org-switcher\"}"
AUTH_PATH_DENY_RE='/(login|signin|sign-in|sso|oauth2?|authorize|saml|auth/realms)(/|\?|$)'

body_file="$(mktemp)"
trap 'rm -f "$body_file"' EXIT

curl_args=(
  --silent
  --show-error
  --max-time 10
  --output "$body_file"
  --write-out '%{http_code}\n%{num_redirects}\n%{url_effective}\n%{redirect_url}\n'
)

if [[ -n "${SYNTH_AUTH_HEADER:-}" ]]; then
  curl_args+=(-H "$SYNTH_AUTH_HEADER")
fi

if [[ "$ALLOW_CANONICAL" == "1" ]]; then
  curl_args+=(--location --max-redirs 3)
fi

mapfile -t meta < <(curl "${curl_args[@]}" "$TARGET_URL")
status="${meta[0]:-000}"
num_redirects="${meta[1]:-0}"
effective_url="${meta[2]:-}"
redirect_url="${meta[3]:-}"

url_origin() {
  printf '%s' "$1" | sed -E 's#^(https?://[^/?#]+).*#\1#' | tr '[:upper:]' '[:lower:]'
}

target_origin="$(url_origin "$TARGET_URL")"
effective_origin="$(url_origin "$effective_url")"
effective_url_lower="$(printf '%s' "$effective_url" | tr '[:upper:]' '[:lower:]')"

# Gate 1: Reject redirects when strict mode is enabled, and require HTTP 200
case "$status" in
  301|302|303|307|308)
    echo "FAIL [HTTP $status redirect] target=$TARGET_URL location=${redirect_url:-<missing>}" >&2
    exit 1
    ;;
esac

if [[ "$status" -ne 200 ]]; then
  echo "FAIL [HTTP $status] target=$TARGET_URL effective=$effective_url" >&2
  exit 1
fi

# Gate 2: Reject cross-origin hops and case-insensitive auth/login path drift
if [[ "$effective_origin" != "$target_origin" ]]; then
  echo "FAIL [cross-origin redirect] expected_origin=$target_origin effective=$effective_url redirects=$num_redirects" >&2
  exit 1
fi

if [[ "$effective_url_lower" =~ $AUTH_PATH_DENY_RE ]]; then
  echo "FAIL [login URL drift] effective=$effective_url redirects=$num_redirects" >&2
  exit 1
fi

# Gate 3: Reject login-wall markup and require an authenticated-only marker
if grep -Eqi '<input[^>]+type=["'\'']password["'\'']|<form[^>]+action=["'\''][^"'\'']*(login|signin|sign-in|oauth|saml)|<title>[^<]*(sign in|single sign-on)' "$body_file"; then
  echo "FAIL [login wall markup in HTTP 200 body] effective=$effective_url redirects=$num_redirects" >&2
  exit 1
fi

if ! grep -Fq "$EXPECTED_MARKER" "$body_file"; then
  echo "FAIL [missing authenticated marker] marker=$EXPECTED_MARKER effective=$effective_url redirects=$num_redirects" >&2
  exit 1
fi

echo "PASS [HTTP $status] effective=$effective_url redirects=$num_redirects"
```

Running this script live against all six local test routes in canonical-tolerant mode (`ALLOW_CANONICAL=1`) passes both healthy routes and fails all four auth failure scenarios with actionable diagnostics:

```text
/dashboard/          -> rc=0 | PASS [HTTP 200] effective=http://127.0.0.1:18081/dashboard/ redirects=0
/canonical/dashboard -> rc=0 | PASS [HTTP 200] effective=http://127.0.0.1:18081/dashboard/ redirects=1
/same-origin-login   -> rc=1 | FAIL [login URL drift] effective=http://127.0.0.1:18081/login?next=%2Fdashboard%2F redirects=1
/cross-origin-sso    -> rc=1 | FAIL [cross-origin redirect] expected_origin=http://127.0.0.1:18081 effective=http://127.0.0.1:18082/oauth2/authorize?... redirects=1
/spa-js-redirect     -> rc=1 | FAIL [missing authenticated marker] marker=data-testid="org-switcher" effective=http://127.0.0.1:18081/spa-js-redirect redirects=0
/soft-login-wall     -> rc=1 | FAIL [login wall markup in HTTP 200 body] effective=http://127.0.0.1:18081/soft-login-wall redirects=0
```

Keep one limitation in mind: if your SPA serves an identical client-rendered `index.html` shell (`<div id="root"></div>`) for both logged-in and logged-out users, no static HTML check on the shell can tell them apart. For client-rendered SPAs, run `check-auth-endpoint.sh` against the JSON session API (`/api/v1/session`) or run a browser check in Playwright.

## 2. Prometheus Blackbox Exporter (`v0.29.1`)

In Prometheus Blackbox Exporter `v0.29.1` ([CONFIGURATION.md](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md)), `http.follow_redirects` defaults to `true` and `valid_status_codes` defaults to any `2xx`. (Note that the older `no_follow_redirects` option is deprecated and emits a warning on startup in `v0.29.1`.)

Below are three production-ready Blackbox modules validated with `quay.io/prometheus/blackbox-exporter:v0.29.1 --config.check`:

- `http_200_no_redirect`: strict check for canonical URLs where any `3xx` must fail immediately.
- `http_200_canonical_only`: allows canonical redirects while blocking login pages and unauthenticated headers.
- `http_json_session_cel`: uses Blackbox Exporter's native CEL evaluator (`fail_if_body_json_not_matches_cel`) to probe an authenticated JSON API behind a JavaScript SPA (for more on this pattern, see [Probe an Authenticated API Behind a JavaScript Login](https://oneuptime.com/blog/post/2026-12-02-probe-api-behind-javascript-login/view)).

```yaml
# blackbox.yml (validated against quay.io/prometheus/blackbox-exporter:v0.29.1)
modules:
  http_200_no_redirect:
    prober: http
    timeout: 5s
    http:
      method: GET
      follow_redirects: false
      valid_status_codes: [200]
      fail_if_body_not_matches_regexp:
        - 'data-testid="org-switcher"'
      fail_if_body_matches_regexp:
        - '<input[^>]+type=["'']password["'']'
        - '(?i)<form[^>]+action=["''][^"'']*(login|signin|sign-in|oauth|saml)'
        - '(?i)<title>[^<]*(sign in|single sign-on)'

  http_200_canonical_only:
    prober: http
    timeout: 5s
    http:
      method: GET
      follow_redirects: true
      valid_status_codes: [200]
      fail_if_header_not_matches:
        - header: X-Auth-State
          regexp: '^authenticated$'
      fail_if_body_not_matches_regexp:
        - 'data-testid="org-switcher"'
      fail_if_body_matches_regexp:
        - '<input[^>]+type=["'']password["'']'
        - '(?i)<form[^>]+action=["''][^"'']*(login|signin|sign-in|oauth|saml)'
        - '(?i)<title>[^<]*(sign in|single sign-on)'

  http_json_session_cel:
    prober: http
    timeout: 5s
    http:
      method: GET
      follow_redirects: false
      valid_status_codes: [200]
      headers:
        Authorization: "Bearer synthetic-probe-token"
      fail_if_header_not_matches:
        - header: Content-Type
          regexp: '^application/json'
      fail_if_body_json_not_matches_cel: 'body.authenticated == true && body.orgId == "org_prod_42"'
```

Validate the file before reloading Blackbox Exporter:

```bash
docker run --rm -v "$PWD/blackbox.yml:/etc/blackbox_exporter/config.yml:ro" \
  quay.io/prometheus/blackbox-exporter:v0.29.1 \
  --config.file=/etc/blackbox_exporter/config.yml --config.check
```

Live `/probe` results from `v0.29.1` against the same six-scenario mock server highlight both the fix and a subtle metric behavior worth knowing:

```text
--- module: http_2xx_default (vulnerable) ---
/same-origin-login -> probe_failed_due_to_regex 0 probe_http_redirects 1 probe_http_status_code 200 probe_success 1
/cross-origin-sso  -> probe_failed_due_to_regex 0 probe_http_redirects 1 probe_http_status_code 200 probe_success 1
/soft-login-wall   -> probe_failed_due_to_regex 0 probe_http_redirects 0 probe_http_status_code 200 probe_success 1

--- module: http_200_no_redirect ---
/dashboard/          -> probe_failed_due_to_regex 0 probe_http_redirects 0 probe_http_status_code 200 probe_success 1
/canonical/dashboard -> probe_failed_due_to_regex 0 probe_http_redirects 1 probe_http_status_code 301 probe_success 0
/same-origin-login   -> probe_failed_due_to_regex 0 probe_http_redirects 1 probe_http_status_code 302 probe_success 0
/cross-origin-sso    -> probe_failed_due_to_regex 0 probe_http_redirects 1 probe_http_status_code 302 probe_success 0
/soft-login-wall     -> probe_failed_due_to_regex 1 probe_http_redirects 0 probe_http_status_code 200 probe_success 0

--- module: http_200_canonical_only ---
/dashboard/          -> probe_failed_due_to_regex 0 probe_http_redirects 0 probe_http_status_code 200 probe_success 1
/canonical/dashboard -> probe_failed_due_to_regex 0 probe_http_redirects 1 probe_http_status_code 200 probe_success 1
/same-origin-login   -> probe_failed_due_to_regex 1 probe_http_redirects 1 probe_http_status_code 200 probe_success 0
/cross-origin-sso    -> probe_failed_due_to_regex 1 probe_http_redirects 1 probe_http_status_code 200 probe_success 0
/soft-login-wall     -> probe_failed_due_to_regex 1 probe_http_redirects 0 probe_http_status_code 200 probe_success 0

--- module: http_json_session_cel (unauthenticated HTTP 200 JSON) ---
probe_failed_due_to_cel 1
probe_http_status_code 200
probe_success 0
```

Look closely at `/same-origin-login` under `http_200_no_redirect`: `probe_http_redirects` is `1` even though `follow_redirects: false` prevented Blackbox from following the hop. Inside Blackbox Exporter's `prober/http.go`, `client.CheckRedirect` records `redirects = len(via)` right before returning `"don't follow redirects"`, leaving `probe_http_status_code` at `302` and `probe_success` at `0`.

Pair these modules with explicit Prometheus alerting rules so unexpected redirect spikes alert even before a regex breaks:

```yaml
groups:
  - name: synthetic-auth-redirects
    rules:
      - alert: SyntheticAuthEndpointRedirected
        expr: |
          (
            probe_http_status_code{module=~"http_200_no_redirect|http_200_canonical_only|http_json_session_cel"} >= 300
            and probe_http_status_code{module=~"http_200_no_redirect|http_200_canonical_only|http_json_session_cel"} < 400
          )
          and probe_success{module=~"http_200_no_redirect|http_200_canonical_only|http_json_session_cel"} == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Authenticated endpoint {{ $labels.instance }} returned HTTP {{ $value }} redirect"

      - alert: SyntheticAuthSoftLoginWall
        expr: |
          probe_success{module=~"http_200_no_redirect|http_200_canonical_only|http_json_session_cel"} == 0
          and (probe_failed_due_to_regex == 1 or probe_failed_due_to_cel == 1)
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Authenticated endpoint {{ $labels.instance }} returned HTTP 200 without expected auth payload"
```

## 3. Playwright (`v1.65.2`): API Probes, Browser Redirect Chains, and `storageState` Pitfalls

Playwright gives you two distinct synthetic layers: lightweight HTTP inspection via [`APIRequestContext`](https://playwright.dev/docs/api/class-apirequestcontext) and full JavaScript/DOM execution via [`Page`](https://playwright.dev/docs/api/class-page) and [web-first assertions](https://playwright.dev/docs/test-assertions).

### Catching `302` Hops Directly with `APIRequestContext`

In Playwright `v1.65.2` (`packages/playwright-core/src/server/fetch.ts`), `APIRequestContext` defaults to `maxRedirects: 20` and strips `authorization` whenever a redirect crosses origins. Passing `maxRedirects: 0` returns the raw `3xx` `APIResponse` directly without throwing, so you can inspect the `Location` header and decide whether the hop is canonical or an auth bounce:

```typescript
// tests/auth-api-redirect.spec.ts
import { test, expect } from "@playwright/test";

const AUTH_DENY_RE = /\/(login|signin|sign-in|sso|oauth2?|authorize|saml)(\/|\?|$)/i;
const REDIRECT_STATUSES = new Set([301, 302, 303, 307, 308]);

test("protected dashboard API does not redirect to login", async ({ request }) => {
  const startUrl = new URL("https://app.example.com/api/v1/session");
  let currentUrl = startUrl;
  const maxCanonicalHops = 2;

  for (let hop = 0; hop <= maxCanonicalHops; hop++) {
    const response = await request.get(currentUrl.toString(), {
      maxRedirects: 0,
      headers: {
        Authorization: `Bearer ${process.env.SYNTH_API_TOKEN}`,
      },
    });

    if (REDIRECT_STATUSES.has(response.status())) {
      const location = response.headers()["location"];
      expect(location, `HTTP ${response.status()} missing Location header`).toBeTruthy();

      const nextUrl = new URL(location, currentUrl);
      expect(
        nextUrl.origin,
        `Cross-origin redirect to ${nextUrl.toString()} blocked`,
      ).toBe(startUrl.origin);
      expect(
        nextUrl.pathname,
        `Redirected to login path ${nextUrl.toString()}`,
      ).not.toMatch(AUTH_DENY_RE);

      // Only permit permanent (301/308) trailing-slash canonicalization
      expect(
        [301, 308],
        `Non-canonical HTTP ${response.status()} redirect to ${nextUrl.toString()}`,
      ).toContain(response.status());
      expect(
        nextUrl.pathname,
        `Unexpected redirect ${currentUrl.pathname} -> ${nextUrl.pathname}`,
      ).toBe(`${currentUrl.pathname}/`);

      currentUrl = nextUrl;
      continue;
    }

    expect(response.status(), `Expected 200 OK at ${currentUrl}`).toBe(200);
    expect(response.headers()["content-type"] || "").toContain("application/json");

    const payload = await response.json();
    expect(payload.authenticated).toBe(true);
    expect(payload.orgId).toBe("org_prod_42");
    return;
  }

  throw new Error(`Exceeded ${maxCanonicalHops} canonical redirects from ${startUrl}`);
});
```

### Catching HTTP Redirects AND SPA Client-Side Redirects in a Real Browser

In a browser check, `page.goto()` automatically follows server-side `3xx` redirects, and your SPA may trigger a second client-side redirect milliseconds after hydration. Walk `response.request().redirectedFrom()` to audit every server hop, then use `expect(page).toHaveURL(...)` and an authenticated-only DOM locator to verify the browser stays on the dashboard after JS boots:

```typescript
// tests/auth-browser-redirect.spec.ts
import { test, expect, type Request } from "@playwright/test";

const EXPECTED_ORIGIN = "https://app.example.com";
const AUTH_PATH_DENY_RE = /\/(login|signin|sign-in|sso|oauth2?|authorize|saml)(\/|\?|$)/i;

function collectRedirectChain(finalRequest: Request): string[] {
  const urls: string[] = [];
  let cursor: Request | null = finalRequest;
  while (cursor) {
    urls.unshift(cursor.url());
    cursor = cursor.redirectedFrom();
  }
  return urls;
}

test("authenticated dashboard stays logged in with no auth redirects", async ({ page }) => {
  const response = await page.goto(`${EXPECTED_ORIGIN}/dashboard/`, {
    waitUntil: "domcontentloaded",
  });

  expect(response, "Navigation returned null response").not.toBeNull();
  expect(response!.status()).toBe(200);

  // Gate 1: Inspect every HTTP redirect hop that occurred during navigation
  const hops = collectRedirectChain(response!.request());
  for (const hopUrl of hops) {
    const parsed = new URL(hopUrl);
    expect(
      parsed.origin,
      `Off-origin redirect hop detected in chain: ${hops.join(" -> ")}`,
    ).toBe(EXPECTED_ORIGIN);
    expect(
      parsed.pathname,
      `Auth redirect hop detected in chain: ${hops.join(" -> ")}`,
    ).not.toMatch(AUTH_PATH_DENY_RE);
  }

  // Gate 3 (waits for SPA hydration and post-auth API calls to complete)
  await expect(page.getByTestId("org-switcher")).toBeVisible({ timeout: 10_000 });
  await expect(page.locator('input[type="password"]')).toHaveCount(0);

  // Gate 2 (re-verified AFTER JS hydration to catch client-side router bounces)
  await expect(page).toHaveURL(/^https:\/\/app\.example\.com\/dashboard\/?(\?.*)?$/, {
    ignoreCase: true,
  });
});
```

### Why Playwright `storageState` Silently Bounces Back to `/login`

A frequent reason browser synthetic monitors redirect to `/login` even though the setup step logged in cleanly is misconfigured or incomplete [`storageState`](https://playwright.dev/docs/auth). Use this diagnostic path whenever a saved auth state appears to be ignored:

```mermaid
flowchart TD
    Bounce["Browser Redirects to /login Using storageState"] --> Q1{"Was storageState loaded into the test context?"}
    Q1 -->|No| F1["Configure use.storageState in playwright.config.ts or test.use()"]
    Q1 -->|Yes| Q2{"Does state.json contain the session cookie or token?"}
    Q2 -->|No| Q3{"Did setup wait for post-login URL & DOM before saving?"}
    Q3 -->|No| F2["Wait for authenticated URL + DOM before calling context.storageState()"]
    Q3 -->|Yes| F3["Auth lives in sessionStorage or IndexedDB - inject sessionStorage via addInitScript or pass indexedDB: true"]
    Q2 -->|Yes| Q4{"Does cookie domain, path, Secure, and SameSite match target URL?"}
    Q4 -->|No| F4["Align baseURL origin/HTTPS with cookie host-only domain and Secure flag"]
    Q4 -->|Yes| F5["Cookie expired or revoked server-side - refresh state in setup project"]
```

| Root Cause | What Happens in Playwright `v1.65.2` | Fix |
| --- | --- | --- |
| Saving `state.json` without loading it into the test context | `context.storageState({ path })` only writes JSON to disk; tests still open a blank context unless configured | Set `use: { storageState: 'playwright/.auth/user.json' }` in `playwright.config.ts` with a `setup` project dependency, or call `test.use({ storageState })` |
| Capturing state before OIDC callback finishes | Clicking Sign In and immediately calling `storageState()` saves an empty jar before `Set-Cookie` arrives | `await expect(page.getByTestId('org-switcher')).toBeVisible()` before calling `context.storageState({ path })` |
| Host-only cookie domain or `Secure` flag mismatch | `cookieMatchesURL` (`network.ts`) requires exact `hostname === cookie.domain` when there is no leading dot, and drops `Secure` cookies on non-localhost `http://` | Match `baseURL` scheme and exact hostname (`app.example.com` vs `www.example.com`) between auth setup and synthetic runs |
| Auth token stored in `sessionStorage` or `IndexedDB` | `storageState()` never captures `sessionStorage`, and defaults `indexedDB` to `false` (`browserContext.ts`) | Pass `{ path, indexedDB: true }` for IndexedDB tokens, or extract `sessionStorage` in setup and seed it via `context.addInitScript()` |
| Expired cookie or rotated signing key | `CookieStore` prunes expired cookies (`expires * 1000 < Date.now()`), sending zero credentials | Run a dedicated setup project on a schedule shorter than session TTL, or log in fresh in critical synthetic journeys |

For full end-to-end login journeys that verify the sign-in flow itself, see [How to Catch Broken Login Flows Behind a Healthy HTTP Endpoint](https://oneuptime.com/blog/post/2026-11-15-how-to-catch-broken-login-flows-behind-a-healthy-http-endpoint/view).

## 4. Catching Login Redirects in OneUptime (`18.3.0`)

OneUptime `18.3.0` provides four monitor types that map cleanly to the three defense layers. Checking the exact probe source in `18.3.0` surfaces two subtle behaviors you should account for right away.

### Website Monitor and API Monitor: Avoid the Default `< 400` Trap

By default, both the [OneUptime Website Monitor](https://oneuptime.com/docs/en/monitor/website-monitor) and [OneUptime API Monitor](https://oneuptime.com/docs/en/monitor/api-monitor) follow up to `10` redirects (`HTTP_MONITOR_MAX_REDIRECTS` in [`HttpMonitorRequest.ts`](https://github.com/OneUptime/oneuptime/blob/18.3.0/packages/Probe/Utils/Monitors/HttpMonitorRequest.ts)). On any cross-origin redirect, the probe clears request headers and drops client TLS certificates before requesting the next hop - meaning an API Monitor bounced to an external SSO host arrives unauthenticated and receives `200 OK`.

To catch login redirects in a Website or API Monitor, you must apply **both** of these settings:

1. **Check "Do not follow redirects"** in the monitor step configuration (`doNotFollowRedirects: true`).
2. **Tighten the Monitor Criteria from `< 400` to `== 200` (or `< 300`) and add a content assertion.**

That second step is critical. In OneUptime `18.3.0`, the default Online criteria for a new Website or API Monitor accept any `2xx` or `3xx` status (`Response Status Code >= 200` and `< 400`). If you only check **Do not follow redirects** without changing the status criteria, a `302 Found` redirect to `/login` still falls inside `200..399` and remains Online.

Configure your **Offline** criteria (match **Any** condition) like this:

- `Is Online` is `False`
- `Response Status Code` `Not Equal To` `200` (exact complement of `Equal To 200` below; catches `301`/`302`/`303`/`307`/`308` redirects immediately alongside `4xx`/`5xx` and unexpected `2xx` like `204`)
- `Response Body` `Not Contains` `data-testid="org-switcher"` (or for JSON APIs, `JavaScript Expression`: `'{{responseBody.authenticated}}' !== 'true'`)
- Optional `JavaScript Expression` to surface explicit login redirects in incident root causes:
  ```javascript
  Number('{{responseStatusCode}}') >= 300 || '{{responseHeaders.location}}'.toLowerCase().includes('/login') || '{{responseHeaders.location}}'.toLowerCase().includes('oauth')
  ```
  (Always wrap placeholders in single quotes inside OneUptime JavaScript Expressions: `VMUtil.replaceValueInPlace` in `VMAPI.ts` interpolates values as raw text and leaves unresolved placeholders literal when a header is absent or a login wall returns HTML instead of JSON. Unquoted `{{responseBody.authenticated}} !== true` throws a `SyntaxError` on HTML responses, which makes `MonitorCriteriaEvaluator` return `null` instead of matching Offline. Note that if a `Location` header can contain a literal single quote `'`, prefer OneUptime's built-in `Response Header Value` filter over string-interpolated JS.)

And set your **Online** criteria (match **All** conditions) to the exact complement:

- `Is Online` is `True`
- `Response Status Code` `Equal To` `200`
- `Response Body` `Contains` `data-testid="org-switcher"` (or `JavaScript Expression`: `'{{responseBody.authenticated}}' === 'true'`)

### Custom Code Monitor: Explicit Hop-by-Hop Allowlist with `maxRedirects: 0`

When your protected endpoint requires following one known canonical hop (such as `/dashboard` -> `/dashboard/`) while rejecting every login or cross-origin redirect, use a [OneUptime Custom Code Monitor](https://oneuptime.com/docs/en/monitor/custom-code-monitor).

In OneUptime `18.3.0`, the Custom Code sandbox HTTP bridge (`VMHttpBridge.ts`) enforces `maxRedirects = 0` on every `axios` call for SSRF protection and returns non-`2xx` responses (including `301`/`302`) inside `error.response`. That makes hop-by-hop validation straightforward:

```javascript
// OneUptime 18.3.0 Custom Code Monitor script
const START_URL = "https://app.example.com/canonical/dashboard";
const EXPECTED_ORIGIN = new URL(START_URL).origin;
const AUTH_DENY_RE = /\/(login|signin|sign-in|sso|oauth2?|authorize|saml)(\/|\?|$)/i;
const REDIRECT_STATUSES = new Set([301, 302, 303, 307, 308]);
const MAX_HOPS = 2;

function isAllowedCanonicalHop(status, fromUrl, toUrl) {
  if (status !== 301 && status !== 308) {
    return false;
  }
  if (toUrl.origin !== EXPECTED_ORIGIN || fromUrl.origin !== toUrl.origin) {
    return false;
  }
  if (AUTH_DENY_RE.test(toUrl.pathname)) {
    return false;
  }
  return toUrl.pathname === "/dashboard/" || toUrl.pathname === `${fromUrl.pathname}/`;
}

let currentUrl = new URL(START_URL);
const hops = [];

for (let hop = 0; hop <= MAX_HOPS; hop++) {
  let response;
  try {
    response = await axios.get(currentUrl.toString(), {
      headers: {
        Authorization: "Bearer {{monitorSecrets.SYNTH_API_TOKEN}}",
      },
      responseType: "text",
    });
  } catch (err) {
    if (!err.isAxiosError || !err.response) {
      throw err;
    }
    response = err.response;
  }

  if (REDIRECT_STATUSES.has(response.status)) {
    const location = response.headers["location"];
    if (!location) {
      throw new Error(`HTTP ${response.status} redirect missing Location header at ${currentUrl}`);
    }
    const nextUrl = new URL(location, currentUrl);
    hops.push({ status: response.status, from: currentUrl.toString(), to: nextUrl.toString() });

    if (!isAllowedCanonicalHop(response.status, currentUrl, nextUrl)) {
      throw new Error(
        `Blocked unexpected auth or off-origin redirect: HTTP ${response.status} ${currentUrl} -> ${nextUrl}`,
      );
    }

    currentUrl = nextUrl;
    continue;
  }

  if (response.status !== 200) {
    throw new Error(`Expected HTTP 200 at ${currentUrl}, got ${response.status}`);
  }

  const body = String(response.data || "");
  if (/<input[^>]+type=["']password["']/i.test(body)) {
    throw new Error(`HTTP 200 soft login wall detected at ${currentUrl}`);
  }

  if (!body.includes('data-testid="org-switcher"')) {
    throw new Error(`HTTP 200 response at ${currentUrl} missing authenticated marker`);
  }

  return {
    data: {
      finalUrl: currentUrl.toString(),
      redirectCount: hops.length,
      hops,
    },
  };
}

throw new Error(`Exceeded ${MAX_HOPS} allowed canonical redirects from ${START_URL}`);
```

### Synthetic Monitor (Playwright): Catching Client-Side SPA Redirects with Failure Screenshots

For client-rendered SPAs where the login bounce happens inside JavaScript after an initial `200 OK`, use a [OneUptime Synthetic Monitor](https://oneuptime.com/docs/en/monitor/synthetic-monitor).

Because OneUptime `18.3.0` executes your script inside an isolated Web Worker connected over an RPC broker (`PlaywrightCapabilityBroker.ts` and `WorkerBootstrap.ts`), event listeners (`page.on(...)`), `page.request`, and `request.redirectedFrom()` are intentionally disabled across the isolation boundary. Instead, you combine the sandbox's `axios` global (which accepts `maxRedirects: 0`) for the raw HTTP hop check with `page.goto()`, synchronous `page.url()`, authenticated DOM locators, and failure screenshots:

```javascript
// OneUptime 18.3.0 Synthetic Monitor script
const TARGET_URL = "https://app.example.com/dashboard/";
const EXPECTED_ORIGIN = new URL(TARGET_URL).origin;
const AUTH_DENY_RE = /\/(login|signin|sign-in|sso|oauth2?|authorize|saml)(\/|\?|$)/i;

// Layer 1: Pre-check raw HTTP response with redirects disabled
let precheckResponse;
try {
  precheckResponse = await axios.get(TARGET_URL, {
    maxRedirects: 0,
    headers: {
      Cookie: "session={{monitorSecrets.SYNTH_SESSION_COOKIE}}",
    },
    responseType: "text",
  });
} catch (err) {
  if (!err.isAxiosError || !err.response) {
    throw err;
  }
  precheckResponse = err.response;
}

if ([301, 302, 303, 307, 308].includes(precheckResponse.status)) {
  const location = precheckResponse.headers["location"] || "<missing>";
  throw new Error(`Raw HTTP check hit ${precheckResponse.status} redirect to ${location}`);
}
if (precheckResponse.status !== 200) {
  throw new Error(`Raw HTTP pre-check returned HTTP ${precheckResponse.status}`);
}

// Inject the authenticated session cookie into the browser context
await page.context().addCookies([
  {
    name: "session",
    value: "{{monitorSecrets.SYNTH_SESSION_COOKIE}}",
    url: EXPECTED_ORIGIN,
    httpOnly: true,
    secure: true,
    sameSite: "Lax",
  },
]);

try {
  const navResponse = await page.goto(TARGET_URL, { waitUntil: "domcontentloaded" });
  if (!navResponse || navResponse.status() !== 200) {
    throw new Error(`Unexpected navigation status: ${navResponse ? navResponse.status() : "null"}`);
  }

  // Layer 3: Wait for authenticated SPA content to hydrate and render
  await page.getByTestId("org-switcher").waitFor({ state: "visible", timeout: 10000 });

  const passwordInputs = await page.locator('input[type="password"]').count();
  if (passwordInputs > 0) {
    throw new Error(`Password input rendered on ${page.url()}`);
  }

  // Layer 2: Verify post-hydration URL stayed on the expected origin and route
  const finalUrl = new URL(page.url());
  if (finalUrl.origin !== EXPECTED_ORIGIN || AUTH_DENY_RE.test(finalUrl.pathname)) {
    throw new Error(`Browser drifted to unauthenticated URL: ${finalUrl.toString()}`);
  }

  return {
    data: {
      finalUrl: finalUrl.toString(),
      status: navResponse.status(),
    },
  };
} catch (err) {
  // Capture diagnostic evidence before failing the run
  screenshots["auth-redirect-failure"] = await page.screenshot({
    mask: [page.locator('input[type="password"], [data-sensitive]')],
  });
  throw err;
}
```

If your failure screenshots might capture login prompts, tokens, or account identifiers, pair this check with locator-based masking as shown in [How to Mask Sensitive Fields in Synthetic Monitor Failure Screenshots](https://oneuptime.com/blog/post/2026-12-04-mask-sensitive-fields-synthetic-monitor-failure-screenshots/view).

## Related False-Success Patterns to Audit Next

Login redirects are part of a wider class of HTTP `200 OK` false positives across synthetic monitoring and cluster health checks. Once you harden your auth redirect checks, audit these sibling blind spots too:

- **GraphQL `200 OK` resolver failures:** See [How to Fail Synthetic GraphQL Checks on Resolver Errors Returned with HTTP 200](https://oneuptime.com/blog/post/2026-12-04-fail-synthetic-graphql-checks-resolver-errors-http-200/view).
- **Kubernetes readiness probes passing through cross-host redirects:** See [How to Detect Readiness Probe False Positives Caused by Cross-Host Redirects](https://oneuptime.com/blog/post/2026-11-24-how-to-detect-readiness-probe-false-positives-caused-by-cross-host-redirects/view).

## Quick Hardening Checklist

Before trusting any synthetic check on an authenticated endpoint:

1. Point the monitor directly at the canonical `https://` URL so routine scheme/host redirects do not mask auth hops.
2. Disable automatic redirect following (`follow_redirects: false`, `maxRedirects: 0`, or OneUptime's **Do not follow redirects**) whenever canonical redirects are not required.
3. Explicitly reject `3xx` status codes in your alert criteria (especially in OneUptime Website and API monitors, where default healthy criteria allow `200..399`).
4. When canonical redirects must be followed, enforce an origin and path allowlist on every hop or final URL.
5. Assert at least one **positive authenticated-only signal** (JSON claim, authenticated header, or `data-testid` element) AND one **negative login-wall check** (no password input, no sign-in form).
6. For client-rendered SPAs, validate the authenticated JSON session endpoint directly or run a real browser synthetic monitor that re-checks `page.url()` after hydration completes.
