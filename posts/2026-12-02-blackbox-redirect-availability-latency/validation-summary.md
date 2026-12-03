# Validation Summary: Separate Redirect Availability from Final-Page Latency in Blackbox

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus Blackbox Exporter 0.29.1 (`http` prober, CLI flags, YAML module configuration, probe timing metrics, `debug=true` output)
- Go `net/http` (`Client.Do` and `CheckRedirect` behavior)
- Python 3 standard library (`http.server`, `urllib.request`, `urllib.parse`, `pathlib`)
- `curl` CLI

## Sources Consulted
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md#http_probe - Verified `http_probe` schema (`follow_redirects`, `valid_status_codes`, `fail_if_header_not_matches`, `fail_if_body_not_matches_regexp`, `timeout`) and confirmed the `#http_probe` anchor exists on the rendered page.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go - Verified YAML unmarshaling rules for `Module`, `HTTPProbe`, `HeaderMatch`, and `Regexp` in v0.29.1.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go - Verified `probe_duration_seconds` measurement around the prober call and `scrapeLogger` behavior for `debug=true` with `--log.prober`.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go - Verified `CheckRedirect` recording `redirects = len(via)` before declining to follow redirects, `requestErrored` skipping body draining on rejected redirects, `probe_http_duration_seconds` phase summation across roundtrips, skipping missing timing events (including zero `end` timestamps for intermediate hops), and `Response timings for roundtrip` debug logs.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go - Verified CLI flags `--config.file`, `--config.check`, `--web.listen-address`, and `--log.prober` (defaulting to `info`).
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/README.md - Verified documentation for `--log.prober` and `Controlling log level for probe logs`.
- https://github.com/prometheus/blackbox_exporter/releases/tag/v0.29.1 - Verified v0.29.1 release and SHA256 checksum for the `darwin-arm64` binary used for local end-to-end verification.
- https://pkg.go.dev/net/http#Client.Do - Verified `#Client.Do` anchor and documentation that a non-nil `Response` with a non-nil error occurs when `CheckRedirect` fails and its `Response.Body` is already closed.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 5 links in the post return HTTP 200 and that both URL fragments (`#http_probe` and `#Client.Do`) resolve to valid targets.
- Validated formatting rules: no em dashes, all 9 fenced code blocks have language tags and are closed, valid heading hierarchy (`#` and `##`), no HTML-like generic tags in code, and both Mermaid diagrams (`flowchart LR` and `sequenceDiagram`) have valid syntax.
- Reproduced the entire local test end-to-end against the official Blackbox Exporter 0.29.1 binary in an isolated scratch directory (subsequently removed): `blackbox.yml` passed `--config.check`, all 11 test cases in `check.py` passed against `app.py`, the `curl ... debug=true` command returned both `roundtrip=0` and `roundtrip=1` timing log records with `--log.prober=debug`, and running with default `--log.prober=info` confirmed `debug=true` omits `DEBUG` roundtrip timing records.
