# How to Explain Why Vector Transaction Sampling Does Not Keep the Configured Percentage of Log Lines

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Vector, Logging, Observability

Description: Explain the difference between transaction retention and log-line retention in Vector key-based sampling, and measure the effect of uneven transaction sizes with a reproducible fixture.

---

A Vector pipeline samples by transaction ID with `ratio: 0.25`, yet one window retains almost all its log lines and another retains very few. That can be correct behavior: the sampler chooses transaction keys, while your dashboard counts records. Transactions do not necessarily produce equal numbers of records.

This guide uses **Vector v0.63.0**. The [sample transform documentation](https://vector.dev/docs/reference/configuration/transforms/sample/) explicitly notes that key-based sampling can produce a different overall event rate when key values are not uniformly distributed across events.

## Count the unit you actually select

Suppose ten transactions each emit one line, while one transaction emits 1,000 lines. Retaining or dropping the large transaction dramatically changes line volume. It changes the retained transaction count by just one.

For a window containing transactions indexed by `i`, let `n_i` be the number of input records for transaction `i`, and `keep_i` be either zero or one:

```text
transaction retention = sum(keep_i) / number_of_transactions
record retention      = sum(keep_i * n_i) / sum(n_i)
```

These fractions are equal only under particular size distributions or coincidental selections. Under suitable hash-distribution assumptions, a configured ratio can describe expected retention across a population; it does not impose an exact quota in each observed window. Large transactions make short-window record retention especially variable.

## Reproduce the difference with the same selected IDs

Save this complete local configuration as `vector.yaml`:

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

Run the pinned binary as `vector`. Generate 100 transaction IDs, with one transaction producing 1,001 records and the other 99 producing one each:

```bash
HEAVY_ID=tx-005 python3 - <<'PY' > input.jsonl
import json
import os
for number in range(100):
    transaction_id = f"tx-{number:03d}"
    count = 1001 if transaction_id == os.environ["HEAVY_ID"] else 1
    for sequence in range(count):
        print(json.dumps({"transaction_id": transaction_id, "sequence": sequence}))
PY
vector --config vector.yaml --quiet < input.jsonl > output.jsonl
```

Measure both denominators from the files:

```bash
python3 - <<'PY'
import json
from collections import Counter

def count(path):
    with open(path) as stream:
        return Counter(json.loads(line)["transaction_id"] for line in stream)

before = count("input.jsonl")
after = count("output.jsonl")
assert after.keys() <= before.keys()
assert all(after[key] == before[key] for key in after), "Partial transaction"
print(f"transactions: {len(after)}/{len(before)}")
print(f"records: {sum(after.values())}/{sum(before.values())}")
PY
```

With this fixture and v0.63.0, 23 of 100 transaction IDs survive. `tx-005` is among them, so 1,023 of 1,100 records survive: **93% of the lines**.

Repeat the generator with `HEAVY_ID=tx-000`, then rerun Vector and the counter script. The same 23 transaction IDs survive, but the heavy transaction is now outside the selected set. Only 23 of 1,100 lines survive: about **2.09%**.

Nothing changed in the configured ratio or the identifier set. Only the number of records attached to each key changed. The [pinned implementation](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs) makes the key decision from a hash; it does not adapt that decision to meet a byte or line budget.

## Rule out other explanations

Uneven transaction sizes are one cause, not a universal explanation for any count mismatch. Compare the same input population and time boundary, then inspect:

- Missing transaction IDs, which fall back to event sampling.
- Exclusion conditions, which retain matching events outside the ordinary sample decision.
- Multiple sampling stages or different ratios across replicas.
- Upstream and downstream filtering, retries, duplicate delivery, and storage rejection.
- Transactions spanning the start or end of the measurement window.

Do not compare distinct transaction IDs from a five-minute input window with output records from a differently delayed backend query. For a controlled test, use a bounded input fixture and wait for the pipeline to finish, as the stdin example does.

## Choose a policy for the actual requirement

If the goal is complete diagnostic histories for selected transactions, keep key-based sampling and monitor both transaction and record retention. Also monitor bytes, since line lengths can differ considerably.

If the goal is a strict bandwidth or storage cap, a transaction-selection ratio alone is insufficient. A cap requires a separate capacity policy, and dropping individual records to enforce it can break transaction completeness. Document that tradeoff instead of treating a line-count mismatch as a sampler bug.

Use the [v0.63.0 configuration reference](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/config.rs) when changing between `rate` and `ratio`. Do not assume equivalent-looking numeric settings preserve the same selected identifiers; retain and compare a regression fixture before changing the policy in production.
