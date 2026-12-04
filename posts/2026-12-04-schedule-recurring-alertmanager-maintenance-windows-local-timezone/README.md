# How to Schedule Recurring Alertmanager Maintenance Windows in a Local Time Zone

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Alertmanager, Prometheus, Alerting, Observability, SRE

Description: Configure Alertmanager time_intervals with IANA time zones, handle DST transitions and route inheritance pitfalls, and verify mute windows with amtool.

Your database patching job runs every Sunday from 03:00 to 05:00 in New York (`America/New_York`). Someone translates that to `08:00` to `10:00` UTC in Alertmanager, and pages stay quiet all winter. Then the second Sunday in March arrives, clocks spring forward to EDT (UTC-4), and on-call gets paged at 03:00 local time (`07:00` UTC) - an hour before the hardcoded UTC window opens.

You do not need a CronJob creating temporary silences or manual twice-a-year YAML edits to avoid this. Alertmanager supports recurring, timezone-aware maintenance windows natively through top-level `time_intervals` with an explicit IANA `location` field.

Every configuration, CLI output, API payload, and edge case in this guide was verified against **Prometheus Alertmanager `v0.35.1`** (`quay.io/prometheus/alertmanager:v0.35.1`) and **Prometheus Operator `v0.95.2`**.

## How Alertmanager Evaluates Local-Time Intervals

Alertmanager separates *defining* a schedule from *attaching* it to routes:

1. **Top-level `time_intervals`**: Defines reusable named schedules (`times`, `weekdays`, `days_of_month`, `months`, `years`, and `location`). This replaces the deprecated top-level `mute_time_intervals` block (`config/config.go`).
2. **Route-level `mute_time_intervals` and `active_time_intervals`**: References those names on child routes inside `route.routes`.

At notification flush time, Alertmanager's dispatcher invokes the notification pipeline defined in `notify/notify.go`:

```mermaid
flowchart TD
    A["Alert arrives -> Route tree match (dispatch/route.go)"] --> B["Aggregation group flushes (group_wait / group_interval)"]
    B --> C["ClusterGossipSettleStage"]
    C --> D["Inhibition MuteStage"]
    D --> E["TimeActiveStage (active_time_intervals)"]
    E -->|"Outside all active intervals"| SUP_ACT["Suppress notification: reason=active_time_interval"]
    E -->|"Inside active interval (or none set)"| F["TimeMuteStage (mute_time_intervals)"]
    F -->|"Convert now.UTC() via t.In(location)"| G{"Matches any mute spec?"}
    G -->|"Yes"| SUP_MUTE["Suppress notification: reason=mute_time_interval"]
    G -->|"No"| H["Silence MuteStage"]
    H --> I["ClusterWait -> DedupStage -> RetryStage -> SetNotifiesStage"]
    I --> J["Deliver to receiver (Webhook / Slack / OneUptime)"]
```

Two implementation details in `timeinterval/timeinterval.go` and `notify/notify.go` matter immediately in production:

- **UTC is converted to the interval's `location` on every check.** `Intervener.Mutes` and `Intervener.ContainsTime` pass `now.UTC()` into `TimeInterval.ContainsTime`. When `location` is configured, `ContainsTime` runs `t = t.In(tp.Location.Location)` before comparing `t.Hour()`, `t.Minute()`, `t.Day()`, `t.Month()`, `t.Weekday()`, and `t.Year()`. When `location` is omitted, `t` stays in UTC.
- **Both `active_time_intervals` and `mute_time_intervals` can coexist on the same route.** Because `TimeActiveStage` runs directly before `TimeMuteStage`, a route that specifies both only notifies when `now` is **inside** at least one active interval **and outside** every mute interval.

## Syntax and Semantics of `time_intervals`

Within a single `time_intervals` spec object, **all specified fields are ANDed together**. Within any list field (such as `times` or `weekdays`), **elements are ORed together**. If a named interval contains multiple spec objects under `time_intervals:`, **matching any single spec matches the named interval**. Omitting a field means "match any value for that field".

| Field | Format / Examples | Boundary Semantics | Default When Omitted | Key Gotcha |
| :--- | :--- | :--- | :--- | :--- |
| `times` | `[{start_time: '03:00', end_time: '05:00'}]` | **Half-open `[start, end)`** (`>= start` and `< end`, ignoring seconds); `24:00` valid as `end_time` | All 24 hours (`00:00` to `24:00`) | `start_time >= end_time` fails config load; cannot cross midnight in one range |
| `weekdays` | `['sunday']`, `['monday:friday']`, `['friday:monday']` | **Inclusive** on both ends; case-insensitive names only (`sunday`..`saturday`) | Every day of the week | Numeric weekdays (`'1:5'`) fail validation; ranges can wrap across Sunday (`'friday:monday'`) |
| `days_of_month` | `['1:5']`, `['-1']`, `['-3:-1']` | **Inclusive** on both ends; negative indices count back from month end (`-1` = last day) | Every day of the month | Day `0` is invalid; negative start with positive end (`'-15:5'`) is rejected; ranges starting past month length (e.g. `'31'` in Feb) are skipped, while only `end` > month length clamps |
| `months` | `['january:march']`, `['1:3']`, `['12']` | **Inclusive** on both ends; names or numbers `1..12` | Every month | Start month after end month (`'december:january'`) fails validation |
| `years` | `['2026']`, `['2026:2028']` | **Inclusive** on both ends | Every year | Start year after end year fails validation |
| `location` | `'America/New_York'`, `'Europe/Berlin'`, `'UTC'`, `'Local'` | IANA zone loaded via Go `time.LoadLocation` | `UTC` | Must live **inside** each `- time_intervals` spec item, not alongside `name:` |

