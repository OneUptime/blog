# How to Investigate Node.js OTLP Exports That Outlast timeoutMillis During TCP Connection Setup

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Node.js, OTLP, Troubleshooting, Networking

Description: Diagnose Node.js OTLP HTTP exports that exceed timeoutMillis while connecting, verify affected transport versions, and test a socket timeout workaround.

An OTLP exporter configured with `timeoutMillis: 2000` can still appear stuck while opening a TCP connection. Before increasing that value, establish whether the exporter actually puts a timer around connection setup. A firewall that silently drops packets exercises a different failure path from a Collector that immediately refuses the connection.

The [OTLP exporter specification](https://opentelemetry.io/docs/specs/otel/protocol/exporter/#configuration-options) defines the timeout as an overall batch export budget, including attempts and retry waits. An implementation can fall short of that contract; the setting's name alone does not prove which operations it bounds.

## Identify the exporter and version

Record the Node version and installed dependency tree from the application directory:

```bash
node --version
npm ls @opentelemetry/exporter-trace-otlp-proto \
  @opentelemetry/exporter-trace-otlp-http \
  @opentelemetry/otlp-exporter-base
```

The `-otlp-proto` trace exporter uses protobuf over HTTP. It is not the gRPC exporter. This investigation concerns the Node HTTP transport, not browser exporters or every OTLP implementation. The [Node protobuf exporter source](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-trace-otlp-proto/src/platform/node/OTLPTraceExporter.ts) shows its HTTP delegate and configuration type.

Two inspected upstream tags contain the relevant implementation:

| Tag | HTTP transport behavior |
| --- | --- |
| [experimental/v0.300.0](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.300.0/experimental/packages/otlp-exporter-base/src/platform/node/transport/http-transport-utils.ts) | Calls `req.setTimeout(timeoutMillis, ...)`; the callback destroys the request |
| [experimental/v0.301.2](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/transport/http-transport-utils.ts) | Contains the same timeout mechanism |

As checked on November 23, 2026, [PR #7244](https://github.com/open-telemetry/opentelemetry-js/pull/7244), which proposes a deadline covering connection setup, remains open. These are verified source snapshots, not a claim about every historical or future version. Inspect the resolved `otlp-exporter-base` package before assuming an upgrade fixes this particular issue.

## Explain the timer gap

Node documents that [`request.setTimeout()`](https://nodejs.org/docs/latest-v24.x/api/http.html#requestsettimeouttimeout-callback) applies the socket timeout after the socket is assigned and connected. Consequently, the inspected transport's timer does not start while a fresh TCP connection remains incomplete. The operating system can continue trying long after the configured exporter value.

The report in [issue #7243](https://github.com/open-telemetry/opentelemetry-js/issues/7243) measured roughly 135 seconds with a two-second setting on its Linux/Node setup. Treat that as one reported result. Routing, rejection behavior, operating system settings, and Node version affect the observed duration.

There is a separate retry layer. In the [0.300.0 retry transport](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.300.0/experimental/packages/otlp-exporter-base/src/retrying-transport.ts), a deadline is calculated before sending, but the code awaits the underlying send before deciding about another attempt. That calculation does not cancel a first connection attempt that never completes.

## Measure the exporter directly

Run a separate probe using the application's installed exporter. This bypasses batch scheduling and measures the export callback and eventual process exit separately. Save it as `otlp-probe.cjs`:

```javascript
const { OTLPTraceExporter } =
  require('@opentelemetry/exporter-trace-otlp-proto');

const url = process.env.OTLP_PROBE_URL;
if (!url) throw new Error('Set OTLP_PROBE_URL to your test endpoint');

const started = process.hrtime.bigint();
const elapsed = () => Number(process.hrtime.bigint() - started) / 1e6;
const exporter = new OTLPTraceExporter({ url, timeoutMillis: 2000 });

process.on('exit', () => {
  console.log('process exit ms:', Math.round(elapsed()));
});

// An empty batch isolates transport behavior in the inspected versions.
exporter.export([], result => {
  console.log({
    callbackMs: Math.round(elapsed()),
    code: result.code,
    error: result.error?.message,
  });
  exporter.shutdown().catch(error => {
    console.error('exporter shutdown failed:', error.message);
    process.exitCode = 1;
  });
});
```

Replace the example hostname with a controlled test destination that drops connection attempts, then run from the same network environment as the failing application:

```bash
OTLP_PROBE_URL='http://collector-drop-test.internal:4318/v1/traces' \
  node otlp-probe.cjs
```

Verify the network failure being injected. An arbitrary private IP might reject traffic immediately or route to a real service. A DNS failure, a closed port returning a reset, or a server that accepts TCP but stalls its response does not reproduce an unanswered TCP connection.

Compare three cases: a healthy Collector, a deliberately dropped connection, and an accepted connection with a stalled response. The last case exercises the post-connection timeout. A large delay only in the dropped case supports the connection timer diagnosis. An empty export tests the transport; it does not demonstrate delivery of application spans.

## Apply and verify a bounded mitigation

The inspected exporters accept `httpAgentOptions`. For this specific connection stall, test the following constructor in the probe:

```javascript
const exporter = new OTLPTraceExporter({
  url,
  timeoutMillis: 2000,
  httpAgentOptions: {
    keepAlive: true,
    timeout: 2000,
  },
});
```

Node's [Agent timeout option](https://nodejs.org/docs/latest-v24.x/api/http.html#new-agentoptions) sets a socket timer when the socket is created. This supplies a timer during connection establishment. It remains a socket inactivity control, not proof of a strict total export deadline across every request phase.

Keep `keepAlive: true` explicit: the exporter's [option conversion](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/convert-legacy-node-http-options.ts) selects the supplied agent options, and its [default configuration](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-configuration.ts) supplies keepalive only through the default agent factory. Merge the timeout into existing agent options if you already configure certificates or other transport settings.

Repeat the dropped-connection probe and record both timings. Then verify normal exports with a real application span at the Collector, including HTTPS and any custom proxy agent used in production. Event loop delays can affect timer precision; require a practical bound rather than exactly 2,000 milliseconds.

Finally, repair the route, firewall policy, or endpoint causing the drops. The workaround limits waiting; failed batches still represent missing telemetry. If a later release implements an overall deadline, confirm its behavior with the same failure cases before removing the workaround. Wrapping an export in `Promise.race()` only limits the caller's wait and does not itself destroy the underlying socket.

## References

- [OTLP exporter timeout and retry requirements](https://opentelemetry.io/docs/specs/otel/protocol/exporter/)
- [Node.js HTTP request and Agent APIs](https://nodejs.org/docs/latest-v24.x/api/http.html)
- [OpenTelemetry JavaScript connection timeout issue](https://github.com/open-telemetry/opentelemetry-js/issues/7243)
- [Proposed transport deadline fix](https://github.com/open-telemetry/opentelemetry-js/pull/7244)
