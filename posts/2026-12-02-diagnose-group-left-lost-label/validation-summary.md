# Validation Summary: Fix group_left Joins After Aggregation Drops a Matching Label

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0)
- PromQL (aggregation operators, vector matching, `on (...)`, `group_left (...)`)
- `promtool` (`promtool test rules` YAML unit-testing format)

## Sources Consulted
- https://prometheus.io/docs/prometheus/latest/querying/operators/#aggregation-operators - Verified that `by` drops omitted labels even when their values are identical across inputs, and confirmed the `#aggregation-operators` anchor exists.
- https://prometheus.io/docs/prometheus/latest/querying/operators/#many-to-one-and-one-to-many-vector-matches - Verified `on (...)` matching key semantics, `group_left (...)` label-copying semantics, and confirmed the `#many-to-one-and-one-to-many-vector-matches` anchor exists.
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified the `promtool test rules` CLI invocation and YAML schema (`evaluation_interval`, `tests`, `interval`, `input_series`, `promql_expr_test`, `expr`, `eval_time`, `exp_samples`, `labels`, `value`).
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/engine.go - Verified Prometheus v3.16.0 `VectorBinop`, `rangeEval` signature computation (`BytesWithLabels`), and `resultMetric`: unmatched left entries are omitted when no fill modifier is present, whereas duplicate right-side signatures fail evaluation with `many-to-many matching not allowed: matching labels must be unique on one side`.
- https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/main.go and https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/unittest.go - Verified `promtool --version`, `promtool test rules`, optional `rule_files`, and strict YAML unmarshaling for `promql_expr_test`.
- https://github.com/prometheus/prometheus/releases/tag/v3.16.0 - Verified Prometheus v3.16.0 release (published 2026-11-05) and executed the official `promtool` v3.16.0 binary directly against the post's `join-labels.test.yml` fixture and negative duplicate-key control case.
- https://oneuptime.com/blog/post/2026-11-21-prometheus-alert-many-to-many-vector-matching/view - Verified the referenced internal OneUptime blog link resolves (HTTP 200) and covers diagnosing conflicting many-to-many vector matching keys.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `join-labels.test.yml` fixture from the post using the official Prometheus v3.16.0 `promtool` binary (`promtool --version` and `promtool test rules join-labels.test.yml`); all four `promql_expr_test` assertions passed without modification.
- Also verified the collapsed right-operand negative case (`sum by (cluster, namespace, owner) (pod_owner_info)` joined against the corrected left operand) with `promtool` v3.16.0; it failed with `found duplicate series for the match group {cluster="prod", namespace="shop"} on the right hand-side of the operation: ...;many-to-many matching not allowed: matching labels must be unique on one side`, matching the post's explanation.
- Verified intermediate series counts and label sets in the markdown table (4 raw series, 2 broken-sum series with `orders=18`, 3 corrected-sum series, 2 metadata series) match the YAML fixture exactly.
- Verified all 6 links return HTTP 200 (with valid documentation anchors and absolute `/view` URL for the internal blog link), both Mermaid `flowchart LR` diagrams are syntactically valid, all 8 fenced code blocks have language tags and are properly closed, heading hierarchy is valid (`#` -> `##`), and there are no em dashes or invalid generics.
