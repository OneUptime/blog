# How to Disambiguate Same-Named Log and Resource Attributes in the Alpha OpenTelemetry Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, OTTL, Routing

Description: Route logs with explicit resource and log attribute paths, test conflicting values, and select a context that supports the intended record granularity.

---

A backend can display a resource attribute named `team` beside a log attribute also named `team`. Those are separate values. A routing condition must identify which one represents the policy you intend to enforce.

For example, a resource might belong to the payments service while one event refers to a fraud review team. Routing by service ownership and routing by event subject answer different questions. This guide tests both in **otelcol-contrib v0.166.0**, whose routing connector is alpha.

## Name the attribute container

Use qualified paths in new conditions:

| Path | Value being read |
|---|---|
| `resource.attributes["team"]` | The resource associated with the record |
| `log.attributes["team"]` | The individual log record |
| `instrumentation_scope.attributes["team"]` | The instrumentation scope, if populated |

The [log context documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md) exposes all three containers. They do not automatically override one another. The [logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/) keeps resource information separate from event attributes.

Older expressions such as `attributes["team"]` depend on their selected context. In a resource context that path refers to resource attributes; in a log context it refers to log attributes. Changing context while leaving an unqualified expression untouched can therefore change the records selected. Explicit paths make that dependency visible during review.

## Choose the smallest required context

A resource condition can classify a resource group. A condition needing both resource and record values should use log context, which can access the parent resource while evaluating individual logs. Resource context cannot inspect an individual child's log attributes; its [supported paths](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlresource/README.md) are narrower.

This complete local configuration selects only fraud events from payments resources:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
connectors:
  routing:
    error_mode: propagate
    default_pipelines: [logs/other]
    table:
      - context: log
        condition: resource.attributes["team"] == "payments" and log.attributes["team"] == "fraud"
        action: move
        pipelines: [logs/review]
exporters:
  file/review:
    path: ./review.jsonl
  file/other:
    path: ./other.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing]
    logs/review:
      receivers: [routing]
      exporters: [file/review]
    logs/other:
      receivers: [routing]
      exporters: [file/other]
```

Internal metrics are disabled for this disposable test. Keep production monitoring enabled. `propagate` makes evaluation failures visible to the direct upstream client during the experiment; it does not turn a false equality test into an error.

The connector supports context inference from qualified paths, but an explicit `context: log` makes the mixed resource-and-log requirement clear here. The [routing documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) explains both forms.

## Test disagreement and absence

Construct a fixture in which the two containers deliberately disagree. A happy-path payload where both always contain the same value cannot reveal the mistake.

Save and run this Python code to create `fixture.json`:

```python
import json
from pathlib import Path

cases = [
    ("both", "payments", "fraud"),
    ("same", "payments", "payments"),
    ("other-resource", "platform", "fraud"),
    ("missing-log", "payments", None),
    ("missing-resource", None, "fraud"),
    ("numeric-log", "payments", 42),
]

def attributes(value):
    if value is None:
        return []
    encoded = {"stringValue": value} if isinstance(value, str) else {"intValue": str(value)}
    return [{"key": "team", "value": encoded}]

payload = {"resourceLogs": [{
    "resource": {"attributes": attributes(resource_team)},
    "scopeLogs": [{"logRecords": [{
        "body": {"stringValue": name},
        "attributes": attributes(log_team),
    }]}],
} for name, resource_team, log_team in cases]}
Path("fixture.json").write_text(json.dumps(payload))
```

Validate and run the Collector, then send the fixture from a separate terminal:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

```bash
curl -sS -H 'Content-Type: application/json' \
  --data-binary @fixture.json http://127.0.0.1:14318/v1/logs
```

After graceful shutdown, `review.jsonl` should contain only the record whose body is `both`. The other five belong in `other.jsonl`. The integer `42` is deliberately not the string `"fraud"`; the fixture preserves its type.

In the pinned runtime, changing the predicate to resource-team equality alone selected four records. Log-team equality alone selected three. The combined predicate selected one. Explicit resource and log contexts with the corresponding legacy unqualified expressions reproduced those individual counts, confirming why an unqualified path is risky to move between contexts.

## Preserve the intended ownership rule

Do not copy every log attribute into the resource merely to make a condition match. Resource metadata can be shared by several records, and an event-level field may vary across those records. Choose a deliberate normalization policy if producers emit inconsistent schemas.

Also inspect attributes at the routing stage: an earlier processor may add, rename, or remove them. A backend's flattened display cannot prove their original container or type. Keep the conflicting-value fixture alongside configuration changes, and verify destination identities as well as counts when upgrading the Collector.
