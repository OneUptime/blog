# How to Decode Escaped JSON into a Nested Fluent Bit Field Without Flattening the Record

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Logging, JSON

Description: Turn a JSON string into a nested Fluent Bit object with decode_field_as while preserving outer metadata and avoiding unnecessary unescaping.

A log record can contain valid JSON twice: an outer envelope and an application payload stored as a string. Parsing that payload is useful, but merging its keys into the outer envelope can overwrite the meaning of fields such as `level`, `service`, or `time`.

Use a parser decoder that replaces the value at the original key. That gives you a nested object and keeps transport metadata separate from application data.

## Define the intended record shape

Suppose `app.log` contains this single line:

```json
{"source":"worker-a","level":"transport-info","payload":"{\"level\":\"error\",\"message\":\"payment rejected\",\"attempt\":2}"}
```

The outer `level` describes the envelope. The inner `level` describes the application event. The intended result, omitting Fluent Bit's separate event timestamp, is:

```json
{
  "source": "worker-a",
  "level": "transport-info",
  "payload": {
    "level": "error",
    "message": "payment rejected",
    "attempt": 2
  }
}
```

These are different paths with different meanings: `level` and `payload.level`. Preserving that boundary avoids an ambiguous flat record.

The official [decoder reference](https://docs.fluentbit.io/manual/data-pipeline/parsers/decoders) distinguishes two operations. `decode_field` appends decoded keys to the original record. `decode_field_as` replaces the value of the named field in place. Choose the second operation for this schema.

## Decode the payload inside the outer JSON parser

Save this as `fluent-bit.yaml` beside the sample file:

```yaml
service:
  flush: 1

parsers:
  - name: envelope_json
    format: json
    decode_field_as: json payload

pipeline:
  inputs:
    - name: tail
      tag: nested.lab
      path: ./app.log
      read_from_head: true
      parser: envelope_json

  outputs:
    - name: stdout
      match: nested.lab
      format: json_lines
      json_date_key: false
```

The top-level `parsers` structure follows the [YAML parser configuration](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/yaml/parsers-section). The outer JSON parser turns the envelope into a record, and its decoder interprets `payload` as a JSON object. The decoder is part of that parser definition; adding a separate parser filter is unnecessary for this input.

The [Tail input](https://docs.fluentbit.io/manual/data-pipeline/inputs/tail) invokes `envelope_json` for each line. This disposable example starts from the beginning and omits a position database, allowing the same fixture to be read again when you restart it. Keep persistent offset tracking in your production Tail configuration.

Run from the directory containing both files:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

The [stdout output](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output) uses JSON lines and suppresses its synthetic date field so the record shape is easy to compare. This output setting does not remove Fluent Bit's internal event timestamp. Stop the foreground process after inspecting the sample.

## Do not add an unescape step just because the file contains backslashes

The backslashes before the inner quotes are required by the outer JSON string syntax. They do not, by themselves, prove that an extra `escaped` decoder is needed. Fluent Bit's [JSON packing implementation in 5.1.4](https://github.com/fluent/fluent-bit/blob/v5.1.4/src/flb_pack.c) decodes JSON string escapes while creating the internal representation.

For the sample above, `json payload` is the remaining operation: interpret the resulting string as an object. Blindly unescaping it again can change meaningful backslashes in application strings, including file paths and literal escape sequences.

If an application genuinely double-encodes a value, capture its exact bytes and reproduce that specific case before adding decoder chaining. The decoder documentation defines `do_next` as continuing regardless of success and `try_next` as continuing after failure. Neither should be added speculatively to every JSON log.

## Verify types and downstream behavior

Inspect whether `payload` is an object, not merely whether the text contains `level`. Confirm that the outer level remains `transport-info`, the nested level becomes `error`, and `attempt` remains numeric.

The [JSON decoder implementation](https://github.com/fluent/fluent-bit/blob/v5.1.4/src/flb_parser_decoder.c) expects a JSON object for this operation. Do not assume that a payload containing an array, a scalar, or arbitrary text will produce the same result. Include those cases, malformed JSON, Unicode, and literal backslashes in your fixtures, and record how your chosen release handles them.

Finally, send a uniquely identified fixture through the real destination. Check its stored type and query the nested field using that backend's syntax. If the backend flattens objects or has already mapped `payload` as a string, a correct collector transformation may still require a destination schema change. Fixing the record shape is complete only when both the collector output and the stored document have the intended structure.
