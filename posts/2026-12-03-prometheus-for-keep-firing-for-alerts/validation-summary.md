# Validation Summary: Use `for` and `keep_firing_for` to Prevent Flapping Prometheus Alerts

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (`v3.16.0`, alerting rules, `promtool`, HTTP API `/api/v1/rules` and `/api/v1/alerts`)
- Alertmanager (`v0.35.1`, `resolve_timeout`, `group_wait`, `group_interval`, `repeat_interval`)
- Prometheus Operator (`v0.95.2`, `monitoring.coreos.com/v1` `PrometheusRule` CRD)
- PromQL & YAML rule configuration / unit testing (`promtool test rules`)
- OneUptime (Incoming Request monitor for Prometheus Alertmanager, Alert Episodes & Grouping Rules)

## Sources Consulted
- https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/ and https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/docs/configuration/alerting_rules.md - verified alerting rule syntax, `for` and `keep_firing_for` semantics, templating variables, and synthetic `ALERTS` series behavior.
- https://github.com/prometheus/prometheus/blob/v3.16.0/rules/alerting.go - verified `AlertState` (`unknown`, `inactive`, `pending`, `firing`), `AlertingRule.State()`, `AlertingRule.Eval` (`ts.Sub(a.ActiveAt) >= r.holdDuration`, `a.KeepFiringSince = ts`, `ts.Sub(a.KeepFiringSince) < r.keepFiringFor`), pending reset on single missed evaluation, frozen `Value` and `Annotations` during hold window, `resolvedRetention = 15 * time.Minute`, and `ValidUntil = ts.Add(4 * max(interval, resendDelay))`.
- https://github.com/prometheus/prometheus/blob/v3.16.0/rules/manager.go - verified `SendAlerts` always populates `EndsAt` (`ResolvedAt` when resolved, otherwise `ValidUntil`) and `StartsAt: alert.FiredAt`.
- https://github.com/prometheus/prometheus/blob/v3.16.0/rules/group.go - verified `RestoreForState` uses `ALERTS_FOR_STATE` only for alerts active after restart and does not persist `KeepFiringSince`.
- https://github.com/prometheus/prometheus/blob/v3.16.0/web/api/v1/api.go - verified `/api/v1/rules` (`type: "alerting"`, `name`, `duration`, `keepFiringFor`, `state`) and `/api/v1/alerts` (`labels`, `annotations`, `state`, `activeAt`, `keepFiringSince` with `omitempty`, `value` formatted via `strconv.FormatFloat(..., 'e', -1, 64)`).
- https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/prometheus/main.go - verified CLI flag defaults: `--rules.alert.resend-delay` (`1m`), `--rules.alert.for-outage-tolerance` (`1h`), `--rules.alert.for-grace-period` (`10m`), and `--query.lookback-delta` (`5m`).
- https://github.com/prometheus/prometheus/blob/v3.16.0/Dockerfile, `cmd/promtool/main.go`, `cmd/promtool/unittest.go`, `model/rulefmt/rulefmt.go`, and `CHANGELOG.md` - verified `/bin/promtool` container path, `check rules` and `test rules` stdout format, `keep_firing_for` introduction in Prometheus `v2.42.0` (`#11827`), and `model.ParseDuration("0")` acceptance in `prometheus/common`.
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ and https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/docs/configuration/unit_testing_rules.md - verified `promtool test rules` YAML schema and `stale` vs `_` sample semantics.
- https://github.com/prometheus/alertmanager/blob/v0.35.1/docs/configuration.md - verified `resolve_timeout` (`5m`, ignored when `EndsAt` is provided), `group_wait` (`30s`), `group_interval` (`5m`), and `repeat_interval` (`4h`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/prometheusrule_types.go, `pkg/apis/monitoring/v1/types.go`, `example/prometheus-operator-crd/monitoring.coreos.com_prometheusrules.yaml`, `pkg/operator/rules.go`, and `CHANGELOG.md` - verified `keep_firing_for` snake_case JSON tag, `NonEmptyDuration` (`MinLength=1`, pattern allowing `"0"`), version sanitization thresholds (Prometheus `< 2.42.0`, Thanos `< 0.34.0`), and CRD support added in `v0.66.0` (`#5651`).
- https://oneuptime.com/docs/en/integrations/prometheus-alertmanager and https://oneuptime.com/docs/en/alerts/episodes - verified Incoming Request monitor webhook payload handling (`status`, `fingerprint`, auto-resolve) and Alert Episodes & Grouping Rules.
- https://oneuptime.com/blog/post/2026-11-21-prometheus-rule-group-interval-skips/view and https://oneuptime.com/blog/post/2026-11-15-how-to-stop-flapping-alerts-from-repeatedly-paging-on-call/view - verified both internal OneUptime blog links return HTTP 200 with matching titles and use absolute `/view` URLs.

## Issues Found
No technical issues found.

## Review Notes
- Verified every external and internal link (all 12 body links return HTTP 200 and resolve to the intended documentation, source files, or blog posts; no relative internal links).
- Verified all four YAML blocks parse cleanly, all three JSON blocks parse cleanly, the `jq` filter works on `/api/v1/rules` output containing both recording and alerting rules, and all four `promtool test rules` test cases match the exact tick-by-tick evaluation logic in Prometheus `v3.16.0` `rules/alerting.go`.
- Verified formatting requirements: no em dashes, every fenced code block has a language tag and is properly closed, valid heading hierarchy (`H1` -> `H2` -> `H3`), no `<S>`/`<B>`/`<I>`/`<U>` generics, and valid Mermaid syntax for all three diagrams (`stateDiagram-v2`, `flowchart LR`, `sequenceDiagram`).
- Local Docker daemon was not running in this environment, so `promtool` commands were verified against pinned Prometheus `v3.16.0` source code (`rules/alerting.go`, `model/rulefmt/rulefmt.go`, `cmd/promtool/main.go`, `cmd/promtool/unittest.go`, `Dockerfile`) rather than re-executed inside a container.
