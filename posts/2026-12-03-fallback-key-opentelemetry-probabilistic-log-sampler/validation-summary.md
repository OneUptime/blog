# Validation Summary: Choose a Fallback Key for Logs Without Trace IDs in OTel Probabilistic Sampler

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- Probabilistic Sampling Processor (`probabilistic_sampler`)
- Transform Processor (`transform`) and OTTL (`pkg/ottl`, `ottlfuncs`)
- OTLP HTTP Exporter (`otlp_http`)
- OTEP 235 Consistent Probability Sampling
- OpenTelemetry Collector Internal Telemetry (Prometheus Pull Exporter)
- OneUptime OTLP Log Ingestion

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml - Verified component stability (`beta` for traces, `alpha` for logs) and `processor_probabilistic_sampler_count_logs_sampled` metric definition.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/factory.go - Verified `FailClosed: true` default, `defaultAttributeSource` (`traceID`), and `defaultPrecision` (`4`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/config.go - Verified configuration keys (`sampling_percentage`, `hash_seed`, `mode`, `fail_closed`, `sampling_precision`, `attribute_source`, `from_attribute`, `sampling_priority`), stale Go comment on `FailClosed`, and `Config.Validate()` accepting `from_attribute` alongside `equalizing`/`proportional`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go - Verified `ErrMissingRandomness` (`"missing randomness"`), `ErrRandomnessInUse` (`"item has sampling randomness, equalizing or proportional mode recommended"`), `samplerError` debug-level logging at line 488, 14-bit (`0x4000` = 16,384 buckets) FNV-1a hashing, policy label names (`missing_randomness`, `trace_id_hash`, `trace_id_w3c`, `sampling_randomness`, `sampling_priority`, `<from_attribute>`), `neverSampler` behavior at `sampling_percentage: 0`, and `getBytesFromValue` conversion.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go - Verified `hashingSampler.randomnessFromLogRecord` reading `logRec.Attributes()` only (never `Resource().Attributes()`), empty-byte rejection, `consistentTracestateCommon.randomnessFromLogRecord` ignoring `from_attribute`, `hash_seed` writing `sampling.randomness` and `sampling.threshold`, and `logRecordToPriorityThreshold` accepting only `int`/`double` values in `(0, 100]` after `fail_closed`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/fnvhasher.go - Verified `fnv.New32a()` (FNV-1a) with little-endian `seed` prefix.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md - Verified README reference to `service.instance.id` resource attribute and Warnings section on `sampling_priority` bias.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/threshold.go, `randomness.go`, and `probability.go` - Verified 56-bit / 14-hex-char `sampling.randomness` encoding, `T <= R` (`ShouldSample`), `AlwaysSampleThreshold` (`"0"`), and 20% threshold hex values (`ccd` for `hash_seed`, `cccd` for `equalizing`/`proportional`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md - Verified flat `log_statements` syntax, `error_mode: ignore`, `UUID()`, `Substring()`, `SHA256()` (lowercase hex via `func_sha256.go`), `set()`, `delete_key()`, and `TraceID(0x00000000000000000000000000000000)`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxlog/log.go and `symbols.go` - Verified `log.trace_id.string` encodes 16 zero bytes as `"00000000000000000000000000000000"` and `SEVERITY_NUMBER_ERROR` symbol definition.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml, `README.md`, and `factory.go` - Verified `otlp_http` canonical exporter name replacing deprecated `otlphttp` alias, `/v1/logs` path composition, and `confighttp` `headers` + `${env:VAR}` syntax.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/factory.go, `config_test.go`, and `processor/processorhelper/obsreport.go` - Verified `service.telemetry.metrics.readers` Prometheus pull config preserving `WithoutTypeSuffix: true`, and `otelcol_processor_incoming_items` / `otelcol_processor_outgoing_items` with `otel_signal` and `processor` labels.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857 - Verified discussion topic on sampling logs based on tail-sampled trace IDs.
- https://oneuptime.com/docs/telemetry/open-telemetry - Verified OneUptime OTLP base endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` authentication header.

## Issues Found
No technical issues found.

## Review Notes
- Verified every configuration field, default value, error message, policy label, threshold encoding (`ccd`, `cccd`, `0`), and code behavior directly against pinned `opentelemetry-collector-contrib v0.166.0` and `opentelemetry-collector v0.166.0` Go sources.
- Verified both YAML configuration blocks parse cleanly and produce valid OTTL statements and Collector `v0.166.0` pipeline configurations.
- Verified all 12 markdown URLs (GitHub pinned source files, Discussion #45857, OneUptime docs, and both absolute internal OneUptime blog post links) resolve with HTTP 200 and no relative `/blog/` links remain.
- Verified formatting compliance: no em dashes, valid heading hierarchy (H1 -> H2 -> H3), all fenced code blocks properly closed with language tags, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, valid Mermaid diagrams, and internally consistent sample metric arithmetic and probability formulas.
