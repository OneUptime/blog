# How to Preserve Original Event Times When Importing Delayed Annotations into Recording Spans

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Python, Tracing, Debugging

Description: Import delayed span annotations with their original Unix timestamps, preserve arrival order and source precision, and handle span lifetime and clock-skew boundaries explicitly.

A worker buffers milestones while processing a request. Several seconds later, the request owner imports those annotations into its still-recording span. If it calls `add_event` without a timestamp, every milestone appears near the import time. The trace now measures delivery delay as though it were application execution.

Pass the original event timestamp explicitly. OpenTelemetry's event API accepts a custom occurrence time; without one, the SDK uses the time of the API call. The specification also distinguishes recorded order from timestamp order. [Tracing API event contract](https://opentelemetry.io/docs/specs/otel/trace/api/#add-events).

## Define the timestamp contract before importing

Give the annotation envelope an explicit field such as `event_unix_ns`. For Python span events, use an integer number of nanoseconds since the Unix epoch. Do not pass a duration, an unconverted millisecond value, or `time.monotonic_ns()`: a monotonic clock has no usable Unix-epoch origin.

For a local event source, `time.time_ns()` supplies an integer epoch timestamp without a floating-point conversion. It does not promise that the underlying clock is accurate to a nanosecond. For remote sources, clock synchronization and the source's actual precision still matter. [Python time documentation](https://docs.python.org/3.13/library/time.html#time.time_ns).

Keep an observation time separately when delivery latency matters. In the example below, `app.observed_unix_ns` is an application-defined event attribute. It is not a second standard span-event timestamp. The source sequence number also remains separate: it helps explain arrival order even when clocks or transport ordering are imperfect.

## Run a deterministic import probe

Install the SDK version used here:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install opentelemetry-sdk==1.45.2
```

Save this as `annotation_probe.py`. The fixture simulates delayed delivery in reverse timestamp order:

```python
from time import time_ns
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import (
    InMemorySpanExporter,
)

exporter = InMemorySpanExporter()
provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(exporter))
tracer = provider.get_tracer("annotation-probe")

base = time_ns() - 5_000_000_000
rows = [
    {"name": "worker.complete", "sequence": 2,
     "event_unix_ns": str(base + 2_000_000_123)},
    {"name": "worker.started", "sequence": 1,
     "event_unix_ns": str(base + 1_000_000_987)},
]

def import_annotations(span, annotations, observed_ns):
    # The caller owns the span lifetime; no concurrent end() in this probe.
    if not span.is_recording():
        return 0
    for row in annotations:
        event_ns = int(row["event_unix_ns"])
        if event_ns < 0:
            raise ValueError("Expected a nonnegative Unix timestamp")
        span.add_event(
            row["name"],
            attributes={
                "app.source.sequence": row["sequence"],
                "app.observed_unix_ns": str(observed_ns),
            },
            timestamp=event_ns,
        )
    return len(annotations)  # Calls attempted, not an export acknowledgement.

span = tracer.start_span("request", start_time=base)
try:
    assert import_annotations(span, rows, time_ns()) == 2
finally:
    span.end()

finished, = exporter.get_finished_spans()
assert [e.timestamp for e in finished.events] == [
    int(row["event_unix_ns"]) for row in rows
]
assert [e.attributes["app.source.sequence"] for e in finished.events] == [2, 1]
assert import_annotations(span, rows, time_ns()) == 0
assert len(finished.events) == 2
for event in finished.events:
    print(event.name, event.timestamp - base)
provider.shutdown()
```

Run `.venv/bin/python annotation_probe.py`. It prints:

```text
worker.complete 2000000123
worker.started 1000000987
```

I ran the published example with Python 3.13 and SDK 1.45.2. The exact timestamps, including their sub-microsecond digits, survived. The event collection kept insertion order, and the importer skipped the ended span. This validates local SDK data, not how a particular tracing interface sorts or renders it.

The decimal strings model a transport that preserves large integers without routing them through floating-point numbers. Python converts them directly to integers. If your source provides integer milliseconds, multiply by `1_000_000` exactly once. For microseconds, multiply by `1_000`. That conversion changes units; it does not improve source precision.

## Treat ordering and clock skew separately

Do not assume the SDK sorts events chronologically. Python 1.45.2 appends events to its bounded event collection; inspect the [pinned SDK source](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/__init__.py) when validating another version. If an application requires sorted presentation, sort a copy for display and retain source sequence numbers for diagnosis.

An event can carry a timestamp earlier than the span's start or later than its end. The specification does not require normalizing those values. Investigate incorrect units, timezone conversion, clock skew, and attribution to the wrong operation before deciding how to represent an outlier. Silently clamping it into the span destroys evidence about the original time. [Custom timestamp boundaries](https://opentelemetry.io/docs/specs/otel/trace/api/#add-events).

If source time cannot be trusted, preserve the original value and an explicit quality indicator in an appropriate record. Do not invent a precise occurrence time merely to make the waterfall look tidy.

## Keep a finite import window

A span ID is a correlation identifier, not an address that lets a later process reopen a recorded span. The importer needs the actual live recording span. Coordinate delivery with its owner so imports finish before `end()`; `is_recording()` alone cannot prevent another thread from ending it immediately afterward.

Do not hold every request span open indefinitely waiting for late annotations. Set an application deadline, then route late data to correlated logs or another suitable record. If the annotation describes new work rather than an earlier milestone, represent that work with its own bounded span.

Finally, monitor dropped events and input volume. An import call can succeed locally while configured span limits discard events. Compare the expected source count, exported event count, and dropped-event count during a controlled test. The [SDK span-limit specification](https://opentelemetry.io/docs/specs/otel/trace/sdk/#span-limits) describes these limits; explicit timestamps do not bypass them.
