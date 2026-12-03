# Validation Summary: Keep Traces with One Slow Database Span Using OTTL

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- Tail Sampling Processor (`tailsamplingprocessor` with `ottl_condition` policy and `trace-complete` strategy)
- OpenTelemetry Transformation Language (OTTL) span context, math expressions, and `Duration()` converter
- OpenTelemetry Database Semantic Conventions (`db.system.name`, `SPAN_KIND_CLIENT`, client span duration)
- OTLP/HTTP JSON ingestion (`otlpreceiver`) and File Exporter (`fileexporter`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/latency.go - Verified trace-level earliest-start to latest-end duration calculation in the `latency` evaluator.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/ottl.go - Verified per-span OTTL evaluation and immediate `Sampled` vote on first matching span condition.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/and.go - Verified trace-level `and` policy evaluates sub-policies independently over the full trace.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go - Verified `sampling_strategy`, `decision_wait`, `decision_wait_after_root_received`, `num_traces`, `policies`, and `ottl_condition` configuration keys.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go - Verified drop policy precedence, policy OR combination, and cached non-sampled decision handling for late spans.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#late-arriving-spans - Verified late-arriving span scenarios, decision caches, and anchor `#late-arriving-spans`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#policy-decision-flow - Verified top-level OR policy combination, `drop` override precedence, and anchor `#policy-decision-flow`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/parser.go - Verified `NewConditionSequence` defaults to `Or` logic across separate entries in a condition list.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/LANGUAGE.md#math-expressions - Verified `time.Time - time.Time` yields `time.Duration` and anchor `#math-expressions`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/math.go - Verified runtime `time.Time.Sub` subtraction producing `time.Duration`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/compare.go - Verified `time.Duration` nanosecond comparison and type-mismatched equality returning `false` without error.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxspan/span.go - Verified `span.kind`, `span.attributes`, `span.start_time_unix_nano`, `span.end_time_unix_nano`, `span.start_time`, and `span.end_time` paths.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxspan/symbols.go - Verified `SPAN_KIND_CLIENT` enum symbol.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_duration.go - Verified `Duration()` converter function and its registration in `StandardSpanFuncs()`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path` and `flush_interval` configuration keys.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/33034 - Verified issue #33034 raised span-based latency sampling and was closed on 2024-05-16 after an `ottl_condition` solution using `start_time` and `end_time` subtraction was discussed.
- https://opentelemetry.io/docs/specs/semconv/non-normative/db-migration/ - Verified `db.system` to `db.system.name` migration guide.
- https://opentelemetry.io/docs/specs/semconv/db/database-spans/#database-client-span-duration - Verified `db.system.name` (`postgresql` stable), `CLIENT` span kind, caller-observed duration including retries, and anchor `#database-client-span-duration`.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.166.0/otelcol-contrib_0.166.0_darwin_arm64.tar.gz - Ran end-to-end verification with official `otelcol-contrib` `v0.166.0`.

## Issues Found
No technical issues found.

## Review Notes
- Verified every URL and section anchor in `README.md`; all returned HTTP 200 and matched their referenced headings and source behavior.
- Executed `otelcol-contrib validate --config=collector.yaml` and ran `otelcol-contrib --config=collector.yaml` (`v0.166.0`) live with the exact `collector.yaml`, `send.py`, and `verify.py` snippets from the post. Validation succeeded with zero warnings/errors, and `verify.py` passed prior to Collector shutdown, confirming exactly traces 1, 2, and 4 (9 spans total) were retained unchanged while all 10 negative cases (including 1ns below threshold, slow HTTP with fast DB, long trace with fast DB, wrong kind, legacy `db.system`, other DB, missing start, reversed timestamps, resource-only attribute, and numeric attribute) were excluded.
- Also tested a split trace-level `and` control policy against the same 13-trace fixture, confirming it erroneously retains `slow_http_fast_db` and `long_trace_fast_db` traces.
- Checked formatting rules: zero em dashes, all fenced code blocks have language tags and balanced fences, valid heading hierarchy, no generic tag issues, and valid Mermaid `flowchart LR` and `sequenceDiagram` syntax.
