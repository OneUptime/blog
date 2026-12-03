# Validation Summary: Fix Blackbox Target 401s Caused by Misplaced Credentials

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0) and `promtool`
- Prometheus Blackbox Exporter (v0.29.1)
- `prometheus/common` HTTP client configuration (`v0.72.1`)
- `prometheus/exporter-toolkit` web configuration (`v0.20.0`)
- Python 3 standard library (`http.server`, `urllib.request`, `hmac`)

## Sources Consulted
- https://prometheus.io/docs/prometheus/latest/configuration/configuration/#http_config - Verified `#http_config` anchor, `basic_auth` / `authorization` scrape config fields, and `__param_<name>` target relabeling behavior.
- https://github.com/prometheus/blackbox_exporter/releases/tag/v0.29.1 - Verified Blackbox Exporter `v0.29.1` release exists.
- https://github.com/prometheus/prometheus/releases/tag/v3.16.0 - Verified Prometheus `v3.16.0` release exists.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/go.mod - Verified `v0.29.1` pins `github.com/prometheus/common v0.72.1` and `github.com/prometheus/exporter-toolkit v0.20.0`.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md - Verified `modules.<name>.prober`, `timeout`, `http.valid_status_codes`, `http.follow_redirects`, `http.basic_auth.{username,password_file}`, and `http.authorization.{type,credentials_file}` schema.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go - Verified `HTTPProbe` inlines `config.HTTPClientConfig` and enforces strict YAML decoding (`KnownFields(true)`).
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go - Verified `ProbeHTTP` builds a separate HTTP client via `pconfig.NewClientFromConfig(httpClientConfig, ...)`, constructs a new outgoing `http.Request` without forwarding incoming scrape headers, and sets `probe_http_status_code`.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go - Verified `probe_success` metric behavior and HTTP 200 scrape response on probe failure.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go - Verified `--config.file` and `--config.check` CLI flags.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/README.md#tls-and-basic-authentication - Verified `#tls-and-basic-authentication` anchor and confirmed `--web.config.file` protects `/metrics`, `/probe`, and the web UI.
- https://github.com/prometheus/common/blob/v0.72.1/config/http_config.go - Verified mutual exclusivity of `basic_auth`, `oauth2`, and `authorization`; `Authorization` header formatting (`<type> <credentials>` without `Bearer ` in the file); and `strings.TrimSpace` in `FileSecret.Fetch` (handling trailing newlines in secret files).
- https://github.com/prometheus/exporter-toolkit/blob/v0.20.0/web/kingpinflag/flag.go - Verified `--web.listen-address` and `--web.config.file` flags.
- https://github.com/prometheus/prometheus/blob/v3.16.0/config/config.go - Verified `ScrapeConfig` fields (`job_name`, `metrics_path`, `params`, `basic_auth` via inline `HTTPClientConfig`, `static_configs`, `relabel_configs`).
- https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/target.go - Verified `params` populates `__param_<name>` labels for relabeling into `instance`.
- https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/prometheus/main.go and https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/main.go - Verified `--config.file`, `--storage.tsdb.path`, `--web.listen-address`, and `promtool check config`.

## Issues Found
No technical issues found.

## Review Notes
- All six external links returned HTTP 200 and all fragment anchors (`#http_config`, `#tls-and-basic-authentication`) match the live pages.
- All YAML blocks (`blackbox.yml`, Bearer `authorization` snippet, `prometheus.yml`) parsed cleanly and match the Go struct tags for Blackbox Exporter v0.29.1 and Prometheus v3.16.0.
- Both Python scripts (`target.py` and `check.py`) were syntax-checked and functionally tested locally against loopback HTTP endpoints in a temporary scratch directory (subsequently removed).
- Formatting checks passed: zero em dashes, valid heading hierarchy, all 12 fenced code blocks properly closed with language tags, no generic HTML-like type placeholders, and both Mermaid diagrams (`sequenceDiagram` and `flowchart TD`) use valid syntax.
- `README.md` required no edits.
