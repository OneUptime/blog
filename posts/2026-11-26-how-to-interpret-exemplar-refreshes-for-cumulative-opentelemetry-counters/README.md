# How to Interpret Exemplar Refreshes for Cumulative OpenTelemetry Counters

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Exemplars, Python, Observability, Troubleshooting

Description: Distinguish cumulative counter totals from exemplar reservoir refreshes and verify collection behavior with a reproducible Python SDK example.

A counter increases from 2 to 5, but its attached exemplar changes from 2 to 3. On the next collection, the counter remains 5 and the exemplar disappears. That can be correct: the counter retains its accumulated value while the exemplar reservoir starts another sampling period.

Investigate the metric value, timestamps, and exemplar list separately before treating a refreshed trace link as lost counter data.

## Separate the counter from its examples

An exemplar records an individual measurement, its timestamp, and optional trace context. For a synchronous counter, `add(3)` contributes 3 to the running sum; an exemplar of that call contains 3, even when the sum is already much larger. The [OpenTelemetry data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/#exemplars) defines these sampled observations independently of the aggregate value.

For an uninterrupted cumulative stream, successive points retain the start timestamp and advance the end timestamp. A changed exemplar does not reset that stream. The [SDK specification](https://opentelemetry.io/docs/specs/otel/metrics/sdk/#metricreader) also requires cumulative synchronous points to remain available when no new measurements arrive.

There are two distinct reservoir operations: resetting sampling bookkeeping and clearing stored exemplars. The [fixed-size reservoir specification](https://opentelemetry.io/docs/specs/otel/metrics/sdk/#simplefixedsizeexemplarreservoir) recommends resetting stateful sampling calculations each collection cycle. It does not establish one universal cumulative exemplar retention policy. Exemplars should belong within the associated point's time range; a cumulative range can include older measurements. Check the installed SDK before assuming every implementation clears, retains, or replaces the same slots.

## Reproduce the behavior without a backend

This example was executed with Python SDK **1.41.1**. Its [reservoir implementation](https://github.com/open-telemetry/opentelemetry-python/blob/v1.41.1/opentelemetry-sdk/src/opentelemetry/sdk/metrics/_internal/exemplar/exemplar_reservoir.py) clears collected bucket contents and resets its sampling counter. The test uses one measurement per collection, removing random reservoir selection from the result.

Install the pinned dependency in a disposable virtual environment:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install 'opentelemetry-sdk==1.41.1'
```

Save the following as `counter_refresh.py`, then run `.venv/bin/python counter_refresh.py`. The [in-memory reader](https://opentelemetry-python.readthedocs.io/en/latest/sdk/metrics.export.html#opentelemetry.sdk.metrics.export.InMemoryMetricReader) collects synchronously, so no background export timer can consume an exemplar between assertions.

```python
from opentelemetry.sdk.metrics import Counter, MeterProvider, TraceBasedExemplarFilter
from opentelemetry.sdk.metrics.export import (
    AggregationTemporality,
    InMemoryMetricReader,
)
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.sampling import ALWAYS_ON

reader = InMemoryMetricReader(
    preferred_temporality={Counter: AggregationTemporality.CUMULATIVE}
)
metrics = MeterProvider(
    metric_readers=[reader], exemplar_filter=TraceBasedExemplarFilter()
)
traces = TracerProvider(sampler=ALWAYS_ON)
tracer = traces.get_tracer("exemplar-refresh-demo")
counter = metrics.get_meter("exemplar-refresh-demo").create_counter("demo.jobs")


def snapshot():
    data = reader.get_metrics_data()  # This call performs a collection.
    metric = data.resource_metrics[0].scope_metrics[0].metrics[0]
    point = metric.data.data_points[0]
    assert metric.data.aggregation_temporality == AggregationTemporality.CUMULATIVE
    assert metric.data.is_monotonic
    for exemplar in point.exemplars:
        assert exemplar.time_unix_nano <= point.time_unix_nano
        assert exemplar.trace_id and exemplar.span_id
    return point


with tracer.start_as_current_span("batch-a"):
    counter.add(2)
a = snapshot()
with tracer.start_as_current_span("batch-b"):
    counter.add(3)
b = snapshot()
c = snapshot()  # No new measurement.

for point in (a, b, c):
    print(point.value, [exemplar.value for exemplar in point.exemplars])

assert [point.value for point in (a, b, c)] == [2, 5, 5]
assert [[e.value for e in p.exemplars] for p in (a, b, c)] == [[2], [3], []]
assert a.start_time_unix_nano == b.start_time_unix_nano == c.start_time_unix_nano
assert a.exemplars[0].trace_id != b.exemplars[0].trace_id
metrics.shutdown()
traces.shutdown()
```

Expected output:

```text
2 [2]
5 [3]
5 []
```

The second exemplar describes the increment under `batch-b`. The third collection has no new eligible measurement, so its exemplar list is empty while the accumulated sum remains 5. The assertions also confirm a stable start timestamp and distinct trace references. These spans are created locally without a trace exporter; this exercise verifies SDK collection, not trace storage or dashboard navigation.

## Diagnose a production refresh

Capture consecutive points from the same reader and stream. Keep resource identity, instrumentation scope, metric name, and attributes fixed; comparing different instances can resemble a counter reset.

| Observation | Next check |
| --- | --- |
| Sum rises; exemplar value is small | Compare the exemplar with an individual `add()` value, not the cumulative sum. |
| Sum is unchanged; exemplar list becomes empty | Check for an idle interval and the installed reservoir's collection behavior. |
| Sum rises; no exemplar appears | Check whether measurements passed the exemplar filter and carried sampled trace context. |
| Exemplar timestamp repeats | Inspect raw collections for retained samples or replayed exports before counting another event. |
| Sum or start timestamp changes unexpectedly | Investigate process replacement, stream identity, and temporality separately. |

Record both point timestamps and each exemplar timestamp. This distinguishes an older retained observation from a newly sampled one. Treat timestamps close to initial stream creation carefully: SDK implementation details can affect the ordering of measurement capture and start-time initialization.

Also record every collection trigger. Adding a diagnostic `get_metrics_data()` call changes this Python example's reservoir state. A manual collection between scheduled exports can explain why the later export has fewer exemplars. When testing another SDK, run the same sequence: measurement, collection, measurement, collection, idle collection.

Keep counter correctness checks based on sums, identity, and temporality. Use exemplars to locate individual observations; do not add their values together to reconstruct traffic or infer a sampling percentage from their count. Changing a correctly configured cumulative counter to delta simply to keep a trace marker visible addresses the wrong part of the pipeline.

## References

- [OpenTelemetry exemplar reservoir contract](https://opentelemetry.io/docs/specs/otel/metrics/sdk/#exemplarreservoir)
- [Python SDK 1.41.1 sum aggregation implementation](https://github.com/open-telemetry/opentelemetry-python/blob/v1.41.1/opentelemetry-sdk/src/opentelemetry/sdk/metrics/_internal/aggregation.py)