### Why `end_time` Is Exclusive and How Midnight Works

In `timeinterval/timeinterval.go`, Alertmanager compares minutes elapsed since midnight:

```go
(t.Hour()*60 + t.Minute()) >= validMinutes.StartMinute && (t.Hour()*60 + t.Minute()) < validMinutes.EndMinute
```

Because seconds are truncated, `start_time: '03:00'` with `end_time: '05:00'` matches from `03:00:00` through `04:59:59`. At `05:00:00`, the minute counter equals `300`, which is not `< 300`, so muting stops cleanly on the hour boundary.

Because `TimeRange.UnmarshalYAML` rejects `start >= end` (`start time cannot be equal or greater than end time`), a single `times` entry cannot cross midnight (such as `23:00` to `02:00`). To cover an overnight local window, split it into two specs inside the same named interval: `23:00` to `24:00` on day N, and `00:00` to `02:00` on day N+1, both carrying the same `location`.

## Production Example: Recurring Local-Timezone Maintenance Windows

The following `alertmanager.yml` handles four real-world patterns in one config:

1. **Weekly Sunday database maintenance** in `America/New_York` (`03:00` to `05:00`, safely outside the DST transition band).
2. **Month-end billing maintenance** on the last day of every calendar month in `Europe/Berlin` using `days_of_month: ['-1']` (automatically matching Feb 28, Feb 29 in leap years, Apr 30, and Mar 31).
3. **Business-hours-only warnings** combining `active_time_intervals` and `mute_time_intervals` to carve out a recurring Wednesday deploy window.
4. **Silent audit logging with `continue: true`** so database alerts still land in an audit Slack channel during maintenance while the OneUptime on-call webhook is muted.

```yaml
global:
  resolve_timeout: 5m

time_intervals:
  - name: weekly-db-maintenance-ny
    time_intervals:
      - weekdays: ['sunday']
        times:
          - start_time: '03:00'
            end_time: '05:00'
        location: 'America/New_York'

  - name: month-end-billing-berlin
    time_intervals:
      - days_of_month: ['-1']
        times:
          - start_time: '04:00'
            end_time: '06:00'
        location: 'Europe/Berlin'

  - name: business-hours-ny
    time_intervals:
      - weekdays: ['monday:friday']
        times:
          - start_time: '09:00'
            end_time: '18:00'
        location: 'America/New_York'

  - name: wednesday-deploy-ny
    time_intervals:
      - weekdays: ['wednesday']
        times:
          - start_time: '12:00'
            end_time: '12:30'
        location: 'America/New_York'

route:
  receiver: 'default-slack'
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

  routes:
    # Audit channel still records postgres alerts during maintenance
    - receiver: 'maintenance-audit-slack'
      matchers:
        - service="postgres"
      continue: true

    # On-call pager is muted during the recurring New York maintenance window
    - receiver: 'oneuptime-oncall'
      matchers:
        - service="postgres"
        - severity="critical"
      mute_time_intervals:
        - weekly-db-maintenance-ny

    # Billing batch alerts muted on the last day of every month in Berlin time
    - receiver: 'oneuptime-oncall'
      matchers:
        - service="billing-batch"
      mute_time_intervals:
        - month-end-billing-berlin

    # Warnings only notify during NY business hours, except Wed 12:00-12:30
    - receiver: 'team-slack'
      matchers:
        - severity="warning"
      active_time_intervals:
        - business-hours-ny
      mute_time_intervals:
        - wednesday-deploy-ny

receivers:
  - name: 'default-slack'
    webhook_configs:
      - url: 'https://hooks.example.internal/slack-default'

  - name: 'maintenance-audit-slack'
    webhook_configs:
      - url: 'https://hooks.example.internal/slack-maintenance-audit'

  - name: 'team-slack'
    webhook_configs:
      - url: 'https://hooks.example.internal/slack-team'

  - name: 'oneuptime-oncall'
    webhook_configs:
      - url: 'https://oneuptime.com/heartbeat/YOUR_SECRET_KEY'
        send_resolved: true
```

### Multi-Region Maintenance Windows

If you run regional clusters that patch at 03:00-05:00 local time in each region, define one named `time_interval` per region and match on the cluster's `region` label. Do **not** bundle multiple regions' specs into a single `mute_time_intervals` name attached to a shared route, or patching in `Asia/Tokyo` will also mute production alerts in `America/New_York`:

