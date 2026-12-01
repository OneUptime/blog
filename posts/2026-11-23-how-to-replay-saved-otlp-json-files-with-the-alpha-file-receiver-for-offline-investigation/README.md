# How to Replay Saved OTLP JSON Files with the Alpha File Receiver for Offline Investigation

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Debugging, Troubleshooting

Description: Replay saved OTLP JSON into a local Collector to inspect telemetry, control file offsets, and repeat investigations without a backend.

A saved telemetry payload can answer a specific debugging question: did an attribute disappear before collection, or did a processor remove it? Replaying the same capture through a small local pipeline lets you compare the original records with the processed result without reproducing the application incident.

The OTLP JSON File receiver handles this workflow. In Collector Contrib **v0.165.0**, its component name is `otlp_json_file`; `otlpjsonfile` remains a deprecated alias. Traces, metrics, and logs are alpha. This guide checks configuration and behavior against that release's source; it does not claim a runtime test of the Collector binary. Pin your investigation to a release and record `otelcol-contrib --version` alongside the capture. See the [component metadata](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/receiver/otlpjsonfilereceiver/metadata.yaml).

## Prepare records the receiver can read

Use a copy of the evidence in a dedicated working directory. The [OTLP file format](https://opentelemetry.io/docs/specs/otel/protocol/file-exporter/#json-file-serialization) uses UTF-8 JSON Lines: one complete telemetry object per line, with one signal type per file. Trace objects contain `resourceSpans`, metric objects `resourceMetrics`, and log objects `resourceLogs`.

An existing JSON Lines capture from the Collector file exporter can be used directly. A pretty-printed OTLP/HTTP trace request body needs compacting first: the receiver's [default splitter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/pkg/stanza/split/split.go) treats newlines as record boundaries. It does not automatically assemble an indented JSON document.

For **one complete trace JSON document** named `saved-traces.json`, run:

```bash
python3 - <<'PY'
import json
from pathlib import Path

payload = json.loads(Path("saved-traces.json").read_text(encoding="utf-8"))
if not isinstance(payload, dict) or not isinstance(payload.get("resourceSpans"), list):
    raise SystemExit("Expected one OTLP trace object with resourceSpans")

span_count = sum(
    len(scope.get("spans", []))
    for resource in payload["resourceSpans"]
    for scope in resource.get("scopeSpans", [])
)
record = json.dumps(payload, separators=(",", ":"), ensure_ascii=False)
size = len(record.encode("utf-8"))
if size >= 8 * 1024 * 1024:
    raise SystemExit("Record exceeds this example's 8 MiB budget")

Path("replay").mkdir(exist_ok=True)
Path("replay/traces.jsonl").write_text(record + "\n", encoding="utf-8")
print(f"Expected spans: {span_count}; record bytes: {size}")
PY
```

This checks the envelope and creates one record; it is not a full OTLP validator. For an existing JSON Lines file, retain its individual records instead of passing the whole file to `json.loads`. Neither console debug output nor arbitrary application JSON becomes OTLP merely by changing its filename. Preserve OTLP's hexadecimal trace/span IDs, integer enum values, and decimal-string nanosecond timestamps when preparing fixtures. See the [OTLP JSON encoding rules](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding).

## Run a local inspection pipeline

Save this as `replay.yaml` in the same working directory:

```yaml
receivers:
  otlp_json_file/investigation:
    include: [./replay/traces.jsonl]
    start_at: beginning
    poll_interval: 1s
    max_log_size: 8MiB
    include_file_name: false
    replay_file: false

exporters:
  debug:
    verbosity: detailed

service:
  pipelines:
    traces:
      receivers: [otlp_json_file/investigation]
      exporters: [debug]
```

The explicit `start_at` matters: the [file consumer defaults](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/pkg/stanza/fileconsumer/config.go) start at the **end** of files already present when collection begins. `include_file_name: false` avoids adding a filename attribute to the captured spans. Keep the input file unchanged during the run.

Check the installed components, validate configuration, then start the process:

```bash
otelcol-contrib components
otelcol-contrib validate --config=replay.yaml
otelcol-contrib --config=replay.yaml 2>&1 | tee replay-debug.log
```

The component listing must contain `otlp_json_file` and `debug`. Configuration validation checks the pipeline, not the contents of your capture. The [Collector configuration guide](https://opentelemetry.io/docs/collector/configuration/#how-to-check-components-available-in-a-distribution) explains distribution inspection.

Compare the debug output's span count with the expected count, then inspect a known trace ID, span name, resource attribute, and timestamp. The [debug exporter](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.165.0/exporter/debugexporter/README.md) prints record details with `verbosity: detailed`. Its textual format is unstable, so use it for inspection rather than a permanent machine-readable fixture.

The Collector keeps watching after reaching the end of the file. Once the expected records appear, stop it with Ctrl-C. For processor debugging, add the processor to this pipeline, restart, and compare the same IDs and attributes with the baseline.

## Make repeated runs deliberate

This example omits `storage`, so offsets live in memory. A fresh process with `start_at: beginning` rereads the capture. Within one process, offsets prevent the unchanged file from being emitted on every poll.

If you add a persistent storage extension, restarting resumes known files from saved offsets. Changing `start_at` to `beginning` does not rewind those checkpoints. The [file consumer startup code](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/pkg/stanza/fileconsumer/file.go) explicitly restores them. For a fresh investigation, use the separate configuration above with no storage, or a new isolated storage directory. Keep the production receiver's checkpoint database intact.

Leave `replay_file` false for this workflow. Setting it true [disables file tracking](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/receiver/otlpjsonfilereceiver/file.go), causing files to be read from the beginning on every poll. It is continuous repetition, not a one-time rewind.

## Diagnose incomplete output

If no spans appear, first check the working directory, file permissions, and `include` path. Next check the signal envelope: a traces pipeline cannot substitute for a logs or metrics pipeline. Use separate receiver instances and files when investigating those signals.

If records fail to decode, check framing and record size. The [receiver settings](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/receiver/otlpjsonfilereceiver/README.md#configuration) default `max_log_size` to 1 MiB and split oversized entries. Splitting or truncating a JSON object destroys the record. Measure the largest line, choose an explicit bounded limit, or create smaller complete OTLP batches; do not split by arbitrary byte counts.

Successful startup alone is insufficient. Confirm the expected records, preserve the capture and configuration, and record the version used. That gives another investigator a repeatable example of the exact transformation under examination.

## References

- [OTLP JSON File receiver, v0.165.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/receiver/otlpjsonfilereceiver/README.md)
- [OTLP file serialization specification](https://opentelemetry.io/docs/specs/otel/protocol/file-exporter/)
- [Collector Contrib v0.165.0 release](https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.165.0)
