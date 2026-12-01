# Parse Vendor Logs with OTTL Grok Patterns and Named Captures

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Grok, Log Parsing

Description: Extract typed fields from vendor-style logs with OTTL Grok patterns, custom definitions, explicit aliases, and tests for nonmatches and conversion failures.

A vendor log can look readable while remaining awkward to query. Device names, addresses, counters, and timing values are all buried in one string. Grok lets you describe those pieces using reusable patterns, then give each captured value an explicit attribute name.

This tutorial uses **OpenTelemetry Collector Contrib 0.166.0** and a fictional appliance format. It is a tested example to adapt to your producer, not a claim of compatibility with a particular vendor:

```text
2026-12-01T10:15:00Z edge-fw action=ALLOW src=192.0.2.10 bytes=512 latency_ms=1.25 cached=true
```

The log body is one line without a trailing newline. Preserve the exact spacing and line endings in your own fixtures when adapting the pattern.

## Choose the Output Names and Types

The released converter is `ExtractGrokPatterns(target, pattern, namedCapturesOnly, patternDefinitions)`. The last two arguments are optional. The [OTTL documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#extractgrokpatterns) describes built-in patterns, aliases, and type hints.

| Capture | Result |
|---|---|
| `%{IP:source.address}` | String attribute named `source.address` |
| `%{NONNEGINT:vendor.bytes:int}` | Integer attribute |
| `%{NUMBER:vendor.latency_ms:double}` | Floating-point attribute |
| `%{BOOL:vendor.cached:boolean}` | Boolean attribute |
| `%{VENDOR_ACTION:vendor.action}` | String captured using our custom pattern |

Without a type hint, captures remain strings. Dots in aliases are literal attribute-key characters; `vendor.bytes` does not create a nested `vendor` object.

```mermaid
flowchart LR
    A[Vendor log string] --> B[Built-in and custom patterns]
    B --> C[Capture aliases identify fields]
    C --> D[Type hints convert values]
    D --> E[Map of typed attributes]
```

Set `namedCapturesOnly` to `true` to avoid captures named merely after unaliased Grok patterns. Composite definitions can contain their own named captures, so verify the complete output key set. The [pinned Go-Grok library](https://github.com/elastic/go-grok/blob/v0.3.1/README.md) explains how aliases and typed captures work.

## Build a Static Pattern with Two Custom Definitions

Create a fresh scratch directory and save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24318

processors:
  transform/vendor:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - set(log.attributes["vendor.parsed"], false)
          - >-
            set(log.cache["vendor"], ExtractGrokPatterns(log.body,
            "^%{TIMESTAMP_ISO8601:vendor.timestamp} %{VENDOR_DEVICE:vendor.device}
            action=%{VENDOR_ACTION:vendor.action} src=%{IP:source.address}
            bytes=%{NONNEGINT:vendor.bytes:int} latency_ms=%{NUMBER:vendor.latency_ms:double}
            cached=%{BOOL:vendor.cached:boolean}$",
            true, ["VENDOR_DEVICE=edge-[a-z0-9-]+", "VENDOR_ACTION=ALLOW|DENY"]))
            where IsString(log.body)
          - merge_maps(log.attributes, log.cache["vendor"], "insert") where IsMap(log.cache["vendor"])
          - set(log.attributes["vendor.parsed"], true) where IsMap(log.cache["vendor"]) and Len(log.cache["vendor"]) > 0

exporters:
  file:
    path: ./out.jsonl
    flush_interval: 100ms

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs:
      receivers: [otlp]
      processors: [transform/vendor]
      exporters: [file]
```

The folded YAML statement joins its pattern lines with spaces. `patternDefinitions` is a list of `NAME=pattern` strings, rather than a YAML map. Here it limits device names to `edge-...` and actions to `ALLOW` or `DENY`.

The `^` and `$` anchors require the whole body to match. Without anchoring, matching a substring can hide an unexpected prefix or suffix. Literal patterns are compiled during configuration setup; patterns supplied through dynamic paths are compiled while processing records. The [converter source](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_extract_grok_patterns.go) shows both paths.

The original body remains unchanged. `insert` adds missing attributes and preserves existing ones. This makes a trusted inventory attribute take precedence over the device name extracted from a message. If the body should be authoritative, choose `upsert` deliberately and test those collisions.

Capturing `vendor.timestamp` does not set the log record's timestamp. Likewise, a severity-like capture would not automatically update severity fields. Parsing also does not establish business ranges: a syntactically valid number is not necessarily an acceptable latency.

## Distinguish Nonmatches from Errors

An ordinary nonmatch returns an empty map. An integer that matches the pattern but exceeds the supported conversion range causes a runtime error. With the configured `ignore` policy, that error is logged and the record continues without extracted fields. The false marker alone does not distinguish these cases; inspect the Collector's error evidence too.

```mermaid
flowchart TD
    A[Original body] --> B{String?}
    B -->|No| U[Keep body with false marker]
    B -->|Yes| C[Match static Grok pattern]
    C -->|No match| U
    C -->|Match| D[Convert typed captures]
    D -->|Conversion error| E[Log error under ignore policy]
    E --> U
    D -->|Success| F[Insert attributes and set true marker]
    F --> G[Export original body and attributes]
    U --> G
```

Invalid regex syntax, unknown pattern names, malformed custom definitions, and a literal pattern without named captures when `true` is requested are configuration failures. `error_mode: ignore` does not bypass those failures. See the [transform error policy](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config).

## Send Positive and Negative Fixtures

Validate and start the pinned executable from the scratch directory:

```bash
otelcol-contrib --version
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

Once it reports readiness, save and run `send.py` in another terminal:

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

line = ("2026-12-01T10:15:00Z edge-fw action=ALLOW src=192.0.2.10 "
        "bytes=512 latency_ms=1.25 cached=true")
cases = {
    "valid": line,
    "false": line.replace("ALLOW", "DENY").replace("cached=true", "cached=false"),
    "collision": line,
    "prefix": "prefix " + line,
    "suffix": line + " extra",
    "unknown_action": line.replace("ALLOW", "DROP"),
    "bad_number": line.replace("bytes=512", "bytes=oops"),
    "overflow": line.replace("bytes=512", "bytes=9223372036854775808"),
    "empty": "",
    "non_string": 42,
}
records = []
for name, body in cases.items():
    attrs = [{"key": "case", "value": {"stringValue": name}}]
    if name == "collision":
        attrs.append({"key": "vendor.device", "value": {"stringValue": "inventory-01"}})
    encoded = {"stringValue": body} if isinstance(body, str) else {"intValue": str(body)}
    records.append({"body": encoded, "attributes": attrs})
request = Request(
    "http://127.0.0.1:24318/v1/logs",
    data=json.dumps({"resourceLogs": [{"scopeLogs": [
        {"logRecords": records}
    ]}]}).encode(),
    headers={"Content-Type": "application/json"},
)
with build_opener(ProxyHandler({})).open(request, timeout=3) as response:
    print(response.status)
Path("inputs.json").write_text(json.dumps(cases))
```

Wait for all ten records in `out.jsonl`, then stop this disposable Collector with Ctrl-C. HTTP success is insufficient evidence because the pipeline intentionally retains unparsed records.

## Check OTLP Types as Well as Values

Save this as `verify.py` and run `python3 verify.py`:

```python
import json
from pathlib import Path

inputs = json.loads(Path("inputs.json").read_text())
seen = set()
for line in Path("out.jsonl").read_text().splitlines():
    for resource in json.loads(line).get("resourceLogs", []):
        for scope in resource.get("scopeLogs", []):
            for record in scope.get("logRecords", []):
                attrs = {a["key"]: a["value"] for a in record["attributes"]}
                name = attrs.pop("case")["stringValue"]
                assert name not in seen
                seen.add(name)
                parsed = name in {"valid", "false", "collision"}
                expected = {"vendor.parsed": {"boolValue": parsed}}
                if parsed:
                    expected.update({
                        "vendor.timestamp": {"stringValue": "2026-12-01T10:15:00Z"},
                        "vendor.device": {"stringValue": "inventory-01" if name == "collision" else "edge-fw"},
                        "vendor.action": {"stringValue": "DENY" if name == "false" else "ALLOW"},
                        "source.address": {"stringValue": "192.0.2.10"},
                        "vendor.bytes": {"intValue": "512"},
                        "vendor.latency_ms": {"doubleValue": 1.25},
                        "vendor.cached": {"boolValue": name != "false"},
                    })
                assert attrs == expected, (name, attrs)
                body = inputs[name]
                encoded = {"stringValue": body} if isinstance(body, str) else {"intValue": str(body)}
                assert record["body"] == encoded
assert seen == set(inputs)
print("All ten records have the expected attributes, types, and original bodies")
```

OTLP JSON represents this integer as `{"intValue":"512"}`. Checking only the decoded digits would miss an accidental `{"stringValue":"512"}`. The verifier also checks false booleans and rejects unexpected capture keys.

The ten-record local run passed on 0.166.0. Only the overflow case generated a conversion error; ordinary nonmatches returned no captures, and the non-string body skipped extraction. Separate validation controls rejected the four configuration failures described above.

Before deployment, replace the fictional samples with representative vendor records, including version changes and malformed lines. Grok in this Collector uses Go-Grok's RE2-based behavior, so importing a Logstash pattern is a starting point for testing rather than proof of compatibility. Preserve the raw message until the extracted names, types, and collision policy match your downstream queries.
