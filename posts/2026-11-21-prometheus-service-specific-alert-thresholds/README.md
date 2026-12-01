# How to Set Different Prometheus Alert Thresholds per Service Without Duplicating Rules

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Alerting

Description: Compare service metrics with threshold gauges using explicit PromQL matching, while detecting missing or conflicting threshold configuration.

A checkout worker and a search indexer can tolerate very different queue depths. Copying the same alert into two rules works initially, but every change to its duration, labels, or runbook then needs to be repeated. A threshold metric lets the comparison stay in one rule while the policy varies by service.

The useful boundary is simple: the application exports the observation, and a configuration exporter exposes the approved limit. Both sides need a shared service identity. The examples below use ordinary float gauges and assume that `cluster`, `namespace`, and `service` identify a queue-owning service uniquely.

## Expose thresholds as values

Suppose a small configuration exporter exposes these samples:

```text
# HELP service_queue_depth_limit Maximum tolerated queue depth.
# TYPE service_queue_depth_limit gauge
service_queue_depth_limit{cluster="prod",namespace="shop",service="checkout"} 100
service_queue_depth_limit{cluster="prod",namespace="shop",service="search"} 500
```

This is an example metric you must implement or generate; Prometheus does not provide it automatically. Manage the values alongside service configuration, require review for changes, and give the exporter an ordinary scrape job. Keep the number in the sample value rather than a `threshold="100"` label. PromQL does not turn arbitrary label strings into numbers.

Use one quantity and unit on both sides. A queue depth of 120 can be compared with a limit of 100 items. A latency measured in seconds cannot be compared directly with a limit configured in milliseconds. The [metric naming guidance](https://prometheus.io/docs/practices/naming/) explains why consistent units and bounded labels matter.

## Define the comparison once

For this example, each worker reports the depth of the same shared service queue. Therefore, `max` removes duplicate observations without multiplying the queue depth by the worker count. If your workers own separate queue partitions, choose the aggregation that represents the operational limit instead.

Save this as `service-queues.yml`:

```yaml
groups:
  - name: service-queues
    interval: 30s
    rules:
      - record: service:queue_depth:max
        expr: max by (cluster, namespace, service) (app_queue_depth)
      - alert: ServiceQueueTooDeep
        expr: |
          service:queue_depth:max
            > on (cluster, namespace, service)
          service_queue_depth_limit
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: 'Queue too deep for {{ $labels.service }}'
```

The threshold exporter will normally acquire `job` and `instance` labels when scraped. Explicit `on` matching excludes those transport details from the join. Each matching service must have exactly one threshold series. The [operator documentation](https://prometheus.io/docs/prometheus/latest/querying/operators/) describes comparison filtering and vector matching.

With both queues at 120, checkout passes the comparison and search does not. The result contains the observed depth, so `$value` would be 120 rather than the configured threshold. Keep changing measurements out of alert labels; put them in annotations if needed.

Do not add `bool` to this alert comparison. A false comparison would then produce a zero-valued vector element, and an alert activates from the presence of an element, not from its numeric truthiness. The five-minute hold applies independently to each resulting label set, as described in the [alerting rule documentation](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/).

## Make configuration gaps visible

A missing threshold produces no matching comparison result. It does not mean the queue is safe. Add a separate configuration alert using this expression:

```promql
service:queue_depth:max
  unless on (cluster, namespace, service)
service_queue_depth_limit
```

Give that alert an owner who can repair service onboarding. This catches thresholds missing for currently observed queues; it cannot discover services absent from both sides. Use an independent service inventory if that is part of your requirement.

Also inspect threshold uniqueness:

```promql
count by (cluster, namespace, service) (service_queue_depth_limit) > 1
```

Two exporter replicas can create two threshold series with different `instance` values. Do not automatically fix that with `max`: conflicting values could silently choose the more permissive policy. Prefer one authoritative series per service, or define and validate a deliberate deduplication policy before the comparison.

Monitor the configuration exporter's `up` metric separately. Exporting configuration is a monitoring dependency, and an old value retained briefly by query lookback is not proof that the configuration service is healthy. Prometheus recommends monitoring collection failures and initializing known series in its [instrumentation guidance](https://prometheus.io/docs/practices/instrumentation/).

## Test policy changes as data changes

Run the syntax check with the `promtool` version that matches your server:

```bash
promtool check rules service-queues.yml
```

Then use [rule unit tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) with two services that have the same observed depth and different limits. Assert that checkout fires after five minutes and search stays inactive. Include a service with no threshold and check the configuration-gap expression. These fixtures test the policy boundary more effectively than adding a third copy of the rule.

Before deployment, query both sides separately in the production expression browser and inspect their labels. Roll out the exporter first, confirm complete and unique thresholds, and then enable the shared alert. When a service changes ownership or is retired, update its threshold and inventory together. The shared rule can remain unchanged while the reviewed policy evolves.

## References

- [PromQL vector matching and comparisons](https://prometheus.io/docs/prometheus/latest/querying/operators/)
- [Alerting rule state and annotations](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Prometheus rule unit tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
