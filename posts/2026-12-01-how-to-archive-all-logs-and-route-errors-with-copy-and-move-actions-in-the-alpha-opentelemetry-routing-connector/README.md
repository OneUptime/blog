# How to Archive All Logs and Route Errors with Copy and Move Actions in the Alpha OpenTelemetry Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Collector, Routing

Description: Copy error records into a dedicated pipeline and move every record to an archive using version-pinned routing actions, with a local OTLP fixture that verifies both destinations.

---

You want a complete log archive and a smaller error stream for investigation. A routing table that moves errors first and then archives the remainder loses errors from the archive. The fix is to copy errors before a final route moves everything to the archive.

This example targets **otelcol-contrib v0.166.0**, where the routing connector is alpha and supports explicit `copy` and `move` actions. Pin and test the release you deploy; older routing examples may describe a different configuration model. See the [pinned connector documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md).

## Make the desired membership explicit

For four incoming records, the destination sets should be:

| Record | Archive | Errors |
| --- | --- | --- |
| Info | Yes | No |
| Warn | Yes | No |
| Error | Yes | Yes |
| Fatal | Yes | Yes |

The error copy remains available to subsequent routes. The final move consumes every remaining record, including those already copied. Route classification order does not promise which exporter finishes writing first.

## Run a local configuration

Save this as `collector.yaml` in an empty scratch directory. The file exporters make the result inspectable; replace them with your real destinations only after checking membership.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
connectors:
  routing/archive:
    error_mode: propagate
    table:
      - condition: log.severity_number >= SEVERITY_NUMBER_ERROR
        action: copy
        pipelines: [logs/errors]
      - context: log
        condition: 'true'
        action: move
        pipelines: [logs/archive]
exporters:
  file/archive:
    path: archive.jsonl
  file/errors:
    path: errors.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing/archive]
    logs/errors:
      receivers: [routing/archive]
      exporters: [file/errors]
    logs/archive:
      receivers: [routing/archive]
      exporters: [file/archive]
```

The connector is an exporter from `logs/in` and a receiver for both destination pipelines. Every named pipeline must exist. `context: log` is explicit on the constant condition because `true` contains no path from which to infer a context.

The severity predicate includes Error and Fatal ranges from the [OpenTelemetry logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/#severity-fields). Records with unspecified severity do not meet that predicate, but the catch-all still archives them. Normalize severity before routing if your source only fills text fields.

Validate the configuration, then run it in the foreground:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

This disables the metrics listener only for the local fixture. Keep appropriate Collector telemetry in a deployed service. `error_mode: propagate` makes evaluation failures fail the test; choose production error handling deliberately.

## Send known records

In another terminal, save this as `logs.json`:

```json
{
  "resourceLogs": [{
    "scopeLogs": [{
      "logRecords": [
        {"body": {"stringValue": "info"}, "severityNumber": 9},
        {"body": {"stringValue": "warn"}, "severityNumber": 13},
        {"body": {"stringValue": "error"}, "severityNumber": 17},
        {"body": {"stringValue": "fatal"}, "severityNumber": 21}
      ]
    }]
  }]
}
```

Submit it using [OTLP/HTTP JSON](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding):

```bash
curl --fail-with-body --silent --show-error \
  -H 'Content-Type: application/json' \
  --data-binary @logs.json http://127.0.0.1:14318/v1/logs
```

After the request completes, stop this test Collector gracefully and inspect the files. The [file exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md) writes OTLP envelopes, so one file line is not necessarily one log record:

```bash
jq -s '[.[].resourceLogs[].scopeLogs[].logRecords[].body.stringValue] | sort' archive.jsonl
jq -s '[.[].resourceLogs[].scopeLogs[].logRecords[].body.stringValue] | sort' errors.jsonl
```

Expect `error`, `fatal`, `info`, and `warn` in the archive, and only `error` and `fatal` in the error file. Repeat in a fresh directory to avoid mixing runs.

## Avoid two common changes that break the contract

Changing the first action to `move` removes errors before the archive route sees them. Moving the catch-all above the error-copy route consumes everything before the error test runs. Both configurations can parse successfully while producing the wrong destination sets.

A copied record also remains eligible for default routing if no later move consumes it. Do not interpret defaults as “records that never matched any rule.” The [log routing implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/logs.go) sends the remaining data to the default consumer after evaluating the table.

The final catch-all move makes that remainder empty in this fixture. In production, verify record IDs at both actual destinations and account for queues, retries, and sink failures separately from this routing decision.
