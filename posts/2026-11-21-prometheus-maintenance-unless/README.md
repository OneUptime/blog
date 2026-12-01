# How to Exclude Maintenance Targets from a Prometheus Alerting Rule with `unless`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Alerting

Description: Exclude explicitly marked maintenance targets with PromQL unless while preserving target identity and testing maintenance state transitions.

A maintenance controller already knows which machines are being drained or upgraded. If that state is available as a metric, an alert can exclude those targets directly. The important part is making the exclusion narrow enough: a maintenance marker for one machine must not suppress every machine in the same scrape job.

This changes whether Prometheus creates an active alert instance. If your requirement is simply to stop notifications while retaining the firing alert, use an Alertmanager silence instead. [Alertmanager silences](https://prometheus.io/docs/alerting/latest/alertmanager/) have notification semantics; a PromQL exclusion changes the rule result itself.

## Define a stable identity

Assume the node scrape configuration attaches `cluster` and `target` labels to every `up` series. Here, `target` is a stable machine identifier, and `instance` remains the actual scrape address:

```text
up{job="node",instance="10.0.0.12:9100",cluster="prod",target="worker-12"} 0
up{job="node",instance="10.0.0.13:9100",cluster="prod",target="worker-13"} 0
```

A separately scraped maintenance exporter publishes the following custom gauge:

```text
# HELP target_maintenance Whether a target is in approved maintenance.
# TYPE target_maintenance gauge
target_maintenance{cluster="prod",target="worker-12"} 1
target_maintenance{cluster="prod",target="worker-13"} 0
```

The exporter must implement this metric; it is not built into Prometheus. Give the controller ownership of the state and an explicit cleanup path when maintenance ends. Its own scrape `job` and `instance` will describe the exporter, so they are unsuitable for matching the node target. Shared identity labels avoid that ambiguity.

Confirm that neither identity label is missing on either side. In a join, missing labels behave like empty label values, which can accidentally group unrelated series. Include an environment or tenant label too if the chosen identity is not globally unique.

## Filter the maintenance set before subtracting it

Save this rule as `node-maintenance.yml`:

```yaml
groups:
  - name: node-maintenance
    interval: 30s
    rules:
      - alert: NodeExporterDown
        expr: |
          (up{job="node"} == 0)
            unless on (cluster, target)
          (target_maintenance == 1)
        for: 5m
        labels:
          severity: warning
```

`unless` keeps left-side elements that have no matching element on the right. It preserves the left-side values and labels, including the scrape address useful for investigation. The `== 1` comparison first removes inactive maintenance markers. These behaviors follow the [PromQL set and comparison operator definitions](https://prometheus.io/docs/prometheus/latest/querying/operators/).

For the samples above, only worker-13 remains. Using `unless on (cluster, target) target_maintenance` without filtering the marker value would also exclude worker-13, because set operators inspect membership, not numeric values. Similarly, `== bool 1` retains zero-valued results and is wrong for this filter.

Do not add `group_left` or `group_right`. Set operators already support matching against all matching elements; grouping modifiers apply to arithmetic and comparisons. Multiple maintenance records can therefore suppress the same target without a cardinality error. That does not make contradictory controller records safe: investigate disagreement, since any matching active marker is enough to exclude the target.

## Understand the transition back to monitoring

While a target is excluded, this expression returns no alert element for it. For the rule shown, entering maintenance clears its pending or firing state on a successful evaluation. After maintenance ends, a still-down target must satisfy the five-minute `for` duration again.

If you add `keep_firing_for`, an already firing alert may remain firing after the expression stops returning it. Review that interaction before expecting a maintenance marker to clear alerts immediately. The [alerting rule documentation](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) explains both timers.

Maintenance state also depends on scraping. A changed marker is visible after a successful scrape and subsequent rule evaluation, not at the instant the maintenance API accepts a request. Start the window early enough to observe the active marker before disrupting the target.

## Bound suppression and expose failures

An exporter that disappears can stop supplying maintenance markers. Once those series become stale, targets become eligible for alerting again. A marker can also remain visible temporarily under query lookback rules; the [staleness documentation](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness) describes this behavior.

A controller stuck exporting `1` is a different failure. Consider exporting an approved end timestamp and using this as the right-hand set instead:

```promql
target_maintenance_end_timestamp_seconds > time()
```

This alternative requires a custom timestamp gauge in Unix seconds and synchronized clocks. When its deadline passes, the comparison removes the marker even if the exporter continues returning the old deadline. Monitor the maintenance exporter's health separately, and retain the ticket, owner, and planned end time in the maintenance system. Avoid creating a new metric series for every free-form ticket comment.

## Validate the boundary cases

Run the exact rule through your server's matching `promtool`:

```bash
promtool check rules node-maintenance.yml
```

Use [rule unit tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) to cover an active marker, a zero marker, no marker, and the same target name in another cluster. Include a transition where maintenance interrupts a pending alert and verify that the timer restarts afterward.

Finally, inspect the two operands and the complete expression in Prometheus before a real maintenance window. Keep a dashboard query for the unfiltered `up` condition so operators can still see the outage during maintenance. Successful exclusion should remove exactly the intended alert instances while the raw monitoring data remains available.

## References

- [PromQL operators](https://prometheus.io/docs/prometheus/latest/querying/operators/)
- [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Alertmanager silences](https://prometheus.io/docs/alerting/latest/alertmanager/)
