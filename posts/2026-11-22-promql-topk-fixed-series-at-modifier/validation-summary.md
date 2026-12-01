# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, PromQL, Monitoring, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/prometheus/latest/querying/basics/
- https://prometheus.io/blog/2021/02/18/introducing-the-@-modifier/
- https://prometheus.io/docs/prometheus/latest/querying/operators/#aggregation-operators

## Review and checks

- Read entire guide against current language reference and historical official announcement.
- Exact synthetic @120 gauge example passed native promtool3.16.0 at0m,1m,2m, consistently selecting B values10,50,90.
- Both exact end() counter queries ran through isolated Prometheus3.16.0 HTTP query_range over six counter series. Fixed queries returned5identities; ordinary moving topk returned6 across range. Selected f rates changed1,6,6 and a rates6,0,0 without membership changes.
- Moving end time earlier changed fixed selection from abcdf to abcde as described.
- Isolated Prometheus process stopped cleanly with exit0; process record saved.

## Limitations

- No actual dashboard integration, production query-cost measurement or tied-winner stability guarantee is implied.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `4a25aa6f8f7bcfe010af6ab3123d6dc12e9245bcab39e4d8ec2d60322ca15aa6`
