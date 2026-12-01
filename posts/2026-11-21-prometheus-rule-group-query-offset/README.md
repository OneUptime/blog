# How to Use Rule Group `query_offset` When Metrics Arrive Late

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring

Description: Delay the logical evaluation time of a Prometheus rule group so late samples can arrive before its calculations run.

A receiving Prometheus server can evaluate a rule before the newest remotely written samples have arrived. The query succeeds, but its input window is incomplete. Retrying the same query later may produce a different answer because the missing samples are now stored.

A rule-group `query_offset` moves the evaluation timestamp into the past. It gives delayed data time to arrive before calculating that historical point. The tradeoff is intentional delay in recorded results and alert detection.

## Check version support and the actual delay

Prometheus introduced group-level `query_offset` and global `rule_query_offset` in [version 2.53.0](https://github.com/prometheus/prometheus/blob/v2.53.0/CHANGELOG.md). Use a server and matching `promtool` that support the fields. When an Operator or another configuration generator owns the rules, verify that its installed schema and generated rule files support the setting too.

First establish that the problem is arrival delay. Compare a fixed evaluation timestamp queried immediately and again after the suspected delay. Inspect remote-write backlog, receiver errors, scrape timing, and clock synchronization. Do not choose an offset merely because it makes a graph look smoother: a query bug, missing target, or rejected sample needs its own repair.

Estimate the delay distribution during normal and degraded operation. An offset should cover the lateness you intend to tolerate, with room for observed variation. A permanent transport backlog that grows without bound cannot be solved by a fixed offset.

## Configure the affected group

Suppose a receiver usually has the required samples within forty seconds of their timestamps. A one-minute offset is an example starting policy, subject to measurement:

```yaml
groups:
  - name: delayed-service-rates
    interval: 30s
    query_offset: 1m
    rules:
      - record: service:api_requests:rate5m
        expr: sum by (cluster, service) (rate(api_requests_total[5m]))
```

This rule assumes the application counter `api_requests_total` already exists and has the identity labels shown. At a scheduled evaluation time of 12:10:00, the query runs logically at 12:09:00. Its five-minute range ends at 12:09:00, and its recorded result is timestamped at that shifted time.

The group still runs every thirty seconds. The offset changes the time being evaluated, not its cadence. The [recording-rule reference](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) defines the group setting, and the [versioned recording-rule implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/recording.go) passes the shifted timestamp to the query engine.

A global default is also available in the main Prometheus configuration:

```yaml
global:
  evaluation_interval: 30s
  rule_query_offset: 1m
```

Use that only if the default is appropriate for all inheriting groups. A group's explicit `query_offset` overrides it; an explicit `query_offset: 0s` opts that group out. The [global configuration documentation](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) describes the default as zero.

## Keep time shifts consistent

A PromQL selector's `offset` is separate. For example, `api_requests_total offset 1m` shifts that selector relative to the query's evaluation time. Combining it with a one-minute group offset looks another minute back for that selector. Do not add both settings to compensate for the same transport delay. See the [selector offset documentation](https://prometheus.io/docs/prometheus/latest/querying/basics/#offset-modifier).

Keep same-cycle dependent recording rules in one group with the same offset, ordered producer before consumer. A consumer in another group may evaluate at a different logical time or before the producer writes its result. Equal offsets alone do not establish an ordering guarantee.

Also review dashboards that expect current samples. Recorded timestamps intentionally lag wall time. An offset longer than the instant-query lookback can make a recently written recording absent from a current selector. Inspect sample timestamps before interpreting that as a failed rule.

## Verify the timestamp shift directly

For a disposable test server, a clock rule makes the behavior visible without needing an application exporter:

```yaml
groups:
  - name: offset-probe
    interval: 1s
    query_offset: 1m
    rules:
      - record: lab:clock_seconds:value
        expr: vector(time())
      - record: lab:clock_copy_seconds:value
        expr: lab:clock_seconds:value
```

Query `lab:clock_copy_seconds:value` and `timestamp(lab:clock_copy_seconds:value)` after the group evaluates. Their values should agree, and both should be about one minute behind the current wall clock. This also checks that the dependent rule reads the producer at the same shifted evaluation time. Use this short interval only for the disposable probe.

Validate the production rule file separately:

```bash
promtool check rules delayed-service-rates.yml
```

A synthetic rule test can check calculations at known timestamps. Testing real arrival delay requires controlling when samples become available to the receiver, which is different from merely assigning historical timestamps to a fixture.

## Account for what the offset cannot fix

An alert in the delayed group observes conditions later. Its `for` duration and notification delivery add further delay; the offset does not replace either mechanism. Set the offset within the incident detection budget.

Samples arriving after their relevant evaluation can still be missed by that recorded result. Prometheus does not automatically rerun every completed recording-rule window when late samples arrive. Nor does this setting change ingestion acceptance, retention, or out-of-order sample policy. Keep monitoring the transport and rule health, and compare fixed historical windows after rollout to confirm that the intended completeness improvement is real.

## References

- [Rule query offset](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/#rule-query-offset)
- [Global rule query offset](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [Prometheus 2.53.0 introduction](https://github.com/prometheus/prometheus/blob/v2.53.0/CHANGELOG.md)
