# Migrate Log-Body Routing from Legacy OTel Processor to Alpha Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, OTTL, Routing, Logging, Migration

Description: Migrate legacy OpenTelemetry routingprocessor log-body pipelines to the alpha routing connector in otelcol-contrib v0.166.0, choosing between direct OTTL predicates and transform extraction.

Upgrade an older OpenTelemetry Collector gateway to **otelcol-contrib v0.166.0** and any pipeline still referencing `processors.routing` fails immediately on startup:

```text
Error: failed to get config: cannot unmarshal the configuration: decoding failed due to the following error(s):

'processors' unknown type: "routing" for id: "routing"
```

The legacy `routingprocessor` was deprecated in **v0.116.0** (December 2024) and removed in **v0.133.0**. Its replacement, the [routing connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) (still **alpha** in **v0.166.0**), does much more than move configuration from `processors` to `connectors`. For teams routing on values inside log bodies, it also eliminates the multi-processor workaround that older deployments needed just to inspect per-record fields.

This guide walks through why legacy log-body routing configurations broke, how `routingconnector` inspects `log.body` directly in **v0.166.0**, where inline body parsing fails in subtle ways, and when to place the [transform processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md) in front of the router.

## Why legacy log-body routing needed a four-processor chain

A classic symptom appears in [opentelemetry-collector-contrib#20298](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/20298), where a gateway receives JSON log lines such as `{"message": "prod: some log data"}` and `{"message": "nonprod: some other log data"}` and tries to route `prod` logs to one destination and everything else to a default sink.

The original attempt combined `attributesprocessor` with `routingprocessor` and silently sent every record to `default_exporters`. Three architectural constraints caused that failure:

1. **The attributes processor cannot read or mutate `log.body`.** It only operates on existing attributes (and its [v0.166.0 README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/attributesprocessor/README.md) now marks it as superseded by `transformprocessor`).
2. **The legacy `routingprocessor` could not evaluate individual log records.** Even with its OTTL tech preview, [routingprocessor v0.132.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.132.0/processor/routingprocessor/README.md) only read incoming request context (`attribute_source: context`) or `resource.attributes` (`attribute_source: resource`).
3. **Working around that limitation required four chained processors.** The maintainer workaround in `#20298` parsed the body with `logstransform`, split mixed batches into homogeneous resource groups with `groupbyattrs`, copied the extracted log attribute into a resource attribute with a second `logstransform`, and finally called `routing` with `attribute_source: resource`.

On **otelcol-contrib v0.166.0**, two parts of that workaround are gone or absent: `routingprocessor` was removed in `v0.133.0`, and `logstransformprocessor` remains at `development` stability and is not shipped in the `otelcol-contrib` distribution.

```mermaid
flowchart LR
    subgraph Legacy["Legacy v0.115 and earlier workaround"]
        L1["OTLP or Filelog Receiver"] --> L2["logstransform (regex_parser)"]
        L2 --> L3["groupbyattrs (split by env)"]
        L3 --> L4["logstransform (copy to resource)"]
        L4 --> L5["routingprocessor (resource only)"]
        L5 --> L6["Exporters (no post-route processors)"]
    end

    subgraph Modern["otelcol-contrib v0.166.0"]
        M1["OTLP Receiver"] --> M2["transform processor (optional)"]
        M2 --> M3["routing connector (log context)"]
        M3 --> M4["logs/prod pipeline"]
        M3 --> M5["logs/nonprod pipeline"]
        M3 --> M6["logs/default pipeline"]
    end
```

## What changed between routingprocessor and routingconnector

In **v0.166.0**, `routingconnector` is wired as an exporter of your ingress pipeline and a receiver of each downstream pipeline. Because it evaluates routes per-record in the [OTTL log context](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md) (added in `v0.113.0`), it splits individual `LogRecord` items out of a shared `ResourceLogs` batch inside [connector/routingconnector/logs.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/logs.go) without needing `groupbyattrs` or polluting `resource.attributes`.

| Legacy `routingprocessor` (`<= v0.132.0`) | Alpha `routingconnector` (`v0.166.0`) | Migration impact |
| --- | --- | --- |
| Configured under `processors:` | Configured under `connectors:` | Used as an exporter in `logs/in` and a receiver in downstream pipelines |
| `default_exporters` and `table[].exporters` | `default_pipelines` and `table[].pipelines` | Downstream pipelines can each run their own `batch`, `transform`, or exporter queues |
| `attribute_source: resource` + `from_attribute` | `condition:` with `log.*` or `resource.*` OTTL paths | Context is inferred automatically from path prefixes (`v0.156.0+`) |
| Resource or request context only | Supports `log`, `resource`, `span`, `metric`, `datapoint`, `otelcol` | Per-record log-body and log-attribute routing works without `groupbyattrs` |
| `route`, `IsMatch`, `delete_key`, `delete_matching_keys` only | All Standard OTTL Converters (`v0.122.0+`) + `route`, `delete_key`, `delete_matching_keys` | Enables `IsString`, `IsMap`, `IsMatch`, `ParseJSON`, `ExtractPatterns` inside conditions |
| Default `error_mode: propagate` | Default `error_mode: ignore` (`v0.157.0` beta, stabilized `v0.165.0`) | Runtime OTTL failures fall through as non-matches instead of failing the request |
| `drop_resource_routing_attribute: true` | `statement: delete_key(log.attributes, "key") where ...` | Strips temporary routing keys inline on matched records |
| Multi-match by default | Default `action: move`; optional `action: copy` (`v0.145.0+`) | First matching `move` consumes the record; use `copy` for fan-out |

One important version detail: OTTL conditions in `routingconnector` are validated at startup since **v0.163.0**, so invalid function names or malformed predicates fail `otelcol-contrib validate` before deployment.

## Direct log-body conditions in routingconnector and their traps

Because `routingconnector` includes all [standard OTTL converter functions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#converters) in [connector/routingconnector/functions.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/functions.go), you can inspect `log.body` directly without adding a `transform` processor. Three patterns cover direct body inspection, and testing them against mixed payloads reveals exact limits.

### 1. Regex matching with IsMatch

For simple string-body matching, `IsMatch(log.body, pattern)` is resilient across mixed body types. Per the [IsMatch specification](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#ismatch), `IsMatch` converts non-string values (JSON-encoding maps and slices) and returns `false` for `nil` without raising an error:

```yaml
connectors:
  routing:
    error_mode: propagate
    default_pipelines: [logs/default]
    table:
      - condition: IsMatch(log.body, "\"message\"\\s*:\\s*\"prod:")
        pipelines: [logs/prod]
      - condition: IsMatch(log.body, "\"message\"\\s*:\\s*\"nonprod:")
        pipelines: [logs/nonprod]
```

In local testing on `otelcol-contrib v0.166.0` with `error_mode: propagate`, this rule processed string, OTLP map, JSON array, plain text, and empty bodies with zero errors. The downside is accuracy: regex does not validate JSON structure. A truncated string such as `{"message": "prod: truncated` still matched `logs/prod`, while a structured record `{"environment": "prod", "message": "invoice created"}` fell into `logs/default`.

### 2. Indexing native OTLP map bodies

If your upstream receiver or SDK already emits OTLP map bodies (`kvlistValue`), you can read fields directly, provided you guard the body type first:

```yaml
- condition: IsMap(log.body) and log.body["environment"] == "prod"
  pipelines: [logs/prod]
```

Omitting `IsMap(log.body)` on mixed log streams fails at runtime. Testing an unguarded `log.body["environment"] == "prod"` with `error_mode: propagate` against string and empty bodies returned HTTP 503 with:

```text
{"code":14,"message":"log bodies of type Str cannot be indexed\nlog bodies of type Empty cannot be indexed"}
```

### 3. Inline ParseJSON indexing triggers missing-key errors

It is tempting to parse JSON strings directly inside a routing condition:

```yaml
- condition: >-
    (IsMap(log.body) and log.body["environment"] == "prod") or
    (IsString(log.body) and IsMatch(log.body, "^[[:space:]]*\\{") and ParseJSON(log.body)["environment"] == "prod")
  pipelines: [logs/prod]
```

Testing this expression on `otelcol-contrib v0.166.0` exposes a subtle OTTL behavior that catches teams during migration. Indexing a **Path** such as `log.attributes["environment"]` returns `nil` when the key is absent. Indexing a **Converter return value** such as `ParseJSON(log.body)["environment"]` calls `getIndexedValue` in [pkg/ottl/expression.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/expression.go#L98-L114), which returns an error whenever the key is missing from the parsed map.

Sending our 8-record mixed fixture (containing valid JSON objects without an `"environment"` key plus one truncated JSON string) with `error_mode: propagate` rejected the entire batch with HTTP 503:

```text
{"code":14,"message":"key not found in map\nkey not found in map\nunexpected end of JSON input"}
```

Switching `routingconnector` to its default `error_mode: ignore` allowed the batch through (routing the two matching `"environment": "prod"` records to `logs/prod` and the other six to `logs/default`), but with three operational drawbacks:

- **Silent failure swallowing:** Unlike `transformprocessor`, `connector/routingconnector/logs.go` treats errored evaluations as `false` without logging a warning when `error_mode: ignore` is set. See [Distinguish OTTL Errors from Unmatched Records in Alpha OTel Routing](https://oneuptime.com/blog/post/2026-12-01-how-to-separate-ottl-evaluation-errors-from-unmatched-records-in-the-alpha-opentelemetry-routing-connector/view) for a deeper breakdown of how routing errors hide inside fallback destinations.
- **Repeated parsing overhead:** Adding five routes (`prod`, `staging`, `dev`, `qa`, `audit`) re-runs `ParseJSON(log.body)` on every unmatched record for every route row.
- **No attribute extraction:** `routingconnector` deliberately omits mutation editors such as `set` and `merge_maps`. Attempting `statement: set(log.attributes["routing.env"], "prod") where ...` fails startup validation with:

```text
Error: connectors::routing: table[0]: unable to infer a valid context (["resource" "span" "metric" "datapoint" "log" "otelcol"]) from statements ["set(log.attributes[\"routing.env\"], \"prod\") where IsMatch(log.body, \"prod:\")"] and conditions []: inferred context "log" does not support the function "set"
```

## Decide between direct routing and transform plus routing

Use this decision flow when migrating an existing log-body routing rule:

```mermaid
flowchart TD
    A["Incoming log records"] --> B{"Already an OTLP map body or simple regex on string?"}
    B -- "Yes: 1-2 simple rules, no extracted attributes" --> C["Direct routingconnector (IsMatch or IsMap + field)"]
    B -- "No: JSON string, nested regex, missing keys, or 3+ routes" --> D["Add transformprocessor before routing"]
    D --> E["Parse once into log.cache and extract routing key"]
    E --> F["Route on log.attributes in routingconnector"]
    F --> G{"Keep extracted attribute for downstream backends?"}
    G -- "Yes" --> H["Use condition in routing table"]
    G -- "No" --> I["Use delete_key on move routes or downstream transform"]
```

| Requirement | Direct `routingconnector` | `transformprocessor` + `routingconnector` |
| --- | --- | --- |
| Simple regex on raw text body (`IsMatch`) | Good fit, zero extra processors | Unnecessary overhead |
| Native OTLP map body (`IsMap(log.body) and log.body["k"] == "v"`) | Good fit for 1-2 keys | Better if normalizing multiple schemas |
| JSON string bodies with optional/missing keys | Triggers `key not found in map` on converter indexing | Safe: `log.cache["parsed"]["key"]` is a Path returning `nil` |
| Nested extraction (like `#20298` JSON `message` prefix regex) | Brittle raw-text regex | Clean: `ParseJSON` then `ExtractPatterns` via `log.cache` |
| Multi-route fan-out (3+ values) | Re-parses JSON string per route | Parses JSON once per record |
| Persist extracted fields for downstream indexing | Not possible (`set` unsupported) | Supported natively |
| Surface malformed JSON warnings | Silent under `error_mode: ignore` | Logs structured `warn` with component and statement |

## Recommended migration: transformprocessor plus routingconnector

To migrate the Issue `#20298` workflow cleanly onto **otelcol-contrib v0.166.0**, separate parsing from routing:

1. Use `transformprocessor` (`error_mode: ignore`) in `logs/in` to stage either a native OTLP map body or a parsed JSON object string in `log.cache["parsed"]`, then extract a single normalized `log.attributes["routing.env"]` key from either `environment` or a `prod:` / `nonprod:` prefix inside `message`.
2. Route on `log.attributes["routing.env"]` in `routingconnector` with strict `error_mode: propagate` (because path lookups on `log.attributes` never throw missing-key errors).

```mermaid
sequenceDiagram
    participant Client as OTLP Client
    participant Trans as transform/extract_route_key (ignore)
    participant Route as routing connector (log context)
    participant Prod as logs/prod
    participant NonProd as logs/nonprod
    participant Def as logs/default

    Client->>Trans: Single ResourceLogs batch (8 mixed records)
    Note over Trans: Parse JSON once into log.cache and set routing.env
    Trans->>Route: 8 records (3 prod, 1 nonprod, 4 unmatched)
    Note over Route: MoveRecordsWithContextIf splits per record
    Route->>Prod: 3 matching prod records
    Route->>NonProd: 1 matching nonprod record
    Route->>Def: 4 remaining records (array, malformed, plain, empty)
```

Save this complete local configuration as `collector.yaml` in a clean directory:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318

processors:
  transform/extract_route_key:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - set(log.cache["parsed"], log.body) where IsMap(log.body)
          - set(log.cache["parsed"], ParseJSON(log.body)) where IsString(log.body) and IsMatch(log.body, "^[[:space:]]*\\{")
          - set(log.attributes["routing.env"], log.cache["parsed"]["environment"]) where IsMap(log.cache["parsed"]) and IsString(log.cache["parsed"]["environment"])
          - set(log.cache["extracted"], ExtractPatterns(log.cache["parsed"]["message"], "^(?P<env>prod|nonprod):")) where log.attributes["routing.env"] == nil and IsMap(log.cache["parsed"]) and IsString(log.cache["parsed"]["message"])
          - set(log.attributes["routing.env"], log.cache["extracted"]["env"]) where log.attributes["routing.env"] == nil and IsMap(log.cache["extracted"]) and IsString(log.cache["extracted"]["env"])

connectors:
  routing:
    error_mode: propagate
    default_pipelines: [logs/default]
    table:
      - condition: log.attributes["routing.env"] == "prod"
        pipelines: [logs/prod]
      - condition: log.attributes["routing.env"] == "nonprod"
        pipelines: [logs/nonprod]

exporters:
  file/prod:
    path: ./prod.jsonl
  file/nonprod:
    path: ./nonprod.jsonl
  file/default:
    path: ./default.jsonl

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      processors: [transform/extract_route_key]
      exporters: [routing]
    logs/prod:
      receivers: [routing]
      exporters: [file/prod]
    logs/nonprod:
      receivers: [routing]
      exporters: [file/nonprod]
    logs/default:
      receivers: [routing]
      exporters: [file/default]
```

Notice two deliberate details in `transform/extract_route_key`:

- **Both `ParseJSON` and `ExtractPatterns` are assigned to `log.cache` first.** Reading `log.cache["parsed"]["environment"]` and `log.cache["extracted"]["env"]` uses OTTL Path indexing rather than Converter indexing, so valid JSON objects without `environment` or messages without a `prod:` / `nonprod:` prefix cleanly evaluate to `nil` with zero runtime errors.
- **Qualified `log.attributes["routing.env"]` paths are explicit.** Using `log.attributes` instead of unqualified `attributes` infers the per-record `log` context automatically and prevents confusion if a same-named resource attribute also exists. See [Distinguish Log and Resource Attributes in Alpha OTel Routing Conditions](https://oneuptime.com/blog/post/2026-12-01-how-to-disambiguate-same-named-log-and-resource-attributes-in-the-alpha-opentelemetry-routing-connector/view) for edge cases when both containers hold the same key.

### Replacing drop_resource_routing_attribute

If you do not want the helper attribute `routing.env` exported downstream, replace `condition:` with `statement:` and `delete_key` on `action: move` routes (the default action):

```yaml
connectors:
  routing:
    error_mode: propagate
    default_pipelines: [logs/default]
    table:
      - statement: delete_key(log.attributes, "routing.env") where log.attributes["routing.env"] == "prod"
        pipelines: [logs/prod]
      - statement: delete_key(log.attributes, "routing.env") where log.attributes["routing.env"] == "nonprod"
        pipelines: [logs/nonprod]
```

Do not use `delete_key` inside an `action: copy` route if later routes still depend on `routing.env`: `logs.go` executes the OTTL statement against the record before copying it, which deletes the attribute from the remaining record too. When combining `copy` and `move` routes (for example, archiving all logs while fanning out errors as shown in [Archive All Logs and Route Errors with OTel Routing Copy and Move Actions](https://oneuptime.com/blog/post/2026-12-01-how-to-archive-all-logs-and-route-errors-with-copy-and-move-actions-in-the-alpha-opentelemetry-routing-connector/view)), keep `condition:` in the routing table and delete temporary attributes inside downstream pipelines instead.

## Verify locally with an 8-case mixed-body fixture

Every record below sits inside a **single `ResourceLogs` envelope** (`service.name=checkout-api`), proving that `routingconnector` splits records cleanly without `groupbyattrs`. Save this payload as `fixture.json`:

```json
{
  "resourceLogs": [
    {
      "resource": {
        "attributes": [
          {"key": "service.name", "value": {"stringValue": "checkout-api"}}
        ]
      },
      "scopeLogs": [
        {
          "logRecords": [
            {
              "body": {"stringValue": "{\"message\": \"prod: payment settled\"}"},
              "attributes": [{"key": "case", "value": {"stringValue": "json_msg_prod"}}]
            },
            {
              "body": {"stringValue": "{\"message\": \"nonprod: synthetic test\"}"},
              "attributes": [{"key": "case", "value": {"stringValue": "json_msg_nonprod"}}]
            },
            {
              "body": {"stringValue": "{\"environment\": \"prod\", \"message\": \"invoice created\"}"},
              "attributes": [{"key": "case", "value": {"stringValue": "json_env_prod"}}]
            },
            {
              "body": {
                "kvlistValue": {
                  "values": [
                    {"key": "environment", "value": {"stringValue": "prod"}},
                    {"key": "message", "value": {"stringValue": "structured map event"}}
                  ]
                }
              },
              "attributes": [{"key": "case", "value": {"stringValue": "map_env_prod"}}]
            },
            {
              "body": {"stringValue": "[\"prod\", \"batch\"]"},
              "attributes": [{"key": "case", "value": {"stringValue": "json_array"}}]
            },
            {
              "body": {"stringValue": "{\"message\": \"prod: truncated"},
              "attributes": [{"key": "case", "value": {"stringValue": "malformed_json"}}]
            },
            {
              "body": {"stringValue": "plain healthcheck ok"},
              "attributes": [{"key": "case", "value": {"stringValue": "plain_text"}}]
            },
            {
              "attributes": [{"key": "case", "value": {"stringValue": "empty_body"}}]
            }
          ]
        }
      ]
    }
  ]
}
```

Validate and start **otelcol-contrib v0.166.0**:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

From a second terminal, send the fixture over OTLP/HTTP JSON:

```bash
curl --fail-with-body --silent --show-error \
  -H 'Content-Type: application/json' \
  --data-binary @fixture.json \
  http://127.0.0.1:4318/v1/logs
```

Stop the Collector cleanly (`Ctrl+C`) so `file` exporters flush, then inspect which `case` labels landed in each destination:

```bash
for f in prod.jsonl nonprod.jsonl default.jsonl; do
  echo "=== $f ==="
  jq -s '[.[].resourceLogs[].scopeLogs[].logRecords[].attributes[] | select(.key == "case") | .value.stringValue]' "$f"
done
```

Expected output from the verified **v0.166.0** run:

```text
=== prod.jsonl ===
[
  "json_msg_prod",
  "json_env_prod",
  "map_env_prod"
]
=== nonprod.jsonl ===
[
  "json_msg_nonprod"
]
=== default.jsonl ===
[
  "json_array",
  "malformed_json",
  "plain_text",
  "empty_body"
]
```

And in the Collector stderr log, only the single genuinely malformed JSON record emits a warning from `transform/extract_route_key`:

```text
warn  ottl@v1.5.0/parser.go:526  failed to execute statement  {"otelcol.component.id": "transform/extract_route_key", "otelcol.pipeline.id": "logs/in", "error": "unexpected end of JSON input", "statement": "set(log.cache[\"parsed\"], ParseJSON(log.body)) where IsString(log.body) and IsMatch(log.body, \"^[[:space:]]*\\\\{\")"}
```

Comparing all three approaches on the exact same 8-record fixture makes the trade-off unmistakable:

| Case | Body shape | Direct `IsMatch` only | Direct `ParseJSON` (`ignore`) | `transform` + `routing` |
| --- | --- | --- | --- | --- |
| `json_msg_prod` | `{"message": "prod: ..."}` | `prod` | `default` (`key not found`) | `prod` |
| `json_msg_nonprod` | `{"message": "nonprod: ..."}` | `nonprod` | `default` (`key not found`) | `nonprod` |
| `json_env_prod` | `{"environment": "prod", ...}` | `default` | `prod` | `prod` |
| `map_env_prod` | OTLP `kvlistValue` map | `default` | `prod` | `prod` |
| `json_array` | `["prod", "batch"]` | `default` | `default` | `default` |
| `malformed_json` | `{"message": "prod: truncated` | `prod` (false positive) | `default` (silent error) | `default` (logged warn) |
| `plain_text` | `plain healthcheck ok` | `default` | `default` | `default` |
| `empty_body` | Empty | `default` | `default` | `default` |

## Wiring production destinations such as OneUptime

Once your local fixture matches the expected split, replace the `file` exporters with production sinks, re-enable Collector telemetry, and add `batch` processors on each downstream pipeline. Note that in **otelcol-contrib v0.166.0**, the canonical OTLP/HTTP exporter type is `otlp_http` (`otlphttp` is a deprecated alias).

For example, you can forward `logs/prod` and `logs/nonprod` to separate [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) projects (each authenticated with its own `x-oneuptime-token` ingestion key) while keeping unrouted logs in a local fallback sink:

```yaml
processors:
  # keep transform/extract_route_key from collector.yaml above
  batch: {}

exporters:
  otlp_http/oneuptime_prod:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_PROD_TOKEN}"
  otlp_http/oneuptime_nonprod:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_NONPROD_TOKEN}"
  file/default:
    path: /var/log/otel/unrouted.jsonl

service:
  pipelines:
    logs/in:
      receivers: [otlp]
      processors: [transform/extract_route_key]
      exporters: [routing]
    logs/prod:
      receivers: [routing]
      processors: [batch]
      exporters: [otlp_http/oneuptime_prod]
    logs/nonprod:
      receivers: [routing]
      processors: [batch]
      exporters: [otlp_http/oneuptime_nonprod]
    logs/default:
      receivers: [routing]
      processors: [batch]
      exporters: [file/default]
```

If fine-grained per-record routing splits many records from the same resource across rules that reconverge on a single sink, consider batching and compacting the resulting envelopes downstream as covered in [Compact Resource Groups Split by Alpha OTel Routing Rules](https://oneuptime.com/blog/post/2026-12-01-how-to-compact-resource-groups-split-by-fine-grained-routes-in-the-alpha-opentelemetry-routing-connector/view).

## Migration checklist before cutover

1. **Remove `processors.routing`, `logstransform`, and routing-only `groupbyattrs`.** Replace them with `connectors.routing` (plus `transform` when parsing structured or mixed log bodies).
2. **Switch exporter lists to pipeline lists.** Every entry in `default_pipelines` and `table[].pipelines` must exist under `service.pipelines` with `routing` listed in its `receivers`.
3. **Avoid indexing Converter results directly inside `routingconnector`.** Stage `ParseJSON` and `ExtractPatterns` into `log.cache` inside `transformprocessor` so absent keys return `nil` instead of `key not found in map`.
4. **Choose `error_mode` per stage intentionally.** Keep `error_mode: ignore` on `transformprocessor` so malformed records emit warnings and survive to `logs/default`, and test your routing table with `error_mode: propagate` in CI before rolling out.
5. **Pin and re-verify on upgrades.** Because `routingconnector` is still **alpha** in **v0.166.0**, keep your mixed-body `fixture.json` in version control and rerun `otelcol-contrib validate` plus destination count checks whenever upgrading Collector versions.
