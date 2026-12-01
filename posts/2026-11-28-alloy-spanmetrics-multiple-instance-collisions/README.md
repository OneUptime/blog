# How to Avoid Span-Metric Counter Collisions Across Multiple Grafana Alloy Instances

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Span Metrics, Prometheus, Troubleshooting

Description: Preserve a distinct identity for each Alloy span-metric writer, aggregate rates correctly, and distinguish counter collisions from duplicated span ingestion.

Two Alloy instances can receive different spans for the same application and independently produce cumulative counters with identical metric labels. If both counters arrive as one backend series, their values can interleave: 100, 40, 105, 43. A graph may interpret the decreases as resets, and a backend may reject conflicting samples.

The problem is metric ownership. OpenTelemetry's [single-writer principle](https://opentelemetry.io/docs/specs/otel/metrics/data-model/#single-writer) requires a metric stream to have one writer. Independent accumulators need distinct identities before a backend or query combines their results.

## Distinguish collision from duplicated input

Consider two different arrangements:

| Span delivery | Collector output | Result |
| --- | --- | --- |
| Each span reaches A or B once | A and B share series identity | Independent counters collide |
| Each span reaches both A and B | A and B have distinct identities | Counters are valid but their sum double-counts spans |

A collector label fixes the first condition. It does not deduplicate the second. Inspect receiver outputs, gateway fanout, and application exporters before assuming that replicas receive disjoint traffic. A trace appearing once in the trace UI does not prove that a span-metric connector counted it once.

## Enable the instance dimension in current Alloy

Alloy 1.22 provides `include_collector_instance_id`. The [component reference](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.connector.spanmetrics/) documents that it defaults to `false`; enable it for independent connector instances writing otherwise identical series to the same backend.

```alloy
otelcol.receiver.otlp "application" {
  grpc {
    endpoint = "127.0.0.1:4317"
  }
  output {
    traces = [otelcol.connector.spanmetrics.requests.input]
  }
}

otelcol.connector.spanmetrics "requests" {
  include_collector_instance_id = true
  aggregation_temporality      = "CUMULATIVE"
  metrics_flush_interval       = "15s"

  histogram {
    unit = "s"
    explicit {
      buckets = ["10ms", "50ms", "100ms", "500ms", "1s"]
    }
  }

  output {
    metrics = [otelcol.exporter.otlp.metrics.input]
  }
}

otelcol.exporter.otlp "metrics" {
  client {
    endpoint = "metrics-gateway.example.com:4317"
  }
}
```

Replace the metrics endpoint and configure its trust and authentication. This example generates metrics only; retaining traces requires a separate trace-export consumer. A remote application's receiver also needs an appropriately reachable bind address.

The [versioned Alloy implementation](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/otelcol/connector/spanmetrics/spanmetrics.go) suppresses the upstream `collector.instance.id` dimension unless this option is enabled. Do not simultaneously exclude that dimension through `exclude_dimensions` or remove it in a downstream transform.

The generated UUID changes when the connector is rebuilt, including restarts and relevant argument changes. That increases series churn and means a new series needs enough samples before a useful rate exists. It is a deliberate tradeoff for separate writers. On older Alloy versions, check support before copying the field; use a supported upgrade or an explicitly unique writer dimension preserved through the entire metrics path.

## Verify the identity at the backend boundary

Inspect generated data before and after any OpenTelemetry-to-Prometheus conversion. The collector dimension must remain a data-point attribute or final series label, not merely a resource field stranded in metadata. Under conventional Prometheus normalization it commonly appears as `collector_instance_id`; verify the actual exporter output.

Check a single application service and operation. You should see separate writer values with independently increasing counters. If a relabel rule removes the writer label before ingestion, the original collision returns.

Do not use the application's `service.instance.id` as a substitute without analyzing your routing. One application instance can send spans through multiple collectors, so application identity does not necessarily identify the accumulator. Likewise, `resource_metrics_key_attributes` controls resource grouping; it is not a distributed ownership mechanism.

## Aggregate rates after separating writers

For a conventional Prometheus translation of the default metric namespace, a query can sum each writer's rate:

```promql
sum by (service_name, span_name) (
  rate(traces_span_metrics_calls_total{span_kind="SPAN_KIND_SERVER"}[5m])
)
```

Check the metric name and `span_kind` value in your backend before using this exact selector. The query intentionally removes collector identity only after `rate()` has handled each counter separately. Prometheus's [rate documentation](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate) explains why calculating rate before aggregation preserves reset detection.

Span metrics count spans, not automatically unique HTTP requests. Select the intended span kind and operation population. Counting client and server spans together can inflate a request dashboard even when collector identity is correct.

## Exercise routing and restarts

In staging, deliver a known set of spans across two collectors without fanout, then compare the sum with the input count. Repeat with deliberately duplicated input: separate writer IDs should remain, and the combined count should reveal duplication. This proves the distinction rather than hiding it behind a label change.

Restart one collector and verify that the other writer continues cleanly. Inspect the new writer series, any downstream rejection counters, and the dashboard during the rate warm-up period. Keep sampling placement and span filters constant during this test; changing the input population at the same time makes counter correctness harder to assess.
