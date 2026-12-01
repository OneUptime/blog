# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, OTLP, gRPC, Grpcurl, Protobuf, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/fullstorydev/grpcurl
- https://github.com/fullstorydev/grpcurl/releases
- https://raw.githubusercontent.com/fullstorydev/grpcurl/master/cmd/grpcurl/grpcurl.go
- https://raw.githubusercontent.com/fullstorydev/grpcurl/master/format.go
- https://github.com/open-telemetry/opentelemetry-proto
- https://github.com/open-telemetry/opentelemetry-proto/releases/tag/v1.11.1
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/v1.11.1/opentelemetry/proto/collector/trace/v1/trace_service.proto
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/v1.11.1/opentelemetry/proto/trace/v1/trace.proto
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/collector/metrics/v1/metrics_service.proto
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/collector/logs/v1/logs_service.proto
- https://opentelemetry.io/docs/specs/otlp/
- https://protobuf.dev/programming-guides/json/
- https://grpc.io/docs/guides/status-codes/
- https://github.com/fullstorydev/grpcurl/releases/tag/v1.9.4
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/collector/trace/v1/trace_service.proto
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/trace/v1/trace.proto

## Review and checks

- Read the full README and writer manifest, independently browsed the cited official documentation, pinned schemas, CLI implementation, release pages, and gRPC status definitions.
- Reused writer-installed grpcurl v1.9.4, Python dependencies and pinned proto checkout, while creating separate reviewer scratch evidence.
- Ran bash -n on all five article Bash blocks; executed the extracted article Python payload generator.
- Recompiled all three OTLP service protos with --include_imports and the article import root through grpc_tools.protoc; verified the resulting set contained eight protobuf files.
- Confirmed offline source-based TraceService describe and protoset-based list of TraceService, MetricsService and LogsService.
- Ran a local temporary gRPC mock without reflection: bare list failed, source-based empty Export succeeded, and source/protoset synthetic-span Export succeeded.
- Checked actual decoded IDs were 16 and 8 bytes, trace hex matched the lookup output, kind=1, flags=1, and span duration was 1,000,000 nanoseconds.
- Ran a focused negative check replacing payload IDs with hex: grpcurl accepted the JSON but delivered 24-byte and 12-byte IDs, confirming the article encoding warning.
- Confirmed dummy-only ${OTLP_TOKEN} header expansion reached the local mock, and a partial-success rejection response retained exit code zero with rejectedSpans serialized as a decimal string.
- Confirmed using trace_service.proto immediate directory as import root fails on the transitive trace schema import.
- Checked H1, description, author, tags, folder name and writer SHA match; all tags exist; only README.md is present in the new folder; whitespace and git diff --no-index --check are clean.
- Bash syntax checked all 5 executable bash blocks with bash -n.
- Cloned official opentelemetry-proto v1.11.1 at commit b3f75588eb23c5fca62264edd05d382de49beb1a.
- Compiled trace, metrics, and logs service descriptors through grpc_tools.protoc using published protoc arguments and --include_imports; 8 protobuf files in descriptor set.
- grpcurl v1.9.4 described TraceService from sources and listed all three services from the compiled descriptor set.
- Local temporary Python gRPC mock exposed TraceService/Export without reflection; grpcurl list failed for absent reflection.
- grpcurl source-based empty export and source/protoset one-span exports succeeded against localhost mock.
- Executed article Python generator; mock decoded 16-byte trace ID and 8-byte span ID, matching printed trace hex, flags=1, kind=1, and 1,000,000 ns duration.
- Exact H1, author, existing tags, metadata, balanced fences, no trailing whitespace, and git diff --no-index --check verified.
- Limits: no live Collector, backend persistence, TLS, mutual TLS, authentication, or real infrastructure tested; TLS/auth flags verified against upstream source.
- Only new README created inside repository. No catalog/Todo/Tags changes, images, npm validation, or commits.

## Limitations

- Local mock checks do not validate a deployed Collector, downstream routing/sampling, or backend persistence.
- TLS, private CA and mutual TLS were verified against upstream grpcurl flag documentation but not exercised against a live TLS endpoint.
- Authentication validation used a dummy token on the local mock; no real credentials, authorization policy, or live infrastructure were tested.
- Protoc invocation used the bundled grpc_tools implementation of protoc rather than a separately installed protoc executable.
- No npm validation command, validation artifacts, image generation, catalog/Todo/Tags edit, or commit was performed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `19113d258cc3cb2295cebdebdd6266f3f66ccef0dd71fe6b9585b3fc7556abb0`
