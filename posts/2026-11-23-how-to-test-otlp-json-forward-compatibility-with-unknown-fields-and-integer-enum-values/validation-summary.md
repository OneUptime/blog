# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, OTLP, JSON, Testing, Compatibility

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding
- https://protobuf.dev/programming-guides/json/
- https://protobuf.dev/programming-guides/enum/
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/v1.11.0/opentelemetry/proto/trace/v1/trace.proto
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/v0.166.0/pdata/ptrace/ptraceotlp/request.go
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/v0.166.0/exporter/debugexporter/README.md

## Review and checks

- Exact Collector config validation passed; generator ran and shell fences syntax checked.
- Five isolated ephemeral-loopback Collector0.166.0 runs each delivered exactly one span; HTTP200 and empty partialSuccess; known IDs,timestamps,resource,scope,marker survived.
- Unknown request/span members dropped; unknown numeric999 retained; enum name tolerated as2. Added file exporter allowed numeric assertions.
- All spawned Collector processes gracefully stopped; no external telemetry endpoint used.

## Corrections

- Shortened title to74characters
- Pinned implementation references to Collector0.166.0 and trace schemas1.11.0
- Added measured local receiver/exporter results and limitations; all five original code fences unchanged.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `44096a6819b451fe51d441738986a675159ac95ddcc6f1c3287461fedf28d426`
