# How to Remove Stale Recording Rules After Deleting a PrometheusRule

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Prometheus Operator, PrometheusRule, Kubernetes, TSDB, Observability

Description: Find out why deleted PrometheusRule recording rules linger in Prometheus Operator ConfigMaps or TSDB, verify active removal, and purge historical series safely.

You run `kubectl delete prometheusrule payments-legacy-rules -n payments`, confirm the custom resource is gone, and open Prometheus or Grafana a few minutes later. The old recording rule metric is still returning values, still showing up in dashboards, and still appearing in metric autocomplete.

This happens because "stale recording rules" live in **two separate layers** after a `PrometheusRule` is deleted:

1. **The active rule and ConfigMap pipeline (Layer 1):** Prometheus Operator has to reconcile the deletion, regenerate its `prometheus-<name>-rulefiles-<index>` ConfigMaps, wait for kubelet to project the updated volume into the Prometheus Pod, and rely on `prometheus-config-reloader` to trigger a successful `POST /-/reload`. If any stage stalls, or if `/-/reload` fails and Prometheus rolls back to the previous rule set, Prometheus keeps evaluating the deleted rule.
2. **The historical TSDB and staleness layer (Layer 2):** Even after Prometheus reloads cleanly and removes the rule from `/api/v1/rules`, previously recorded samples do not vanish immediately. Depending on whether the removal happened via a hot reload or a Pod restart, instant queries keep returning the last sample for up to `2 * interval` or the full `5m` `--query.lookback-delta`, range queries keep returning historical data until TSDB retention expires, and metadata endpoints keep listing the metric name.

This guide covers both layers using **Prometheus Operator `v0.95.2`** and **Prometheus `v3.16.0`**. Every reload rollback, `2 * interval` staleness timing, post-restart `5m` lookback check, `delete_series` call, and `clean_tombstones` result below was reproduced live in Docker against `prom/prometheus:v3.16.0`. Kubernetes cluster commands were not executed against a live cluster; Prometheus Operator ConfigMap sync and `prometheus-config-reloader` behavior were verified directly against the pinned `v0.95.2` source code.

## Two Layers Where Deleted Recording Rules Linger

Before running TSDB deletion commands or restarting Pods, trace the full path from `kubectl delete` to a PromQL query:

```mermaid
flowchart TD
    Del["kubectl delete prometheusrule"] --> Op["Prometheus Operator v0.95.2 reconciles"]
    Op --> CM["PrometheusRuleSyncer updates prometheus-NAME-rulefiles-N ConfigMaps"]
    CM --> Kubelet["kubelet updates projected volume under /etc/prometheus/rules/"]
    Kubelet --> Reloader["config-reloader detects change and calls POST /-/reload"]
    Reloader -->|"Reload fails"| Keep["Prometheus keeps previous rule set in memory (Layer 1 stale)"]
    Reloader -->|"Reload succeeds"| Drop["Rule removed from /api/v1/rules"]
    Drop --> Stale["Staleness window: 2 * interval on hot reload, or 5m lookback-delta on restart"]
    Stale --> TSDB["Historical samples and head metadata remain in TSDB until retention or purge (Layer 2 stale)"]
```

Treating a Layer 1 failure like a Layer 2 problem (for example, calling `delete_series` while Prometheus is still evaluating the rule) only clears data for a few seconds until the next rule evaluation writes fresh samples back into TSDB. Conversely, restarting Pods or deleting ConfigMaps when the rule is already gone from `/api/v1/rules` will not erase historical TSDB blocks.

