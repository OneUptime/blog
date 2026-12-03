# How to Write Multi-Window Burn-Rate PromQL Without Vector-Matching Bugs

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, SLO, Alerting, Recording Rules, SRE

Description: Fix silent alert drops, duplicate pages, and many-to-many errors in multi-window SLO burn-rate PromQL rules, verified locally with promtool v3.16.0.

Your multi-window SLO burn-rate rules pass `promtool check rules` with `SUCCESS`, Prometheus reloads without errors, and your error-rate graph looks fine. Then a real 20x burn-rate outage hits production: 1% HTTP `500` responses plus 1% HTTP `503` responses on `checkout`. Nobody gets paged. Or worse, Prometheus starts logging `many-to-many matching not allowed`, or Alertmanager opens two incidents for the exact same service.

This happens because textbook burn-rate examples in [Chapter 5 of the Google SRE Workbook](https://sre.google/workbook/alerting-on-slos/) use idealized single-label counters (`slo_errors`, `slo_requests`) grouped only `by (job)`. Real services emit multi-dimensional metrics such as `http_requests_total{cluster, namespace, service, pod, status, method}`. Every `/`, `>`, `and`, and `or` in a multi-window alert performs [PromQL vector matching](https://prometheus.io/docs/prometheus/latest/querying/operators/#vector-matching), and `promtool check rules` only checks YAML structure and syntax. It never checks whether your live label sets actually match.

If you need to derive the right multipliers for your compliance window (`14.4x`, `6x`, `3x`, `1x`, or custom 7-day and 28-day targets), see [How to Derive SLO Burn-Rate Thresholds from Error-Budget Spend](https://oneuptime.com/blog/post/2026-12-03-derive-slo-burn-rate-thresholds/view). Here, we focus on the five PromQL vector-matching bugs that break multi-window burn-rate rules in production, reproduce each one with `prom/prometheus:v3.16.0` (`promtool v3.16.0`), and replace them with a tested rule set.

## The Five Vector-Matching Bugs in Multi-Window Burn-Rate Rules

Every multi-window burn-rate pipeline has three layers: rate recording rules, error-ratio recording rules, and the multi-window alerting expression. Vector-matching bugs can creep in at every handoff.

```mermaid
flowchart TD
    M["Raw Counter: http_requests_total"] --> L1E["Layer 1: Error Rate (status=~'5..')"]
    M --> L1T["Layer 1: Total Rate (all statuses)"]
    L1E --> DIV["Division: errors / total"]
    L1T --> DIV
    DIV --> B1["Bug 1: status left on numerator (drop, crash, or split burn)"]
    DIV --> B2["Bug 2: 0-error series missing or 'or vector(0)' drops labels"]
    DIV --> L2["Layer 2: Multi-Window Ratios (5m, 30m, 1h, 6h)"]
    L2 --> AND["Short and Long Window Intersection: 'and'"]
    AND --> B3["Bug 3: window label drift or asymmetric group_left"]
    AND --> OR["Fast and Slow Burn Union: 'or' + Volume Gate"]
    OR --> B4["Bug 4: mismatched labels duplicate alerts or flip fingerprint"]
    OR --> B5["Bug 5: 'and' binds tighter than 'or' without outer parens"]
    OR --> AM["Alertmanager to OneUptime Incident"]
```

All five failure modes pass `promtool check rules` cleanly. Here is how they show up at runtime:

| Failure Mode | Operator | `promtool check rules` | Runtime Symptom | Root Cause | Fix |
| --- | --- | --- | --- | --- | --- |
| Unstripped `status` / `code` on numerator | `/` | `SUCCESS` | Silent drop, crash on 2nd status code, or undercounted burn | Numerator keeps `status` while denominator aggregates it away | Aggregate both sides with identical `sum by (...)` before `/` |
| Missing 0-error series / `or vector(0)` | `/` and `or` | `SUCCESS` | Healthy services disappear or leak unlabeled `{}` = `0` | `vector(0)` has an empty label set `{}` that cannot match labeled series | Use `(errors or on (...) (0 * total)) / on (...) (total > 0)` |
| Short vs long window label drift | `and` and `>` | `SUCCESS` | Alert silently never fires | Static `window` label or asymmetric `group_left` breaks exact label match | Keep one canonical label set; encode windows in metric names |
| Different branch labels across `or` | `or` | `SUCCESS` | Duplicate alerts or fingerprint flip during downgrade | Left and right `or` branches carry different labels (`window="1h"` vs `"6h"`) | Strip per-window labels completely and use `or on (...)` |
| Missing outer parentheses with volume gate | `or` then `and` | `SUCCESS` | Low-traffic services still page on the fast-burn branch | PromQL gives `and` higher precedence than `or` | Wrap `(fast_branch or on (...) slow_branch) and on (...) (gate)` |

To reproduce every failure and fix cleanly, we use a four-service fixture for a 30-day 99.9% availability SLO (error budget `0.001`, fast-burn threshold `14.4 * 0.001 = 0.0144`, slow-burn threshold `6 * 0.001 = 0.006`):

- `checkout`: 100 req/s total, with 1% HTTP `500` and 1% HTTP `503` (2.0% total = 20x burn; must fire one page).
- `payments`: 100 req/s total, 0 errors (no `status=~"5.."` counter series exists yet; ratio should record `0`).
- `legacy-billing`: 0 req/s total (idle service; ratio must be absent, not `NaN` and not a fake `0`).
- `tiny-api`: 4 req/min (240 req/hr, below a 1,000 req/hr volume gate), 25% error rate (must be suppressed by the gate).

## Bug 1: Leaving `status` or `code` on the Error Numerator

By default, binary arithmetic operators like `/` perform [one-to-one vector matching](https://prometheus.io/docs/prometheus/latest/querying/operators/#one-to-one-vector-matches): Prometheus pairs a series on the left with a series on the right only if their label sets match identically (ignoring `__name__`).

Engineers hit three escalating versions of this bug when computing an error ratio:

```yaml
# Bug 1A: status remains on the numerator -> default / drops every series silently
- record: slo_bug1a:http_errors:ratio_rate5m
  expr: |
    sum by (cluster, namespace, service, status) (rate(http_requests_total{status=~"5.."}[5m]))
    /
    sum by (cluster, namespace, service) (rate(http_requests_total[5m]))

# Bug 1B: adding ignoring(status) crashes as soon as two 5xx codes occur (500 + 503)
- record: slo_bug1b:http_errors:ratio_rate5m
  expr: |
    sum by (cluster, namespace, service, status) (rate(http_requests_total{status=~"5.."}[5m]))
    / ignoring (status)
    sum by (cluster, namespace, service) (rate(http_requests_total[5m]))

# Bug 1C: adding group_left stops the crash, but splits burn rate per status code!
- record: slo_bug1c:http_errors:ratio_rate5m
  expr: |
    sum by (cluster, namespace, service, status) (rate(http_requests_total{status=~"5.."}[5m]))
    / ignoring (status) group_left
    sum by (cluster, namespace, service) (rate(http_requests_total[5m]))
```

Wrap those three rules in a rule group and run `promtool check rules`, and every one of them passes validation:

```text
Checking /work/bug1_rules.yml
  SUCCESS: 3 rules found
```

At evaluation time against our fixture in `promtool v3.16.0`, here is what each variant actually does:

- **Bug 1A (silent drop)**: The left side has `{cluster, namespace, service, status}` and the right side has `{cluster, namespace, service}`. Nothing matches. The recording rule emits zero samples, and the alert never fires during a 20x burn outage.
- **Bug 1B (runtime crash when a second error code appears)**: While `checkout` only returns `500`, `/ ignoring (status)` appears to work because each `{cluster, namespace, service}` group has one left-hand series. The instant `503` also occurs, Prometheus fails the entire rule evaluation:

```text
Processing test file: /work/bug1_test.yml
FAILED:
    rule: slo_bug1b:http_errors:ratio_rate5m, time: 1m0s, err: multiple matches for labels: many-to-one matching must be explicit (group_left/group_right)
```

If neither side is aggregated (for example, `rate(http_requests_total{status=~"5.."}[5m]) / on (cluster, namespace, service) group_left rate(http_requests_total[5m])`), the denominator also has multiple series (`status="200"`, `status="500"`, `status="503"`) per match group, producing the classic many-to-many error:

```text
Processing test file: /work/many_to_many_test.yml
FAILED:
    rule: slo_bug_m2m:http_errors:ratio_rate5m, time: 1m0s, err: found duplicate series for the match group {cluster="prod-us-east", namespace="commerce", service="checkout"} on the right hand-side of the operation: [{cluster="prod-us-east", namespace="commerce", service="checkout", status="200"}, {cluster="prod-us-east", namespace="commerce", service="checkout", status="500"}];many-to-many matching not allowed: matching labels must be unique on one side
```

- **Bug 1C (the most dangerous "fix")**: Adding `/ ignoring (status) group_left` silences the error, so teams ship it to production. Because `status` is still present on the numerator, Prometheus computes one ratio for `status="500"` (`0.01`, or 1.0%) and a separate ratio for `status="503"` (`0.01`, or 1.0%). Neither crosses the `14.4x` threshold (`0.0144`), even though the service is burning 20x its error budget. The fast-burn page silently never fires.

**The fix:** Choose one canonical SLO label key, such as `(cluster, namespace, service)`, and aggregate both numerator and denominator to that exact key before dividing. Never leave `status`, `code`, `method`, or `pod` on the numerator of a service-level burn-rate ratio.

## Bug 2: Missing Error Series (Zero Errors vs Zero Traffic) and the `or vector(0)` Trap

When `payments` serves 100 req/s and has emitted zero `5xx` responses since pod startup, Prometheus has no time series matching `http_requests_total{service="payments", status=~"5.."}`. Dividing `errors / total` produces no series for `payments`. That makes a healthy service look identical to `legacy-billing`, which has zero traffic.

A frequent reaction is to insert `or vector(0)`:

```promql
# Bug 2A: vector(0) has an empty label set {}, so / still drops payments
(
  sum by (cluster, namespace, service) (rate(http_requests_total{status=~"5.."}[5m]))
  or vector(0)
)
/
sum by (cluster, namespace, service) (rate(http_requests_total[5m]))
```

```promql
# Bug 2B: always leaks a phantom unlabeled {} = 0 series, still omits payments,
# and emits {} = 0 even when all traffic stops (or alongside NaN on 0 / 0)
(
  sum by (cluster, namespace, service) (rate(http_requests_total{status=~"5.."}[5m]))
  /
  sum by (cluster, namespace, service) (rate(http_requests_total[5m]))
)
or vector(0)
```

In PromQL, `vector(0)` creates a single sample with an empty label set `{}`. In Bug 2A, `{}` cannot match `{cluster="prod-us-east", namespace="commerce", service="payments"}` across `/`, so `payments` still disappears. In Bug 2B, because every series on the left carries `{cluster, namespace, service}` and `or` keeps any right-hand element whose label set is absent from the left-hand side, Prometheus always emits an unlabeled `{}` = `0` series into your recording rule and still omits `payments`. If all traffic stops with no error series, it emits only that fake `{}` = `0`; if an idle service still has a `5xx` counter at rate `0`, `0 / 0` emits `NaN` for the service alongside the phantom `{}` = `0`.

Instead, synthesize the zero fallback from the denominator itself so it inherits every active service's exact label set, and filter the denominator with `> 0` so idle services emit no series:

```promql
(
  slo:http_errors:rate5m
  or on (cluster, namespace, service)
  (0 * slo:http_requests:rate5m)
)
/ on (cluster, namespace, service)
(slo:http_requests:rate5m > 0)
```

Here is how every approach behaves across our four-service fixture (verified in `promtool v3.16.0`):

| Pattern | `checkout` (2% errors) | `payments` (0 errors, 100 req/s) | `legacy-billing` (0 req/s) | Extra `{}` Series? |
| --- | --- | --- | --- | --- |
| `errors / total` (no fallback) | `0.02` | Absent (wrong) | Absent (`NaN` if a `5xx` series exists) | No |
| `(errors or vector(0)) / total` | `0.02` | Absent (wrong) | Absent (`NaN` if a `5xx` series exists) | No |
| `(errors / total) or vector(0)` | `0.02` | Absent (wrong) | Absent (`NaN` if `5xx` exists; only `{}` = `0` if all idle) | Yes (`{}` = `0`) |
| `(errors or on (...) (0 * total)) / on (...) (total > 0)` | `0.02` | `0` (correct) | Absent (correct, never `NaN`) | No |
| `errors / on (...) fill_left(0) (total > 0)` (experimental) | `0.02` | `0` (correct) | Absent (correct, never `NaN`) | No |

Notice the last row: Prometheus 3.x introduced experimental [binary operator fill modifiers](https://prometheus.io/docs/prometheus/latest/querying/operators/#filling-in-missing-matches) (`fill_left(0)`). We verified `fill_left(0)` in `prom/prometheus:v3.16.0`: it produces the exact same clean output when you pass `--enable-feature=promql-binop-fill-modifiers`, but without that feature flag `promtool check rules` rejects it:

```text
could not parse expression: 1:1: parse error: binop fill modifiers are experimental and not enabled
```

For rules that must work across any Prometheus version without feature flags, stick to `(errors or on (...) (0 * total)) / on (...) (total > 0)`.

## Bug 3: Label Drift Between Short and Long Windows Breaking `and`

In PromQL, [logical/set binary operators](https://prometheus.io/docs/prometheus/latest/querying/operators/#logicalset-binary-operators) (`and`, `or`, `unless`) operate strictly on label-set membership. `vector1 and vector2` keeps elements from `vector1` only if `vector2` contains an element with the exact same label set.

Two very common patterns introduce silent label drift between windows:

1. **Static `window` labels on recording rules:** Teams add `labels: { window: "1h" }` to the 1-hour rule and `labels: { window: "5m" }` to the 5-minute rule so dashboards can plot them together. When the alert runs `ratio_rate1h > 0.0144 and ratio_rate5m > 0.0144`, `window="1h"` never equals `window="5m"`. The intersection is always empty, and the alert never fires.
2. **Asymmetric `group_left` on per-service SLO target metrics:** Suppose each service stores its target in `slo_objective_ratio{cluster, namespace, service, team}`. Because `slo_objective_ratio` carries an extra `team` label, a bare `ratio_rate1h > (14.4 * (1 - slo_objective_ratio))` silently drops every series unless you specify `on (cluster, namespace, service)` (or `ignoring (team)`). If you also add `group_left (team)` on the `1h` branch to attach the owning team label to the alert, but only write `> on (cluster, namespace, service)` on the `5m` branch, a plain `and` drops the alert because the left side carries `team` and the right side does not.

```mermaid
flowchart LR
    subgraph Broken["Broken: Static window labels + plain 'and'"]
        A1["ratio_rate1h {service='checkout', window='1h'}"] --> J1["and"]
        A2["ratio_rate5m {service='checkout', window='5m'}"] --> J1
        J1 --> R1["Empty vector: window values differ (silent drop)"]
    end
    subgraph Fixed["Fixed: Canonical key + explicit 'on'"]
        B1["ratio_rate1h {cluster, namespace, service}"] --> J2["and on (cluster, namespace, service)"]
        B2["ratio_rate5m {cluster, namespace, service}"] --> J2
        J2 --> R2["1 matching series: {cluster, namespace, service}"]
    end
```

If you join per-service SLO target metrics with routing metadata like `team`, put `group_left (team)` on the left-hand side of `and` (remember `and` preserves the left-hand label set) and make the matching key explicit on every operator:

```promql
(
  slo:http_errors_per_request:ratio_rate1h
  > on (cluster, namespace, service) group_left (team)
  (14.4 * (1 - slo_objective_ratio))
)
and on (cluster, namespace, service)
(
  slo:http_errors_per_request:ratio_rate5m
  > on (cluster, namespace, service)
  (14.4 * (1 - slo_objective_ratio))
)
```

In our `promtool v3.16.0` verification, the broken versions without explicit `on (...)` and `group_left (team)` emitted zero alerts for `checkout` (99.9% SLO, 2% errors), while the fixed expression fired cleanly with `team="checkout-core"` and kept `search` (99.5% SLO, 2% errors) quiet.

## Bug 4: Duplicate Alerts and Fingerprint Flips Across `or`

Suppose a team catches Bug 3 and patches the `and` clauses with `and ignoring (window)`, leaving `window="1h"` on the fast-burn rule and `window="6h"` on the slow-burn rule:

```promql
# Bug 4: plain `or` sees window="1h" != window="6h" and fires TWO alerts for one outage
(
  slo_bug3:http_errors:ratio_rate1h > (14.4 * 0.001)
  and ignoring (window)
  slo_bug3:http_errors:ratio_rate5m > (14.4 * 0.001)
)
or
(
  slo_bug3:http_errors:ratio_rate6h > (6 * 0.001)
  and ignoring (window)
  slo_bug3:http_errors:ratio_rate30m > (6 * 0.001)
)
```

Because `and` carries over the left-hand label set, the fast-burn branch emits `{..., service="checkout", window="1h"}` and the slow-burn branch emits `{..., service="checkout", window="6h"}`. When `checkout` hits 20x burn, both branches are true. Plain `or` treats them as two different label sets and fires **two simultaneous page alerts** for the same service.

Even if you replace plain `or` with `or on (cluster, namespace, service)`, you only fix the simultaneous duplicate. We reproduced what happens next in `promtool v3.16.0`: when `checkout` improves from 20x burn (2.0%) down to 8x burn (0.8%), the `5m` short window drops below `14.4x` while the `6h`/`30m` branch stays above `6x`. The winning branch switches from left to right, and the alert's label flips from `window="1h"` to `window="6h"`.

```mermaid
sequenceDiagram
    participant P as Prometheus Rule Eval
    participant AM as Alertmanager
    participant OU as OneUptime Incident
    Note over P: Buggy rules with window label and "or on (...)"
    P->>AM: Firing service=checkout window=1h (fp A1)
    AM->>OU: Webhook firing (fp A1) opens Incident 1 and pages
    Note over P: Burn drops 20x to 8x (1h/5m clears, 6h/30m active)
    P->>AM: Resolved window=1h (fp A1) + Firing window=6h (fp B2)
    AM->>OU: Auto-resolves Incident 1, opens Incident 2 and pages again
    Note over P: Fixed rules (no window label, canonical key)
    P->>AM: Firing service=checkout (fp C3) across 20x to 8x
    AM->>OU: Single continuous Incident 1 until short windows clear
```

Why does that matter operationally? Alertmanager computes each alert's `fingerprint` by hashing its full label set. In the [OneUptime Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager), an Incoming Request monitor groups incidents by `requestBody.alerts[*].fingerprint` and auto-resolves them when `requestBody.alerts[*].status` turns `resolved`. Flipping a label from `window="1h"` to `window="6h"` changes the fingerprint, which auto-resolves the active incident and pages your on-call engineer all over again with a duplicate incident.

**The fix:** Follow [Prometheus recording rule naming conventions](https://prometheus.io/docs/practices/rules/) and encode the window in the metric name (`:ratio_rate5m`, `:ratio_rate30m`, `:ratio_rate1h`, `:ratio_rate6h`), never in a label. Then every branch emits the exact same canonical label set `{cluster, namespace, service}` and keeps one stable fingerprint from start to recovery.

## Bug 5: `and` / `or` Precedence Traps with a Low-Traffic Volume Gate

Low-traffic services often need a minimum-volume gate so a single failed request does not wake on-call, as explained in [How to Keep Low-Traffic Burn-Rate Alerts from Paging on a Single Failed Request](https://oneuptime.com/blog/post/2026-08-29-how-to-keep-low-traffic-burn-rate-alerts-from-paging-on-a-single-failed-request/view). Watch what happens if you append that gate without outer parentheses around the `or`:

```promql
# Bug 5: `and` has higher precedence than `or` -> fast-burn branch bypasses the volume gate!
(
  slo:http_errors_per_request:ratio_rate1h > (14.4 * 0.001)
  and on (cluster, namespace, service)
  slo:http_errors_per_request:ratio_rate5m > (14.4 * 0.001)
)
or
(
  slo:http_errors_per_request:ratio_rate6h > (6 * 0.001)
  and on (cluster, namespace, service)
  slo:http_errors_per_request:ratio_rate30m > (6 * 0.001)
)
and on (cluster, namespace, service)
(
  sum by (cluster, namespace, service) (increase(http_requests_total[1h])) >= 1000
)
```

According to [PromQL binary operator precedence](https://prometheus.io/docs/prometheus/latest/querying/operators/#binary-operator-precedence), `and` and `unless` bind tighter than `or`. Prometheus parses `A or B and C` as `A or (B and C)`. In our `promtool` test, `tiny-api` (240 req/hr, well below the `>= 1000` gate) still fired a page because the volume gate only applied to the `6h`/`30m` branch.

Wrap the `or` union in outer parentheses so the gate applies to both branches: `(fast_branch or on (...) slow_branch) and on (...) (volume_gate)`.

## Production-Ready Multi-Window Burn-Rate Rules

Put all three layers inside a single rule group. Prometheus evaluates rules within the same [recording rule group](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) sequentially from top to bottom, guaranteeing that Layer 1 rates exist before Layer 2 computes ratios and Layer 3 evaluates the alert in the same cycle.

Save this as `fixed_rules.yml`:

```yaml
groups:
  - name: slo-http-availability-burn-rate
    interval: 1m
    rules:
      # Layer 1: Total and error rates aggregated to the exact same canonical SLO key
      - record: slo:http_requests:rate5m
        expr: sum by (cluster, namespace, service) (rate(http_requests_total[5m]))

      - record: slo:http_requests:rate30m
        expr: sum by (cluster, namespace, service) (rate(http_requests_total[30m]))

      - record: slo:http_requests:rate1h
        expr: sum by (cluster, namespace, service) (rate(http_requests_total[1h]))

      - record: slo:http_requests:rate6h
        expr: sum by (cluster, namespace, service) (rate(http_requests_total[6h]))

      - record: slo:http_errors:rate5m
        expr: sum by (cluster, namespace, service) (rate(http_requests_total{status=~"5.."}[5m]))

      - record: slo:http_errors:rate30m
        expr: sum by (cluster, namespace, service) (rate(http_requests_total{status=~"5.."}[30m]))

      - record: slo:http_errors:rate1h
        expr: sum by (cluster, namespace, service) (rate(http_requests_total{status=~"5.."}[1h]))

      - record: slo:http_errors:rate6h
        expr: sum by (cluster, namespace, service) (rate(http_requests_total{status=~"5.."}[6h]))

      # Layer 2: Error ratios (preserves 0 errors, suppresses 0 traffic, no window labels)
      - record: slo:http_errors_per_request:ratio_rate5m
        expr: |
          (
            slo:http_errors:rate5m
            or on (cluster, namespace, service)
            (0 * slo:http_requests:rate5m)
          )
          / on (cluster, namespace, service)
          (slo:http_requests:rate5m > 0)

      - record: slo:http_errors_per_request:ratio_rate30m
        expr: |
          (
            slo:http_errors:rate30m
            or on (cluster, namespace, service)
            (0 * slo:http_requests:rate30m)
          )
          / on (cluster, namespace, service)
          (slo:http_requests:rate30m > 0)

      - record: slo:http_errors_per_request:ratio_rate1h
        expr: |
          (
            slo:http_errors:rate1h
            or on (cluster, namespace, service)
            (0 * slo:http_requests:rate1h)
          )
          / on (cluster, namespace, service)
          (slo:http_requests:rate1h > 0)

      - record: slo:http_errors_per_request:ratio_rate6h
        expr: |
          (
            slo:http_errors:rate6h
            or on (cluster, namespace, service)
            (0 * slo:http_requests:rate6h)
          )
          / on (cluster, namespace, service)
          (slo:http_requests:rate6h > 0)

      # Layer 3: Multi-window burn-rate page alert (99.9% 30-day SLO, error budget = 0.001)
      - alert: SLOErrorBudgetBurnPage
        expr: |
          (
            (
              slo:http_errors_per_request:ratio_rate1h > (14.4 * 0.001)
              and on (cluster, namespace, service)
              slo:http_errors_per_request:ratio_rate5m > (14.4 * 0.001)
            )
            or on (cluster, namespace, service)
            (
              slo:http_errors_per_request:ratio_rate6h > (6 * 0.001)
              and on (cluster, namespace, service)
              slo:http_errors_per_request:ratio_rate30m > (6 * 0.001)
            )
          )
          and on (cluster, namespace, service)
          (
            sum by (cluster, namespace, service) (increase(http_requests_total[1h])) >= 1000
          )
        labels:
          severity: page
        annotations:
          summary: "High error budget burn rate on {{ $labels.service }}"
          description: "{{ $labels.service }} in {{ $labels.cluster }}/{{ $labels.namespace }} is burning error budget above paging thresholds (current ratio: {{ $value | humanizePercentage }})."
```

## Verify Every Vector-Matching Edge Case with `promtool test rules`

Because `promtool check rules` cannot catch runtime vector-matching bugs, pair every SLO rule file with a [Prometheus rule unit test](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) in CI. Save this as `fixed_test.yml` next to `fixed_rules.yml`:

```yaml
rule_files:
  - fixed_rules.yml

evaluation_interval: 1m

tests:
  - name: "Multi-status burn, 0-error vs 0-traffic, deduplicated or, and volume gate"
    interval: 1m
    input_series:
      # checkout: 100 req/s (6000/min), 1% 500 + 1% 503 => 2% total (20x burn)
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="checkout", status="200"}'
        values: '0+5880x400'
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="checkout", status="500"}'
        values: '0+60x400'
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="checkout", status="503"}'
        values: '0+60x400'
      # payments: 100 req/s, 0 errors (no 5xx series exists)
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="payments", status="200"}'
        values: '0+6000x400'
      # legacy-billing: 0 req/s (zero traffic)
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="legacy-billing", status="200"}'
        values: '0+0x400'
      # tiny-api: 4 req/min (240/hr < 1000 gate), 25% error rate
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="tiny-api", status="200"}'
        values: '0+3x400'
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="tiny-api", status="500"}'
        values: '0+1x400'

    promql_expr_test:
      - expr: slo:http_errors_per_request:ratio_rate5m
        eval_time: 6h10m
        exp_samples:
          - labels: 'slo:http_errors_per_request:ratio_rate5m{cluster="prod-us-east", namespace="commerce", service="checkout"}'
            value: 0.02
          - labels: 'slo:http_errors_per_request:ratio_rate5m{cluster="prod-us-east", namespace="commerce", service="payments"}'
            value: 0
          - labels: 'slo:http_errors_per_request:ratio_rate5m{cluster="prod-us-east", namespace="commerce", service="tiny-api"}'
            value: 0.25

    alert_rule_test:
      - eval_time: 6h10m
        alertname: SLOErrorBudgetBurnPage
        exp_alerts:
          - exp_labels:
              alertname: SLOErrorBudgetBurnPage
              cluster: prod-us-east
              namespace: commerce
              service: checkout
              severity: page
            exp_annotations:
              summary: "High error budget burn rate on checkout"
              description: "checkout in prod-us-east/commerce is burning error budget above paging thresholds (current ratio: 2%)."

  - name: "Slow-burn 6h/30m branch fires with identical alert labels"
    interval: 1m
    input_series:
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="checkout", status="200"}'
        values: '0+5952x400'
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="checkout", status="500"}'
        values: '0+48x400'

    alert_rule_test:
      - eval_time: 6h10m
        alertname: SLOErrorBudgetBurnPage
        exp_alerts:
          - exp_labels:
              alertname: SLOErrorBudgetBurnPage
              cluster: prod-us-east
              namespace: commerce
              service: checkout
              severity: page
            exp_annotations:
              summary: "High error budget burn rate on checkout"
              description: "checkout in prod-us-east/commerce is burning error budget above paging thresholds (current ratio: 0.8%)."

  - name: "Short windows clear the alert quickly after mitigation"
    interval: 1m
    input_series:
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="checkout", status="200"}'
        values: '0+5880x70 411600+6000x35'
      - series: 'http_requests_total{cluster="prod-us-east", namespace="commerce", service="checkout", status="500"}'
        values: '0+120x70 8400+0x35'

    alert_rule_test:
      - eval_time: 70m
        alertname: SLOErrorBudgetBurnPage
        exp_alerts:
          - exp_labels:
              alertname: SLOErrorBudgetBurnPage
              cluster: prod-us-east
              namespace: commerce
              service: checkout
              severity: page
            exp_annotations:
              summary: "High error budget burn rate on checkout"
              description: "checkout in prod-us-east/commerce is burning error budget above paging thresholds (current ratio: 2%)."
      - eval_time: 101m
        alertname: SLOErrorBudgetBurnPage
        exp_alerts: []
```

Run both checks with `prom/prometheus:v3.16.0`:

```bash
docker run --rm --entrypoint promtool -v "$PWD:/work" prom/prometheus:v3.16.0 \
  check rules /work/fixed_rules.yml

docker run --rm --entrypoint promtool -v "$PWD:/work" prom/prometheus:v3.16.0 \
  test rules /work/fixed_test.yml
```

Expected output:

```text
Checking /work/fixed_rules.yml
  SUCCESS: 13 rules found

Processing test file: /work/fixed_test.yml
  SUCCESS
```

### Pre-Merge Vector-Matching Review Checklist

Before merging any change to multi-window SLO rules, verify these six invariants:

| Check | What to Confirm |
| --- | --- |
| Canonical SLO key | Every Layer 1 error and total recording rule aggregates with the exact same `sum by (...)` label list. |
| No split error codes | `status` / `code` / `grpc_code` never appear in `by (...)` on error-rate rules feeding an SLO burn alert. |
| Zero-error vs zero-traffic | Ratios use `(errors or on (...) (0 * total)) / on (...) (total > 0)` instead of `or vector(0)`. |
| No per-window labels | Window durations live in metric names (`:ratio_rate5m`, `:ratio_rate1h`), never in rule `labels:`. |
| Explicit `on (...)` and parens | Every `/`, `and`, and `or` declares `on (...)`, and any post-`or` gate wraps `(branch1 or on (...) branch2)`. |
| Multi-status unit test | `promtool test rules` includes at least two error codes (`500` + `503`), a 0-error service, a 0-traffic service, and a below-gate low-traffic service. |

## Routing Clean Burn-Rate Alerts to OneUptime

Once your PromQL rules emit one canonical label set (`cluster`, `namespace`, `service`, `severity`) per service, Alertmanager produces a single stable `fingerprint` whether an outage triggers the `1h`/`5m` branch, the `6h`/`30m` branch, or transitions between them.

To turn those firing alerts into tracked incidents and automatic on-call pages in OneUptime, configure a webhook receiver in `alertmanager.yml` pointing to a [OneUptime Incoming Request monitor](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager):

```yaml
route:
  group_by: ['alertname', 'cluster', 'namespace', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 3h
  receiver: 'oneuptime'

receivers:
  - name: 'oneuptime'
    webhook_configs:
      - url: 'https://oneuptime.com/heartbeat/<secret-key>'
        send_resolved: true
```

In OneUptime, set the monitor criteria to open a separate incident per `requestBody.alerts[*].fingerprint` and resolve on `requestBody.alerts[*].status` = `resolved`. Because your multi-window PromQL rules no longer drop series on label mismatches or flip labels across burn branches, OneUptime opens exactly one incident when error budget burn starts and closes it automatically as soon as the short confirmation windows recover.
