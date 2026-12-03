# Validation Summary: Restore Blackbox Target Parameters in a ServiceMonitor

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0) and `promtool`
- Prometheus Operator (v0.95.2) `ServiceMonitor` CRD (`monitoring.coreos.com/v1`)
- Prometheus Blackbox Exporter (v0.29.1)
- Kubernetes Services / Endpoints discovery
- Python 3 (`http.server`, `urllib.parse`, `json`) and `curl`

## Sources Consulted
- https://prometheus-operator.dev/docs/api-reference/api/#monitoring.coreos.com/v1.Endpoint - Verified `Endpoint` API anchor and field semantics (`port`, `path`, `interval`, `scrapeTimeout`, `params`, `relabelings`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go - Verified `generateServiceMonitorConfig` job naming (`serviceMonitor/<namespace>/<name>/<index>`), Service port name matching via `ep.Port`, `params` propagation, and `relabelings` translation.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/example/prometheus-operator-crd/monitoring.coreos.com_servicemonitors.yaml - Verified `ServiceMonitor` v1 OpenAPI schema, including `params` requiring string array values (`additionalProperties.type: array`) and `relabelings` (`sourceLabels`, `targetLabel`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/servicemonitor_types.go and https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/types.go - Verified `ServiceMonitorSpec`, `NamespaceSelector`, and `Endpoint` field definitions in v0.95.2.
- https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/target.go - Verified `PopulateDiscoveredLabels` encoding `cfg.Params` into `__param_<name>`, `Target.URL()` overriding `params[ks][0]` from `__param_` labels, and `Target.Labels()` omitting labels prefixed with `__`.
- https://github.com/prometheus/prometheus/blob/v3.16.0/web/api/v1/api.go and https://prometheus.io/docs/prometheus/latest/querying/api/#targets - Verified `/api/v1/targets?state=active` query parameter and response fields (`activeTargets`, `scrapePool`, `scrapeUrl`, `labels`, `health`, `lastError`).
- https://prometheus.io/docs/prometheus/latest/configuration/configuration/#relabel_config - Verified documentation of `__param_<name>` initialization and removal of `__`-prefixed labels after target relabeling.
- https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/prometheus/main.go, https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/main.go, and https://github.com/prometheus/prometheus/blob/v3.16.0/config/config.go - Verified Prometheus and `promtool` CLI flags (`--config.file`, `--storage.tsdb.path`, `--web.listen-address`, `promtool check config`) and scrape config YAML keys.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go, https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go, https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go, and https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go - Verified `params.Get("target")` reading only the first `target` query value, HTTP 400 (`Target parameter is missing`) when empty, `http://` prefix fallback and HTTP 200 root handler explaining self-probe `probe_success=1`, module config schema, and `--config.file`/`--config.check`/`--web.listen-address` flags.
- https://oneuptime.com/blog/post/2026-08-27-servicemonitor-cannot-probe-arbitrary-urls-use-probe-crd/view - Verified the referenced internal blog post URL resolves with HTTP 200.

## Issues Found
- **Formatting (em dash) on line 11**: Replaced the em dash (`—`) in `wrong address—or no address at all` with a spaced hyphen (` - `) in `README.md` to follow formatting guidelines. No technical inaccuracies were found.

## Review Notes
- All pinned release versions (Prometheus Operator 0.95.2, Prometheus 3.16.0, Blackbox Exporter 0.29.1), source links, documentation anchors, and internal OneUptime blog URLs were verified live (HTTP 200).
- Verified `inspect_targets.py` against the Prometheus v3.16.0 `/api/v1/targets?state=active` JSON schema and tested the local `python3 -m http.server` target setup.
- All 12 fenced code blocks have valid language tags and are properly closed, heading hierarchy (`#` -> `##`) is valid, and both Mermaid flowcharts use valid syntax.
