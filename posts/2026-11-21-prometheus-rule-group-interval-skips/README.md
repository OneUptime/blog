# How to Choose Prometheus Rule Group Intervals Without Skipped Evaluations

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Monitoring, Alerting

Description: Size rule-group intervals from observed runtime and freshness requirements, and diagnose skipped evaluations with per-group Prometheus metrics.

Reducing a rule group's interval from one minute to fifteen seconds does not guarantee fresher results. If the group needs twenty seconds to finish, Prometheus cannot complete that work at the requested cadence. The resulting gaps can make a recording rule less useful even while its configuration advertises a short interval.

Choose the interval from two constraints: how stale the result may be and how long evaluation takes under realistic load. If those constraints conflict, the query or available capacity must change.

## Distinguish the three clocks

The scrape interval controls collection. The rule-group interval controls computation. A range such as `[5m]` controls the history examined by a query. Changing one does not automatically change the others.

For example, a rule evaluated every minute can still calculate a five-minute request rate from metrics scraped every thirty seconds. Running that rule every five seconds often reuses the same recently collected samples while adding query work. The [global configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) documents scrape and evaluation intervals independently.

Use an explicit group interval when its needs differ from the global default:

```yaml
groups:
  - name: service-request-rates
    interval: 1m
    rules:
      - record: service:api_requests:rate5m
        expr: sum by (cluster, service) (rate(api_requests_total[5m]))
```

Here `api_requests_total` is an application counter you already collect. Keeping `cluster` prevents unrelated services in different clusters from being combined.

## Detect actual missed work

If a group is still evaluating when another iteration is due, Prometheus skips the new iteration. It continues skipping scheduled work until the running evaluation completes or times out. It does not build an unlimited queue of catch-up evaluations. The [slow evaluation documentation](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/#failed-rule-evaluations-due-to-slow-evaluation) describes the resulting gaps.

Scrape Prometheus's own `/metrics` endpoint, then inspect:

```promql
increase(prometheus_rule_group_iterations_missed_total[10m]) > 0
```

Preserve `instance` and `rule_group` while investigating. Two Prometheus replicas can have the same group name but different load. Aggregating away instance identity immediately can hide the overloaded replica.

Compare runtime with its budget:

```promql
max_over_time(prometheus_rule_group_last_duration_seconds[15m])
/
prometheus_rule_group_interval_seconds
```

A result of `0.8` means the largest *scraped last-duration observation* in this window consumed eighty percent of the current interval. It is a warning about limited headroom, not a universal failure threshold. Scraping can miss intermediate duration observations, and an interval changed during the window complicates the comparison.

The exact metric names and `rule_group` label are defined in the [versioned group instrumentation](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/group.go). Check your running version's endpoint before building a dashboard. The summary named `prometheus_rule_group_duration_seconds` is not a substitute for the per-group gauge in this calculation.

## Separate slow evaluations from failed expressions

A rising missed-iteration counter identifies scheduling pressure. Also examine:

```promql
increase(prometheus_rule_evaluation_failures_total[10m]) > 0
```

A vector-matching error or invalid runtime result can fail quickly without consuming the full interval. Increasing the interval will not repair that expression. Open the rules page and inspect each rule's error, or retrieve the [rules API](https://prometheus.io/docs/prometheus/latest/querying/api/#rules):

```bash
curl --fail --silent --show-error \
  http://localhost:9090/api/v1/rules
```

Use your normal authenticated endpoint if Prometheus is not local. Inspect the loaded interval as well as the file on disk; an unsuccessful reload can leave the previous configuration active.

## Choose headroom deliberately

Measure during busy periods, deployments, and representative query traffic. A median runtime is insufficient when occasional slow iterations already cross the deadline. For illustration, a group normally taking six seconds within a fifteen-second interval has room under normal conditions, but an eighteen-second peak still misses its cadence.

Lengthening that interval to thirty seconds reduces evaluation frequency and gives the peak more room. It also increases the delay before new conditions are evaluated. For an alert with `for`, firing still occurs only on an evaluation; notification batching adds another independent delay. Review the [alert-state documentation](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) before promising an end-to-end detection time.

If the freshness budget cannot tolerate a longer interval, reduce unnecessary series, narrow selectors, remove repeated expensive calculations, or move independent groups to appropriate capacity. Keep same-cycle producer-consumer chains together. Splitting dependent rules across groups can introduce stale intermediate values even when both groups finish faster.

Do not simply increase query timeouts: allowing a slow evaluation to run longer can extend the period during which scheduled iterations are missed.

## Add a small monitoring rule

A monitoring group can detect the symptom without trying to infer a perfect interval:

```yaml
groups:
  - name: rule-evaluation-health
    interval: 30s
    rules:
      - alert: PrometheusRuleGroupMissedEvaluations
        expr: increase(prometheus_rule_group_iterations_missed_total[10m]) > 0
        labels:
          severity: warning
```

This alert remains eligible while the increase is visible in its ten-minute window. Route it to the monitoring owner and investigate the affected server and group. A separate monitoring instance is preferable when you need coverage for the evaluated server failing completely.

Validate YAML and synthetic counter behavior with `promtool`, then observe the changed group under production-like load. Unit tests can prove that the alert expression recognizes a counter increase; they cannot prove that a proposed interval provides sufficient CPU, storage, or query capacity. Confirm that misses stop, duration headroom improves, and downstream recording samples meet the required freshness.

## References

- [Rule-group intervals and skipped evaluations](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
- [Prometheus group instrumentation source](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/group.go)
- [Loaded rules API](https://prometheus.io/docs/prometheus/latest/querying/api/#rules)
