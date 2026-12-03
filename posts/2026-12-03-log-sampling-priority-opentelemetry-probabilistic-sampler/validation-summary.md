# Validation Summary: Set Percentage-Based Log Priorities in OTel Probabilistic Sampler

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`) - `probabilistic_sampler`, `filter`, and `transform` processors
- OpenTelemetry Collector Core (`v0.166.0`) - `otlp_http` exporter, `processorhelper` metrics, and `otelconftelemetry` Prometheus metrics reader
- OpenTelemetry Transformation Language (OTTL) (`ottllog` context and `ottlfuncs`)
- OpenTelemetry Consistent Probability Sampling (`pkg/sampling`)
- OneUptime OTLP Log Ingestion

## Sources Consulted
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go` - Verified `neverSampler.randomnessFromLogRecord` (lines 115-120), `priorityFunc` and `logRecordToPriorityThreshold` (lines 240-271), `updateThreshold` refusal to lower existing thresholds, and absence of priority attribute deletion.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go` - Verified `commonShouldSampleLogic`, `fail_closed` ordering before `priorityFunc`, `missingRandomnessMethod.randomness()`, `makeSampler` `neverSampler` fallback (`pct == 0` and `uint32(pct * 163.84) == 0`), `equalizing`/`proportional`/`hash_seed` modes, policy label names (`sampling_priority`, `trace_id_hash`, `missing_randomness`), and debug log at line 513.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/tracesprocessor.go` - Verified trace `sampling.priority` hardcoded attribute name, binary `0` vs `> 0` behavior, `strconv.ParseFloat` string parsing, and span-only lookup.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/factory.go` and `config.go` - Verified default `sampling_precision: 4`, `fail_closed: true`, `attribute_source: traceID`, and config validation rules.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml` and `README.md` - Verified `beta` (traces) / `alpha` (logs) stability, `#sampling-priority` README claims contradicting source (`0` and `>= 100`), "Biased counts" warning, and `otelcol_processor_probabilistic_sampler_count_logs_sampled` metric name.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/probability.go`, `threshold.go`, `randomness.go`, and `oteltracestate.go` - Verified `MinSamplingProbability = 1 / 2^56`, `ErrProbabilityRange`, `AllProbabilitiesRandomness = 0xffffffffffffff`, `ErrInconsistentSampling` (`"cannot raise existing sampling probability"`), `math.Frexp` precision expansion, and every hex threshold value in the post's tables.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/filterprocessor/README.md` and `processor/transformprocessor/README.md` - Verified `log_conditions`, `log_statements`, `error_mode: ignore`, and OTTL context inference.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md`, `pkg/ottl/contexts/internal/ctxlog/log.go`, `pkg/ottl/compare.go`, and `pkg/ottl/ottlfuncs/README.md` - Verified `log.trace_id.string` encoding of empty trace IDs as 32 zeros, `SEVERITY_NUMBER_*` enums, `UUID()`, `Double()`, `IsMatch()`, `delete_key()`, and mixed int64/float64 comparison semantics.
- `https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml`, `README.md`, `processor/processorhelper/obsreport.go`, and `service/telemetry/otelconftelemetry/` - Verified canonical `otlp_http` exporter name (with `otlphttp` deprecated), `otelcol_processor_incoming_items`/`otelcol_processor_outgoing_items` metrics, and `service.telemetry.metrics.readers` Prometheus pull exporter config and default suffix suppression (`applyPrometheusDefaults`).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/38469` and `https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857` - Verified linked issue and discussion exist and match the topics referenced in the post.
- `https://oneuptime.com/docs/telemetry/open-telemetry` - Verified OneUptime OTLP endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` authentication header.

## Issues Found
No technical issues found.

## Review Notes
- Independently verified all code quotes, exact line numbers (`logsprocessor.go` lines 115-120 and 240-271, `sampler_mode.go` line 513), error messages, defaults, and README-vs-source contradictions against pinned OpenTelemetry Collector & Contrib `v0.166.0` sources.
- Reproduced all threshold hex values (`sampling_precision: 4`, `sampling_precision: 2`, and 14-bit `hash_seed` rounding) and `hash_seed` `neverSampler` underflow (`0.001`) using a standalone Go verification script implementing the exact `v0.166.0` formulas.
- Verified YAML syntax, OTTL regex escaping in plain YAML scalars, all 18 URLs (all returned HTTP 200 and referenced internal OneUptime blog posts exist in the repo using absolute `/view` URLs), arithmetic totals in all output blocks, Mermaid diagram syntax, heading hierarchy, code fence language tags, and absence of em dashes or disallowed generic tags.
