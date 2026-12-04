# Keep Cluster-Wide Recording Rules Correct with Prometheus Operator Sharding

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Prometheus Operator, Kubernetes, Observability, High Availability

Description: Fix broken avg, histogram_quantile, group_left joins, and absent alerts after enabling Prometheus Operator sharding using ruleSelector splits, ThanosRuler, and shard labels.

You bump `spec.shards` from `1` to `3` on your `Prometheus` custom resource to relieve TSDB memory pressure, and every Pod comes up green. Twenty minutes later, on-call notices that `namespace:http_request_duration_seconds:p95` jumps tenfold depending on which shard answers, deployment CPU graphs built on `container_cpu_usage_seconds_total * on(namespace, pod) group_left(owner_name) kube_pod_owner` lose a third of your pods, and `absent(up{job="payments-api"})` starts paging even though `payments-api` is serving traffic normally.

Enabling sharding does not fail your rules with a syntax error. Every shard silently keeps evaluating the exact same cluster-wide `PrometheusRule` definitions against its own `1/N` slice of scraped targets. Worse, if you put Thanos Query in front of those shards with default external labels, deduplication can collapse distinct shards into a single stream and drop `(N-1)/N` of your recorded metrics without throwing a warning.

All controller internals, relabeling pipelines, external label behaviors, and CRD schemas in this guide are verified against pinned **Prometheus Operator `v0.95.2`** (which defaults to Prometheus `v3.14.0` and Thanos `v0.42.5`) and **Thanos `v0.42.5`** source code. Every `Prometheus`, `ThanosRuler`, `PrometheusRule`, and `ServiceMonitor` manifest below passed strict validation against the `v0.95.2` OpenAPI v3 CRD schemas, every recording rule and split-brain numeric example was executed locally using `promtool check rules` and `promtool test rules` in `quay.io/prometheus/prometheus:v3.16.0`, and the Thanos rules, Query flags, and Ruler config files were checked against `quay.io/thanos/thanos:v0.42.5` (manifests were validated locally rather than applied to a live Kubernetes cluster).

## Why Sharding Silently Breaks Cluster-Wide Recording Rules

In Prometheus Operator `v0.95.2`, `spec.shards` partitions scrape targets across `N` StatefulSets, while `spec.replicas` runs identical high-availability Pods inside each shard (for the exact Pod and PVC multiplier math, see [How to Calculate Prometheus Pod Counts from Operator Shards and Replicas](https://oneuptime.com/blog/post/2026-12-04-calculate-prometheus-pod-counts-operator-shards-replicas/view)). The recording-rule bug comes from two design decisions in the controller:

1. **Every shard receives the exact same `PrometheusRule` ConfigMaps.** In [`pkg/prometheus/server/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/operator.go) and [`pkg/prometheus/server/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/rules.go), the operator selects rules once using `spec.ruleSelector` and `spec.ruleNamespaceSelector`, writes them into shared ConfigMaps (`prometheus-<name>-rulefiles-<index>`), and mounts that same `ruleConfigMapNames` list into every shard's StatefulSet. All shards also share one generated `prometheus.yaml.gz` configuration Secret with identical `rule_files` globs ([`pkg/prometheus/promcfg.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go)).
2. **Each shard scrapes only a hash-partitioned subset of targets.** The operator appends three relabeling steps to every scrape job ([`pkg/prometheus/promcfg.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go)): copy `__address__` (for `ServiceMonitor`, `PodMonitor`, and `ScrapeConfig`) or `__param_target` (for `Probe`) into `__tmp_hash` when `__tmp_hash` is not already set, run `action: hashmod` with `modulus: <shards>`, and keep targets matching `$(SHARD);|.+;.+` against `[__tmp_hash, __tmp_disable_sharding]` (so a target is kept either on its hashed shard or on all shards if `__tmp_disable_sharding` is non-empty). The `prometheus-config-reloader` container expands `$(SHARD)` per StatefulSet (`0`, `1`, ..., `N-1`).

Because `__address__` hashes Pod IPs and node IPs independently, Pods belonging to the same `namespace`, `service`, `job`, and `Deployment` are scattered across different shards. Meanwhile, singleton exporters such as `kube-state-metrics` hash onto only **one** shard.

```mermaid
flowchart TD
    PR["Shared PrometheusRule ConfigMap (mounted on ALL shards)"] --> S0
    PR --> S1

    subgraph Targets["Cluster Scrape Targets"]
        P0["Pod checkout-0 (0.25 CPU, 2 req/s slow)"]
        P1["Pods checkout-1..3 (0.75 CPU each, 98 req/s fast)"]
        KSM["kube-state-metrics (kube_pod_owner)"]
        PAY["payments-api (up == 1)"]
    end

    Targets --> H["hashmod(__address__, modulus=2)"]
    H -->|"hash % 2 == 0"| S0["Shard 0: prometheus-k8s-0"]
    H -->|"hash % 2 == 1"| S1["Shard 1: prometheus-k8s-shard-1-0"]

    S0 --> B0["Broken Local Outputs: avg=0.25, p95=0.975s, join=EMPTY, absent=FIRING"]
    S1 --> B1["Broken Local Outputs: avg=0.75, p95=0.095s, join=2.25 (missing checkout-0)"]
```

Every shard evaluates the rule locally against its partial TSDB and writes the distorted result back into its own TSDB as if it represented the entire cluster.

## How Different PromQL Operators Fail Under Sharding

Not every PromQL expression breaks in the same way. Some rules remain completely accurate on sharded Prometheus, some can be decomposed into two stages, and others are mathematically impossible to evaluate locally on a shard.

### PromQL Sharding Safety Matrix

| PromQL Operation / Rule Type | Example | Behavior on Sharded Prometheus (`shards > 1`) | Fixable at Query Time? | Safe Pattern |
| --- | --- | --- | --- | --- |
| Target-local `rate` / `increase` / `avg` | `1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))` | Accurate: all series for one `instance` come from one scrape target on one shard. | Not needed | Keep local (`rule-scope: local`) |
| Pod-local aggregation | `sum by (namespace, pod) (rate(http_requests_total[5m]))` | Accurate: all metrics for a single `pod` live on the same target and shard. | Not needed | Keep local (`rule-scope: local`) |
| Cluster-wide additive (`sum`, `count`, `min`, `max`) | `sum by (namespace) (rate(http_requests_total[5m]))` | Each shard produces a partial sum with identical metric labels; collides under Thanos deduplication unless a `shard` label is added. | Yes, ONLY if shards carry a non-replica `shard` external label | Global `ThanosRuler` OR two-stage `shard:*` rollup |
| Cluster-wide `avg`, `stddev`, `stdvar` | `avg by (namespace) (rate(container_cpu_usage_seconds_total[5m]))` | Wrong whenever shards hold unequal target counts (unweighted average of shard averages != true average). | No (cannot recover weights from shard averages) | Global `ThanosRuler` OR two-stage `sum` + `count` |
| Cluster-wide `histogram_quantile` / `quantile` | `histogram_quantile(0.95, sum by (namespace, le) (rate(..._bucket[5m])))` | Wrong: quantiles are non-linear; averaging or taking `max` of per-shard quantiles severely misstates latency. | No (quantiles cannot be re-aggregated) | Global `ThanosRuler` OR two-stage bucket `sum by (..., le)` |
| Cluster-wide ratios (`A / B`) | `sum(rate(http_errors[5m])) / sum(rate(http_requests[5m]))` | Wrong: a low-traffic shard with high error rate skews mean-of-ratios; zero-traffic shards return `NaN`. | No | Global `ThanosRuler` OR two-stage numerator + denominator `sum` |
| `topk` / `bottomk` / `count_values` | `topk(5, sum by (route) (rate(http_requests_total[5m])))` | Wrong: splits a route's traffic across shards and drops globally top items that rank lower per shard. | No | Global `ThanosRuler` |
| Cross-target `group_left` / `group_right` join | `rate(container_cpu_usage_seconds_total[5m]) * on(namespace, pod) group_left(owner_name) kube_pod_owner` | Returns **empty** on every shard that does not scrape `kube-state-metrics`; drops pods on non-KSM shards. | No | Global `ThanosRuler` |
| `absent()` / `absent_over_time()` | `absent(up{job="payments-api"})` | **Guaranteed false alert** on every shard that did not hash any `payments-api` target. | No | Global `ThanosRuler` |

### Proving the Split-Brain Math Live with `promtool test rules`

To see how quickly sharded recording rules diverge from reality, consider four pods in `namespace="checkout"` distributed unevenly across two shards (an outcome `hashmod` produces routinely on small replica sets):

- **Shard 0** scrapes `checkout-0`: `0.25` CPU cores and `2 req/s` of slow traffic in the `(0.5s, 1.0s]` latency bucket. Neither `kube-state-metrics` nor `payments-api` hashed to Shard 0.
- **Shard 1** scrapes `checkout-1`, `checkout-2`, and `checkout-3`: `0.75` CPU cores each (`2.25` cores total) and `98 req/s` of fast traffic in the `(0, 0.1s]` bucket, plus `kube-state-metrics` (`kube_pod_owner`) and `payments-api` (`up == 1`).

The following `cluster_rules.yaml` file represents four typical cluster-wide rules copied directly from an unsharded Prometheus setup:

```yaml
groups:
  - name: cluster_wide_rules
    interval: 1m
    rules:
      - record: namespace:pod_cpu_usage_seconds:avg
        expr: avg by (namespace) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))
      - record: namespace:http_request_duration_seconds:p95
        expr: histogram_quantile(0.95, sum by (namespace, le) (rate(http_request_duration_seconds_bucket[5m])))
      - record: namespace_owner:container_cpu_usage_seconds:rate5m
        expr: >
          sum by (namespace, owner_name) (
            rate(container_cpu_usage_seconds_total{container!=""}[5m])
            * on(namespace, pod) group_left(owner_name)
              kube_pod_owner{owner_kind="ReplicaSet"}
          )
      - alert: PaymentsApiMissing
        expr: absent(up{job="payments-api"})
        for: 5m
        labels:
          severity: critical
