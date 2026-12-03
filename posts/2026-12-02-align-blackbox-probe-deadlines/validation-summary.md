# Validation Summary: Align Blackbox Probe Deadlines with Prometheus Scrape Timeouts

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0, `promtool`, `/api/v1/query` HTTP API, `scrape_configs` and relabeling)
- Prometheus Blackbox Exporter (v0.29.1, HTTP prober, `--timeout-offset`, `--log.prober`, `--config.check`)
- Python 3 (`http.server.ThreadingHTTPServer`, `pathlib`, `re`, `json.tool`)
- `curl`
- Mermaid (`flowchart LR`, `sequenceDiagram`)

## Sources Consulted
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go - Verified `getTimeout` formula (`min(H - O, M)` for positive `H > O` and `M > 0`), default `120`s fallback for absent/zero `X-Prometheus-Scrape-Timeout-Seconds`, HTTP 500 on malformed header, fallback to `module.Timeout` when `H - O < 0`, `probe_timeout_seconds` / `probe_success` gauges, `context.WithTimeout(r.Context(), ...)`, and `scrapeLogger` / `debug=true` behavior.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go - Verified `--timeout-offset` default (`0.5`), `--config.file`, `--config.check`, `--log.prober` default (`info`), and `--web.listen-address` via `exporter-toolkit`.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go - Verified `probe_http_status_code` registration (remains `0` when request times out before response headers) and `"Error for HTTP request"` logging with `context deadline exceeded`.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go - Verified `Module` schema (`prober`, optional `timeout`) and `DefaultHTTPProbe` defaults.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/README.md#controlling-log-level-for-probe-logs - Verified anchor `#controlling-log-level-for-probe-logs` and separation between `--log.prober` level and `debug=true`.
- https://github.com/prometheus/blackbox_exporter/releases/tag/v0.29.1 - Verified v0.29.1 release and `sha256sums.txt` asset availability.
- https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go - Verified `X-Prometheus-Scrape-Timeout-Seconds` header set automatically from configured `s.timeout.Seconds()` on requests to the exporter.
- https://github.com/prometheus/prometheus/blob/v3.16.0/config/config.go - Verified `scrape_timeout <= scrape_interval` validation (`c.ScrapeTimeout > c.ScrapeInterval` returns an error; equal values are permitted).
- https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/prometheus/main.go - Verified `--config.file`, `--storage.tsdb.path`, and `--web.listen-address` flags.
- https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/main.go - Verified `promtool check config` subcommand.
- https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config - Verified `#scrape_config` anchor and `scrape_timeout` documentation.

## Issues Found
No technical issues found.

## Review Notes
- Executed the full lab verbatim in an isolated temporary directory using checksum-verified binaries of Blackbox Exporter `v0.29.1` and Prometheus `v3.16.0` against loopback targets only (`127.0.0.1:18080`, `127.0.0.1:19115`, `127.0.0.1:19090`).
- `blackbox_exporter --config.file=blackbox.yml --config.check` succeeded cleanly.
- All three `curl` commands and `python3 verify.py` passed with exact expected values (`slow-direct.txt`: `8, 1, 200`; `slow-header.txt`: `1.5, 0, 0` + `context deadline exceeded`; `short-module.txt`: `1, 0, 0` + `context deadline exceeded`).
- Edge cases described in prose were also verified empirically: uncapped module with absent or `0` header reported `probe_timeout_seconds=119.5`, malformed header `bad` returned HTTP `500`, and undersized header `0.2` (`H - O < 0`) fell back to module timeout `8`.
- `promtool check config prometheus.yml` succeeded, `scrape_timeout: 11s` with `scrape_interval: 10s` failed validation as stated, and `scrape_timeout: 10s` passed.
- Live Prometheus `3.16.0` scrapes after 20 seconds returned `up="1"` for both targets, `probe_success="1"` for `/fast`, `probe_success="0"` for `/slow`, and `probe_timeout_seconds="1.5"` for both.
- All 7 URLs in `README.md` returned HTTP 200 with verified anchors; no em dashes, no relative `/blog/` links, valid heading hierarchy, all 13 fenced code blocks have language tags, and both Mermaid diagrams have valid syntax.
