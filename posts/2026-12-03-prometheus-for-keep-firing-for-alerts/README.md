# Use `for` and `keep_firing_for` to Prevent Flapping Prometheus Alerts

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Alerting, Alertmanager, Kubernetes, Observability

Description: Configure Prometheus for and keep_firing_for timers to filter transient spikes, bridge brief dips, and verify alert state transitions with promtool.

At 2:00 AM, your on-call phone buzzes for `HighErrorRatio`. Ninety seconds later, the alert resolves. Two minutes after that, a brand new incident opens for the same service and pages you again. By 2:15 AM, one noisy threshold has produced five separate pages.

Increasing Alertmanager's `repeat_interval` will not stop this. `repeat_interval` only throttles reminders for a single ongoing firing episode. Every time Prometheus resolves an alert and fires it again on a later evaluation, Alertmanager treats it as a new notification cycle.

Stopping alert flapping at the source requires dampening both edges of the alert lifecycle inside Prometheus:

- `for` delays **entry** into the firing state so transient spikes never page anyone.
- `keep_firing_for` delays **exit** from the firing state so brief dips below the threshold or short scrape dropouts do not trigger false resolutions.

All rule behaviors, CLI flags, and API payloads in this guide were verified against Prometheus `v3.16.0` (`keep_firing_for` was introduced in Prometheus `v2.42.0`), Alertmanager `v0.35.1`, and Prometheus Operator `v0.95.2` (`PrometheusRule` CRD support was added in `v0.66.0`).

## How `for` and `keep_firing_for` Control the Alert State Machine

In the [official Prometheus alerting rules documentation](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) and Prometheus's rule evaluation engine ([`rules/alerting.go` in v3.16.0](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/alerting.go)), every alert instance transitions across three observable states: `inactive`, `pending`, and `firing` (while an alerting rule itself reports `unknown` before its first evaluation).

There is no separate `keep_firing` state in Prometheus. When a firing alert's expression stops returning a sample and `keep_firing_for` is configured, Prometheus keeps the alert in `firing` and records an internal `KeepFiringSince` timestamp on that alert instance.

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Pending: Expr matches and for > 0
    Inactive --> Firing: Expr matches and for = 0
    Pending --> Inactive: Expr clears, resets for timer
    Pending --> Firing: Elapsed >= for
    Firing --> FiringHold: Expr clears and keep_firing_for > 0
    Firing --> Resolved: Expr clears and keep_firing_for = 0
    FiringHold --> Firing: Expr returns, resets keepFiringSince
    FiringHold --> Resolved: Hold duration >= keep_firing_for
    Resolved --> Inactive: Sent to Alertmanager with EndsAt

    state "Firing (keep_firing_for hold)" as FiringHold
    state "Inactive / Resolved" as Resolved
```

Two details from `rules/alerting.go` explain behavior that often surprises engineers in production:

1. **`keep_firing_for` only applies after an alert is already `firing`.** If the expression clears for even a single evaluation while the alert is still `pending`, Prometheus deletes the pending alert immediately and resets the `for` timer to zero. `keep_firing_for` does not bridge gaps during the `pending` phase.
2. **Last firing values freeze during the hold window.** While an alert is held open by `keep_firing_for`, Prometheus does not overwrite its `value` or rendered `annotations` with the healthy value. If the breach returns before the window expires, Prometheus clears `KeepFiringSince`, keeps the original `activeAt` timestamp, updates the value, and continues the same unbroken firing episode.

## How `evaluation_interval` Shifts Real Firing and Resolution Times

Prometheus does not evaluate alert timers continuously on wall-clock milliseconds. It evaluates each rule group on discrete ticks governed by `global.evaluation_interval` or the group's own `interval` field.

Inside `AlertingRule.Eval`, Prometheus makes two exact comparisons on each evaluation timestamp `ts`:

- **Pending to Firing:** `ts.Sub(a.ActiveAt) >= r.holdDuration`
- **Holding Firing after expression clears:** On the **first** evaluation tick where the expression no longer matches, Prometheus sets `a.KeepFiringSince = ts`. It keeps the alert firing as long as `ts.Sub(a.KeepFiringSince) < r.keepFiringFor`.

Because `KeepFiringSince` starts on the first missed tick rather than the last breaching tick, and because `0 < keepFiringFor` is always true for any positive duration, **any non-zero `keep_firing_for` shorter than `evaluation_interval` still holds the alert firing for one full extra evaluation cycle**.

| Rule `interval` | `for` | `keep_firing_for` | Effective time to fire | First healthy tick | Tick when alert resolves |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1m` | `0s` | `0s` | `0m` (tick 0) | Tick `N` | Tick `N` (`0m` hold) |
| `1m` | `2m` | `3m` | `2m` (tick 2, 3rd match) | Tick `N` | Tick `N + 3` (`3m` after first miss) |
| `1m` | `90s` | `30s` | `2m` (rounds up to `120s`) | Tick `N` | Tick `N + 1` (`1m` after first miss) |
| `30s` | `45s` | `1m` | `1m` (rounds up to `60s`) | Tick `N` | Tick `N + 2` (`1m` after first miss) |

