# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, PromQL, Alerting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/prometheus/latest/querying/operators/
- https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/

## Review and checks

- Native promtool3.16.0 rule syntax passed.
- Runtime tests passed active,zero,absent maintenance markers and same target in different cluster.
- Maintenance interruption fixture passed pending restart: no firing7m, firing8m after maintenance ended3m.

## Corrections

- Clarified the unfiltered unless counterexample must retain on(cluster,target); without matching labels it would not suppress the illustrated series.

## Limitations

- No external maintenance controller or Alertmanager notifications tested.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `172527ce87b046a0feae684b1252c2ddf2112aa557dd09ff8a447417dd02c32a`
