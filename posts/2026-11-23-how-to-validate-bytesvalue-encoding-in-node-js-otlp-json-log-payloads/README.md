# How to Validate bytesValue Encoding in Node.js OTLP JSON Log Payloads

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Node.js, JSON, Logging

Description: Verify that Node.js OTLP JSON exporters encode binary log values as Base64 strings and preserve the original bytes with a local HTTP probe.

An OTLP JSON request can be valid JSON while containing an invalid binary value. A receiver expecting a string may reject `bytesValue` when it contains a Node.js Buffer object or numeric-keyed object. Check the actual HTTP body: an SDK diagnostic print can legitimately show a Buffer before serialization.

The historical [OpenTelemetry JavaScript issue #6190](https://github.com/open-telemetry/opentelemetry-js/issues/6190) reported this failure. It is not a blanket warning about current exporters: the [0.212.0 changelog](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md#02120) records the serialization fix. Verify the packages resolved by your lockfile and test that combination.

## Know the expected wire representation

ProtoJSON represents ordinary `bytes` fields as standard Base64 strings with padding. For bytes `00 ff 10 80`, the value is:

```json
{ "bytesValue": "AP8QgA==" }
```

An empty byte sequence becomes `""`. The [ProtoJSON mapping](https://protobuf.dev/programming-guides/json/#representation-of-each-type) also permits parsers to accept URL-safe Base64 and unpadded forms. The probe below deliberately checks canonical exporter output; it is stricter than a general-purpose receiver validator.

OTLP makes a separate exception for `traceId` and `spanId`: those fields use hexadecimal strings. Do not apply that exception to `bytesValue`. JSON requests use `Content-Type: application/json`. See the [OTLP encoding rules](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding).

Plain `JSON.stringify(Buffer.from(...))` produces an object containing `type` and `data`, because Node invokes [Buffer.toJSON()](https://nodejs.org/api/buffer.html#buftojson). That object is not a valid `bytesValue`. Stringifying a raw `Uint8Array` also does not perform Base64 encoding.

## Check the exporter, not just the input

In exporter **0.301.2**, the Node [OTLP HTTP log exporter](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-logs-otlp-http/src/platform/node/OTLPLogExporter.ts) uses `JsonLogsSerializer`. The [AnyValue conversion](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-transformer/src/common/internal.ts) recognizes `Uint8Array`, including Node Buffers, and the [Node encoder](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-transformer/src/platform/node/base64.ts) converts those bytes to Base64 before JSON serialization.

Passing a Base64 string to `logger.emit()` is different: it becomes `stringValue`. Passing an ordinary JavaScript array creates an `arrayValue`. Preserve the intended data type when diagnosing the exporter.

## Run a local HTTP probe

Use a disposable project with Node.js **22.15.0 or newer** and these exact dependencies: `@opentelemetry/api@1.10.0`, `@opentelemetry/sdk-logs@3.1.1`, and `@opentelemetry/exporter-logs-otlp-http@0.301.2`. These versions follow the exporter's [package requirements](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/exporter-logs-otlp-http/package.json). Install them with your package manager and retain the lockfile.

Save this as `bytes-probe.mjs` and run `node bytes-probe.mjs`. It binds an ephemeral loopback port and sends only synthetic telemetry. Compression is explicitly disabled so the captured body can be parsed directly.

```javascript
import assert from "node:assert/strict";
import { createServer } from "node:http";
import { LoggerProvider, SimpleLogRecordProcessor } from "@opentelemetry/sdk-logs";
import { OTLPLogExporter } from "@opentelemetry/exporter-logs-otlp-http";

const requests = [];
const server = createServer(async (req, res) => {
  const chunks = [];
  for await (const chunk of req) chunks.push(chunk);
  requests.push({
    method: req.method, path: req.url, headers: req.headers,
    body: Buffer.concat(chunks).toString("utf8"),
  });
  res.writeHead(200, { "Content-Type": "application/json" });
  res.end("{}");
});
await new Promise(resolve => server.listen(0, "127.0.0.1", resolve));
const exporter = new OTLPLogExporter({
  url: `http://127.0.0.1:${server.address().port}/v1/logs`,
  compression: "none",
  timeoutMillis: 5000,
});
const provider = new LoggerProvider({
  processors: [new SimpleLogRecordProcessor({ exporter })],
});

function assertBytes(value, expected) {
  assert.equal(typeof value.bytesValue, "string");
  assert.equal(value.bytesValue, expected.toString("base64"));
  assert.deepEqual(Buffer.from(value.bytesValue, "base64"), expected);
}

try {
  const expected = Buffer.from([0x00, 0xff, 0x10, 0x80]);
  provider.getLogger("bytes-probe").emit({
    body: expected,
    attributes: {
      "probe.uint8": new Uint8Array(expected),
      "probe.empty": new Uint8Array(),
      "probe.text": "Hello",
    },
  });
  await provider.forceFlush();
  await exporter.forceFlush();
  assert.equal(requests.length, 1, "Expected one HTTP export");
  const request = requests[0];
  assert.equal(request.method, "POST");
  assert.equal(request.path, "/v1/logs");
  assert.match(request.headers["content-type"], /^application\/json\b/);
  assert.equal(request.headers["content-encoding"], undefined);
  const payload = JSON.parse(request.body);
  const records = payload.resourceLogs.flatMap(r =>
    r.scopeLogs.flatMap(s => s.logRecords));
  assert.equal(records.length, 1);
  const record = records[0];
  const attrs = Object.fromEntries(record.attributes.map(a => [a.key, a.value]));
  assertBytes(record.body, expected);
  assertBytes(attrs["probe.uint8"], expected);
  assertBytes(attrs["probe.empty"], Buffer.alloc(0));
  assert.equal(attrs["probe.text"].stringValue, "Hello");
  console.log("PASS: Buffer, Uint8Array, empty bytes, and text survived export");
} finally {
  await provider.shutdown();
  await new Promise(resolve => server.close(resolve));
}
```

The expected output is `PASS: Buffer, Uint8Array, empty bytes, and text survived export`. The binary sample includes a zero byte and bytes outside ASCII, which catches accidental conversion through UTF-8 text. Assertions compare both the encoded string and decoded bytes; a missing attribute cannot silently pass.

The SDK 3.x [simple processor constructor](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/packages/sdk-logs/src/export/SimpleLogRecordProcessor.ts) takes an options object. The explicit exporter flush waits for its [pending HTTP exports](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/otlp-export-delegate.ts). Keep both flush calls when adapting this fixture to these versions.

## Repair the failing boundary

If the probe receives an object under `bytesValue`, check the resolved transformer dependency as well as the exporter. Upgrade to a compatible release family containing the fix and rerun the probe. Avoid forcing an unrelated transformer version into an old SDK tree without reviewing its compatibility requirements.

For a custom OTLP JSON writer, encode the byte field before stringification:

```javascript
const value = { bytesValue: Buffer.from(binaryBytes).toString("base64") };
```

Here `binaryBytes` is the original Buffer or Uint8Array. Do not encode the already-encoded Base64 text again. Avoid globally replacing `Buffer.prototype.toJSON`, which changes unrelated JSON serialization throughout the process.

If the probe passes but ingestion still fails, compare the request at the receiving hop. Check whether a bridge converted the Buffer to a plain object before the SDK received it, whether middleware rewrote the body, and whether the content type matches the payload. A compressed capture must be decompressed before JSON inspection.

This fixture proves serialization and local HTTP delivery. Its server returns success without implementing an OTLP receiver. Complete verification by sending the same synthetic values through a staging Collector, inspecting the export response for rejection or partial success, and confirming the received byte values. If your real logs contain binary values inside arrays or maps, add those shapes to the fixture before declaring the application path fixed.

## References

- [ProtoJSON type representations](https://protobuf.dev/programming-guides/json/#representation-of-each-type)
- [OTLP JSON encoding](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding)
- [Upstream Uint8Array serialization fix](https://github.com/open-telemetry/opentelemetry-js/pull/6348)
- [Pinned JSON logs serializer](https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-transformer/src/logs/json/logs.ts)
