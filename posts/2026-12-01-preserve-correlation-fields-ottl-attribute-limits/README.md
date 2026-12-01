# Preserve Correlation Fields When OTTL Limits Attribute Counts

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Log Processing, Troubleshooting

Description: Limit log attribute counts with OTTL while preserving priority correlation keys, testing boundary cases, and keeping native trace and span IDs unchanged.

Reducing log attributes can remove the request or job identifier you need during an incident. OTTL's `limit` function accepts priority keys that protect those attributes when the map exceeds its count budget:

```text
limit(log.attributes, 4, ["app.request_id", "app.job_id"])
```

Here, four is the total attribute limit, including the protected keys. The two `app.*` names are custom application fields used by this example; replace them with the actual correlation attributes your producers emit.

This guide uses **OpenTelemetry Collector Contrib 0.166.0** and verifies the behavior with real OTLP log records.

## Separate Native IDs from Attribute Keys

The OpenTelemetry [log data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/) gives trace and span IDs dedicated fields. In OTTL, those are `log.trace_id` and `log.span_id`. They are separate from `log.attributes`, so limiting that map does not consume or remove the native ID fields.

An application attribute named `trace_id` is still an ordinary attribute. Protecting it does not populate `log.trace_id`. Likewise, `service.name` on the resource is outside the log attribute map. Use the [log context paths](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md) to identify where each field actually lives before choosing priorities.

```mermaid
flowchart TD
    A[OpenTelemetry log] --> B[Native trace ID and span ID]
    A --> C[Log attribute map]
    A --> D[Resource service name]
    C --> E[Present priority attributes]
    C --> F[Other attributes]
    E --> G[Bounded log attribute map]
    F -->|Remaining capacity| G
    B --> H[Unchanged by this map limit]
    D --> H
```

Priority preservation guarantees that an existing key and its value survive. It does not guarantee that the value is a valid, nonempty identifier. A present empty AnyValue is also preserved and counted. A missing key is never created. Validate or repair correlation data upstream when your application requires it; `limit` cannot reconstruct an ID that was never recorded.

## Reserve Capacity with a Unique Priority List

