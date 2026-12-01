# How to Test String and Map Log Bodies with the Alpha OpenTelemetry Redaction Processor

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Build a local OTLP regression test that checks redaction of plain text, structured maps, nested objects, and arrays before a Collector upgrade.

A log body can contain plain text, a structured object, or an array. A successful test with one string therefore says little about the records your JSON logger produces. Build a small fixture that sends the same synthetic secret in each shape, then inspect the exported payload.

This example targets **Collector Contrib v0.166.0**. Its redaction processor supports logs at alpha stability, so keep the binary version with your test results and rerun the fixtures before upgrading. The [component documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/README.md) describes the available settings.

## Start a local test pipeline

Save this as `redaction.yaml` in an empty test directory. The listener accepts connections only from your machine; the file exporter captures the processed records locally.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
processors:
  redaction:
    allow_all_keys: true
    blocked_values:
      - 'SECRET_[A-Z]+'
    summary: silent
exporters:
  file:
    path: ./redacted.json
    flush_interval: 100ms
service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [redaction]
      exporters: [file]
```

`allow_all_keys` keeps this test focused on value masking. Without it, the default empty allow list removes attributes and map keys, which can make an apparently successful test hide the fact that useful fields disappeared.

Start the matching binary:

```bash
./otelcol-contrib --version
./otelcol-contrib validate --config redaction.yaml
./otelcol-contrib --config redaction.yaml
```

Configuration validation checks that the components and fields are recognized. It does not prove that the pattern matches your log data.

## Send different body shapes

In another terminal, run this Python script. It uses the [OTLP JSON representation](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding), where a structured body is a `kvlistValue`, rather than a JSON document stored inside `stringValue`.

```python
import json
import urllib.request

def value(item):
    if isinstance(item, str):
        return {"stringValue": item}
    if isinstance(item, dict):
        return {"kvlistValue": {"values": [
            {"key": key, "value": value(val)}
            for key, val in item.items()
        ]}}
    if isinstance(item, list):
        return {"arrayValue": {"values": [value(val) for val in item]}}
    raise TypeError(type(item))

bodies = [
    "token=SECRET_ALPHA",
    {"message": "token=SECRET_ALPHA",
     "nested": {"credential": "SECRET_BETA"},
     "items": ["SECRET_GAMMA", "ordinary"]},
]
payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": [
    {"body": value(body)} for body in bodies
]}]}]}
request = urllib.request.Request(
    "http://127.0.0.1:4318/v1/logs",
    data=json.dumps(payload).encode(),
    headers={"Content-Type": "application/json"},
)
with urllib.request.urlopen(request) as response:
    print(response.status, response.read().decode())
```

Wait for the file flush, then stop the Collector gracefully. The [file exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md) writes newline-delimited OTLP JSON by default. Each line can contain several records.

## Check values and structure

Inspect every exported record. The expected decoded bodies are:

```json
[
  "token=****",
  {
    "message": "token=****",
    "nested": {"credential": "****"},
    "items": ["****", "ordinary"]
  }
]
```

Check both sides of the contract: all three canaries disappeared, and the harmless value `ordinary` survived. Also verify that the object and array remain structured. A test that only searches for the original secret can pass when an entire record was accidentally dropped.

The [v0.166.0 implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go) walks map and array bodies recursively. Key rules operate on individual map keys as it walks; an ignored parent key can bypass the whole subtree. Do not infer recursive body behavior from how a map stored in an attribute is handled.

## Extend the fixture to your actual inputs

Add a JSON-encoded string, an empty body, numeric values, escaped newlines, and the nested structures emitted by your application. Give every test case a harmless identifier so you can verify the output count and find the corresponding record.

Run a second configuration with your real key allow list. Include required parent and child keys, then assert that operational fields such as the event name survive. Finally, test any `ignored_keys`, `allowed_values`, or hashing settings separately; each changes what the processor does with a match.

Use synthetic secrets throughout. A detailed debug exporter, local output file, or failing assertion can itself retain the input you were trying to protect. Keep this fixture small enough to run for every Collector version or policy change, and compare the decoded records rather than relying on an HTTP success response.