```

Save the following `promtool` unit test as `test_sharding_math.yaml` to compare unsharded global evaluation directly against Shard 0's partial slice (for a deeper walkthrough of `promtool` testing syntax, see [How to Test Prometheus Recording Rules and Aggregation Logic with promtool](https://oneuptime.com/blog/post/2026-09-23-test-prometheus-recording-rules-aggregation-promtool/view)):

```yaml
rule_files:
  - cluster_rules.yaml

evaluation_interval: 1m

tests:
  - name: global_unsharded_ground_truth
    interval: 1m
    input_series:
      - series: 'container_cpu_usage_seconds_total{namespace="checkout", pod="checkout-0", container="app"}'
        values: '0+15x10'
      - series: 'container_cpu_usage_seconds_total{namespace="checkout", pod="checkout-1", container="app"}'
        values: '0+45x10'
      - series: 'container_cpu_usage_seconds_total{namespace="checkout", pod="checkout-2", container="app"}'
        values: '0+45x10'
      - series: 'container_cpu_usage_seconds_total{namespace="checkout", pod="checkout-3", container="app"}'
        values: '0+45x10'
      - series: 'kube_pod_owner{namespace="checkout", pod="checkout-0", owner_kind="ReplicaSet", owner_name="checkout-rs"}'
        values: '1x11'
      - series: 'kube_pod_owner{namespace="checkout", pod="checkout-1", owner_kind="ReplicaSet", owner_name="checkout-rs"}'
        values: '1x11'
      - series: 'kube_pod_owner{namespace="checkout", pod="checkout-2", owner_kind="ReplicaSet", owner_name="checkout-rs"}'
        values: '1x11'
      - series: 'kube_pod_owner{namespace="checkout", pod="checkout-3", owner_kind="ReplicaSet", owner_name="checkout-rs"}'
        values: '1x11'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-0", le="0.1"}'
        values: '0+0x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-0", le="0.5"}'
        values: '0+0x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-0", le="1.0"}'
        values: '0+120x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-0", le="+Inf"}'
        values: '0+120x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-1", le="0.1"}'
        values: '0+2280x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-1", le="0.5"}'
        values: '0+2280x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-1", le="1.0"}'
        values: '0+2280x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-1", le="+Inf"}'
        values: '0+2280x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-2", le="0.1"}'
        values: '0+1800x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-2", le="0.5"}'
        values: '0+1800x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-2", le="1.0"}'
        values: '0+1800x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-2", le="+Inf"}'
        values: '0+1800x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-3", le="0.1"}'
        values: '0+1800x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-3", le="0.5"}'
        values: '0+1800x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-3", le="1.0"}'
        values: '0+1800x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-3", le="+Inf"}'
        values: '0+1800x10'
      - series: 'up{job="payments-api", instance="10.0.1.50:8080"}'
        values: '1x11'
    promql_expr_test:
      - expr: namespace:pod_cpu_usage_seconds:avg
        eval_time: 10m
        exp_samples:
          - labels: 'namespace:pod_cpu_usage_seconds:avg{namespace="checkout"}'
            value: 0.625
      - expr: round(namespace:http_request_duration_seconds:p95, 0.0001)
        eval_time: 10m
        exp_samples:
          - labels: '{namespace="checkout"}'
            value: 0.0969
      - expr: namespace_owner:container_cpu_usage_seconds:rate5m
        eval_time: 10m
        exp_samples:
          - labels: 'namespace_owner:container_cpu_usage_seconds:rate5m{namespace="checkout", owner_name="checkout-rs"}'
            value: 2.5
    alert_rule_test:
      - eval_time: 10m
        alertname: PaymentsApiMissing
        exp_alerts: []

  - name: shard_0_partial_slice
    interval: 1m
    input_series:
      - series: 'container_cpu_usage_seconds_total{namespace="checkout", pod="checkout-0", container="app"}'
        values: '0+15x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-0", le="0.1"}'
        values: '0+0x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-0", le="0.5"}'
        values: '0+0x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-0", le="1.0"}'
        values: '0+120x10'
      - series: 'http_request_duration_seconds_bucket{namespace="checkout", pod="checkout-0", le="+Inf"}'
        values: '0+120x10'
    promql_expr_test:
      - expr: namespace:pod_cpu_usage_seconds:avg
        eval_time: 10m
        exp_samples:
          - labels: 'namespace:pod_cpu_usage_seconds:avg{namespace="checkout"}'
            value: 0.25
      - expr: round(namespace:http_request_duration_seconds:p95, 0.001)
        eval_time: 10m
        exp_samples:
          - labels: '{namespace="checkout"}'
            value: 0.975
      - expr: namespace_owner:container_cpu_usage_seconds:rate5m
        eval_time: 10m
        exp_samples: []
    alert_rule_test:
      - eval_time: 10m
        alertname: PaymentsApiMissing
        exp_alerts:
          - exp_labels:
              alertname: PaymentsApiMissing
              job: payments-api
              severity: critical
