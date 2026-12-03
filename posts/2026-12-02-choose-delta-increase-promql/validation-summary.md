# Validation Summary: Choose delta or increase for Decreasing Prometheus Metrics

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0)
- PromQL (`delta()`, `increase()`, `resets()`, range vector selectors)
- `promtool` (`promtool test rules` unit testing format)

## Sources Consulted
- https://prometheus.io/docs/concepts/metric_types/ - Verified official definitions of Prometheus counter (cumulative, monotonically increasing between resets) and gauge (numerical value that can go up and down) metric types.
- https://prometheus.io/docs/prometheus/latest/querying/functions/ - Verified `delta()`, `increase()`, and `resets()` documentation, gauge vs. counter usage guidance, reset handling, and range extrapolation behavior.
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/functions.go - Verified exact v3.16.0 `extrapolatedRate`, `funcDelta`, `funcIncrease`, and `funcResets` implementations, including float counter reset adjustment (`currPoint.F < prevPoint.F`), boundary extrapolation (`1.1 * averageDurationBetweenSamples` threshold, `averageDurationBetweenSamples / 2` cap, counter zero-point cap `durationToZero`), single-sample empty return without start timestamps, and single-sample counter increase path when start timestamps (`ST`) fall inside `(rangeStart, firstT)`.
- https://prometheus.io/docs/prometheus/latest/querying/basics/#range-vector-selectors - Verified `#range-vector-selectors` anchor and left-open, right-closed range selection `(t - range, t]` plus extended range selector modifiers (`anchored`, `smoothed`).
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified `promtool test rules` YAML schema (`evaluation_interval`, `tests`, `interval`, `input_series`, `promql_expr_test`, `eval_time`, `exp_samples`).
- https://github.com/prometheus/prometheus/blob/v3.16.0/docs/feature_flags.md#start-timestamp-st-usage-in-promql-functions - Verified `#start-timestamp-st-usage-in-promql-functions` anchor and `--enable-feature=use-start-timestamps` behavior for PromQL functions including `increase()`.
- https://oneuptime.com/blog/post/2026-11-15-how-to-explain-fractional-prometheus-request-counts-with-sparse-traffic/view - Verified live HTTP 200 status, canonical absolute URL format, and alignment with the linked post's topic.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `delta-increase.test.yml` fixture from the post against the official Prometheus v3.16.0 `promtool` binary (`promtool test rules delta-increase.test.yml`); all seven PromQL assertions (`delta`, `increase`, swapped-semantics checks, `resets`, and single-sample empty outputs) passed with `SUCCESS`.
- Confirmed every mathematical claim in the walkthrough against Prometheus v3.16.0 `promql/functions.go`: selected samples `(1m: 100, 2m: 5, 3m: 15)` in `(0m, 3m]` exclude the `0m: 9999` boundary sample, yielding observed changes of `-85` (`delta`) and `15` (`increase`, after `+100` reset adjustment) and an extrapolation factor of `(120 + 60 + 0) / 120 = 1.5`, producing `-127.5` and `22.5`.
- Verified all 8 links (including section anchors and the internal OneUptime blog link) return HTTP 200 and point to valid targets.
- Verified formatting compliance: no em dashes, all 6 fenced code blocks have language tags (`promql`, `mermaid`, `yaml`, `bash`) and are properly closed, valid heading hierarchy (single H1 with H2 subsections), valid Mermaid flowchart syntax, and no generic angle-bracket tag issues.
