# How to Mask Numeric Log Fields That String-Only Redaction Rules Miss

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Compare numeric and string OTLP values, enable attribute type conversion where needed, and verify that body redaction and output types match your policy.

A numeric account identifier and the same identifier stored as text can take different paths through a redaction processor. If a test fixture converts everything to strings before sending it, the test can hide a leak in the real application.

Inspect the OTLP type, then test the exact representation. This guide uses Collector Contrib v0.166.0, whose [configuration](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/config.go) exposes `redact_all_types` for attribute value processing.

## Send the same identifier with two types

The following synthetic record contains the same twelve-digit identifier in an integer attribute, a string attribute, and a structured body. Save it as `numeric.json`:

```json
{
  "resourceLogs": [{
    "scopeLogs": [{
      "logRecords": [{
        "body": {"kvlistValue": {"values": [
          {"key": "account", "value": {"intValue": "123456789012"}},
          {"key": "attempt", "value": {"intValue": "42"}}
        ]}},
        "attributes": [
          {"key": "account.number", "value": {"intValue": "123456789012"}},
          {"key": "account.string", "value": {"stringValue": "123456789012"}},
          {"key": "attempt", "value": {"intValue": "42"}}
        ]
      }]
    }]
  }]
}
```

The quotes around an OTLP JSON `intValue` do not make it a string attribute. The protobuf field name determines its type; the [OTLP encoding specification](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding) permits the string representation for 64-bit integers.

## Compare the processor settings

Start with this processor in a local logs pipeline:

```yaml
processors:
  redaction:
    allow_all_keys: true
    redact_all_types: false
    blocked_values: ['^[0-9]{12}$']
    summary: silent
```

Send the fixture to your local OTLP receiver and capture the result with a file exporter after redaction:

```bash
curl --fail-with-body http://127.0.0.1:4318/v1/logs \
  -H 'Content-Type: application/json' \
  --data-binary @numeric.json
```

For v0.166.0, the string attribute becomes `****`, but the integer attribute remains `123456789012`. Now set `redact_all_types: true`, restart the test pipeline, and send the same file. Both attributes should become the string `****`.

The unmatching `attempt` value should remain integer `42` in either run. The option changes the representation used for matching; an unchanged value does not automatically become a string.

## Test bodies separately

Do not infer body behavior from the attribute result. In v0.166.0, the [body processing implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go) converts scalar body values to a string representation for matching independently of `redact_all_types`.

Consequently, the integer `account` inside this body is masked in both runs. The expected matrix is:

| Location | `false` | `true` |
| --- | --- | --- |
| Integer attribute | Original integer | String mask |
| String attribute | String mask | String mask |
| Integer body-map value | String mask | String mask |
| Unmatched integer `attempt` | Integer `42` | Integer `42` |

Assert the values and their exported OTLP types. A backend that expects `account.number` to remain numeric may reject or remap a string mask. Removing the field or writing a separate sanitized identifier can be a cleaner schema decision.

## Make the policy explicit

The twelve-digit pattern is only a demonstration. It cannot tell an account identifier from a timestamp, count, or unrelated number. If the field is always sensitive, target its exact key or remove it rather than relying on its decimal length.

Check leading zeros at the source: a numeric representation has already lost them, and redaction cannot reconstruct the original identifier. Also test negative values, floating-point values, and scientific notation if your producer emits them. A pattern written for decimal digits may not match the string representation of every numeric type.

Keep nested attributes and structured bodies in separate fixture cases. Recursive body traversal does not establish identical behavior for an object stored inside a log attribute. Test the actual location and type that your SDK sends.

Once the canary passes, run a harmless control set to confirm that status codes, durations, and counters keep the types developers use in queries. Redaction should remove sensitive values without silently converting all operational numbers into unusable text.
