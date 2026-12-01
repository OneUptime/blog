# How to Use Application Event Time in Fluent Bit Without Losing the Original Timestamp Field

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Logging, Observability

Description: Parse application timestamps into Fluent Bit event time, preserve the original timestamp field, and verify both values before forwarding logs.

A delayed log should still describe when the application did the work. If a collector reads an old file at 10:00, assigning every record a 10:00 timestamp can make yesterday's incident look like a new outage. But after configuring timestamp parsing, you might notice that the application's original timestamp field disappears.

Fluent Bit has two places to keep time: the event timestamp carried with a record, and ordinary fields inside that record. Configure the parser to populate the first and retain the second, then inspect what your output actually sends.

## Choose the field that represents the event

Suppose the application writes one JSON object per line:

```json
{"event_time":"2026-11-28T01:02:03.456+0000","level":"info","message":"checkout completed","request_id":"time-lab-001"}
```

Here `event_time` describes application activity. It is not the time the file was read or the time a backend received the log. Keep those meanings separate when designing your schema.

The parser's `time_key` identifies the source field. `time_format` tells Fluent Bit how to read its value. Once parsing succeeds, `time_keep: true` retains that field in the record; without it, the default is to remove the recognized time field. These options are documented in [custom parser configuration](https://docs.fluentbit.io/manual/data-pipeline/parsers/configuring-parser).

The format below includes milliseconds and an explicit numeric UTC offset. `%L` handles fractional seconds after `%S`; `%z` handles the offset. Match the actual application format rather than copying a pattern for a different timestamp. In particular, a bare local time needs an explicit timezone policy before it can identify an instant reliably.

## Build a small, observable pipeline

Create a disposable directory, save the JSON line above as `app.log`, and save this configuration as `fluent-bit.yaml` in the same directory. Use an installed Fluent Bit release that supports YAML parser definitions. YAML has been the standard configuration format since 3.2; the current [YAML parser documentation](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/yaml/parsers-section) describes the top-level `parsers` section.

```yaml
service:
  flush: 1
  log_level: info

parsers:
  - name: application_json
    format: json
    time_key: event_time
    time_format: '%Y-%m-%dT%H:%M:%S.%L%z'
    time_keep: true

pipeline:
  inputs:
    - name: tail
      tag: time.lab
      path: ./app.log
      read_from_head: true
      parser: application_json

  outputs:
    - name: stdout
      match: time.lab
      format: json_lines
      json_date_key: collector_event_time
      json_date_format: iso8601
```

The [Tail input](https://docs.fluentbit.io/manual/data-pipeline/inputs/tail) creates records from newline-delimited file content and applies the named parser. This lab deliberately has no position database, so restarting it can read the sample again. Production inputs should use their own persistent position databases; do not delete those databases just to repeat this experiment.

Run from the directory containing both files:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

Stop the foreground process with Ctrl-C after observing the sample. The official [configuration guide](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit) documents `--dry-run`; full plugin property checking requires 4.2 or later. A successful dry run does not prove that a sample timestamp parses as intended, so keep the live sample check.

## Verify two separate values

The [stdout output](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output) can render event time under a chosen JSON key. This example uses `collector_event_time` to avoid colliding with the application's `event_time` field. The name identifies the collector's event timestamp, not its wall-clock collection time.

Inspect the record containing `request_id: time-lab-001`. It should contain:

- `event_time` with the original string, including its `+0000` suffix.
- `collector_event_time` representing 01:02:03.456 UTC on 28 November 2026.
- The original message, level, and request ID.

The normalized timestamp may print more fractional digits and use `Z` instead of `+0000`. Compare the represented instant, not the strings. As an independent arithmetic check, that instant is Unix time `1795827723.456` seconds.

Change `time_keep` to `false` and repeat the isolated lab. The recognized `event_time` field should disappear while the event timestamp remains the parsed application time. This makes it clear which setting controls field retention.

## Check the next boundary before rollout

A successful local test is only the first boundary. Send a uniquely identified fixture through the real output and query that exact ID in the backend. Check which timestamp controls its search window, whether the original field survives, and whether another processor overwrites either value.

If the application JSON is wrapped inside a string field such as `log`, parsing the outer record alone will not extract the timestamp from that string. A parser filter must target the actual string-bearing key. Its `reserve_data` and `preserve_key` settings control other fields and the source string; they serve different purposes from `time_keep`. The [parser filter reference](https://docs.fluentbit.io/manual/data-pipeline/filters/parser) explains that distinction.

Include missing timestamps, malformed values, and mixed fractional precision in your rollout fixtures. Inspect their actual output rather than assuming parsing failures have the same effect in every input and filter path. Retaining the original value gives you evidence when the normalized time is wrong; it does not correct a bad application clock or an ambiguous timestamp.
