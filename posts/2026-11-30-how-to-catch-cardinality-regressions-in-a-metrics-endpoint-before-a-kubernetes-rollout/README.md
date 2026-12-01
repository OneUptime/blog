# How to Catch Cardinality Regressions in a Metrics Endpoint Before a Kubernetes Rollout

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Kubernetes, Observability

Description: Compare representative baseline and candidate metrics snapshots, enforce explicit cardinality budgets in CI, and verify the scrape path before promoting a Kubernetes release.

A readiness probe can pass while a new metrics label creates thousands of series. Catch that change by exercising the old and new application builds with the same workload, capturing their metrics endpoints, and making the comparison a release gate.

This workflow uses `promtool` 3.16.0 and conventional Prometheus text exposition. It measures the endpoint's exposed population; production target labels, relabeling, and replica counts need a second check.

## Make the comparison meaningful

A series is identified by its metric name and complete label set. Changing a label value creates another series even if the metric name stays the same. That is the foundation of the [Prometheus data model](https://prometheus.io/docs/concepts/data_model/).

Run baseline and candidate builds in isolated test Pods with the same feature flags, test data, and configuration. Replay a deterministic workload against each: successful requests, errors, multiple route templates, background jobs, and any tenant or resource dimensions the exporter observes. Use synthetic identifiers in sufficient numbers to expose accidental per-request labels.

Do not compare a busy production baseline with a freshly started candidate. Many clients create labeled metrics lazily, so an idle candidate can look smaller simply because its label combinations have never been exercised. Capture after equivalent warm-up and workload phases. Include a second phase that changes identifiers to detect continuously growing populations.

Forward each selected Pod's metrics port in separate terminals:

```bash
kubectl -n metrics-preflight port-forward pod/checkout-baseline 18080:9090
kubectl -n metrics-preflight port-forward pod/checkout-candidate 18081:9090
```

Replace the names and container port with your test deployment values. Select specific Pods so the two captures have known image revisions. [Kubernetes documents port-forward behavior](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/), including that the forwarding session ends when the selected Pod terminates.

## Capture and lint the responses

After running the workload, execute this in Bash:

```bash
set -euo pipefail
curl --fail --silent --show-error   -H 'Accept: text/plain; version=0.0.4'   http://127.0.0.1:18080/metrics > baseline.prom
curl --fail --silent --show-error   -H 'Accept: text/plain; version=0.0.4'   http://127.0.0.1:18081/metrics > candidate.prom
promtool check metrics --extended < baseline.prom > baseline.report
promtool check metrics --extended < candidate.prom > candidate.report
```

Keep the raw files and reports as CI artifacts, along with image digests and the workload revision. A failed HTTP request or lint check must fail the job before budget evaluation. Confirm the endpoint actually supports the requested format; this command does not analyze a protobuf native-histogram payload.

The [promtool command reference](https://prometheus.io/docs/prometheus/latest/command-line/promtool/#promtool-check-metrics) describes extended cardinality reporting. It does not supply your application's acceptable growth threshold. A report with twenty times more series can still exit successfully because the exposition is valid.

## Add an explicit budget gate

Save this as `check_budget.py`. These thresholds illustrate a policy; replace them with reviewed limits for your application.

```python
import sys
from pathlib import Path


def read_report(path):
    counts = {}
    for line in Path(path).read_text().splitlines():
        fields = line.split()
        if len(fields) == 3 and fields[1].isdigit():
            counts[fields[0]] = int(fields[1])
    if "Total" not in counts:
        raise ValueError(f"Missing total in {path}")
    return counts


baseline = read_report(sys.argv[1])
candidate = read_report(sys.argv[2])
errors = []
if candidate["Total"] > 15000:
    errors.append("endpoint exceeds 15000 series")
if "checkout_requests_total" not in candidate:
    errors.append("required request counter is missing")
for name, current in candidate.items():
    if name == "Total":
        continue
    previous = baseline.get(name)
    if previous is None:
        errors.append(f"{name}: new family requires review")
    elif current > previous + max(2, previous * 0.10):
        errors.append(f"{name}: {previous} -> {current}")
print("\n".join(errors) if errors else "Cardinality budget passed")
raise SystemExit(bool(errors))
```

Run it after both reports succeed:

```bash
python3 check_budget.py baseline.report candidate.report
```

In a local fixture, changing `checkout_requests_total` from two distinct route values to twenty produced report totals of 2 and 20. The gate exited with status 1 and printed `checkout_requests_total: 2 -> 20`. Comparing the baseline against itself passed. Both fixtures passed promtool linting, demonstrating why a separate budget is necessary.

Pin the promtool version because this script consumes its human-readable table. The [3.16.0 implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/main.go) counts histogram families using the first member's bucket count. Use this lightweight report for uniform, conventional families; use a real scrape and series inventory for heterogeneous bucket layouts or native histograms. It is also not a proof that every label identity is unique.

## Decide whether the rollout is affordable

Inspect the raw label changes when a family fails. A route that changed from `/orders/{id}` to `/orders/12345` calls for an instrumentation fix. An intentional new status dimension calls for a reviewed budget adjustment with the workload evidence attached. Do not automatically replace the baseline with every candidate.

Project the per-Pod increase across the expected peak replica count. An extra 400 series per Pod across 80 Pods means roughly 32,000 additional series when target labels keep Pods distinct. Include overlapping old and new replicas during rollout and monitoring replicas when calculating backend ingestion.

Finally, scrape the candidate with an isolated Prometheus using the intended target labels and metric relabeling. Require successful scrapes, expected required metrics, and acceptable post-relabel counts. The endpoint check cannot prove that Kubernetes discovery or production relabeling preserves the intended identity. This article's native validation covered the saved-text lint/report and budget checks; the Kubernetes forwarding and application workload steps require your own test environment.
