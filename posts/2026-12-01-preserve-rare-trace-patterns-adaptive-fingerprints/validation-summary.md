# Validation Summary: Keep Rare Trace Patterns with Adaptive Sampling Fingerprints

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- `adaptive_tail_sampling` processor (alpha, traces)
- Honeycomb `dynsampler-go` (`v0.6.4`: `EMASampleRate`, `EMAThroughput`, `WindowedThroughput`)
- OpenTelemetry Consistent Probability Sampling (`ot=rv`, `ot=th` W3C TraceState)
- OTLP/HTTP JSON trace ingestion and `file` exporter

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/go.mod - Verified pinned `github.com/honeycombio/dynsampler-go v0.6.4` dependency.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/metadata.yaml - Verified component type `adaptive_tail_sampling`, `alpha` stability for `traces`, `contrib` distribution, and telemetry metric names (`keyspace_size`, `traces_sampled`, `trace_span_count`, `decision_sample_rate`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/selector.go - Verified scoped selector syntax (`resource`, `scope`, `span`, `any` with optional `root.` prefix) and rejection of `root.attributes[...]`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/key.go - Verified `ExtractKey` string conversion, deduplication, sorting, `,` value separator, `•` field separator, `<missing>` placeholder, and lack of escaping/type tagging.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go - Verified `max_keys` default (`500`) and unlimited (`0`), `initial_sampling_percentage` default (`10`), `record_fingerprint` options (`none`, `value`, `hash`), `defaultRootSpanCondition` (`IsRootSpan()`), and `adaptive_percentage` / `adaptive_throughput` field validation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go - Verified `fingerprintToken` (first 8 bytes of SHA-256 hex-encoded to 16 chars), span attribute keys (`otelcol.processor.adaptive_tail_sampling.{rule,trigger,fingerprint}`), span-count weighting (`pt.spanCount`), and equalizing `ot=th` composition.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/sampler.go - Verified `dynsamplerWrapper` `GetSampleRateMulti(key, spanCount)` forwarding and `fallbackRate` substitution for non-positive rates returned by `WindowedThroughput`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md - Verified `#recording-the-fingerprint` anchor, fingerprint/sampling documentation, and the blanket overflow warning under `### Fingerprints` that does not apply to `windowed`.
- https://github.com/honeycombio/dynsampler-go/blob/v0.6.4/emasamplerate.go - Verified `EMASampleRate` warmup (`GoalSampleRate`), unseen-key (`1`), `MaxKeys` admission on `currentCounts`, and `movingAverage` aging behavior.
- https://github.com/honeycombio/dynsampler-go/blob/v0.6.4/emathroughput.go - Verified `EMAThroughput` warmup (`InitialSampleRate`), unseen-key (`1`), and `MaxKeys` admission on `currentCounts`.
- https://github.com/honeycombio/dynsampler-go/blob/v0.6.4/windowedthroughput.go - Verified `WindowedThroughput` returning `0` on warmup, unseen keys, and `MaxKeys` overflow (mapped to `InitialSamplingRate` by the Collector wrapper).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/threshold.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/probability.go - Verified 56-bit threshold math (`rate=4` -> `th:c`, `rate=10` -> `th:e6666666666666`, `rate=1` -> `th:0`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/factory.go - Verified `file` exporter configuration (`path`, `flush_interval`) and file writing/append behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` config validity in Collector `v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48898 - Verified original `processor/dynamic_sampling` proposal title and link.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Executed official `otelcol-contrib v0.166.0` (`darwin_arm64`) binary live against `collector.yaml`, `probe.py`, and the bounded learning fixture.
- https://oneuptime.com/blog/post/2026-12-01-choose-fixed-or-adaptive-tail-sampling/view - Verified live destination (`Choose Fixed Policies or Alpha Adaptive Tail Sampling`) and absolute URL format.

## Issues Found
No technical issues found.

## Review Notes
- Executed the verbatim `collector.yaml` and `probe.py` from `README.md` against the official `otelcol-contrib v0.166.0` release binary: `otelcol-contrib validate --config=collector.yaml` exited `0`, and `python3 probe.py` exited `0` with `Verified 12 spans, three fingerprints, and the cold-start drop`.
- Independently reproduced the bounded learning experiment (10% goal, 2s EMA adjustment interval, 100 common two-span traces + 1 rare two-span trace) on `otelcol-contrib v0.166.0` and confirmed follow-up probes produced `th:e6666666666666` (low-rv dropped) for the common pattern and `th:0` (low-rv kept) for the rare pattern.
- Verified all 12 external/internal URLs return HTTP 200 and point to valid destinations, including the `#recording-the-fingerprint` anchor and the OneUptime cross-link.
- Verified formatting compliance: no em dashes, all 5 fenced code blocks have language tags and are properly closed, heading hierarchy is valid (`H1` -> `H2`), no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and both Mermaid diagrams (`flowchart LR` and `flowchart TD`) are syntactically valid.
