# How to Preserve Nanosecond Timestamps When Building OTLP JSON Requests Manually

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, JSON, JavaScript, Timestamp

Description: Build OTLP JSON timestamps with exact integer arithmetic, preserve them as decimal strings, and verify precision without overstating clock resolution.

A manually generated OTLP request can pass JSON validation while quietly changing a timestamp. The failure often happens before the HTTP request: a nanosecond integer passes through a floating-point number, loses its low digits, and is then converted to a perfectly valid string.

Keep timestamps as exact integers during arithmetic and decimal strings at the JSON boundary. Separately, check whether the source clock actually measures the resolution your investigation needs.

## Understand the timestamp contract

OTLP timestamp fields such as `startTimeUnixNano`, `endTimeUnixNano`, `timeUnixNano`, and `observedTimeUnixNano` are 64-bit integers. Their JSON representation is a decimal string. Receivers accept numbers too, but that does not make a floating-point conversion lossless. Use lowerCamelCase field names and send JSON with `Content-Type: application/json`. These rules come from the [OTLP JSON specification](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding).

For spans, start and end are Unix epoch nanoseconds, and the end must be at least the start. They are `fixed64` fields, not the `google.protobuf.Timestamp` message type. An RFC 3339 string such as `2026-11-23T00:00:00Z` is therefore the wrong value for these fields. See the [span schema](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/trace/v1/trace.proto) and [ProtoJSON type mappings](https://protobuf.dev/programming-guides/json/).

## Reproduce the loss before fixing serialization

JavaScript's largest safe integer is `9007199254740991`, far below contemporary epoch nanoseconds. Larger integers can share the same `Number` value. The [ECMAScript specification](https://tc39.es/ecma262/multipage/numbers-and-dates.html#sec-number.max_safe_integer) describes this limit.

Run this in Node.js:

```javascript
const exact = BigInt("1795392000123456789");
console.log(BigInt(Number(exact)) === exact); // false
console.log(Number(exact + 1n) === Number(exact)); // true
console.log((exact + 1n - exact).toString()); // "1"
```

The first comparison detects corruption. The second shows two distinct instants collapsing to the same number. Calling `String()` afterward cannot restore the discarded information. The same problem affects `parseInt()` or `Number()` applied to incoming timestamp strings, and an ordinary `JSON.parse()` of unquoted nanosecond numbers.

Start from a decimal string or a BigInt literal with an `n` suffix. `BigInt(1795392000123456789)` is already too late because its argument is a Number literal. ProtoJSON uses [strings for 64-bit integers](https://protobuf.dev/programming-guides/json/#strings-for-int64) specifically to avoid interoperability problems with lossy numeric parsers.

## Build an exact request

Save the following as `make-request.mjs`. It creates a synthetic one-nanosecond span for checking serialization; that duration is a fixture, not a measured operation.

```javascript
import assert from "node:assert/strict";
import { randomBytes } from "node:crypto";
import { writeFileSync } from "node:fs";

function unixNano(value) {
  if (typeof value !== "bigint") throw new TypeError("Use BigInt");
  if (value < 0n || value > (1n << 64n) - 1n) {
    throw new RangeError("Timestamp exceeds unsigned 64-bit range");
  }
  return value.toString(10);
}

const start = BigInt("1795392000123456789");
const end = start + 1n;
assert.ok(end >= start);
const span = {
  traceId: randomBytes(16).toString("hex"),
  spanId: randomBytes(8).toString("hex"),
  name: "timestamp-precision-probe",
  kind: 1,
  startTimeUnixNano: unixNano(start),
  endTimeUnixNano: unixNano(end)
};
const payload = {
  resourceSpans: [{
    resource: { attributes: [{
      key: "service.name", value: { stringValue: "timestamp-probe" }
    }] },
    scopeSpans: [{ scope: { name: "manual-test" }, spans: [span] }]
  }]
};
const body = JSON.stringify(payload);
const decoded = JSON.parse(body).resourceSpans[0].scopeSpans[0].spans[0];
assert.equal(decoded.startTimeUnixNano, "1795392000123456789");
assert.equal(decoded.endTimeUnixNano, "1795392000123456790");
assert.equal(BigInt(decoded.endTimeUnixNano) - BigInt(decoded.startTimeUnixNano), 1n);
writeFileSync("request.json", body + "\n");
console.log(span.traceId);
```

Convert each timestamp explicitly before calling `JSON.stringify()`: an unconverted BigInt normally causes a `TypeError`, as specified by [ECMAScript JSON serialization](https://tc39.es/ecma262/multipage/structured-data.html#sec-serializejsonproperty). The range check also prevents negative timestamps or values too large for `fixed64` from leaving this client.

If the source provides separate whole seconds and a nanosecond remainder, combine exact integers as `BigInt(seconds) * 1_000_000_000n + BigInt(nanos)`. Validate that the remainder is between zero and `999999999`, and avoid converting a fractional seconds string through a float.

## Separate representation from clock resolution

For a current JavaScript wall-clock timestamp, convert milliseconds to BigInt before multiplication:

```javascript
const nowUnixNano = (BigInt(Date.now()) * 1_000_000n).toString();
```

This preserves the millisecond reading exactly. It does not create submillisecond observations: JavaScript Date time values have [millisecond precision](https://tc39.es/ecma262/multipage/numbers-and-dates.html#sec-time-values-and-time-range). Avoid `BigInt(Date.now() * 1_000_000)`, which multiplies as a Number first.

Node's `process.hrtime.bigint()` measures intervals against an arbitrary origin, so its raw result is not Unix epoch time. Use it for elapsed durations; establishing an epoch timestamp requires a deliberate clock mapping. The [Node.js timing documentation](https://nodejs.org/api/process.html#processhrtimebigint) explains that distinction.

In Python, `str(time.time_ns())` avoids the float path of `str(int(time.time() * 1_000_000_000))`. Python documents [`time_ns()`](https://docs.python.org/3/library/time.html#time.time_ns) as integer epoch nanoseconds. A nanosecond unit still does not guarantee nanosecond clock resolution, accuracy, or synchronization between machines.

## Verify the receiver boundary

Run the generator, then send the file to a local Collector with its OTLP HTTP traces receiver enabled:

```bash
node make-request.mjs
curl --silent --show-error --fail-with-body \
  -H 'Content-Type: application/json' \
  --data-binary @request.json \
  http://127.0.0.1:4318/v1/traces
```

Inspect the response body for `partialSuccess` and rejected spans even when HTTP returns 200. Those are defined in the [OTLP response rules](https://opentelemetry.io/docs/specs/otlp/#otlphttp-response).

For an end-to-end precision check, capture this trace after the receiver with the [Collector file exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/fileexporter/README.md), using JSON format without compression. Find the printed trace ID and compare both timestamp strings with `request.json`; their integer difference must remain one. A dashboard rounded to milliseconds cannot establish that.

If the local JSON assertion fails, fix the producer. If the request is exact but the capture differs, inspect intermediate parsers and transformations. If only the dashboard looks rounded, inspect the backend's raw representation before concluding that ingestion lost precision. Use the fixture's date in queries; its fixed timestamp will not track the current time.

## References

- [OTLP specification](https://opentelemetry.io/docs/specs/otlp/)
- [OpenTelemetry span protobuf definition](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/trace/v1/trace.proto)
- [ProtoJSON format](https://protobuf.dev/programming-guides/json/)
- [ECMAScript numbers and dates](https://tc39.es/ecma262/multipage/numbers-and-dates.html)
- [Node.js high-resolution timing](https://nodejs.org/api/process.html#processhrtimebigint)
