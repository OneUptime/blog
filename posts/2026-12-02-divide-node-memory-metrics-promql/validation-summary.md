# Validation Summary: Divide Node Memory Metrics Without Losing Their Categories

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0, `promtool`)
- PromQL (`label_replace`, vector matching with `on`, `group_left()`, comparison filters, `count by`)
- Prometheus Node Exporter (v1.13.1 `meminfo` collector)
- Linux `/proc/meminfo`

## Sources Consulted
- https://github.com/prometheus/prometheus/releases/tag/v3.16.0 - Verified Prometheus v3.16.0 release existence and downloaded official `promtool` v3.16.0 binary to execute the post's `memory-ratios.test.yml` unit test and control cases.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/docs/querying/operators.md (and https://prometheus.io/docs/prometheus/latest/querying/operators/) - Verified that arithmetic binary operations drop `__name__`, that comparison operators without `bool` filter while retaining values and metric names (and with `bool` emit `0`/`1` and drop `__name__`), and that many-to-one `on(...) group_left(...)` matching requires uniquely identifiable result series.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/promql/engine.go - Verified the exact duplicate result label error string (`multiple matches for labels: grouping labels must ensure unique matches`) on line 3957.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/promql/parser/generated_parser.y - Verified `GROUP_LEFT maybe_grouping_labels` grammar requiring empty `()` before a parenthesized RHS denominator expression.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/docs/querying/functions.md (and https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace) - Verified `label_replace()` signature, capture group expansion (`$1`), destination label overwriting behavior, and `#label_replace` anchor.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/docs/configuration/configuration.md (and https://prometheus.io/docs/prometheus/latest/configuration/configuration/#configuration-file) - Verified that `external_labels` are only added when communicating with external systems (federation, remote storage, Alertmanager), not to locally stored series, and verified `#configuration-file` anchor.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/docs/configuration/unit_testing_rules.md (and https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) - Verified `promtool test rules` CLI usage and YAML schema (`evaluation_interval`, `tests`, `interval`, `input_series`, `promql_expr_test`, `eval_time`, `exp_samples`).
- https://github.com/prometheus/node_exporter/blob/v1.13.1/collector/meminfo_linux.go, https://github.com/prometheus/node_exporter/blob/v1.13.1/collector/meminfo.go, and https://raw.githubusercontent.com/prometheus/node_exporter/v1.13.1/collector/collector.go - Verified `v1.13.1` release, `node` namespace, `memory` subsystem, exact metric names (`node_memory_MemTotal_bytes`, `node_memory_MemFree_bytes`, `node_memory_MemAvailable_bytes`, `node_memory_Cached_bytes`), `prometheus.GaugeValue` metric types, and presence of non-byte `HugePages_*` fields.
- https://docs.kernel.org/filesystems/proc.html#meminfo - Verified `#meminfo` anchor, explicit kernel warning that `/proc/meminfo` fields overlap and may not sum to total memory usage, and `MemAvailable` definition.
- https://oneuptime.com/blog/post/2026-11-15-how-to-preserve-metric-names-in-prometheus-cardinality-alerts/view and https://oneuptime.com/blog/post/2026-07-31-memfree-vs-memavailable/view - Verified both internal blog links return HTTP 200, use absolute `/view` URLs, and match existing posts in `posts/`.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `memory-ratios.test.yml` fixture from the post with official `promtool` v3.16.0 (`promtool test rules memory-ratios.test.yml`); all three assertions passed.
- Independently executed control tests with `promtool` v3.16.0 confirming every behavioral claim in the post: direct division without `label_replace` fails with `multiple matches for labels: grouping labels must ensure unique matches`; omitting `()` on `group_left` before a parenthesized denominator triggers `parse error: unexpected "{" in grouping opts, expected "," or ")"`; `> bool 0` replaces positive denominators with `1`; zero numerators produce `0`; matching `label_replace` overwrites an existing destination label; duplicate positive totals trigger a many-to-many evaluation error; and a mixed positive + zero duplicate is hidden by `> 0` but detected by `count by (cluster, job, instance) (node_memory_MemTotal_bytes{job="node"}) > 1`.
- Verified all 9 body links return HTTP 200 with valid fragment anchors, formatting has no em dashes, all fenced code blocks specify language tags and are properly closed, heading hierarchy is valid, and both Mermaid `flowchart LR` diagrams are syntactically valid.
- No edits to `README.md` were required.
