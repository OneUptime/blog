# How to Keep Critical Events Out of Vector Sampling with an Explicit Exclusion Condition

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Vector, Logging, Observability

Description: Preserve critical and audit events through Vector's sample transform with a normalized exclusion policy, and test malformed severities alongside ordinary traffic.

---

A sampling policy intended for noisy application logs can accidentally remove error or audit records. Vector's `exclude` option provides a direct escape from the sampling decision: matching records pass through the transform.

“Exclude” here means exclude **from sampling**, not remove from the pipeline. This guide uses **Vector v0.63.0** and builds a small policy that keeps errors, explicit audit events, and records whose severity cannot be interpreted safely.

## Define the policy before the expression

This example treats `error`, `fatal`, and `panic` as critical. It also retains `.audit == true`, requiring a JSON boolean. Unknown or malformed severity is retained deliberately so schema problems do not silently hide evidence.

| Input | Policy |
| --- | --- |
| `level: "ERROR"` | Normalize and retain |
| `level: "info", audit: true` | Retain as an audit event |
| Missing, numeric, or unrecognized level | Retain as unknown |
| Recognized Trace, Debug, Info, or Warn without audit flag | Eligible for sampling |

If your system treats Warn as critical or uses names such as `warning` and `critical`, add those mappings explicitly. Do not assume a universal severity vocabulary across application libraries.

## Normalize, then exclude

Save this complete local configuration as `vector.yaml`:

```yaml
sources:
  fixture:
    type: stdin
    decoding:
      codec: json
transforms:
  classify:
    type: remap
    inputs: [fixture]
    source: |
      level = downcase(string(.level) ?? "")
      known = includes(["trace", "debug", "info", "warn", "error", "fatal", "panic"], level)
      .normalized_level = if known { level } else { "unknown" }
      .sampling_exempt = .audit == true || includes(["error", "fatal", "panic", "unknown"], .normalized_level)
  reduce_volume:
    type: sample
    inputs: [classify]
    ratio: 0.1
    sample_rate_key: vector_sample_ratio
    exclude:
      type: vrl
      source: .sampling_exempt == true
sinks:
  result:
    type: console
    inputs: [reduce_volume]
    encoding:
      codec: json
```

The [remap transform](https://vector.dev/docs/reference/configuration/transforms/remap/) evaluates the VRL classification before the sample transform sees the event. `string(.level) ?? ""` handles a missing or incorrectly typed field without aborting the classification. The original `level` remains available for investigation.

The explicit condition object follows the [sample exclusion reference](https://vector.dev/docs/reference/configuration/transforms/sample/#exclude). The `sampling_exempt` field makes the decision visible downstream, which is useful when explaining why actual retention exceeds 10%.

## Test critical, ordinary, and malformed records

With the pinned binary available as `vector`, generate a bounded fixture:

```bash
python3 - <<'PY' > input.jsonl
import json
critical = [
    {"id": "error", "level": "ERROR"},
    {"id": "fatal", "level": "fatal"},
    {"id": "audit", "level": "info", "audit": True},
    {"id": "missing"},
    {"id": "numeric", "level": 17},
    {"id": "unknown", "level": "unexpected-name"},
]
for event in critical:
    print(json.dumps(event))
for number in range(100):
    print(json.dumps({"id": f"normal-{number}", "level": "debug"}))
PY
vector --config vector.yaml --quiet < input.jsonl > output.jsonl
python3 - <<'PY'
import json
with open("output.jsonl") as stream:
    events = [json.loads(line) for line in stream]
exempt = {event["id"] for event in events if event["sampling_exempt"]}
assert exempt == {"error", "fatal", "audit", "missing", "numeric", "unknown"}
ordinary = [event for event in events if not event["sampling_exempt"]]
assert 0 < len(ordinary) < 100
print(f"exempt={len(exempt)} ordinary={len(ordinary)}")
PY
```

This verifies that every exemption category survives while ordinary traffic is reduced. It also catches an inverted condition, which would sample critical events and retain the noisy stream instead.

For an application schema using a different audit representation, extend the fixture. The string `"true"` is not the boolean `true`; a malformed marker on an otherwise recognized Debug event would not trigger this audit exemption.

## Interpret output metadata correctly

In [v0.63.0's sample implementation](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs), matching exclusions return before the normal sampling decision and sample-rate annotation. Exempt records therefore do not receive a new `vector_sample_ratio` field from this transform. If an earlier stage supplied that field, it can remain unchanged; do not infer this transform's decision solely from its presence.

Keep the explicit `sampling_exempt` marker if downstream analysis needs to distinguish retained categories. Track the unknown-severity population separately, since an upstream schema regression could otherwise turn almost the whole stream into exempt traffic.

## Preserve the intended boundary

An exclusion retains that event, not its entire transaction history. With `key_field` sampling, retaining an error can leave its earlier Debug records absent. If complete histories are required, select transactions with a policy designed for that requirement.

Also inspect the rest of the pipeline. A later filter, sampler, full buffer, or failed sink can still remove an exempt event. Verify critical IDs at the final destination during a controlled rollout. This configuration establishes a clear sampling exemption; delivery and retention remain separate things to measure.
