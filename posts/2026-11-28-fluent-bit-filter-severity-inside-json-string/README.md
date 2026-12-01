# How to Filter Fluent Bit Logs by Severity When the Level Is Inside a JSON String

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Logging, Observability

Description: Parse a JSON message before applying Fluent Bit severity filters, and verify how missing, malformed, and differently cased levels are handled.

A Grep filter configured for `level` cannot read a JSON property that still lives inside a string. It sees the record's existing fields, not every property that could be extracted from the text.

Decode the application message first, then apply the severity rule to the resulting field. Also decide what should happen when a record has no usable severity: an inclusion rule can deliberately discard those records.

## Inspect the envelope and the message separately

This example has an outer envelope with an ID and a string named `log`. Save these four lines as `severity.log`:

```jsonl
{"id":"keep-error","log":"{\"level\":\"ERROR\",\"message\":\"database unavailable\"}"}
{"id":"drop-info","log":"{\"level\":\"INFO\",\"message\":\"request completed\"}"}
{"id":"missing-level","log":"{\"message\":\"no severity provided\"}"}
{"id":"bad-json","log":"not a JSON object"}
```

The envelope has no top-level `level`. Before message parsing, a rule such as `regex: level ^ERROR$` cannot match even the first record. Searching the entire `log` string for `ERROR` is a different operation and can match incidental text in the message.

The [Grep reference](https://docs.fluentbit.io/manual/data-pipeline/filters/grep) defines `regex` as an inclusion rule: keep records whose selected field matches. Missing or nonmatching values do not pass.

## Parse before filtering

Save this configuration as `fluent-bit.yaml` in the same directory:

```yaml
service:
  flush: 1

parsers:
  - name: envelope_json
    format: json
  - name: application_json
    format: json

pipeline:
  inputs:
    - name: tail
      tag: severity.lab
      path: ./severity.log
      read_from_head: true
      parser: envelope_json

  filters:
    - name: parser
      match: severity.lab
      key_name: log
      parser: application_json
      reserve_data: true
      preserve_key: true

    - name: grep
      match: severity.lab
      regex: level ^(WARN|ERROR|FATAL)$

  outputs:
    - name: stdout
      match: severity.lab
      format: json_lines
      json_date_key: false
```

The [Tail input](https://docs.fluentbit.io/manual/data-pipeline/inputs/tail) first parses the outer envelope. The [parser filter](https://docs.fluentbit.io/manual/data-pipeline/filters/parser) then parses the `log` string. `reserve_data` keeps the ID and any other envelope metadata; `preserve_key` retains the raw message while you compare results.

The two [YAML parser definitions](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/yaml/parsers-section) have different names because they serve different boundaries, even though both use JSON. The application parser must run before Grep; otherwise the severity field is not available yet.

Run from the fixture directory:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

This disposable Tail input has no position database, so a restart can reread the fixture. Stop the process with Ctrl-C after checking the output. Only `keep-error` should appear. The [stdout plugin](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output) makes the resulting structured fields visible.

## Make the severity policy explicit

The regular expression is anchored at both ends and accepts only uppercase `WARN`, `ERROR`, or `FATAL`. It does not establish an ordering for every possible severity scheme.

| Application value | Intended result |
|---|---|
| `WARN`, `ERROR`, `FATAL` | Keep |
| `INFO`, `DEBUG` | Drop |
| `error`, `WARNING`, `ERROR_DETAIL` | Drop |
| Missing or empty level | Drop |

Normalize or extend the accepted values deliberately if your application uses another vocabulary. Numeric OpenTelemetry severity values need an appropriate numeric policy; copying this string rule will not implement one.

The malformed fixture does not produce an extracted level, and the envelope supplies no fallback level, so it does not pass this inclusion rule. If your real envelope already has a field named `level`, resolve that naming collision before using the same configuration. Otherwise a parser failure could leave you filtering on the envelope's severity rather than the application's.

## Diagnose the exact stage that fails

Temporarily remove Grep in the isolated lab and inspect the parser output. If `level` is still inside the `log` string, check the parser's target key, its match tag, and whether the message is valid JSON. Once `level` is a real field, restore Grep and compare the emitted IDs against the policy table.

If you intentionally preserve application data as a nested object instead, use Grep's documented record-accessor syntax, such as `$application['level']`. That works for an actual nested object; it does not decode a JSON string for you.

Repeat the ID-based check at your destination before rolling out broadly. A collector that emits fewer logs is not sufficient evidence that it retained the correct ones. Verify both a record that must survive and one that must be excluded.
