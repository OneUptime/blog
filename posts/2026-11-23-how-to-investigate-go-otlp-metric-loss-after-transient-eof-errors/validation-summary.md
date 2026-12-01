# Validation review

Status: validated

Post type: technical tutorial

Technologies: Go, OpenTelemetry, OTLP, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/open-telemetry/opentelemetry-go/issues/9471
- https://pkg.go.dev/go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp@v1.47.0
- https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/exporters/otlp/otlpmetric/otlpmetrichttp/client.go
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-go/v1.47.0/exporters/otlp/otlpmetric/otlpmetrichttp/client.go
- https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/metric/periodic_reader.go
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-go/v1.47.0/sdk/metric/periodic_reader.go
- https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/metric/internal/aggregate/sum.go
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-go/v1.47.0/sdk/metric/internal/aggregate/sum.go
- https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/exporters/otlp/otlpmetric/otlpmetrichttp/internal/retry/retry.go
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-go/v1.47.0/exporters/otlp/otlpmetric/otlpmetrichttp/internal/retry/retry.go
- https://pkg.go.dev/net/http#Transport
- https://opentelemetry.io/docs/specs/otlp/#request-acknowledgements
- https://opentelemetry.io/docs/specs/otlp/#retryable-response-codes
- https://opentelemetry.io/docs/collector/resiliency/
- https://pkg.go.dev/go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-go/v1.47.0/exporters/otlp/otlpmetric/otlpmetrichttp/exporter.go
- https://pkg.go.dev/net/url#Error.Temporary
- https://opentelemetry.io/docs/specs/otlp/

## Review and checks

- Read the full new README and the substantive steps 1-3 technical-review checklist in src/scripts/validate-posts.ts without executing the script.
- Independently read official package documentation, tagged client/retry/PeriodicReader/sum sources, the motivating upstream issue, OTLP acknowledgement/retry rules, Go Transport documentation, and Collector resiliency guidance; checked the cited destinations.
- Independently inspected the existing local export_test.go fixture and ran GOPROXY=off GOTOOLCHAIN=local Go 1.26.0 go test -count=1 -v ./... in [local validation fixture] All five subtests passed: EOF and unexpected EOF each produced one attempt, 503 then 200 produced two attempts with identical bodies, delta outgoing values were [5,7], and cumulative values were [5,12].
- Confirmed the fixture resolves the root OTel API, sdk/metric and otlpmetrichttp modules to v1.47.0 using the article go list -m command.
- Confirmed the article Go logging snippet matches the compiled fixture logging.go except for formatting and the required package declaration; inspected the cached Go 1.26.0 net/url.Error.Temporary implementation.
- Both extracted Bash command blocks passed bash -n; go help version and go help list confirm the -m flags and module-inspection usage.
- Confirmed title, author, tags and description match the writer manifest, balanced code fences, no trailing whitespace or TODO/TBD placeholders, and README.md as the only file in the post folder.
- No repository files were modified; no npm validation commands, generated validation files, images, catalog/Todo/Tags edits, commits or infrastructure operations were performed.
- Verified the exact Todo H1, author, existing tags, one-line description, balanced fences, no trailing whitespace or TODO/TBD placeholders, and README.md as the only new-post file.
- Both bash blocks passed bash -n. Diagnostic binary/module inspection examples were not executed against an application.
- Extracted the Go logging snippet unchanged into post-015-checks/logging.go and compiled it with the fixture against OpenTelemetry v1.47.0.
- Focused local Go tests passed: injected EOF and unexpected EOF each made one HTTP attempt; a 503 followed by 200 made two attempts with identical serialized request bodies.
- Focused local Go tests passed: PeriodicReader ForceFlush after counter Add(5) returned EOF; Add(7) then successful ForceFlush produced outgoing [5,7] for delta and [5,12] for cumulative.
- Used cached Go 1.26.0 from [local validation fixture] with GOTOOLCHAIN=local. Initial Go 1.25.3 module download correctly failed because v1.47.0 requires Go 1.26.0. Downloaded pinned module dependencies only; no toolchain installation.
- Fixture used a custom HTTP RoundTripper and did not contact real infrastructure. Local HTTP receiver-acknowledgement loss and backend ingestion checks are proposed procedures, not claimed runtime tests.
- git diff --check for the new README produced no errors; explicit whitespace check also covered the untracked README.
- No npm validation commands, images, catalog/Todo/Tags edits, existing-post edits, commits or infrastructure mutations performed.

## Limitations

- The fixture uses a custom in-process HTTP RoundTripper, not a real connection, proxy, Collector, load balancer or backend. It verifies exporter calls and outgoing values, not receiver acceptance or backend ingestion.
- The response-body read-failure path was verified in tagged source but was not separately injected in the local runtime fixture.
- The proposed local receiver acknowledgement-loss scenario, real Transport retry behavior, process restart recovery, and production endpoint diagnosis were not executed.
- The example go version -m command was checked against CLI help but was not run against an actual deployed service binary.
- Tests use the cached Go 1.26.0 toolchain because the pinned OTel dependencies require it; no toolchain or module downloads were needed for this review.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `0f9f9f325720585d5dcb8b721f5e7a43529fdb8a67199f87f9ccafa091ebb23f`
