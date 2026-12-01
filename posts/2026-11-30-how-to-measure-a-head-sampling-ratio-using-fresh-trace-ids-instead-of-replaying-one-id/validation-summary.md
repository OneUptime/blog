# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Go, Sampling, Testing

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://www.github.com/nawazdhandala
- https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/trace/sampling.go
- https://opentelemetry.io/docs/specs/otel/trace/sdk/#traceidratiobased
- https://pkg.go.dev/crypto/rand#Read
- https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/go.mod
- https://www.itl.nist.gov/div898/handbook/eda/section3/eda366i.htm

## Review and checks

- Read current tracing sampler deprecation/compatibility specification, Go v1.47.0 sampler implementation and module requirement, crypto/rand docs and NIST binomial statistics reference.
- Compiled and ran exact article Go program using SDK/API v1.47.0 with Go 1.26.0. Created 10000 unique valid random IDs; fresh roots sampled 1015/10000 (10.15%), replayed first ID 0/10000 with stable-decision assertions.
- Endpoint ratios 0 and 1 asserted across all 10000 IDs. ParentBased remote unsampled and sampled controls asserted 0/10000 and 10000/10000 respectively.
- Arithmetic check: sqrt(10000*0.1*0.9)=30, two-standard-deviation count band 940–1060.

## Limitations

- Direct actual sampler measurement, no span/exporter/Collector pipeline. Fresh random counts vary; example deliberately does not use a narrow probabilistic pass/fail gate.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `fce85a54d7c53e41c3ff1d0eb98f32f252b48d73b8035bfdcfe86c0af3431f96`
