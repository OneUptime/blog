# How to Diagnose Span Events That Appear Only After Long-Running Operations Finish

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Python, Observability, Debugging

Description: Separate active-span lifetime from batching and backend delay, prove why force_flush does not stream span events, and choose useful progress signals for long-running work.

Your job adds a progress event every minute, but the tracing interface stays empty until the job finishes. Reducing the batch interval does not help. Calling `force_flush()` succeeds without making the progress events visible.

With ordinary OpenTelemetry span processors, this can be expected behavior. Events belong to a span, and the built-in simple and batch processors export finished spans. They do not treat `add_event` as an instruction to send an independent progress message. [SDK built-in processors](https://opentelemetry.io/docs/specs/otel/trace/sdk/#built-in-span-processors).

The first diagnostic question is therefore whether the span has ended. Only then should you investigate batching, network export, and backend visibility.

## Separate three different delays

Consider a job that runs for twenty minutes and records a milestone after one minute. There are three intervals to distinguish:

| Interval | What determines it | Useful evidence |
|---|---|---|
| Event creation to span end | Application operation lifetime | Event and span-end timestamps |
| Span end to SDK export | Processor queue and exporter behavior | Local exporter capture |
| SDK export to query visibility | Collector and backend pipeline | Receiver/exporter diagnostics and raw queries |

Reducing a batch interval addresses only part of the second row. A successful flush does not end active spans, and it is not a receipt confirming that a backend has indexed every event. The [Python SDK API](https://opentelemetry-python.readthedocs.io/en/stable/sdk/trace.html#opentelemetry.sdk.trace.SpanProcessor.force_flush) describes flushing ended spans that have not been exported.

## Prove the lifetime boundary locally

Use the SDK version tested here:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install opentelemetry-sdk==1.45.2
```

Save this as `visibility_probe.py`. It tests both processors without a Collector or tracing backend:

```python
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor, SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import (
    InMemorySpanExporter,
)
from opentelemetry.trace import set_span_in_context

for processor_type in (SimpleSpanProcessor, BatchSpanProcessor):
    exporter = InMemorySpanExporter()
    provider = TracerProvider()
    options = {"schedule_delay_millis": 60_000} if (
        processor_type is BatchSpanProcessor
    ) else {}
    provider.add_span_processor(processor_type(exporter, **options))
    tracer = provider.get_tracer("visibility-probe")
    job = tracer.start_span("job")
    try:
        job.add_event("job.started")
        assert provider.force_flush(timeout_millis=5000)
        assert len(exporter.get_finished_spans()) == 0
        assert job.is_recording()

        with tracer.start_as_current_span(
            "job.chunk", context=set_span_in_context(job)
        ) as chunk:
            chunk.add_event("chunk.finished")

        assert provider.force_flush(timeout_millis=5000)
        midway = exporter.get_finished_spans()
        assert [s.name for s in midway] == ["job.chunk"]
        assert midway[0].parent.span_id == job.get_span_context().span_id
        assert job.is_recording()
        job.add_event("job.finished")
    finally:
        job.end()
        try:
            assert provider.force_flush(timeout_millis=5000)
            finished = exporter.get_finished_spans()
            assert [s.name for s in finished] == ["job.chunk", "job"]
            assert [e.name for e in finished[1].events] == [
                "job.started", "job.finished",
            ]
            print(processor_type.__name__, "exported counts: 0 -> 1 -> 2")
        finally:
            provider.shutdown()
```

Run `.venv/bin/python visibility_probe.py`. Both processors print `exported counts: 0 -> 1 -> 2`. I executed the published probe with Python 3.13 and SDK 1.45.2. The first flush exported nothing; the completed child exported while its parent remained active; the parent's two events became available after the parent ended.

The fixture tests ordering without waiting twenty minutes. The batch processor's long scheduling interval makes explicit flushing useful, while the simple processor demonstrates that removing batching does not make active-span events stream. The [pinned processor implementation](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/export/__init__.py) receives completed spans through `on_end`.

## Follow the evidence in the real application

First confirm that your job is still running and its span is still recording. If work has already completed, inspect early returns, cancellation paths, and exception handling for a missing `end()`. A context manager or `try/finally` makes the lifetime explicit.

Next reproduce with a local exporter and identify the exact span ID. If its events appear locally only after `end()`, the delay is already explained before the network is involved. If the completed span reaches the local exporter promptly but appears remotely much later, inspect the exporter queue, retries, Collector processing, sampling, and backend query behavior.

Do not infer a universal rule that all tracing systems can never show running operations. Custom processors and vendor-specific features may expose additional views. Establish what your configured SDK and transport actually emit. This example establishes the behavior of the two standard Python processors, not every possible integration.

## Choose a signal that matches the visibility requirement

For periodic progress, emit correlated logs with the active trace context, and configure their own export pipeline. Their timing is independent of the parent span's end, although log batching and indexing can still add delay. Verify correlation and visibility in your deployment.

For operational monitoring, report bounded metrics such as active jobs, completed chunks, and elapsed processing time. Keep per-job identifiers out of unbounded metric labels. A stalled-job alert should use the application's notion of progress or heartbeat rather than depend on a final span appearing.

For meaningful phases, create child spans that end when each phase completes. The probe demonstrates that their SDK export does not require the parent to end. A backend or tail sampler may still delay their presentation. For very large workflows, consider bounded traces linked by workflow context rather than one trace containing unlimited phases.

Do not repeatedly end and reuse one span as a streaming workaround. Ending it closes its recording lifetime. Also avoid accumulating an unlimited event history: event limits can discard older milestones, and a crash may prevent the parent from exporting at all. Keep durable job checkpoints in the application system that owns recovery, then use telemetry to explain their progress.
