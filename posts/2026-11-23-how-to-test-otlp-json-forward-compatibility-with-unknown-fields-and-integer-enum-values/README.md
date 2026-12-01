# Test OTLP JSON Forward Compatibility with Unknown Fields and Integer Enums

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, JSON, Testing, Compatibility

Description: Build controlled OTLP JSON probes that distinguish unknown-field tolerance, integer enum handling, and preservation of known telemetry fields.

A receiver can accept yesterday's telemetry and reject tomorrow's payload after an exporter adds a field. A successful HTTP response can also hide a different problem: the decoder accepted the request but discarded the span you intended to send.

Test compatibility with a valid baseline and small, independent mutations. The assertion is that supported telemetry survives decoding, not simply that the endpoint returns HTTP 200.

## Separate the protocol rules

[OTLP JSON encoding](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding) requires receivers to ignore unknown message field names and decode the remainder normally. Enum fields must contain integers, such as `"kind": 2`; enum names such as `"SPAN_KIND_SERVER"` are forbidden. Field names use lowerCamelCase, identifiers use hexadecimal, and 64-bit timestamps are serialized as decimal strings.

These details differ from generic [ProtoJSON](https://protobuf.dev/programming-guides/json/), which supports enum names and normally rejects unknown fields unless configured otherwise. Reusing a generic JSON decoder without adapting it to OTLP can therefore introduce incompatibilities.

An unfamiliar numeric enum value is a separate case. The [trace schema](https://github.com/open-telemetry/opentelemetry-proto/blob/v1.11.0/opentelemetry/proto/trace/v1/trace.proto) uses proto3 and currently defines span kinds from 0 through 5. Proto3 uses [open enums](https://protobuf.dev/programming-guides/enum/), which can retain unrecognized numeric values. A probe using `999` tests that decoding boundary; it does not assign a new span-kind meaning or establish that every backend can store and display it.

## Start a receiver with visible output

The local checks below used Collector Contrib 0.166.0. Use a local Collector distribution containing the `otlp` receiver and `debug` exporter. Record its version and save this as `compatibility.yaml`:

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

```bash
otelcol-contrib --version
otelcol-contrib validate --config=compatibility.yaml
otelcol-contrib --config=compatibility.yaml
```

Leave the Collector running in that terminal. This pipeline has no processors that could filter or rewrite your probe. The [debug exporter](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/debugexporter/README.md) exposes decoded telemetry, but its text format is unstable: inspect the values rather than building CI assertions around its exact formatting.

## Generate independent probes

Save the following as `make_probes.py` and run `python3 make_probes.py` in a fresh diagnostic directory:

```python
import copy
import json
import secrets
import time
from pathlib import Path

start = time.time_ns()
baseline = {
    "resourceSpans": [{
        "resource": {"attributes": [{
            "key": "service.name",
            "value": {"stringValue": "otlp-compatibility-test"}
        }]},
        "scopeSpans": [{
            "scope": {"name": "compatibility-probe"},
            "spans": [{
                "traceId": secrets.token_hex(16),
                "spanId": secrets.token_hex(8),
                "name": "known-span",
                "kind": 2,
                "startTimeUnixNano": str(start),
                "endTimeUnixNano": str(start + 1_000_000),
                "attributes": [{
                    "key": "probe.marker",
                    "value": {"stringValue": "must-survive"}
                }]
            }]
        }]
    }]
}

def span(payload):
    return payload["resourceSpans"][0]["scopeSpans"][0]["spans"][0]

cases = {name: copy.deepcopy(baseline) for name in (
    "baseline", "unknown-request", "unknown-span",
    "enum-unknown", "enum-name"
)}
cases["unknown-request"]["futureRequestField"] = {"nested": [1, 2]}
span(cases["unknown-span"])["futureSpanField"] = {"nested": [3, 4]}
span(cases["enum-unknown"])["kind"] = 999
span(cases["enum-name"])["kind"] = "SPAN_KIND_SERVER"

# Removing each added field must recover the entire baseline.
request_check = copy.deepcopy(cases["unknown-request"])
del request_check["futureRequestField"]
assert request_check == baseline
span_check = copy.deepcopy(cases["unknown-span"])
del span(span_check)["futureSpanField"]
assert span_check == baseline

for name, payload in cases.items():
    Path(f"{name}.json").write_text(json.dumps(payload) + "\n")
print("Trace:", span(baseline)["traceId"])
print("Span:", span(baseline)["spanId"])
```

The unknown fields are extra message members. An unfamiliar attribute key inside `attributes` would not test this behavior, because it is ordinary telemetry data. Likewise, replacing `resourceSpans` with a misspelling would remove the baseline data and could produce an accepted empty request.

Each file deliberately retains the same IDs and timestamps for direct comparison in this local pipeline. When testing a backend that deduplicates spans, use separate runs with fresh IDs and preserve an expected record for each run.

## Send and inspect each case

In a second terminal, send the baseline first:

```bash
case_name=baseline
curl --silent --show-error --max-time 10 \
  -D "$case_name.headers" -o "$case_name.response.json" \
  -w 'HTTP %{http_code}\n' \
  -H 'Content-Type: application/json' \
  --data-binary "@$case_name.json" \
  http://127.0.0.1:4318/v1/traces
cat "$case_name.response.json"
```

Repeat the command with each filename stem as `case_name`, inspecting the Collector output after each request. Keep transport failures separate from HTTP responses.

| Case | What to verify |
| --- | --- |
| `baseline` | One span with the printed IDs, service name, timestamps, marker attribute, and server kind (`2`). |
| `unknown-request` | The same known data survives; the added request field is ignored. |
| `unknown-span` | The same known data survives; the added span field is ignored. |
| `enum-unknown` | Record whether decoding retains numeric kind `999`; inspect later processing separately. |
| `enum-name` | A deliberately invalid OTLP encoding. Acceptance demonstrates parser tolerance, not permission for producers to send names. |

Check the response body as well as the status. The [trace response schema](https://github.com/open-telemetry/opentelemetry-proto/blob/v1.11.0/opentelemetry/proto/collector/trace/v1/trace_service.proto) defines `partialSuccess`, including `rejectedSpans` and an optional diagnostic message. An HTTP success alone does not prove that your expected span survived.

If debug output renders an unfamiliar kind as a label, it cannot establish numeric preservation. For automated tests, decode and reserialize through the deployed parser version, then assert the numeric field and known values. The Collector's [ExportRequest JSON methods](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/ptrace/ptraceotlp/request.go) provide that boundary without requiring a storage backend. Compare decoded values, allowing omitted defaults and changed object-key ordering.

In a local Collector Contrib 0.166.0 run, all five requests returned HTTP 200 and exported one span. A temporary file exporter confirmed that known values survived, unknown fields were absent from the output, and numeric kind `999` remained intact. The named enum was accepted and serialized as `2`; that is parser tolerance, while the OTLP producer rule still requires integers. These results cover the local trace receiver and exporter, not a remote gateway or storage backend.

## Fix the failing boundary

If the baseline fails, resolve its endpoint, encoding, or receiver configuration before interpreting compatibility results. If only unknown-field probes fail, inspect custom gateways and strict schema validators in front of the receiver. An OTLP decoder must skip unknown members recursively while retaining known fields. Ignoring them does not promise to forward them to the next hop.

If named enums appear in real exporter output, fix serialization to emit integers. If numeric values disappear, examine enum conversions and exhaustive switches between decoding and export. Retain unfamiliar values where the component acts as a relay; document any downstream semantic restrictions separately.

Repeat the probes against the oldest supported receiver and the proposed upgrade, then through the real gateway and processing chain. These trace fixtures do not establish equivalent behavior for metric or log decoders; add signal-specific baselines before making that claim.

## References

- [OTLP specification](https://github.com/open-telemetry/opentelemetry-proto/blob/main/docs/specification.md)
- [ProtoJSON schema evolution rules](https://protobuf.dev/programming-guides/json/#protojson-wire-safety)
- [OTLP receiver configuration](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md)
