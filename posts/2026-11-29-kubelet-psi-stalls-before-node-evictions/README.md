# How to Use Kubelet PSI Metrics to Detect CPU, Memory, and I/O Stalls Before Node Evictions

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Prometheus, Monitoring, Linux, Troubleshooting

Description: Collect kubelet PSI statistics, query CPU, memory, and I/O stall time, and correlate sustained contention with the separate signals that drive node-pressure eviction.

---

A node can make an application slow while its memory and disk capacity still look acceptable. Pressure Stall Information (PSI) measures time lost waiting for resources, making it useful for investigating that gap. Sustained stalls can give you time to reduce contention before capacity thresholds are crossed, but they do not guarantee advance warning of an eviction.

This workflow targets Kubernetes 1.36 on Linux. `KubeletPSI` became stable and locked on in 1.36; it was beta and enabled by default in 1.34. The versioned [feature definitions](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go) establish those boundaries.

## Confirm that the node exposes PSI

Kubelet PSI requires cgroup v2 and a Linux kernel with PSI support: kernel 4.20 or newer, `CONFIG_PSI=y`, and PSI enabled at boot. Some distributions require `psi=1`. The kubelet publishes data through its Summary API and `/metrics/cadvisor`; see the [Kubernetes PSI prerequisites](https://v1-36.docs.kubernetes.io/docs/reference/instrumentation/understand-psi-metrics/).

With credentials authorized to read these node endpoints, replace the node name and save both responses:

```bash
NODE=worker-01
kubectl get --raw "/api/v1/nodes/${NODE}/proxy/stats/summary" > summary.json
kubectl get --raw "/api/v1/nodes/${NODE}/proxy/metrics/cadvisor" > cadvisor.prom
awk '/^container_pressure_/ {print; if (++count == 12) exit}' cadvisor.prom
```

A forbidden response is an authorization problem. A successful response without PSI needs a separate check of the node's kernel, cgroup mode, kubelet version, and statistics provider. Missing telemetry is not zero pressure. If the endpoint contains the counters but Prometheus does not, inspect the scrape target and metric relabeling rules.

## Read the snapshot without confusing percentages and counters

Extract the node's three resources with `jq`:

```bash
jq '.node | ["cpu", "memory", "io"][] as $resource |
  {resource: $resource,
   some: (.[$resource].psi.some | if . == null then null else {avg10, avg60, avg300} end),
   full: (.[$resource].psi.full | if . == null then null else {avg10, avg60, avg300} end)}' summary.json
```

`some` means at least one task was stalled. `full` means all non-idle tasks in the measured scope were stalled simultaneously. Full time is a subset of some time: do not add them. The averages are percentages over short, medium, and longer horizons; `avg10: 12.5` already means 12.5%, not 0.125%. These queries use the percentage averages rather than assuming a unit for raw Summary API totals.

At the system level, CPU `full` is undefined and reported as zero for compatibility. Use CPU `some` for the node trend; a zero CPU `full` value does not establish healthy scheduling. Cgroup-level CPU measurements have a different scope. These distinctions come from the [kernel PSI interface](https://docs.kernel.org/accounting/psi.html).

## Graph time lost to each resource

The Prometheus counters use `waiting` for `some` and `stalled` for `full`. Their units are seconds, as implemented by the [cAdvisor exporter used by Kubernetes 1.36](https://github.com/google/cadvisor/blob/v0.56.2/metrics/prometheus.go). Use `rate()` to turn each counter into stall seconds per second, then multiply by 100 for a percentage.

Run these as separate queries. Replace `job="kubelet"` with the job that scrapes your kubelet's cAdvisor endpoint, and verify that `id="/"` identifies the root cgroup in your returned metrics. Add a cluster selector when needed.

```promql
100 * rate(container_pressure_cpu_waiting_seconds_total{job="kubelet", id="/"}[5m])
```

```promql
100 * rate(container_pressure_memory_waiting_seconds_total{job="kubelet", id="/"}[5m])
```

```promql
100 * rate(container_pressure_io_waiting_seconds_total{job="kubelet", id="/"}[5m])
```

For example, a steady increase of 60 stall seconds over 300 elapsed seconds produces 20%. This is the share of time affected by stalls, not CPU utilization, a count of blocked tasks, or the percentage of memory consumed. [Prometheus `rate()`](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate) handles counter resets and extrapolates over its window. Keep the instance labels so nodes remain separate, and avoid summing root, pod, and container series: those scopes overlap.

For memory and I/O, the corresponding `stalled_seconds_total` series can show more severe loss of progress. A five-minute graph smooths short incidents, so compare it with the Summary API's shorter averages and application latency.

## Find affected containers

After identifying a node with elevated memory pressure, inspect its container snapshots:

```bash
jq '[.pods[]? as $pod | $pod.containers[]? |
  select(.memory.psi.some.avg10 != null) |
  {namespace: $pod.podRef.namespace, pod: $pod.podRef.name,
   container: .name, memory_some_avg10: .memory.psi.some.avg10,
   memory_full_avg10: .memory.psi.full.avg10}] |
  sort_by(.memory_some_avg10) | reverse | .[:10]' summary.json
```

Substitute `cpu` or `io` when investigating those resources. This ranks containers experiencing stalls; it does not prove which workload caused contention. A storage-heavy neighbor can delay another application's reads. Compare the affected containers with workload changes, CPU throttling, memory reclaim, storage latency, and request latency before changing limits or moving workloads.

## Alert on sustained contention, then check eviction risk

This ordinary Prometheus rule is an illustrative starting point, saved as `psi.rules.yml`. A 20% threshold for ten minutes needs calibration against your workload's normal behavior and latency objectives.

```yaml
groups:
  - name: kubelet-psi
    rules:
      - alert: NodeMemoryStallsSustained
        expr: rate(container_pressure_memory_waiting_seconds_total{job="kubelet", id="/"}[5m]) > 0.20
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Sustained memory stalls on {{ $labels.instance }}"
          description: "Check workload latency, reclaim activity, and memory headroom."
```

```bash
promtool check rules psi.rules.yml
kubectl describe node "$NODE"
```

Load the rule through your existing Prometheus configuration process. Monitor scrape health separately: this expression returns no result when its input series is absent, so missing data will not trigger this contention alert.

PSI is not a kubelet eviction signal. The [eviction mechanism](https://v1-36.docs.kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/) evaluates available memory, filesystem space and inodes, and available PIDs against configured thresholds. There is no CPU-PSI eviction threshold. Check the node's conditions and events, its effective eviction settings, and the corresponding availability metrics. High I/O PSI does not mean a filesystem is nearly full; high memory PSI does not prove `MemoryPressure` is already set.

Use the evidence to choose an action: reduce batch concurrency, restore storage performance, or add capacity when contention and workload impact justify it. A sudden allocation burst can still cause disruption without a long PSI warning period. Keep eviction and application alerts alongside the stall graphs.

The shell syntax, snapshot queries, PromQL calculations, counter-reset behavior, and alert timing were checked locally with synthetic data using jq 1.7.1 and promtool 3.16.0. No live kubelet scrape, Linux pressure workload, rule deployment, or eviction was exercised.
