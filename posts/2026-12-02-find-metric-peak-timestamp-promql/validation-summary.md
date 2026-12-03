# Validation Summary: Find Peak Timestamps with Experimental PromQL

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0)
- PromQL (`ts_of_max_over_time`, `max_over_time`, `timestamp`, `time`)
- `promtool` (unit testing rules and `--enable-feature=promql-experimental-functions`)

## Sources Consulted
- https://prometheus.io/docs/prometheus/latest/querying/functions/#aggregation_over_time - Verified `ts_of_max_over_time` latest-tie semantics, `--enable-feature=promql-experimental-functions` requirement, and native histogram handling (silently omitted for histogram-only ranges, info-level annotation for mixed float/histogram ranges).
- https://prometheus.io/docs/prometheus/latest/querying/functions/#timestamp - Verified `timestamp()` returns sample timestamps in Unix seconds since epoch.
- https://prometheus.io/docs/prometheus/latest/feature_flags/#experimental-promql-functions - Verified `--enable-feature=promql-experimental-functions` flag name and stability caveats.
- https://prometheus.io/docs/prometheus/latest/querying/basics/#range-vector-selectors - Verified left-open, right-closed `(t - range, t]` range-vector boundary semantics.
- https://prometheus.io/docs/prometheus/latest/querying/api/#expression-query-result-formats - Verified HTTP instant vector response structure `[ <unix_time>, "<sample_value>" ]` distinguishing result evaluation time from sample value.
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified `promtool test rules` YAML schema including `start_timestamp` RFC3339 format, `_` missing-sample notation, `promql_expr_test`, `eval_time`, and `exp_samples`.
- https://prometheus.io/docs/prometheus/latest/command-line/promtool/ - Verified `--enable-feature` global flag and separation from `--experimental`.
- https://github.com/prometheus/prometheus/releases/tag/v3.16.0 - Verified official Prometheus 3.16.0 release and executed official `promtool` 3.16.0 binary against the post's test suite.
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/functions.go#L1722-L1762 - Verified `funcTsOfMaxOverTime` and `compareOverTime` implementation (`cur >= maxVal || math.IsNaN(maxVal)`, seconds conversion `float64(tsOfMax) / 1000`, histogram info annotation, and all-`NaN` behavior returning the last `NaN` sample's timestamp).
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/parser/functions.go - Verified `ts_of_max_over_time` is registered with `Experimental: true`.
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/parser/generated_parser.y - Verified exact error message `function "ts_of_max_over_time" is not enabled` when the feature flag is omitted.
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/engine.go - Verified `__name__` metric-name removal for `max_over_time` and `ts_of_max_over_time` and evaluation-timestamp assignment on computed range-function results.
- https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/main.go - Verified `--enable-feature` global option wiring into `RulesUnitTestResult` separately from `--experimental`.
- https://oneuptime.com/blog/post/2026-11-22-promql-maximum-winning-series-labels/view - Verified live HTTP 200 status and content alignment with the cross-referenced OneUptime post.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `peak-time.test.yml` fixture from the post with the official Prometheus `3.16.0` `promtool` binary: running without `--enable-feature=promql-experimental-functions` failed with the exact documented error `function "ts_of_max_over_time" is not enabled`, and running with `promtool --enable-feature=promql-experimental-functions test rules peak-time.test.yml` passed all five expression assertions.
- Independently verified all UTC-to-Unix-epoch timestamps (`2026-12-02T12:00:00Z` = `1796212800` through `12:05:00Z` = `1796213100`), elapsed-time arithmetic (`120`s for worker `a`, `180`s for worker `b`), all-`NaN` range behavior returning the last `NaN` sample's timestamp, and histogram-only empty output with `promtool` `3.16.0`.
- Verified all 12 links (11 unique URLs) return HTTP 200 and every Prometheus documentation anchor resolves to the referenced section.
- Verified formatting compliance: no em dashes, all 9 fenced code blocks have language tags and matching closing fences, valid heading hierarchy (single H1, five H2s, no skipped levels), valid YAML and Mermaid flowchart syntax, and no HTML-conflicting generic type tags.
