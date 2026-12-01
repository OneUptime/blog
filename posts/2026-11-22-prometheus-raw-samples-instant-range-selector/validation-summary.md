# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, PromQL, Monitoring, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/prometheus/latest/querying/basics/
- https://prometheus.io/docs/prometheus/latest/querying/api/#range-vectors

## Review and checks

- Read complete guide against official references.
- Created isolated TSDB block with three samples at offsets0,61,121 and queried native Prometheus3.16.0 through loopback HTTP: instant181s range returned3 stored timestamps;180s excluded left boundary; query_range step60 returned4 evaluation timestamps with expected repeated value.
- Exact article Python inspector ran successfully against the real raw HTTP response.
- Isolated server shut down cleanly with exit0; process record saved.

## Limitations

- Test used float gauges only; no native histogram decoder, large export performance or missing-scrape retention scenario was tested.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `8893f9e6a5f8090ea93be37be15005097284be95b05de48b99f9601dc3f1c817`
