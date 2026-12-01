# How to Detect Partial Log Redaction Caused by Overlapping blocked_values Patterns

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Reproduce partial masking from overlapping blocked_values patterns, check version-specific ordering, and assert that sensitive suffixes disappear.

Two correct regular expressions can produce an incomplete redaction when they run one after another. The first replacement changes the string that the second expression receives. A log can therefore contain a mask and still expose part of the original identifier.

Start with a synthetic value and the exact Collector version you deploy. Collector Contrib v0.166.0 applies `blocked_values` in configuration order. The older [ordering issue](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49858) is closed; do not assume its description still represents your binary.

## Reproduce the overlap

Consider these processor settings:

```yaml
processors:
  redaction:
    allow_all_keys: true
    blocked_values:
      - 'SECRET'
      - 'SECRET_[A-Z]+'
    summary: silent
```

For `SECRET_ALPHA`, the first rule produces `****_ALPHA`. The second rule cannot find `SECRET_` anymore, so `_ALPHA` survives. Both expressions match the original input when tested separately. The problem appears only when you test the whole sequence.

The [processor implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go) passes each modified string into the next pattern. Its replacement uses Go's [regular-expression implementation](https://pkg.go.dev/regexp#Regexp.ReplaceAllStringFunc).

## Capture the actual output

Use this complete local pipeline, with the processor above inserted under `processors`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
processors:
  redaction:
    allow_all_keys: true
    blocked_values: ['SECRET', 'SECRET_[A-Z]+']
    summary: silent
exporters:
  file:
    path: ./overlap-output.json
    flush_interval: 100ms
service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [redaction]
      exporters: [file]
```

Run the Collector, then send a record with the canary in both locations:

```bash
curl --fail-with-body http://127.0.0.1:4318/v1/logs \
  -H 'Content-Type: application/json' \
  --data-binary '{"resourceLogs":[{"scopeLogs":[{"logRecords":[{
    "body":{"stringValue":"SECRET_ALPHA"},
    "attributes":[{"key":"message","value":{"stringValue":"SECRET_ALPHA"}}]
  }]}]}]}'
```

Allow the file to flush and stop the process. Inspect the `body` and `message` attribute in every exported log record. With the ordering shown, both contain `****_ALPHA` in v0.166.0.

An HTTP success code confirms receipt. It does not establish that your privacy policy succeeded.

## Apply the broader match first

Reverse the rules:

```yaml
processors:
  redaction:
    allow_all_keys: true
    blocked_values:
      - 'SECRET_[A-Z]+'
      - 'SECRET'
    summary: silent
```

Repeat the same request in a fresh run. The expected value in both locations is now exactly `****`. Check the whole expected output, not just the absence of `SECRET`. The latter assertion would also accept the leaking `****_ALPHA` result.

For real policies, prefer a rule that captures the entire sensitive token. Where a field is always sensitive, removing it or masking by its exact key is easier to reason about than several overlapping value expressions. Avoid expanding a broad rule until it destroys useful error messages or routing information; include harmless examples in the same test corpus.

## Turn the incident into a regression test

Add cases where a short rule matches the beginning, middle, and end of a longer token. Include two secrets in one field, punctuation around the secret, repeated values, and a harmless string that shares the same prefix.

For each case, record the original synthetic value, expected sanitized value, and the order of the configured patterns. Test the policy as a whole after every edit. Adding a new expression near the top can alter the behavior of rules that have worked for months.

If an older deployment produces different results across records or restarts, retain its version and a minimal reproduction. Compare it with a supported version using the same fixture. Merely rearranging YAML is insufficient if the older implementation does not preserve list order.

Also inspect `allowed_values` and ignored keys before attributing every leak to overlap. Those settings can bypass masking entirely. A reliable regression test separates these causes: first test ordered blocking with no exceptions, then add each exception and verify the intended output again.
