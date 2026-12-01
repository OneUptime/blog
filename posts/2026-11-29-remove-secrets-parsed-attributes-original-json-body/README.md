# How to Remove a Secret from Both Parsed Log Attributes and the Original JSON Body

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Remove a token from parsed attributes, the original JSON body, and retained raw-message copies while preserving useful structured log fields.

Deleting `log.attributes["token"]` does not remove the same token from a JSON string in `log.body`. A parser often creates a convenient attribute while preserving the original message. Your log then contains two copies of the secret, and a raw-message attribute can create a third.

Choose a canonical sanitized representation and remove the redundant raw copies. The following Collector Contrib v0.166.0 example accepts JSON-object strings or map bodies and exports a sanitized map body.

## Inventory the copies

Suppose the application sends this JSON body:

```json
{"event":"login","token":"SECRET_ALPHA","status":"denied"}
```

A preceding parser may also create a `token` attribute and preserve the original text under `log.record.original`. Inspect the actual record at the stage where your redaction processor runs. Check resource attributes, scope attributes, nested fields, and exception text as appropriate for your source.

Use a synthetic canary throughout the investigation. A local debug exporter used to inspect a real leak can create another retained copy.

## Parse, remove, and replace

This transform parses string bodies into temporary context storage, accepts existing map bodies, removes the known copies, and replaces the body:

```yaml
processors:
  transform/redact_json:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - set(log.cache["parsed"], ParseJSON(log.body)) where IsString(log.body)
          - set(log.cache["parsed"], log.body) where IsMap(log.body)
          - delete_key(log.attributes, "token")
          - delete_key(log.attributes, "log.record.original")
          - delete_key(log.cache["parsed"], "token") where IsMap(log.cache["parsed"])
          - set(log.body, log.cache["parsed"]) where IsMap(log.cache["parsed"])
```

The [transform processor reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md) explains statement order and temporary cache usage. The [OTTL function reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md) documents `ParseJSON`, `delete_key`, and `set`.

The replacement of `log.body` is essential. Cleaning only the parsed cache would leave the original JSON string available for export. Likewise, deleting the body key does not delete an attribute created by an earlier parser.

Add this processor after parsing and before your exporter:

```yaml
service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [transform/redact_json, batch]
      exporters: [otlphttp]
```

Define the referenced components for your environment. The snippet focuses on ordering, and does not configure a backend.

## Verify all representations

Capture the processed output using a local file exporter. For the example input, the decoded body should be:

```json
{"event":"login","status":"denied"}
```

The `token` and `log.record.original` attributes must be absent. A harmless `event` attribute should remain. Assert the body type as well: this configuration deliberately changes a JSON string into an OTLP map.

If the backend requires a string, add a documented serialization step supported by your Collector version and test the exact serialized result. Do not restore the original body as a compatibility shortcut.

Repeat the fixture with an already structured map, a missing token, escaped characters in the token, and a nested token. This example removes a top-level `token`; it does not recursively delete every key with that name. For nested data, add explicit guarded paths or adopt a tested allow-list reconstruction of the fields you need.

## Decide what happens on malformed input

`ParseJSON` can fail. With `error_mode: ignore`, subsequent processing could continue while the original sensitive body remains. The explicit `propagate` mode makes the error fail the payload before export.

That choice affects delivery. In a local v0.166.0 OTLP HTTP test, a malformed JSON string returned HTTP 503 and produced no exported record. A sender may retry, so monitor failures and define an appropriate reject or quarantine path. Do not assume parsing failure means an isolated record is quietly discarded with no impact on its batch.

This policy is scoped to object-shaped JSON strings and map bodies. Route other formats through an explicit policy rather than assuming these statements sanitize arbitrary binary, scalar, or array inputs.

Finally, inspect every downstream copy and branch. A connector, another exporter, or an earlier persistent queue can retain data outside this transform's reach. The end-to-end check is whether the canary is absent from all intended destinations while the expected sanitized event still arrives.
