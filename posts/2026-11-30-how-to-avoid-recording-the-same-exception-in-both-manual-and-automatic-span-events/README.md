# How to Avoid Recording the Same Exception in Both Manual and Automatic Span Events

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Python, Debugging, Tracing

Description: Identify competing exception-recording owners, reproduce duplicate Python span events, and preserve one sanitized event without losing failure status.

A catch block records an exception, adds helpful context, and rethrows it. The surrounding tracing wrapper then records the escaping exception again. The trace contains two events for one failure, and a carefully sanitized manual event may sit beside an automatic event containing the original message.

Fix this at the recording boundary. Removing repeated rows from a dashboard does not remove the extra payload or explain which component owns it. Current error-recording guidance discourages recording the same exception more than once. It recommends exception logs, while existing span-event integrations remain common; the span-event convention is deprecated. This guide focuses on repairing those integrations. [Recording errors](https://opentelemetry.io/docs/specs/semconv/general/recording-errors/), [exception span conventions](https://opentelemetry.io/docs/specs/semconv/exceptions/exceptions-spans/).

## Establish what is duplicated

Inspect the exported data for one controlled failure. Compare trace ID, span ID, event name, exception type, and stack frames. Two `exception` entries inside one span point toward repeated recording. Two exported copies of the entire span point toward a separate exporter or pipeline duplication problem.

Different span IDs also deserve investigation: an exception can escape several nested instrumented operations. Each operation may legitimately have an error status, but recording the same full exception at every boundary makes the trace noisy. Write down the intended recording owner instead of treating a matching exception message as proof that all but one span should disappear.

List the components involved: an application catch block, a tracing context manager, a framework integration, middleware, and an error-reporting helper. Temporarily disable one recording path in a local reproduction and compare event counts. Preserve the application's exception propagation while doing this.

## Reproduce the competing paths

This example uses Python SDK 1.45.2. Install it in an isolated environment:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install opentelemetry-sdk==1.45.2
```

Save the following as `duplicate_probe.py`:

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
tracer = provider.get_tracer("duplicate-probe")
raw_message = "synthetic customer: alice@example.invalid"

for owner in ("duplicate", "automatic", "manual"):
    try:
        with tracer.start_as_current_span(
            owner,
            record_exception=(owner != "manual"),
            set_status_on_exception=(owner != "manual"),
        ) as span:
            try:
                raise ValueError(raw_message)
            except ValueError as exc:
                if owner != "automatic":
                    span.record_exception(exc, attributes={
                        "exception.message": "input rejected",
                        "exception.stacktrace": "redacted for this fixture",
                        "app.failure.stage": "decode",
                    })
                if owner == "manual":
                    span.set_status(Status(StatusCode.ERROR, "input rejected"))
                raise
    except ValueError:
        pass  # Test harness only; the operation still raised.

spans = exporter.get_finished_spans()
counts = [len(s.events) for s in spans]
assert counts == [2, 1, 1], counts
assert all(s.status.status_code == StatusCode.ERROR for s in spans)
assert [e.attributes["exception.message"] for e in spans[0].events] == [
    "input rejected", raw_message,
]
manual = spans[2]
assert raw_message not in str(manual.events[0].attributes)
assert manual.status.description == "input rejected"
for span in spans:
    print(span.name, len(span.events), span.status.status_code.name)
provider.shutdown()
```

Run `.venv/bin/python duplicate_probe.py`. The output is:

```text
duplicate 2 ERROR
automatic 1 ERROR
manual 1 ERROR
```

I executed this exact probe with Python 3.13 and SDK 1.45.2. It checks event counts, status, both duplicate messages, and the manual event's sanitized attributes. It does not test framework instrumentation or a remote telemetry pipeline.

The [pinned Python context-manager source](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-api/src/opentelemetry/trace/__init__.py) explains the duplicate: when the exception escapes the block, `use_span` records it and sets status according to two independent options. It does not know that the catch block already recorded that exception.

## Choose one owner deliberately

When the automatic path supplies everything you need, remove the manual `record_exception` call. Add bounded application context as span attributes before rethrowing. The wrapper can then record the escaping exception once.

When manual recording must control the payload, disable automatic recording on that owned span. In this example, automatic status handling is disabled too because its description would contain the original exception text. The manual handler sets `ERROR` with an approved description. Merely disabling status handling would leave automatic event recording enabled; merely disabling event recording would leave automatic status handling enabled.

The manual example overrides generated event attributes. Python 1.45.2 merges the supplied attributes after deriving the exception fields, as shown in its [SDK source](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/__init__.py). Replacing the stack trace here makes the fixture easy to audit. A production policy can retain approved frames, but must cover messages, chained exception text, stack traces, and status descriptions consistently.

These options configure this particular span wrapper. They do not disable independent framework instrumentation or prevent an outer span from recording the rethrown exception. Check those owners separately; do not swallow the business exception just to make telemetry look cleaner.

## Keep the repair verifiable

Retain a regression case that asserts one event on the intended span, the correct failure status, and absence of a synthetic sensitive marker throughout the exported payload. Add cases for nested wrappers and a successfully handled fallback. Successful recovery should not produce a terminal error for the overall operation merely because an intermediate attempt threw.

Avoid global deduplication keyed only by exception message. Distinct attempts can fail with identical text, and grouping them would erase useful evidence. Ownership is a clearer contract: one component records the exception details, each span classifies its own outcome, and the exporter exposes enough data to verify both.
