# How to Debug Route Ordering with Copy and Move Actions in the Alpha OpenTelemetry Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Routing, Troubleshooting

Description: Trace which records remain after each routing rule, distinguish copy from move, and reproduce how swapping overlapping rules changes error and default destinations.

---

Two routing conditions are individually correct, yet swapping their order changes the error stream. The missing detail is often the action: `move` removes matching data from later evaluation, while `copy` leaves it available.

This walkthrough uses **otelcol-contrib v0.166.0** and its alpha routing connector. Treat route order as a transformation of the remaining input set. Do not treat it as a promise about destination write order or delivery completion.

## Start with overlapping conditions

Assume four records arrive in two resource groups:

| Record body | Resource `env` | Severity |
| --- | --- | --- |
| `prod-info` | `prod` | 9 |
| `prod-error` | `prod` | 17 |
| `dev-info` | `dev` | 9 |
| `dev-error` | `dev` | 17 |

You want all errors copied to an alert pipeline, production records moved to their normal destination, and the remainder sent to a default pipeline. Both error records must reach alerts, including the production error.

The [routing action definitions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) make the required order explicit: copy errors before moving the production resource group.

## Use a complete local fixture

Save this as `collector.yaml` in a fresh directory:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
connectors:
  routing/order:
    error_mode: propagate
    default_pipelines: [logs/other]
    table:
      - condition: log.severity_number >= SEVERITY_NUMBER_ERROR
        action: copy
        pipelines: [logs/alerts]
      - condition: resource.attributes["env"] == "prod"
        action: move
        pipelines: [logs/prod]
exporters:
  file/alerts:
    path: alerts.jsonl
  file/prod:
    path: prod.jsonl
  file/other:
    path: other.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing/order]
    logs/alerts:
      receivers: [routing/order]
      exporters: [file/alerts]
    logs/prod:
      receivers: [routing/order]
      exporters: [file/prod]
    logs/other:
      receivers: [routing/order]
      exporters: [file/other]
```

Generate the two-resource OTLP payload:

```bash
python3 - <<'PY' > logs.json
import json
groups = []
for env in ("prod", "dev"):
    records = [
        {"body": {"stringValue": env + "-info"}, "severityNumber": 9},
        {"body": {"stringValue": env + "-error"}, "severityNumber": 17},
    ]
    groups.append({
        "resource": {"attributes": [{"key": "env", "value": {"stringValue": env}}]},
        "scopeLogs": [{"logRecords": records}],
    })
print(json.dumps({"resourceLogs": groups}))
PY
```

Validate and start the test Collector, then submit `logs.json` from another terminal:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

```bash
curl --fail-with-body --silent --show-error \
  -H 'Content-Type: application/json' --data-binary @logs.json \
  http://127.0.0.1:14318/v1/logs
```

Stop the test process gracefully before comparing files. The [file exporter format](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md) contains OTLP envelopes, so inspect record bodies rather than counting physical lines:

```bash
for file in alerts.jsonl prod.jsonl other.jsonl; do
  printf '%s: ' "$file"
  jq -cs '[.[].resourceLogs[].scopeLogs[].logRecords[].body.stringValue] | sort' "$file"
done
```

## Trace the remaining set after every rule

For the published configuration, the error copy sends `prod-error` and `dev-error` to alerts. All four records remain. The production move then removes both production records. Default routing receives the two development records, including the error already copied to alerts.

Repeat the fixture in fresh directories with these controlled changes:

| Rule order and actions | Alerts | Production | Default |
| --- | --- | --- | --- |
| Copy errors, then move production | Both errors | Both production records | Both development records |
| Move production, then copy errors | Only `dev-error` | Both production records | Both development records |
| Copy production, then copy errors | Both errors | Both production records | All four records |

The second case explains the missing production error: it is no longer available when the error rule executes. The third case demonstrates that matching a copy rule does not remove a record from default routing.

The [v0.166.0 log routing implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/logs.go) evaluates the table sequentially, groups selected data, and sends the remaining input to the default consumer. Resource predicates select resource groups; log predicates select individual records. Keep that granularity visible when mixing contexts.

## Debug classification separately from delivery

If membership changes when you reorder these rules, inspect actions and remaining data first. If membership is correct in local files but absent at a real destination, investigate that pipeline's processors, queue, exporter, and backend.

Do not infer classification order from timestamps in destination logs. Delivery happens after routing has assembled groups, and the implementation does not give you a stable cross-destination completion order. A passing configuration check establishes syntax and wiring; the four-record membership test establishes the policy you intended.