```

Running both commands in Prometheus `v3.16.0` confirms the ground-truth values and Shard 0's distorted outputs (running the complementary Shard 1 slice and two-stage rollup tests produces the remaining columns in the table below):

```bash
docker run --rm --entrypoint promtool -v "$PWD:/work:ro" \
  quay.io/prometheus/prometheus:v3.16.0 \
  check rules /work/cluster_rules.yaml

docker run --rm --entrypoint promtool -v "$PWD:/work:ro" \
  quay.io/prometheus/prometheus:v3.16.0 \
  test rules /work/test_sharding_math.yaml
```

```text
Checking /work/cluster_rules.yaml
  SUCCESS: 4 rules found

Processing test file: /work/test_sharding_math.yaml
  SUCCESS
```

### Exact Numeric Breakdown: Ground Truth vs Sharded Failure vs Fixed Global Rollup

| Rule | Single Prometheus / Global `ThanosRuler` | Shard 0 Local Output | Shard 1 Local Output | Broken Query-Time Re-Aggregation | Two-Stage Primitive + Global Stage 2 |
| --- | --- | --- | --- | --- | --- |
| `namespace:pod_cpu_usage_seconds:avg` | **`0.625` cores** | `0.25` cores (-60%) | `0.75` cores (+20%) | `avg` of shards = `0.50` cores (-20%) | `(0.25 + 2.25) / (1 + 3)` = **`0.625` cores** |
| `namespace:http_request_duration_seconds:p95` | **`0.0969s`** | `0.975s` (10x high) | `0.095s` (-2%) | `avg` = `0.535s` (5.5x high); `max` = `0.975s` (10x high) | `histogram_quantile(0.95, sum by (namespace, le))` = **`0.0969s`** |
| `namespace_owner:container_cpu_usage_seconds:rate5m` | **`2.50` cores** | **Empty** (no KSM) | `2.25` cores (-10%) | `sum` = `2.25` cores (`checkout-0` permanently lost) | Not decomposable; evaluate in `ThanosRuler` -> **`2.50` cores** |
| `PaymentsApiMissing` (`absent`) | **Not firing** | **FIRING** (false page) | Not firing | Alertmanager still pages from Shard 0 | Not decomposable; evaluate in `ThanosRuler` -> **Not firing** |

Notice how insidious the `histogram_quantile` error is: Shard 0 handles only `2%` of cluster traffic, yet its local p95 (`0.975s`) is ten times higher than the true cluster p95 (`0.0969s`). Neither `avg` nor `max` across shards can recover the true answer.

## The Hidden Thanos Deduplication Trap: `prometheus_replica` Without a `shard` Label

Even if you only run additive rules (`sum by (namespace)`) or two-stage pre-aggregations on sharded Prometheus, there is a subtle external-label trap built into the default Prometheus Operator configuration.

In Prometheus Operator `v0.95.2`, `buildExternalLabels()` in [`pkg/prometheus/promcfg.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go) adds two external labels by default:

- `prometheus`: `<namespace>/<name>` (identical on every shard and every replica).
- `prometheus_replica`: `$(POD_NAME)` (expanded per Pod by `config-reloader` to `prometheus-k8s-0`, `prometheus-k8s-1`, `prometheus-k8s-shard-1-0`, `prometheus-k8s-shard-1-1`).

**Prometheus Operator `v0.95.2` does NOT automatically add a `shard` external label** (the only shard-adjacent external label it auto-injects is `zone` when the beta `PrometheusTopologySharding` feature gate and `shardingStrategy.mode: Topology` are enabled).

Why do raw scraped metrics survive Thanos Query deduplication while cluster-wide recording rules silently vanish?

