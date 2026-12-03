# Validation Summary: Validate Tail-Sampling Thresholds Across Overlapping Policies

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- Tail Sampling Processor (`tail_sampling`, `processor.tailsamplingprocessor.usetracestate` feature gate)
- OpenTelemetry TraceState Probability Sampling (`rv` and `th` fields in W3C `tracestate`)
- OTLP/HTTP JSON receiver and File Exporter (`file`)
- Python 3 verification scripts (`urllib.request`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#tracestate-handling - Verified `processor.tailsamplingprocessor.usetracestate` alpha gate behavior, `sampling_strategy` (`trace-complete` vs `span-ingest`), `sample_on_first_match` warning, and policy semantics.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go - Verified drop policy reordering (`loadSamplingPolicies`), OR-minimum threshold reduction (`makeDecision` at `#L901`), startup warning when combining `sample_on_first_match` with `usetracestate`, `drop_pending_traces_on_shutdown`, and first-terminal-keep exit in `makeDecisionOnSpanIngest` (`#L993`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/and.go - Verified `And.EvaluateWithThreshold` (`#L56`) reports the largest (most aggressive) subpolicy threshold via `ThresholdGreater`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/util.go - Verified `WriteEffectiveThreshold` (`#L112`) rewrites `th` and preserves stricter upstream thresholds when `UpdateTValueWithSampling` returns `ErrInconsistentSampling`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/metadata/generated_feature_gates.go - Verified all YAML configuration keys, defaults, and the `processor.tailsamplingprocessor.usetracestate` alpha feature gate registration.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/probabilistic.go, `status_code.go`, `drop.go`, `boolean_tag_filter.go`, and `pkg/samplingpolicy/samplingpolicy.go` - Verified probabilistic threshold calculation, `AsThresholdEvaluator` returning `AlwaysSampleThreshold` (`th:0`) for filter policies like `status_code`, and drop evaluation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/threshold.go, `probability.go`, `randomness.go`, and `oteltracestate.go` - Verified 56-bit rejection threshold math (`0x80000000000000` -> `th:8` for 50%, `0xc0000000000000` -> `th:c` for 25%), `T <= R` decision rule, and `UpdateTValueWithSampling` monotonic threshold guard.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path` and `flush_interval` configuration keys for `file/or` and `file/and`.
- https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/ - Verified consistent probability sampling specification (`R >= T`, rejection threshold encoding, trailing-zero omission).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48898 - Verified the discussion distinguishing first-matching-rule final-decision semantics (`dynamic_sampling` proposal) from `tail_sampling`'s multi-policy model.
- https://oneuptime.com/blog/post/2026-08-25-unbiased-metrics-tail-sampling/view - Verified the linked internal OneUptime blog post exists and returns HTTP 200.

## Issues Found
- In `README.md` line 27, the pinned `v0.166.0` threshold writer link pointed to `util.go#L105` (inside the unrelated `SetBoolAttrOnScopeSpans` helper) instead of `WriteEffectiveThreshold` starting at `util.go#L112`. Updated the anchor to `#L112`.
- In `README.md` line 27, the pinned `v0.166.0` AND evaluator link pointed to `and.go#L51` (`And.Evaluate`, which discards the threshold) instead of `And.EvaluateWithThreshold` starting at `and.go#L56`. Updated the anchor to `#L56` so all three pinned source links consistently target the GoDoc comments of the functions implementing the threshold logic.

## Review Notes
- Executed the exact `collector.yaml`, `otelcol-contrib validate`, `send.py`, and `verify.py` from `README.md` against the official `otelcol-contrib` `v0.166.0` binary (`darwin/arm64`) in an isolated temporary directory: config validation passed, and the positive test passed with 10 OR spans and 6 AND spans matching every expected `th` and unchanged field.
- Executed the negative control (`tail_sampling/or.sample_on_first_match: true`): the Collector emitted the expected startup warning, retained the exact same 5 OR traces (10 spans) and 3 AND traces (6 spans), wrote `th:c` on OR traces 1 and 4 instead of `th:8` and `th:0`, and `verify.py` failed as documented.
- Verified formatting checks: no em dashes, all fenced code blocks have language tags, valid heading hierarchy, no unclosed code fences, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, valid Mermaid flowcharts, and all external/internal URLs resolve cleanly.
