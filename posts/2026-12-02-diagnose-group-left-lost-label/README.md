# Fix group_left Joins After Aggregation Drops a Matching Label

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, PromQL, Vector Matching, Monitoring

Description: Diagnose PromQL joins that lose pod or other matching labels during aggregation, distinguish empty results from duplicate keys, and test the corrected query.

---

A metric can contain `pod` while the expression passed into a join does not. If an earlier `sum by (...)` leaves out `pod`, adding `on (pod) group_left (...)` later cannot recover it.

Inspect the labels of the complete operands, including their aggregations. Looking only at the raw metrics can make a broken join appear valid.

This walkthrough uses **Prometheus 3.16.0** and two custom example metrics:

- `worker_queue_depth`: each worker reports its own disjoint queued work, identified by cluster, namespace, pod, queue, and worker.
- `pod_owner_info`: value `1`, with exactly one owner entry per `(cluster, namespace, pod)`.

These are an example data contract, not built-in Kubernetes metrics. Summing workers would be inappropriate if they all reported the same shared queue depth.

## Find the aggregation that removes the key

Suppose you want queued work per pod and queue, enriched with its owner. This query accidentally aggregates across pods first:

```promql
sum by (cluster, namespace, queue) (worker_queue_depth)
  * on (cluster, namespace, pod) group_left (owner)
pod_owner_info
```

The sum retains only `cluster`, `namespace`, and `queue`. The right operand still identifies actual pods such as `worker-a` and `worker-b`. The missing left-side `pod` is not a wildcard, so those entries do not match.

Prometheus's [aggregation documentation](https://prometheus.io/docs/prometheus/latest/querying/operators/#aggregation-operators) specifies that `by` drops omitted labels, even when their values happen to be identical across the inputs. Having only one pod today does not make the omitted label survive.

```mermaid
flowchart LR
    R[Worker measurements include pod] --> A[Sum by cluster namespace and queue]
    A --> L[Left operand has no pod label]
    M[Metadata identifies worker-a and worker-b] --> J[Match cluster namespace and pod]
    L --> J
    J --> E[No matching entries and an empty result]
```

For the fixture below, inspect these intermediate shapes:

| Expression stage | Remaining labels | Series |
|---|---|---:|
| Raw worker measurements | `cluster, namespace, pod, queue, worker` | 4 |
| Broken sum | `cluster, namespace, queue` | 2 |
| Corrected sum | `cluster, namespace, pod, queue` | 3 |
| Owner metadata | `cluster, namespace, pod, owner` | 2 |

The broken sum merges the two pods' `orders` measurements into `18`. There is no longer enough information in that result to attach the individual pod owners correctly.

## Preserve the key until after enrichment

Keep `pod` in the aggregation:

```promql
sum by (cluster, namespace, pod, queue) (worker_queue_depth)
  * on (cluster, namespace, pod) group_left (owner)
pod_owner_info
```

The two queues on `worker-a` can now match its single metadata entry. Multiplication by `1` preserves their values, while `group_left(owner)` copies the owner label. `worker-b` matches its own owner separately.

