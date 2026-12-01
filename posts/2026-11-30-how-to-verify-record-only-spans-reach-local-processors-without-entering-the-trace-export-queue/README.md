# How to Verify RECORD_ONLY Spans Reach Local Processors Without Entering the Trace Export Queue

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Python, Sampling, Testing

Description: Verify RECORD_ONLY with a local span processor, a batch exporter control, and a source check of the sampled-bit gate before queue admission.

`RECORD_ONLY` is useful when a local processor needs span data while the ordinary tracing pipeline should export only sampled spans. It is easy to test this incorrectly: seeing no backend data could mean the sampler worked, the exporter failed, or the process exited before its queue flushed.

Use three decisions in one isolated test. A dropped span proves the processor does not receive everything indiscriminately. A record-only span proves local recording works. A sampled span proves the export pipeline actually functions. Then check where the installed SDK filters the record-only span before claiming anything about queue admission.

## Distinguish recording from sampling

The OpenTelemetry SDK defines three outcomes:

| Decision | Records attributes and events | Sampled bit | Local processor callbacks |
| --- | --- | --- | --- |
| `DROP` | No | Unset | No |
| `RECORD_ONLY` | Yes | Unset | Yes |
| `RECORD_AND_SAMPLE` | Yes | Set | Yes |

The specification says exporters should not receive unsampled spans. This is a processing contract, not a promise that arbitrary custom exporter plumbing cannot transmit them. The example below verifies the built-in Python batch processor specifically. [Recording and sampling semantics](https://opentelemetry.io/docs/specs/otel/trace/sdk/#sampling)

## Run the three-way test

The example was executed using Python 3.13 and OpenTelemetry Python **1.45.2**. Install that release in an isolated environment:

```bash
python3.13 -m venv .venv
.venv/bin/pip install opentelemetry-api==1.45.2 opentelemetry-sdk==1.45.2
```

Save this as `record_only.py`:

```python
from opentelemetry.context import Context
from opentelemetry.sdk.trace import SpanProcessor, TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.sdk.trace.sampling import Decision, Sampler, SamplingResult


class TestSampler(Sampler):
    def should_sample(self, parent_context, trace_id, name, kind=None,
                      attributes=None, links=None, trace_state=None):
        decisions = {
            "dropped": Decision.DROP,
            "local-only": Decision.RECORD_ONLY,
            "sampled": Decision.RECORD_AND_SAMPLE,
        }
        return SamplingResult(decisions[name], attributes, trace_state)

    def get_description(self):
        return "ThreeDecisionTestSampler"


class LocalProbe(SpanProcessor):
    def __init__(self):
        self.started = []
        self.ended = {}

    def on_start(self, span, parent_context=None):
        self.started.append(span.name)

    def on_end(self, span):
        self.ended[span.name] = {
            "sampled": span.context.trace_flags.sampled,
            "answer": span.attributes.get("answer"),
            "events": len(span.events),
        }

    def force_flush(self, timeout_millis=30000):
        return True


provider = TracerProvider(sampler=TestSampler())
probe = LocalProbe()
exporter = InMemorySpanExporter()
provider.add_span_processor(probe)
provider.add_span_processor(BatchSpanProcessor(
    exporter, max_queue_size=8, max_export_batch_size=8,
    schedule_delay_millis=60000,
))
tracer = provider.get_tracer("record-only-verification")

try:
    for name, recording, sampled in [
        ("dropped", False, False),
        ("local-only", True, False),
        ("sampled", True, True),
    ]:
        with tracer.start_as_current_span(name, context=Context()) as span:
            assert span.is_recording() == recording
            assert span.get_span_context().trace_flags.sampled == sampled
            span.set_attribute("answer", 42)
            span.add_event("work-completed")
    assert provider.force_flush(timeout_millis=5000)
    assert probe.started == ["local-only", "sampled"]
    assert probe.ended == {
        "local-only": {"sampled": False, "answer": 42, "events": 1},
        "sampled": {"sampled": True, "answer": 42, "events": 1},
    }
    exported = [span.name for span in exporter.get_finished_spans()]
    assert exported == ["sampled"], exported
    print("local:", sorted(probe.ended))
    print("exported:", exported)
finally:
    provider.shutdown()
```

Run it:

```bash
.venv/bin/python record_only.py
```

Expected output:

```text
local: ['local-only', 'sampled']
exported: ['sampled']
```

The active-span assertions establish the sampler decisions before export is involved. The local processor then demonstrates that the record-only span retained its attribute and event. The sampled control reaches the in-memory exporter after an explicit flush, establishing that an empty result for the other decisions is not simply a missing exporter.

The in-memory exporter records spans supplied to it; it does not perform this sampled-bit filtering itself. [Pinned in-memory exporter](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/export/in_memory_span_exporter.py)

## Verify the queue boundary separately

Exporter observations alone cannot establish whether a span briefly entered a queue. For that claim, inspect `BatchSpanProcessor.on_end()` in the exact SDK version under test. In Python 1.45.2 it checks the span context's sampled bit and returns immediately when it is unset. Only after that check does it call the internal batch processor's `emit()` method. Thus the `local-only` span in this test never enters that built-in export queue. [Pinned batch processor source](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/export/__init__.py#L195-L198)

The simple processor in the same release also checks the sampled bit before calling its exporter. Replacing batch processing with simple processing therefore does not make record-only spans appear in the exporter.

Keep the evidence precise: this example's processor callbacks and export result were tested at runtime; the position of the queue-admission gate was verified from version-pinned source. No Collector or network exporter was needed, and no assumption about a vendor's custom processor follows from this result.

## Use a local processor without recreating export costs

A production processor might aggregate duration or count operations, but recording all spans still consumes CPU and memory. Keep callback work bounded. Start and end callbacks execute synchronously in application threads; network calls or expensive calculations there add request latency. [Python processor contract](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/__init__.py)

The probe's dictionaries are suitable for this tiny sequential test, not for retaining every production span. Use bounded aggregation and appropriate synchronization in concurrent applications. Do not keep whole span objects indefinitely merely because they will not be exported.

Also test child behavior explicitly when adapting the policy. A record-only span has an unset sampled bit. Under the default parent-based delegates, its children will be dropped unless another configured policy makes them recording. Local processing therefore sees the spans your sampler actually records; it does not automatically recover an entire trace or provide unsampled request metrics for every possible instrumentation path.
