# How to Measure Browser OTLP Payload Savings Before Switching from JSON to Protobuf

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, JavaScript, Protobuf, Benchmarking

Description: Compare identical browser trace batches in OTLP JSON and Protobuf, separate raw bytes from gzip estimates, and verify delivery before switching exporters.

A smaller telemetry request can reduce upload traffic, but a useful comparison must hold the telemetry and batch boundaries constant. Comparing a JSON page-load trace with a different Protobuf session measures workload differences as well as serialization.

The historical [browser Protobuf request](https://github.com/open-telemetry/opentelemetry-js/issues/3118) explains the motivation, not today's support matrix. Current [JavaScript exporter documentation](https://opentelemetry.io/docs/languages/js/exporters/#usage-in-the-browser) supports HTTP/JSON and HTTP/Protobuf in browsers; the gRPC exporter is for Node.js.

## Fix the comparison boundary

This guide measures **trace request bodies from browser to ingestion endpoint**. It excludes HTTP headers, preflight requests, responses, TLS overhead, retries, and the JavaScript bundle download. Measure those separately when estimating total network cost.

Use one synthetic staging workload covering ordinary navigation, frequent interactions, and errors with large events or stack traces. Keep sampling, resource attributes, instrumentation, span limits, and batch settings unchanged. Include realistic Unicode and variable-length attributes. Record the browser, SDK versions, and test duration.

The examples reference `@opentelemetry/otlp-transformer` **0.301.2**, used with the compatible SDK **3.1.1** family. Pin the transformer and exporters to the same experimental release in the benchmark project; do not mix them with an older application SDK just to run this snippet. Check the equivalent exports for your installed version.

## Serialize each actual batch twice

The pinned browser [JSON exporter](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-trace-otlp-http/src/platform/browser/OTLPTraceExporter.ts) and [Protobuf exporter](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-trace-otlp-proto/src/platform/browser/OTLPTraceExporter.ts) use the serializers below. Both accept the same SDK `ReadableSpan[]` input. This includes resource and instrumentation-scope envelopes, not just individual span objects.

Add this module to a temporary browser test build. Pass `measureExporter(yourExistingJsonExporter)` where the existing span processor receives its exporter. Keep that processor's batching configuration unchanged.

```javascript
import {
  JsonTraceSerializer,
  ProtobufTraceSerializer,
} from "@opentelemetry/otlp-transformer";

export const captures = [];

export function measureExporter(delegate) {
  return {
    export(spans, callback) {
      const json = JsonTraceSerializer.serializeRequest(spans);
      const protobuf = ProtobufTraceSerializer.serializeRequest(spans);
      if (!json || !protobuf) throw new Error("Serialization failed");
      captures.push({ spans: spans.length, json, protobuf });
      delegate.export(spans, callback);
    },
    shutdown: () => delegate.shutdown(),
    forceFlush: () => delegate.forceFlush?.() ?? Promise.resolve(),
  };
}

export function report(label, rows) {
  const total = rows.reduce(
    (a, r) => ({
      spans: a.spans + r.spans,
      json: a.json + r.json,
      protobuf: a.protobuf + r.protobuf,
    }),
    { spans: 0, json: 0, protobuf: 0 },
  );
  console.table(rows);
  console.log(label, {
    batches: rows.length,
    ...total,
    savedPercent: total.json
      ? 100 * (1 - total.protobuf / total.json)
      : null,
  });
}

export function reportRaw() {
  report("Uncompressed request-body bytes", captures.map(c => ({
    spans: c.spans,
    json: c.json.byteLength,
    protobuf: c.protobuf.byteLength,
  })));
}
```

After completing the workload, stop generating spans, await the existing provider's `forceFlush()`, and call `reportRaw()`. Reset `captures.length = 0` between runs. Use short, bounded test runs because this harness retains payloads in memory. It sends only the existing JSON export; the Protobuf bytes stay local.

The [JSON serializer](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-transformer/src/trace/json/trace.ts) already produces UTF-8 bytes. Measuring `byteLength` avoids confusing JavaScript character counts with upload bytes. Do not pretty-print JSON or shorten its keys: [OTLP defines the field names and encoding rules](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding).

These totals count serialization opportunities, not confirmed deliveries or retry attempts. An export failure invalidates a claim about successfully delivered traffic until investigated. The wrapper also adds work, so its timings cannot establish normal application CPU overhead.

## Keep compression assumptions visible

The pinned [browser Fetch transport](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/browser/transport/fetch-transport.ts) sends the supplied bytes without gzip. For that implementation, raw JSON versus raw Protobuf is the directly relevant body comparison. Node exporter compression settings do not establish browser support.

You can separately estimate what gzip would do using the browser's [Compression Streams API](https://compression.spec.whatwg.org/):

```javascript
async function gzipSize(bytes) {
  const stream = new Blob([bytes]).stream()
    .pipeThrough(new CompressionStream("gzip"));
  return (await new Response(stream).arrayBuffer()).byteLength;
}

export async function reportHypotheticalGzip() {
  if (typeof CompressionStream === "undefined") {
    throw new Error("This browser cannot run the gzip estimate");
  }
  const rows = [];
  for (const c of captures) {
    rows.push({
      spans: c.spans,
      json: await gzipSize(c.json),
      protobuf: await gzipSize(c.protobuf),
    });
  }
  report("Hypothetical gzip request-body bytes", rows);
}
```

Append this to the same module and invoke it after capture. It compresses each request independently, using the same browser implementation for both formats. Compressing all batches as one stream would introduce cross-request savings that ordinary independent requests cannot realize. This API does not expose a compression-level setting; record the browser version.

Label the result hypothetical until the actual exporter sends compressed bodies and the receiver accepts them. [OTLP requires `Content-Encoding: gzip`](https://opentelemetry.io/docs/specs/otlp/#otlphttp-request) when a client gzips its request. Adding that header alone does not compress anything. A proxy compressing a later hop cannot save bytes already uploaded by the browser.

## Interpret the result and verify the switch

Use the ratio of summed bytes, as the helper does, rather than averaging per-batch percentages. Also inspect the largest batches: a good total reduction can hide oversized error payloads. A negative saving means Protobuf was larger for that corpus; investigate instead of discarding the result.

For example, totals of 100,000 JSON bytes and 65,000 Protobuf bytes imply 35% fewer body bytes. Those numbers illustrate the calculation, not an expected benchmark result. Compare gzip with gzip separately; do not attribute gzip-versus-uncompressed savings entirely to Protobuf.

If the measured reduction warrants a trial, replace the JSON exporter import with `@opentelemetry/exporter-trace-otlp-proto`, preserving the explicit trace endpoint and processor settings. Verify `Content-Type: application/x-protobuf`, successful CORS/CSP behavior, and receiver acceptance. Compare received trace/span IDs, timestamps, attributes, events, links, and status against the same saved synthetic expectations. Counts alone can miss changed content.

Repeat normal interactions and actual navigation in supported browsers. Inspect request bodies at the transport or receiving proxy; [Resource Timing size properties describe responses](https://www.w3.org/TR/resource-timing/#dom-performanceresourcetiming-transfersize), so they cannot measure OTLP upload bodies.

Finally, build separate production bundles with only their intended exporter. Remove this measurement module from both, then compare bundle transfer size, CPU behavior, and delivery success. Keep the JSON configuration available for rollback if ingestion fails or the overall tradeoff is unfavorable.

## References

- [OTLP HTTP protocol and encodings](https://opentelemetry.io/docs/specs/otlp/#otlphttp)
- [JavaScript browser exporter guidance](https://opentelemetry.io/docs/languages/js/exporters/#usage-in-the-browser)
- [Pinned transformer package and dependencies](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-transformer/package.json)
- [Compression Streams specification](https://compression.spec.whatwg.org/)