`on (...)` defines the matching key. The list in `group_left (...)` names additional labels to copy from the matching right-side entry; it does not add missing input identity. See the [group-modifier reference](https://prometheus.io/docs/prometheus/latest/querying/operators/#many-to-one-and-one-to-many-vector-matches).

```mermaid
flowchart LR
    W[Disjoint worker queue measurements] --> A[Sum by cluster namespace pod and queue]
    A --> Q[worker-a has orders 7 and email 2]
    A --> B[worker-b has orders 11]
    Q --> O[Match worker-a owner blue]
    B --> G[Match worker-b owner green]
    O --> R[Three enriched rows with pod and queue intact]
    G --> R
```

If a later report needs an owner-level total, aggregate the enriched result at that point. If a recording rule already stored only the broader sum, return to the original measurements or change the rule; naming `pod` in a subsequent `by` clause cannot reconstruct the lost split.

## Separate missing keys from duplicate keys

Losing a matching label on the right can produce a different symptom. Consider this replacement for the metadata operand:

```promql
sum by (cluster, namespace, owner) (pod_owner_info)
```

It retains the two owners but removes `pod`. Both rows now have the same matching key for `on (cluster, namespace, pod)`: only the cluster and namespace are present. Used as the right operand of the corrected join, this fixture fails with `many-to-many matching not allowed`.

Count the keys of the actual right operand, including its aggregation:

```promql
count by (cluster, namespace, pod) (
  sum by (cluster, namespace, owner) (pod_owner_info)
) > 1
```

The fixture returns `{cluster="prod",namespace="shop"}` with value `2`. Counting the raw metadata instead would find no duplicates, because the original pods are distinct.

These outcomes follow separate branches of the [3.16.0 vector-matching implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/promql/engine.go): unmatched left entries are omitted, whereas duplicate right-side matching keys fail evaluation. `group_left` does not relax the right-side uniqueness requirement.

After fixing label retention, genuine conflicting owner entries can still fail. Handle those as a separate collection or identity problem; the existing [many-to-many troubleshooting guide](https://oneuptime.com/blog/post/2026-11-21-prometheus-alert-many-to-many-vector-matching/view) covers that diagnosis.

## Test values and complete label sets

Save this as `join-labels.test.yml`. The [Prometheus expression-test format](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) lets you verify the intermediate aggregate, empty broken join, corrected output, and collapsed metadata keys without running a server.

```yaml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'worker_queue_depth{cluster="prod",namespace="shop",pod="worker-a",queue="orders",worker="1"}'
        values: '3'
      - series: 'worker_queue_depth{cluster="prod",namespace="shop",pod="worker-a",queue="orders",worker="2"}'
        values: '4'
      - series: 'worker_queue_depth{cluster="prod",namespace="shop",pod="worker-a",queue="email",worker="1"}'
        values: '2'
      - series: 'worker_queue_depth{cluster="prod",namespace="shop",pod="worker-b",queue="orders",worker="1"}'
        values: '11'
      - series: 'pod_owner_info{cluster="prod",namespace="shop",pod="worker-a",owner="blue"}'
        values: '1'
      - series: 'pod_owner_info{cluster="prod",namespace="shop",pod="worker-b",owner="green"}'
        values: '1'
    promql_expr_test:
      - expr: sum by (cluster, namespace, queue) (worker_queue_depth)
        eval_time: 0m
        exp_samples:
          - labels: '{cluster="prod",namespace="shop",queue="orders"}'
            value: 18
          - labels: '{cluster="prod",namespace="shop",queue="email"}'
            value: 2
      - expr: |
          sum by (cluster, namespace, queue) (worker_queue_depth)
            * on (cluster, namespace, pod) group_left (owner)
          pod_owner_info
        eval_time: 0m
        exp_samples: []
      - expr: |
          sum by (cluster, namespace, pod, queue) (worker_queue_depth)
            * on (cluster, namespace, pod) group_left (owner)
          pod_owner_info
        eval_time: 0m
        exp_samples:
          - labels: '{cluster="prod",namespace="shop",pod="worker-a",queue="orders",owner="blue"}'
            value: 7
          - labels: '{cluster="prod",namespace="shop",pod="worker-a",queue="email",owner="blue"}'
            value: 2
          - labels: '{cluster="prod",namespace="shop",pod="worker-b",queue="orders",owner="green"}'
            value: 11
      - expr: |
          count by (cluster, namespace, pod) (
            sum by (cluster, namespace, owner) (pod_owner_info)
          ) > 1
        eval_time: 0m
        exp_samples:
          - labels: '{cluster="prod",namespace="shop"}'
            value: 2
```

Run with the `promtool` shipped in Prometheus 3.16.0:

```bash
promtool --version
promtool test rules join-labels.test.yml
```

All four assertions passed locally. Additional controls verified reused pod names across clusters and namespaces, a pod label missing at the source, and both forms of duplicate-key errors. Deliberately wrong expected values or missing output labels failed. This validates the query behavior on synthetic samples, not a live Kubernetes metadata pipeline.

For a failing dashboard, compare both complete operands at the same evaluation time. Preserve the required identity through every aggregation, then check right-side uniqueness separately. Removing a matching label from `on (...)` just to obtain output can attach metadata to the wrong workload; keep cluster and namespace boundaries whenever pod names are reused.
