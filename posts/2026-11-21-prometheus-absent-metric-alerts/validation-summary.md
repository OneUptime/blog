# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, PromQL, Alerting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/prometheus/latest/querying/functions/#absent
- https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness

## Review and checks

- Native promtool3.16.0 exact rule check passed.
- Runtime fixture passed instant absence at1m, range present at4m/absent at5m, pending6m/firing7m, continuously exported zero no alert, never-created metric firing2m.

## Limitations

- No live scrape or remote ingestion path tested.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `aca29f3c417ea2005779e4c48567381a259df9908fb96087a61bc5ae3bff5847`