| Dimension | Layer 1: Active Rule Pipeline | Layer 2: Historical TSDB and Staleness |
| :--- | :--- | :--- |
| **Root cause** | Operator reconciliation stuck, duplicate `PrometheusRule`, orphaned ConfigMap, kubelet delay, or failed `/-/reload` rollback | Normal staleness delay (`2 * interval` or `5m` lookback), historical TSDB blocks, or in-memory head metadata |
| **Visible in `/api/v1/rules?type=record`** | **Yes** | **No** |
| **New samples still written?** | **Yes**, on every group `interval` | **No**, evaluation has stopped |
| **Instant query (`/api/v1/query`)** | Returns fresh samples indefinitely | Clears after up to `2 * interval` (whole-group hot reload) or `--query.lookback-delta` (`5m`, Pod restart) |
| **Range query (`/api/v1/query_range`)** | Returns fresh and historical samples | Returns historical samples until retention expires or `delete_series` runs |
| **How to fix immediately** | Unblock operator sync, remove duplicate or orphan rules, fix reload error, trigger `/-/reload` | Wait for staleness/retention, or purge via `/api/v1/admin/tsdb/delete_series` and `clean_tombstones` |

## Step 1: Separate Active Evaluation from TSDB History

Port-forward to a Prometheus Pod and query `/api/v1/rules?type=record` first. That single request tells you which layer you are dealing with.

```bash
kubectl -n monitoring port-forward pod/prometheus-main-0 9090:9090
```

In a second terminal, check whether the recording rule is still registered in the rule manager and whether TSDB still holds samples for it:

```bash
# 1. Check active recording rules in memory (Layer 1)
curl -sS "http://127.0.0.1:9090/api/v1/rules?type=record" \
  | jq '.data.groups[] | {file, group: .name, interval, rules: [.rules[].name]}'

# 2. Check whether instant queries still return a current sample
curl -sS --data-urlencode 'query=job:legacy_up_targets:sum' \
  "http://127.0.0.1:9090/api/v1/query" | jq '.data.result'

# 3. Check whether Prometheus's last config reload succeeded
curl -sS --data-urlencode 'query=prometheus_config_last_reload_successful' \
  "http://127.0.0.1:9090/api/v1/query" | jq '.data.result'
```

Use this decision flow based on the response:

```mermaid
flowchart LR
    Start["Query /api/v1/rules?type=record"] --> Active{"Is the deleted rule still listed?"}
    Active -->|"Yes"| L1["Layer 1 problem: fix Operator, ConfigMap, kubelet, or /-/reload"]
    Active -->|"No"| Instant{"Does /api/v1/query still return samples?"}
    Instant -->|"Yes"| Wait["Inside 2 * interval wait or 5m lookback-delta window"]
    Instant -->|"No"| Range{"Do range queries or high cardinality need immediate removal?"}
    Range -->|"No"| Done["Done: historical blocks age out at TSDB retention"]
    Range -->|"Yes"| Purge["Layer 2 purge: enableAdminAPI + delete_series + clean_tombstones"]
```

## Fixing Layer 1: Deleted Rules Still Evaluating in `/api/v1/rules`

