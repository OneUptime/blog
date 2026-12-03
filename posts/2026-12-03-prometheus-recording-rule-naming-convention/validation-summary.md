# Validation Summary: How to Name Prometheus Recording Rules with `level:metric:operations`

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (`v3.16.0`) and PromQL
- Prometheus recording rules and alerting rules
- `promtool` (`check rules`, `check config`, `test rules`)
- Prometheus Federation (`/federate`)
- Prometheus Alertmanager webhook configuration
- Python 3 (`pyyaml`) rule naming linter
- OneUptime Prometheus Alertmanager integration

## Sources Consulted
- https://prometheus.io/docs/practices/rules/ - Verified `level:metric:operations` grammar, `without (...)` recommendation, `_total` stripping after `rate()`/`irate()`, redundant `sum` omission, associative operation merging, `_per_` and `ratio` conventions, `mean<window>` conventions, `|2` YAML block style, and anti-pattern against averaging ratios.
- https://prometheus.io/docs/concepts/data_model/ - Verified reservation of colons (`:`) for user-defined recording rules, legacy metric name regex `[a-zA-Z_:][a-zA-Z0-9_:]*`, and UTF-8 quoting requirement introduced in Prometheus `v3.0.0`.
- https://prometheus.io/docs/practices/naming/ - Verified base unit, `_total` suffix, and `ratio` / `A_per_B` naming guidance.
- https://prometheus.io/docs/guides/utf8/ - Verified Prometheus `v3.0.0`+ UTF-8 metric name acceptance and `{"<metric name>"}` PromQL selector quoting rules.
- https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/ - Verified sequential evaluation within rule groups, rule file YAML schema, and recording/alerting rule fields.
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified `promtool test rules` YAML schema (`rule_files`, `evaluation_interval`, `input_series`, `promql_expr_test`, `alert_rule_test`, expanding value notation).
- https://prometheus.io/docs/prometheus/latest/federation/ - Verified `/federate` endpoint, `honor_labels: true`, `match[]={__name__=~"job:.*"}` pattern, and `untyped` float sample exposition.
- https://prometheus.io/docs/alerting/latest/configuration/ - Verified Alertmanager `route`, `group_by`, `receivers`, and `webhook_configs` (`url`, `send_resolved`) fields.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/cmd/promtool/main.go - Verified `promtool check rules --lint=all --lint-fatal` options (`all`, `duplicate-rules`, `none`), exit code `3` on lint errors (`lintErrExitCode`), `model.UTF8Validation` default, and `SUCCESS: %d rules found` output.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/Dockerfile - Verified `/bin/promtool` is present on `$PATH` in `prom/prometheus:v3.16.0` for `--entrypoint promtool`.
- https://oneuptime.com/docs/en/integrations/prometheus-alertmanager - Verified OneUptime Incoming Request monitor Heartbeat URL (`https://oneuptime.com/heartbeat/<secret key>`), `commonLabels` templating behavior (including leaving missing references unexpanded), `requestBody.alerts[*].fingerprint` grouping, and `resolved` auto-resolution.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 9 documentation and internal blog links return HTTP 200 and point to the expected destinations with matching page titles.
- Extracted all YAML, PromQL, and Python blocks directly from `README.md` and executed them locally using the official Prometheus `v3.16.0` (`darwin/arm64`) release binaries and Python 3.15.0 with PyYAML 6.0.4:
  - `promtool check rules --lint=all --lint-fatal` passed on `http-recording-rules.yml` (`SUCCESS: 18 rules found`) and `global-federation-rules.yml` (`SUCCESS: 2 rules found`), returned exit code `3` on duplicate rules, accepted a dotted UTF-8 recording rule name, and reproduced the exact unquoted PromQL parse failure (`unexpected character: '.'`).
  - `promtool check config` passed on `global-prometheus.yml`.
  - `promtool test rules` passed (`SUCCESS`) on `http-recording-rules-test.yml` alongside `http-recording-rules.yml`, verifying all sample math, preserved labels, histogram p99 (`0.975`), mean (`0.4`), and firing alert annotations (`6%`, `975ms`).
  - Verified live `/federate?match[]={__name__=~"job:.*"}` response against a local Prometheus `v3.16.0` instance with `external_labels: {cluster: us-east-1}` and confirmed `prometheus_http_requests_total` exposes `code` and `handler` labels and federates with `# TYPE job:prometheus_http_requests:rate5m untyped` and `instance=""`.
  - Ran `lint_recording_rules.py` against `http-recording-rules.yml` (exit 0, 0 violations), `global-federation-rules.yml` (exit 0, 0 violations), a reproduced `bad-names.yml` (passes `promtool`, produces the exact 9 violations and exit 1 in the linter), and additional regex/label edge cases.
- Audited Markdown formatting: no em dashes (`—`), all 19 fenced code blocks have language tags, no unclosed fences, valid H1->H2->H3 heading hierarchy, valid Mermaid syntax across all three `flowchart` diagrams, and no relative internal blog links.
- Live Alertmanager webhook delivery to OneUptime was not tested end-to-end; configuration and payload templating semantics were verified directly against Alertmanager and OneUptime documentation.
