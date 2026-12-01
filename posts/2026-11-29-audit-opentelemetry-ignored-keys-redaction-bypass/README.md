# How to Check Whether ignored_keys Lets Sensitive Log Attributes Bypass Every Redaction Rule

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Expose ignored_keys and ignored_key_patterns bypasses with synthetic log attributes, then choose between retaining, masking, and removing each field.

`ignored_keys` means the redaction processor leaves a field alone. It does not mean the field skips only an allow-list check while still receiving value masking. A sensitive field on this list can pass through unchanged even when its key and value match blocking rules.

Audit this with a canary before changing production configuration. The examples target Collector Contrib v0.166.0 and follow its [documented ignored-key behavior](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/README.md).

## Reproduce all three outcomes

Start with this processor fragment:

```yaml
processors:
  redaction:
    allowed_keys: [message]
    ignored_keys: [authorization]
    blocked_key_patterns: ['^authorization$']
    blocked_values: ['SECRET_[A-Z]+']
    summary: silent
```

Send two synthetic log attributes through a local logs pipeline:

```json
{
  "resourceLogs": [{
    "scopeLogs": [{
      "logRecords": [{
        "body": {"stringValue": "normal"},
        "attributes": [
          {"key": "authorization", "value": {"stringValue": "SECRET_ALPHA"}},
          {"key": "message", "value": {"stringValue": "SECRET_BETA"}}
        ]
      }]
    }]
  }]
}
```

A file exporter placed after redaction should show `authorization=SECRET_ALPHA` and `message=****`. The ignored attribute survives even though it is absent from `allowed_keys` and matches `blocked_key_patterns`.

Remove `ignored_keys` and replay the input. Now `authorization` disappears because the key is not allowed. Finally, add `authorization` to `allowed_keys`; it survives as `****` because the blocking rule can now process it.

| Policy for `authorization` | Exported result |
| --- | --- |
| Ignored | Original `SECRET_ALPHA` |
| Neither ignored nor allowed | Attribute removed |
| Allowed and blocked by key | Value replaced with `****` |

Check the whole output record and its count after each change. A record that was never exported is not a successful masking test.

## Understand the early exit

For ordinary attributes, the relevant [processing order](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go) is:

```mermaid
flowchart TD
    A[Attribute] --> B{Ignored key?}
    B -->|Yes| C[Keep unchanged]
    B -->|No| D{Key allowed?}
    D -->|No| E[Remove attribute]
    D -->|Yes| F[Check allowed values and masking rules]
```

This also explains why adding more `blocked_values` cannot repair an ignored-key leak. Those expressions never see the ignored value. The audit-summary attributes owned by the processor have separate handling; test those independently if you need to strip them at egress.

## Review patterns as well as exact keys

`ignored_key_patterns` creates the same bypass for matching names. A broad expression such as `^safe_` relies on every producer using that prefix correctly. If an application starts emitting `safe_debug_payload` with a credential inside, the naming convention has become a data-exfiltration path.

Search the effective configuration for both ignored-key settings. Include merged fragments, environment-specific overrides, and every redaction processor instance. Record why each exception exists and which producer controls the corresponding value.

Keep keys in `allowed_keys` when they should survive but still undergo redaction. Reserve ignored keys for values whose bypass is deliberate. The [configuration definitions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/config.go) distinguish these two mechanisms.

## Test structured parents

In a structured log body, ignoring a parent map key can preserve everything underneath it. For example, ignoring `context` lets this subtree pass unchanged:

```json
{"context":{"token":"SECRET_ALPHA"},"message":"SECRET_BETA"}
```

With value blocking enabled, `message` becomes `****` while the token under `context` remains. The recursive walk stops at that ignored parent. Add nested maps and arrays to your fixture if your application places request details under a common envelope.

After narrowing the exceptions, replay a small sanitized sample of representative events and check the fields developers need for troubleshooting. Removing every attribute may hide the canary, but also remove the route, event type, or error code needed during an incident. The intended policy should state which fields disappear, which are masked, and which are explicitly trusted to pass unchanged.
