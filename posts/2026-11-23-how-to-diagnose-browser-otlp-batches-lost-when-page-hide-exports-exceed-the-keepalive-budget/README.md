# How to Diagnose Browser OTLP Batches Lost When Page-Hide Exports Exceed the Keepalive Budget

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, JavaScript, Troubleshooting

Description: Diagnose navigation-time OTLP loss by checking exporter versions, serialized bytes, concurrent keepalive requests, and receiver-side span counts.

A browser exports traces successfully while a page is open, but the last spans disappear during navigation. The Collector has no matching rejection. One possible explanation is that the exporter sent the final request without keepalive protection because its payload, or the total already in flight, exceeded its budget.

Diagnose the browser-to-Collector hop first. Increasing the Collector's request limit cannot recover a request canceled with the departing page.

## Establish which implementation is running

Record resolved package versions from the application's lockfile and confirm which browser transport the bundle contains. This guide uses `@opentelemetry/otlp-exporter-base` **0.301.2** and `@opentelemetry/sdk-trace` **3.1.1** as its reference. Older tutorials describing an unconditional `sendBeacon()` path do not describe these versions: the [experimental changelog](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md) records the replacement of Beacon with Fetch in 0.213.0 and a separate response-body draining fix in 0.222.0.

The [0.301.2 Fetch transport](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/browser/transport/fetch-transport.ts) makes a decision for each serialized request:

- It tracks pending keepalive body bytes within that loaded transport module.
- It uses a **60 KiB** byte allowance and a **nine-request** count allowance.
- If either allowance would be exceeded, it logs `keepalive disabled` at debug level and sends with `keepalive: false`.

That fallback can succeed while the page remains active. It does not provide the same ability to survive page teardown. A fallback log identifies exposure to loss, not proof that the request was lost.

## Calculate the aggregate budget

The [Fetch Standard](https://fetch.spec.whatwg.org/#http-network-or-cache-fetch) checks request-body bytes across unfinished keepalive requests in the relevant fetch group:

```text
new request body bytes + unfinished keepalive body bytes > 65,536
    => network error
```

This is a shared in-flight allowance, not 64 KiB for every batch. A pending 40 KiB request leaves insufficient space for another 30 KiB request. The exporter's local accounting also cannot see unrelated analytics libraries or another bundled copy of the transport. Those requests can consume browser quota even when OpenTelemetry chooses `keepalive: true`.

The platform rule counts body bytes. OpenTelemetry's smaller internal allowance is an implementation choice, not a different browser standard. Measure the complete serialized OTLP request, including resource and scope data. Span count and JavaScript string length are insufficient measurements.

## Capture the decision before navigating

Enable diagnostics before SDK initialization in a staging build with synthetic telemetry:

```javascript
import { diag, DiagConsoleLogger, DiagLogLevel } from "@opentelemetry/api";

diag.setLogger(new DiagConsoleLogger(), DiagLogLevel.DEBUG);
```

Preserve console and network logs across navigation. Debug logging can include telemetry contents, so remove it after the investigation.

Using source maps, set a breakpoint immediately before the transport calls `fetchApi`. Record `data.byteLength`, `pendingBodySize`, `pendingKeepaliveCount`, and `useKeepalive`; also capture the lifecycle event that initiated the flush. At this breakpoint, pending counters already include the current request when keepalive is enabled. Its `Uint8Array.byteLength` measures serialized bytes; a JSON character count or DevTools response transfer size does not. The implementation retains its reservation until the response body drains, so receiving headers alone does not free it.

Check ordinary exports first. An actual HTTP 413 points to an ingestion limit. Failed preflight or CSP diagnostics point to a different path. A large request sent with keepalive disabled, followed by navigation and no receiver record, supports the teardown hypothesis.

Do not confuse browser acceptance with delivery. If an older implementation uses Beacon, `sendBeacon() === true` means queued, not received; Beacon shares the keepalive restrictions. The [Beacon specification](https://www.w3.org/TR/beacon/) explicitly separates its return value from transfer success. In the reference Fetch transport, export success follows a 2xx response, while final storage still needs independent verification.

## Reduce the backlog before the page disappears

For an existing SDK 3.1.1 setup, this processor configuration is a starting point. Add `spanProcessor` to the existing provider's `spanProcessors` array instead of installing a second provider. The application must already route `/v1/traces` to its Collector.

```javascript
import { BatchSpanProcessor } from "@opentelemetry/sdk-trace";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";

export const spanProcessor = new BatchSpanProcessor({
  exporter: new OTLPTraceExporter({
    url: new URL("/v1/traces", window.location.origin).href,
  }),
  maxExportBatchSize: 32,
  maxQueueSize: 2048,
  scheduledDelayMillis: 1000,
});
```

These are [supported processor options](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v3.1.1/packages/sdk-trace/src/types.ts). Thirty-two spans is a tuning example, not a byte guarantee. Bound large attributes, stack traces, events, and links at instrumentation time, then measure representative payloads again. A larger queue only stores more pending spans.

The SDK 3.x constructor takes one options object; older `sdk-trace-base` examples use a different signature. The [migration guide](https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/3.x/migration-guide.md) also explains why setting `OTEL_BSP_*` environment variables does not configure a directly constructed modern processor.

The [browser processor already flushes on hidden `visibilitychange`](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v3.1.1/packages/sdk-trace/src/platform/browser/export/BatchSpanProcessor.ts), unless explicitly disabled. Avoid adding duplicate flush handlers without checking existing behavior. Finish critical spans and export during active use; calling `shutdown()` on every hide would prevent continued tracing when the page returns.

Smaller requests alone are insufficient: the [processor's `forceFlush()` implementation](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v3.1.1/packages/sdk-trace/src/export/BatchSpanProcessorBase.ts) starts multiple queued batches concurrently. A large exit backlog can therefore exhaust the aggregate allowance even when each batch is small. Shorter active-page delays and smaller records reduce the amount left for that final flush.

Do not assume a Node.js gzip option fixes browser exports. As checked on November 23, 2026, [browser gzip support PR #7166](https://github.com/open-telemetry/opentelemetry-js/pull/7166) remains open, and the pinned transport sends its input bytes without compression. For a future supported implementation, measure compressed bytes and incompressible worst cases as well.

## Verify with receiver evidence

Use sampled synthetic spans with a unique test-run attribute. Record their trace and span IDs before ending them, then compare unique IDs received and queryable after navigation. Keep the expected list in the test harness, outside the departing page.

Run three cases in every supported browser, with a deliberately slow test connection:

1. Small exports while the page remains open, establishing that ingestion works.
2. A large final backlog followed immediately by real navigation, capturing fallback decisions.
3. The tuned configuration under the same workload, including competing keepalive traffic.

Synthetic `pagehide` dispatch alone does not destroy the document and cannot reproduce teardown cancellation. Inspect both visibility transitions and actual navigation. Report expected, received, and missing unique spans; an empty SDK queue or a completed local flush is not an end-to-end loss counter. Use the difference to evaluate the change instead of relying on a quiet console.

## References

- [OpenTelemetry browser batch-loss report #7230](https://github.com/open-telemetry/opentelemetry-js/issues/7230)
- [Pinned Fetch transport implementation](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/browser/transport/fetch-transport.ts)
- [Fetch keepalive accounting](https://fetch.spec.whatwg.org/#http-network-or-cache-fetch)
- [OpenTelemetry experimental release notes](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md)
