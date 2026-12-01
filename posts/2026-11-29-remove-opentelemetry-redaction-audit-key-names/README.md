# How to Remove Redaction Audit Key Names Before Logs Leave an Internal Collector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Remove redaction audit attributes at the egress boundary, distinguish summary suppression from cleanup, and verify that sensitive field names do not leave the Collector.

Redaction can remove a value while exposing its field name in an audit attribute. A key such as `internal_customer_acquisition_model` may be sensitive even when its value is gone. If detailed audit output is useful internally, remove it before exporting the record outside that boundary.

Collector Contrib v0.166.0 documents the generated `redaction.*` attributes in its [audit-trail reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/README.md). Test your deployed version because chained-processor audit behavior has changed over time.

## Identify what is being exported

With `summary: debug`, the processor can add names of removed, masked, and allowed keys. With `summary: info`, it generates counts. With `summary: silent`, it generates no new summary attributes.

For structured log bodies, body audit fields appear in the log record's attribute map. Do not search only inside the body. Also inspect resource and instrumentation-scope attributes, because the processor applies attribute rules at those levels.

A simple internal test policy is:

```yaml
processors:
  redaction/internal:
    allowed_keys: [message]
    blocked_values: ['SECRET_[A-Z]+']
    summary: debug
```

Send a synthetic record containing a `message` attribute and another attribute named `internal_account_name`. The latter is removed, but its name can remain in `redaction.redacted.keys`. A similar removed map-body key appears in `redaction.body.redacted.keys`.

## Do not confuse silence with removal

Adding this processor after the internal one does not necessarily remove the existing audit fields:

```yaml
processors:
  redaction/egress:
    allow_all_keys: true
    summary: silent
```

In v0.166.0, a silent processor treats existing audit attributes according to its ordinary key allow rules. With all keys allowed, they remain. A strict allow list can remove them, but that same list also affects your other attributes and map-body keys. The [implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go) distinguishes suppressing new bookkeeping from deleting existing data.

## Add explicit cleanup at egress

When the intent is to remove every `redaction.*` audit field, use the transform processor after the final redaction step:

```yaml
processors:
  transform/remove_redaction_audit:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - delete_matching_keys(log.attributes, "^redaction\\.")
          - delete_matching_keys(resource.attributes, "^redaction\\.")
          - delete_matching_keys(scope.attributes, "^redaction\\.")
```

`delete_matching_keys` operates on the map supplied as its first argument. Its [function reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#delete_matching_keys) documents key-pattern removal. The double backslash belongs to the OTTL string literal; it produces a literal-dot match in the regex.

Wire the processor into the actual pipeline:

```yaml
service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [redaction/internal, transform/remove_redaction_audit, batch]
      exporters: [otlphttp/egress]
```

This is a pipeline fragment: define the receiver, batch processor, and exporter for your deployment. Keep cleanup after all components that can recreate the audit fields. `error_mode: propagate` makes a transformation error fail the payload rather than silently forwarding it; monitor rejected telemetry and fix errors promptly.

## Verify the exported contract

Use a local file exporter at the egress position for a synthetic test. Confirm that the original sensitive fields are absent or masked, the useful `message` remains, and no attribute key beginning with `redaction.` survives at any of the three levels.

Test two runs: one without cleanup, proving the audit fields exist, and one with cleanup. This positive control prevents an empty fixture from passing a meaningless absence check. Include a structured body so body-audit attributes are exercised too.

Check copied fields as well. If an earlier transform serialized audit attributes into a JSON string or copied them into another namespace, deleting the original map keys cannot remove those copies. Trace the complete route from receiver to every exporter, including debug and secondary pipelines.

For production, use the least detailed summary that meets your operational needs. If internal auditing is unnecessary, selecting `summary: silent` at the source avoids generating names in the first place. Explicit egress cleanup remains useful when records can arrive with audit fields already attached by an upstream Collector.
