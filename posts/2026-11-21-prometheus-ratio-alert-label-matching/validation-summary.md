# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, PromQL, Alerting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/prometheus/latest/querying/operators/
- https://prometheus.io/docs/practices/rules/

## Review and checks

- Native promtool3.16.0 syntax passed.
- Runtime fixtures reproduced aggregate0.06 and per-code0.04/0.02, high-code ratio0.12, low-traffic cluster exclusion and missing-denominator exclusion.

## Limitations

- No live traffic/instrumentation tested; synthetic input data validates formulas and labels.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `f8db59c92c798d4bd569068ebcf87f08b51ba2ddea8b186183e8f16bd9c9b67f`
