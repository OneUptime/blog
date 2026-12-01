# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Observability, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://opentelemetry.io/docs/specs/otlp/
- https://opentelemetry.io/docs/specs/otel/resource/data-model/
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/common/v1/common.proto
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/trace/v1/trace.proto
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/main/exporter/debugexporter/README.md
- https://opentelemetry.io/docs/collector/configuration/
- https://opentelemetry.io/docs/collector/troubleshooting/
- https://curl.se/docs/manpage.html#--data-binary
- https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/trace/v1/trace.proto
- https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/common/v1/common.proto
- https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/debugexporter/README.md

## Review and checks

- Independently checked OTLP JSON field names, numeric enum, hex IDs, 64-bit string encoding, /v1/traces POST path and HTTP 200 partial-success behavior against official specification.
- Executed exact README Python generator and verified resource hierarchy, unique typed attributes, array representation, nonzero 16-byte trace and 8-byte span IDs, and one-millisecond duration.
- Bash command passed bash -n. Debug exporter settings and pipeline registration requirements independently checked against official documentation.
- Verified exact scoped title, allowed existing tags and balanced fences.
- Reviewed distinction between endpoint acceptance, stored attributes and query/index behavior; backend-specific verification is correctly left to its documented interfaces.
- Executed exact Python payload generator with stdlib
- Verified resource placement, oneof value shapes, string/int/bool/array values, ID lengths/nonzero and 1 ms duration
- Bash command syntax check passed; curl was not executed
- Existing tags and balanced fences verified

## Limitations

- No live Collector, ingestion endpoint, backend storage or query test performed.
- No installed OTLP decoder used; payload checked against official proto definitions and JSON encoding specification.
- Collector YAML is explicitly a fragment and was source-reviewed rather than run through a Collector binary.
- No live Collector or backend test
- Payload checked against official proto definitions, not an installed OTLP decoder
- Collector YAML is an intentionally partial configuration fragment

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `2df64d2d9068c0d71edf791a400c0ac178487c5ffc13e0fb2b6d8004bcd3d59b`