```yaml
time_intervals:
  - name: regional-maintenance-us-east
    time_intervals:
      - weekdays: ['sunday']
        times:
          - start_time: '03:00'
            end_time: '05:00'
        location: 'America/New_York'

  - name: regional-maintenance-eu-central
    time_intervals:
      - weekdays: ['sunday']
        times:
          - start_time: '03:00'
            end_time: '05:00'
        location: 'Europe/Berlin'

  - name: regional-maintenance-ap-northeast
    time_intervals:
      - weekdays: ['sunday']
        times:
          - start_time: '03:00'
            end_time: '05:00'
        location: 'Asia/Tokyo'

route:
  receiver: 'default-pager'
  routes:
    - receiver: 'default-pager'
      matchers: ['region="us-east"']
      mute_time_intervals: ['regional-maintenance-us-east']
    - receiver: 'default-pager'
      matchers: ['region="eu-central"']
      mute_time_intervals: ['regional-maintenance-eu-central']
    - receiver: 'default-pager'
      matchers: ['region="ap-northeast"']
      mute_time_intervals: ['regional-maintenance-ap-northeast']
```

## Three Routing Pitfalls That Cause Unexpected 3 AM Pages

Even when your `time_intervals` block is syntactically perfect, three Alertmanager routing rules routinely trip up teams.

### 1. Root `route` Rejects `mute_time_intervals` and `active_time_intervals`

Alertmanager explicitly forbids attaching time intervals to the root `route` node (`config/config.go`, lines 691-697). Attempting to do so fails startup and `amtool check-config`:

```text
Checking '/etc/am-test/err-root-mute.yml'  FAILED: root route must not have any mute time intervals
```

If you genuinely need a catch-all recurring mute window across all alerts, add a child route with empty matchers under `route.routes`:

```yaml
route:
  receiver: 'oneuptime-oncall'
  group_by: ['alertname', 'cluster']
  routes:
    # Catch-all child route (empty matchers) applies mute_time_intervals globally
    - receiver: 'oneuptime-oncall'
      mute_time_intervals:
        - sunday-global-maint-ny
```

### 2. Child Routes Do Not Inherit `mute_time_intervals` or `active_time_intervals`

Unlike `receiver`, `group_by`, `group_wait`, `group_interval`, and `repeat_interval`, time intervals are **never inherited** from a parent route to nested child routes. In `dispatch/route.go` (lines 113-114), Alertmanager unconditionally overwrites them with each route's own slice:

```go
opts.MuteTimeIntervals = cr.MuteTimeIntervals
opts.ActiveTimeIntervals = cr.ActiveTimeIntervals
```

If a parent route sets `mute_time_intervals: [weekly-db-maintenance-ny]` and a nested child route for `severity="critical"` omits `mute_time_intervals`, the critical route has **no mute intervals at all**.

We verified this live against `quay.io/prometheus/alertmanager:v0.35.1` by posting both a `warning` alert (matched by the parent route) and a `critical` alert (matched by a nested child route that omitted `mute_time_intervals`), then querying `/api/v2/alerts/groups?muted=true` (where `muted=true` is the default and includes muted groups alongside active ones):

```json
[
  {
    "alertname": "PostgresCritical",
    "state": "active",
    "mutedBy": []
  },
  {
    "alertname": "PostgresWarning",
    "state": "suppressed",
    "mutedBy": [
      "always-muted-ny"
    ]
  }
]
```

Always repeat `mute_time_intervals` (or `active_time_intervals`) explicitly on every nested child route that should share the schedule:

```yaml
routes:
  - receiver: 'db-slack'
    matchers:
      - service="postgres"
    mute_time_intervals:
      - weekly-db-maintenance-ny
    routes:
      - receiver: 'oneuptime-oncall'
        matchers:
          - severity="critical"
        # Required: nested child routes do not inherit mute_time_intervals
        mute_time_intervals:
          - weekly-db-maintenance-ny
```

### 3. A Muted Route Still Ends Route Matching Unless `continue: true`

Muting happens in the notification pipeline, **after** route matching has already finished. When an alert matches a muted route whose `continue` is `false` (the default), Alertmanager does **not** fall through to later sibling routes. That is why, in the production config above, the unmuted `maintenance-audit-slack` route sits **above** `oneuptime-oncall` with `continue: true`.

## What Happens to Alerts That Fire During a Maintenance Window

`mute_time_intervals` only suppresses outgoing notifications. Prometheus keeps evaluating alerting rules, and Alertmanager keeps ingesting, grouping, and tracking alerts in memory.

What happens when the window ends depends on Alertmanager's aggregation group loop (`dispatch/dispatch.go`) and notification deduplication log (`notify/dedup_stage.go`):

```mermaid
sequenceDiagram
    participant Prom as Prometheus
    participant Disp as Alertmanager Dispatcher
    participant Mute as TimeMuteStage (03:00-05:00 NY)
    participant Dedup as DedupStage and nflog
    participant Hook as On-Call Webhook

    Note over Prom,Hook: Scenario A - Alert fires and resolves before 05:00 NY
    Prom->>Disp: 03:15 NY - PostgresDown firing
    Disp->>Mute: Flush after group_wait
    Mute-->>Disp: Suppressed (err=nil, nflog not updated)
    Prom->>Disp: 04:40 NY - PostgresDown resolved
    Disp->>Mute: 04:45 NY - Next group_interval flush
    Mute-->>Disp: Suppressed (err=nil)
    Disp->>Disp: aggrGroup.flush deletes resolved alert and destroys empty group

    Note over Prom,Hook: Scenario B - Alert stays firing past 05:00 NY
    Prom->>Disp: 03:20 NY - ReplicaLagHigh firing
    Disp->>Mute: 03:20-04:59 NY - Flushes every group_interval (5m)
    Mute-->>Disp: All suppressed (nflog has no entry)
    Disp->>Mute: 05:03 NY - Next group_interval flush
    Mute->>Dedup: Passes (window ended)
    Dedup->>Hook: ReasonFirstNotification - Pages immediately
```

