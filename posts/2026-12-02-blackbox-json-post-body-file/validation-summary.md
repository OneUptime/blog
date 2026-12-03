# Validation Summary: Send a JSON POST Body from a File with Blackbox Exporter

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus Blackbox Exporter (v0.29.1)
- HTTP / RFC 9110 (`Content-Type`, `Accept`, chunked transfer encoding)
- Go `net/http` (`http.NewRequest` / `http.NewRequestWithContext`)
- CEL (Common Expression Language) via `fail_if_body_json_not_matches_cel`
- Node.js (`node:http`, `node:fs`)
- Python 3 (`json.tool`, `urllib.request`)

## Sources Consulted
- https://github.com/prometheus/blackbox_exporter/releases/tag/v0.29.1 - Confirmed Blackbox Exporter v0.29.1 release (published 2026-10-21).
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md#http_probe - Verified `<http_probe>` configuration keys (`method`, `valid_status_codes`, `follow_redirects`, `headers`, `body`, `body_file`, `fail_if_body_json_not_matches_cel`), `<filename>` CWD semantics, and `#http_probe` GitHub anchor.
- https://raw.githubusercontent.com/prometheus/blackbox_exporter/v0.29.1/config/config.go - Verified `HTTPProbe` YAML fields, `body` and `body_file` mutual exclusivity check (`setting body and body_file both are not allowed`), `CELProgram` `body` variable binding, absence of path rebasing (`SetDirectory`) for `body_file`, and that `ReloadConfig` does not open `body_file`.
- https://raw.githubusercontent.com/prometheus/blackbox_exporter/v0.29.1/prober/http.go - Verified `ProbeHTTP` calls `os.Open(httpConfig.BodyFile)` per probe, logs `"Error creating request"` on open failure with `probe_http_status_code` already registered at `0`, passes `*strings.Reader` for `body` vs `*os.File` for `body_file` to `http.NewRequest`, and evaluates `fail_if_body_json_not_matches_cel` against the response JSON.
- https://raw.githubusercontent.com/prometheus/blackbox_exporter/v0.29.1/main.go - Verified `--config.file` and `--config.check` CLI flags.
- https://raw.githubusercontent.com/prometheus/exporter-toolkit/v0.20.0/web/kingpinflag/flag.go - Verified `--web.listen-address` flag registered via `exporter-toolkit` v0.20.0.
- https://raw.githubusercontent.com/prometheus/blackbox_exporter/v0.29.1/prober/handler.go - Verified `probe_success` metric name and `/probe` endpoint response handling.
- https://pkg.go.dev/net/http#NewRequestWithContext - Verified Go's `net/http` only infers `ContentLength` for `*bytes.Buffer`, `*bytes.Reader`, and `*strings.Reader`, causing `*os.File` bodies on HTTP/1.1 to use chunked transfer encoding without `Content-Length`.
- https://www.rfc-editor.org/rfc/rfc9110.html#name-content-type - Verified RFC 9110 `Content-Type` and `Accept` header semantics and valid `#name-content-type` anchor.
- https://nodejs.org/dist/index.json - Confirmed Node.js v24.22.3 LTS release (2026-11-10).
- https://oneuptime.com/blog/post/2026-12-02-blackbox-json-health-cel/view - Verified HTTP 200 status and matching sibling post for Blackbox Exporter CEL JSON response validation.

## Issues Found
No technical issues found.

## Review Notes
- Verified every configuration key, CLI flag, metric name, and runtime behavior claimed in the post directly against Blackbox Exporter v0.29.1 source code and official documentation.
- Executed the bash JSON creation snippet, `app.mjs`, and `check.py` (with chunked HTTP/1.1 requests and a local mock `/probe` harness) in an isolated scratch directory and confirmed `/health`, `/not-ready`, and the 400/415/422 failure cases behave exactly as described.
- Verified all 6 links return HTTP 200 with valid section anchors, and the internal OneUptime blog link already uses the canonical absolute URL format.
- Verified formatting compliance: no em dashes, all 8 fenced code blocks have language tags, valid heading hierarchy, no unclosed fences, no invalid generic tags, and both Mermaid diagrams (`sequenceDiagram` and `flowchart TD`) have valid syntax.
