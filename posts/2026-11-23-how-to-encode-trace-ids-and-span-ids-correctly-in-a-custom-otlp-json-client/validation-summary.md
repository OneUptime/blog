# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, OTLP, JSON, Node.js, Distributed Tracing

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding
- https://opentelemetry.io/docs/specs/otlp/#otlphttp-response
- https://protobuf.dev/programming-guides/json/#representation-of-each-type
- https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/trace/v1/trace.proto
- https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/logs/v1/logs.proto
- https://github.com/open-telemetry/opentelemetry-proto/blob/main/examples/trace.json
- https://nodejs.org/api/buffer.html#buffers-and-character-encodings
- https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/debugexporter/README.md
- https://opentelemetry.io/docs/collector/configuration/
- https://github.com/open-telemetry/opentelemetry-collector/blob/main/receiver/otlpreceiver/README.md
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/main/pdata/pcommon/spanid.go
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/main/pdata/ptrace/generated_span.go
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/main/pdata/internal/spanid.go

## Review and checks

- Applied substantive validate-posts.ts steps 1-3 by manually reviewing the full README as a technical post; did not execute the validation script.
- Independently browsed the cited official OTLP specification, protobuf schemas, upstream JSON example, ProtoJSON mapping, Node Buffer docs, and Collector debug exporter documentation. Confirmed hexadecimal native ID encoding, uppercase acceptance, required 16/8-byte nonzero span IDs, root-parent omission or empty value, optional log-context semantics, numeric enum fields, timestamp strings, HTTP request route/content type, partial success handling, and unstable debug formatting.
- Checked current Collector configuration documentation and OTLP receiver README for HTTP protocol, explicit loopback endpoint, pipeline references, and --config flag; checked curl --help all for the command flags.
- Extracted both JavaScript blocks into [local validation fixture] Bundled Node.js syntax check and complete execution passed, including all article assertions.
- Executed an independent 8/16-byte edge-case matrix covering last-byte-only nonzero IDs, leading zeros, non-string inputs, all-zero IDs, short/long/nonhex/newline/prefixed hex, wrong byte input types/sizes, and Uint8Array subviews. Verified UTF-8 text encoding produces 32 bytes while validated hex decoding produces 16.
- Independently decoded the generated JSON with Python and asserted exact trace/span bytes, omitted root parent, child-to-root relationship, both linked IDs, and nonnegative span durations.
- bash -n passed for the extracted curl command. Ruby YAML.safe_load parsed the Collector YAML and assertions confirmed the explicit endpoint, receiver/exporter pipeline references, and detailed debug verbosity.
- Confirmed title, description, and tags match writer manifest metadata; prose is useful and original with no copied passages observed. Confirmed balanced fenced blocks and that the new folder contains only README.md.

## Corrections

- Clarified the log-context condition: when a valid span ID is supplied, a valid trace ID should also be supplied. The previous wording could be read as requiring a span ID whenever a trace ID is present.

## Limitations

- No live Collector binary was installed or executed; no HTTP ingestion, debug exporter output, or backend correlation test was performed.
- YAML parsing and documentation comparison are not live Collector configuration validation.
- All fixture execution and scratch files were confined to /tmp; no live infrastructure was modified.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `36fb4af79ea594b7794c75dfd2cc8a996e988135d4c20f8167a971509371ee7c`