To make this concrete, trace a noisy `api_error_ratio` series evaluated every `1m` against a threshold of `0.05`. Without dampening, a two-minute spike and a two-minute dip cause two separate firing episodes. With `for: 2m` and `keep_firing_for: 3m`, the spike is ignored and the dip stays inside one continuous episode:

```mermaid
flowchart LR
    subgraph RawMetric["Metric over 1m ticks (threshold > 0.05)"]
        T0["t=0..1m: 0.08 (brief spike)"] --> T2["t=2..4m: 0.01 (healthy)"]
        T2 --> T5["t=5..7m: 0.09 (sustained breach)"]
        T5 --> T8["t=8..9m: 0.01 (2m dip)"]
        T8 --> T10["t=10..11m: 0.09 (breach resumes)"]
        T10 --> T12["t=12..15m: 0.01 (durable recovery)"]
    end

    subgraph Stabilized["for: 2m, keep_firing_for: 3m"]
        S0["t=0..1m: Pending; t=2..4m: Inactive"] --> S5["t=5..6m: Pending"]
        S5 --> S7["t=7m: Firing (1 episode starts)"]
        S7 --> S8["t=8..9m: Firing (keepFiringSince=8m)"]
        S8 --> S10["t=10..11m: Firing (keepFiringSince cleared)"]
        S10 --> S12["t=12..14m: Firing (keepFiringSince=12m)"]
        S12 --> S15["t=15m: Resolved (15m - 12m = 3m)"]
    end
```

