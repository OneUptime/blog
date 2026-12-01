# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, PromQL, Monitoring, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace
- https://prometheus.io/docs/prometheus/latest/querying/functions/#rate
- https://prometheus.io/docs/prometheus/latest/querying/basics/#range-vector-selectors

## Review and checks

- Read full article and official function/type references.
- All3 complete PromQL examples passed native promtool3.16.0 tests with an actual counter reset, two deployments of one service, same service name in a second cluster, preexisting service destination label and excluded malformed job name.
- Verified independent rates0.75 and1 sum1.75 within prod; cluster-preserving expression keeps staging2 distinct; global service aggregation gives3.75.

## Limitations

- No live exporter or recording rule deployment; float counter fixtures only, without production query-cost measurement.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `23f774a5c34fee739b929f0ce60ac0dd8bfeaf6317af1929aa07afbaae227b9f`