- **Raw scraped metrics** keep target-unique labels (`instance`, `pod`). When Thanos Query runs `--query.replica-label=prometheus_replica`, it strips `prometheus_replica` and merges series with identical remaining label sets ([Thanos Query deduplication docs](https://thanos.io/tip/components/query.md/)). Because `pod="checkout-0"` on Shard 0 and `pod="checkout-1"` on Shard 1 still differ on `pod` and `instance`, replicas within each shard deduplicate cleanly without colliding across shards.
- **Cluster-wide and two-stage recording rules strip `instance` and `pod`.** Without an explicit `shard` external label, Shard 0 emits `shard:namespace:pod_cpu_usage_seconds:sum{namespace="checkout", prometheus="monitoring/k8s", prometheus_replica="prometheus-k8s-0"} = 0.25`, and Shard 1 emits `{namespace="checkout", prometheus="monitoring/k8s", prometheus_replica="prometheus-k8s-shard-1-0"} = 2.25`. Once Thanos Query strips `prometheus_replica`, **both label sets are identical**. Thanos Query's default `penalty` deduplication algorithm treats Shard 0 and Shard 1 as HA replicas of the same stream, silently dropping one shard or flapping between `0.25` and `2.25`.

```mermaid
flowchart LR
    subgraph Broken["Without shard External Label (SILENT DATA LOSS)"]
        direction TB
        BS0["Shard 0: sum=0.25 (prometheus_replica=prometheus-k8s-0)"] --> BQ["Thanos Query strips prometheus_replica"]
        BS1["Shard 1: sum=2.25 (prometheus_replica=prometheus-k8s-shard-1-0)"] --> BQ
        BQ --> BOUT["Identical labels! Thanos deduplicates shards -> returns 0.25 OR 2.25 (WRONG)"]
    end

    subgraph Fixed["With externalLabels shard=$(SHARD) (CORRECT)"]
        direction TB
        FS0["Shard 0 replicas 0,1: sum=0.25 (shard=0, prometheus_replica=...)"] --> FQ["Thanos Query strips prometheus_replica ONLY"]
        FS1["Shard 1 replicas 0,1: sum=2.25 (shard=1, prometheus_replica=...)"] --> FQ
        FQ --> FOUT["Distinct shard=0 (0.25) and shard=1 (2.25) -> global sum=2.50 (EXACT)"]
    end
```

Because `prometheus-operator` injects the `SHARD` environment variable into both `init-config-reloader` and `config-reloader` ([`pkg/operator/config_reloader.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config_reloader.go)), and `prometheus-config-reloader` ([`cmd/prometheus-config-reloader/main.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/prometheus-config-reloader/main.go)) delegates rendering to Thanos's reloader library ([`pkg/reloader/reloader.go`](https://github.com/thanos-io/thanos/blob/v0.42.5/pkg/reloader/reloader.go)), which expands `$(VAR)` tokens via `expandEnv`, adding `shard: "$(SHARD)"` to `Prometheus.spec.externalLabels` stamps every shard with its numeric shard ID (`"0"`, `"1"`, `"2"`) while `prometheus_replica` continues to distinguish HA replicas inside each shard.

### External Label and Deduplication Matrix (2 Shards x 2 Replicas + 2 ThanosRuler Replicas)

| Pod Name | `prometheus` | `shard` | `prometheus_replica` | `thanos_ruler_replica` | After Thanos Query Deduplication (`--query.replica-label=prometheus_replica` & `thanos_ruler_replica`) |
| --- | --- | --- | --- | --- | --- |
| `prometheus-k8s-0` | `monitoring/k8s` | `"0"` | `prometheus-k8s-0` | - | Merged with `prometheus-k8s-1` into Shard 0 stream (`shard="0"`) |
| `prometheus-k8s-1` | `monitoring/k8s` | `"0"` | `prometheus-k8s-1` | - | Deduplicated against `prometheus-k8s-0` |
| `prometheus-k8s-shard-1-0` | `monitoring/k8s` | `"1"` | `prometheus-k8s-shard-1-0` | - | Merged with `prometheus-k8s-shard-1-1` into Shard 1 stream (`shard="1"`) |
| `prometheus-k8s-shard-1-1` | `monitoring/k8s` | `"1"` | `prometheus-k8s-shard-1-1` | - | Deduplicated against `prometheus-k8s-shard-1-0` |
| `thanos-ruler-global-rules-0` | - | - | - | `thanos-ruler-global-rules-0` | Merged with `thanos-ruler-global-rules-1` into single global rule stream |
| `thanos-ruler-global-rules-1` | - | - | - | `thanos-ruler-global-rules-1` | Deduplicated against `thanos-ruler-global-rules-0` |

### Watch Out Before Combining `shard: "$(SHARD)"` with `__tmp_disable_sharding`

Prometheus Operator's [sharding documentation](https://prometheus-operator.dev/docs/platform/sharding/) documents setting `__tmp_disable_sharding: "true"` on singleton targets such as `kube-state-metrics` so that every shard scrapes a copy of it:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: kube-state-metrics
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: kube-state-metrics
  endpoints:
    - port: http
      relabelings:
        - targetLabel: __tmp_disable_sharding
          replacement: "true"
```

Think carefully before using that shortcut in a Thanos architecture:

1. **It multiplies scrape and TSDB load by `spec.shards`.** Every shard scrapes the full `kube-state-metrics` endpoint and stores all cluster metadata series in memory.
2. **It clashes with `shard: "$(SHARD)"` in Thanos Query.** If `shard` is an external label and NOT a `--query.replica-label`, Thanos Query sees `N` distinct copies of `kube_pod_owner` (`shard="0"`, `shard="1"`, `shard="2"`). Any global `group_left` join against `kube_pod_owner` in Thanos Query or `ThanosRuler` then fails with a `many-to-many matching not allowed` error, and `count(kube_pod_info)` reports `N` times your actual pod count!

If you deploy `ThanosRuler` for global rules, let `kube-state-metrics` be scraped by **one** shard like any other target and evaluate cross-target joins globally through Thanos Query instead of using `__tmp_disable_sharding`.

## Pattern 1: Split Rules via `ruleSelector` and Evaluate Global Rules in `ThanosRuler`

The cleanest architecture for Prometheus Operator sharding separates `PrometheusRule` resources with a label such as `rule-scope: local` vs `rule-scope: global`:

- **Sharded `Prometheus`** selects only `rule-scope: local` rules (target-local expressions, optional Stage-1 additive rollups, and self-monitoring alerts for `ThanosRuler`).
- **`ThanosRuler`** selects `rule-scope: global` rules and evaluates them against **Thanos Query**, which fans out across all Prometheus shard sidecars and deduplicates HA replicas.

```mermaid
flowchart TD
    LPR["PrometheusRule (rule-scope: local)"] --> PROM
    GPR["PrometheusRule (rule-scope: global, partial_response_strategy: abort)"] --> TR

    subgraph Shards["Sharded Prometheus (shards=3, replicas=2)"]
        PROM["6 Pods across 3 StatefulSets + Thanos Sidecars (gRPC :10901)"]
    end

    PROM -->|"StoreAPI (prometheus-operated:10901)"| TQ["Thanos Query (--query.replica-label=prometheus_replica, thanos_ruler_replica)"]
    TR["ThanosRuler (replicas=2, gRPC :10901)"] -->|"PromQL HTTP Query API"| TQ
    TR -->|"StoreAPI (thanos-ruler-operated:10901)"| TQ
    TR -->|"Alerts (drops thanos_ruler_replica)"| AM["Alertmanager Cluster"]
    PROM -->|"Local & Ruler self-monitoring alerts"| AM
    TQ --> GRAF["Dashboards & Ad-Hoc PromQL"]
```

### Step 1: Configure Sharded `Prometheus` with `ruleSelector` and Thanos Sidecar

The manifest below is validated against Prometheus Operator `v0.95.2`. Note that specifying both `spec.thanos.image` and `spec.thanos.version` is recommended by `ThanosSpec` ([`pkg/apis/monitoring/v1/prometheus_types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/prometheus_types.go)) so the operator enables version-gated features accurately. With Prometheus `>= v3.9.0` and Thanos `>= v0.42.0`, Prometheus Operator automatically keeps local TSDB compaction enabled and coordinates uploads via `--storage.tsdb.delay-compact-file.path` and `--shipper.meta-file-name` ([`Documentation/platform/thanos.md`](https://prometheus-operator.dev/docs/platform/thanos/)).

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: k8s
  namespace: monitoring
spec:
  version: v3.16.0
  shards: 3
  replicas: 2
  serviceAccountName: prometheus-k8s
  scrapeInterval: 30s
  evaluationInterval: 30s
  externalLabels:
    cluster: prod-us-east-1
    # Expanded per StatefulSet by prometheus-config-reloader ("0", "1", "2").
    # Required if you keep Stage-1 shard:* additive rules on Prometheus.
    shard: "$(SHARD)"
  ruleSelector:
    matchLabels:
      rule-scope: local
  ruleNamespaceSelector: {}
  serviceMonitorSelector:
    matchLabels:
      release: kube-prometheus-stack
  thanos:
    image: quay.io/thanos/thanos:v0.42.5
    version: v0.42.5
    objectStorageConfig:
      name: thanos-objstore-config
      key: objstore.yaml
  storage:
    volumeClaimTemplate:
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 50Gi
```

If you do not run any two-stage `shard:*` recording rules locally on Prometheus (all cluster-wide rules live on `ThanosRuler` and Prometheus only runs target-local rules), you can omit `shard: "$(SHARD)"` from `externalLabels`. Keeping it is harmless for raw scraped metrics and prevents accidental Thanos deduplication collisions if someone later adds a shard-level recording rule, as long as you do not enable `__tmp_disable_sharding`.

### Step 2: Configure Thanos Query to Deduplicate Both Prometheus and Ruler Replicas

Prometheus Operator automatically exposes gRPC port `10901` (`grpc`) on both the `prometheus-operated` headless Service ([`pkg/prometheus/server/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/operator.go)) and the `thanos-ruler-operated` headless Service ([`pkg/thanos/statefulset.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/thanos/statefulset.go)).

Make sure Thanos Query passes **both** replica labels (and does **not** pass `shard` as a replica label):

```yaml
args:
  - query
  - --http-address=0.0.0.0:9090
  - --grpc-address=0.0.0.0:10901
  - --query.replica-label=prometheus_replica
  - --query.replica-label=thanos_ruler_replica
  - --endpoint=dnssrv+_grpc._tcp.prometheus-operated.monitoring.svc.cluster.local
  - --endpoint=dnssrv+_grpc._tcp.thanos-ruler-operated.monitoring.svc.cluster.local
```

Why must `thanos_ruler_replica` also be listed? In [`pkg/thanos/statefulset.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/thanos/statefulset.go), Prometheus Operator automatically passes `--label=thanos_ruler_replica="$(POD_NAME)"` and `--alert.label-drop=thanos_ruler_replica` to every `ThanosRuler` Pod. Passing `--query.replica-label=thanos_ruler_replica` ensures that running `ThanosRuler` with `replicas: 2` does not return duplicate recorded series in dashboards.

*(Note: In Thanos `v0.42.5`, `--endpoint` is marked deprecated in `thanos query --help`, though still accepted and functional; for dynamic endpoint discovery on newer deployments, use `--endpoint.sd-config-file` or `--endpoint.sd-config`.)*

### Step 3: Deploy `ThanosRuler` for `rule-scope: global`

First create the Secrets referenced by `spec.queryConfig` and `spec.alertmanagersConfig` (preferred over `queryEndpoints` and `alertmanagersUrl` per [`pkg/apis/monitoring/v1/thanos_types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/thanos_types.go)):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: thanos-ruler-query-config
  namespace: monitoring
stringData:
  query.yaml: |
    - static_configs:
        - dnssrv+_http._tcp.thanos-querier.monitoring.svc.cluster.local
      scheme: http
---
apiVersion: v1
kind: Secret
metadata:
  name: thanos-ruler-alertmanagers-config
  namespace: monitoring
stringData:
  alertmanagers.yaml: |
    alertmanagers:
      - static_configs:
          - dnssrv+_web._tcp.alertmanager-operated.monitoring.svc.cluster.local
        scheme: http
        api_version: v2
```

Then deploy the `ThanosRuler` custom resource (strictly validated against `v0.95.2` CRD schema):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ThanosRuler
metadata:
  name: global-rules
  namespace: monitoring
spec:
  image: quay.io/thanos/thanos:v0.42.5
  version: v0.42.5
  replicas: 2
  evaluationInterval: 30s
  # Offset rule queries by 15s (requires Thanos >= v0.38.0) so all shards finish scraping.
  ruleQueryOffset: 15s
  # Evaluate up to 4 rules concurrently (requires Thanos >= v0.37.0).
  ruleConcurrentEval: 4
  retention: 24h
  labels:
    cluster: prod-us-east-1
  ruleSelector:
    matchLabels:
      rule-scope: global
  ruleNamespaceSelector: {}
  queryConfig:
    name: thanos-ruler-query-config
    key: query.yaml
  alertmanagersConfig:
    name: thanos-ruler-alertmanagers-config
    key: alertmanagers.yaml
  objectStorageConfig:
    name: thanos-objstore-config
    key: objstore.yaml
  storage:
    volumeClaimTemplate:
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 10Gi
```

Two fields here matter a lot in production:

- **`ruleQueryOffset: 15s`**: Because shards scrape slightly asynchronously and Thanos Query adds a network hop, evaluating global rules right at `now()` can catch half the shards before their latest scrape is committed. Shifting evaluation 15 seconds into the past eliminates stale-edge jitter on `rate()` and `absent()`.
- **Monitoring `ThanosRuler` from local Prometheus**: Because `ThanosRuler` depends on remote Thanos Query availability, the [Thanos Ruler documentation](https://thanos.io/tip/components/rule.md/) explicitly recommends alerting on `thanos_alert_sender_alerts_dropped_total` and `prometheus_rule_evaluation_failures_total` from an independent local Prometheus scraper rather than from the Ruler itself.

### Step 4: Separate Local and Global `PrometheusRule` Manifests

Keep target-local rules, Stage-1 additive primitives, and `ThanosRuler` health alerts under `rule-scope: local` (follow standard `level:metric:operations` names as described in [How to Follow Prometheus Recording Rule Naming Conventions](https://oneuptime.com/blog/post/2026-12-03-prometheus-recording-rule-naming-convention/view)):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: local-target-and-stage1-rules
  namespace: monitoring
  labels:
    rule-scope: local
spec:
  groups:
    - name: target_local_rules
      interval: 30s
      rules:
        - record: instance:node_cpu_utilisation:rate5m
          expr: 1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))
        - record: shard:namespace:pod_cpu_usage_seconds:sum
          expr: sum by (namespace) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))
        - record: shard:namespace:pod_cpu_usage_seconds:count
          expr: count by (namespace) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))
        - record: shard:namespace:http_request_duration_seconds_bucket:rate5m
          expr: sum by (namespace, le) (rate(http_request_duration_seconds_bucket[5m]))
    - name: thanos_ruler_self_monitoring
      interval: 30s
      rules:
        - alert: ThanosRulerAlertsDropped
          expr: increase(thanos_alert_sender_alerts_dropped_total[5m]) > 0
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: ThanosRuler dropped outgoing alerts to Alertmanager
        - alert: ThanosRulerRuleEvaluationFailures
          # Adjust job to match your ThanosRuler ServiceMonitor
          expr: increase(prometheus_rule_evaluation_failures_total{job="thanos-ruler"}[5m]) > 0
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: ThanosRuler failed evaluating global rules against Thanos Query
```

Place cluster-wide rollups, cross-target joins, and `absent()` alerts under `rule-scope: global` with `partial_response_strategy: abort`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: global-cluster-rules
  namespace: monitoring
  labels:
    rule-scope: global
spec:
  groups:
    - name: cluster_wide_rollups
      interval: 30s
      partial_response_strategy: abort
      rules:
        - record: namespace:pod_cpu_usage_seconds:avg
          expr: >
            sum by (namespace) (shard:namespace:pod_cpu_usage_seconds:sum)
            /
            sum by (namespace) (shard:namespace:pod_cpu_usage_seconds:count)
        - record: namespace:http_request_duration_seconds:p95
          expr: >
            histogram_quantile(
              0.95,
              sum by (namespace, le) (shard:namespace:http_request_duration_seconds_bucket:rate5m)
            )
        - record: namespace_owner:container_cpu_usage_seconds:rate5m
          expr: >
            sum by (namespace, owner_name) (
              rate(container_cpu_usage_seconds_total{container!=""}[5m])
              * on(namespace, pod) group_left(owner_name)
                kube_pod_owner{owner_kind="ReplicaSet"}
            )
        - alert: PaymentsApiMissing
          expr: absent(up{job="payments-api"})
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: No healthy payments-api targets found across all shards
```

Setting `partial_response_strategy: abort` is critical on sharded clusters (and is Thanos Ruler's recommended default; note that Prometheus Operator automatically strips `partial_response_strategy` when rendering rules for `Prometheus` in [`pkg/operator/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go)). If Shard 2 goes completely dark during a node outage, `abort` makes `ThanosRuler` fail that evaluation tick (and trigger `ThanosRulerRuleEvaluationFailures`) rather than silently writing a two-thirds partial rollup or firing bogus `absent()` alerts for every service hosted on Shard 2.

## Pattern 2: When to Use Two-Stage Local Pre-Aggregation

Evaluating every cluster-wide rule directly over raw Pod series inside `ThanosRuler` works cleanly for most clusters, because Thanos Query pushes down label matchers and streams only matching chunks. However, if a service runs 3,000 Pods with 20 histogram buckets each (`60,000` raw bucket series), pulling all 60,000 series over gRPC from Thanos Sidecars every 30 seconds can saturate Thanos Query memory.

In that narrow case, **two-stage recording** shrinks fan-in bandwidth by orders of magnitude while remaining 100% mathematically exact:

- **Stage 1 (local on each shard, `rule-scope: local`):** Record strictly additive building blocks prefixed with `shard:` so nobody mistakes them for cluster totals:
  - `avg` decomposes into `sum` + `count`: `shard:namespace:pod_cpu_usage_seconds:sum` and `shard:namespace:pod_cpu_usage_seconds:count`.
  - `histogram_quantile` decomposes into per-bucket `sum by (..., le)`: `shard:namespace:http_request_duration_seconds_bucket:rate5m` (reducing 60,000 pod-bucket series to `N_shards * 20` series).
  - Error ratios decompose into numerator `sum` + denominator `sum`: `shard:namespace:http_errors:rate5m` and `shard:namespace:http_requests:rate5m`.
- **Stage 2 (global on `ThanosRuler`, `rule-scope: global`):** Sum across all `shard` values and apply the non-linear operator (`sum / sum` or `histogram_quantile(0.95, sum by (namespace, le) (...))`).

Two rules are non-negotiable for Pattern 2:

1. You **must** configure `shard: "$(SHARD)"` in `Prometheus.spec.externalLabels` and exclude `shard` from Thanos Query's `--query.replica-label` list, otherwise Stage-1 outputs from all shards collide and get deduplicated away.
2. Never attempt two-stage decomposition for `group_left` / `group_right` cross-target joins, `absent()`, or `topk()` / `bottomk()`. Those must evaluate directly over raw series in `ThanosRuler`.

## Pattern 3: Central Evaluation via `remote_write` and OneUptime

If you do not want to run and operate Thanos Query, Thanos Sidecars, Thanos Ruler, and object storage compaction in-cluster, Prometheus Operator's [sharding guide](https://prometheus-operator.dev/docs/platform/sharding/) points to the second architectural path: keep sharded `Prometheus` (or `PrometheusAgent`) lean as a scrape tier and stream raw samples via `remote_write` to a central observability backend that evaluates cluster-wide queries and alerts globally.

[OneUptime](https://oneuptime.com/docs/telemetry/compatible-endpoints) accepts Prometheus Remote Write 1.0 and 2.0 (snappy-compressed) natively at `https://oneuptime.com/telemetry/prometheus/api/v1/write` with a Bearer token or `x-oneuptime-token` header. When forwarding from a sharded `Prometheus`, drop any temporary local `shard:*` recording rules in `writeRelabelConfigs` so only clean raw series (and target-local series, if desired) land in the central store:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: k8s-remote-write
  namespace: monitoring
spec:
  version: v3.16.0
  shards: 3
  replicas: 2
  serviceAccountName: prometheus-k8s
  externalLabels:
    cluster: prod-us-east-1
    shard: "$(SHARD)"
  ruleSelector:
    matchLabels:
      rule-scope: local
  remoteWrite:
    - url: https://oneuptime.com/telemetry/prometheus/api/v1/write
      authorization:
        type: Bearer
        credentials:
          name: oneuptime-telemetry-key
          key: token
      writeRelabelConfigs:
        - sourceLabels: [__name__]
          regex: "shard:.*"
          action: drop
```

Once raw series from all shards arrive in OneUptime, every shard's targets live in one unified time-series dataset. You can run cluster-wide `avg`, `histogram_quantile`, `group_left` joins, and `absent()` queries directly in OneUptime's [PromQL query interface](https://oneuptime.com/docs/telemetry/promql) and attach SLO or missing-target alerts via [OneUptime Metrics Monitors](https://oneuptime.com/docs/monitor/metrics-monitor) without maintaining a separate in-cluster `ThanosRuler` StatefulSet. *(If you run `replicas: 2` per shard alongside `remote_write`, make sure your ingestion or query expressions account for `prometheus_replica` deduplication, or pair a single-replica scrape pool with federation; see [How to Expose Remote Write Metrics for Prometheus Federation](https://oneuptime.com/blog/post/2026-12-04-expose-remote-write-metrics-prometheus-federation/view) for pipeline design patterns.)*

## Auditing Existing `PrometheusRule` Manifests Before Enabling Sharding

Before you change `spec.shards` from `1` to `2` or higher, classify every existing recording and alerting rule in your cluster. Default `kube-prometheus-stack` installations ship dozens of rules that join `kube-state-metrics` with `cAdvisor` or compute namespace-level rollups.

```mermaid
flowchart TD
    START["Inspect each rule in PrometheusRule"] --> Q1{"Uses absent(), absent_over_time(), group_left, or group_right?"}
    Q1 -->|"Yes"| G1["CRITICAL: Move to rule-scope: global (ThanosRuler / OneUptime)"]
    Q1 -->|"No"| Q2{"Keeps instance, pod, or node in by (...)?"}
    Q2 -->|"Yes"| L1["SAFE: Keep on sharded Prometheus (rule-scope: local)"]
    Q2 -->|"No"| Q3{"Uses avg, histogram_quantile, ratio, topk, or stddev?"}
    Q3 -->|"Yes"| Q4{"High cardinality (10k+ raw series) AND decomposable to sum/count/le?"}
    Q4 -->|"Yes"| TS["Two-Stage: shard:* local (with shard external label) + global Stage 2"]
    Q4 -->|"No"| G2["Move to rule-scope: global (ThanosRuler / OneUptime)"]
    Q3 -->|"No (sum/count/min/max)"| Q5{"High cardinality fan-in?"}
    Q5 -->|"Yes"| TS
    Q5 -->|"No"| G2
```

### Automated `PrometheusRule` Sharding Audit Script

Save the script below as `audit_sharded_rules.py` to scan GitOps YAML manifests or live cluster rules (`kubectl get prometheusrule -A -o yaml | python3 audit_sharded_rules.py -`). It exits with code `1` if any sharding-unsafe rule is not yet labeled `rule-scope: global` (explicitly allowing strictly additive `shard:*` Stage-1 recording rules under `rule-scope: local`), making it easy to wire into CI as a pre-sharding gate.

```python
#!/usr/bin/env python3
"""Audit PrometheusRule manifests for rules unsafe to evaluate on sharded Prometheus."""
import re
import sys
import yaml

TARGET_LOCAL_LABELS = {"instance", "pod", "node", "exported_instance"}

ABSENT_RE = re.compile(r"\b(absent|absent_over_time)\s*\(")
JOIN_RE = re.compile(r"\b(group_left|group_right)\b", re.IGNORECASE)
HIST_QUANTILE_RE = re.compile(r"\bhistogram_quantile\s*\(")
RATIO_RE = re.compile(
    r"\)\s*/\s*(?:sum|count|avg|rate|increase|irate)\b", re.IGNORECASE
)

# Match PromQL aggregation operators with optional leading by/without clause:
#   avg by (namespace) (...)  OR  avg(...)
AGG_LEADING_RE = re.compile(
    r"\b(sum|count|min|max|avg|stddev|stdvar|topk|bottomk|quantile|count_values|limitk|limit_ratio)"
    r"(?:\s+(by|without)\s*\(([^)]*)\))?\s*\(",
    re.IGNORECASE,
)
TRAILING_BY_RE = re.compile(r"^\s*(by|without)\s*\(([^)]*)\)", re.IGNORECASE)
BY_CLAUSE_RE = re.compile(r"\b(by|without)\s*\(([^)]*)\)", re.IGNORECASE)

NON_DECOMPOSABLE_OPS = {
    "avg", "stddev", "stdvar", "topk", "bottomk",
    "quantile", "count_values", "limitk", "limit_ratio",
}
ADDITIVE_OPS = {"sum", "count", "min", "max"}


def strip_promql_comments_and_strings(expr: str) -> str:
    """Remove # line comments and blank out quoted string contents."""
    out = []
    i = 0
    n = len(expr)
    while i < n:
        ch = expr[i]
        if ch == "#":
            while i < n and expr[i] != "\n":
                i += 1
        elif ch in ('"', "'"):
            quote = ch
            out.append(quote)
            i += 1
            while i < n:
                if expr[i] == "\\" and i + 1 < n:
                    i += 2
                    continue
                if expr[i] == quote:
                    i += 1
                    break
                i += 1
            out.append(quote)
        elif ch == "`":
            out.append("`")
            i += 1
            while i < n and expr[i] != "`":
                i += 1
            if i < n:
                i += 1
            out.append("`")
        else:
            out.append(ch)
            i += 1
    return "".join(out)


def find_matching_paren(text: str, open_idx: int) -> int:
    depth = 0
    for idx in range(open_idx, len(text)):
        if text[idx] == "(":
            depth += 1
        elif text[idx] == ")":
            depth -= 1
            if depth == 0:
                return idx
    return -1


def is_target_local_clause(modifier: str, label_csv: str) -> bool:
    labels = {lbl.strip() for lbl in label_csv.split(",") if lbl.strip()}
    mod = modifier.lower()
    if mod == "by":
        return bool(labels & TARGET_LOCAL_LABELS)
    if mod == "without":
        return not bool(labels & TARGET_LOCAL_LABELS)
    return False


def classify_expr(expr: str):
    reasons = []
    severity = "SAFE_LOCAL"
    cleaned = strip_promql_comments_and_strings(expr)
    text = " ".join(cleaned.split())

    def escalate(level: str):
        nonlocal severity
        rank = {
            "SAFE_LOCAL": 0,
            "WARN_GLOBAL_OR_TWO_STAGE": 1,
            "HIGH_GLOBAL_OR_REWRITE": 2,
            "CRITICAL_GLOBAL": 3,
        }
        if rank[level] > rank[severity]:
            severity = level

    if ABSENT_RE.search(text):
        escalate("CRITICAL_GLOBAL")
        reasons.append("uses absent()/absent_over_time() -> false alerts on shards without matching targets")

    if JOIN_RE.search(text):
        escalate("CRITICAL_GLOBAL")
        reasons.append("uses group_left/group_right join -> empty results if joined targets hash to different shards")

    all_clauses = BY_CLAUSE_RE.findall(text)
    all_target_local = bool(all_clauses) and all(
        is_target_local_clause(m, csv) for m, csv in all_clauses
    )

    if HIST_QUANTILE_RE.search(text) and not all_target_local:
        escalate("HIGH_GLOBAL_OR_REWRITE")
        reasons.append("histogram_quantile() across targets -> move to ThanosRuler or pre-aggregate buckets with shard label")

    for match in AGG_LEADING_RE.finditer(text):
        op = match.group(1).lower()
        modifier = match.group(2)
        label_csv = match.group(3)
        if modifier:
            local = is_target_local_clause(modifier, label_csv)
            clause_desc = f"{modifier.lower()} ({label_csv.strip()})"
        else:
            close_idx = find_matching_paren(text, match.end() - 1)
            trailing = TRAILING_BY_RE.match(text[close_idx + 1:]) if close_idx != -1 else None
            if trailing:
                t_mod, t_csv = trailing.group(1), trailing.group(2)
                local = is_target_local_clause(t_mod, t_csv)
                clause_desc = f"{t_mod.lower()} ({t_csv.strip()})"
            else:
                local = False
                clause_desc = "no target-local grouping"

        if local:
            continue

        if op in NON_DECOMPOSABLE_OPS:
            escalate("HIGH_GLOBAL_OR_REWRITE")
            reasons.append(f"non-decomposable {op} ({clause_desc}) -> move to ThanosRuler or rewrite to two-stage primitives")
        elif op in ADDITIVE_OPS:
            escalate("WARN_GLOBAL_OR_TWO_STAGE")
            reasons.append(f"cluster-wide {op} ({clause_desc}) -> drops target labels; needs ThanosRuler or two-stage + shard label")

    if RATIO_RE.search(text) and not all_target_local:
        escalate("HIGH_GLOBAL_OR_REWRITE")
        reasons.append("ratio across aggregated expressions -> weighted denominator bias across shards")

    return severity, reasons


def iter_prometheusrules(docs):
    for doc in docs:
        if not isinstance(doc, dict):
            continue
        kind = doc.get("kind")
        if kind in ("List", "PrometheusRuleList"):
            for item in doc.get("items") or []:
                if isinstance(item, dict) and item.get("kind") == "PrometheusRule":
                    yield item
        elif kind == "PrometheusRule":
            yield doc


def main():
    if len(sys.argv) < 2:
        print("Usage: audit_sharded_rules.py <file.yaml|- (stdin)> [...]", file=sys.stderr)
        sys.exit(2)

    findings = []
    for path in sys.argv[1:]:
        try:
            stream = sys.stdin if path == "-" else open(path, "r", encoding="utf-8")
            try:
                docs = list(yaml.safe_load_all(stream))
            finally:
                if path != "-":
                    stream.close()
        except (OSError, yaml.YAMLError) as exc:
            print(f"Error reading {path}: {exc}", file=sys.stderr)
            sys.exit(2)

        for pr in iter_prometheusrules(docs):
            meta = pr.get("metadata") or {}
            ns = meta.get("namespace", "default")
            name = meta.get("name", "<unnamed>")
            scope = (meta.get("labels") or {}).get("rule-scope", "unset")
            spec = pr.get("spec") or {}
            for group in spec.get("groups") or []:
                if not isinstance(group, dict):
                    continue
                gname = group.get("name", "<group>")
                for rule in group.get("rules") or []:
                    if not isinstance(rule, dict):
                        continue
                    rname = rule.get("record") or rule.get("alert") or "<unnamed>"
                    rtype = "record" if "record" in rule else "alert"
                    expr = str(rule.get("expr", ""))
                    sev, reasons = classify_expr(expr)
                    if (
                        sev == "WARN_GLOBAL_OR_TWO_STAGE"
                        and rtype == "record"
                        and rname.startswith("shard:")
                        and scope == "local"
                    ):
                        sev = "STAGE1_LOCAL"
                        reasons = [
                            "Stage-1 additive shard:* rollup on rule-scope=local (requires shard: \"$(SHARD)\" external label)"
                        ]
                    findings.append((sev, ns, name, scope, gname, rtype, rname, reasons))

    order = {
        "CRITICAL_GLOBAL": 0,
        "HIGH_GLOBAL_OR_REWRITE": 1,
        "WARN_GLOBAL_OR_TWO_STAGE": 2,
        "STAGE1_LOCAL": 3,
        "SAFE_LOCAL": 4,
    }
    findings.sort(key=lambda r: (order[r[0]], r[1], r[2], r[6]))

    unsafe = 0
    for sev, ns, name, scope, gname, rtype, rname, reasons in findings:
        if sev not in ("SAFE_LOCAL", "STAGE1_LOCAL") and scope != "global":
            unsafe += 1
        tag = f"[{sev}]"
        print(f"{tag:26} {ns}/{name} (rule-scope={scope}) :: {gname} :: {rtype}:{rname}")
        for reason in reasons:
            print(f"    -> {reason}")

    print(f"\nAudited {len(findings)} rule(s); {unsafe} unsafe rule(s) not yet labeled rule-scope=global.")
    sys.exit(1 if unsafe > 0 else 0)


if __name__ == "__main__":
    main()
```

Running `python3 audit_sharded_rules.py sample_existing_rules.yaml` against a mixed legacy `PrometheusRule` flags every unsafe rule while passing target-local expressions cleanly:

```text
[CRITICAL_GLOBAL]          monitoring/legacy-checkout-rules (rule-scope=unset) :: checkout_legacy :: alert:PaymentsApiMissing
    -> uses absent()/absent_over_time() -> false alerts on shards without matching targets
[CRITICAL_GLOBAL]          monitoring/legacy-checkout-rules (rule-scope=unset) :: checkout_legacy :: record:namespace_owner:container_cpu_usage_seconds:rate5m
    -> uses group_left/group_right join -> empty results if joined targets hash to different shards
    -> cluster-wide sum (by (namespace, owner_name)) -> drops target labels; needs ThanosRuler or two-stage + shard label
[HIGH_GLOBAL_OR_REWRITE]   monitoring/legacy-checkout-rules (rule-scope=unset) :: checkout_legacy :: record:namespace:http_request_duration_seconds:p95
    -> histogram_quantile() across targets -> move to ThanosRuler or pre-aggregate buckets with shard label
    -> cluster-wide sum (by (namespace, le)) -> drops target labels; needs ThanosRuler or two-stage + shard label
[HIGH_GLOBAL_OR_REWRITE]   monitoring/legacy-checkout-rules (rule-scope=unset) :: checkout_legacy :: record:namespace:pod_cpu_usage_seconds:avg
    -> non-decomposable avg (by (namespace)) -> move to ThanosRuler or rewrite to two-stage primitives
[WARN_GLOBAL_OR_TWO_STAGE] monitoring/legacy-checkout-rules (rule-scope=unset) :: checkout_legacy :: record:namespace:http_requests:rate5m
    -> cluster-wide sum (by (namespace)) -> drops target labels; needs ThanosRuler or two-stage + shard label
[SAFE_LOCAL]               monitoring/legacy-checkout-rules (rule-scope=unset) :: checkout_legacy :: record:instance:node_cpu_utilisation:rate5m
[SAFE_LOCAL]               monitoring/legacy-checkout-rules (rule-scope=unset) :: checkout_legacy :: record:pod:http_requests:rate5m

Audited 7 rule(s); 5 unsafe rule(s) not yet labeled rule-scope=global.
```

## Safe Migration Checklist Before Raising `spec.shards`

Never increase `spec.shards` and move recording rules in the same change. Follow this staged rollout while `spec.shards` is still `1` so you can compare old and new outputs side by side:

| Rollout Phase | Concrete Action | Verification Gate Before Proceeding |
| --- | --- | --- |
| 1. Inventory and classify | Run `kubectl get prometheusrule -A -o yaml \| python3 audit_sharded_rules.py -` and split mixed `PrometheusRule` resources into `rule-scope: local` and `rule-scope: global`. | Every rule with `absent()`, `group_left`/`group_right`, `avg`, `histogram_quantile`, or cluster-wide `sum`/`count` lives in a `rule-scope: global` manifest. |
| 2. Deploy global tier at `shards: 1` | Enable Thanos sidecars on `Prometheus`, deploy `Thanos Query` with both `--query.replica-label=prometheus_replica` and `thanos_ruler_replica`, and deploy `ThanosRuler` selecting `rule-scope: global`. | Check `kubectl get thanosruler` shows `READY == REPLICAS` and `Thanos Query` `/stores` UI lists both Prometheus sidecars and `ThanosRuler` StoreAPIs. |
| 3. Shadow-verify outputs | Temporarily keep both `Prometheus` and `ThanosRuler` evaluating global rules (or compare recorded series in Thanos Query using `prometheus` vs `thanos_ruler_replica` labels) while `shards: 1`. | Diff values match within scrape jitter, `prometheus_rule_evaluation_failures_total{job="thanos-ruler"} == 0`, and no `PrometheusRule` resources were rejected (see [How to Troubleshoot Rejected PrometheusRule Resources with Events and Config Checks](https://oneuptime.com/blog/post/2026-12-03-troubleshoot-rejected-prometheusrule-events-config/view)). |
| 4. Lock `Prometheus` to `rule-scope: local` | Set `Prometheus.spec.ruleSelector.matchLabels.rule-scope: local`, add `shard: "$(SHARD)"` to `spec.externalLabels` if using two-stage `shard:*` rules, and deploy `ThanosRuler` self-monitoring alerts on `Prometheus`. | Confirm `/api/v1/rules` on Prometheus contains only `rule-scope: local` groups and `/api/v1/rules` on `ThanosRuler` contains all `rule-scope: global` groups. |
| 5. Scale `spec.shards` > 1 | Raise `spec.shards` (for example, `1` -> `3`), ensuring enough node capacity for `shards * replicas` Pods and PVCs. | Verify `count by (shard) (up)` shows targets split across shards `0..N-1`, Stage-1 `shard:*` metrics emit `N` distinct `shard` series in Thanos Query, and global `avg`/`p95`/`group_left` rules show no step discontinuity at the cutover timestamp. |
| 6. Enforce in CI | Add `audit_sharded_rules.py` to your GitOps pull-request pipeline for all `PrometheusRule` changes. | New PRs adding cluster-wide rules without `rule-scope: global` fail CI before merge. |

Sharding Prometheus scales scrape throughput horizontally, but it turns every Prometheus StatefulSet into a partial observer. Keep target-local math on the shards, stamp shards explicitly when using two-stage additive rollups, and move every cross-target join, quantile, average, and `absent()` alert to a global evaluation tier such as `ThanosRuler` or OneUptime before you ever raise `spec.shards` above `1`.
