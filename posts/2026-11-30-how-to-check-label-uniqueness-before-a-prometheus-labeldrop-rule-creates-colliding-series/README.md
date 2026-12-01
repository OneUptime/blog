# How to Check Label Uniqueness Before a Prometheus labeldrop Rule Creates Colliding Series

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Observability, Python

Description: Project complete Prometheus series identities through a proposed labeldrop rule, detect collisions before rollout, and distinguish label removal from aggregation.

Removing `pod_uid` looks harmless when `pod` still identifies every workload. Removing it is dangerous when it is the only label separating two counters. A `labeldrop` rule deletes label names; it does not add the values of samples that become identical.

The [Prometheus configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#relabel_config) explicitly requires preserving uniqueness after `labeldrop` or `labelkeep`. Make that requirement executable before applying the rule.

## Define the exact proposed transformation

Suppose you intend to append this rule to an existing scrape job:

```yaml
metric_relabel_configs:
  - action: labeldrop
    regex: 'pod_uid|container_id'
```

The regex matches label names and is anchored at both ends, so this removes exactly those two names. It runs for all scraped metrics in that job. The [version 3.16.0 relabel implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/model/relabel/relabel.go) iterates over label names and deletes matches; there is no aggregation step.

These two samples become the same series if all other final labels are equal:

```text
checkout_requests_total{route="/pay",pod_uid="a"} 3
checkout_requests_total{route="/pay",pod_uid="b"} 8
```

A desired result of 11 requires aggregation at a suitable stage, such as instrumentation that maintains an aggregate counter. Relabeling cannot produce it.

## Collect complete identities before changing the job

Use a representative population from the currently working scrape configuration. Include peak resource counts, all relevant exporters, and rolling-restart overlap. A quiet single-Pod sample cannot establish safety for a fleet.

For a bounded inventory, request series from the existing Prometheus HTTP API:

```bash
curl --fail --silent --show-error --get \
  'http://127.0.0.1:9090/api/v1/series' \
  --data-urlencode 'match[]={job="checkout"}' \
  --data-urlencode 'start=2026-11-29T00:00:00Z' \
  --data-urlencode 'end=2026-11-30T00:00:00Z' \
  > series.json
```

Replace the timestamps with your observed workload window. Choose a selector covering every affected scraped metric family. Preserve `__name__`, `job`, `instance`, and all other labels in the response. Comparing only `route` and `pod_uid` loses distinctions that may prevent collisions; dropping `__name__` falsely merges different metric names.

The [series API documentation](https://prometheus.io/docs/prometheus/latest/querying/api/#finding-series-by-label-matchers) cautions that returned metadata may include series without samples in the requested interval. Treat this historical inventory as conservative: it identifies identities that could collapse, but does not prove simultaneous conflicting samples. Investigate flagged identities against actual scrape snapshots.

Existing stored labels are appropriate here because the proposed rule is appended after the existing metric relabeling chain. If you reorder rules, change `honor_labels`, alter target labels, or replace earlier transformations, reproduce the complete proposed pipeline in an isolated Prometheus instead. Previously dropped series cannot be recovered from this inventory.

## Reject collisions with a small projection check

Save the following as `check_uniqueness.py`. The fixed set mirrors this particular two-name rule; it is deliberately not a general relabeling engine.

```python
import json
import sys
from collections import defaultdict

payload = json.load(open(sys.argv[1]))
if payload.get("status") != "success" or payload.get("warnings"):
    raise SystemExit("Inventory failed or returned warnings")
series = payload["data"]
if not series:
    raise SystemExit("Empty inventory cannot establish uniqueness")

drop = {"pod_uid", "container_id"}
groups = defaultdict(set)
for labels in series:
    if "__name__" not in labels:
        raise SystemExit("Missing metric name")
    original = tuple(sorted((k, v) for k, v in labels.items() if v != ""))
    projected = tuple((k, v) for k, v in original if k not in drop)
    groups[projected].add(original)

collisions = 0
for projected, originals in sorted(groups.items()):
    if len(originals) > 1:
        collisions += 1
        print("COLLISION", json.dumps(dict(projected), sort_keys=True))
        for original in sorted(originals):
            print("  FROM", json.dumps(dict(original), sort_keys=True))
print(f"{collisions} colliding identities")
raise SystemExit(bool(collisions))
```

Execute it with:

```bash
python3 check_uniqueness.py series.json
```

Sorting handles arbitrary JSON label order. Sets prevent repeated inventory entries from creating false collisions. Empty label values are normalized away because Prometheus treats an empty label like an absent label, as documented in its [data model](https://prometheus.io/docs/concepts/data_model/).

For the two counters above, add the same `job` and `instance` to both input dictionaries. The checker reports one collision and exits with status 1. Changing the second `instance` to a different target makes that pair distinct. Changing the metric name also keeps it distinct; those samples are different metrics even when every ordinary label matches.

## Verify runtime behavior without trusting only up

The checker was tested locally with colliding identities, distinct instances, distinct metric names, repeated entries, and an empty inventory. The proposed rule also passed `promtool check config` using Prometheus 3.16.0.

A native 3.16.0 scrape of the two-counter fixture demonstrated a subtle failure: `up` remained 1, both pre- and post-relabel sample counts were 2, and the stored counter value was 3, not 11. This illustrates why a healthy target and unchanged sample counts are insufficient evidence of a safe `labeldrop` rule. Do not rely on which value happens to survive.

Inspect warnings and final stored labels in a disposable scrape before rollout. Remove generated scrape metrics and recording-rule outputs from any inventory findings; metric relabeling does not apply to those outputs. If a collision is real, preserve a distinguishing label or change the instrumentation. A recording rule can provide an aggregated query result, but it does not remove the original ingestion cost. Approve label removal only when the representative final identities remain distinct and the resulting metric still means what its consumers expect.
