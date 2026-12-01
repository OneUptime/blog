# How to Set an Explicit OTTL Context for Catch-All Conditions in the Alpha OpenTelemetry Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, OTTL, Routing

Description: Make constant catch-all routing conditions explicit about their evaluation context, understand the resource fallback in Collector v0.166.0, and verify the resulting record membership.

---

A catch-all condition such as `true` has no attribute path that tells the routing connector whether you mean a log record, a resource group, or the whole incoming payload. Setting `context` explicitly makes that choice reviewable.

There is an important version detail: **otelcol-contrib v0.166.0 accepts a constant `true` condition without an explicit context**, using its backward-compatible resource fallback when inference fails. Do not describe a historical context-inference error as an inevitable failure on every release. This guide pins that version and shows how to remove the ambiguity from the configuration.

## Choose the unit being evaluated

For log pipelines, these contexts have different scopes:

| Context | Evaluation unit | Useful catch-all intent |
| --- | --- | --- |
| `log` | Individual log record | Finish a table that routes records by severity or record attributes |
| `resource` | Resource group | Route all remaining resource groups together |
| `otelcol` | Collector request context | Make a whole-payload decision based on request metadata or a constant |

For an unconditional `true`, all three can select the same set of records. Their evaluation granularity matters when you later add a predicate or combine the rule with other routes.

The [connector context reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) documents explicit contexts and qualified paths. Conditions such as `log.severity_number >= 17` carry their context in the path; a standalone literal does not.

## Write the catch-all as an OTTL string

This table fragment declares a record-level catch-all:

```yaml
table:
  - context: log
    condition: 'true'
    action: move
    pipelines: [logs/archive]
```

Quote `true` so the YAML value is visibly an OTTL expression string, rather than a YAML boolean. Use `condition` for the predicate; do not also supply `statement` on the same route. The [configuration validation source](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/config.go) requires exactly one of those expression forms.

`move` consumes the matched data for later routing. Place this catch-all last when earlier rules need to inspect the input. If you use `copy`, the same data remains eligible for later rules and default pipelines.

## Test an explicit resource catch-all

The following complete fixture deliberately chooses `resource`. Save it as `collector.yaml` in a fresh directory:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
connectors:
  routing/all:
    error_mode: propagate
    table:
      - context: resource
        condition: 'true'
        action: move
        pipelines: [logs/archive]
exporters:
  file/archive:
    path: archive.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing/all]
    logs/archive:
      receivers: [routing/all]
      exporters: [file/archive]
```

Validate it with the same binary you will run:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

From another terminal, send a minimal payload with two resource groups:

```bash
curl --fail-with-body --silent --show-error \
  -H 'Content-Type: application/json' \
  --data-binary '{"resourceLogs":[{"scopeLogs":[{"logRecords":[{"body":{"stringValue":"a"}},{"body":{"stringValue":"b"}}]}]},{"scopeLogs":[{"logRecords":[{"body":{"stringValue":"c"}}]}]}]}' \
  http://127.0.0.1:14318/v1/logs
```

Stop the test Collector gracefully, then inspect the [file exporter's OTLP envelopes](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md):

```bash
jq -s '[.[].resourceLogs[].scopeLogs[].logRecords[].body.stringValue] | sort' archive.jsonl
```

Expect `a`, `b`, and `c`. Repeat in new directories with `context: log` and `context: otelcol` if you want to confirm that this constant condition preserves the same record set at each granularity. Do not require identical envelope layout as proof of identical record membership.

## Understand the compatibility fallback

In v0.166.0, [parseRoutingStatement](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/router.go) tries context inference first. If that fails and no context was supplied, it retries with resource context for backward compatibility. This also matters for older unqualified expressions such as `attributes["tenant.id"]`.

An explicit context takes precedence over inference. If you set one, make its paths and pipeline signal compatible with that choice. For a log-record attribute, prefer `context: log` with a clear `log.attributes[...]` path rather than expecting the fallback to guess your intention.

When debugging a failed catch-all, separate parser errors, missing destination pipeline wiring, and unexpected record counts. Record the exact Collector release and inspect the actual error. A successful parse only establishes that the expression is accepted; the bounded fixture establishes which records your table sends onward.