Three concrete rules follow directly from `dispatch/dispatch.go`, `notify/mute.go`, and `notify/dedup_stage.go` (all verified live on `v0.35.1`):

1. **Still firing when the window closes**: Because no notification was written to `nflog` during the mute window, the **first `group_interval` tick after `end_time`** triggers `ReasonFirstNotification` immediately. You do **not** wait for `repeat_interval` (4 hours). With `group_interval: 5m`, a broken maintenance job that leaves a service down at `05:00` pages on-call by `05:05` at the latest. (See [How to Debug Late Alertmanager Reminder Notifications](https://oneuptime.com/blog/post/2026-11-15-how-to-debug-late-alertmanager-reminder-notifications/view) for how `group_interval` ticks drive notification timing.)
2. **Resolved before the window closes**: Because `TimeMuteStage.Exec` returns `err == nil` when it suppresses a flush (`notify/mute.go`, line 237), `aggrGroup.flush` (`dispatch/dispatch.go`, lines 988-997) treats the flush as handled and calls `DeleteIfNotModified(resolvedSlice, true)` on the next `group_interval` tick inside the window, removing the resolved alert and destroying the empty group. Even if the alert resolves right before `end_time` so the flush lands after `05:00`, `DedupStage.needsUpdate` sees zero firing alerts and no prior firing entry in `nflog` and returns `ReasonDoNotNotify`. Either way, on-call receives neither a firing page nor a confusing standalone "RESOLVED" message.
3. **Already firing before maintenance started, then resolved during maintenance (important caveat)**: That same `err == nil` behavior in `aggrGroup.flush` means the resolved alert is **deleted on the first `group_interval` tick after it resolves inside the mute window**, before the window closes. Unless the alert resolves within the final `group_interval` right before `end_time`, **no resolution notification is sent after `end_time`** - the pre-existing incident in OneUptime or PagerDuty will remain open until closed manually or by an auto-resolve timeout. Acknowledge or clear pre-existing alerts before planned maintenance starts if you rely on `send_resolved: true`.

## Daylight Saving Time (DST) Edge Cases and `tzdata` Pitfalls

Because `ContainsTime` checks the local wall clock `(t.Hour()*60 + t.Minute())` after converting `now.UTC()` with `t.In(loc)`, DST transitions work automatically for normal hours - **but windows that overlap the local DST transition band shrink, vanish, or stretch twice a year**.

```mermaid
flowchart LR
    subgraph SF["Spring Forward - 2026-03-08 (America/New_York)"]
        SF1["01:00-01:59 EST (UTC 06:00-06:59)"] --> SF2["02:00-02:59 DOES NOT EXIST"]
        SF2 --> SF3["03:00-03:59 EDT (UTC 07:00-07:59)"]
    end
    subgraph FB["Fall Back - 2026-11-01 (America/New_York)"]
        FB1["01:00-01:59 EDT (UTC 05:00-05:59)"] --> FB2["01:00-01:59 EST REPEATS (UTC 06:00-06:59)"]
        FB2 --> FB3["02:00-02:59 EST (UTC 07:00-07:59)"]
    end
```

Simulating Alertmanager's exact `ContainsTime` minute check across 2026 transitions highlights why the choice of start hour matters:

| Time Zone | Configured Window | Date / Event | Actual Muted Duration | Actual UTC Range | Operational Impact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `America/New_York` | `03:00` - `05:00` | `2026-01-11` (Winter EST) | **120 min** | `08:00Z` - `10:00Z` | Normal 2-hour window |
| `America/New_York` | `03:00` - `05:00` | `2026-03-08` (Spring forward) | **120 min** | `07:00Z` - `09:00Z` | Automatically shifts 1h earlier in UTC; zero lost minutes |
| `America/New_York` | `03:00` - `05:00` | `2026-11-01` (Fall back) | **120 min** | `08:00Z` - `10:00Z` | Automatically shifts 1h later in UTC; zero extra minutes |
| `America/New_York` | `02:00` - `03:00` | `2026-03-08` (Spring forward) | **0 min** | None | **Entire mute window disappears** |
| `America/New_York` | `02:00` - `04:00` | `2026-03-08` (Spring forward) | **60 min** | `07:00Z` - `08:00Z` | Shrinks by 1 hour |
| `America/New_York` | `01:00` - `03:00` | `2026-03-08` (Spring forward) | **60 min** | `06:00Z` - `07:00Z` | Shrinks by 1 hour |
| `America/New_York` | `01:00` - `03:00` | `2026-11-01` (Fall back) | **180 min** | `05:00Z` - `08:00Z` | Stretches by 1 hour (`01:xx` runs twice) |
| `Europe/Berlin` | `02:00` - `03:00` | `2026-03-29` (Spring forward) | **0 min** | None | **Entire mute window disappears** |
| `Europe/Berlin` | `02:00` - `04:00` | `2026-10-25` (Fall back) | **180 min** | `00:00Z` - `03:00Z` | Stretches by 1 hour (`02:xx` runs twice) |
| `Europe/Berlin` | `03:00` - `05:00` | `2026-10-25` (Fall back) | **120 min** | `02:00Z` - `04:00Z` | Safe - completely outside EU transition band |
| `Etc/GMT+5` | `03:00` - `05:00` | `2026-07-12` (Summer) | **120 min** | `08:00Z` - `10:00Z` | **Bug**: fixed UTC-5 never shifts for DST (`04:00-06:00 EDT`) |

### Four Rules for DST-Safe Configurations

1. **Schedule recurring fixed-duration windows outside the local DST band.** Starting at `03:00` or later in North America and Europe (`03:00` to `05:00`) guarantees an identical 120-minute window on all 52 Sundays of the year while still following DST automatically.
2. **Always use canonical `Area/Location` IANA names.** In `quay.io/prometheus/alertmanager:v0.35.1`, `EST` and `EST5EDT` fail `amtool check-config` with `unknown time zone`. Meanwhile `Etc/GMT+5` passes validation, uses POSIX's inverted sign convention (`GMT+5` means UTC-5), and **never observes DST**.
3. **Avoid `location: 'Local'` in containers.** Inside `quay.io/prometheus/alertmanager:v0.35.1`, the container clock defaults to `UTC` with `TZ` unset, so `location: 'Local'` silently evaluates as UTC unless every replica sets `TZ` or mounts `/etc/localtime`. Explicit IANA names make the config portable across clusters and CI validation.
4. **Watch out for missing `tzdata` in custom container images or Windows hosts.** Upstream Alertmanager `v0.35.1` builds with `-tags netgo` (`.promu.yml`) and does **not** embed Go's `time/tzdata` package. The official `quay.io/prometheus/alertmanager:v0.35.1` image works because its `quay.io/prometheus/busybox` base ships `/usr/share/zoneinfo`. When we tested `amtool check-config` against the same binary with an empty `/usr/share/zoneinfo`, it immediately failed:

```text
Checking '/etc/am-test/prod-maintenance.yml'  FAILED: unknown time zone America/New_York
```

If you repackage `/bin/alertmanager` into a `FROM scratch` or minimal distroless image, copy `/usr/share/zoneinfo` into the image (or set `ZONEINFO=/path/to/zoneinfo.zip` on Windows and minimal Linux images).

## Kubernetes and Prometheus Operator (`v0.95.2`): The `AlertmanagerConfig` `location` Gap

If you run Alertmanager via Prometheus Operator on Kubernetes, check your CRD schema before reaching for `AlertmanagerConfig`.

In **Prometheus Operator `v0.95.2`** (verified directly against `pkg/apis/monitoring/v1alpha1/alertmanager_config_types.go` and `pkg/apis/monitoring/v1beta1/alertmanager_config_types.go`), neither `v1alpha1` (`spec.muteTimeIntervals[].timeIntervals[]`) nor `v1beta1` (`spec.timeIntervals[].timeIntervals[]`) exposes a `location` field yet (tracked upstream in [prometheus-operator#5512](https://github.com/prometheus-operator/prometheus-operator/issues/5512)). In addition, Prometheus Operator prefixes every `muteTimeIntervals` and `activeTimeIntervals` name inside an `AlertmanagerConfig` route with `<namespace>/<name>/` (`pkg/alertmanager/amcfg.go`), so an `AlertmanagerConfig` route cannot reference an interval defined in the global Secret.

However, Prometheus Operator **does** preserve `location` in the base Alertmanager configuration Secret (`spec.configSecret`) whenever your Alertmanager version is `>= 0.25.0` (`pkg/alertmanager/amcfg.go`, lines 3563-3576).

For local-timezone maintenance windows with Prometheus Operator `v0.95.2`, put the `time_intervals` and their routes in the `Alertmanager` `configSecret`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: alertmanager-main-config
  namespace: monitoring
type: Opaque
stringData:
  alertmanager.yaml: |
    global:
      resolve_timeout: 5m

    time_intervals:
      - name: weekly-db-maintenance-ny
        time_intervals:
          - weekdays: ['sunday']
            times:
              - start_time: '03:00'
                end_time: '05:00'
            location: 'America/New_York'

    route:
      receiver: 'default-slack'
      group_by: ['alertname', 'namespace', 'service']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      routes:
        - receiver: 'oneuptime-oncall'
          matchers:
            - service="postgres"
            - severity="critical"
          mute_time_intervals:
            - weekly-db-maintenance-ny

    receivers:
      - name: 'default-slack'
        webhook_configs:
          - url: 'https://hooks.example.internal/slack-default'
      - name: 'oneuptime-oncall'
        webhook_configs:
          - url: 'https://oneuptime.com/heartbeat/YOUR_SECRET_KEY'
            send_resolved: true
---
apiVersion: monitoring.coreos.com/v1
kind: Alertmanager
metadata:
  name: main
  namespace: monitoring
spec:
  version: v0.35.1
  replicas: 3
  configSecret: alertmanager-main-config
```

You can still use `v1beta1` `AlertmanagerConfig` resources for UTC-only or fixed-offset schedules (such as `Asia/Tokyo`, which does not observe DST and stays permanently at UTC+9), and migrate to `location` inside `AlertmanagerConfig` once Prometheus Operator ships CRD support.

## Choosing the Right Maintenance Suppression Layer (and Coordinating with OneUptime)

Alertmanager `time_intervals` are one of four ways to handle planned maintenance across a Prometheus and incident-management stack. Pick the layer that matches the lifecycle of your maintenance:

| Mechanism | Timezone & DST Aware | Recurrence | Alert Still Fires in Prometheus? | Status Page & Stakeholder Comms | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Alertmanager `time_intervals`** | Yes (IANA `location`) | Native (weekly, monthly, dates) | Yes (visible as `suppressed`) | No | Predictable, recurring local-time maintenance windows |
| **Alertmanager Silences** | UI converts to UTC; API takes fixed RFC3339 timestamps | One-off (needs external automation) | Yes (visible as `suppressed`) | No | Ad-hoc maintenance, emergency patching, cluster upgrades |
| **PromQL `unless` exclusion** | Depends on exporter metric | Dynamic (controller-driven) | No (alert instance cleared) | No | Node drains or dynamic maintenance driven by a controller metric |
| **OneUptime Scheduled Maintenance** | Yes (timezone-aware UI & templates) | Native (one-off & recurring templates) | N/A (incident & monitor layer) | Yes (status page + subscriber emails/SMS/webhooks) | Customer communication, monitor suppression, incident timeline |

If you need dynamic per-target exclusion in PromQL, see [How to Exclude Maintenance Targets from a Prometheus Alerting Rule with unless](https://oneuptime.com/blog/post/2026-11-21-prometheus-maintenance-unless/view). For ad-hoc cluster upgrades where start and end times change every sprint, see [How to Create Alertmanager Silences Programmatically During K8s Maintenance](https://oneuptime.com/blog/post/2026-02-09-alertmanager-silences-maintenance-windows/view).

In production, teams running Prometheus alongside [OneUptime Incident Management](https://oneuptime.com/product/incident-management) and [OneUptime Status Pages](https://oneuptime.com/product/status-page) route Alertmanager webhooks to a [OneUptime Incoming Request monitor Heartbeat URL](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager) and pair Alertmanager `time_intervals` with [OneUptime recurring Scheduled Maintenance](https://oneuptime.com/docs/en/scheduled-maintenance/templates) events so both layers stay aligned:

```mermaid
flowchart LR
    P["Prometheus Rules"] --> AM["Alertmanager v0.35.1"]
    AM -->|"continue: true (always)"| SL["Maintenance Audit Slack"]
    AM -->|"Muted 03:00-05:00 America/New_York"| WH["OneUptime Incoming Request Monitor"]
    WH --> INC["OneUptime Incident & On-Call Paging"]
    SM["OneUptime Recurring Scheduled Maintenance (03:00-05:00 America/New_York)"] --> SP["Public / Private Status Page & Subscriber Notices"]
    INC --> SP
```

Alertmanager stops noisy paging webhooks during the recurring local-timezone window (while still paging within one `group_interval` if a service stays broken after `05:00`), and OneUptime publishes scheduled maintenance notices and timelines to customers on your status page.

## Validating and Testing Local-Timezone Intervals Before Sunday Night

Never wait for a Sunday 03:00 maintenance window (or DST change) to find out a route or timezone string is broken. Run three checks in CI and staging.

### 1. Validate Config Syntax, IANA Time Zones, and Route Matching with `amtool`

Run `amtool check-config` using the exact Alertmanager image version you deploy in production so it loads the same `/usr/share/zoneinfo` database:

```bash
docker run --rm --entrypoint /bin/amtool \
  -v "$PWD/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro" \
  quay.io/prometheus/alertmanager:v0.35.1 \
  check-config /etc/alertmanager/alertmanager.yml
```

Expected output:

```text
Checking '/etc/alertmanager/alertmanager.yml'  SUCCESS
Found:
 - global config
 - route
 - 0 inhibit rules
 - 4 receivers
 - 0 templates
```

Then verify your label matchers and `continue: true` path with `amtool config routes test`:

```bash
docker run --rm --entrypoint /bin/amtool \
  -v "$PWD/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro" \
  quay.io/prometheus/alertmanager:v0.35.1 \
  config routes test --config.file=/etc/alertmanager/alertmanager.yml --tree \
  service=postgres severity=critical cluster=us-east-1
```

Expected output:

```text
Matching routes:
.
└── default-route
    ├── {service="postgres"}  receiver: maintenance-audit-slack
    └── {service="postgres",severity="critical"}  receiver: oneuptime-oncall


maintenance-audit-slack,oneuptime-oncall
```

> **Important limitation of `amtool`:** In Alertmanager `v0.35.1`, neither `amtool config routes show` nor `amtool config routes test` prints or evaluates `mute_time_intervals` or `active_time_intervals` (`cli/routing.go` and `cli/test_routing.go`). Passing `routes test` only proves the alert reaches the route - not that the time interval matches the right wall-clock minutes.

### 2. Audit DST Transitions Across the Full Year

Use this zero-dependency Python 3 (`zoneinfo`) script to mirror `timeinterval/timeinterval.go`'s exact minute-of-day comparison across every minute of a calendar year and flag any spring-forward shrink or fall-back stretch:

```python
#!/usr/bin/env python3
"""Simulate Alertmanager TimeInterval.ContainsTime across a full local year for DST anomalies."""
import sys
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

WEEKDAYS = {
    "monday": 0, "tuesday": 1, "wednesday": 2, "thursday": 3,
    "friday": 4, "saturday": 5, "sunday": 6,
}

def parse_hhmm(value: str) -> int:
    hh, mm = map(int, value.split(":"))
    return hh * 60 + mm

def audit_window(tz_name: str, weekday: str, start_str: str, end_str: str, year: int) -> None:
    tz = ZoneInfo(tz_name)
    target_wd = WEEKDAYS[weekday.lower()]
    start_min = parse_hhmm(start_str)
    end_min = parse_hhmm(end_str)
    if not (0 <= start_min < end_min <= 1440):
        raise SystemExit("start_time must be earlier than end_time within 00:00-24:00 (split overnight ranges)")
    expected_mins = end_min - start_min

    # Pad +/- 1 day in UTC so Jan 1 and Dec 31 in any timezone are covered completely
    cur = datetime(year, 1, 1, 0, 0, tzinfo=timezone.utc) - timedelta(days=1)
    end = datetime(year + 1, 1, 1, 0, 0, tzinfo=timezone.utc) + timedelta(days=1)
    by_local_date = {}

    while cur < end:
        local = cur.astimezone(tz)
        if local.year == year and local.weekday() == target_wd:
            day_key = local.date().isoformat()
            by_local_date.setdefault(day_key, [])
            minute_of_day = local.hour * 60 + local.minute
            if start_min <= minute_of_day < end_min:
                by_local_date[day_key].append(cur)
        cur += timedelta(minutes=1)

    anomalies = []
    offsets_seen = {}
    for day_key, mins in sorted(by_local_date.items()):
        if mins:
            span = f"{mins[0].strftime('%H:%MZ')}-{(mins[-1] + timedelta(minutes=1)).strftime('%H:%MZ')}"
            offsets_seen.setdefault(span, day_key)
        else:
            span = "NONE"
        if len(mins) != expected_mins:
            anomalies.append((day_key, len(mins), span))

    print(f"Window: {weekday} {start_str}-{end_str} ({tz_name}) in {year} | Expected: {expected_mins} min")
    print("Observed UTC spans (first date seen):")
    for span, first_day in offsets_seen.items():
        print(f"  {span} (e.g. {first_day})")
    if anomalies:
        print("DST duration anomalies detected:")
        for day_key, actual, span in anomalies:
            print(f"  WARNING {day_key}: {actual} min muted (UTC {span})")
    else:
        print("No DST duration anomalies detected across all occurrences.")

if __name__ == "__main__":
    if len(sys.argv) != 6:
        print("Usage: verify_window.py <IANA_TZ> <weekday> <HH:MM> <HH:MM> <year>")
        sys.exit(1)
    audit_window(sys.argv[1], sys.argv[2], sys.argv[3], sys.argv[4], int(sys.argv[5]))
```

Compare a window inside the DST transition band against a DST-safe window:

```bash
python3 verify_window.py America/New_York sunday 02:00 04:00 2026
python3 verify_window.py America/New_York sunday 03:00 05:00 2026
```

Output:

```text
Window: sunday 02:00-04:00 (America/New_York) in 2026 | Expected: 120 min
Observed UTC spans (first date seen):
  07:00Z-09:00Z (e.g. 2026-01-04)
  07:00Z-08:00Z (e.g. 2026-03-08)
  06:00Z-08:00Z (e.g. 2026-03-15)
DST duration anomalies detected:
  WARNING 2026-03-08: 60 min muted (UTC 07:00Z-08:00Z)

Window: sunday 03:00-05:00 (America/New_York) in 2026 | Expected: 120 min
Observed UTC spans (first date seen):
  08:00Z-10:00Z (e.g. 2026-01-04)
  07:00Z-09:00Z (e.g. 2026-03-08)
No DST duration anomalies detected across all occurrences.
```

### 3. Verify Runtime Suppression via API v2 and Self-Monitoring Metrics

During a live maintenance window (or in a staging Alertmanager with a temporary interval covering the current minute), inspect time-muted alerts through `/api/v2/alerts/groups?muted=true` and filter on `.status.mutedBy`:

```bash
curl -s 'http://localhost:9093/api/v2/alerts/groups?muted=true' | \
  jq '[.[].alerts[] | select(.status.mutedBy | length > 0) | {alertname: .labels.alertname, state: .status.state, mutedBy: .status.mutedBy}]'
```

(`muted=true` is the API default and includes muted groups alongside active ones; filter on `.status.mutedBy` in `jq` rather than passing `active=false`, because `api/v2/api.go` evaluates `active=false` before time-interval muting and excludes time-muted alerts.)

Output when the route is actively muted:

```json
[
  {
    "alertname": "PostgresHighConnections",
    "state": "suppressed",
    "mutedBy": [
      "weekly-db-maintenance-ny"
    ]
  }
]
```

Then confirm Alertmanager's own suppression counter (`notify/metrics.go`) is incrementing as expected:

```promql
sum by (reason) (
  increase(alertmanager_notifications_suppressed_total{reason=~"mute_time_interval|active_time_interval"}[15m])
)
```

In a live `v0.35.1` instance during an active mute window, `/metrics` exposes:

```text
alertmanager_notifications_suppressed_total{reason="mute_time_interval"} 1
```

And with `--log.level=debug`, Alertmanager logs the exact suppression decision from `notify/mute.go`:

```text
level=DEBUG source=mute.go:235 msg="Notifications not sent, route is within mute time" component=dispatcher alerts=1
```

## Troubleshooting Common Errors

| Symptom or Exact Error (`v0.35.1`) | Root Cause | Fix |
| :--- | :--- | :--- |
| `root route must not have any mute time intervals` (or `... active time intervals`) | `mute_time_intervals` or `active_time_intervals` placed on top-level `route` | Move it to a child entry under `route.routes` (empty matchers work for a catch-all child route) |
| `field location not found in type config.plain` | `location` placed next to `name:` instead of inside a `- time_intervals` spec item | Indent `location:` inside each item under `time_intervals:` |
| `start time cannot be equal or greater than end time` | `start_time >= end_time`, usually from an overnight range like `23:00` to `02:00` | Split into two specs (`23:00`-`24:00` on day N and `00:00`-`02:00` on day N+1) with the same `location` |
| `unknown time zone EST` or `unknown time zone America/NewYork` | Non-IANA abbreviation, typo, or missing `/usr/share/zoneinfo` in a minimal image | Use canonical IANA `Area/Location` (`America/New_York`) and ensure `/usr/share/zoneinfo` (or `ZONEINFO`) exists |
| `undefined time interval "..." used in route` | Route references a name missing from top-level `time_intervals` | Match the exact `name:` string in `time_intervals` and re-run `amtool check-config` |
| Child route still pages during maintenance | `mute_time_intervals` is **not inherited** from parent routes (`dispatch/route.go`) | Repeat `mute_time_intervals` explicitly on every nested child route |
| Maintenance muted at UTC time instead of local time | Omitted `location`, or used `location: 'Local'` inside a UTC container | Set an explicit IANA `location` string on every spec |
| Alert muted 1h too short or 1h too long twice a year | Window overlaps local DST transition band (`01:00`-`03:00`) | Shift recurring windows outside the transition band (e.g. `03:00`-`05:00`) and verify with `verify_window.py` |
| `AlertmanagerConfig` CRD rejects `location` | Prometheus Operator `v0.95.2` CRD schema does not include `location` yet | Define local-timezone `time_intervals` and their routes in `Alertmanager.spec.configSecret` |

## Summary Checklist

- Define schedules under top-level `time_intervals` (not the deprecated top-level `mute_time_intervals`) with an explicit canonical IANA `location` on every spec entry.
- Place `mute_time_intervals` and `active_time_intervals` only on child routes, and repeat them explicitly on any nested sub-routes that should inherit the window.
- Schedule fixed-duration recurring maintenance outside the local `01:00`-`03:00` DST transition band (such as `03:00`-`05:00`), and run a full-year DST check before deploying.
- On Prometheus Operator `v0.95.2`, put local-timezone `time_intervals` in `Alertmanager.spec.configSecret` until `AlertmanagerConfig` adds `location` support.
- Validate configs with `amtool check-config` inside your production Alertmanager container image, verify runtime behavior with `/api/v2/alerts/groups?muted=true` and `alertmanager_notifications_suppressed_total`, and align your schedule with [OneUptime Scheduled Maintenance](https://oneuptime.com/product/status-page) so customers and on-call engineers see the same window.

## References

- [Prometheus Alertmanager Configuration (`time_interval` and `route`)](https://prometheus.io/docs/alerting/latest/configuration/)
- [Prometheus Alertmanager Concepts](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Alertmanager `v0.35.1` `timeinterval/timeinterval.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/timeinterval/timeinterval.go)
- [Alertmanager `v0.35.1` `dispatch/route.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/dispatch/route.go)
- [Alertmanager `v0.35.1` `notify/mute.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/notify/mute.go)
- [Prometheus Operator Issue #5512: Add `location` to `AlertmanagerConfig`](https://github.com/prometheus-operator/prometheus-operator/issues/5512)
- [OneUptime Prometheus Alertmanager Integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager)
- [OneUptime Scheduled Maintenance Templates & Recurring Events](https://oneuptime.com/docs/en/scheduled-maintenance/templates)
- [OneUptime Documentation](https://oneuptime.com/docs)
