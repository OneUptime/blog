# Validation Summary: Prevent Catch-All Rules from Hiding Adaptive Tail-Sampling Error Rules

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- Adaptive Tail Sampling Processor (`adaptive_tail_sampling`)
- OpenTelemetry Transformation Language (OTTL, `ottlspan` context)
- W3C TraceState & OpenTelemetry Consistent Probability Sampling (`ot=rv`, `ot=th`)
- OTLP/HTTP JSON Receiver (`otlp`) and File Exporter (`file`)
- Python 3 (`urllib.request`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md - Verified `#rules` first-match semantics, `#how-it-works` lifecycle, `always_sample` and `probabilistic` samplers, output attributes (`otelcol.processor.adaptive_tail_sampling.rule` and `.trigger`), and upstream `ot=th` monotonicity.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/metadata.yaml - Verified `alpha` stability for `traces` and `contrib` distribution membership in `v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go - Verified `warnUnreachableRules` at line 296 (exact warning message and fields `rule` and `unreachable_rules`), `decideTrace` at line 909, `evaluate` first-match loop at line 1034, `effectiveThreshold`, and `updateTraceState`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go - Verified `RuleConfig.validateMatch` at line 389 rejecting `match` on no-condition catch-all rules, and `Config`/`SamplerConfig` schema and defaults.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/rules.go - Verified rule condition matching and empty-condition catch-all behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/sampler.go - Verified `NewAlwaysSample` (rate `1`) and `NewDeterministic(25)` (rate `4`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/threshold.go - Verified `ShouldSample` (`th <= rv`), `AlwaysSampleThreshold.TValue()` (`"0"`), and trailing-zero trimming.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/probability.go - Verified `ProbabilityToThreshold(0.25)` produces `0xc0000000000000` (`th:c`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/oteltracestate.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/w3ctracestate.go - Verified `ot=rv`/`ot=th` parsing, monotonicity in `UpdateTValueWithSampling`, and vendor key preservation on serialization.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlspan/README.md - Verified `span.status.code` and `STATUS_CODE_ERROR` (`2`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/factory.go - Verified `file` exporter options (`path`, `flush_interval`) and file open/append behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` validation behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49311 - Verified the development-to-alpha tracking issue exists and is closed.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.166.0/otelcol-contrib_0.166.0_darwin_arm64.tar.gz - Executed live validation runs against the official `otelcol-contrib` `v0.166.0` binary.

## Issues Found
No technical issues found.

## Review Notes
- Executed `otelcol-contrib v0.166.0 validate --config=collector.yaml` and ran the exact `collector.yaml` and `probe.py` from the post against a live Collector instance; all assertions passed while the Collector was running (`wrong trace IDs: [2, 3] span counts by rule: {'baseline': 4}` and `fixed trace IDs: [1, 2, 3] span counts by rule: {'errors': 4, 'baseline': 2}`).
- Confirmed the exact startup warning is emitted only by `adaptive_tail_sampling/wrong` (`catch-all rule (no conditions) is followed by other rules that will never be reached; move it to the end of the rules list`, with `rule: baseline` and `unreachable_rules: 1`).
- Confirmed the two additional claims live: adding `conditions: ['true']` to the leading `baseline` rule still produced the wrong-order output while emitting no unreachable-rule warning, and adding `match: any_span` to a no-condition catch-all rule failed `validate` with `rule "baseline": match cannot be set on a catch-all rule (no conditions)`.
- Verified all 11 links (including pinned GitHub source line numbers/anchors and absolute OneUptime sibling blog post URLs ending in `/view`) return HTTP 200 and point to accurate targets.
- Verified formatting compliance: no em dashes, all 5 fenced code blocks have language tags (`mermaid`, `yaml`, `bash`, `python`), valid heading hierarchy (`#` -> `##`), no unclosed code fences, no `<S>`/`<B>`/`<I>`/`<U>` generics, and valid Mermaid flowchart syntax.
