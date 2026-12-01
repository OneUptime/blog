# How to Sample All Logs for a Transaction Together with Vector key_field

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Vector, Logging, Observability

Description: Use a stable transaction identifier as Vector's sampling key, verify complete retained transactions, and handle missing identifiers without silently breaking log coherence.

---

Keeping every tenth log line often leaves you with disconnected fragments: a request starts, its database query disappears, and its completion survives. If the useful unit is a transaction, make that transaction's identifier the sampling key.

Vector's `sample` transform supports `key_field` for this purpose. The examples below are pinned to **Vector v0.63.0** and use `ratio`, which is supported by that release. They preserve groups of logs that actually reach the transform with the same key; they cannot recover logs dropped earlier.

## Use a stable identifier throughout the transaction

The [sample transform reference](https://vector.dev/docs/reference/configuration/transforms/sample/) describes hashing the configured field so related events receive the same sampling decision. A transaction ID or a consistently propagated trace ID is a better key than the message text, Pod name, or severity.

For example, these events should share one decision:

```jsonl
{"transaction_id":"tx-005","stage":"start"}
{"transaction_id":"tx-005","stage":"query"}
{"transaction_id":"tx-005","stage":"finish"}
```

Do not generate a new ID at each log statement. Normalize the identifier's representation before sampling, and ensure it has the same meaning across services. Reusing a constant such as `unknown` turns unrelated transactions into one shared sampling group.

## Build a local pipeline

Save this as `vector.yaml` in a scratch directory:

```yaml
sources:
  fixture:
    type: stdin
    decoding:
      codec: json
transforms:
  transactions:
    type: sample
    inputs: [fixture]
    ratio: 0.25
    key_field: transaction_id
sinks:
  result:
    type: console
    inputs: [transactions]
    encoding:
      codec: json
```

This uses Vector's [stdin source](https://vector.dev/docs/reference/configuration/sources/stdin/) and [console sink](https://vector.dev/docs/reference/configuration/sinks/console/) so the test needs no collector, credentials, or network destination. Run it with the pinned binary available as `vector`.

Generate 100 transactions with three events each:

```bash
python3 - <<'PY' > input.jsonl
import json
for number in range(100):
    for stage in ("start", "query", "finish"):
        print(json.dumps({"transaction_id": f"tx-{number:03d}", "stage": stage}))
PY
vector --config vector.yaml --quiet < input.jsonl > output.jsonl
```

Validate the grouping property instead of asserting that exactly 25 transactions survive:

```bash
python3 - <<'PY'
import json
from collections import defaultdict
seen = defaultdict(list)
with open("output.jsonl") as stream:
    for line in stream:
        event = json.loads(line)
        seen[event["transaction_id"]].append(event["stage"])
assert 0 < len(seen) < 100, "Expected a nonempty proper subset"
for transaction_id, stages in seen.items():
    assert sorted(stages) == ["finish", "query", "start"], (transaction_id, stages)
print(f"Retained {len(seen)} complete transactions")
PY
```

With this exact fixture and v0.63.0, the result is 23 complete transactions, or 69 records. The useful guarantee demonstrated here is consistency within each key, not an exact quota over a small set of identifiers. Capture the IDs as a regression fixture when upgrading Vector or changing the policy.

## Make missing keys visible

If `transaction_id` is absent, Vector falls back to event sampling. Those records no longer share a transaction decision. An empty string or explicit null is also not a useful identifier; do not assume all invalid values behave like an absent field.

Before enabling the transform in production, measure missing, empty, and malformed IDs in representative input. Route invalid-key records to a deliberate fallback path, or retain them while fixing propagation. Silently replacing every missing ID with one constant can produce an especially misleading all-or-none result.

The [v0.63.0 implementation](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs) hashes the field's string representation when present. This is why schema consistency matters. Its fallback path makes a decision per event rather than remembering an inferred transaction.

## Keep the policy consistent across the path

Use the same key and static policy where you expect the same transaction decision. Avoid changing ratios halfway through a transaction or mixing independently configured sampling stages. An exclusion rule that retains only the error record can intentionally break whole-transaction grouping; decide whether that is acceptable.

Do not substitute `group_by` for `key_field`. Grouping creates separate sampling state, whereas key-based sampling makes related records share a hash decision. The [pinned configuration source](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/config.rs) also rejects combining `key_field` with per-event `ratio_field` or `rate_field`, because varying a transaction's policy could break coherence.

Retained transactions may still be incomplete because of upstream loss, different pipeline routes, or downstream delivery failures. Verify those boundaries separately. Key-based sampling solves one specific problem: making the sampling decision consistent for records carrying the same transaction identifier.
