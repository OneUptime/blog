# How to Preserve Exemplar-Referenced Java Traces When Applying Collector Tail Sampling

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Prometheus, Java, Exemplars, Tail Sampling, Observability

Description: Keep traces referenced by Prometheus Java exemplars with a Collector attribute policy, then verify the marker and trace lookup end to end.

A Grafana exemplar can contain a valid trace ID while the tracing backend has no matching trace. If the application generated the exemplar before the Collector made its tail-sampling decision, ordinary probabilistic sampling may have discarded the destination.

For the Prometheus Java client's built-in OpenTelemetry integration, preserve these traces by matching its `exemplar="true"` span attribute. The [official tail-sampling example](https://github.com/prometheus/client_java/blob/v1.10.0/examples/example-exemplars-tail-sampling/README.md) demonstrates this coordination. It requires evidence on the trace path; enabling exemplar storage in Prometheus cannot repair a dropped trace.

## Confirm which instrumentation creates the exemplar

This guide checks Prometheus Java client 1.10.0 and Collector Contrib 0.166.0. It applies to the client's automatic exemplar selection through its built-in OpenTelemetry SDK or Java-agent bridge.

The [client's bridge implementation](https://github.com/prometheus/client_java/blob/v1.10.0/prometheus-metrics-tracer/prometheus-metrics-tracer-otel/src/main/java/io/prometheus/metrics/tracer/otel/OpenTelemetrySpanContext.java) sets an attribute on the current span. The [shared constants](https://github.com/prometheus/client_java/blob/v1.10.0/prometheus-metrics-tracer/prometheus-metrics-tracer-common/src/main/java/io/prometheus/metrics/tracer/common/SpanContext.java) define the key as `exemplar` and its value as the **string** `"true"`.

Do not assume every Java metrics integration emits this attribute. An OpenTelemetry SDK metric exemplar, a Micrometer-supplied tracing bridge, or manually supplied exemplar IDs may follow a different path. Inspect an exported span from your actual application before configuring the policy.

In staging, generate several histogram observations inside active sampled spans, before those spans end. Capture the OpenMetrics response and incoming OTLP traces. For a selected exemplar, its trace ID and span ID should identify a span carrying:

```json
{"key": "exemplar", "value": {"stringValue": "true"}}
```

This is an OTLP attribute fragment. A matching metric label is insufficient: the tail sampler evaluates traces.

## Keep eligible spans reaching the Collector

The [client's exemplar sampler](https://github.com/prometheus/client_java/blob/v1.10.0/prometheus-metrics-core/src/main/java/io/prometheus/metrics/core/exemplars/ExemplarSampler.java) checks the current span's sampled flag before capturing its IDs and marking it. Selection is rate-limited, so not every measurement receives an exemplar.

For a controlled test in which the Collector owns the sampling decision, configure Java autoconfiguration with:

```bash
export OTEL_TRACES_SAMPLER=always_on
```

Java also supports `parentbased_always_on`, which samples new roots while honoring parent decisions. Choose that when upstream decisions must be preserved; it does not override an unsampled remote parent. See the [Java sampler configuration](https://opentelemetry.io/docs/languages/java/configuration/#properties-traces).

Changing the head sampler affects application export volume and Collector load. Confirm capacity before applying it broadly. A tail policy cannot recover spans discarded upstream.

## Add an independent retention policy

Merge this fragment into the Collector's existing trace pipeline. `otlp` and `otlp/backend` below refer to receiver and exporter definitions you must already supply:

```yaml
processors:
  tail_sampling:
    decision_wait: 30s
    num_traces: 50000
    policies:
      - name: preserve-exemplar-traces
        type: string_attribute
        string_attribute:
          key: exemplar
          values: ["true"]
      - name: baseline
        type: probabilistic
        probabilistic:
          sampling_percentage: 10
  batch: {}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling, batch]
      exporters: [otlp/backend]
```

The [string-attribute evaluator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/string_tag_filter.go) can select a trace when a received span matches. Do not substitute a boolean policy or place these two policies inside an `and`: requiring the probabilistic match would lose the retention exception.

With these two positive policies, marked traces are selected independently of the baseline. The total retained percentage can therefore exceed 10%. Explicit `drop` policies can veto a sampled result, so inspect the rest of the pipeline when adding this exception. The [Collector's policy documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#policy-decision-flow) describes that precedence.

## Prove retention with a controlled comparison

Temporarily set the staging baseline to zero. Generate marked and unmarked traces, then wait for the sampling window and backend ingestion. Marked traces should remain; unmarked traces should disappear unless another policy selects them. Restore the intended baseline after the test.

Query stored exemplars using the [Prometheus exemplar API](https://prometheus.io/docs/prometheus/latest/querying/api/#querying-exemplars). Replace the example metric, job, and timestamps with your test values:

```bash
curl -fsS -G 'http://localhost:9090/api/v1/query_exemplars' \
  --data-urlencode 'query=request_duration_seconds_bucket{job="checkout"}' \
  --data-urlencode 'start=2026-11-26T10:00:00Z' \
  --data-urlencode 'end=2026-11-26T10:05:00Z'
```

For each returned trace ID, query the trace backend directly and confirm the referenced span exists. This distinguishes retention failures from Grafana data-source mapping errors.

If a marked trace still disappears, check that all its spans reach the same sampling instance, the marked span arrives before the decision, and no processor removes its attribute. Size the wait window, trace capacity, and late-span decision caches from actual traffic; the fragment's values are starting points. These requirements are covered by the [tail-sampling processor documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md).

Finally, compare trace retention with the investigation window. Successful sampling preserves the initial destination, but an exemplar link can still outlive its trace.
