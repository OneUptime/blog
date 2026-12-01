# How to Verify That a Telemetry Backend Preserves Custom OpenTelemetry Resource Attributes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, Troubleshooting

Description: Send a typed OTLP canary and compare pipeline output, stored telemetry, and search behavior to verify custom resource attribute preservation.

A custom resource attribute can appear in Collector output and still be absent from a dashboard filter. That observation alone does not tell you whether the backend dropped it, converted it, stored it without indexing it, or exposes it somewhere else.

Test those possibilities separately. Resource attributes describe the observed source of telemetry; they are distinct from attributes on an individual span. Start by checking the resource section of the record, not just its span tags. [Resource data model](https://opentelemetry.io/docs/specs/otel/resource/data-model/).

## Define the result you expect

Use a test service and a few non-sensitive sentinel values. Write down the exact key, value, and type you expect to retrieve. Include a string, integer, Boolean, and string array if your application needs those types. OTLP represents these using distinct `AnyValue` fields. [OTLP value definitions](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/common/v1/common.proto).

Record the backend version, tenant, retention window, Collector configuration, and ingestion endpoint. Run the first check on an isolated test route with a known sampling policy. A missing entire trace is an ingestion or sampling investigation before it is an attribute-preservation failure.

## Generate one identifiable trace

Save this Python 3 script as `make_probe.py`. It uses only the standard library and writes `probe.json` in the current directory:

```python
import json
import time
import uuid
from pathlib import Path

trace_id = uuid.uuid4().hex
end = time.time_ns()
attributes = [
    {"key": "service.name", "value": {"stringValue": "resource-check"}},
    {"key": "example.validation.owner", "value": {"stringValue": "platform"}},
    {"key": "example.validation.revision", "value": {"intValue": "42"}},
    {"key": "example.validation.enabled", "value": {"boolValue": True}},
    {"key": "example.validation.zones", "value": {"arrayValue": {
        "values": [{"stringValue": "east"}, {"stringValue": "west"}]
    }}},
]
payload = {"resourceSpans": [{
    "resource": {"attributes": attributes},
    "scopeSpans": [{
        "scope": {"name": "resource-preservation-check"},
        "spans": [{
            "traceId": trace_id,
            "spanId": uuid.uuid4().hex[:16],
            "name": "resource-check",
            "kind": 1,
            "startTimeUnixNano": str(end - 1_000_000),
            "endTimeUnixNano": str(end),
        }],
    }],
}]}
Path("probe.json").write_text(json.dumps(payload, indent=2))
print("Trace ID:", trace_id)
```

The resource lives above `scopeSpans`, so these values cannot accidentally become span attributes. The IDs have the required trace and span lengths. [Trace message definitions](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/trace/v1/trace.proto).

Run the script, then send the file to a test Collector with OTLP/HTTP JSON enabled:

```bash
python3 make_probe.py
curl --fail --silent --show-error \
  --header 'Content-Type: application/json' \
  --data-binary @probe.json \
  http://127.0.0.1:4318/v1/traces
```

Replace the address with your test route and its required authentication and TLS configuration. The example uses localhost, not a publicly exposed receiver. [`curl --data-binary`](https://curl.se/docs/manpage.html#--data-binary) sends the file as a POST body.

OTLP JSON uses hexadecimal trace IDs, numeric enum values, and decimal strings for 64-bit integers. An `intValue` written as `"42"` therefore represents an integer, not a string attribute. Inspect the response body as well as HTTP status: `partialSuccess` can report rejected spans or warnings even with HTTP 200. Acceptance by a Collector does not establish delivery through every later hop. [OTLP encoding and responses](https://opentelemetry.io/docs/specs/otlp/).

## Compare the last Collector boundary

Temporarily add this exporter to the test Collector:

```yaml
exporters:
  debug/resource_check:
    verbosity: detailed
    sampling_thereafter: 1
```

This is a configuration fragment. Add `debug/resource_check` to the existing traces pipeline's exporter list alongside the configured backend exporter. Preserve its receivers and processors. A configured exporter does nothing until a pipeline references it. [Collector configuration](https://opentelemetry.io/docs/collector/configuration/).

Find the printed trace ID and inspect its resource values after processing. Detailed debug output is for inspection, not a stable machine-readable interchange format. Remove the temporary exporter after the check. [Debug exporter](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/debugexporter/README.md).

If a value differs here, inspect resource, transform, and filtering configuration before blaming storage. If it matches, continue to the backend; debug output still does not prove that the other exporter delivered successfully. The Collector troubleshooting guide recommends inspecting individual pipeline stages to localize problems. [Collector troubleshooting](https://opentelemetry.io/docs/collector/troubleshooting/).

## Separate preservation from searchability

Retrieve the trace by its printed ID using the backend's documented detail view or read API. Compare the resource attributes with `probe.json`, including types and array elements. Then separately try the backend's supported resource-attribute filter syntax.

| Observation | Next investigation |
| --- | --- |
| Trace cannot be retrieved | Routing, tenant, sampling, export failures, or retention |
| Resource key absent from retrieved data | Backend ingestion mapping, allowlists, or attribute limits |
| Value present but type changed | Serialization or backend type conversion |
| Value intact but filter finds nothing | Index configuration, query syntax, or indexing delay |

Consult that backend's documentation for storage representation and query guarantees; a dashboard's field picker is not a complete storage audit. If neither its API nor UI exposes original types, record type preservation as unverified.

Repeat the canary after pipeline or backend upgrades, and repeat separately for logs and metrics when you depend on them. Passing this trace test does not establish behavior for every signal or production route. Keep the payload, trace ID, response, and retrieved record together so a future regression has a concrete comparison.
