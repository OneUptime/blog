# How to Verify Destination Counts Before Changing Alpha OpenTelemetry Routing Connector Rules

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, OTTL, Routing

Description: Build a repeatable routing regression fixture that checks destination record identities and multiplicities before changing copy, move, and fallback rules.

---

A routing change can preserve the total number of exported logs while sending the wrong records to each destination. It can also intentionally increase that total when a `copy` action adds another destination.

Test destination membership and multiplicity, not just aggregate counts. This example pins **otelcol-contrib v0.166.0** and compares a baseline `move` rule with a proposed `copy` rule. The connector is alpha, so keep the binary version with the fixture.

## Write the expected change first

The first rule selects error logs. The second selects the remaining production logs. Everything left goes to a default destination.

With `move` on the first rule, production errors leave the input before the production rule. Changing that action to `copy` should preserve the error destination while allowing those records to continue. The [routing documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) defines those actions.

Use six input records, including a warning below the error boundary and a record missing the environment attribute:

| Destination | Baseline: first rule moves | Candidate: first rule copies |
|---|---:|---:|
| Alerts | 3 | 3 |
| Production | 2 | 3 |
| Other | 1 | 3 |
| Total exported records | 6 | 9 |

The extra three outputs are deliberate copies. They are not evidence that the source sent nine records.

## Capture every destination locally

Save this candidate configuration as `collector.yaml` in a fresh test directory:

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
        condition: log.severity_number >= SEVERITY_NUMBER_ERROR
        action: copy
        pipelines: [logs/alerts]
      - context: resource
        condition: resource.attributes["env"] == "prod"
        action: move
        pipelines: [logs/prod]
exporters:
  file/alerts:
    path: ./alerts.jsonl
  file/prod:
    path: ./prod.jsonl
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
    logs/alerts:
      receivers: [routing]
      exporters: [file/alerts]
    logs/prod:
      receivers: [routing]
      exporters: [file/prod]
    logs/other:
      receivers: [routing]
      exporters: [file/other]
```

This isolates routing from sampling, batching, and remote-backend retries. Internal metrics are disabled only for the disposable fixture. Run a second test with the actual production processors and delivery settings before rollout.

## Generate and submit identifiable records

Run this Python code to write `fixture.json`. Every synthetic record gets a unique `test.id`:

```python
import json
from pathlib import Path

groups = [
    ("prod", [("prod-info", 9), ("prod-warn", 13), ("prod-error", 17)]),
    ("dev", [("dev-info", 9), ("dev-error", 17)]),
    (None, [("missing-env-error", 17)]),
]
resources = []
for environment, cases in groups:
    attributes = [] if environment is None else [
        {"key": "env", "value": {"stringValue": environment}}
    ]
    records = [{
        "body": {"stringValue": identifier},
        "severityNumber": severity,
        "attributes": [{"key": "test.id", "value": {"stringValue": identifier}}],
    } for identifier, severity in cases]
    resources.append({
        "resource": {"attributes": attributes},
        "scopeLogs": [{"scope": {"name": "routing-test"}, "logRecords": records}],
    })
Path("fixture.json").write_text(json.dumps({"resourceLogs": resources}))
```

Validate and start the pinned Collector. Submit the fixture from another terminal:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

```bash
curl -sS -w '\nHTTP %{http_code}\n' \
  -H 'Content-Type: application/json' \
  --data-binary @fixture.json http://127.0.0.1:14318/v1/logs
```

Check the response body as well as the status: OTLP can report [partial success](https://opentelemetry.io/docs/specs/otlp/#partial-success). Stop the Collector gracefully and wait for it to exit before checking file contents. Configuration validation alone does not exercise the fixture's runtime conditions.

## Compare multisets rather than file lines

The [file exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md) writes OTLP JSON envelopes. A line can contain several resource groups and records. Flatten all envelopes before counting.

Save this as `check.py`:

```python
import json
import sys
from collections import Counter
from pathlib import Path

if len(sys.argv) != 2 or sys.argv[1] not in {"baseline", "candidate"}:
    raise SystemExit("Usage: python3 check.py baseline|candidate")

errors = ["prod-error", "dev-error", "missing-env-error"]
expected = {
    "baseline": {
        "alerts": errors,
        "prod": ["prod-info", "prod-warn"],
        "other": ["dev-info"],
    },
    "candidate": {
        "alerts": errors,
        "prod": ["prod-info", "prod-warn", "prod-error"],
        "other": ["dev-info", "dev-error", "missing-env-error"],
    },
}[sys.argv[1]]

for destination, identifiers in expected.items():
    actual = Counter()
    for line in Path(destination + ".jsonl").read_text().splitlines():
        document = json.loads(line)
        for resource in document.get("resourceLogs", []):
            for scope in resource.get("scopeLogs", []):
                for record in scope.get("logRecords", []):
                    attributes = {a["key"]: a["value"] for a in record.get("attributes", [])}
                    actual[attributes["test.id"]["stringValue"]] += 1
    wanted = Counter(identifiers)
    if actual != wanted:
        raise SystemExit(
            f"{destination}: missing={dict(wanted - actual)}, extra={dict(actual - wanted)}"
        )
    print(destination, "PASS", sum(actual.values()))
```

Run `python3 check.py candidate` for the configuration above. For the baseline, change only the first action to `move`, use a separate fresh output directory, and run `python3 check.py baseline` after replay and shutdown.

Both modes passed against the pinned runtime with the counts in the table. Running candidate expectations against baseline output failed. Replacing one exported identifier with another while preserving the destination's count also failed. A set comparison would miss repeated copies of an otherwise expected identifier; `Counter` checks multiplicities.

## Keep the evidence independent of console formatting

The [debug exporter](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/debugexporter/README.md) is useful for inspecting data, but its output format is unstable and its logging can be sampled when configured to do so. In this version, `sampling_thereafter: 1` disables that sampling by default. Do not count console lines as telemetry records.

Keep the fixture, expected membership, Collector version, and output parser together. Recheck the file format when upgrading too. Add cases for missing attributes, overlapping routes, boundary severities, and evaluation errors relevant to your policy. Approve the change only when every destination's expected records and multiplicities match, then verify delivery behavior separately with the production queues and exporters.
