# How to Avoid Event Enrichment in Read-Only SpanProcessor OnEnd Callbacks

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Python, Tracing, Debugging

Description: Move event enrichment before span end, keep SpanProcessor on_end callbacks read-only, and verify summary events on both successful and failing operations.

A custom span processor seems like a convenient place to append a final event: the operation has finished, the outcome is known, and export happens next. But `on_end` receives an ended span. Calling `add_event` there is not a supported enrichment strategy, even if a particular SDK exposes mutable implementation details.

The SDK specification explicitly prohibits modifying the span passed to `OnEnd`. Processor ordering does not change that contract. Registering an enrichment processor before an exporter cannot turn an ended span back into a recording span. [OnEnd contract](https://opentelemetry.io/docs/specs/otel/trace/sdk/#onendspan).

## Put each kind of data at the right lifecycle point

Use the availability of the information to choose where it belongs:

| Information | Appropriate place |
|---|---|
| Request context already known when creating the span | Initial span attributes or `on_start` |
| A milestone observed during the operation | `add_event` while the span records |
| Final processed-item count or application outcome | Operation cleanup before `end()` |
| Inspection or export of completed telemetry | Read-only `on_end` |

An event is a timestamped occurrence, so append it when the relevant state is known. If an event already needs extra fields, construct those fields before calling `add_event`; do not plan to patch its attributes later.

Python's public processor API distinguishes `on_start(span)` from `on_end(span)`, whose argument is a `ReadableSpan`. Both callbacks run synchronously on the calling application thread and should not block or raise. [Python SpanProcessor documentation](https://opentelemetry-python.readthedocs.io/en/stable/sdk/trace.html#opentelemetry.sdk.trace.SpanProcessor).

## Move final enrichment inside the span boundary

Install the version used in this example:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install opentelemetry-sdk==1.45.2
```

Save the following as `enrichment_probe.py`. The operation writes its summary in `finally`, while the context manager still owns a recording span:

```python
from opentelemetry.sdk.trace import ReadableSpan, SpanProcessor, TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import (
    InMemorySpanExporter,
)
from opentelemetry.trace import StatusCode

class InspectEnded(SpanProcessor):
    def __init__(self):
        self.observations = []  # Small, single-threaded test fixture only.

    def on_start(self, span, parent_context=None):
        span.set_attribute("app.instrumentation.policy", "v1")

    def on_end(self, span: ReadableSpan):
        self.observations.append((
            span.end_time is not None,
            any(event.name == "batch.summary" for event in span.events),
            (span.attributes or {}).get("app.result"),
        ))

exporter = InMemorySpanExporter()
observer = InspectEnded()
provider = TracerProvider()
provider.add_span_processor(observer)
provider.add_span_processor(SimpleSpanProcessor(exporter))
tracer = provider.get_tracer("enrichment-probe")

def process_batch(values):
    with tracer.start_as_current_span("batch.process") as span:
        processed = 0
        outcome = "error"
        try:
            for value in values:
                if value < 0:
                    raise ValueError("negative fixture item")
                processed += 1
            outcome = "success"
            return processed
        finally:
            span.set_attribute("app.result", outcome)
            span.add_event("batch.summary", {
                "app.items.processed": processed,
                "app.result": outcome,
            })

try:
    assert process_batch([1, 2, 3]) == 3
    try:
        process_batch([1, -1, 3])
    except ValueError:
        pass
    else:
        raise AssertionError("Expected the operation to fail")

    spans = exporter.get_finished_spans()
    assert observer.observations == [
        (True, True, "success"), (True, True, "error"),
    ]
    assert [s.status.status_code for s in spans] == [
        StatusCode.UNSET, StatusCode.ERROR,
    ]
    for span, count in zip(spans, [3, 1]):
        summaries = [e for e in span.events if e.name == "batch.summary"]
        assert len(summaries) == 1
        assert summaries[0].attributes["app.items.processed"] == count
        assert span.attributes["app.instrumentation.policy"] == "v1"
        print(span.attributes["app.result"], count, span.status.status_code.name)
finally:
    provider.shutdown()
```

Run `.venv/bin/python enrichment_probe.py`. It prints:

```text
success 3 UNSET
error 1 ERROR
```

I executed this exact example with Python 3.13 and SDK 1.45.2. Both paths exported one summary event, the processed counts were correct, and the observer saw already-ended spans containing that summary. The successful operation stayed `UNSET`; the escaping exception activated the context manager's automatic error handling.

The summary event describes application progress. The fixture's failed path can additionally contain an automatically recorded exception event; the summary assertion deliberately counts only `batch.summary`. No callback creates an event after the end boundary.

## Keep the processor an observer

The observer copies a few scalar facts into a small test list. Production code should not retain every completed span or grow an unbounded history. Keep inspection bounded, avoid network lookups in the callback, and design any queue with an explicit capacity and overload policy.

Do not reach into `_events`, cast a readable object to a mutable implementation, or change private timestamps to make enrichment work. Such code can violate other processors' assumptions and produce different results depending on whether an exporter already serialized the span. A downstream transformation that operates on its own telemetry representation is a separate design; it does not authorize mutation of the SDK's ended span.

The [Python 1.45.2 source](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/__init__.py) shows `end()` setting the end time and delivering a readable representation to `on_end`. It also checks ended state when ordinary event operations run. Changing registration order is therefore not a repair for a late write.

## Distinguish OnEnding from OnEnd

The current SDK specification describes a separate `OnEnding` hook, marked Development, where supported implementations allow synchronous mutation during the end operation. That is a different contract from `OnEnd`. [OnEnding specification](https://opentelemetry.io/docs/specs/otel/trace/sdk/#onending).

Check your language SDK's documented public API before adopting it. Python 1.45.2 contains an internal `_on_ending` method; that is not a portable public `on_ending` extension point. This example uses the application-owned span boundary instead of depending on a private hook.

During review, test successful returns and exceptions, then inspect the exported data rather than merely checking that the callback ran. If the information only becomes available after the operation truly ends, emit a separate correlated record or reconsider the operation boundary. Do not backfill a completed span through unsupported mutation.
