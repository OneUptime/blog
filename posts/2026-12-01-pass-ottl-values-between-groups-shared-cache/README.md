# Pass Parsed OTTL Values Between Groups Without Mixing Records

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Log Processing, Troubleshooting

Description: Understand OTTL shared_cache scope, avoid mixing parsed values across logs, and test safe handoffs between statement groups with multiple records.

`shared_cache: true` lets OTTL statement groups reuse state, but it does not give each log record its own cache across those groups. In **OpenTelemetry Collector Contrib 0.166.0**, records sharing a context also share that context's cache during one processing invocation.

For ordinary parsing, keep the parse and its consumers in one group. If separate groups are necessary, a reserved temporary record attribute can preserve the association with its original record. This guide tests both approaches and shows why an unkeyed shared cache gives misleading results with a one-record fixture.

## Understand What Is Shared

The [feature's original pull request](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50563) describes state shared across multiple passes over a set of data. It is an opt-in advanced-group option. The configuration key is `shared_cache`; statements still access `log.cache["parsed"]`. There is no `shared_cache["parsed"]` OTTL path.

The pinned [cache implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/cache.go) allocates one map per enabled context ID for a processing invocation. The [log processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/logs/processor.go) runs each group over the incoming data before starting the next group.

| Boundary | Shared-cache behavior in this release |
|---|---|
| Two opted-in groups with `context: log` | Reuse the same map during the invocation |
| Different records, resources, or scopes in that invocation | Do not get separate log-context maps |
| `context: resource` versus `context: log` | Separate maps keyed by context type |
| A group without `shared_cache: true` | Uses its ordinary local context cache |
| Another processing invocation or processor instance | Gets independent state |

Suppose group one repeatedly sets `log.cache["parsed"]` from the current body, while group two reads that key. The execution order is effectively:

```mermaid
sequenceDiagram
    participant G1 as Group 1
    participant Cache as Shared log cache
    participant G2 as Group 2
    G1->>Cache: Record A writes alpha
    G1->>Cache: Record B writes beta
    Note over G1,G2: Group 1 finishes its pass
    G2->>Cache: Record A reads beta
    G2->>Cache: Record B reads beta
```

The [record traversal](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/logs.go) explains why this also crosses resource and scope boundaries. Clearing the shared key for each record does not create a record-specific handoff; it merely changes what remains when the second pass starts.

In the local control, six records included three different JSON objects, plain text, and malformed JSON. All six acquired the final parsed amount, `3.75`. Missing `order.id` attributes acquired the final parsed ID, while an existing destination ID was preserved by its condition. A second invocation containing only nonmatches had no stale fields.

An invocation is not necessarily one network request: batching elsewhere can change which records arrive together. The cache is not a durable store for queue replay, restarts, replicas, or correlation across requests.

## Prefer One Group for Record-Local Parsing

When parsing and extraction need the same context, this is the simpler pattern:

```yaml
processors:
  transform/parse:
    error_mode: ignore
    log_statements:
    - context: log
      shared_cache: false
      statements:
      - set(log.cache["parsed"], ParseJSON(log.body)) where IsString(log.body) and IsMatch(log.body, "^\\{")
      - set(log.attributes["order.id"], log.cache["parsed"]["order_id"]) where IsMap(log.cache["parsed"]) and IsString(log.cache["parsed"]["order_id"]) and log.attributes["order.id"] == nil
      - set(log.attributes["amount"], log.cache["parsed"]["amount"]) where IsMap(log.cache["parsed"]) and IsDouble(log.cache["parsed"]["amount"]) and log.attributes["amount"] == nil
```

With sharing disabled, the [log context](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/log.go) uses its own cache and clears it when that context closes. Statements in this group finish for one record before the next record gets its own context. `shared_cache: false` is explicit here; omitting it has the same default behavior.

The conditions fill only destination values that evaluate to `nil`; existing non-null values remain unchanged. The original body is untouched. `ParseJSON` [returns JSON numbers as float64](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#parsejson); this is not a lossless large-integer parsing recipe.

## Carry State on the Record When Groups Must Stay Separate

**Prerequisite:** reserve the log attribute `pipeline.tmp.parsed` exclusively for this processor. Incoming records must not contain it. If that contract cannot be enforced, use the one-group approach above. The cleanup below assumes this reservation and would otherwise delete a producer's existing attribute.

Create a fresh scratch directory and save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24718

processors:
  transform/parse:
    error_mode: ignore
    log_statements:
      - context: log
        shared_cache: false
        statements:
          - set(log.attributes["pipeline.tmp.parsed"], ParseJSON(log.body)) where IsString(log.body) and IsMatch(log.body, "^\\{")
      - context: log
        shared_cache: false
        statements:
          - set(log.attributes["order.id"], log.attributes["pipeline.tmp.parsed"]["order_id"]) where IsMap(log.attributes["pipeline.tmp.parsed"]) and IsString(log.attributes["pipeline.tmp.parsed"]["order_id"]) and log.attributes["order.id"] == nil
          - set(log.attributes["amount"], log.attributes["pipeline.tmp.parsed"]["amount"]) where IsMap(log.attributes["pipeline.tmp.parsed"]) and IsDouble(log.attributes["pipeline.tmp.parsed"]["amount"]) and log.attributes["amount"] == nil
          - delete_key(log.attributes, "pipeline.tmp.parsed")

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
      processors: [transform/parse]
      exporters: [file]
```

The first group attaches a native parsed map to its own record. The second reads that record's map and deletes it after extraction. No shared cache is needed. Keep the cleanup inside this processor before any exporter sees the record.

```mermaid
flowchart LR
    A[Record A body] --> PA[Group 1 stages alpha on A]
    B[Record B body] --> PB[Group 1 stages beta on B]
    PA --> EA[Group 2 reads A and removes staging]
    PB --> EB[Group 2 reads B and removes staging]
    EA --> OA[Export A with alpha]
    EB --> OB[Export B with beta]
```

The staging attribute is real telemetry until removed; debug or diagnostic context logging can expose it. This example retains the original body, so it is not a redaction pipeline.

`error_mode: ignore` logs a parse error and continues. A malformed JSON object gets no staged map, and the later guarded setters add nothing. Non-string bodies and strings not beginning with `{` skip parsing. These are deliberate input rules, not a general JSON-format detector. See the [transform error policy](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config).

## Test Multiple Records Before Trusting the Handoff

Validate and start the exact Collector version in the scratch directory:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Save this as `send.py`. It sends six records across two resources and three scope containers, then two nonmatching records in a separate request. The preflight assertion checks the reserved-key prerequisite for this fixture; the Collector configuration does not itself enforce that input contract.

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

def record(case, body, index, trusted=False):
    attrs = [{"key": "case", "value": {"stringValue": case}}]
    if trusted:
        attrs.append({"key": "order.id", "value": {"stringValue": "inventory-beta"}})
    return {
        "body": {"stringValue": body} if isinstance(body, str) else {"intValue": str(body)},
        "attributes": attrs,
        "timeUnixNano": str(1796126400000000000 + index),
        "traceId": "11111111111111111111111111111111",
        "spanId": format(index, "016x"),
    }

def resource(service, scopes):
    return {
        "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": service}}]},
        "scopeLogs": [{"scope": {"name": name}, "logRecords": records}
                      for name, records in scopes],
    }

payloads = [
    {"resourceLogs": [
        resource("checkout-a", [
            ("parser-a", [record("a", '{"order_id":"alpha","amount":1.25}', 1),
                          record("n1", "health-check", 2)]),
            ("parser-b", [record("b", '{"order_id":"beta","amount":2.5}', 3, trusted=True),
                          record("bad", "{broken", 4)]),
        ]),
        resource("checkout-b", [
            ("parser-a", [record("c", '{"order_id":"gamma","amount":3.75}', 5),
                          record("n2", "heartbeat", 6)]),
        ]),
    ]},
    {"resourceLogs": [resource("checkout-a", [
        ("parser-a", [record("n3", 42, 7), record("n4", "health-check", 8)]),
    ])]},
]

def check_reserved(payload):
    for res in payload["resourceLogs"]:
        for scope in res["scopeLogs"]:
            for rec in scope["logRecords"]:
                assert all(a["key"] != "pipeline.tmp.parsed" for a in rec["attributes"])

if __name__ == "__main__":
    for payload in payloads:
        check_reserved(payload)
    Path("inputs.json").write_text(json.dumps(payloads))
    opener = build_opener(ProxyHandler({}))
    for payload in payloads:
        req = Request("http://127.0.0.1:24718/v1/logs", json.dumps(payload).encode(),
                      {"Content-Type": "application/json"})
        with opener.open(req, timeout=10) as response:
            print(response.status, response.read().decode())
```

```bash
python3 send.py
```

After both responses, stop this disposable Collector gracefully with Ctrl-C and wait for it to exit so the file exporter flushes. Save the following as `verify.py`, then run it in the same directory:

```python
import copy
import json
from pathlib import Path

def index(payloads):
    found = {}
    for payload in payloads:
        for res in payload["resourceLogs"]:
            for scope in res["scopeLogs"]:
                for rec in scope["logRecords"]:
                    row = copy.deepcopy(rec)
                    keys = [a["key"] for a in row["attributes"]]
                    assert len(keys) == len(set(keys)), ("duplicate attribute", keys)
                    row["attributes"] = {a["key"]: a["value"] for a in row["attributes"]}
                    case = row["attributes"]["case"]["stringValue"]
                    assert case not in found, ("duplicate", case)
                    found[case] = {"resource": res["resource"], "scope": scope["scope"], "record": row}
    return found

expected = index(json.loads(Path("inputs.json").read_text()))
for case, order, amount in [("a", "alpha", 1.25), ("b", "beta", 2.5), ("c", "gamma", 3.75)]:
    attrs = expected[case]["record"]["attributes"]
    attrs.setdefault("order.id", {"stringValue": order})
    attrs.setdefault("amount", {"doubleValue": amount})
actual = index([json.loads(line) for line in Path("out.jsonl").read_text().splitlines()])
assert actual == expected, (actual, expected)
assert len(actual) == 8
print("PASS: eight records retain their identities and get only their own parsed values")
```

```bash
python3 verify.py
```

The expected comparison preserves resource/scope identity, bodies, timestamps, trace/span IDs, existing attributes, and the exact OTLP attribute value kinds. It also rejects extra staging attributes, missing records, and duplicates. Checking HTTP 200 or counting records alone would miss values copied onto the wrong log.

Both the one-group and temporary-attribute variants passed this fixture on 0.166.0. Each logged the one expected malformed-JSON error. A deliberate wrong-record value and a changed OTLP value kind failed the verifier. The test used only local OTLP and file export; it does not establish backend behavior.

## Use Shared State When the Algorithm Requires It

`shared_cache` is useful when a first pass intentionally builds invocation-wide state for a later pass. Enable it on both participating groups and use the same context. A keyed lookup must define key uniqueness and collision handling across the entire invocation, including all resources and scopes. A trace ID or span ID alone is not a unique log-record identifier.

That is a different data contract from passing each record's own parsed map to its next operation. For that everyday case, keep the work together or carry the intermediate value on the record with an explicit namespace reservation and cleanup.
