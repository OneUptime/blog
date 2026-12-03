# Validation Summary: Preserve Sampling Thresholds Through Tail-Sampling Rate Limiters

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`, `otelcol-contrib`)
- Tail Sampling Processor (`tail_sampling`, `processor.tailsamplingprocessor.usetracestate` alpha feature gate)
- OpenTelemetry Consistent Probability Sampling & W3C TraceState (`ot=rv:...;th:...`)
- OTLP/HTTP JSON receiver (`otlp`) and File Exporter (`file`)
- Python 3 standard-library test harness (`urllib.request`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/metadata/generated_feature_gates.go - Verified `processor.tailsamplingprocessor.usetracestate` registration, alpha stage (disabled by default), and behavior description.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#tracestate-handling - Verified `#tracestate-handling` anchor, `rate_limiting`/`bytes_limiting` behavior, `and` vs `composite` handling, and `sample_on_first_match` warning.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/budget_limiting.go - Verified descending-randomness batch sorting, token consumption, `firstRejected + 1` threshold calculation, tie discarding, oversized-trace exclusion, `AlwaysSampleThreshold`/`NeverSampleThreshold` edge cases, and the extrapolation caution comment at lines 136-143.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/rate_limiting.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/bytes_limiting.go - Verified `useTraceState` feature-gate switch between `budgetLimiter` and legacy per-trace token-bucket limiters, and span-count vs `ProtoMarshaler.TracesSize` trace cost units.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/probabilistic.go - Verified `resolveRandomness` (lines 134-139) and `scanOTelTracestate` (lines 158-187) behavior (first usable explicit `rv`, fallback to trailing 56 bits of trace ID).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go - Verified `makeDecision` (line 901), smallest local threshold aggregation, hard-drop precedence, `span-ingest` stateful-policy rejection (lines 257-259), and late-span threshold reuse across both live-decision (`processTrace`) and sampled decision-cache (`processCachedTrace`) paths.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/util.go - Verified `WriteEffectiveThreshold` (lines 118-142), preservation of stricter incoming thresholds via `UpdateTValueWithSampling`, and skipping of unparseable `tracestate`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/and.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/composite.go - Verified `batchAnd` candidate filtering for nested limiters and `Composite` fallback to always-sample reporting.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified every YAML configuration key (`sampling_strategy`, `decision_wait`, `decision_wait_after_root_received`, `drop_pending_traces_on_shutdown`, `num_traces`, `num_shards`, `sample_on_first_match`, `decision_cache.sampled_cache_size`, `rate_limiting.spans_per_second`, `rate_limiting.burst_capacity`, `file.path`, `file.flush_interval`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/threshold.go, `randomness.go`, and `oteltracestate.go` - Verified 56-bit `Threshold`/`Randomness` encoding, trailing-zero stripping in `TValue()`, `ShouldSample` (`th <= rnd`), and `UpdateTValueWithSampling` monotonic strictness check.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified `#v01600` entry for PR #49979 / Issue #49710 and `#v110v01620` entry for late-span threshold reuse (#50623).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49710 and https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49979 - Verified issue's initial sliding-window/EMA proposal and PR #49979 (`Fixes #49710`) shipping the batch-ranking approach.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go, `command_validate.go`, `flags.go`, `featuregate/flag.go`, `service/telemetry/otelconftelemetry/config.go`, and `pdata/internal/generated_proto_span.go` - Verified CLI subcommands/flags (`--version`, `validate`, `--feature-gates=+...`, `--config=...`), `service.telemetry.metrics.level: none`, and exact OTLP JSON span serialization fields.
- https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/ and https://opentelemetry.io/docs/specs/otel/trace/tracestate-handling/#sampling-threshold-value-th - Verified 56-bit `R`/`T` semantics, `R >= T` rule, `th:c` = `0xc0000000000000` example, and `#sampling-threshold-value-th` anchor.
- https://oneuptime.com/blog/post/2026-08-25-unbiased-metrics-tail-sampling/view - Verified live destination (HTTP 200) and matching local blog post.

## Issues Found
- **Stale line anchor in `probabilistic.go` link (line 90)**: `probabilistic.go#L143` in `v0.166.0` pointed to a comment inside `traceIDOf` instead of randomness resolution. Updated to `#L134-L139` (`resolveRandomness`).
- **Stale line anchor in `util.go` link (line 92)**: `util.go#L105` in `v0.166.0` pointed inside `SetBoolAttrOnScopeSpans` instead of the threshold writer. Updated to `#L118-L142` (`WriteEffectiveThreshold`).
- **Imprecise line anchor in `processor.go` stateful-policy link (line 226)**: `processor.go#L259` pointed only to the closing brace `}` of the `if` check. Updated to `#L257-L259` to highlight the full stateful-policy check.
- **Stale line anchor in `budget_limiting.go` link (line 232)**: `budget_limiting.go#L132` pointed to the closing brace `}` of the tie-discarding loop rather than the extrapolation caution comment. Updated to `#L136-L143` so the link lands directly on the caution comment and threshold calculation.

## Review Notes
- All technical claims regarding OpenTelemetry Collector Contrib `0.166.0`, the `processor.tailsamplingprocessor.usetracestate` alpha feature gate, `rate_limiting`/`bytes_limiting` batch threshold calculation, `and` vs `composite` behavior, `span-ingest` rejection, `sample_on_first_match` caveat, oversized-trace exclusion, malformed `tracestate` skipping, and late-span threshold reuse (`0.162.0`) matched the pinned `v0.166.0` source code.
- Verified YAML configuration keys, CLI commands, OTLP JSON round-trip field compatibility with `pdata` `v0.166.0`, Python syntax and execution of `verify.py` against simulated Collector output, Mermaid diagram syntax, heading hierarchy, fenced code block language tags, absence of em dashes, and all 18 links.
