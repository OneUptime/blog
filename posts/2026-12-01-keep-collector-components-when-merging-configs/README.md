# Keep Collector Pipeline Components When Merging Config Files

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Configuration, Troubleshooting

Description: Diagnose Collector config merges that replace pipeline lists or clear component maps, then verify the resolved configuration and actual processing behavior.

You add an environment-specific Collector configuration, validation passes, and a processor stops running. Its definition is still present in the merged configuration. What disappeared was its membership in the pipeline.

Multiple Collector configuration files merge into one configuration. Component definitions are maps, while pipeline membership is expressed as lists. Those structures have different merge behavior. This guide tests the distinction on **Collector Contrib 0.166.0** using synthetic log records and local files.

## Separate definitions from active pipeline lists

The [configuration resolver](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/resolver.go) processes configuration URIs in the supplied order. Maps combine recursively; later conflicting values take precedence. By default, a later list replaces the earlier list at the same path.

Defining a processor or exporter does not activate it. The [service configuration](https://opentelemetry.io/docs/collector/configuration/#service-section) determines which components participate in each pipeline.

```mermaid
flowchart LR
    B[Base processor definition] --> D[Both definitions survive]
    A[Addon processor definition] --> D
    BL[Base pipeline processor list] --> M[Later list replaces earlier list]
    AL[Addon pipeline processor list] --> M
    M --> P[Only addon processor runs]
    D -.-> N[Definitions alone do not activate components]
```

This differs from a missing-reference error. A valid pipeline can omit an intended processor without referring to anything invalid.

## Reproduce a valid configuration with missing behavior

Use a fresh temporary directory and an unused local port:

```bash
probe_dir=$(mktemp -d /tmp/otel-config-merge.XXXXXX)
cd "$probe_dir"
```

Save this as `base.yaml`. Its processor adds a marker; its exporter writes decoded logs locally. Internal metrics are disabled for this isolated fixture.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
processors:
  attributes/base:
    actions:
      - key: lab.base
        value: true
        action: upsert
exporters:
  file/base:
    path: ./base.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs:
      receivers: [otlp]
      processors: [attributes/base]
      exporters: [file/base]
```

Save the additional definitions and memberships as `addon.yaml`:

```yaml
processors:
  attributes/addon:
    actions:
      - key: lab.addon
        value: true
        action: upsert
exporters:
  file/addon:
    path: ./addon.jsonl
service:
  pipelines:
    logs:
      processors: [attributes/addon]
      exporters: [file/addon]
```

Check the exact binary and the ordered combination:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=file:base.yaml --config=file:addon.yaml
otelcol-contrib print-config --format=json \
  --config=file:base.yaml --config=file:addon.yaml > effective.json
```

These commands are supported by 0.166.0. [`print-config`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_print.go) validates and redacts sensitive configuration fields by default. Its JSON output is marked unstable, so the following inspection targets the pinned release. Keep resolved configuration files access-controlled.

```python
import json
from pathlib import Path

config = json.loads(Path('effective.json').read_text())
print('Defined processors:', sorted(config['processors']))
print('Active pipeline:', config['service']['pipelines']['logs'])
```

The observed result was:

| Property | Effective value |
| --- | --- |
| Processor definitions | `attributes/base`, `attributes/addon` |
| Exporter definitions | `file/base`, `file/addon` |
| Active receivers | `[otlp]` |
| Active processors | `[attributes/addon]` |
| Active exporters | `[file/addon]` |

Validation succeeds. Reversing the two `--config` arguments instead leaves only the base processor and exporter active. The merge follows argument order, not filename conventions such as `base` or `addon`.

In a local runtime check, the default combination wrote the probe only to `addon.jsonl`, with `lab.addon=true` and no `lab.base` attribute. Both definitions surviving did not preserve both behaviors.

## Make the final pipeline explicit

Give one final file ownership of the complete pipeline lists. Save this as `pipeline.yaml`:

```yaml
service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [attributes/base, attributes/addon]
      exporters: [file/base, file/addon]
```

In larger deployments, keep component definitions in shared fragments and put authoritative service membership lists in one generated or maintained file. Reviewers then have one place to check required transformations and destination fan-out.

Load it last and assert the actual memberships and processor order:

```bash
otelcol-contrib validate \
  --config=file:base.yaml --config=file:addon.yaml --config=file:pipeline.yaml
otelcol-contrib print-config --format=json \
  --config=file:base.yaml --config=file:addon.yaml --config=file:pipeline.yaml \
  > effective.json
```

```python
import json
from pathlib import Path

config = json.loads(Path('effective.json').read_text())
pipeline = config['service']['pipelines']['logs']
assert pipeline['receivers'] == ['otlp']
assert pipeline['processors'] == ['attributes/base', 'attributes/addon']
assert pipeline['exporters'] == ['file/base', 'file/addon']
```

Processors run in their listed order, which determines what data later processors receive. Assert the complete sequence rather than checking only that each expected processor appears somewhere in it.

Now run that same combination:

```bash
otelcol-contrib \
  --config=file:base.yaml --config=file:addon.yaml --config=file:pipeline.yaml
```

After startup, send one record from another terminal:

```bash
curl --noproxy '*' --fail --silent --show-error --max-time 3 \
  -H 'Content-Type: application/json' \
  --data '{"resourceLogs":[{"scopeLogs":[{"logRecords":[{"body":{"stringValue":"merge-probe"}}]}]}]}' \
  http://127.0.0.1:14318/v1/logs
```

Stop the Collector with Ctrl+C to flush the files. In the fixture directory, verify both outputs:

```python
import json
from pathlib import Path

for filename in ('base.jsonl', 'addon.jsonl'):
    documents = [json.loads(line) for line in Path(filename).read_text().splitlines()]
    records = [record for document in documents
               for resource in document.get('resourceLogs', [])
               for scope in resource.get('scopeLogs', [])
               for record in scope.get('logRecords', [])]
    assert len(records) == 1
    assert records[0]['body']['stringValue'] == 'merge-probe'
    attributes = {item['key']: item['value']
                  for item in records[0].get('attributes', [])}
    assert attributes['lab.base'] == {'boolValue': True}
    assert attributes['lab.addon'] == {'boolValue': True}
    print(filename, 'contains both processor markers')
```

This passed on 0.166.0. The two files represent intentional exporter fan-out. The [file exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md) truncates existing output files by default, which is why these checks belong in a disposable directory.

## Distinguish null maps from empty lists

An overlay containing a bare top-level `processors:` sets that value to null. It can remove all previously defined processors. This is documented in the [confmap null-map guidance](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/README.md#null-maps).

| Overlay value | Observed effect when loaded after the base |
| --- | --- |
| Omit top-level `processors` | Preserve existing definitions |
| Top-level `processors: {}` | Preserve existing definitions; does not clear the map |
| Top-level `processors:` or `processors: null` | Clear definitions; remaining pipeline references fail validation |
| `service.pipelines.logs.processors: []` | Remove processors from this pipeline; definitions remain |

To see a reference failure deliberately, save `missing.yaml`:

```yaml
service:
  pipelines:
    logs:
      processors: [attributes/missing]
```

This validation must fail:

```bash
otelcol-contrib validate --config=file:base.yaml --config=file:missing.yaml
```

The tested error identifies `attributes/missing` as a processor that is not configured. For this reference error, inspect the resolved configuration without its final validation step:

```bash
otelcol-contrib print-config --validate=false \
  --config=file:base.yaml --config=file:missing.yaml > invalid-effective.yaml
```

That flag does not repair the configuration or make it suitable for startup. Parsing and component decoding still happen, so it is not a universal way to print every malformed configuration.

## Understand the append gate's limited scope

The experimental `confmap.enableMergeAppendOption` gate is disabled by default. The pinned documentation says it will not become the default merge strategy. [Issue 8754](https://github.com/open-telemetry/opentelemetry-collector/issues/8754), which discusses component-list composition, remained open when checked on December 1, 2026.

```bash
otelcol-contrib print-config --format=json \
  --feature-gates=confmap.enableMergeAppendOption \
  --config=file:base.yaml --config=file:addon.yaml > appended.json
```

In 0.166.0, the gate combines service extension lists and pipeline receiver/exporter lists. It retains earlier members first and appends later members not already present. **Processor lists still replace earlier lists**, as do ordinary component lists such as attribute actions. [Pinned merge implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/internal/merge.go).

Our gate-enabled run activated both file exporters, but both captured only the addon marker. It did not restore the base processor. An empty exporter list also retained earlier exporters under this gate, so it is not a removal operation. Test the exact lists and destinations before enabling it across a deployment.

## Validate the configuration you will actually run

```mermaid
flowchart LR
    F[Ordered config sources and feature gates] --> R[Resolve effective configuration]
    R --> V[Validate component references]
    V --> A[Assert pipeline membership and order]
    A --> T[Send a synthetic record]
    T --> C[Verify transformations and intended outputs]
```

Record the actual startup arguments, environment, distribution, and feature gates. Render Helm or other templates before applying Collector-level checks; their merge rules are a separate stage. Run validation against the combined sources, not each incomplete fragment independently.

Use the same order and flags for validation, inspection, and startup. Keep complete ordered processor lists explicit, and retain a small behavioral probe for transformations that must survive configuration changes.
