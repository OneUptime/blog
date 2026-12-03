# Validation Summary: Retain Logs When Tail-Sampling Decisions Are Separate

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`otelcol-contrib` `v0.166.0`)
- OpenTelemetry Collector `tail_sampling` processor (`tailsamplingprocessor`)
- OpenTelemetry Collector `probabilistic_sampler` processor (`probabilisticsamplerprocessor`)
- OpenTelemetry Collector `file` exporter (`fileexporter`) and OTLP HTTP receiver (`otlpreceiver`)
- OpenTelemetry Logs Data Model, OTLP JSON encoding, and Trace SDK Sampling Specification
- Python 3 (`urllib.request`, `json`, `pathlib`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/factory.go - Verified `NewFactory()` registers only `processor.WithTraces(...)` and does not support logs pipelines.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go - Verified `sampling_strategy` (`trace-complete`), `decision_wait`, `decision_wait_after_root_received`, `num_traces`, and `status_code` policy configuration fields.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/status_code.go - Verified the `status_code` policy evaluates span `Status().Code()` against `OK`, `ERROR`, or `UNSET`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#sampling-strategies - Verified `#sampling-strategies` anchor, `trace-complete` buffered evaluation behavior, and `decision_wait_after_root_received: 0s` disabling root acceleration.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path`, `flush_interval`, and default newline-delimited OTLP JSON output format.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md - Verified trace-ID-based selection for spans and logs, sampling modes (`hash_seed`, `proportional`, `equalizing`), `attribute_source`/`from_attribute`, `hash_seed`, priority override differences between traces and logs, and `fail_closed` handling for missing trace IDs.
- https://github.com/open-telemetry/opentelemetry-collector/blob/service/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` is valid without configuring metrics readers.
- https://opentelemetry.io/docs/collector/architecture/ - Verified separate signal pipelines, shared receiver configuration across pipelines, and independent processor instances per pipeline.
- https://opentelemetry.io/docs/specs/otel/logs/data-model/#trace-context-fields - Verified `#trace-context-fields` anchor, `TraceId`/`SpanId`/`TraceFlags` semantics, and `SeverityNumber` values (`9` = INFO, `17` = ERROR).
- https://opentelemetry.io/docs/specs/otel/trace/sdk/#sampling - Verified `#sampling` anchor and SDK-side `IsRecording`/`Sampled` flag semantics prior to Collector ingestion.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857 - Verified discussion topic ("Sample logs based on the trace_id sampled using tail based sampling"), unanswered status, and single community reply.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `collector.yaml`, `send.py`, and `verify.py` snippets from the post against the official `otelcol-contrib` `v0.166.0` release binary in an isolated temporary directory: `otelcol-contrib validate` succeeded with zero warnings, all six synthetic logs exported prior to trace submission, traces 1 and 3 (3 spans total) were retained while trace 2 was dropped, and `verify.py` passed (`L3` retained `flags: 1` despite its trace being rejected).
- Verified the negative configuration test by placing `tail_sampling` in the `logs` pipeline: `otelcol-contrib validate` failed with `Error: failed to build pipelines: failed to create "tail_sampling" processor, in pipeline "logs": telemetry type is not supported`, matching the post verbatim.
- Verified all 9 external links return HTTP 200 and all section anchors resolve to matching headings/IDs.
- Confirmed markdown formatting compliance: no em dashes, all 7 fenced code blocks have language tags and are properly closed, clean H1/H2 heading hierarchy, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and valid Mermaid `flowchart LR` and `sequenceDiagram` blocks.
