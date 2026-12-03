# Validation Summary: Exclude Async Work from Tail Sampling Latency Decisions

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`otelcol-contrib` v0.166.0)
- OpenTelemetry Tail Sampling Processor (`tail_sampling`)
- OpenTelemetry Transformation Language (OTTL) (`ottl_condition`, `ottlspan` context, `Duration`, math expressions)
- OpenTelemetry Collector File Exporter (`file`) and OTLP HTTP Receiver (`otlp`)
- OpenTelemetry Trace API (`SpanKind`) and HTTP Semantic Conventions
- Python 3 (stdlib OTLP JSON test harness and verifier)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/latency.go - Verified whole-trace earliest-start to latest-end span calculation, integer-millisecond truncation, and exclusive lower threshold (`ms > l.thresholdMs`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/ottl.go - Verified `ottl_condition` uses `NewBoolExprForSpanWithPathContextNames` and returns `Sampled` when any span in the trace satisfies a condition.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go - Verified `sampling_strategy: trace-complete`, `decision_wait`, `decision_wait_after_root_received`, `num_traces`, and `ottl_condition` (`error_mode`, `span`) configuration keys.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go - Verified root detection via `ParentSpanID().IsEmpty()` and `DecisionWaitAfterRootReceived` timer acceleration behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md - Verified `#late-arriving-spans` and `#policy-decision-flow` anchors, policy OR/drop precedence, and late-arrival inheritance semantics.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/LANGUAGE.md - Verified `#math-expressions` anchor (`time.Time - time.Time` produces `time.Duration`) and OTTL type comparison rules.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxspan/span.go - Verified `span.kind`, `span.attributes`, `span.start_time_unix_nano`, `span.end_time_unix_nano`, `span.start_time`, and `span.end_time` path getters.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxspan/symbols.go - Verified `SPAN_KIND_SERVER` enum symbol.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_duration.go - Verified `Duration("500ms")` converter implementation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path`, `flush_interval`, and default OTLP JSON export behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` disables internal metrics without requiring readers.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/24912 - Verified the historical async-publish latency issue and its November 2023 closure without changing latency semantics.
- https://opentelemetry.io/docs/specs/semconv/http/http-spans/#http-server-span - Verified anchor and HTTP server span specification.
- https://opentelemetry.io/docs/specs/otel/trace/api/#spankind - Verified anchor and `SpanKind` distinction from parent-child relationships.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Downloaded and executed `otelcol-contrib` 0.166.0 locally to validate the config, fixture, verifier, controls, and negative checks end-to-end.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `collector.yaml`, `send.py`, and `verify.py` from `README.md` against `otelcol-contrib` 0.166.0: `otelcol-contrib validate --config=collector.yaml` exited 0 with no warnings, `send.py` sent 13 traces / 42 spans, and `verify.py` passed with traces 2, 3, and 5 (10 spans) retained unmodified.
- Confirmed both control experiments against `otelcol-contrib` 0.166.0: a standard `latency` policy (`threshold_ms: 500`) retained all 13 traces (42 spans), and adding an `IsRootSpan()` empty-parent requirement retained only traces 2 and 3 (6 spans), excluding the parented request (trace 5).
- Confirmed `verify.py` rejects mutated outputs with removed async spans, retimed async spans, altered marker attribute types, or an extra fast trace.
- Verified all 10 Markdown links return HTTP 200 with valid heading anchors, all fenced code blocks carry language tags, both Mermaid diagrams use valid flowchart syntax, heading hierarchy is clean, and there are no em dashes or invalid generics.
