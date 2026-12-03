# Validation Summary: Trigger Adaptive Tail Sampling for Spans with External Parents

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- Adaptive Tail Sampling Processor (`adaptive_tail_sampling`)
- OpenTelemetry Transformation Language (OTTL) (`ottlspan` context and `IsRootSpan()`)
- OTLP/HTTP JSON trace ingestion and `file` exporter (`fileexporter`)
- W3C TraceState consistent probability sampling (`ot=rv`, `ot=th`)
- Python 3 (`urllib.request`, `json`, `pathlib`)

## Sources Consulted
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/metadata.yaml` - Verified `adaptive_tail_sampling` alpha stability for traces in the `contrib` distribution and telemetry metrics.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49311` - Verified closed alpha tracking issue for `processor/adaptive_tail_sampling`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go` - Verified `root_span_condition` (starting at line 103), `trace_timeout`, `decision_delay`, `num_traces`, `rules`, `always_sample`, `Validate()`, and `defaultRootSpanCondition = "IsRootSpan()"`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/factory.go` - Verified processor defaults (`span_limit`, `decision_cache`, etc.).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go` - Verified `evalRootSpanCondition` (line 760), `trigger` (lines 788-823), `_root_span_condition` eval-error label, post-batch `trace_timeout` timer arming, `span_limit` immediate trigger, eviction behavior (`decideEvicted`), output attributes (`otelcol.processor.adaptive_tail_sampling.rule` and `.trigger`), and `root.` fingerprint evaluation across all matching spans.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor_test.go` - Verified root-span condition tests starting at line 1120 (`TestProcessor_RootSpanCondition_CustomExpression` and `TestProcessor_RootSpanCondition_NonMatchingHoldsForTimeout`).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md` - Verified `#how-it-works` lifecycle documentation, `root_span_condition`, output attributes, and `root.` fingerprint selectors.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/key.go` and `selector.go` - Verified `root.`-scoped fingerprint extraction collects attributes across all spans matching `root_span_condition`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_is_root_span.go`, `pkg/ottl/compare.go`, `pkg/ottl/grammar.go`, `pkg/ottl/parser.go`, and `pkg/ottl/contexts/ottlspan/README.md` - Verified `IsRootSpan()` checks `ParentSpanID().IsEmpty()`, `SPAN_KIND_SERVER` enum value (`2`), missing/wrong-type equality returning `false` without error, and whitespace/newline elision for multi-line YAML folded OTTL expressions.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/threshold.go`, `oteltracestate.go`, and `w3ctracestate.go` - Verified `AlwaysSampleThreshold` (`th:0`), `UpdateTValueWithSampling`, and W3C TraceState serialization preserving vendor entries.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go`, `factory.go`, `file_exporter.go`, and `README.md` - Verified `file` exporter options (`path`, `flush_interval`) and default `append: false` (truncate on startup when `rotation` is unset).
- `https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go`, `command_validate.go`, `service/service.go`, `service/telemetry/otelconftelemetry/config.go`, `receiver/otlpreceiver/config.go`, and `pdata/v1.72.0` JSON marshalers - Verified `--version`, `validate --config=...`, `"Everything is ready"` startup log, `service.telemetry.metrics.level: none`, OTLP/HTTP receiver config, and OTLP/JSON serialization matching `probe.py`.
- `https://github.com/open-telemetry/opentelemetry-collector-releases/blob/v0.166.0/distributions/otelcol-contrib/manifest.yaml` - Verified `v0.166.0` release includes `adaptivetailsamplingprocessor v0.166.0`.
- `https://opentelemetry.io/docs/specs/otel/trace/api/` - Verified tracing API specification URL.
- `https://oneuptime.com/blog/post/2026-12-01-preserve-rare-trace-patterns-adaptive-fingerprints/view` - Verified internal cross-link resolves to the published adaptive fingerprints guide covering `root.` selectors.

## Issues Found
- **Inaccurate description of `fileexporter` restart behavior (line 225)**: After instructing the reader to stop the Collector with Ctrl-C, the text stated "Use a new directory on the next run so appended output cannot contaminate the assertions." In Collector Contrib `v0.166.0`, `fileexporter` defaults to `append: false` and disables rotation when `rotation` is omitted, so restarting the Collector truncates `default.jsonl` and `custom.jsonl` rather than appending to them; contamination comes from leftover files in the directory or from re-running `probe.py` against an already-running Collector (which hits the decision cache and appends to the open files). Updated line 225 in `README.md` to advise using a new directory and a fresh Collector process so leftover files, cached decisions, or repeated writes to a running Collector cannot contaminate the assertions.

## Review Notes
- All 11 URLs (including every pinned `v0.166.0` GitHub source file, line anchor `#L103`/`#L1120`/`#L790`/`#L760`, `#how-it-works` anchor, OTel spec link, and OneUptime blog link) returned HTTP 200 and pointed accurately to the claimed documentation or code.
- `collector.yaml` uses valid Collector Contrib `v0.166.0` configuration keys and valid OTTL syntax; `probe.py` parses cleanly with Python 3 and passed simulated verification against OTLP/JSON `pdata v1.72.0` marshaling (including empty resource attributes, W3C TraceState key reordering, and `adaptive_tail_sampling` span annotations).
- Formatting checks passed: no em dashes, valid heading hierarchy, language tags on all fenced code blocks, no unclosed fences, no `<S>`/`<B>`/`<I>`/`<U>` generics, and valid Mermaid `flowchart TD` diagrams.
