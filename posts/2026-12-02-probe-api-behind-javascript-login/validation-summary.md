# Validation Summary: Probe an Authenticated API Behind a JavaScript Login

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus Blackbox Exporter (`v0.29.1`)
- Prometheus HTTP client configuration (`prometheus/common v0.72.1`) and exporter-toolkit CLI flags (`v0.20.0`)
- OAuth 2.0 Bearer Token Usage (RFC 6750)
- Python 3 (`http.server`, `urllib.request`, `hmac`)
- Playwright authentication state (`storageState`)
- Mermaid (`sequenceDiagram`, `flowchart LR`)

## Sources Consulted
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md - Verified `modules`, `prober: http`, `timeout`, `http.method`, `valid_status_codes`, `follow_redirects`, `headers`, `authorization` (`type`, `credentials_file`), `fail_if_header_not_matches` (`header`, `regexp`, `allow_missing`), and `fail_if_body_not_matches_regexp`.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go - Verified HTTP client implementation (cookies via `net/http/cookiejar`, redirect handling via `CheckRedirect`, no JS engine), header/body regex evaluation order, and `probe_http_status_code` emission on rejected redirects and failed assertions.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go - Verified `/probe` endpoint behavior and `probe_success` metric output without labels.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go - Verified strict YAML field decoding (`KnownFields(true)`), `HTTPProbe` struct tags, `HeaderMatch` fields, and `Regexp` compilation.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go - Verified `--config.file` and `--config.check` flags.
- https://github.com/prometheus/exporter-toolkit/blob/v0.20.0/web/kingpinflag/flag.go - Verified `--web.listen-address` flag syntax and support for host:port addresses.
- https://github.com/prometheus/common/blob/v0.72.1/config/http_config.go - Verified `Authorization.CredentialsFile` handling (`FileSecret.Fetch` trims trailing newlines via `strings.TrimSpace` and prepends `<type> ` via `NewAuthorizationCredentialsRoundTripper`).
- https://www.rfc-editor.org/rfc/rfc6750 - Verified Section 2.1 (Authorization Request Header Field syntax only) vs. Section 5.3 (Summary of Recommendations: "Always use TLS (https)").
- https://playwright.dev/docs/auth - Verified documentation on saving and reusing authenticated browser `storageState`.
- https://oneuptime.com/blog/post/2026-12-02-fix-blackbox-target-authentication/view - Verified live URL (HTTP 200) and matching local sibling post covering exporter vs. target authentication separation.
- https://oneuptime.com/blog/post/2025-10-01-synthetic-monitoring-in-oneuptime-simulating-real-user-journeys-with-playwright/view - Verified live URL (HTTP 200) and matching local sibling post covering Playwright synthetic browser journeys in OneUptime.

## Issues Found
- **Incorrect RFC 6750 section anchor for HTTPS requirement**: Line 83 cited `https://www.rfc-editor.org/rfc/rfc6750#section-2.1` to support "Use HTTPS for real Bearer credentials, as required by Bearer token usage". RFC 6750 Section 2.1 only defines the `Authorization: Bearer` header syntax and does not state the TLS/HTTPS requirement. Updated the anchor in `README.md` to `https://www.rfc-editor.org/rfc/rfc6750#section-5.3`, where RFC 6750 Section 5.3 explicitly states "Always use TLS (https): Clients MUST always use TLS (https) or equivalent transport security when making requests with bearer tokens."

## Review Notes
- Extracted and syntax-checked all JSON, YAML, and Python code blocks from `README.md`, and executed `app.py` against all lab routes (`/app`, `/login`, `/api/health`, `/api/degraded`, `/api/html`, `/js-executed`) with and without the Bearer token; all status codes, headers, bodies, and JSON logs matched the article.
- Confirmed all URLs return HTTP 200 and use absolute URLs (no relative `/blog/post/...` links).
- Confirmed formatting rules: no em dashes, valid heading hierarchy, all code fences closed with language tags, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and valid Mermaid `sequenceDiagram` and `flowchart LR` blocks.
- Note that `blackbox_exporter` was not installed locally, so Blackbox Exporter config schema, CLI flags, regex matching, and probe metric behavior were verified directly against the pinned `v0.29.1` Go source code and its pinned dependencies (`prometheus/common v0.72.1`, `exporter-toolkit v0.20.0`).