The [function reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#limit) defines a limit on the number of entries in the target map. The following boundaries were checked against the 0.166.0 binary:

| Situation | Result |
|---|---|
| Map already at or below the limit | No entries change |
| Map exceeds the limit | Present priority keys survive; other entries fill remaining capacity |
| Priority key is absent | It stays absent and consumes no runtime slot |
| Unique priority count equals the limit | Configuration is accepted; all present priorities survive |
| Priority list has more entries than the limit | Configuration validation fails |
| Limit is zero and priorities are empty | All attributes are removed; the log record survives |
| Negative limit | Configuration validation fails |

The reference currently says the priority count must be less than the limit. The [released implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_limit.go) rejects only a count greater than the limit, and the [upstream tests](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_limit_test.go) explicitly cover equality. The local equality control also passed.

Keep the priority list unique. Validation counts its entries before deduplication, and runtime counting visits each entry. In a control with limit four and priorities `app.request_id`, `app.request_id`, and `app.job_id`, both keys were present but only three total attributes survived. The duplicate used capacity during counting. A list containing the same key twice also failed validation when the limit was one.

Do not depend on a particular set of non-priority survivors. The reference describes their selection as random; it does not promise alphabetical order, insertion order, or ranked retention. Test that required keys survive and the count is bounded, rather than hard-coding incidental survivors from one run.

## Apply the Limit After Attribute Enrichment

Put correlation extraction and other attribute-producing processors before the final count limit. A processor that adds log attributes afterward can exceed the budget again.

```mermaid
flowchart LR
    A[Parse and populate correlation attributes] --> B[Enrich log attributes]
    B --> C[Remove explicitly disallowed attributes]
    C --> D[Apply count limit with priority keys]
    D --> E[Export bounded attributes]
```

Non-priority attributes can still survive, so remove disallowed fields explicitly before limiting. For fixed or runtime key selection, see the [OTTL allowlist guide](https://oneuptime.com/blog/post/2026-12-01-build-ottl-attribute-allowlist-runtime-slice/view).

This limit counts top-level entries in the selected map. A retained map or array keeps its nested contents, and a retained string can still be large. Log bodies, resource attributes, and scope attributes remain separate. Choose additional controls if you need byte limits or nested-value restrictions.

## Run a Correlation Regression Test

Create a fresh scratch directory and save this as `collector.yaml`. Four attributes keeps the fixture small; choose your production budget from your data contract.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25118

processors:
  transform/correlation:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - limit(log.attributes, 4, ["app.request_id", "app.job_id"])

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
      processors: [transform/correlation]
      exporters: [file]
```

Validate and start it with the 0.166.0 Contrib binary:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

An invalid constant limit or oversized priority list fails configuration validation. `error_mode` governs execution errors, so setting it to `ignore` would not make those configurations valid. The fixture uses `propagate` to expose unexpected runtime errors; the [transform documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config) explains the available policies.

After the ready message, run this `send.py` from another terminal in the same directory. The seven records cover below-limit, exact-limit, overflowing, missing-priority, empty-map, and empty-priority-value cases. Native IDs identify each record even when its attribute map is empty.

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

priority = {
    "app.request_id": {"stringValue": "request-demo"},
    "app.job_id": {"intValue": "9007199254740993"},
}
extra = {
    "cache.hit": {"boolValue": False},
    "details": {"kvlistValue": {"values": [
        {"key": "attempt", "value": {"intValue": "0"}},
        {"key": "labels", "value": {"arrayValue": {"values": [
            {"stringValue": "blue"}, {"stringValue": "green"}]}}}]}},
    "http.request.method": {"stringValue": "POST"},
    "duration_ms": {"doubleValue": 2.5},
    "region": {"stringValue": "west"},
    "retry": {"intValue": "0"},
}
cases = {
    "below": dict(priority, **dict(list(extra.items())[:1])),
    "at_limit": dict(priority, **dict(list(extra.items())[:2])),
    "above": dict(extra, **priority),
    "missing_job": dict(extra, **{"app.request_id": priority["app.request_id"]}),
    "missing_both": extra,
    "empty": {},
    "empty_priority": dict(extra, **{"app.request_id": {}, "app.job_id": {"intValue": "0"}}),
}
records = [{
    "body": {"stringValue": name},
    "attributes": [{"key": key, "value": value} for key, value in attrs.items()],
    "traceId": "11111111111111111111111111111111",
    "spanId": format(number, "016x"),
    "timeUnixNano": str(1796126400000000000 + number),
} for number, (name, attrs) in enumerate(cases.items(), 1)]
resource = {"attributes": [{"key": "service.name", "value": {"stringValue": "checkout"}}]}
scope = {"name": "correlation-fixture", "version": "1.0"}
payload = {"resourceLogs": [{"resource": resource,
            "scopeLogs": [{"scope": scope, "logRecords": records}]}]}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:25118/v1/logs", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent seven records covering count boundaries and missing correlation attributes")
```

```bash
python3 send.py
```

Stop the disposable Collector gracefully with Ctrl-C and wait for exit so the file exporter flushes. Save this as `verify.py`:

```python
import copy
import json
from pathlib import Path

def index(records):
    rows = {}
    for record in records:
        row = copy.deepcopy(record)
        attrs = row.pop("attributes", [])
        keys = [item["key"] for item in attrs]
        assert len(keys) == len(set(keys)), "Duplicate attribute keys"
        row["attributes"] = {item["key"]: item["value"] for item in attrs}
        identity = row["spanId"]
        assert identity not in rows, "Duplicate record identity"
        rows[identity] = row
    return rows

source = json.loads(Path("inputs.json").read_text())["resourceLogs"][0]
expected = index(source["scopeLogs"][0]["logRecords"])
records = []
for line in Path("out.jsonl").read_text().splitlines():
    for resource in json.loads(line)["resourceLogs"]:
        assert resource["resource"] == source["resource"]
        for scope in resource["scopeLogs"]:
            assert scope["scope"] == source["scopeLogs"][0]["scope"]
            records.extend(scope["logRecords"])
actual = index(records)
assert actual.keys() == expected.keys()
priority = {"app.request_id", "app.job_id"}
for identity, row in actual.items():
    original = expected[identity]
    attrs, before = row.pop("attributes"), original.pop("attributes")
    assert row == original, "Changed body, timestamp, or native ID"
    assert len(attrs) == min(4, len(before))
    assert attrs.keys() <= before.keys(), "Created an attribute"
    assert priority & before.keys() <= attrs.keys(), "Lost a priority key"
    assert all(value == before[key] for key, value in attrs.items()), "Changed a value or its OTLP type"
    if len(before) <= 4:
        assert attrs == before
print("PASS: seven records preserve present priority keys, typed values, native IDs, and the count bound")
```

```bash
python3 verify.py
```

The assertions preserve each retained value's OTLP type, including the large integer job ID and nested map in the exact-limit case. They also check the resource, scope, log body, timestamps, and native trace/span IDs. They require missing priority keys to remain absent and make no assumption about which optional keys survive an overflowing map.

All seven records passed on 0.166.0. Separate controls confirmed equality, zero, missing-priority capacity, and duplicate-priority behavior. Deliberately losing a priority key, changing an integer ID into a string, or changing a native trace ID caused verification to fail. These are local Collector/file-export checks; test the resulting fields in your backend too, since its indexing or field mapping can affect how you query the retained IDs.
