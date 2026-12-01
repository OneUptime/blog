# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, OTLP, JavaScript, TLS, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/open-telemetry/opentelemetry-js/pull/4971/files
- https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md
- https://github.com/open-telemetry/opentelemetry-js/pull/6015
- https://opentelemetry.io/docs/specs/otel/protocol/exporter/
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.53.0/experimental/packages/otlp-grpc-exporter-base/src/util.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.54.0/experimental/packages/otlp-exporter-base/src/configuration/otlp-http-env-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.54.0/experimental/packages/otlp-grpc-exporter-base/src/configuration/otlp-grpc-env-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.207.0/experimental/CHANGELOG.md
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-env-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-grpc-exporter-base/src/configuration/otlp-grpc-env-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/configuration/shared-env-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/convert-legacy-node-http-options.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-grpc-exporter-base/src/configuration/otlp-grpc-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/configuration/shared-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-logs-otlp-proto/src/platform/node/OTLPLogExporter.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-logs-otlp-grpc/src/OTLPLogExporter.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-logs-otlp-http/src/platform/node/OTLPLogExporter.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-grpc-exporter-base/src/configuration/convert-legacy-otlp-grpc-options.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/configuration/otlp-http-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/packages/sdk-logs/src/LoggerProvider.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/packages/sdk-logs/package.json
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/packages/sdk-logs/src/export/BatchLogRecordProcessorBase.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/packages/sdk-logs/src/platform/node/export/BatchLogRecordProcessor.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/CHANGELOG.md

## Review and checks

- Validated exact H1, required author/description spacing, existing Tags.md tags, balanced code fences, and trailing whitespace.
- Extracted all two bash snippets and the JavaScript smoke snippet; bash -n and Node --check passed on final snippets.
- Executed inventory with synthetic credential-bearing endpoint, authorization header, certificate paths, and readable/unreadable files; asserted no sensitive fixture values or paths appeared in stdout. Evidence: [local validation fixture]
- Executed final smoke snippet against loopback HTTPS/mTLS receiver using Node 24.22.3, OTLP 0.301.2, api 1.10.0, sdk-logs 3.1.1. HTTP/protobuf and HTTP/JSON delivered marker, used log-specific endpoint/CA/client pair despite conflicting generic/trace values, and sent gzip.
- Executed HTTP constructor variant; explicit URL and compression none overrode log-specific environment values.
- Executed gRPC variant against loopback mTLS receiver; log-specific endpoint/CA/client pair delivered marker with https endpoint despite LOGS_INSECURE=true. gRPC compression precedence additionally checked in pinned source; on-wire gRPC compression bytes were not independently inspected.
- Runtime verification caught and corrected SDK 3.x BatchLogRecordProcessor options shape to { exporter: ... }. All final integration cases pass. Evidence: [local validation fixture]
- No production endpoints, deployment mutation, repository package installation, npm validation commands, catalog modifications, or commits. Historical release behavior source-verified, not executed against old packages. Local receiver acceptance does not prove downstream backend indexing.
- Read full README, writer manifest, assigned scope, and validate-posts.ts steps 1-3 without running validation tooling.
- Verified exact H1, author, description, tags and writer-manifest SHA256; post folder contains only README.md.
- Extracted the exact two Bash blocks and JavaScript block; bash -n and Node --check pass. Smoke snippet exactly matches reused fixture.
- Executed exact inventory with synthetic username/password/query-token endpoint, authorization header, certificate and key paths; no secret values or paths appeared, with expected readable/unreadable status output. Evidence: [local validation fixture]
- Independently reran loopback HTTPS/mTLS integration fixture: HTTP/protobuf and HTTP/JSON deliver marker using log-specific endpoint/CA/client identity despite generic/trace conflicts, and send gzip; constructor URL/compression override also passes.
- Independently reran loopback gRPC/mTLS fixture: log-specific endpoint/CA/client pair deliver marker with an https endpoint despite LOGS_INSECURE=true. Evidence: [local validation fixture]
- Executed focused config checks against cached installed 0.301.2 packages: default HTTP agent reads all TLS files, explicit empty httpAgentOptions and keepAlive replace environment TLS options, custom factory takes precedence, explicit gRPC credentials win, constructor compression wins, invalid signal compression falls back to generic. Evidence: [local validation fixture]

## Limitations

- Historical 0.53.0/0.54.0/0.207.0 behavior was verified in upstream source/release notes, not executed against those older packages.
- No production receiver, proxy, deployment, or backend indexing check; local receipt proves transport delivery only.
- gRPC compression configuration precedence was executed; on-wire gRPC compression bytes were not inspected.
- No repository npm validation commands, package installations, commits, catalog edits, or extra post artifacts.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `01b7b5ad9999bb6475253f3bbf7c635643b7cf001264a7273f9b7439d9466e69`
