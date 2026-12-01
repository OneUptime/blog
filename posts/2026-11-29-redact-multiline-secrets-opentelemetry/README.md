# How to Redact Multiline Secrets as One Value Instead of Leaving Log Fragments

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Mask a multiline credential as one value, distinguish newline matching from multiline anchors, and test body and attribute outputs with synthetic data.

A multiline credential needs a multiline test. Checking a single-line token does not reveal whether line breaks, extra masks, or secret fragments survive when the same field contains several lines.

Collector Contrib v0.166.0 uses a newline-aware expression when masking an entire value selected by `blocked_key_patterns`. Older versions had a [reported whole-value masking problem](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50296). Verify the executable you deploy instead of treating that historical report as current behavior.

## Prefer an exact sensitive key

When the field is always sensitive, select the key rather than trying to recognize every possible credential format:

```yaml
processors:
  redaction:
    allow_all_keys: true
    blocked_key_patterns:
      - '^private_key$'
    summary: silent
```

For a string attribute or a string-valued body-map key named `private_key`, the intended output is one replacement value: `****`. The [versioned implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go) uses `(?s).*` for this whole-value operation.

Check that the key is not exempted through `ignored_keys` or an ignored-key pattern. Also test any allowed-value exception applied to the attribute. These controls can change which values reach masking.

## Use newline-aware matching inside messages

A free-text body may contain useful text before and after the secret. For a synthetic delimited secret, use:

```yaml
processors:
  redaction:
    allow_all_keys: true
    blocked_key_patterns:
      - '^private_key$'
    blocked_values:
      - '(?s)BEGIN_SECRET.*?END_SECRET'
    summary: silent
```

Go's [regular-expression syntax](https://pkg.go.dev/regexp/syntax) defines `s` as allowing `.` to match a newline. The `m` flag changes the meaning of line anchors; it does not give `.` that behavior. The non-greedy `.*?` stops at the next matching end marker rather than consuming every intervening secret block.

This expression is a fixture, not a universal credential detector. Real formats need their own delimiters, truncation cases, and tests.

## Send actual newline characters

Run the processor in a local logs pipeline with an OTLP HTTP receiver at `127.0.0.1:4318` and a file exporter after redaction. Use a synthetic payload:

```python
import json
import urllib.request

secret = "BEGIN_SECRET\nalpha\nbeta\nEND_SECRET"
payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": [{
    "body": {"stringValue": "before " + secret + " after"},
    "attributes": [{
        "key": "private_key",
        "value": {"stringValue": secret},
    }],
}]}]}]}
request = urllib.request.Request(
    "http://127.0.0.1:4318/v1/logs",
    data=json.dumps(payload).encode(),
    headers={"Content-Type": "application/json"},
)
with urllib.request.urlopen(request) as response:
    print(response.status)
```

`json.dumps` escapes the newline for transport; the receiver decodes it back into a newline in the string value. A literal backslash followed by `n` is a different input and deserves a separate test if your logger double-encodes messages.

After the exporter flushes, decode the output and assert:

```text
body: before **** after
private_key: ****
```

Check that no newline remains in the masked attribute and that `before` and `after` remain in the body. Merely checking that the exported record contains an asterisk is insufficient.

## Account for record boundaries

The processor transforms individual records. If a file receiver has already split the credential into four separate records, an expression requiring both delimiters cannot match across them. Inspect the input shape before modifying the regex. Where appropriate, configure the receiver's multiline assembly first, then test the assembled record through redaction.

Repeat the test with two secret blocks, CRLF line endings, an empty middle section, and a missing end delimiter. Decide explicitly what should happen to malformed or truncated inputs. For a field that must never be exported, deleting the whole field is more predictable than retaining an unmatched fragment.

Run the same fixtures with hashing if you use it: the contract becomes one digest for the complete value. A change from per-line hashes to a whole-value hash changes correlation results even when no plaintext remains. Keep the binary version and expected outputs together so an upgrade cannot silently change that behavior.
