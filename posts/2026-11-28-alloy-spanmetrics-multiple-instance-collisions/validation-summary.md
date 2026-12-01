# Validation review

Status: validated

Post type: technical tutorial

Technologies: Grafana Alloy, Span Metrics, Prometheus, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.connector.spanmetrics/
- https://github.com/grafana/alloy/blob/v1.22.0/internal/component/otelcol/connector/spanmetrics/spanmetrics.go
- https://opentelemetry.io/docs/specs/otel/metrics/data-model/#single-writer
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/spanmetricsconnector/README.md
- https://prometheus.io/docs/prometheus/latest/querying/functions/#rate

## Review and checks

- Exact Alloy1.22 guide config validates.
- Native loopback fixture fans one synthetic span to two connector instances with opt-in ID. Debug output contains two different collector UUIDs and each cumulative calls value1. Demonstrates separated identity does not deduplicate input. Same-process independent connector fixture, not distributed/backend integration. Collector stopped.
- Initial native runtime check failed at assert Value: 1 after1.3s because both first calls exports were Value: 0 (histogram count1). Shell continued and committed before this assertion issue was handled. Before next post, revised wait to2.3s, reran and then independently parsed log confirming BOTH UUIDs have calls Value: 1. Final runtime.log retained; original file overwritten by rerun, so exact failure preserved here and in failure-observation.txt. No claim first run passed.
- Read complete README,original Todo scope,catalog metadata and author evidence. Catalog/front-matter/README-only checks passed.
- Independently read wrapper suppression/opt-in code and upstream connector counting/UUID guidance. Inspected original-failure note,current fixture,and final runtime log. Executed independent per-UUID calls parsing:both UUIDs export[0,1] across two flushes; saved review-37-calls.json. Original one-flush assertion failed and its original log was overwritten; not treated as passed. Guide does not promise first-flush value and correctly separates series collisions from fanout double counts. Existing config validation reused; same-process connector fixture is not distributed/backend verification.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `05f619356ded5dcbc304a51e4906a1195b69e3a05bfb01f04da54a5bf6d50baa`