In Prometheus Operator `v0.95.2` ([`pkg/prometheus/server/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/rules.go), [`pkg/operator/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go), and [`pkg/prometheus/server/statefulset.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/statefulset.go)), deleting a `PrometheusRule` triggers a four-step chain:

1. The `PrometheusRule` informer enqueues a reconciliation of the `Prometheus` custom resource.
2. `selectPrometheusRules` collects matching rules across namespaces selected by `spec.ruleNamespaceSelector` and `spec.ruleSelector`, serializing each valid rule under the collision-safe ConfigMap key `<namespace>-<name>-<uid>.yaml`.
3. `PrometheusRuleSyncer.Sync` lists existing ConfigMaps labeled `prometheus-name=<prometheus-name>`, compares the desired rule map against the union of current `cm.Data` entries, packs rules deterministically into `prometheus-<name>-rulefiles-0`, `-1`, and so on (capping each rule file and ConfigMap shard at `MaxConfigMapDataSize`, 512 KiB), creates or updates the desired ConfigMaps first, and deletes any excess shard ConfigMaps afterward. Even when zero rules remain, it keeps an empty `prometheus-<name>-rulefiles-0` ConfigMap.
4. Prometheus mounts at least three optional rule ConfigMap volumes (`optional: true`) under `/etc/prometheus/rules/prometheus-<name>-rulefiles-<index>`, and `prometheus-config-reloader` watches every mounted directory via `--watched-dir`. When kubelet updates the projected volume, the sidecar waits `--delay-interval` (`1s`) and sends `POST http://127.0.0.1:9090/-/reload` (or `SIGHUP` when `spec.reloadStrategy: ProcessSignal` is configured), retrying every `--retry-interval` (`5s`) on failure with a `--watch-interval` (`3m`) periodic fallback ([`cmd/prometheus-config-reloader/main.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/prometheus-config-reloader/main.go)).

When a deleted rule stays in `/api/v1/rules`, check the four failure points along that chain in order.

### 1. Check for Duplicate Rules Across Namespaces or GitOps Re-Creation

Look at the `file` field returned by `/api/v1/rules?type=record`. Because Prometheus Operator names every key `<namespace>-<name>-<uid>.yaml`, the file path immediately tells you which namespace and `PrometheusRule` still owns that recording rule:

```bash
# Search every PrometheusRule across all namespaces for the recording rule name
kubectl get prometheusrule -A -o yaml | grep -n -B 5 -A 3 "job:legacy_up_targets:sum"
```

If `spec.ruleNamespaceSelector: {}` is enabled, another team's `PrometheusRule` in a different namespace can define the exact same recording rule name, or Argo CD / Flux may have re-applied the manifest seconds after your `kubectl delete`. For how `ruleNamespaceSelector` and `ruleSelector` pull rules across namespaces, see [How to Make Prometheus Operator Select PrometheusRule Across Namespaces](https://oneuptime.com/blog/post/2026-12-03-prometheus-operator-select-rules-across-namespaces/view).

### 2. Verify Operator Reconciliation and Generated Rule ConfigMaps

Check the `Prometheus` resource status conditions and inspect the operator-managed rule ConfigMaps:

```bash
# Check Reconciled and Paused status on the Prometheus custom resource
kubectl -n monitoring get prometheus main -o wide
kubectl -n monitoring get prometheus main -o jsonpath='{.status.conditions}{"\n"}'

# List rulefiles ConfigMaps owned by this Prometheus instance
kubectl -n monitoring get configmap -l prometheus-name=main

# Check whether the deleted PrometheusRule key is still inside any rulefiles ConfigMap
kubectl -n monitoring get configmap -l prometheus-name=main -o json \
  | jq '.items[] | {name: .metadata.name, keys: (.data // {} | keys)}'
```

Two common Layer 1 bugs show up here:

- **Reconciliation is paused or failing upstream:** If `spec.paused: true` is set, or if an earlier step in `Operator.sync()` fails (for example, an invalid StorageClass in `CheckStorageClass`, an invalid `spec.version` or malformed label selector in `getSelectedConfigResources`, or missing RBAC on `prometheusrules` or `configmaps`), `createOrUpdateRuleConfigMaps` either never runs or fails before updating the rule ConfigMaps. Inspect operator logs and check `prometheus_operator_syncs{controller="prometheus",status="failed"}` plus `prometheus_operator_managed_resources{controller="prometheus",resource="PrometheusRule"}`.
- **Orphaned or manually mounted rule ConfigMaps:** `PrometheusRuleSyncer.Sync` only manages ConfigMaps matching `prometheus-name=<name>`. If a ConfigMap lost that label, or if an unmanaged `prometheus.yaml` loads rules from a ConfigMap mounted via `spec.configMaps` or custom `rule_files` globs, the operator will never clean it up. List all ConfigMaps matching `rulefiles` in the Prometheus namespace (`kubectl -n monitoring get configmap | grep rulefiles`) and verify every one carries `prometheus-name=<name>` and an ownerReference to the `Prometheus` resource.

### 3. Diagnose Kubelet Projection Delay and `config-reloader` Failures

Once the key disappears from `prometheus-<name>-rulefiles-<index>`, Kubernetes still needs to sync the updated ConfigMap to the Pod filesystem. Per the [Kubernetes ConfigMap documentation](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically), projected ConfigMap volumes update asynchronously, and total latency can be as long as kubelet's periodic sync period (`syncFrequency` in `KubeletConfiguration`, default `1m`) plus the ConfigMap cache propagation delay. (If you mounted a custom rule ConfigMap manually with `subPath`, kubelet never updates it at all; Prometheus Operator avoids `subPath` by mounting the whole ConfigMap directory.)

Verify what is actually on disk inside the Pod and inspect the `config-reloader` sidecar:

```bash
# Confirm the deleted YAML file is gone from the mounted volume inside the Pod
kubectl -n monitoring exec prometheus-main-0 -c prometheus -- \
  ls -la /etc/prometheus/rules/prometheus-main-rulefiles-0/

# Inspect config-reloader logs for reload errors or retry loops
kubectl -n monitoring logs prometheus-main-0 -c config-reloader --tail=50

# Check reloader metrics on port 8080 (reloader_last_reload_successful should be 1)
kubectl -n monitoring exec prometheus-main-0 -c config-reloader -- \
  wget -qO- http://127.0.0.1:8080/metrics | grep -E '^reloader_(last_reload_successful|reloads_failed_total)'
```

### 4. Catch Failed `/-/reload` Rollbacks in Prometheus

Even when the ConfigMap is clean and the deleted `.yaml` file is gone from `/etc/prometheus/rules/`, Prometheus will **keep evaluating the deleted rule** if `POST /-/reload` fails for any reason.

In Prometheus `v3.16.0` ([`rules/manager.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/manager.go)), `Manager.Update()` loads all rule files first; if any single rule file or section of `prometheus.yaml` fails validation, it aborts the reload and restores the previous rule set intact. The [recording rules documentation](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) states this explicitly: changes are only applied if all rule files are well-formatted.

We reproduced this live on `prom/prometheus:v3.16.0` by deleting `/etc/prometheus/rules/payments-legacy-rules.yaml` while a broken sibling file (`broken-sibling.yaml` with `expr: sum(`) was present in the rules directory, then triggering `POST /-/reload`:

```bash
curl -i -X POST http://127.0.0.1:9090/-/reload
```

```text
HTTP/1.1 500 Internal Server Error
failed to reload config: one or more errors occurred while applying the new configuration (--config.file="/etc/prometheus/prometheus.yml")
```

Prometheus logged the exact rollback and kept evaluating both deleted recording rules from the removed file:

```text
level=ERROR source=manager.go:286 msg="loading groups failed" component="rule manager" err="/etc/prometheus/rules/broken-sibling.yaml: 5:15: group \"broken\", rule 1, \"job:broken:rate1m\": could not parse expression: 1:5: parse error: unclosed left parenthesis"
level=ERROR source=main.go:1772 msg="Failed to apply configuration" err="error loading rules, previous rule set restored"
level=ERROR source=main.go:1442 msg="Error reloading config" err="one or more errors occurred while applying the new configuration (--config.file=\"/etc/prometheus/prometheus.yml\")"
```

Querying `/api/v1/rules?type=record` right after that failed reload still returned `/etc/prometheus/rules/payments-legacy-rules.yaml` (`job:legacy_http_requests:rate1m` and `job:legacy_up_targets:sum`), even though the file no longer existed on disk.

In Kubernetes with Prometheus Operator, the operator pre-validates individual `PrometheusRule` specs with `rulefmt.Parse`, so a single bad `PrometheusRule` is normally rejected before entering the ConfigMap. However, `/-/reload` can still fail when a PromQL feature flag or Prometheus version mismatch slips past validation, when a manually mounted rule file contains a syntax error, or when an unrelated scrape config, Secret, or `remote_write` change breaks `prometheus.yaml`.

Check the Prometheus container logs (`kubectl -n monitoring logs prometheus-main-0 -c prometheus --tail=50`) and `prometheus_config_last_reload_successful` (either in PromQL or directly on `/metrics`). Fix the failing config or sibling rule, and either let `config-reloader` retry automatically (every `5s`) or trigger `POST /-/reload` once fixed.

## Fixing Layer 2: Series Persisting in TSDB After a Clean Reload

Once `POST /-/reload` returns `HTTP 200` and `/api/v1/rules?type=record` no longer lists your deleted recording rule, Prometheus has stopped evaluating it. Yet queries can still return data for three distinct reasons in Prometheus `v3.16.0`:

```mermaid
sequenceDiagram
    participant Op as Reload or Restart
    participant RM as Prometheus Rule Manager v3.16.0
    participant TSDB as Prometheus TSDB
    participant Q as PromQL or Grafana

    Note over Op,Q: Path A - Clean hot reload (POST /-/reload) after deleting PrometheusRule
    Op->>RM: Update() removes old rule group (markStale = true)
    Q->>TSDB: GET /api/v1/query (at t < 2 * interval)
    TSDB-->>Q: Still returns last recorded sample
    RM->>RM: Stopped group goroutine waits 2 * interval
    RM->>TSDB: cleanupStaleSeries() appends StaleNaN at reload timestamp
    Q->>TSDB: GET /api/v1/query (at t > 2 * interval)
    TSDB-->>Q: Empty result []
    Q->>TSDB: GET /api/v1/query_range (past window)
    TSDB-->>Q: Still returns historical samples until retention

    Note over Op,Q: Path B - Pod restart or rollout removes rule (no hot reload)
    Op->>RM: Process stops and starts without deleted rule file
    Note over RM,TSDB: No in-memory seriesInPreviousEval, no StaleNaN written
    Q->>TSDB: GET /api/v1/query (up to 5m lookback-delta)
    TSDB-->>Q: Still returns last recorded sample for full 5m
    Q->>TSDB: GET /api/v1/query (after 5m lookback-delta)
    TSDB-->>Q: Empty result []
```

### What Prometheus `v3.16.0` Actually Does with Staleness Markers

Reading [`rules/manager.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/manager.go) and [`rules/group.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/group.go) in Prometheus `v3.16.0` clarifies a widely misunderstood detail about [Prometheus staleness](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness):

- **Deleting an entire `PrometheusRule` with a live hot reload (`POST /-/reload`):** `Manager.Update()` sets `g.markStale = true` on the removed group and stops it. The stopped group launches a goroutine that **sleeps `2 * g.interval`** (giving a renamed rule in another file time to take over the metric name without dropping samples), and then appends a `StaleNaN` marker at the reload timestamp. For a group with `interval: 1m`, instant queries continue returning the old value for 2 minutes after reload; for `interval: 5m` (`2 * interval = 10m`), the default `5m` `--query.lookback-delta` expires from the last sample before the delayed `StaleNaN` write even occurs.
- **Deleting a single rule inside a surviving rule group with a hot reload:** `Group.CopyState()` moves the removed rule's previous series into `g.staleSeries`, and Prometheus writes the `StaleNaN` markers at the end of the group's **next** evaluation cycle (within `1 * g.interval`).
- **Removing a `PrometheusRule` across a Pod restart or rollout (or restarting before `2 * interval` elapses):** `Manager.Stop()` cancels pending staleness goroutines and does not set `markStale`. On startup, Prometheus has no `seriesInPreviousEval` state for the deleted rule, so **no `StaleNaN` marker is ever written**. Instant queries continue returning the last sample for the full `--query.lookback-delta` (default `5m`, configurable on the `Prometheus` CRD via `spec.query.lookbackDelta`).

Here is the live output reproduced on `prom/prometheus:v3.16.0` for both paths (using a `5s` group interval so `2 * interval = 10s`):

```text
# Path A: Clean hot reload after deleting payments-legacy-rules.yaml (interval: 5s)
POST /-/reload -> HTTP 200
Active recording rules AFTER clean reload:
  [('/etc/prometheus/rules/core-rules.yaml', 'core-recording', 'job:prometheus_http_requests:rate1m')]

# 4.4s after reload (< 2 * 5s = 10s): StaleNaN has not been written yet
GET /api/v1/query?query=job:legacy_up_targets:sum
  -> [{"metric": {"__name__": "job:legacy_up_targets:sum", "job": "prometheus"}, "value": [1796307644.778, "1"]}]

# 16.5s after reload (> 2 * 5s = 10s): StaleNaN written; instant query is now empty
GET /api/v1/query?query=job:legacy_up_targets:sum
  -> []

# Historical range queries and metadata STILL return the deleted metric:
GET /api/v1/query_range?query=job:legacy_up_targets:sum&...
  -> 1 series, 16 samples (last sample: [1796307636, "1"])
GET /api/v1/series?match[]=job:legacy_up_targets:sum
  -> [{"__name__": "job:legacy_up_targets:sum", "job": "prometheus"}]
GET /api/v1/label/__name__/values (filtered for "legacy")
  -> ["job:legacy_http_requests:rate1m", "job:legacy_up_targets:sum"]
```

And when a rule file (`restart-legacy-rules.yaml`, `interval: 5s`, recording `job:restart_legacy_up:sum`) was removed across a container restart instead of a hot reload, no `StaleNaN` marker was written at all:

```text
# Path B: Rule removed across Prometheus restart (last raw sample at 1796308088.091)
Active rules after restart:
  [('/etc/prometheus/rules/core-rules.yaml', 'core-recording', 'job:prometheus_http_requests:rate1m')]

# 20s after last sample (> 2 * 5s = 10s): still returned because no StaleNaN was written
GET /api/v1/query?query=job:restart_legacy_up:sum&time=1796308108.091
  -> [{"metric": {"__name__": "job:restart_legacy_up:sum", "job": "prometheus"}, "value": [1796308108.091, "0"]}]

# 4m50s after last sample (inside default 5m --query.lookback-delta): still returned
GET /api/v1/query?query=job:restart_legacy_up:sum&time=1796308378.091
  -> [{"metric": {"__name__": "job:restart_legacy_up:sum", "job": "prometheus"}, "value": [1796308378.091, "0"]}]

# 5m05s after last sample (past 5m --query.lookback-delta): finally empty
GET /api/v1/query?query=job:restart_legacy_up:sum&time=1796308393.091
  -> []
```

The table below summarizes how each deletion scenario behaves across query types:

| Scenario | Instant Query (`/api/v1/query`) | Range Query (`/api/v1/query_range`) | `/api/v1/series` & Autocomplete |
| :--- | :--- | :--- | :--- |
| **Delete whole `PrometheusRule` + hot reload** | Clears after `2 * interval` (via `StaleNaN`, capped by lookback-delta) | Returns historical samples until TSDB retention | Lists metric until TSDB blocks age out |
| **Delete 1 rule in surviving group + hot reload** | Clears on next group tick (within `1 * interval`, via `StaleNaN`) | Returns historical samples until TSDB retention | Lists metric until TSDB blocks age out |
| **Delete `PrometheusRule` + Pod restart / rollout** | Clears after `--query.lookback-delta` (`5m`, no `StaleNaN`) | Returns historical samples until TSDB retention | Lists metric until TSDB blocks age out |
| **TSDB Admin API (`delete_series` + `clean_tombstones`)** | Empty immediately | Empty immediately | Head-block metadata can persist until head compaction (see below) |

### When to Wait vs. When to Purge TSDB Series

In most day-to-day maintenance, **you do not need to touch TSDB at all**. If you are renaming a recording rule to follow the `level:metric:operations` convention (see [How to Name Prometheus Recording Rules with `level:metric:operations`](https://oneuptime.com/blog/post/2026-12-03-prometheus-recording-rule-naming-convention/view)), letting the old series stop at deletion time preserves historical graphs across the cutover window while TSDB drops old blocks automatically at retention expiry (default `24h` in Prometheus Operator unless `spec.retention`, `spec.retentionSize`, or `spec.retentionPercentage` is set, or `15d` in standalone Prometheus).

Purging historical TSDB series is worth the extra step when:

- A misconfigured recording rule caused a **cardinality explosion** (for example, omitting a `without (pod, path)` aggregation) and its blocks are consuming significant disk or memory.
- A recording rule accidentally captured **sensitive or broken label values** that must be scrubbed from range queries immediately.
- Dashboards or SLO backfills query historical windows and are still picking up incorrect precomputed values under the deleted metric name.

### Purge Historical Series Safely with the TSDB Admin API

By default, Prometheus disables mutating TSDB endpoints. Calling `delete_series` without `--web.enable-admin-api` fails with `"errorType":"unavailable","error":"admin APIs disabled"` ([`web/api/v1/api.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/web/api/v1/api.go)).

#### 1. Temporarily Enable `spec.enableAdminAPI` on the `Prometheus` CRD

In Prometheus Operator `v0.95.2`, setting `spec.enableAdminAPI: true` adds `--web.enable-admin-api` to the Prometheus server container ([`pkg/prometheus/server/statefulset.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/statefulset.go)):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: main
  namespace: monitoring
spec:
  enableAdminAPI: true
```

Apply the patch only for the maintenance window, and ensure Prometheus's HTTP port is not exposed to untrusted users (the CRD comment explicitly warns that `enableAdminAPI` unlocks destructive TSDB endpoints). Enabling or disabling `enableAdminAPI` triggers a StatefulSet rolling restart so the flag takes effect.

#### 2. Preview, Snapshot (Optional), Delete Series, and Clean Tombstones

Always verify your exact `match[]` selector against `/api/v1/series` first so a broad regex never wipes live metrics. Then call the [TSDB Admin APIs](https://prometheus.io/docs/prometheus/latest/querying/api/#tsdb-admin-apis):

```bash
# Port-forward to each Prometheus replica in turn (e.g., prometheus-main-0, prometheus-main-1)
kubectl -n monitoring port-forward pod/prometheus-main-0 9090:9090

# 1. Dry-run: verify exactly which series match before deleting
curl -sS -g 'http://127.0.0.1:9090/api/v1/series?match[]=job:legacy_up_targets:sum&match[]=job:legacy_http_requests:rate1m' \
  | jq '.data'

# 2. Optional safety net: take a TSDB snapshot before deleting
curl -sS -X POST 'http://127.0.0.1:9090/api/v1/admin/tsdb/snapshot' | jq .

# 3. Mark matched series as deleted across all time (returns HTTP 204 No Content)
#    Use -g so curl does not interpret { } [ ] as glob characters.
#    Add optional start=<unix|rfc3339>&end=<unix|rfc3339> to bound the deletion window.
curl -i -X POST -g \
  'http://127.0.0.1:9090/api/v1/admin/tsdb/delete_series?match[]=job:legacy_up_targets:sum&match[]=job:legacy_http_requests:rate1m&match[]=job:restart_legacy_up:sum'

# 4. Compact tombstones and reclaim disk space immediately (returns HTTP 204 No Content)
curl -i -X POST 'http://127.0.0.1:9090/api/v1/admin/tsdb/clean_tombstones'
```

Here is the live output reproduced on `prom/prometheus:v3.16.0`:

```text
Range query job:legacy_up_targets:sum BEFORE delete_series: series = 1, samples = 9

POST /api/v1/admin/tsdb/delete_series -> HTTP 204 No Content
Instant query job:restart_legacy_up:sum at last_ts+20s AFTER delete_series -> []
Range query job:legacy_up_targets:sum AFTER delete_series -> []

POST /api/v1/admin/tsdb/clean_tombstones -> HTTP 204 No Content
Range query job:legacy_up_targets:sum AFTER clean_tombstones -> []
Core recording rule job:prometheus_http_requests:rate1m -> still returning live samples
```

#### 3. Know the Head-Block Metadata Caveat (and HA Replicas)

Two operational details catch teams off guard right after `clean_tombstones`:

- **Metric names can still appear in `/api/v1/series` and `/api/v1/label/__name__/values` until head compaction.** In our live `prom/prometheus:v3.16.0` run, even after both `delete_series` and `clean_tombstones` returned `204` and every instant and range query returned `[]`, `/api/v1/label/__name__/values` still listed `["job:legacy_http_requests:rate1m", "job:legacy_up_targets:sum", "job:restart_legacy_up:sum"]` because those series lived in the active in-memory head block. The [Prometheus `delete_series` documentation](https://prometheus.io/docs/prometheus/latest/querying/api/#delete-series) explicitly notes that marking samples deleted does not guarantee metadata queries immediately omit the series, even after cleaning tombstones. Wait for the head block to compact (roughly every 2 hours by default) for Grafana metric dropdowns to drop the names, and confirm deletion with `/api/v1/query_range` rather than `/api/v1/label/__name__/values`.
- **Run against every replica and downstream store.** In HA Prometheus setups (`spec.replicas: 2`) or sharded clusters (`spec.shards > 1`), port-forward to each Pod individually (`prometheus-main-0`, `prometheus-main-1`, etc.) rather than hitting the Kubernetes Service, which only forwards your POST to one Pod. If you use Thanos Sidecar, Thanos Receiver, Cortex, or Mimir with object storage, deleting from local Prometheus TSDB does not remove blocks already uploaded to object storage.

When the purge finishes, set `spec.enableAdminAPI: false` (or remove the field) so the admin endpoints are locked back down.

## Catch Reload and Rule Drift Early with Alerting

The worst version of stale recording rules is a silent Layer 1 reload failure: someone deletes or edits a `PrometheusRule`, `/-/reload` fails on an unrelated configuration error, and deleted rules keep running for days without anyone noticing.

Add a dedicated `PrometheusRule` to alert on both Prometheus reload failures and `config-reloader` sidecar failures:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: prometheus-reload-health
  namespace: monitoring
  labels:
    role: alert-rules
spec:
  groups:
    - name: prometheus-reload-health
      interval: 30s
      rules:
        - alert: PrometheusConfigReloadFailed
          expr: prometheus_config_last_reload_successful == 0
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Prometheus {{ $labels.pod }} failed to reload configuration or rules"
            description: "Prometheus rolled back to its previous rule set; deleted PrometheusRule resources may still be evaluating."

        - alert: PrometheusConfigReloaderFailed
          expr: reloader_last_reload_successful == 0
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "prometheus-config-reloader failed on {{ $labels.pod }}"
            description: "The config-reloader sidecar could not trigger /-/reload on Prometheus."
```

If you route Alertmanager notifications to [OneUptime via the Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager) with `send_resolved: true` on the webhook receiver and **Auto Resolve Incident** enabled on the Incoming Request Monitor, `PrometheusConfigReloadFailed` and `PrometheusConfigReloaderFailed` will automatically open an incident and page on-call the moment a broken reload freezes your rule set, then auto-resolve as soon as Prometheus reloads cleanly.

## Summary Checklist

1. **Check `/api/v1/rules?type=record` first** to separate an actively evaluating rule (Layer 1) from historical TSDB data (Layer 2).
2. **If still in `/api/v1/rules`:** check for duplicate `PrometheusRule` objects in other namespaces, inspect `prometheus-<name>-rulefiles-<index>` ConfigMaps and `Prometheus` status conditions, confirm kubelet updated `/etc/prometheus/rules/`, and check Prometheus and `config-reloader` logs for `error loading rules, previous rule set restored`.
3. **If gone from `/api/v1/rules`:** wait `2 * interval` after a hot reload (or `5m` `--query.lookback-delta` after a Pod restart) for instant queries to clear.
4. **If you need historical samples removed immediately:** temporarily enable `spec.enableAdminAPI: true`, run `POST /api/v1/admin/tsdb/delete_series` and `POST /api/v1/admin/tsdb/clean_tombstones` against every Prometheus replica, verify with `/api/v1/query_range`, and disable `enableAdminAPI` afterward.
