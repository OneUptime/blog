# Validation Summary: Subtract Each Cluster Minimum from Its Member Series in PromQL

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0)
- PromQL (vector matching, `on`, `group_left`, `min by`, `min_over_time`, `scalar`)
- `promtool` rule and expression unit testing

## Sources Consulted
- https://prometheus.io/docs/prometheus/latest/querying/operators/#vector-matching - Verified binary operator matching rules, `on(...)`, `group_left(...)`, one-to-one vs many-to-one behavior, and arithmetic label-dropping rules.
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/engine.go - Verified `VectorBinop`, `resultMetric`, and `changesMetricSchema` in Prometheus v3.16.0 confirming subtraction drops metric schema (`__name__`), retains left-hand labels under `CardManyToOne` (`group_left()`), and errors on ungrouped many-to-one matches or duplicate right-hand match keys.
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/parser/generated_parser.y - Verified empty-parenthesis `group_left()` grammar (`maybe_grouping_labels` / `grouping_labels`).
- https://prometheus.io/docs/prometheus/latest/querying/functions/#aggregation_over_time - Verified per-series range aggregation semantics for `min_over_time`.
- https://prometheus.io/docs/prometheus/latest/querying/functions/#scalar - Verified `scalar()` contract (single float vector element to scalar, returning `NaN` for zero or multiple float elements), cross-checked against `funcScalar` in `v3.16.0/promql/functions.go`.
- https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness - Verified lookback delta, staleness marker handling, and empty label matcher semantics (`cluster!=""`).
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified `promtool test rules` YAML test file schema, `stale` value syntax, and `promql_expr_test` structure, cross-checked against `v3.16.0/cmd/promtool/unittest.go` and `v3.16.0/cmd/promtool/main.go`.
- https://oneuptime.com/blog/post/2026-11-21-prometheus-alert-many-to-many-vector-matching/view - Verified live URL (HTTP 200) and matching internal OneUptime blog post covering many-to-many vector matching errors.

## Issues Found
No technical issues found.

## Review Notes
- All PromQL expressions (`- on (cluster) group_left() min by (cluster) (...)`, `min_over_time(...[2m])`, and `scalar(min(...))`) are syntactically valid and accurately explained against Prometheus v3.16.0 behavior.
- The `cluster-minimum.test.yml` unit test parses cleanly as valid YAML, conforms strictly to `cmd/promtool/unittest.go` structs (including omitting optional `rule_files`, using `stale`, and asserting `exp_samples: []`), and all expected sample values and surviving label sets match the query semantics.
- All external documentation links, HTML anchors, pinned `v3.16.0` GitHub source links, and the internal OneUptime blog link resolve properly (HTTP 200).
- Markdown formatting, heading hierarchy, fenced code block language tags, and both Mermaid diagrams are valid with no em dashes or HTML-conflicting generics.
