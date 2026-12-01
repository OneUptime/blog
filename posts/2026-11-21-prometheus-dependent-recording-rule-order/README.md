# How to Order Dependent Recording Rules for Same-Cycle Evaluation

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring

Description: Put recording-rule producers before consumers in one group and test changing inputs to detect accidental one-cycle lag.

A dashboard can show a fresh timestamp while its value still reflects the previous evaluation. This happens when a recording rule reads another recording rule before that producer has written its current result. Every expression can be syntactically correct, so a configuration check alone will not expose the lag.

When a consumer needs the producer's result from the same evaluation cycle, place both in one rule group and list the producer first. Treat that order as part of the calculation's contract.

## Build a small dependency chain

Suppose several workers report the depth of their service's shared queue. Here, taking the maximum removes duplicate observations of the same queue. Summing those service-level depths then gives the fleet total. If workers instead own independent partitions, the first aggregation would need a different definition.

Save this as `queue-chain.yml`:

```yaml
groups:
  - name: queue-chain
    interval: 1m
    rules:
      - record: service:queue_depth:max
        expr: max by (cluster, service) (app_queue_depth)
      - record: cluster:queue_depth:sum
        expr: sum by (cluster) (service:queue_depth:max)
      - alert: ClusterQueueBacklogHigh
        expr: cluster:queue_depth:sum > 100
        for: 5m
        labels:
          severity: warning
```

The first rule produces the service totals, the second reads them, and the alert reads the second result. The [recording-rule documentation](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) specifies sequential evaluation with a shared evaluation time inside a group. This is the default execution model used here.

If the checkout queue changes from 10 to 100 while search stays at 20, the cluster result should change from 30 to 120 in that cycle. Moving the cluster rule above the service rule can instead read the previous service samples. On a fresh database, the first consumer evaluation may have no result at all.

The storage boundary matters too. In the [Prometheus 3.16.0 group implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/group.go), each rule's result is appended and committed before the default loop advances. This explains why a successful earlier recording rule is available to a later query in the same group.

## Do not infer dependencies from file order

Two groups in the same YAML file are still separate groups. Naming them `01-producers` and `02-consumers`, or placing producer files first in `rule_files`, does not create a production scheduling dependency. Equal intervals also do not create a barrier between the groups.

Independent groups execute concurrently. A consumer in another group may see the most recent available producer sample, which could come from an earlier cycle. That may be acceptable for a slow dashboard, but document the permitted age rather than describing it as same-cycle evaluation.

For a strict chain, keep related rules together and use one interval. If the group becomes too expensive, consider computing the consumer directly from raw data or simplifying the chain. Splitting a dependency solely to distribute load changes its freshness guarantees.

The optional `concurrent-rule-eval` feature allows independent rules within a group to run concurrently. It detects dependencies rather than turning every rule into an independent task. Review the [feature documentation](https://prometheus.io/docs/prometheus/latest/feature_flags/#concurrent-evaluation-of-independent-rules) and test your deployed version if you enable it; the example needs no experimental flag.

## Test a changing value at the exact cycle

A constant input can hide an ordering bug indefinitely. Save this fixture beside the rule as `queue-chain-test.yml`:

```yaml
rule_files:
  - queue-chain.yml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'app_queue_depth{cluster="prod",service="checkout"}'
        values: '10 100 100'
      - series: 'app_queue_depth{cluster="prod",service="search"}'
        values: '20 20 20'
    promql_expr_test:
      - expr: cluster:queue_depth:sum
        eval_time: 1m
        exp_samples:
          - labels: 'cluster:queue_depth:sum{cluster="prod"}'
            value: 120
```

Run both checks:

```bash
promtool check rules queue-chain.yml
promtool test rules queue-chain-test.yml
```

This fixture expects the new value at one minute, not at an arbitrary later time. Reverse the two recording rules in a disposable copy and the test should expose the previous total. Keep the working rule ordered after the experiment.

The test framework also offers `group_eval_order`. That setting makes tests deterministic across named groups; it does not configure production scheduling. Avoid using it to make an unsupported cross-group assumption pass. The [unit-testing reference](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) defines this field separately from rule-group configuration.

## Verify failures and freshness in production

After deployment, inspect the rules page for the group's order, health, and last error. Query the intermediate and final series around a real input change. A fresh final sample timestamp alone is insufficient: the consumer can write a new sample calculated from an older producer value.

Same-group ordering also does not make the group transactional. A failed producer does not guarantee that every consumer stops. A later query can still find an older producer sample through normal lookback, or no sample if it has become stale. The [query staleness rules](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness) explain selection of previous samples.

Monitor rule evaluation failures alongside business alerts, and keep the dependency chain short enough to investigate. Ordering solves successful same-cycle availability; health checks and freshness policies address what happens when that success condition breaks.

## References

- [Recording-rule execution and configuration](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
- [Rule-testing format](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
- [Versioned rule-group implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/group.go)
