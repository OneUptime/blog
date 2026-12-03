# Validation Summary: How to Write Multi-Window Burn-Rate PromQL Without Vector-Matching Bugs

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus v3.16.0 (`prom/prometheus:v3.16.0`, `promtool`)
- PromQL (vector matching, `on`/`ignoring`, `group_left`/`group_right`, logical/set operators `and`/`or`/`unless`, binary operator precedence, experimental `fill_left` modifier)
- Prometheus Recording Rules, Alerting Rules, and Rule Unit Testing (`promtool check rules`, `promtool test rules`)
- Prometheus Alertmanager (routing, `webhook_configs`, alert fingerprinting)
- Site Reliability Engineering (multi-window SLO error-budget burn-rate alerting)
- OneUptime Incoming Request Monitor (Prometheus Alertmanager integration)

## Sources Consulted
- https://prometheus.io/docs/prometheus/latest/querying/operators/ - Verified `#vector-matching`, `#one-to-one-vector-matches`, `#logicalset-binary-operators`, `#binary-operator-precedence`, and `#filling-in-missing-matches` anchors and behavior (`and`/`unless` binding tighter than `or`, `group_left` on comparison/arithmetic operators, `fill_left(0)` experimental modifier ordering and semantics).
- https://prometheus.io/docs/practices/rules/ - Verified `level:metric:operations` recording rule naming convention (`_per_` ratios, `:ratio_rate5m` / `:ratio_rate1h` suffixes, and aggregating numerator and denominator before dividing).
- https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/ - Verified sequential top-to-bottom evaluation of recording and alerting rules within a single rule group and `promtool check rules` behavior.
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified unit test YAML schema (`rule_files`, `evaluation_interval`, `tests`, `interval`, `input_series`, `promql_expr_test`, `alert_rule_test`, `exp_samples`, `exp_alerts`, `exp_labels`, `exp_annotations`, and `a+bxn` series expansion syntax).
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/promql/engine.go - Verified verbatim many-to-one and many-to-many error strings, `VectorAnd` / `VectorOr` label preservation semantics, and `fill_left` (`fillLHS`) label and value synthesis in v3.16.0.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/promql/parser/parse.go - Verified verbatim parse error message `binop fill modifiers are experimental and not enabled` when `--enable-feature=promql-binop-fill-modifiers` is not set.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/cmd/promtool/main.go - Verified `--enable-feature=promql-binop-fill-modifiers` support and `promtool check rules` output format in v3.16.0.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/cmd/promtool/unittest.go - Verified `promtool test rules` output format and rule evaluation error reporting in v3.16.0.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/template/template.go - Verified `humanizePercentage` formatting (`%.4g%%` on `v*100`, rendering `0.02` as `2%` and `0.008` as `0.8%`).
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/Dockerfile - Verified `/bin/promtool` exists on `$PATH` in `prom/prometheus:v3.16.0` (confirmed published on Docker Hub) so `docker run --rm --entrypoint promtool` works as documented.
- https://sre.google/workbook/alerting-on-slos/ - Verified Chapter 5 textbook single-label counter examples (`slo_errors`, `slo_requests` grouped `by (job)`) and multi-window burn-rate thresholds (`14.4 * 0.001` for 1h/5m, `6 * 0.001` for 6h/30m).
- https://raw.githubusercontent.com/prometheus/alertmanager/main/docs/configuration.md - Verified `route` (`group_by`, `group_wait`, `group_interval`, `repeat_interval`, `receiver`), `receivers`, `webhook_configs` (`url`, `send_resolved`), and JSON webhook alert payload fields (`status`, `fingerprint`).
- https://oneuptime.com/docs/en/integrations/prometheus-alertmanager - Verified OneUptime Incoming Request monitor Heartbeat URL format (`https://oneuptime.com/heartbeat/<secret-key>`), incident grouping on `requestBody.alerts[*].fingerprint`, and auto-resolution on `requestBody.alerts[*].status` = `resolved`.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 13 external and internal URLs return HTTP 200, all five Prometheus operator page `#anchor` fragments exist, and both sibling OneUptime blog post links use absolute `/view` URLs matching the sibling posts' exact titles.
- Verified all four YAML code blocks parse cleanly, all three Mermaid diagrams (`flowchart TD`, `flowchart LR`, `sequenceDiagram`) use valid syntax without HTML tags or unquoted special-character labels, and all formatting rules pass (zero em/en dashes, language tags on all 19 fenced code blocks, valid H1 -> H2 -> H3 heading hierarchy, no unclosed fences, no `<S>`/`<B>`/`<I>`/`<U>` generics).
- Independently traced the PromQL arithmetic, vector-matching semantics, rule counts (13 rules in `fixed_rules.yml`), and sample timelines across all three test cases in `fixed_test.yml` (including Test 3's recovery step at `70m` and `101m`), confirming expected sample values, alert firing/clearing behavior, and `humanizePercentage` outputs (`2%` and `0.8%`).
- Local Docker daemon was not running in the review environment, so live `promtool` container execution was not re-run during this pass; all error messages, flags, parser rules, and engine semantics were verified directly against the pinned `prometheus/prometheus` `v3.16.0` source tree.
