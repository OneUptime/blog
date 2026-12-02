# Estimate Container Runtime from Last-Seen Observations

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, PromQL, Docker, Monitoring

Description: Use container_last_seen to measure an observed visibility span, test gaps and repeated timestamps, and avoid treating scrape counts as exact container runtime.

With only `container_last_seen`, you can measure the span between observed timestamp values. Treat that as a rough runtime estimate only when you have independently established that one continuously running container corresponds to those observations. The metric alone cannot establish exact uptime.

Start with this two-minute diagnostic:

```promql
max_over_time(container_last_seen{job="cadvisor",id=~"/docker/.+"}[2m])
- min_over_time(container_last_seen{job="cadvisor",id=~"/docker/.+"}[2m])
```

The result is seconds between the largest and smallest timestamp values for each series. The `/docker/...` IDs are this example's selection convention, not a universal cAdvisor label format. Replace the selector with verified container identities from your environment; avoid accidentally including parent or root cgroups.

Label the panel **Observed last-seen span**, rather than presenting it as an exact runtime counter. Keep the full identity, including the source instance and container ID, through the calculation.

## Understand which clock produced the value

cAdvisor documents `container_last_seen` as a gauge describing when the exporter saw a container. In the examined **cAdvisor 0.61.1** implementation, both its value and sample timestamp are generated from the exporter's current clock. The value uses Unix seconds. CPU measurements, by contrast, use the timestamp associated with the collected statistics. A fresh `container_last_seen` therefore does not prove that resource statistics are fresh or that an application process is healthy. [Metric catalog](https://github.com/google/cadvisor/blob/v0.61.1/docs/storage/prometheus.md), [exporter implementation](https://github.com/google/cadvisor/blob/v0.61.1/lib/metrics/prometheus.go)

```mermaid
flowchart LR
  C["Available container information"] --> E["Exporter includes container"]
  N["Exporter clock now"] --> L["container_last_seen value"]
  E --> L
  C --> S["CPU statistics<br/>Their collection timestamp"]
  L --> P["Prometheus stores observation"]
  S --> P
```

