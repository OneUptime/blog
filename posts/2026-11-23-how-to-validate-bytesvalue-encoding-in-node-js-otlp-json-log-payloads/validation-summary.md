# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, OTLP, Node.js, JSON, Logging

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://protobuf.dev/programming-guides/json/#representation-of-each-type
- https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding
- https://nodejs.org/api/buffer.html#buftojson
- https://github.com/open-telemetry/opentelemetry-js/issues/6190
- https://github.com/open-telemetry/opentelemetry-js/pull/6348
- https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md#02120
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-logs-otlp-http/src/platform/node/OTLPLogExporter.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-transformer/src/common/internal.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-transformer/src/platform/node/base64.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-logs-otlp-http/package.json
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/packages/sdk-logs/src/export/SimpleLogRecordProcessor.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/otlp-export-delegate.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-transformer/src/logs/json/logs.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/packages/sdk-logs/src/LoggerProvider.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/packages/sdk-logs/src/LogRecordImpl.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-transformer/src/common/utils.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/legacy-node-configuration.ts
- https://protobuf.dev/programming-guides/json/
- https://opentelemetry.io/docs/specs/otlp/
- https://nodejs.org/api/buffer.html
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/CHANGELOG.md

## Review and checks

- JavaScript block 1: node --check passed
- JavaScript block 2: node --check passed
- JSON example parses and contains expected canonical Base64
- Exact extracted fixture: PASS: Buffer, Uint8Array, empty bytes, and text survived export
- Removing exporter.forceFlush() fails requests.length assertion: captured 0 instead of 1; this confirms the need in this pinned SimpleLogRecordProcessor fixture, not a general SDK claim
- Runtime v24.22.3
- Installed @opentelemetry/api: 1.10.0
- Installed @opentelemetry/sdk-logs: 3.1.1
- Installed @opentelemetry/exporter-logs-otlp-http: 0.301.2
- Metadata matches writer entry; balanced fences; post directory contains only README.md
- Independently read full article and steps 1–3 of src/scripts/validate-posts.ts; did not run validation scripts.
- Independently browsed all cited technical URLs and relevant upstream type/implementation source.
- Reused installed pinned dependencies for independent extraction and execution, without installing or modifying repository dependencies.
- Provider-only negative control exited nonzero with 0 !== 1 at Expected one HTTP export; final fixture with both flushes passed.
- All repository review work limited to the assigned new README; no edits were needed and no catalog, Todo, Tags, existing-post, or generated-validation artifacts were changed.
- Read repository README instructions; created only the assigned README in the managed worktree. No catalog/Todo/Tags/existing-post edits or commits.
- Exact H1, author, description, existing tags, balanced code fences and trailing whitespace checked with Python.
- Official ProtoJSON and OTLP specifications checked; trace/span ID hexadecimal exception kept separate from bytesValue Base64 encoding.
- Confirmed historical fix #6348 appears under experimental 0.212.0 and verified current 0.301.2 exporter/transformer source, SDK 3.1.1 processor API, API 1.10.0 dependency and Node >=22.15 requirement.
- Installed pinned packages into [local validation fixture] using pnpm add --ignore-scripts. No repository dependencies modified; no npm validation commands run.
- Executed the exact article fixture with bundled Node v24.22.3. Actual loopback OTLP HTTP request passed method/path/content-type, no compression, record count, Buffer body, Uint8Array attribute, empty bytes, text, canonical Base64 and decoded-byte equality assertions.
- Both extracted JavaScript blocks passed node --check. The custom-writer block is a contextual fragment requiring binaryBytes supplied by the caller.
- Negative control replacing wire bytesValue with the historical {type:Buffer,data:[...]} shape failed the expected string type assertion.
- No real Collector/backend ingestion test was run. The guide explicitly limits the local server to serialization/delivery and instructs staged receiver/partial-success verification.

## Limitations

- Live Collector/backend ingestion, rejection/partial-success handling, and nested application-specific byte shapes were not executed; the article explicitly identifies these as follow-up staging checks.
- Runtime test used Node v24.22.3 rather than every supported Node release.
- The second JavaScript block is a contextual custom-writer fragment with binaryBytes supplied by the caller; syntax checked only.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `f69841cce9a13a4981807c4f443425fd6cb522770ed766abc58dc70c93a7a0d6`
