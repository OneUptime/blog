# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Observability, JavaScript

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://open-telemetry.github.io/opentelemetry-js/interfaces/_opentelemetry_resources.Resource.html
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v2.0.1/packages/opentelemetry-resources/src/ResourceImpl.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v2.0.1/packages/opentelemetry-sdk-trace-base/src/export/SimpleSpanProcessor.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v2.0.1/packages/opentelemetry-sdk-trace-base/src/export/BatchSpanProcessorBase.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v2.0.1/packages/opentelemetry-sdk-trace-base/src/export/SpanExporter.ts
- https://opentelemetry.io/docs/specs/otel/trace/sdk/#span-exporter
- https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-sdk-trace-base/src/export/SimpleSpanProcessor.ts
- https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-sdk-trace-base/src/export/BatchSpanProcessorBase.ts
- https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-sdk-trace-base/src/export/SpanExporter.ts
- https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-resources/src/ResourceImpl.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/packages/opentelemetry-resources/src/ResourceImpl.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/doc/upgrade-to-2.x.md

## Review and checks

- Independently verified pending-attribute API, never-reject wait contract, early snapshot behavior and rejected-value omission against official interface and versioned implementation.
- Verified SimpleSpanProcessor and BatchSpanProcessor wait before invoking exporters in the linked 2.0.1 release.
- Extracted exact README helper and wait fixture into a separate review directory and executed with resources 2.0.1: passed.
- Extracted exact exporter method and independently exercised successful and rejected transport promises: callback result and exactly-once checks passed.
- Rejected attribute promise is omitted after wait while synchronous service.name remains.
- Verified exact scoped title, existing tags and README-only post directory.
- Extracted and executed the exact README helper and pending-resource test with @opentelemetry/resources 2.0.1; passed.
- Executed the exact export method fragment inside a fixture class with real ExportResultCode; success and rejected transport results passed, failure callback called exactly once.
- Verified two distinct pending resources both resolve before serialization.
- Verified a rejected detected attribute is omitted while a synchronous service.name remains.
- Verified all three tags exist in Tags.md.

## Limitations

- No live span generation, network export or backend checks performed.
- No complete exporter shutdown, forceFlush, cancellation or timeout implementation tested; README labels the code as a method fragment.
- Runtime checks use @opentelemetry/resources 2.0.1, with no claim it is the latest release.
- No live SDK span generation, backend delivery, shutdown or flush lifecycle test; examples explicitly label the span-shaped test fixture and exporter method fragment.
- The directly executed resource dependency is 2.0.1, not a claim that it is the latest release.
- The initial node command was unavailable on PATH; reran successfully with the bundled Node executable.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `ac7bc02e4385fe9a2a96569a752ab00c55172eb34d11b7647a8be6d7ebe1a680`
