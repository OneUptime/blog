# How to Audit allowed_values Exceptions That Bypass OpenTelemetry Log Masking

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Test whether an allowed_values exception preserves a whole log value, then narrow exceptions with anchored patterns and mixed-content regression cases.

An exception intended to preserve one harmless email address can also preserve a secret next to it. When auditing `allowed_values`, test fields containing both safe and sensitive content. Testing the allowed token and the blocked token in separate records misses the dangerous case.

The examples below target Collector Contrib v0.166.0. The [redaction documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/README.md) gives allowed values precedence over blocked values. The implementation makes the operational consequence explicit: a successful allowed-value match skips subsequent value processing for that value.

## Construct a mixed-content canary

Use this processor in a local OTLP-to-file test pipeline:

```yaml
processors:
  redaction:
    allow_all_keys: true
    allowed_values:
      - 'safe@example\.test'
    blocked_values:
      - 'SECRET_[A-Z]+'
    summary: silent
```

The synthetic input is:

```text
safe@example.test token=SECRET_ALPHA
```

The allowed expression matches a substring. In v0.166.0 the whole scalar body survives unchanged, including `SECRET_ALPHA`. The same happens when that string is a log attribute.

The [source for `shouldAllowValue`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go) uses a regex match test; it does not carve out a safe substring and then continue scanning the rest. This distinction matters more than whether the allowed expression looks narrowly scoped.

## Inspect both locations

With a test Collector listening on localhost, send the value as a body and as an attribute:

```bash
curl --fail-with-body http://127.0.0.1:4318/v1/logs \
  -H 'Content-Type: application/json' \
  --data-binary '{"resourceLogs":[{"scopeLogs":[{"logRecords":[{
    "body":{"stringValue":"safe@example.test token=SECRET_ALPHA"},
    "attributes":[{"key":"message","value":{
      "stringValue":"safe@example.test token=SECRET_ALPHA"
    }}]
  }]}]}]}'
```

Capture the processed output with a file exporter after `redaction`. Assert that the record arrived and inspect each field. A masked body does not imply that a copied attribute was masked, and the reverse is equally possible if other processors modify one location.

Remove `allowed_values` and repeat. If the token is now masked, the exception is the cause. This controlled comparison avoids changing regexes, key rules, and pipeline wiring at the same time.

## Restrict the exception to the entire field

If the only acceptable exception is exactly `safe@example.test`, anchor it:

```yaml
processors:
  redaction:
    allow_all_keys: true
    allowed_values:
      - '^safe@example\.test$'
    blocked_values:
      - 'SECRET_[A-Z]+'
    summary: silent
```

The expected results are:

| Input | Expected output |
| --- | --- |
| `safe@example.test` | `safe@example.test` |
| `safe@example.test token=SECRET_ALPHA` | `safe@example.test token=****` |
| `SECRET_ALPHA` | `****` |
| `ordinary message` | `ordinary message` |

Anchoring limits this particular exception. It does not make arbitrary free-text fields trustworthy. An application that can change its log format may introduce separators, encodings, or additional sensitive fields that your test does not cover.

## Audit the complete policy

List every allowed expression and the specific field formats it is supposed to accept. Keep examples of a valid exception, a near miss, and a valid exception followed by a canary secret. Include whitespace and newline cases where the source application permits them.

Remember that `allowed_keys` and `allowed_values` have different purposes. The former retains a key for processing; the latter can bypass value masking. `ignored_keys` is another distinct bypass and should be reviewed separately. The [configuration definitions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/config.go) describe those controls.

For fields that mix arbitrary messages with sensitive values, avoiding an exception is often simpler. Keep the safe operational identifier in its own field and redact the message normally. Test this layout through the complete export path, including any processor that copies or reconstructs the message.

Finally, preserve the Collector version alongside the fixture. A historical issue or a successful test on a different distribution is not evidence about the executable that handles your logs. Treat the expected exported record as the contract and rerun it whenever either the policy or binary changes.
