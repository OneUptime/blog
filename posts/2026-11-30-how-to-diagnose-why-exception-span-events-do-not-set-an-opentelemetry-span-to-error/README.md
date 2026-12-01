# How to Diagnose Why Exception Span Events Do Not Set an OpenTelemetry Span to Error

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Python, Debugging, Tracing

Description: Reproduce exception-event and span-status behavior, find automatic status handling and OK overrides, and verify the exported span before changing instrumentation.

An exception appears in a trace, complete with a stack trace, yet the span does not match your error query. Before changing the exporter, inspect two separate fields: the span's events and its status. An event describes something that happened. Status describes the outcome of the operation represented by that span.

This guide diagnoses existing span-event instrumentation. The current exception span-event convention is deprecated in favor of exception logs; the general error-recording guidance is still marked Development. Existing deployments still need correct status handling while adopting that guidance. [Exception span conventions](https://opentelemetry.io/docs/specs/semconv/exceptions/exceptions-spans/), [recording errors](https://opentelemetry.io/docs/specs/semconv/general/recording-errors/).

## First identify the span you are investigating

Capture the trace ID, span ID, instrumentation scope, raw status code, and event names for one failing operation. A trace containing an exception does not mean every span in that trace failed. A database child span and its request parent describe different operations; a parent may recover from a child failure.

Also distinguish `UNSET` from an explicit `OK`. Some interfaces display both with a reassuring color. That presentation can hide a useful clue: `UNSET` often means nobody classified the operation, whereas explicit `OK` can prevent a later error status from taking effect.

The tracing API defines `RecordException` as a specialized event operation. It does not define it as a call to `SetStatus`. The status precedence is `OK > ERROR > UNSET`, so unconditional success status calls deserve particular attention. [Tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/#set-status).

## Reproduce the behavior without a backend

Use an isolated environment with the version tested here:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install opentelemetry-sdk==1.45.2
```

Save this as `status_probe.py`. The in-memory exporter lets you inspect exactly what the local SDK produced:

```python
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import (
    InMemorySpanExporter,
)
from opentelemetry.trace import Status, StatusCode

exporter = InMemorySpanExporter()
provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(exporter))
tracer = provider.get_tracer("status-probe")

# Caught inside the block: the context manager sees no exception.
with tracer.start_as_current_span("manual-event") as span:
    try:
        raise ValueError("synthetic failure")
    except ValueError as exc:
        span.record_exception(exc)

with tracer.start_as_current_span("explicit-error") as span:
    span.record_exception(ValueError("synthetic failure"))
    span.set_status(Status(StatusCode.ERROR, "synthetic failure"))

# An exception crossing the with boundary activates automatic handling.
for name, automatic_status in [("automatic", True), ("event-only", False)]:
    try:
        with tracer.start_as_current_span(
            name, set_status_on_exception=automatic_status
        ):
            raise ValueError("synthetic failure")
    except ValueError:
        pass

with tracer.start_as_current_span("ok-precedence") as span:
    span.set_status(Status(StatusCode.OK))
    span.record_exception(ValueError("synthetic failure"))
    span.set_status(Status(StatusCode.ERROR, "synthetic failure"))

actual = [
    (s.name, s.status.status_code.name, len(s.events))
    for s in exporter.get_finished_spans()
]
expected = [
    ("manual-event", "UNSET", 1),
    ("explicit-error", "ERROR", 1),
    ("automatic", "ERROR", 1),
    ("event-only", "UNSET", 1),
    ("ok-precedence", "OK", 1),
]
assert actual == expected, actual
for row in actual:
    print(*row)
provider.shutdown()
```

Run `.venv/bin/python status_probe.py`. The five expected rows are embedded in the assertion. I ran this example with Python 3.13 and SDK 1.45.2; all five matched. This checks local SDK behavior, not a framework integration or a backend's error visualization.

The first row is a diagnostic demonstration, not a recommendation to report every caught exception. The application caught the exception inside the span's context. No exception escaped the context manager, so its automatic status logic had nothing to process. The explicit-error row shows the two API operations independently.

## Inspect the boundary that owns error handling

Python exposes separate `record_exception` and `set_status_on_exception` options on `start_as_current_span`. In the pinned implementation, an escaping `Exception` can trigger both actions. Manual `record_exception` only builds an event. Check both the [Python SDK implementation](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/__init__.py) and the [context-manager implementation](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-api/src/opentelemetry/trace/__init__.py) when comparing behavior across versions.

Search your operation wrapper for three patterns:

- A catch block consumes the exception and returns a failed result, leaving automatic handling unaware of the failure.
- `set_status_on_exception=False` leaves status decisions to application code.
- A success helper sets `OK` before completion, or an unconditional `finally` block sets it after a failure.

For a terminal failure returned as a result rather than raised, classify that result and set `ERROR` before ending the span. If an exception escapes an automatically managed boundary, choose one exception-recording owner so adding manual status handling does not also duplicate the event. Setting `error.type` alone does not invoke the status API.

## Make the smallest correction and verify it

Decide whether the operation actually failed. A fallback that successfully completes the operation does not require an error status on the overall span. Current guidance recommends leaving successful operations unset and not recording recovered failures as errors of that overall operation. A separately instrumented failed attempt has its own outcome. [Error classification guidance](https://opentelemetry.io/docs/specs/semconv/general/recording-errors/).

Then remove premature `OK` calls, classify unraised terminal failures explicitly, and ensure the change targets the intended recording span before it ends. A current-span lookup in a callback can refer to a different span, or to a non-recording context; log its identifiers during a controlled reproduction.

Finally compare the exported span with the backend. If the exporter already shows `ERROR`, investigate downstream transformations and the dashboard's query. If it shows `UNSET` or `OK`, fix the producing boundary first. Keep the event-count and status assertions together so future instrumentation changes cannot silently restore the mismatch.
