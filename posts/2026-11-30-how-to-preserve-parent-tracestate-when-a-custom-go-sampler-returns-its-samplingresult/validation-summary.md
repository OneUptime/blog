# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Go, Sampling

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/trace/sampling.go
- https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/trace/tracer.go
- https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/propagation/trace_context.go
- https://pkg.go.dev/go.opentelemetry.io/otel/trace@v1.47.0#TraceState

## Review and checks

- Read pinned official Go sampling, tracer and propagation source via web, confirming explicit result-to-span Tracestate assignment and preservation in all built-ins.
- Executed full published Go example on Go1.26.0/SDK1.47.0: Drop, RecordOnly, RecordAndSample all retain parent trace identity and complete outbound state.
- Executed negative variant omitting Tracestate; verified runtime panic child lost trace identity or tracestate rather than a compile failure.
- Ran gofmt, checked metadata and README-only folder.

## Limitations

- No real HTTP server, exporter or backend. Synthetic valid remote parent and in-memory propagation carrier. Modified-state branch described from official API only.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `01150c86c5b9768205b9eb935b30ad46bac2dcd8b8fb23955746eddce3779c61`
