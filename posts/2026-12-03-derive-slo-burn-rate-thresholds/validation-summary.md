# Validation Summary: How to Derive SLO Burn-Rate Thresholds from Error-Budget Spend

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- SLO Burn-Rate Alerting (Google SRE Workbook multi-window, multi-burn-rate methodology)
- Python 3 (`slo_threshold_calculator.py` CLI script)
- Prometheus `v3.16.0` (PromQL recording rules, alerting rules, `promtool check rules`, `promtool test rules`)
- OpenSLO `v1` (`AlertCondition` schema)
- Sloth `v0.16.0` (`AlertWindows` catalog and `--slo-period-windows-path`)
- OneUptime SLO Burn Rate Alerts & Prometheus Alertmanager integration

## Sources Consulted
- https://sre.google/workbook/alerting-on-slos/ - Verified burn-rate formulas, multi-window `1/12` short-window ratio, 30-day multi-burn-rate tiers (`14.4x`/1h, `6x`/6h, `3x`/24h, `1x`/3d), Extreme Availability Goals (`90%` SLO 1h spend of ~1.39% making 2%-in-1h unreachable), and `for:` duration drawbacks.
- https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/ - Verified recording rule group YAML syntax (`groups`, `interval`, `record`, `expr`).
- https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/ - Verified alerting rule syntax (`alert`, `expr`, `labels`, `annotations`, `for:` defaulting to `0s`).
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified `promtool test rules` YAML schema (`rule_files`, `evaluation_interval`, `tests`, `input_series`, `alert_rule_test`).
- https://prometheus.io/docs/prometheus/latest/querying/basics/ - Verified left-open/right-closed range vector selection (explaining 4m reset timing at `t=74m` with 1m samples) and integer-only time duration unit syntax (`4032m`, `336m`, no fractional floats like `2.8d`).
- https://github.com/prometheus/prometheus/releases/tag/v3.16.0 - Verified Prometheus `v3.16.0` release existence and ran `promtool` v3.16.0 locally against the post's rule and test files.
- https://github.com/slok/sloth/blob/v0.16.0/internal/alert/windows/google-28d.yaml - Verified default 28d catalog keeps `ticket.slow` at `errorBudgetPercent: 10`, `longWindow: 3d`, `shortWindow: 6h`.
- https://github.com/slok/sloth/blob/v0.16.0/internal/alert/window.go - Verified `getBurnRateFactor` formula yielding `0.9333x` on 28d `ticket.slow` and `Windows.Validate()` requiring all four tiers (`page.quick`, `page.slow`, `ticket.quick`, `ticket.slow`).
- https://raw.githubusercontent.com/slok/sloth/v0.16.0/cmd/sloth/commands/generate.go - Verified `--slo-period-windows-path` flag name and full replacement of embedded windows catalog.
- https://raw.githubusercontent.com/slok/sloth/v0.16.0/pkg/prometheus/alertwindows/v1/v1.go - Verified `sloth.slok.dev/v1` `AlertWindows` schema using `prometheusmodel.Duration`.
- https://openslo.com/schema/v1/alertcondition/ and https://openslo.com/schema/v1/ - Verified `openslo/v1` `AlertCondition` required and optional fields (`metadata.name` RFC-1123 format, `spec.severity`, `spec.condition.kind: burnrate`, `op: gt`, `threshold`, single `lookbackWindow`).
- https://oneuptime.com/docs/en/slo/burn-rate-alerts - Verified OneUptime's built-in burn-rate scaling across 7d, 28d, 30d, and 90d windows and Slow leak clamping (`16.8h`/`84m` on 7d, `2.8d`/`5.6h` on 28d).
- https://oneuptime.com/docs/en/integrations/prometheus-alertmanager - Verified Alertmanager webhook integration details.

## Issues Found
- **Upper-bound table column header precision (`README.md` line 121)**: The column header `100% Outage Time to 2% Spend` did not literally match the `90.000%` SLO row value `Never (1h = 1.39% spend)`, because cumulative 2% error-budget spend during a 100% outage on a 30-day 90% SLO occurs in 86.4 minutes, whereas the 1-hour `14.4x` (2%-in-1h) alert never fires. Updated the column header to `100% Outage Alert Time (2% in 1h)` so every row in the table is strictly accurate.

## Review Notes
- Verified all 13 links in the post return HTTP 200 and that the 3 referenced OneUptime blog post URLs use absolute `/view` URLs matching existing posts.
- Verified formatting: zero em dashes, zero invalid generic tags, valid heading hierarchy, all 21 fenced code blocks have language tags and are properly closed, all 4 Mermaid diagrams use valid syntax, and all 3 YAML blocks parse cleanly.
- Verified all formulas, bounds, detection/reset timing math, and all three reference tables independently in Python.
- Executed `slo_threshold_calculator.py` with Python 3.15.0 across all three documented invocations; output matched the post byte-for-byte.
- Executed `promtool check rules slo_28d_rules.yml` (`SUCCESS: 12 rules found`) and `promtool test rules slo_28d_test.yml` (`SUCCESS`) with Prometheus `v3.16.0`, and also verified the sequence diagram's `t=61m`, `t=66m`, and `t=74m` ratios via `promtool`.
- Executed `sloth v0.16.0` locally to confirm default 28d emits `0.9333333333333333` on `ticket.slow`, custom 28d (`4032m`/`336m`) and 4-tier 7d (`1h`/`5m`, `6h`/`30m`, `14h`/`70m`, `1008m`/`84m`) catalogs generate valid `>= 1x` rules that pass `promtool check rules`, and `--slo-period-windows-path` replaces the embedded catalog.
