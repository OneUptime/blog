# How to Send One Matching Batch to Multiple Pipelines in the Alpha OpenTelemetry Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Routing, Logging

Description: Send a routing match to multiple destination pipelines with one pipelines list, distinguish fan-out from fallback, and verify a mixed-resource OTLP batch.

---

A tenant's logs need both a searchable destination and an archive. It is tempting to write two identical routing rules, one for each destination. In v0.166.0, repeated equivalent conditions in the same resolved context are deduplicated: the later route is ignored, even if its destination or action differs. Separately, a move rule consumes matching data before later distinct rules can inspect it.

In **otelcol-contrib v0.166.0**, put both destination pipeline IDs in the same rule's `pipelines` list. The alpha routing connector sends the selected data to both. The action determines whether that data remains available to later rules; it does not turn the destination list into a first-choice/fallback list.

## Define what “matching batch” means

A receiver request can contain several resource groups. A resource-context condition selects matching groups, not necessarily the whole request. A log-context condition selects individual records, potentially splitting a resource group.

For this example, one OTLP request contains two Acme records and one Beta record. The policy sends the Acme subset to both search and archive, while Beta goes to a default destination.

The [routing connector reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) documents the pipeline list and action semantics. Keep that distinction visible when comparing request counts with record counts.

## Configure one match with two destinations

Save this as `collector.yaml` in a fresh test directory:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
connectors:
  routing/tenant:
    error_mode: propagate
    default_pipelines: [logs/other]
    table:
      - condition: resource.attributes["tenant.id"] == "acme"
        action: move
        pipelines: [logs/search, logs/archive]
exporters:
  file/search:
    path: search.jsonl
  file/archive:
    path: archive.jsonl
  file/other:
    path: other.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing/tenant]
    logs/search:
      receivers: [routing/tenant]
      exporters: [file/search]
    logs/archive:
      receivers: [routing/tenant]
      exporters: [file/archive]
    logs/other:
      receivers: [routing/tenant]
      exporters: [file/other]
```

Each destination pipeline declares the connector as a receiver. The input pipeline uses it as an exporter, following the [Collector connector model](https://opentelemetry.io/docs/collector/configuration/#connectors). Declaring a pipeline name in the rule does not create that pipeline automatically.

The two destination pipelines can later have different processors, exporters, queue settings, and credentials. For this fixture, file exporters make membership easy to inspect without a backend.

## Send one mixed request

Generate the fixture:

```bash
python3 - <<'PY' > logs.json
import json
groups = []
for tenant, ids in (("acme", ["a-start", "a-end"]), ("beta", ["b-event"])):
    groups.append({
        "resource": {"attributes": [{"key": "tenant.id", "value": {"stringValue": tenant}}]},
        "scopeLogs": [{"logRecords": [
            {"body": {"stringValue": event_id}, "severityNumber": 9}
            for event_id in ids
        ]}],
    })
print(json.dumps({"resourceLogs": groups}))
PY
```

Validate and start the pinned Collector, then send the request from another terminal:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

```bash
curl --fail-with-body --silent --show-error \
  -H 'Content-Type: application/json' --data-binary @logs.json \
  http://127.0.0.1:14318/v1/logs
```

Stop this test Collector gracefully and compare the record bodies:

```bash
for file in search.jsonl archive.jsonl other.jsonl; do
  printf '%s: ' "$file"
  jq -cs '[.[].resourceLogs[].scopeLogs[].logRecords[].body.stringValue] | sort' "$file"
done
```

Both search and archive should contain `a-start` and `a-end`. The default file should contain only `b-event`. There are three input records but five destination-record deliveries, because the Acme records intentionally appear twice across destinations.

This is not five duplicate input events. It is the expected fan-out. Count records inside the [file exporter's OTLP envelopes](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md), not physical output lines.

## Avoid assuming failover or atomic delivery

The destination list represents multiple consumers. It is not “try search, then archive only if search fails,” and the default pipeline is not an exporter-failure fallback. Default routing receives data left after table evaluation.

The [router implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/router.go) constructs a consumer for the configured pipeline list. That wiring does not create a transaction across storage systems. One destination can persist data while another fails or retries, so verify delivery behavior separately when adding real exporters.

Use `copy` on this rule only if the Acme subset must remain eligible for subsequent rules or defaults. Keep `move` when these two destinations are its complete classification. A single rule with an explicit destination list makes that intent easier to review and test than repeating the same predicate across several consuming rules.
