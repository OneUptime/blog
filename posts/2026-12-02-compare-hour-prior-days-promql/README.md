# Compare the Current Hour with Previous Days in PromQL

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Compare a rolling hour of request traffic with matching hours from previous days, preserving daily identity and making missing history explicit in PromQL.

To compare current traffic with the usual traffic at this time of day, calculate a request rate for each historical hour, then average those daily results. Keep the windows separate so overnight traffic does not enter a daytime baseline.

This example compares the last hour with the matching hours **one, two, and three days earlier**. It requires a usable result from all three historical windows before publishing a baseline. The rules and tests below run with **Prometheus 3.16.0 `promtool`**, available in the [official release](https://github.com/prometheus/prometheus/releases/tag/v3.16.0).

## Define the hour being compared

At evaluation time `14:37`, `[1h]` selects `(13:37, 14:37]`. Adding `offset 1d` moves that window back 24 hours. It does not select yesterday's entire day or automatically round to a clock hour. Prometheus range selectors exclude the left boundary and include the right boundary. Its duration `1d` means 24 hours, independent of daylight saving time. [Prometheus querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/#range-vector-selectors)

```mermaid
flowchart LR
  D3["Three days earlier<br/>13:37 to 14:37"] --> R3["One hourly rate"]
  D2["Two days earlier<br/>13:37 to 14:37"] --> R2["One hourly rate"]
  D1["Yesterday<br/>13:37 to 14:37"] --> R1["One hourly rate"]
  R3 --> B["Mean of three daily rates"]
  R2 --> B
  R1 --> B
  N["Today<br/>13:37 to 14:37"] --> C["Current hourly rate"]
  B --> X["Compare at 14:37 UTC"]
  C --> X
```

The diagram uses UTC. For the completed clock hour `13:00–14:00`, evaluate the underlying queries at `14:00`; changing a dashboard's display timezone does not change the range expression. If you require matching *local* hours across a DST change, use explicitly calculated calendar boundaries; see [calendar-aware Prometheus aggregation](https://oneuptime.com/blog/post/2026-09-23-aggregate-prometheus-calendar-day-timezone-boundaries/view).

## Give each historical day an identity

Assume `http_requests_total` is a counter with populated `cluster` and `service` labels, and `job="api"` selects the intended workload. Instances are contributors to each service total. Preserve additional identity labels, such as a tenant, throughout the rules if your services need them.

Use `rate()` on each counter before summing instances so resets can be handled per series. The resulting value is requests per second averaged over an hour. For estimated hourly request counts, use `increase(...[1h])` consistently instead; it is equivalent to the rate multiplied by 3,600. Both functions extrapolate, so these are not exact event-ledger counts. [Counter functions](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate)

Save this as `hour-baseline.rules.yml`:

```yaml
groups:
- name: same-hour-baseline
  interval: 1m
  rules:
  - record: service:http_requests:rate1h
    expr: sum by (cluster, service) (rate(http_requests_total{job="api"}[1h]))
  - record: service:http_requests:prior_rate1h
    expr: |
      label_replace(
        sum by (cluster, service) (rate(http_requests_total{job="api"}[1h] offset 1d)),
        "baseline_day", "1d", "", ""
      )
      or
      label_replace(
        sum by (cluster, service) (rate(http_requests_total{job="api"}[1h] offset 2d)),
        "baseline_day", "2d", "", ""
      )
      or
      label_replace(
        sum by (cluster, service) (rate(http_requests_total{job="api"}[1h] offset 3d)),
        "baseline_day", "3d", "", ""
      )
  - record: service:http_requests:history_days
    expr: count by (cluster, service) (service:http_requests:prior_rate1h)
  - record: service:http_requests:baseline_rate1h
    expr: |
      avg by (cluster, service) (service:http_requests:prior_rate1h)
      and on (cluster, service)
      (service:http_requests:history_days == 3)
  - record: service:http_requests:change_percent
    expr: |
      100 * (
        service:http_requests:rate1h
        / on (cluster, service) (service:http_requests:baseline_rate1h > 0)
        - 1
      )
```

`label_replace` adds a constant `baseline_day` label to each historical result. Its empty source and regex match the absent source label. The `or` union can then retain all three label sets. Without that extra label, equal service identities collide and the left-hand result wins; `or` does not concatenate duplicate identities. [Label replacement](https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace), [set operators](https://prometheus.io/docs/prometheus/latest/querying/operators/#logical-set-binary-operators)

Keep these dependent rules in one group: Prometheus evaluates them sequentially with a common evaluation timestamp. The one-minute interval refreshes the rolling comparison every minute; it does not change the one-hour measurement window. After testing, load the file through your Prometheus configuration's `rule_files`. [Recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)

```mermaid
flowchart TD
  A["Daily results<br/>cluster + service + baseline_day"] --> C["Count usable days<br/>by cluster + service"]
  A --> M["Average daily rates<br/>by cluster + service"]
  C --> G{"Exactly three days?"}
  M --> G
  G -->|Yes| B["Publish baseline"]
  G -->|No| N["Baseline absent<br/>inspect history_days"]
  B --> P{"Baseline greater than zero?"}
  P -->|Yes| R["Compare current rate<br/>with matching cluster + service"]
  P -->|No| Z["Keep zero baseline visible<br/>percentage absent"]
```

## Choose the missing-history policy deliberately

Here is the intended behavior:

| Service | Yesterday | Two days ago | Three days ago | Current | Baseline | Change |
|---|---:|---:|---:|---:|---:|---:|
| checkout | 20 | 30 | 10 | 100 | 20 | +400% |
| new | 10 | 20 | missing | 30 | absent | absent |
| quiet | 5 | 5 | 5 | 0 | 5 | −100% |
| zero | 0 | 0 | 0 | 10 | 0 | absent |

Rates are requests per second. The mean gives each historical day equal weight. For a different question, such as average request latency across those windows, combine duration sums and request counts before dividing; averaging daily latency means gives each day equal weight regardless of its request volume. See [weighted averages in PromQL](https://oneuptime.com/blog/post/2026-09-23-weighted-average-promql-sum-count-metrics/view).

`history_days` counts **usable service/day aggregates**, not complete scrape coverage. A rate can exist with sparse samples, and a service aggregate can exist while an expected instance is missing. Three results do not prove three fully observed hours. Monitor collection coverage separately. If none of the daily aggregates exists, the count result is also absent, rather than zero. [Pinned rate implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/promql/functions.go)

The `== 3` comparison filters the baseline. Removing that requirement would average only available days, which is a different policy. Do not fill missing days with zero unless zero is actually known. Likewise, `baseline_rate1h > 0` filters the percentage's denominator without changing positive values to `1`; adding `bool` would change that meaning. [Comparison and aggregation semantics](https://prometheus.io/docs/prometheus/latest/querying/operators/)

## Verify the windows and labels offline

Save this as `hour-baseline.test.yml` beside the rules. The fixture uses 30-minute samples and intentional gaps to make the selected windows inspectable. At `73h`, the four windows end at `73h`, `49h`, `25h`, and `1h`. `_x46` represents 46 missing samples. This is a calculation test, not an example production scrape schedule. [Prometheus rule-testing format](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)

```yaml
rule_files:
- hour-baseline.rules.yml
evaluation_interval: 1m
tests:
- interval: 30m
  input_series:
  - series: 'http_requests_total{job="api",cluster="prod",service="checkout",instance="a"}'
    values: '989200 1000000 1010800 _x46 1000000 1032400 _x46 1000000 1021600 _x46 1000000 1108000'
  - series: 'http_requests_total{job="api",cluster="prod",service="checkout",instance="b"}'
    values: '992800 1000000 1007200 _x46 1000000 1021600 _x46 1000000 1014400 _x46 1000000 1072000'
  - series: 'http_requests_total{job="api",cluster="prod",service="new",instance="a"}'
    values: '_x49 1000000 1036000 _x46 1000000 1018000 _x46 1000000 1054000'
  promql_expr_test:
  - expr: service:http_requests:rate1h
    eval_time: 73h
    exp_samples:
    - labels: 'service:http_requests:rate1h{cluster="prod",service="checkout"}'
      value: 100
    - labels: 'service:http_requests:rate1h{cluster="prod",service="new"}'
      value: 30
  - expr: service:http_requests:prior_rate1h
    eval_time: 73h
    exp_samples:
    - labels: 'service:http_requests:prior_rate1h{cluster="prod",service="checkout",baseline_day="1d"}'
      value: 20
    - labels: 'service:http_requests:prior_rate1h{cluster="prod",service="checkout",baseline_day="2d"}'
      value: 30
    - labels: 'service:http_requests:prior_rate1h{cluster="prod",service="checkout",baseline_day="3d"}'
      value: 10
    - labels: 'service:http_requests:prior_rate1h{cluster="prod",service="new",baseline_day="1d"}'
      value: 10
    - labels: 'service:http_requests:prior_rate1h{cluster="prod",service="new",baseline_day="2d"}'
      value: 20
  - expr: service:http_requests:history_days
    eval_time: 73h
    exp_samples:
    - labels: 'service:http_requests:history_days{cluster="prod",service="checkout"}'
      value: 3
    - labels: 'service:http_requests:history_days{cluster="prod",service="new"}'
      value: 2
  - expr: service:http_requests:baseline_rate1h
    eval_time: 73h
    exp_samples:
    - labels: 'service:http_requests:baseline_rate1h{cluster="prod",service="checkout"}'
      value: 20
  - expr: service:http_requests:change_percent
    eval_time: 73h
    exp_samples:
    - labels: 'service:http_requests:change_percent{cluster="prod",service="checkout"}'
      value: 400
```

Run the checks from that directory:

```bash
promtool check rules hour-baseline.rules.yml
promtool test rules hour-baseline.test.yml
```

The assertions check every historical day label, both instance contributions, the coverage count, and the final comparison. The `new` service must remain present in current traffic while being absent from the baseline and percentage. Additional local tests verified separate clusters, measured zeros, and the left-open range boundary. Intentionally wrong values, missing day labels, and a fabricated baseline for the new service all failed validation.

These tests validate PromQL evaluation with synthetic counters. They do not establish scrape completeness, validate a dashboard timezone configuration, or demonstrate production query cost. In the dashboard, show current rate, baseline, and `history_days` together so an absent comparison has an explanation.
