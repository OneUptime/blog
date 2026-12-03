# Validation Summary: Compare the Current Hour with Previous Days in PromQL

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0)
- PromQL (range vector selectors, `offset`, `rate()`, `increase()`, `label_replace()`, logical/set and comparison binary operators, aggregation operators)
- Prometheus Recording Rules (`rule_files`, sequential group evaluation)
- `promtool` (`promtool check rules`, `promtool test rules`)

## Sources Consulted
- https://github.com/prometheus/prometheus/releases/tag/v3.16.0 - Verified official Prometheus v3.16.0 release (published 2026-11-05) and downloaded official `promtool` v3.16.0 binary for live rule checking and unit test execution.
- https://prometheus.io/docs/prometheus/latest/querying/basics/ - Verified `#range-vector-selectors` (left-open, right-closed range interval), `#offset-modifier`, and `#float-literals-and-time-durations` (`1d` equals `24h`, ignoring daylight saving time).
- https://prometheus.io/docs/prometheus/latest/querying/functions/ - Verified `#rate` (counter reset handling, extrapolation, take `rate()` before aggregating), `#increase` (syntactic sugar for `rate(v)` multiplied by range seconds), and `#label_replace` syntax and behavior.
- https://prometheus.io/docs/prometheus/latest/querying/operators/ - Verified `#logicalset-binary-operators` (`and`, `or` union semantics and anchor ID), `#comparison-binary-operators` (filtering default vs `bool` modifier), and `#vector-matching` (`on(...)`).
- https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/ - Verified sequential rule evaluation within a rule group with the same evaluation time, `rule_files` configuration, and `promtool check rules`.
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified unit test YAML schema (`rule_files`, `evaluation_interval`, `tests`, `interval`, `input_series`, `_xN` missing-sample expanding notation, `promql_expr_test`, `eval_time`, `exp_samples`).
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/functions.go - Verified `extrapolatedRate` sparse-sample requirements and `evalLabelReplace` matching an empty `src_label` against an empty regex to add a constant label.
- https://github.com/prometheus/prometheus/blob/v3.16.0/rules/group.go - Verified `Group.Eval` sequential evaluation behavior within a rule group.

## Issues Found
- Broken documentation fragment anchor on line 79: `[set operators](https://prometheus.io/docs/prometheus/latest/querying/operators/#logical-set-binary-operators)` used `#logical-set-binary-operators`, whereas the official Prometheus operators documentation heading `Logical/set binary operators` uses anchor ID `#logicalset-binary-operators`. Updated the URL in `README.md` to `https://prometheus.io/docs/prometheus/latest/querying/operators/#logicalset-binary-operators`.

## Review Notes
- Executed the exact `hour-baseline.rules.yml` and `hour-baseline.test.yml` blocks from `README.md` using official Prometheus `v3.16.0` `promtool`: `promtool check rules` succeeded (`5 rules found`) and `promtool test rules` succeeded (`SUCCESS`).
- Ran additional offline `promtool` v3.16.0 unit tests verifying all remaining behavior-table and prose edge cases: `quiet` (`-100%`), `zero` (`baseline_rate1h = 0`, `change_percent` absent), all-missing history (`history_days` absent rather than `0`), multi-cluster separation, and the left-open range boundary `(0h, 1h]`.
- Verified all 12 external and internal links return HTTP 200, all remaining fragment anchors (`#range-vector-selectors`, `#rate`, `#label_replace`) exist on their target pages, and both OneUptime cross-links use absolute `/view` URLs matching existing posts.
- Confirmed formatting rules: no em dashes (`—`), all 5 fenced code blocks have language tags and are properly closed, valid heading hierarchy, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and valid Mermaid `flowchart` diagrams.
