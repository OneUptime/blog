# Build an OTTL Attribute Allowlist from a Runtime Slice

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Log Processing, Troubleshooting

Description: Use runtime slices with OTTL keep_keys, define empty and malformed-list behavior, and verify exact exported attributes without silently bypassing filtering.

An attribute allowlist does not have to be a literal list in every OTTL statement. If a trusted upstream step supplies an actual list of keys, `keep_keys` can read that list at runtime:

```text
keep_keys(log.attributes, log.attributes["_policy.allowed_keys"])
```

This guide tests **OpenTelemetry Collector Contrib 0.166.0**. The example selects different attributes for different log records and rejects malformed policy values instead of continuing with unfiltered attributes.

## Check the Version and the Argument Shape

Runtime slices for `keep_keys` arrived in **0.163.0**, along with the beta `pkg.ottl.functions.enableDynamicSliceArguments` gate. It remains enabled by default in 0.166.0. See the [release changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md) and [pinned gate documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/README.md#pkgottlfunctionsenabledynamicslicearguments).

The second argument must resolve to a slice whose elements are strings. A string containing comma-separated keys or JSON array text is still a string. The documentation's `keys[]` notation describes the argument type; it is not a separate YAML configuration property. Pass the path directly as shown above. A literal list remains valid when the policy is fixed:

```text
keep_keys(log.attributes, ["http.request.method", "http.response.status_code"])
```

The [function reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#keep_keys) also permits a converter expression that produces a slice. This example uses a path so it can exercise both valid and malformed runtime values without an additional parser.

Disabling the dynamic-slice gate caused the example configuration to fail validation with an error explaining that a path or converter requires the gate. Lambda expressions are not needed here.

## Decide Who Controls the List

`_policy.allowed_keys` is a convention used by this example, not an authenticated or reserved Collector field. In production, a trusted step must supply or overwrite it. If arbitrary producers can choose their own lists, they can request that unwanted keys survive. Use a static, operator-controlled list for enforced redaction unless the runtime policy source is trusted.

The fixture below acts as that trusted upstream sender on localhost. It also removes the policy field after filtering, even if the list includes its own field name.

```mermaid
flowchart LR
    A[Trusted policy source] --> B[Record with a list of approved keys]
    B --> C[Evaluate runtime list]
    C --> D[Keep matching log attributes]
    D --> E[Remove policy field]
    E --> F[Export selected record]
```

This operation affects `log.attributes` only. It does not inspect log bodies, resource or scope attributes, or the contents of retained values. A retained map keeps its nested contents. Trace IDs, span IDs, and timestamps are separate fields and remain untouched. Treat this as attribute selection for the specified map, not comprehensive secret removal.

## Make Empty and Invalid Lists Different Decisions

These cases were verified against the running Collector:

| Runtime policy | Behavior |
|---|---|
| List of strings | Keep existing keys that match exactly |
| Empty list `[]` | Remove every log attribute, but retain the record |
| Duplicate or nonexistent key names | No duplicate attributes or new keys are created |
| `"http.*"` inside a list | Match that literal key, not an HTTP-key wildcard |
| Missing policy or empty OTLP AnyValue | Error: `keys cannot be nil` |
| String or map instead of a list | Error: `expected a slice` |
| List containing an integer, boolean, or empty value | Error: `expected string` |

The [implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_keep_keys.go) builds the complete key set before removing entries. Its [tests](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_keep_keys_test.go) also check that an evaluation error leaves the target map unchanged. It does not convert numeric list elements into strings.

That ordering matters for `error_mode`. With `ignore`, a malformed list can leave all original data attributes in place and continue to the exporter. A separate local control demonstrated exactly that. `IsList` alone is insufficient: it checks the container, not that every element is a string. A conditional that simply skips filtering on invalid input can also preserve the unwanted attributes.

```mermaid
flowchart TD
    A[Evaluate the list and every element] --> B{Valid string list?}
    B -->|Yes| C{Empty?}
    C -->|Yes| D[Clear log attributes]
    C -->|No| E[Retain exact matching keys]
    D --> F[Remove policy field and export]
    E --> F
    B -->|No| G[Propagate execution error]
    G --> H[No payload export in this call]
```

Use `propagate` when an invalid list must fail this pipeline rather than bypass selection. This rejects the payload, including otherwise valid records in that payload; it is not per-record quarantine. The [transform error modes](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config) describe the tradeoff.

## Configure and Test the Whole Path

Create a fresh scratch directory and save this as `collector.yaml`. Keep this lab on localhost and use synthetic data. It has no batch processor or other asynchronous boundary before the transform, so execution errors return directly to its OTLP HTTP caller.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25018

processors:
  transform/allowlist:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - keep_keys(log.attributes, log.attributes["_policy.allowed_keys"])
          - delete_key(log.attributes, "_policy.allowed_keys")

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
      processors: [transform/allowlist]
      exporters: [file]
```

Validate and run it with the 0.166.0 Contrib binary:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Wait for the ready message. In a second terminal in the same directory, save this as `send.py`. It sends six valid records together, then seven malformed-list requests. Each rejected request includes a valid companion record to test the payload-level failure behavior.

```python
import json
from pathlib import Path
from urllib.error import HTTPError
from urllib.request import Request, ProxyHandler, build_opener

POLICY = "_policy.allowed_keys"
opener = build_opener(ProxyHandler({}))
values = {
    "http.request.method": {"stringValue": "GET"},
    "http.response.status_code": {"intValue": "200"},
    "cache.hit": {"boolValue": False},
    "details": {"kvlistValue": {"values": [
        {"key": "attempts", "value": {"intValue": "0"}},
        {"key": "labels", "value": {"arrayValue": {"values": [
            {"stringValue": ""}, {"boolValue": False}]}}}]}},
    "unwanted": {"stringValue": "synthetic-only"},
}

def strings(keys):
    return {"arrayValue": {"values": [{"stringValue": key} for key in keys]}}

def record(number, policy):
    attrs = [{"key": key, "value": value} for key, value in values.items()]
    if policy is not None:
        attrs.append({"key": POLICY, "value": policy})
    return {"body": {"stringValue": "Synthetic event"}, "attributes": attrs,
            "traceId": "11111111111111111111111111111111",
            "spanId": format(number, "016x"),
            "timeUnixNano": str(1796126400000000000 + number)}

def send(records):
    payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": records}]}]}
    request = Request("http://127.0.0.1:25018/v1/logs", json.dumps(payload).encode(),
                      {"Content-Type": "application/json"})
    try:
        with opener.open(request, timeout=10) as response:
            return response.status, json.loads(response.read())
    except HTTPError as error:
        return error.code, json.loads(error.read())

lists = [
    ["http.request.method", "http.response.status_code"],
    ["cache.hit", "details"],
    [],
    ["http.request.method", "http.request.method", "absent"],
    [POLICY, "cache.hit"],
    ["http.*"],
]
good = [record(i, strings(keys)) for i, keys in enumerate(lists, 1)]
Path("inputs.json").write_text(json.dumps({"records": good, "lists": lists}))
assert send(good)[0] == 200

bad = [None, {}, {"stringValue": "http.request.method"}, {"kvlistValue": {}}]
bad += [{"arrayValue": {"values": [{"stringValue": "http.request.method"}, item]}}
        for item in [{"intValue": "7"}, {"boolValue": False}, {}]]
responses = []
for i, policy in enumerate(bad, 1):
    # Even this valid companion must not reach the exporter on payload failure.
    companion = record(100 + i, strings(["cache.hit"]))
    status, body = send([companion, record(200 + i, policy)])
    assert 400 <= status < 600 and body.get("code", 0) != 0, (status, body)
    responses.append({"case": i, "status": status, "body": body})
Path("responses.json").write_text(json.dumps(responses, indent=2))
print("Sent six valid records; seven malformed-list payloads were rejected")
```

```bash
python3 send.py
```

All seven malformed-list requests returned **HTTP 503** with diagnostic body code **14** in this test. OTLP HTTP specifies 503 as [retryable](https://opentelemetry.io/docs/specs/otlp/#retryable-response-codes), so a real client can keep retrying the invalid policy and its valid companions until the policy is corrected or its retry budget expires. Rejection in one call does not prove permanent removal. The fixture makes one attempt per case.

Stop the disposable Collector gracefully with Ctrl-C and wait for exit so the file exporter flushes. Save this as `verify.py`:

```python
import copy
import json
from pathlib import Path

def index(records):
    result = {}
    for record in records:
        row = copy.deepcopy(record)
        attrs = row.pop("attributes", [])
        keys = [item["key"] for item in attrs]
        assert len(keys) == len(set(keys)), "Duplicate attribute keys"
        row["attributes"] = {item["key"]: item["value"] for item in attrs}
        identity = row["spanId"]
        assert identity not in result, "Duplicate record identity"
        result[identity] = row
    return result

inputs = json.loads(Path("inputs.json").read_text())
expected = index(inputs["records"])
for source, keys in zip(inputs["records"], inputs["lists"]):
    row = expected[source["spanId"]]
    row["attributes"] = {key: value for key, value in row["attributes"].items()
                         if key in keys and key != "_policy.allowed_keys"}
records = [record for line in Path("out.jsonl").read_text().splitlines()
           for resource in json.loads(line)["resourceLogs"]
           for scope in resource["scopeLogs"] for record in scope["logRecords"]]
actual = index(records)
assert actual == expected, (actual, expected)
assert len(actual) == 6
print("PASS: exact keys, typed values, record identities, and rejected-payload absence")
```

```bash
python3 verify.py
```

The verifier compares exact OTLP value objects, so changing an integer to a string fails even if its displayed value looks identical. It detects duplicate keys and records, checks body and identity fields, and requires the empty-list record to survive with no attributes. The exported file must contain only the six accepted records; none of the rejected requests' companions may appear.

This fixture passed on 0.166.0. Deliberately adding an unwanted key, changing a retained value's type, or removing the empty-list record made verification fail. Those are local Collector/file-export checks, not tests of an external backend or a production policy source. Run the same assertions with representative synthetic records whenever the policy supplier or Collector version changes.
