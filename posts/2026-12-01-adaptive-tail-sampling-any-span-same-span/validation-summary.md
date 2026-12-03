# Validation Summary: Choose any_span or same_span in Adaptive Tail Sampling

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib `v0.166.0` (`adaptive_tail_sampling` processor, `otlp` receiver, `file` exporter)
- OpenTelemetry Transformation Language (OTTL) in the `ottlspan` context
- OpenTelemetry Protocol (OTLP/HTTP JSON) and W3C TraceState (`ot=rv:...;th:...`)
- Python 3 standard library (`urllib.request`, `json`, `pathlib`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49311 - Verified closed tracking issue for graduating `adaptive_tail_sampling` from development to alpha.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/metadata.yaml - Verified `adaptive_tail_sampling` alpha stability for traces, contrib distribution membership, and `processor_adaptive_tail_sampling_ottl_eval_errors` telemetry metric.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/rules.go - Verified `any_span` (default) vs `same_span` matching logic, requirement that all conditions match in both modes, and runtime evaluation error handling (`recordEvalErr`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/rules_test.go - Verified unit tests covering split-span matching, single-span co-located matching, and default `any_span` mode.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go#L389 - Verified `RuleConfig.validateMatch` rejects modes other than `any_span`/`same_span` and rejects setting `match` on a catch-all rule with no conditions, plus top-level config fields (`trace_timeout`, `decision_delay`, `num_traces`, `rules`, `sampler`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go - Verified first-match rule evaluation with final sampler decision, default root-span trigger (`root_span`), span attribute annotations (`otelcol.processor.adaptive_tail_sampling.rule` and `.trigger`), unreachable catch-all rule warning, and `MutatesData: true` capability.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md - Verified official processor behavior documentation, rule condition syntax, and output attribute contract.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/sampler.go - Verified `always_sample` returns sample rate `1`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/threshold.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/w3ctracestate.go - Verified `AlwaysSampleThreshold.TValue()` encodes `th:0` and `W3CTraceState.Serialize` preserves `vendor=keep` and `ot=rv:...;th:0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/compare.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlspan/README.md - Verified `span.status.code == STATUS_CODE_ERROR`, `resource.attributes["service.name"]`, `and` conjunction syntax, and non-matching equality semantics for missing (`nil`) and mismatched-type attribute values.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path` and `flush_interval` configuration keys and JSONL export behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go, https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go, https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/service.go, https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/internal/fanoutconsumer/traces.go, and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/generated_proto_span.go - Verified `service.telemetry.metrics.level: none`, CLI flags (`--version`, `validate --config=...`), `"Everything is ready"` log output, fanout trace cloning for mutating processors, and OTLP JSON serialization schema.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified Collector Contrib release `v0.166.0` exists.

## Issues Found
No technical issues found.

## Review Notes
- Every technical claim about `any_span`, `same_span`, OTTL conjunctions, catch-all rule validation, first-match finality, runtime evaluation errors, decision annotations, and TraceState preservation matches the pinned OpenTelemetry Collector Contrib `v0.166.0` source code verbatim.
- Both YAML configuration snippets parse cleanly, and `probe.py` passes Python syntax validation as well as a dry-run simulation of Collector `v0.166.0` output (confirming exact trace/span counts, attribute annotations, and parsed `traceState` comparison).
- All 6 external and internal URLs return HTTP 200, internal OneUptime blog links use the full `https://oneuptime.com/blog/post/<slug>/view` format and accurately reflect the linked guides, and all Markdown/Mermaid/formatting checks pass with no edits needed.
