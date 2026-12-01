# How to Compact Resource Groups Split by Fine-Grained Routes in the Alpha OpenTelemetry Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, OTTL, Routing

Description: Batch and compact fragmented routing output, verify unchanged log-record multiplicities, and check metadata compatibility before applying groupbyattrs.

---

Fine-grained routing can split one resource's logs into several pieces. If those pieces eventually reach the same destination, repeated resource and scope envelopes can remain even though the records belong together.

The `groupbyattrs` processor can compact those envelopes with an empty `keys` list. It operates on the payload it receives; it does not remember matching resources across independent calls. In **otelcol-contrib v0.166.0**, batching before compaction is useful when the routing connector delivers those pieces separately.

This guide uses a local fixture to measure both envelope counts and record contents. The routing connector is alpha, and the compaction processor has metadata limitations worth checking before deployment.

## Reproduce the fragmented shape

The fixture has one resource, `service.name=checkout`, and one scope named `application` with version `1`. Its records are `info`, `audit`, and `error`. Two routing rules and the default destination all lead to the same storage pipeline. That deliberately simple arrangement isolates fragmentation created by separate route selections.

Save this configuration as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
connectors:
  routing:
    error_mode: propagate
    default_pipelines: [logs/storage]
    table:
      - context: log
        condition: log.severity_number >= SEVERITY_NUMBER_ERROR
        action: move
        pipelines: [logs/storage]
      - context: log
        condition: log.attributes["kind"] == "audit"
        action: move
        pipelines: [logs/storage]
processors:
  batch/storage:
    timeout: 100ms
    send_batch_size: 1024
    send_batch_max_size: 1024
  groupbyattrs/compact:
    keys: []
exporters:
  file/storage:
    path: ./storage.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing]
    logs/storage:
      receivers: [routing]
      processors: [batch/storage, groupbyattrs/compact]
      exporters: [file/storage]
```

The empty `keys` list requests compaction without promoting record attributes into resource attributes. Adding `kind` to that list would change the data model and remove that selected key from records. The [groupbyattrs documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/groupbyattrsprocessor/README.md) distinguishes these behaviors.

Internal metrics are disabled only for the local reproduction. Keep them enabled in production.

Start the pinned Collector:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

Send the fixture from another terminal:

```bash
curl -sS -H 'Content-Type: application/json' \
  --data-binary @- http://127.0.0.1:14318/v1/logs <<'JSON'
{"resourceLogs":[{
  "resource":{"attributes":[{"key":"service.name","value":{"stringValue":"checkout"}}]},
  "scopeLogs":[{
    "scope":{"name":"application","version":"1"},
    "logRecords":[
      {"body":{"stringValue":"info"},"severityNumber":9},
      {"body":{"stringValue":"audit"},"severityNumber":9,"attributes":[{"key":"kind","value":{"stringValue":"audit"}}]},
      {"body":{"stringValue":"error"},"severityNumber":17}
    ]
  }]
}]}
JSON
```

Allow the batch timeout to elapse, then shut down gracefully before reading the file. A successful receiver response can precede downstream export because batching buffers work.

## Compare packaging and contents separately

First run with only `[batch/storage]` in the destination's processor list. Preserve that output as `before.jsonl`. Then run the configuration above with a fresh output file.

This small script counts envelopes and fixture bodies across every exported JSON line:

```python
import json
from collections import Counter
from pathlib import Path

for name in ["before.jsonl", "storage.jsonl"]:
    documents = [json.loads(line) for line in Path(name).read_text().splitlines()]
    resources = [r for d in documents for r in d.get("resourceLogs", [])]
    scopes = [s for r in resources for s in r.get("scopeLogs", [])]
    records = [r for s in scopes for r in s.get("logRecords", [])]
    bodies = Counter(r["body"]["stringValue"] for r in records)
    print(name, len(resources), len(scopes), len(records), bodies)
```

With the three routed subsets collected into one batch, the pinned runtime produced:

| Configuration | Resource groups | Scope groups | Records |
|---|---:|---:|---:|
| Batch only | 3 | 3 | 3 |
| Batch, then compaction | 1 | 1 | 3 |

Both outputs contained `info`, `audit`, and `error` exactly once. A control using compaction without batching still had three groups across separate deliveries. Compaction cannot combine data that never reaches it in the same payload, and batch boundaries can affect the result.

Changing the first route to `action: copy` produced four records after compaction: `error` appeared twice, while `info` and `audit` appeared once. Compaction preserved that duplication. It is not record deduplication, sampling, or a repair for incorrect route overlap.

## Check metadata before using this in production

The fixture intentionally uses empty schema URLs, identical scope metadata, and zero resource dropped-attribute counts. Those constraints matter in this version.

The pinned [grouping implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/groupbyattrsprocessor/attribute_groups.go) groups resources by attributes and compares scopes by name and version. It does not compare every scope property. The [logs processing implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/groupbyattrsprocessor/processor.go) rebuilds envelopes without preserving their schema URLs; resource dropped-attribute counts are also not copied by resource construction.

A negative fixture with differing scope attributes but identical scope names and versions merged them, retaining the first scope's attributes. Nonempty schema URLs disappeared. Do not treat this release's compaction as lossless preservation of arbitrary envelope metadata. Inspect real before-and-after resource and scope properties; retain the original packaging when those differences must be preserved.

Finally, place compaction after the fragmentation you want to repair. The [batch processor](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/README.md) adds buffering and changes when upstream calls return, so measure latency and failure behavior as well as payload size. Fewer resource groups are useful only when record multiplicities and required metadata still meet your contract.