Also ensure your rule group is not skipping iterations under load, since missed evaluations stretch both `for` and `keep_firing_for` timers unexpectedly. See [How to Choose Prometheus Rule Group Intervals Without Skipped Evaluations](https://oneuptime.com/blog/post/2026-11-21-prometheus-rule-group-interval-skips/view) for sizing intervals safely.

## Configuring Stabilized Rules in Native YAML and Kubernetes

Both standalone Prometheus servers and Prometheus Operator clusters support `for` and `keep_firing_for`, though Kubernetes CRDs add schema validation and version-sanitization rules you need to account for.

### Standard Prometheus Rule File

Define `for` and `keep_firing_for` directly on each alerting rule using Prometheus duration syntax (`s`, `m`, `h`, `d`). Both fields default to `0s` when omitted.

```yaml
# alerts.yml
groups:
  - name: api-availability
    interval: 1m
    rules:
      - alert: HighErrorRatioStabilized
        expr: api_error_ratio > 0.05
        for: 2m
        keep_firing_for: 3m
        labels:
          severity: critical
        annotations:
          summary: "High API error ratio on {{ $labels.service }}"
          description: "Error ratio is {{ $value }}"
```

Keep dynamic measurements like `{{ $value }}` in `annotations`, never in `labels`. Putting a fluctuating value in `labels` changes the alert's label fingerprint on every evaluation, creating new alerts even when `keep_firing_for` is configured.

### Kubernetes `PrometheusRule` CRD (Prometheus Operator)

If you manage Prometheus on Kubernetes with `prometheus-operator`, `keep_firing_for` has been supported in the `monitoring.coreos.com/v1` `PrometheusRule` CRD since Prometheus Operator `v0.66.0` (PR `#5651`).

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: api-availability-alerts
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: api-availability
      interval: 1m
      rules:
        - alert: HighErrorRatioStabilized
          expr: api_error_ratio > 0.05
          for: 2m
          keep_firing_for: 3m
          labels:
            severity: critical
          annotations:
            summary: "High API error ratio on {{ $labels.service }}"
            description: "Error ratio is {{ $value }}"
```

Check three CRD details verified in Prometheus Operator `v0.95.2` ([`prometheusrule_types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/prometheusrule_types.go) and [`pkg/operator/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go)):

- **Use snake_case `keep_firing_for`, not camelCase.** Prometheus Operator intentionally keeps `keep_firing_for` in snake_case to match native Prometheus rule YAML.
- **Never set `keep_firing_for: ""`.** The CRD schema types `KeepFiringFor` as `NonEmptyDuration` with `MinLength=1`, so an empty string fails Kubernetes admission validation. Omit the field or pass `"0"` to disable it.
- **Check your `Prometheus` CR version.** If your `Prometheus` resource runs a version older than `2.42.0` (or `ThanosRuler` runs Thanos older than `0.34.0`), Prometheus Operator silently strips `keep_firing_for` during rule sanitization and only emits a warning log. Always verify `keepFiringFor` on `/api/v1/rules` after deploying.

## Interaction with Alertmanager, Restarts, and OneUptime

Prometheus timers do not operate in isolation. Once `for` elapses, Prometheus pushes firing alerts to Alertmanager, which applies its own batching timers before sending webhooks downstream to your incident management platform.

```mermaid
sequenceDiagram
    participant P as Prometheus (v3.16.0)
    participant AM as Alertmanager (v0.35.1)
    participant OU as OneUptime (Incoming Request Monitor)

    Note over P: Expr breaches at t=5m (Pending)
    Note over P: t=7m: for=2m elapsed (Firing)
    P->>AM: POST firing alert (StartsAt=7m, EndsAt=ValidUntil)
    Note over AM: Waits group_wait (default 30s)
    AM->>OU: Webhook status="firing"
    Note over OU: Opens 1 incident, pages on-call
    Note over P: t=8m..9m: Brief 2m dip (keepFiringSince=8m, < 3m)
    P->>AM: Resends firing alert (StartsAt=7m, EndsAt refreshed)
    Note over AM,OU: No resolved webhook, no duplicate incident
    Note over P: t=12m..14m: Recovery begins (keepFiringSince=12m)
    Note over P: t=15m: keep_firing_for elapsed (ResolvedAt=15m)
    P->>AM: POST resolved alert (EndsAt=15m)
    Note over AM: Next group_interval tick (default 5m)
    AM->>OU: Webhook status="resolved"
    Note over OU: Auto-resolves incident
```

### How Each Timer Layer Fits Together

A common mistake is tuning Alertmanager's `resolve_timeout` to stop flapping Prometheus alerts. As documented in the [Alertmanager v0.35.1 configuration reference](https://github.com/prometheus/alertmanager/blob/v0.35.1/docs/configuration.md), `resolve_timeout` only applies when an alert payload omits `EndsAt`. Prometheus **always** populates `EndsAt` in [`rules/manager.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/manager.go): while firing (including during `keep_firing_for`), Prometheus sets `EndsAt = ValidUntil` where `ValidUntil = ts + 4 * max(interval, resendDelay)`; once resolved, Prometheus sets `EndsAt = ResolvedAt` and keeps resending the resolved alert for `15m` (`resolvedRetention`).

| Setting | Component | Default | Effect on Flapping and Timing |
| :--- | :--- | :--- | :--- |
| `for` | Prometheus rule | `0s` | Delays `pending` to `firing`; filters short spikes before Alertmanager ever sees them |
| `keep_firing_for` | Prometheus rule | `0s` | Holds `firing` after condition clears; bridges brief dips and scrape gaps |
| `--rules.alert.resend-delay` | Prometheus CLI | `1m` | Minimum interval between resends to Alertmanager; sets `ValidUntil` (`4 * max(interval, resendDelay)`) |
| `resolve_timeout` | Alertmanager global | `5m` | Fallback only for clients that omit `EndsAt`; **no effect on alerts from Prometheus** |
| `group_wait` | Alertmanager route | `30s` | Delays first notification for a new group; suppresses alerts that resolve before `group_wait` elapses |
| `group_interval` | Alertmanager route | `5m` | Cadence for checking new or resolved alerts in an active group; adds up to `group_interval` to resolution delivery |
| `repeat_interval` | Alertmanager route | `4h` | Reminder cadence for unchanged firing groups; resets if an alert resolves and fires again |

### What Happens Across Prometheus Restarts

Prometheus persists active `for` start times in the internal `ALERTS_FOR_STATE` metric and restores them on startup within `--rules.alert.for-outage-tolerance` (default `1h`), subject to `--rules.alert.for-grace-period` (default `10m`) for long `for` durations.

