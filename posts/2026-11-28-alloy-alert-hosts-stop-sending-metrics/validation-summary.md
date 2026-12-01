# Validation review

Status: validated

Post type: technical tutorial

Technologies: Grafana Alloy, Prometheus, PromQL, Alerting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.scrape/
- https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/
- https://prometheus.io/docs/concepts/jobs_instances/
- https://prometheus.io/docs/prometheus/latest/querying/functions/
- https://prometheus.io/docs/prometheus/latest/querying/operators/
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/

## Review and checks

- Native Alloy 1.22.0 validate passed for extracted complete configuration; no running collector or receiver used.
- Promtool 3.16.0 test rules passed healthy, scrape-failed, all-stopped and partial-fleet cases, checking exact identities and annotations. Partial-fleet test explicitly proves global absent_over_time remains empty.
- Read all three closest existing articles; reviewed identity consistency and independent inventory requirements.
- Read complete README, assigned Todo scope and author evidence; exact requested topic covered.
- Exact Alloy and Promtool rule files match the article; read complete four-case fixture assertions and reused native Alloy1.22.0 validate and Promtool3.16.0 passing evidence.
- Independently checked expected-inventory independence, label matching, scrape failure versus sender absence and alert timing. No backend integration performed.
- Final selected catalog metadata equals evidence metadata; title matches assigned Todo; article title/tags/description and README-only folder match; final SHA256 confirmed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `2db878192755af681293e6ef8b4601c8ae9b7e80e946379bc9de154d2b670c95`
