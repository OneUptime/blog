# Validation Summary: Count Replica Groups Where Every Member Matches in PromQL

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0)
- PromQL (comparison `bool` modifier, `min`/`sum`/`group`/`count` aggregations, `and`/`unless` set operators with `on(...)` vector matching, lookback and staleness)
- `promtool test rules` YAML unit-testing format

## Sources Consulted
- https://github.com/prometheus/prometheus/releases/tag/v3.16.0 - Verified Prometheus v3.16.0 release (published 2026-11-05) and downloaded the official v3.16.0 `promtool` binary to run the post's test suite and edge-case controls.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/docs/querying/operators.md - Verified PromQL `== bool` comparison behavior (returns `0`/`1` and drops metric name vs plain `==` filtering), `min`/`sum`/`group`/`count` aggregation semantics, `and`/`unless` logical/set operator semantics with `on(...)` label matching, and operator precedence.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/docs/configuration/unit_testing_rules.md - Verified `promtool test rules` CLI usage and YAML schema (`evaluation_interval`, `tests`, `interval`, `input_series`, `promql_expr_test`, `eval_time`, `exp_samples`).
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/docs/querying/basics.md - Verified instant query lookback delta (default 5m) and staleness behavior.
- https://prometheus.io/docs/prometheus/latest/querying/operators/ - Verified HTTP 200 status and `#logicalset-binary-operators` anchor.
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified HTTP 200 status.
- https://prometheus.io/docs/prometheus/latest/querying/basics/ - Verified HTTP 200 status and `#staleness` anchor.
- https://github.com/nawazdhandala - Verified HTTP 200 status for author link.

## Issues Found
No technical issues found.

## Review Notes
- Extracted the verbatim `replica-groups.test.yml` fixture from `README.md` and executed `promtool test rules` using Prometheus 3.16.0's `promtool`; all three published `promql_expr_test` assertions passed (`SUCCESS`).
- Executed additional `promtool` 3.16.0 control tests confirming every edge-case claim in the post: wrong identities with equal member counts, wholly absent groups, groups missing from inventory, extra members participating in the value check without enforcing exact set equality, conflicting vs agreeing duplicate member series (including the `count by (cluster, replica_group, instance) (...) > 1` audit query), and lookback vs staleness behavior.
- Verified formatting compliance: no em dashes, all 8 fenced code blocks have language tags and are properly closed, valid heading hierarchy (`#` followed by `##`), valid Mermaid `flowchart LR` syntax, no `<S>`/`<B>`/`<I>`/`<U>` generics, and all links resolve with HTTP 200 and valid anchors.