However, in Prometheus `v3.16.0` ([`rules/group.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/group.go)), **`KeepFiringSince` is not persisted to TSDB**. Restoration only rehydrates alerts whose PromQL expression still matches after restart. If Prometheus restarts while an alert is being held open solely by `keep_firing_for` (after the underlying condition has already recovered), that alert does not reload on startup and Alertmanager will resolve it once the previously sent `ValidUntil` timestamp expires.

### Reducing Incident Noise in OneUptime

When you connect Alertmanager to OneUptime using an [Incoming Request monitor](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager), Alertmanager posts each alert group as a JSON webhook where every alert carries its `status` (`firing` or `resolved`), labels, annotations, and `fingerprint`. OneUptime opens an incident and pages on-call for firing alerts, and resolves the incident automatically when the matching `resolved` webhook arrives.

Without `for` and `keep_firing_for`, a flapping PromQL expression sends repeated `firing` and `resolved` transitions that close and reopen incidents and page responders multiple times for the same underlying fault. Stabilizing individual rules in Prometheus keeps one outage as one incident, while Alertmanager `group_by` and OneUptime's [Alert Episodes and Grouping Rules](https://oneuptime.com/docs/en/alerts/episodes) group correlated alerts across multiple monitors into a single episode.

If your alerts still page repeatedly even with `keep_firing_for` set, check for unstable label fingerprints next. See [How to Stop Flapping Alerts from Repeatedly Paging On-Call](https://oneuptime.com/blog/post/2026-11-15-how-to-stop-flapping-alerts-from-repeatedly-paging-on-call/view).

## Verify State Transitions with `promtool test rules`

Before rolling rule timing changes into production, write deterministic unit tests using [`promtool test rules`](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/). Notice that `promtool` lets you verify all four critical edge cases in under a second:

1. Transient spikes filtered by `for` and brief dips bridged by `keep_firing_for`
2. A single healthy tick during `pending` resetting the `for` timer
3. Stale scrape gaps (`stale` markers) bridged without false resolution
4. Non-multiple durations (`for: 90s`, `keep_firing_for: 30s`) rounding up to `1m` evaluation ticks

Save the test rules alongside `alerts.yml` (adding `HighErrorRatioNoDampening` and `HighErrorRatioSubIntervalTimers` to compare side by side):

```yaml
# alerts.yml
groups:
  - name: api-availability
    interval: 1m
    rules:
      - alert: HighErrorRatioNoDampening
        expr: api_error_ratio > 0.05
        labels:
          severity: critical
        annotations:
          summary: "High API error ratio on {{ $labels.service }}"
          description: "Error ratio is {{ $value }}"

      - alert: HighErrorRatioStabilized
        expr: api_error_ratio > 0.05
        for: 2m
        keep_firing_for: 3m
        labels:
          severity: critical
        annotations:
          summary: "High API error ratio on {{ $labels.service }}"
          description: "Error ratio is {{ $value }}"

      - alert: HighErrorRatioSubIntervalTimers
        expr: api_error_ratio > 0.05
        for: 90s
        keep_firing_for: 30s
        labels:
          severity: warning
        annotations:
          summary: "Sub-interval timer test on {{ $labels.service }}"
          description: "Error ratio is {{ $value }}"
```

Now create `alerts_test.yml`:

```yaml
# alerts_test.yml
rule_files:
  - alerts.yml

evaluation_interval: 1m

tests:
  - name: "for filters transient spikes and keep_firing_for bridges brief dips"
    interval: 1m
    input_series:
      # t=0..1: 0.08 (transient spike) | t=2..4: 0.01 (healthy)
      # t=5..7: 0.09 (fires at t=7m)   | t=8..9: 0.01 (2m dip bridged)
      # t=10..11: 0.09 (breach resumes)| t=12..16: 0.01 (resolves at t=15m)
      - series: 'api_error_ratio{service="checkout"}'
        values: '0.08 0.08 0.01 0.01 0.01 0.09 0.09 0.09 0.01 0.01 0.09 0.09 0.01 0.01 0.01 0.01 0.01'
    alert_rule_test:
      - eval_time: 1m
        alertname: HighErrorRatioStabilized
        exp_alerts: []
      - eval_time: 6m
        alertname: HighErrorRatioStabilized
        exp_alerts: []
      - eval_time: 7m
        alertname: HighErrorRatioStabilized
        exp_alerts:
          - exp_labels:
              severity: critical
              service: checkout
            exp_annotations:
              summary: "High API error ratio on checkout"
              description: "Error ratio is 0.09"
      - eval_time: 8m
        alertname: HighErrorRatioNoDampening
        exp_alerts: []
      - eval_time: 9m
        alertname: HighErrorRatioStabilized
        exp_alerts:
          - exp_labels:
              severity: critical
              service: checkout
            exp_annotations:
              summary: "High API error ratio on checkout"
              description: "Error ratio is 0.09"
      - eval_time: 14m
        alertname: HighErrorRatioStabilized
        exp_alerts:
          - exp_labels:
              severity: critical
              service: checkout
            exp_annotations:
              summary: "High API error ratio on checkout"
              description: "Error ratio is 0.09"
      - eval_time: 15m
        alertname: HighErrorRatioStabilized
        exp_alerts: []

  - name: "gap during Pending resets the for timer completely"
    interval: 1m
    input_series:
      - series: 'api_error_ratio{service="payments"}'
        values: '0.08 0.01 0.08 0.08 0.08'
    alert_rule_test:
      - eval_time: 3m
        alertname: HighErrorRatioStabilized
        exp_alerts: []
      - eval_time: 4m
        alertname: HighErrorRatioStabilized
        exp_alerts:
          - exp_labels:
              severity: critical
              service: payments
            exp_annotations:
              summary: "High API error ratio on payments"
              description: "Error ratio is 0.08"

  - name: "keep_firing_for bridges short stale scrape gaps"
    interval: 1m
    input_series:
      - series: 'api_error_ratio{service="search"}'
        values: '0.12 0.12 0.12 stale stale 0.12'
    alert_rule_test:
      - eval_time: 3m
        alertname: HighErrorRatioNoDampening
        exp_alerts: []
      - eval_time: 4m
        alertname: HighErrorRatioStabilized
        exp_alerts:
          - exp_labels:
              severity: critical
              service: search
            exp_annotations:
              summary: "High API error ratio on search"
              description: "Error ratio is 0.12"

  - name: "sub-interval timers align to evaluation_interval ticks"
    interval: 1m
    input_series:
      - series: 'api_error_ratio{service="billing"}'
        values: '0.08 0.08 0.08 0.01 0.01'
    alert_rule_test:
      - eval_time: 1m
        alertname: HighErrorRatioSubIntervalTimers
        exp_alerts: []
      - eval_time: 2m
        alertname: HighErrorRatioSubIntervalTimers
        exp_alerts:
          - exp_labels:
              severity: warning
              service: billing
            exp_annotations:
              summary: "Sub-interval timer test on billing"
              description: "Error ratio is 0.08"
      - eval_time: 3m
        alertname: HighErrorRatioSubIntervalTimers
        exp_alerts:
          - exp_labels:
              severity: warning
              service: billing
            exp_annotations:
              summary: "Sub-interval timer test on billing"
              description: "Error ratio is 0.08"
      - eval_time: 4m
        alertname: HighErrorRatioSubIntervalTimers
        exp_alerts: []
```

Run both syntax validation and the unit test suite using the pinned `prom/prometheus:v3.16.0` image:

```bash
docker run --rm --entrypoint /bin/promtool \
  -v "$(pwd):/work:ro" \
  prom/prometheus:v3.16.0 check rules /work/alerts.yml

docker run --rm --entrypoint /bin/promtool \
  -v "$(pwd):/work:ro" \
  prom/prometheus:v3.16.0 test rules /work/alerts_test.yml
```

Expected output:

```text
Checking /work/alerts.yml
  SUCCESS: 3 rules found
Processing test file: /work/alerts_test.yml
  SUCCESS
```

Notice in test 3 that we used `stale` rather than `_` (a bare missing sample). Because PromQL's default lookback delta is `5m`, two `_` samples at `1m` intervals still return the previous `0.12` sample via lookback. Explicit `stale` markers simulate a failed scrape or disappearing exporter where the series immediately drops out of the evaluation vector, confirming that `keep_firing_for` is what holds the alert open.

## Inspect Live Hold State via Prometheus HTTP API

Because `ALERTS{alertstate="firing"}` looks identical whether a condition is actively breaching or coasting in its `keep_firing_for` window, inspect `/api/v1/rules` and `/api/v1/alerts` when debugging live alert behavior:

```bash
curl -s http://localhost:9090/api/v1/rules | jq '.data.groups[].rules[] | select(.type == "alerting") | {name, duration, keepFiringFor, state}'
curl -s http://localhost:9090/api/v1/alerts | jq '.data.alerts'
```

Running Prometheus `v3.16.0` against a test rule configured with `interval: 2s`, `for: 4s`, and `keep_firing_for: 6s` produces the following exact progression on `/api/v1/alerts`.

When the condition first breaches (`demo_error_ratio = 0.09`), the alert enters `pending`:

```json
{
  "labels": {
    "alertname": "HighErrorRatioDemo",
    "service": "checkout",
    "severity": "critical"
  },
  "annotations": {
    "description": "Error ratio is 0.09",
    "summary": "High API error ratio on checkout"
  },
  "state": "pending",
  "activeAt": "2026-12-03T12:25:13.191949376Z",
  "value": "9e-02"
}
```

Four seconds later (`for: 4s` satisfied), `"state"` flips to `"firing"`. When the metric drops back to `0.01` two seconds later, Prometheus keeps `"state": "firing"` and adds `"keepFiringSince"` while keeping `"value"` and `"description"` frozen at `0.09`:

```json
{
  "labels": {
    "alertname": "HighErrorRatioDemo",
    "service": "checkout",
    "severity": "critical"
  },
  "annotations": {
    "description": "Error ratio is 0.09",
    "summary": "High API error ratio on checkout"
  },
  "state": "firing",
  "activeAt": "2026-12-03T12:25:13.191949376Z",
  "keepFiringSince": "2026-12-03T12:25:19.191949376Z",
  "value": "9e-02"
}
```

When the metric breaches again at `0.11` before `6s` elapse, `"keepFiringSince"` disappears, `"activeAt"` remains `2026-12-03T12:25:13.191949376Z`, and `"value"` updates to `"1.1e-01"`:

```json
{
  "labels": {
    "alertname": "HighErrorRatioDemo",
    "service": "checkout",
    "severity": "critical"
  },
  "annotations": {
    "description": "Error ratio is 0.11",
    "summary": "High API error ratio on checkout"
  },
  "state": "firing",
  "activeAt": "2026-12-03T12:25:13.191949376Z",
  "value": "1.1e-01"
}
```

Only after the metric stays healthy for the full `6s` hold window does `/api/v1/alerts` return `[]` and Prometheus emit the resolved alert to Alertmanager.

## Choosing Practical `for` and `keep_firing_for` Values

Both timers trade speed for stability: `for` increases detection delay, while `keep_firing_for` delays resolution notifications (and any automated incident resolution or status-page updates triggered by them). Size both as clean multiples of your rule group's `interval` so behavior matches expectations.

| Alert Category | Typical `interval` | Suggested `for` | Suggested `keep_firing_for` | Why |
| :--- | :--- | :--- | :--- | :--- |
| Hard availability (`up == 0`, probe down) | `15s` - `30s` | `1m` - `2m` | `2m` - `5m` | Survives a single missed scrape or pod restart without paging, while preventing reboot loops from opening new incidents |
| Error rate / SLO burn-rate pages | `30s` - `1m` | `2m` - `5m` | `5m` - `10m` | Keeps intermittent traffic dips or brief retries from falsely resolving an active customer-facing incident |
| Resource saturation (CPU, memory, queue lag) | `1m` | `5m` - `15m` | `5m` - `15m` | Ignores autoscaling warm-up spikes and garbage-collection bursts; confirms saturation is truly gone before resolving |
| Sparse batch or slow-scrape exporters | `1m` - `5m` | `1` - `2` intervals | `2` - `3` intervals | Prevents scrape timeouts or jittered batch pushes from resolving an active failure mid-window |

Keep two guardrails in mind when tuning:

- **Do not use huge `keep_firing_for` values to hide bad PromQL.** If an expression oscillates because its `rate()` window is too short or because low-traffic denominators jump from 0 to 100% on a single request, fix the query window or add a minimum-traffic guard first.
- **Account for total resolution lag end to end.** An engineer sees a resolved incident after `keep_firing_for` plus up to one Alertmanager `group_interval` (default `5m`). Setting `keep_firing_for: 15m` with `group_interval: 5m` means an incident stays open up to 20 minutes after actual recovery.

Pairing well-sized `for` and `keep_firing_for` clauses with `promtool test rules` in CI gives you predictable alert lifecycles, cleaner Alertmanager notifications, and far fewer duplicate incidents waking up your on-call team.
