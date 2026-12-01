# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, PromQL, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/prometheus/latest/configuration/configuration/
- https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go
- https://prometheus.io/docs/prometheus/latest/querying/api/#instant-queries
- https://prometheus.io/docs/prometheus/latest/federation/

## Review and checks

- Prometheus 3.16.0 loopback source query has no cluster; federation adds cluster; external-only cluster selector returns no samples
- Pinned upstream handler confirms selection-before-external-label ordering and existing-label precedence
- Bash fences passed syntax checks; YAML snippets and label-model changes source-reviewed

## Limitations

- No production reload or destination ingestion tested

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `5671ea1c5ad7ca9ad64262e81961c8c91dd41516ce12134f588d9dc94a800e69`
