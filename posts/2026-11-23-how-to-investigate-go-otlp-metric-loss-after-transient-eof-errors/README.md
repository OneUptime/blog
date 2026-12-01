# How to Investigate Go OTLP Metric Loss After Transient EOF Errors

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, OpenTelemetry, OTLP, Troubleshooting

Description: Diagnose Go OTLP metric EOF failures by checking retry classification, collection temporality, and receiver evidence before choosing a remedy.

An OTLP metric export ends with `EOF`, and a dashboard develops a gap. That establishes an interrupted exchange, but it does not establish whether the receiver accepted the request or whether later metric points preserve the missing interval's contribution.

Investigate transport retries and metric aggregation separately. This guide checks the Go **OTLP/HTTP metric exporter and metric SDK v1.47.0**. [Issue #9471](https://github.com/open-telemetry/opentelemetry-go/issues/9471) motivates the investigation; the conclusions below come from tagged implementation code, not an assumption that every release or signal behaves identically.

## Identify the running exporter

Inspect the deployed binary, replacing `./myservice` with its actual path:

```bash
go version -m ./myservice
```

From its source module, compare the resolved dependencies:

```bash
go list -m go.opentelemetry.io/otel \
  go.opentelemetry.io/otel/sdk/metric \
  go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp
```

Confirm that the application actually constructs `otlpmetrichttp`, rather than the separate gRPC exporter. Record the metrics endpoint, proxy route, export interval, timeout, temporality preference, and any explicit options or custom HTTP client. The [package documentation](https://pkg.go.dev/go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp@v1.47.0) describes these overrides. Inspect settings without dumping authentication headers into logs.

## Capture the error chain

Install an error handler during startup, before creating the meter provider. This example uses the standard logger; route it independently of the failing telemetry pipeline:

```go
import (
    "errors"
    "io"
    "log"
    "net/url"

    "go.opentelemetry.io/otel"
)

func installOTelErrorLogging() {
    otel.SetErrorHandler(otel.ErrorHandlerFunc(func(err error) {
        var urlErr *url.Error
        temporary := errors.As(err, &urlErr) && urlErr.Temporary()
        log.Printf("otel error=%v eof=%t unexpected_eof=%t temporary_url=%t",
            err, errors.Is(err, io.EOF),
            errors.Is(err, io.ErrUnexpectedEOF), temporary)
    }))
}
```

The v1.47.0 [periodic reader](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/metric/periodic_reader.go) reports background collection/export errors through `otel.Handle`. Also check errors returned directly by `MeterProvider.ForceFlush` and `Shutdown`. A handler records failures; it does not change retry eligibility.

## Check eligibility before increasing retries

The v1.47.0 [HTTP metric client](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/exporters/otlp/otlpmetric/otlpmetrichttp/client.go) classifies failures as follows:

| Failure reaching the exporter | Exporter retry decision |
| --- | --- |
| HTTP 429, 502, 503 or 504 with a readable response body | Retryable |
| An HTTP client error matching `*url.Error` whose `Temporary()` is true | Retryable |
| A plain `io.EOF` wrapped by `http.Client` | Not classified as retryable |
| A response-body read error returned directly | Not classified as retryable by this path |

Increasing `WithRetry` limits cannot make an ineligible error eligible. The [retry loop](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/exporters/otlp/otlpmetric/otlpmetrichttp/internal/retry/retry.go) evaluates classification before waiting. For eligible failures, examine backoff, elapsed-time limits and cancellation together; a large retry budget cannot keep a canceled reader operation alive.

Go's [HTTP transport](https://pkg.go.dev/net/http#Transport) also has its own restricted retry behavior. Count actual requests in a reproduction instead of assuming the exporter loop accounts for every attempt. An EOF during response reading and a disconnect before receiving response headers are distinct test cases.

## Determine what the next collection contains

For one synchronous counter with unchanged resource and point attributes, consider this sequence: add 5, collect and fail export, then add 7 and successfully collect again.

| Temporality | First attempted point | Next attempted point |
| --- | ---: | ---: |
| Delta | 5 | 7 |
| Cumulative | 5 | 12 |

The v1.47.0 [sum aggregators](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/metric/internal/aggregate/sum.go) clear delta state during collection. They do not wait for export acknowledgement. Cumulative aggregation retains the running sum. The reader does not queue the failed collection for replay on the next cycle.

Consequently, a delta contribution can disappear if the failed request was never accepted. A continuing cumulative counter can preserve the total across the gap, although the exact intermediate timing is unavailable. A process restart before recovery changes that conclusion. A missed gauge observation is another case entirely.

The exporter defaults to cumulative temporality. With the `delta` preference, counters and histograms use delta while up-down counters remain cumulative; inspect the actual instrument and selector rather than applying one conclusion to every metric. Do not switch production temporality merely to make a dashboard look continuous.

## Reproduce one failure at a time

Use an isolated fixture with a single counter and a fixed attribute set. Keep the periodic interval long and trigger collections with `MeterProvider.ForceFlush`, checking its returned error. Do not add diagnostic `Collect` calls to the live reader: collection itself advances delta state.

Test three cases:

1. A custom `http.RoundTripper` returns `io.EOF` on its first call and success afterward. Count calls for one export; v1.47.0 makes one exporter attempt in this case.
2. Return HTTP 503 once, then 200, using a short test-only retry interval. Expect a retry of the same serialized body.
3. In a local HTTP server, record receipt of the body and close the connection before acknowledging it. Compare receiver records with sender errors to expose uncertain delivery.

Repeat the 5-then-7 sequence with delta and cumulative aggregation. Inspect raw OTLP values, start timestamps and observation timestamps, then compare backend ingestion. A chart's interpolation or rate window can conceal missing points.

The [OTLP specification](https://opentelemetry.io/docs/specs/otlp/#request-acknowledgements) explains why a missing acknowledgement can leave delivery uncertain and why resending can produce duplicates. Do not blindly replay deltas based only on an EOF log.

## Apply and verify the remedy

Correlate failures with Collector restarts, proxy connection closures and load-balancer idle timeouts. Compare the proxy route with direct Collector access in staging. Correct the failing connection lifecycle first. If adopting an exporter upgrade, verify its tagged EOF classification and rerun the same fixture; a fix in the trace or log exporter does not prove metric behavior changed.

A nearby Collector can shorten the application's network path, and a persistent sending queue can protect queued downstream exports. It cannot recover a delta that never reached it. Size and monitor that queue according to the [Collector resiliency guidance](https://opentelemetry.io/docs/collector/resiliency/).

Verify recovery with receiver evidence and known counter totals across normal operation, one forced failure and a restart. Preserve stream identity and distinguish delayed delivery, lost delta contribution, missing observation and duplicate ingestion in the result.

## References

- [Go OTLP/HTTP metric exporter v1.47.0](https://pkg.go.dev/go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp@v1.47.0)
- [Go SDK v1.47.0 sum aggregation](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/metric/internal/aggregate/sum.go)
- [OTLP retryable response codes](https://opentelemetry.io/docs/specs/otlp/#retryable-response-codes)
