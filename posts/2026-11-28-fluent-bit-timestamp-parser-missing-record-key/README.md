# How to Diagnose Fluent Bit Timestamp Parsing When the Parser Targets a Missing Record Key

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Logging, Observability

Description: Find the actual string field reaching a Fluent Bit parser filter, fix key_name mismatches, and verify timestamp extraction without losing the original record.

When Fluent Bit keeps assigning collection time to logs, it is tempting to keep changing the timestamp format. First check whether the parser ever receives the text containing that timestamp. A correct parser cannot help if its filter points at a field that does not exist.

The important distinction is between a line in the source file and the structured record flowing through Fluent Bit. Inspect the second before editing the date pattern.

## Identify the field at the parser boundary

Consider this line in `app.log`:

```json
{"timestamp":"2026-11-28T02:15:00.123+0000","level":"error","message":"database unavailable"}
```

With no input parser, the Tail input places an unstructured line in a string field named `log` by default. Its record therefore has this shape, shown without the surrounding event timestamp:

```json
{"log":"{\"timestamp\":\"2026-11-28T02:15:00.123+0000\",\"level\":\"error\",\"message\":\"database unavailable\"}"}
```

There is no top-level `timestamp` field yet. The characters spelling `timestamp` are inside the JSON string. The [Tail reference](https://docs.fluentbit.io/manual/data-pipeline/inputs/tail) documents the default `log` key and its configurable `key` alternative.

These two settings operate at different boundaries:

| Setting | What it selects in this example |
|---|---|
| Parser filter `key_name: log` | The record field whose string should be parsed |
| JSON parser `time_key: timestamp` | The timestamp field inside that parsed JSON |

Setting both to `timestamp` skips the necessary first step. Conversely, if the input already parsed the JSON, `log` may no longer exist. Do not add the same parser filter to every input without inspecting each input's output.

## Reproduce with one file and one route

Use a disposable directory containing the sample `app.log` and this `fluent-bit.yaml`. The configuration uses the documented [YAML parser section](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/yaml/parsers-section).

```yaml
service:
  flush: 1

parsers:
  - name: application_timestamp
    format: json
    time_key: timestamp
    time_format: '%Y-%m-%dT%H:%M:%S.%L%z'
    time_keep: true

pipeline:
  inputs:
    - name: tail
      tag: parse.lab
      path: ./app.log
      read_from_head: true

  filters:
    - name: parser
      match: parse.lab
      key_name: log
      parser: application_timestamp
      reserve_data: true
      preserve_key: true

  outputs:
    - name: stdout
      match: parse.lab
      format: json_lines
      json_date_key: fluent_event_time
      json_date_format: iso8601
```

The [parser filter](https://docs.fluentbit.io/manual/data-pipeline/filters/parser) targets `log`, parses its contents, and retains the source string for comparison. `reserve_data` preserves other original fields; `preserve_key` preserves the parsed source field. Both default to false, so set them deliberately when metadata must survive.

Within the parser definition, `time_keep` retains the extracted `timestamp` field. The [custom parser documentation](https://docs.fluentbit.io/manual/data-pipeline/parsers/configuring-parser) defines the timestamp pattern and retention options.

Run from the lab directory:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

`--dry-run` checks configuration; it does not prove that every record has the required key. Full property validation is available from 4.2, as described in the [configuration guide](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit). Stop the sample process with Ctrl-C after observing the record. The lab omits a Tail database so it can replay its one file; production offset databases should remain intact.

## Compare structure before comparing time

Temporarily remove the `filters` section in the isolated lab. You should see the raw `log` string. Restore the filter, then confirm that `level`, `message`, and `timestamp` appear as separate fields while `log` remains available for inspection.

Only then inspect `fluent_event_time`, which the [stdout output](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output) adds from Fluent Bit's event timestamp. It should represent 02:15:00.123 UTC on 28 November 2026. A matching raw `timestamp` string alone does not prove the event timestamp changed.

If parsing still fails, follow the record through preceding filters. A rename can change `log` to `message`; a JSON merge can replace the string with structured fields; a tag change can stop `match: parse.lab` from selecting the record. Check the actual field type as well as its name.

Use one known-good fixture, one record with the target key missing, and one malformed JSON value. Keep separate observations for routing, JSON extraction, and time interpretation. That small matrix tells you which boundary broke, and avoids turning an absent-field problem into a complicated timestamp-format workaround.