This distinction matters even when scraping succeeds. For resource freshness and collection cadence, see [cAdvisor housekeeping versus scrape intervals](https://oneuptime.com/blog/post/2026-11-20-tune-cadvisor-housekeeping-prometheus-scrape-intervals/view).

## Read the span alongside its evidence

Count the stored samples and timestamp-value changes over the same window:

```promql
count_over_time(container_last_seen{job="cadvisor",id=~"/docker/.+"}[2m])
```

```promql
changes(container_last_seen{job="cadvisor",id=~"/docker/.+"}[2m])
```

`count_over_time` counts samples; `changes` counts value changes. Neither counts container starts or establishes continuous execution. [Prometheus function definitions](https://prometheus.io/docs/prometheus/latest/querying/functions/)

At `12:02`, consider these inputs:

| Input pattern | Stored samples in window | Timestamp span | Value changes |
|---|---:|---:|---:|
| Regular observations every 15 seconds | 8 | 105 seconds | 7 |
| Only observations at 12:00:15 and 12:02 | 2 | 105 seconds | 1 |
| Eight repetitions of the 12:00:15 value | 8 | 0 seconds | 0 |
| One observation at 12:01 | 1 | 0 seconds | 0 |
| No observations | absent | absent | absent |

The regular row starts at `12:00:15` because `[2m]` evaluated at `12:02` selects `(12:00, 12:02]`: the left boundary is excluded. It does not establish when the container started. A container observed for only the last part of a larger window has the same limitation. [Range-selector boundaries](https://prometheus.io/docs/prometheus/latest/querying/basics/#range-vector-selectors)

```mermaid
flowchart LR
  F["First value<br/>12:00:15"] --> A["Regular observations"]
  F --> B["Long observation gap"]
  A --> L["Last value<br/>12:02"]
  B --> L
  L --> D["Both timestamp spans<br/>105 seconds"]
  D --> U["Gap cause and process state<br/>Need separate evidence"]
```

The frozen row is a synthetic control for repeated old values, such as replayed telemetry. It does not reproduce a native cAdvisor export: the examined exporter normally generates a new current-time value. Same-second repeats can also be legitimate because this gauge uses whole Unix seconds.

Multiplying sample count by a presumed 15-second scrape interval would assign 120 seconds to the frozen row and 30 seconds to the gap row. That calculation assigns time to samples; it does not measure what happened between them. Changing cadence, missed scrapes, and repeated values change its meaning.

A zero span means all selected values were equal, including the single-sample case. It does **not** mean zero runtime. An absent result is different again; do not fill it with zero and call the container stopped.

## Keep timestamp age separate from runtime

This query measures the age of the latest selected exporter timestamp:

```promql
time() - container_last_seen{job="cadvisor",id=~"/docker/.+"}
```

At `12:02`, the frozen row is 105 seconds old. The regular and gap rows both have age zero, despite very different historical coverage. An instant selector can reuse an older sample within the lookback interval, unless staleness removes the series; a returned value is not necessarily a new observation at query time. [Lookback and staleness](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness)

Clock skew can produce a negative age. Clock steps or replayed old values can also make the maximum-minus-minimum span misleading. The `[2m]` selector constrains stored sample timestamps, not the timestamp values inside those samples. Those values are not guaranteed to fit inside a two-minute interval. Investigate implausible results instead of clipping them into an apparently valid duration.

## Test the calculation without a live cluster

The following fixture was evaluated with **Prometheus 3.16.0 `promtool`** from the [official release](https://github.com/prometheus/prometheus/releases/tag/v3.16.0). Save it as `container-seen.test.yml`. Underscores represent missing samples; the test intentionally keeps those separate from zero-valued results. [Rule-testing format](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)

```yaml
rule_files: []
evaluation_interval: 15s
tests:
- start_timestamp: '2026-12-02T12:00:00Z'
  interval: 15s
  input_series:
  - series: 'container_last_seen{job="cadvisor",instance="node-a:8080",name="app",id="/docker/steady"}'
    values: '1796212800+15x8'
  - series: 'container_last_seen{job="cadvisor",instance="node-a:8080",name="app",id="/docker/gap"}'
    values: '_ 1796212815 _x6 1796212920'
  - series: 'container_last_seen{job="cadvisor",instance="node-a:8080",name="app",id="/docker/frozen"}'
    values: '_ 1796212815x7'
  - series: 'container_last_seen{job="cadvisor",instance="node-a:8080",name="app",id="/docker/single"}'
    values: '_x4 1796212860 _x4'
  - series: 'container_last_seen{job="cadvisor",instance="node-a:8080",name="app",id="/docker/absent"}'
    values: '_x9'
  promql_expr_test:
  - expr: |
      max_over_time(container_last_seen{job="cadvisor",id=~"/docker/.+"}[2m])
      - min_over_time(container_last_seen{job="cadvisor",id=~"/docker/.+"}[2m])
    eval_time: 2m
    exp_samples:
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/steady"}'
      value: 105
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/gap"}'
      value: 105
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/frozen"}'
      value: 0
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/single"}'
      value: 0
  - expr: count_over_time(container_last_seen{job="cadvisor",id=~"/docker/.+"}[2m])
    eval_time: 2m
    exp_samples:
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/steady"}'
      value: 8
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/gap"}'
      value: 2
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/frozen"}'
      value: 8
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/single"}'
      value: 1
  - expr: changes(container_last_seen{job="cadvisor",id=~"/docker/.+"}[2m])
    eval_time: 2m
    exp_samples:
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/steady"}'
      value: 7
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/gap"}'
      value: 1
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/frozen"}'
      value: 0
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/single"}'
      value: 0
  - expr: time() - container_last_seen{job="cadvisor",id=~"/docker/.+"}
    eval_time: 2m
    exp_samples:
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/steady"}'
      value: 0
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/gap"}'
      value: 0
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/frozen"}'
      value: 105
    - labels: '{job="cadvisor",instance="node-a:8080",name="app",id="/docker/single"}'
      value: 60
```

Run:

```bash
promtool test rules container-seen.test.yml
```

The four expression tests assert every output label and value, including the absence of `/docker/absent`. Additional local controls covered partial windows, replacement IDs sharing a name, separate source hosts, old and future timestamp values, and exact window boundaries. Incorrect expected durations, a fabricated zero for missing data, and a removed container ID all failed validation.

## Decide when stronger lifecycle evidence is required

If observation timestamps are trustworthy and one series corresponds to one uninterrupted run, the span approximates the **observed portion** of that run. It still excludes unknown time before the first observation and after the last. A collection outage does not reveal whether the container continued running, and a lifetime entirely between scrapes leaves no samples to query.

Preserving the container ID prevents replacements from being silently merged by a shared application name. It does not solve every restart: Docker can start an existing stopped container again. Retain lifecycle boundaries when distinguishing those runs matters. [Docker start behavior](https://docs.docker.com/reference/cli/docker/container/start/)

For billing, exact execution duration, or downtime accounting, retain authoritative lifecycle events and define how restarts and pauses are treated. The checks here validate PromQL on synthetic observations and review cAdvisor source; they do not measure a real container lifecycle or prove production collection completeness.
