# How to Encode Trace IDs and Span IDs Correctly in a Custom OTLP JSON Client

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, JSON, Node.js, Distributed Tracing

Description: Validate hexadecimal trace and span identifiers, preserve their original bytes, and verify parent and link relationships in custom OTLP JSON requests.

A custom client can produce valid JSON while sending the wrong trace identity. Common causes include applying a generic Protobuf JSON serializer, encoding the characters of a hexadecimal string as bytes, or silently truncating an identifier to make its length look correct.

Validate the representation before export, then compare the received identifiers with the original context. A receiver accepting a request does not prove that the client preserved its relationships.

## Apply the OTLP identifier exception

Ordinary Protobuf `bytes` fields use Base64 in [ProtoJSON](https://protobuf.dev/programming-guides/json/#representation-of-each-type). OTLP overrides that mapping for trace and span IDs: JSON uses hexadecimal, with either letter case accepted. This applies to native ID fields in spans, span links, and log records. See the [OTLP JSON rules](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding).

| Field on a span | Underlying value | OTLP JSON representation |
| --- | --- | --- |
| `traceId` | 16 bytes, not all zero | 32 hexadecimal characters |
| `spanId` | 8 bytes, not all zero | 16 hexadecimal characters |
| `parentSpanId` | Parent's 8-byte span ID | 16 hexadecimal characters; omit for a root |

The [span schema](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/trace/v1/trace.proto) defines the required IDs and empty root-parent field. The upstream [JSON example](https://github.com/open-telemetry/opentelemetry-proto/blob/main/examples/trace.json) demonstrates hexadecimal `parentSpanId` too. A root may serialize an empty parent as `""`; it must still have its own valid trace and span IDs.

For example, raw bytes beginning `00 11 22 33` become a string beginning `"00112233"`. Keep the leading zeros. A UUID with hyphens, an `0x` prefix, and a decimal integer are not valid representations of these JSON fields. Ordinary binary attributes such as `bytesValue` still use Base64.

## Validate before converting

The following Node.js helpers accept either explicitly hexadecimal text or an explicitly byte-oriented input. Save them in `id-probe.mjs`:

```javascript
import assert from "node:assert/strict";
import { writeFileSync } from "node:fs";

function idFromHex(value, byteLength, field) {
  const pattern = new RegExp(`^[0-9a-fA-F]{${byteLength * 2}}$`);
  if (typeof value !== "string" ||
      value.length !== byteLength * 2 || !pattern.test(value)) {
    throw new TypeError(`${field}: expected ${byteLength * 2} hex characters`);
  }
  if (/^0+$/.test(value)) {
    throw new TypeError(`${field}: all-zero ID is invalid`);
  }
  return value.toLowerCase();
}

function idFromBytes(value, byteLength, field) {
  if (!(value instanceof Uint8Array) || value.byteLength !== byteLength) {
    throw new TypeError(`${field}: expected ${byteLength} bytes`);
  }
  return idFromHex(Buffer.from(value).toString("hex"), byteLength, field);
}

const traceId = idFromHex("00112233445566778899AABBCCDDEEFF", 16, "traceId");
const rootId = idFromHex("0102030405060708", 8, "spanId");
const childId = idFromBytes(
  new Uint8Array([0x11, 0x12, 0x13, 0x14, 0x15, 0x16, 0x17, 0x18]),
  8, "spanId"
);

assert.equal(traceId, "00112233445566778899aabbccddeeff");
assert.equal(childId, "1112131415161718");
assert.equal(idFromBytes(Buffer.from(traceId, "hex"), 16, "traceId"), traceId);

for (const bad of [
  "", "0".repeat(32), "ab".repeat(15), "gg".repeat(16),
  traceId + "00", "0x" + traceId, traceId + "\n",
  Buffer.from(traceId, "hex").toString("base64")
]) {
  assert.throws(() => idFromHex(bad, 16, "traceId"));
}
assert.throws(() => idFromBytes(new Uint8Array(8), 8, "spanId"));
assert.throws(() => idFromBytes(new Uint8Array(7), 8, "spanId"));
```

Lowercasing changes presentation without changing the bytes. Padding or slicing arbitrary text can conceal missing digits or discard part of the identity. Reject malformed input and fix its producer instead of inventing a replacement ID during export.

Do not use `Buffer.from(value, "hex")` itself as validation. Node documents that [hex decoding can truncate invalid or odd-length input](https://nodejs.org/api/buffer.html#buffers-and-character-encodings). Likewise, `Buffer.from(traceId)` encodes the hexadecimal characters as UTF-8, producing 32 bytes rather than the original 16. Specify `"hex"` only after validating text when you need the original bytes, for example for a binary Protobuf encoder.

## Exercise the relationships in a complete request

Append this code to the same file. It creates two synthetic spans and a link to a separate synthetic context:

```javascript
const linkedTraceId = idFromHex("102132435465768798a9bacbdcedfe0f", 16, "traceId");
const linkedSpanId = idFromHex("2021222324252627", 8, "spanId");
const end = BigInt(Date.now()) * 1_000_000n;
const common = { traceId, kind: 1, endTimeUnixNano: end.toString() };
const spans = [
  {
    ...common, spanId: rootId, name: "id-probe-root",
    startTimeUnixNano: (end - 2_000_000n).toString()
  },
  {
    ...common, spanId: childId, parentSpanId: rootId, name: "id-probe-child",
    startTimeUnixNano: (end - 1_000_000n).toString(),
    links: [{ traceId: linkedTraceId, spanId: linkedSpanId }]
  }
];
const payload = {
  resourceSpans: [{
    resource: { attributes: [{
      key: "service.name", value: { stringValue: "id-encoding-probe" }
    }] },
    scopeSpans: [{ scope: { name: "custom-json-probe" }, spans }]
  }]
};
const body = JSON.stringify(payload);
const received = JSON.parse(body).resourceSpans[0].scopeSpans[0].spans;
assert.equal(received[0].traceId, traceId);
assert.equal(received[1].traceId, traceId);
assert.equal(received[0].parentSpanId, undefined);
assert.equal(received[1].parentSpanId, received[0].spanId);
assert.equal(received[1].links[0].traceId, linkedTraceId);
assert.equal(received[1].links[0].spanId, linkedSpanId);
writeFileSync("id-probe.json", body + "\n");
console.log("PASS: identifier checks", { traceId, rootId, childId });
```

Run `node id-probe.mjs`. The assertions must pass before sending anything. These fixed IDs are test fixtures: repeated runs reuse identity, so keep this experiment local. A production serializer must preserve the IDs assigned by the tracing context.

For log records, apply the same encoding to their native `traceId` and `spanId` fields. When no tracing context exists, omit those optional fields. The [log schema](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/logs/v1/logs.proto) treats absent or invalid IDs as lacking the corresponding association; if you supply a valid span ID, also supply a valid trace ID.

## Verify what the receiver decoded

Use a local Collector distribution containing `otlp` and `debug`. Save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
exporters:
  debug:
    verbosity: detailed
service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [debug]
```

Run your Collector binary with `--config=collector.yaml`, then send the generated file from another terminal:

```bash
curl --silent --show-error --fail-with-body \
  -D response.headers -o response.json \
  -H 'Content-Type: application/json' \
  --data-binary @id-probe.json \
  http://127.0.0.1:4318/v1/traces
```

Inspect `response.json` even after HTTP 200: [partial success](https://opentelemetry.io/docs/specs/otlp/#otlphttp-response) can report rejected spans. Then inspect the [detailed debug output](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/debugexporter/README.md). Confirm both span IDs, the shared trace ID including its leading zeros, the child's parent, and both link IDs. Debug output formatting can change between Collector versions, so compare values rather than building a parser around its whitespace.

If local assertions fail, repair serialization. If the file is correct but the decoded values differ, inspect the actual HTTP body and any intermediaries. If these values match but backend correlation fails, investigate downstream processing and storage using the known IDs. This separates an encoding defect from a later ingestion or query problem.

## References

- [OTLP JSON encoding specification](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding)
- [OpenTelemetry span protobuf definition](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/trace/v1/trace.proto)
- [OpenTelemetry log protobuf definition](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/logs/v1/logs.proto)
- [ProtoJSON type mapping](https://protobuf.dev/programming-guides/json/#representation-of-each-type)
- [Node.js Buffer encodings](https://nodejs.org/api/buffer.html#buffers-and-character-encodings)
