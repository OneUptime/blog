# How to Debug an Alerting Rule That Stays Inactive, Pending, or Never Reaches Firing

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Monitoring, Alerting

Description: Diagnose Prometheus alert state by checking the exact expression result, stable alert labels, evaluation health, pending duration, and notification delivery separately.

An alert that never fires is not always a broken notification integration. Prometheus may have loaded the rule correctly while its expression returns no series, its labels change every evaluation, or the condition clears before the pending duration finishes.

Start with one rule, one Prometheus replica, and one expected alert instance. Record the expression, its `for` duration, and the labels you expect to identify the problem. This gives you a much better debugging target than watching a dashboard line cross a threshold.

## Read the state from the rule evaluator

Query your Prometheus instance directly. Replace the address and alert name, and add your deployment's authentication options:

```bash
curl --fail --silent --show-error \
  http://127.0.0.1:9090/api/v1/rules |
  jq '.data.groups[].rules[] |
      select(.name == "QueueBacklogHigh") |
      {name, query, state, health, lastError, alerts}'
```

If no rule appears, investigate loading and selection first. If `health` reports an error, inspect `lastError` and server logs. Syntax can be valid while evaluation fails because of vector matching, resource limits, or other runtime conditions. The rules API exposes the loaded definitions and active alert instances. [Prometheus HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/).

For a rule without `keep_firing_for`, the normal path looks like this:

```mermaid
flowchart LR
  I[Inactive] -->|Expression returns this label set| P[Pending]
  P -->|Condition persists for the for duration| F[Firing]
  P -->|Label set disappears| I
  F -->|Condition clears| I
```

The pending timer belongs to an alert instance, not to the rule name as a whole. One service can be firing while another instance of the same rule is still pending. [Alerting-rule behavior](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/).

## Evaluate the exact expression at the relevant time

Suppose your application exports a `queue_depth` gauge with a `queue` label. A simple rule is:

```yaml
groups:
  - name: queue-health
    interval: 1m
    rules:
      - alert: QueueBacklogHigh
        expr: queue_depth{queue="email"} > 100
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: 'Queue {{ $labels.queue }} is above capacity'
          description: 'Current depth: {{ $value }}'
```

Run the expression in Prometheus's instant-query view. Inspect both the returned value and the complete labels. Then inspect the raw selector `queue_depth{queue="email"}`. An empty result could mean the metric is absent, the label differs, or the comparison filtered out a healthy sample.

An instant query and a graph are not interchangeable evidence. A graph evaluates at a sequence of timestamps, while the alert evaluator uses its own schedule and may have a configured query offset. Compare at the rule's relevant evaluation time, especially when a dashboard has a coarse step. [Query evaluation basics](https://prometheus.io/docs/prometheus/latest/querying/basics/), [rule-group evaluation](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/).

Do not add `bool` to make an alert expression look more like a Boolean test. `queue_depth > bool 100` can return a zero-valued sample for a healthy queue, and that returned sample can still activate an alert. Ordinary comparison filtering is usually what a threshold alert needs. [Comparison operators](https://prometheus.io/docs/prometheus/latest/querying/operators/).

## Look for labels that reset the pending timer

Keep changing measurements in annotations. This is a problematic fragment:

```yaml
labels:
  current_depth: '{{ $value }}'
```

If the depth changes from 120 to 130, the resulting alert label set changes. Prometheus sees a different alert instance rather than a continuation of the previous one. A continuously changing value can keep producing new pending instances that never mature.

The complete example puts the value in `description` instead. Also inspect labels inherited from the expression: aggregating by an unstable Pod identifier creates a different identity from aggregating by a stable service. Choose the identity that matches the incident responders need to handle; do not remove useful labels without understanding the resulting grouping.

## Reproduce the pending interval with a small fixture

Save the complete rule above as `queue.rules.yml`. Save this beside it as `queue.test.yml`:

```yaml
rule_files:
  - queue.rules.yml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'queue_depth{queue="email"}'
        values: '120 130 140 150'
    alert_rule_test:
      - eval_time: 2m
        alertname: QueueBacklogHigh
        exp_alerts: []
      - eval_time: 3m
        alertname: QueueBacklogHigh
        exp_alerts:
          - exp_labels:
              queue: email
              severity: warning
            exp_annotations:
              summary: 'Queue email is above capacity'
              description: 'Current depth: 150'
```

```bash
promtool check rules queue.rules.yml
promtool test rules queue.test.yml
```

The test asserts no firing alert at two minutes and a firing alert at three minutes. It also proves that changing the numeric value in an annotation preserves identity. Add a below-threshold sample before three minutes to test the reset case. [Rule unit tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/).

## Move to delivery only after firing is established

If Prometheus reports firing but nobody receives a notification, investigate its Alertmanager connection, then Alertmanager routing, grouping, silences, inhibition, and receiver failures. Those are downstream of rule evaluation. Prometheus and Alertmanager deliberately own different parts of the alerting path. [Alerting architecture](https://prometheus.io/docs/alerting/latest/overview/).

## References

- [Alerting rules and state](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Rules API](https://prometheus.io/docs/prometheus/latest/querying/api/)
- [Rule-testing fixtures](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
