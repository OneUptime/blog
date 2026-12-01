# How to Cap Alerts and Recorded Series with a Prometheus Rule Group `limit`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Monitoring, Alerting

Description: Bound each rule's output with a group limit and handle the evaluation failures, cleared alerts, and old recording samples that an exceeded limit causes.

A rule intended to return one result per service can suddenly produce thousands after a label or aggregation change. Prometheus supports a rule-group `limit` to bound the output of each recording or alerting rule in that group.

The failure behavior is essential: exceeding the limit rejects that rule's output. It does not keep the first N results or choose the most important alerts. Use it as a last boundary around a reviewed cardinality contract, with monitoring that makes rejection visible.

## Set the limit at group level

Suppose a queue-monitoring group normally covers fewer than eighty services across its selected clusters. The following example permits up to one hundred outputs per rule:

```yaml
groups:
  - name: bounded-service-queues
    interval: 30s
    limit: 100
    rules:
      - record: service:queue_depth:max
        expr: max by (cluster, service) (app_queue_depth)
      - alert: ServiceQueueTooDeep
        expr: max by (cluster, service) (app_queue_depth) > 100
        for: 5m
        labels:
          severity: warning
```

Here `app_queue_depth` is an application gauge, and the maximum assumes that multiple workers observe the same shared service queue. Choose a different aggregation if workers own independent partitions. Both expressions intentionally calculate their own input so the alert does not depend on a potentially failed recording rule.

Although configured on the group, the limit applies separately to each rule. A recording rule returning eighty series and an alert rule returning sixty instances can both succeed with `limit: 100`. A single recording rule returning 101 series fails even if all other rules return nothing. Zero, the default, means unlimited. The [rule-group schema](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/#rule_group) describes this scope.

## Know exactly what an exceeded limit does

For a recording rule, Prometheus discards all newly produced series for that evaluation. For an alerting rule, exceeding the limit also clears the rule's alert state. Pending and already firing instances are not protected by having existed before the breach.

This means a high-cardinality incident can remove business alerts precisely when they are needed. A small limit is not a substitute for grouping notifications or designing a service-level alert. The [documented limit behavior](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/#limiting-alerts-and-series) explicitly describes evaluation failure and the absence of stale-marker writes.

Existing recorded samples are not deleted. Because the failed evaluation writes no stale markers, an instant query may temporarily return a previous sample through normal lookback. A graph that still shows a value is therefore not evidence that the current evaluation succeeded. Inspect its timestamp and the rule's health together.

A downstream rule can also read that old recording and produce a fresh result derived from it. Keep this failure mode in mind when placing limits on an upstream aggregation used by alerts.

## Choose the boundary from expected output

Measure the number of results from the exact recording expression:

```promql
count(max by (cluster, service) (app_queue_depth))
```

Then measure the eligible alert population:

```promql
count(max by (cluster, service) (app_queue_depth) > 100)
```

The two counts answer different questions. Every observed service contributes to the recording output, while only services above the queue threshold contribute to the alert expression. Include planned service growth and failure scenarios in the limit. A normal day with five unhealthy services does not justify a limit of ten when a shared outage could affect eighty.

Do not add `topk(100, ...)` merely to satisfy the limit. That introduces a ranking policy and can make lower-ranked affected services disappear. If ranking is the desired product behavior, document and test it as such.

The limit is also not a general query-memory cap. In the [recording-rule implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/recording.go), output size is checked after the query returns. An expensive query can process substantial input before its result is rejected. Reduce input cardinality and query cost independently.

## Detect rejection and recover deliberately

Scrape Prometheus itself and monitor evaluation failures:

```promql
increase(prometheus_rule_evaluation_failures_total[5m]) > 0
```

This metric covers all evaluation failures, not only limits. Inspect the affected rule through the [rules API](https://prometheus.io/docs/prometheus/latest/querying/api/#rules) or rules page to identify the actual cause:

```bash
curl --fail --silent --show-error \
  http://localhost:9090/api/v1/rules
```

Typical errors report the limit and actual series or alert count. Check whether a rollout introduced an unexpected dimension, whether the aggregation dropped an identity boundary, or whether expected inventory simply grew. Fix the expression or raise a justified limit through configuration review.

Keep the monitoring rule in a separate, appropriately sized group. After recovery, verify both successful recording timestamps and alert state. Cleared pending alerts must establish their hold again; do not assume their previous waiting time survived the rejection. The [alerting implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/alerting.go) shows the state reset on a limit breach.

## Test the boundary, including existing state

Run `promtool check rules` against the exact file, then exercise outputs just below, exactly at, and just above the limit. A disposable server test should first establish active alerts within the limit, then increase cardinality without changing the rule itself. Confirm that the offending rule fails, its alerts clear, and unrelated rules in the same group continue evaluating.

Also inspect old recording samples after the failure. This catches the misleading case where retained values make the dashboard look healthy. Treat a limit breach as a monitoring failure requiring action, and verify the repair before trusting the affected alert coverage again.

## References

- [Rule limits and failure behavior](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
- [Recording-rule limit implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/recording.go)
- [Alert-state clearing implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/alerting.go)
