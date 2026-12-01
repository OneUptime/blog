# How to Redact Nested Windows Event Log Fields in Structured Bodies

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security, Window

Description: Redact exact Windows Event Log body paths, remove rendered and XML copies, and regression-test map versus legacy array event data.

Windows event logs often repeat a value in several places. A username can appear in the structured event data, a rendered message, and a copy of the original XML. Masking one nested field can therefore leave the same value elsewhere in the exported record.

This guide targets the structured body produced by the Windows Event Log receiver in **OpenTelemetry Collector Contrib 0.166.0**. It masks selected username fields and removes message copies while keeping event IDs and other useful metadata. It is a specific example policy, not a complete personal-data filter.

## Start with the receiver's actual shape

With `raw: false`, the receiver emits a structured body. In this release, `event_data_format: map` is the default. Named XML data elements become keys directly inside `event_data`; anonymous elements receive names such as `param1`. The [receiver documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/windowseventlogreceiver/README.md) shows the supported formats.

The containers are lowercase, but provider-defined field names retain their case. The path for a selected username is `body["event_data"]["TargetUserName"]`, not `body["EventData"]["TargetUserName"]` or a log attribute named `TargetUserName`.

Here is a shortened, synthetic body with canaries in the locations we want to protect:

```json
{
  "channel": "Security",
  "event_id": {
    "id": 4624,
    "qualifiers": 0
  },
  "record_id": 17,
  "event_data": {
    "TargetUserName": "SECRET_ALPHA",
    "SubjectUserName": "SECRET_BETA",
    "LogonType": "3"
  },
  "message": "A logon completed for SECRET_ALPHA",
  "rendering_info": {
    "message": "A logon completed for SECRET_ALPHA",
    "culture": "en-US"
  },
  "details": {
    "New Logon": {
      "Account Name": "SECRET_ALPHA"
    }
  }
}
```

The [Windows parser implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/operator/input/windows/xml.go) also builds `rendering_info`, and Security messages can produce a separate `details` map. Treat those as additional copies, not as live views of `event_data`: changing the latter does not rewrite the others. Events using `UserData` instead of `EventData` have another shape, such as `body["user_data"]["data"]["SubjectUserName"]`.

## Mask known fields and remove uncontrolled text copies

Save this as `collector.yaml` on a Windows test host running the pinned Contrib version:

```yaml
receivers:
  windows_event_log/security:
    channel: Security
    raw: false
    event_data_format: map
    include_log_record_original: false

processors:
  transform/windows_redact:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - 'set(body["event_data"]["TargetUserName"], "[REDACTED]") where IsMap(body["event_data"]) and body["event_data"]["TargetUserName"] != nil'
          - 'set(body["event_data"]["SubjectUserName"], "[REDACTED]") where IsMap(body["event_data"]) and body["event_data"]["SubjectUserName"] != nil'
          - 'set(body["user_data"]["data"]["SubjectUserName"], "[REDACTED]") where IsMap(body["user_data"]["data"]) and body["user_data"]["data"]["SubjectUserName"] != nil'
          - 'delete_key(body, "message")'
          - 'delete_key(body, "details")'
          - 'delete_key(body["rendering_info"], "message") where IsMap(body["rendering_info"])'
          - 'delete_key(attributes, "log.record.original")'
  batch: {}

exporters:
  debug:
    verbosity: detailed

service:
  pipelines:
    logs:
      receivers: [windows_event_log/security]
      processors: [transform/windows_redact, batch]
      exporters: [debug]
```

The receiver settings are explicit so a future configuration change does not silently switch the body shape. The [versioned configuration source](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/operator/input/windows/config_all.go) defines `raw`, `event_data_format`, and `include_log_record_original`.

The first three statements mask existing username fields. They do not create a placeholder on events that lack those fields. Each path uses the exact key capitalization, and the map guards allow events with absent optional containers to pass through.

The remaining statements remove complete copies of free text. This intentionally sacrifices the rendered message and parsed message details; if you need them for investigation, implement and test a separate text policy before retaining them. Removing only the top-level `message` leaves `rendering_info.message` behind. Security `details` can contain names too, as shown in the [Security message parser](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/operator/input/windows/security.go).

`include_log_record_original: false` avoids adding the XML copy. The explicit deletion also removes `log.record.original` if an earlier stage supplied it. A differently named copy, such as a custom `raw_event` attribute, needs its own rule.

The [OTTL function documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md) defines `set`, `delete_key`, and `IsMap`. The [transform processor documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md) explains statement order and error modes. Here, `propagate` returns an evaluation error to the pipeline; it can cause telemetry loss and is not a substitute for testing. Avoid silently continuing after a failed redaction statement.

This is a dedicated Windows logs pipeline. Keep the transform before enrichment that copies usernames into attributes, and before batching and export. The detailed debug exporter is for inspecting synthetic test events; replace it with your intended exporter after verifying the policy.

## Test every copy and preserve useful fields

On the Windows test host, validate the configuration with `.\otelcol-contrib.exe validate --config .\collector.yaml`, then run the collector with `.\otelcol-contrib.exe --config .\collector.yaml`. Use the same binary version for both steps.

Use fake, recognizable values such as `SECRET_ALPHA`. Test these outcomes:

| Input case | Required result |
| --- | --- |
| `event_data.TargetUserName` and `SubjectUserName` exist | Both values become `[REDACTED]` |
| `user_data.data.SubjectUserName` exists | That value is masked too |
| Canary appears in message, rendering info, details, and original XML | No canary remains in exported output |
| An event has no optional containers | It is still exported |
| Event ID, record ID, and `LogonType` are present | Their values remain unchanged |

The transform shown here was exercised with synthetic OTLP records using native Collector Contrib 0.166.0. The tests preserved event metadata and a safe `SubjectLogonId`, removed the original XML attribute, and retained records with missing optional fields. Windows API collection was not executed on the macOS test host; channel access, permissions, and actual provider output still require a Windows integration test.

As a negative control, remove only the deletion of `rendering_info.message`. The structured username is still masked, but the canary remains in the rendered message. Assert absence across the complete serialized record, not just the field that was supposed to change.

## Watch for the legacy array format

With `event_data_format: array`, the same event field is inside an array of single-key maps:

```json
{"event_data":{"data":[{"TargetUserName":"SECRET_ALPHA"}]}}
```

The map-specific statement above does not redact that value. This mismatch was also checked with a synthetic Collector fixture. Select `map` deliberately on a version that supports it, or develop an array-aware policy and test every element; do not assume that a fixed index identifies the same field in every event.

Finally, inventory the fields your providers emit. This example leaves other identifiers, such as SIDs, IP addresses, and computer names, unchanged. SID resolution can add further readable identity fields. Extend the policy for those fields when required, and rerun the full-output canary test whenever receiver options, enrichment, or Collector versions change.
