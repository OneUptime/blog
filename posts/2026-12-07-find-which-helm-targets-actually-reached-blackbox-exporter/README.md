# How to Find Which Helm-Configured Targets Actually Reached Blackbox Exporter

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Helm, Kubernetes, Synthetic Monitoring, SRE

Description: Trace Helm-configured Blackbox Exporter targets across ServiceMonitors, Prometheus Operator, /api/v1/targets, and probe_success to catch silent probe drops.

---

You add five production URLs under `serviceMonitor.targets` in your `prometheus-blackbox-exporter` Helm `values.yaml`, run `helm upgrade`, and verify the pods are `Running`. Nothing alerts. Later, one of those five services goes down and nobody gets paged. When you inspect the Blackbox Exporter `ConfigMap`, hit `/config`, check `/metrics`, or tail `kubectl logs`, you see zero target URLs anywhere and wonder whether any of your Helm targets ever reached Blackbox Exporter at all.

That confusion is structural, not accidental. Under Prometheus's [multi-target exporter pattern](https://prometheus.io/docs/guides/multi-target-exporter/), Blackbox Exporter never stores a list of targets. Every URL you declare in Helm travels across five separate Kubernetes and Prometheus control-plane hops before a single probe reaches the exporter pod, and a misconfiguration at any hop drops targets silently without failing `helm upgrade` or firing a standard `probe_success == 0` alert.

Everything below was verified against the upstream **`prometheus-blackbox-exporter` Helm chart v12.1.0**, **Blackbox Exporter v0.30.0**, **Prometheus v3.16.0** (`promtool`), and **Prometheus Operator v0.95.2** configuration templates and source code.

## Why Blackbox Exporter Itself Cannot Show Your Configured Target List

Before tracing Kubernetes resources, understand what Blackbox Exporter actually knows. When you render the `prometheus-community/prometheus-blackbox-exporter` chart (`v12.1.0`), the `ConfigMap` (or `Secret` when `secretConfig: true`) mounts `/config/blackbox.yaml` from `.Values.config` alone. It contains only probe **modules** (how to probe), never probe **targets** (what to probe):

```yaml
# Rendered from templates/configmap.yaml in prometheus-blackbox-exporter 12.1.0
kind: ConfigMap
metadata:
  name: blackbox-prometheus-blackbox-exporter
  namespace: monitoring
data:
  blackbox.yaml: |
    modules:
      http_2xx:
        http:
          follow_redirects: true
          preferred_ip_protocol: ip4
          valid_http_versions:
          - HTTP/1.1
          - HTTP/2.0
        prober: http
        timeout: 5s
```

Inspecting the HTTP handlers registered in [Blackbox Exporter v0.30.0 `main.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/main.go) confirms there is **no `/targets`, no `/history`, and no JSON inventory API**. Every endpoint exposes a narrower piece of state than most engineers expect:

| Surface / Endpoint | Owner | Shows Configured Targets? | Shows Actually Probed Targets? | Key Blind Spot |
|---|---|---|---|---|
| `ConfigMap` / `GET /config` | Blackbox Exporter | No | No | Only contains `config.modules` (`blackbox.yaml`), zero URLs |
| `GET /metrics` | Blackbox Exporter | No | No | Only exporter self-metrics (`blackbox_module_unknown_total`, reload status) |
| `GET /` ("Recent Probes" HTML) | Blackbox Exporter | No | Partial | In-memory, per-pod, bounded by `--history.limit` (default `100`) |
| `GET /logs?target=...` | Blackbox Exporter | No | Partial | Returns `404` once a passing probe is evicted or if handled by another pod |
| `kubectl logs` (default flags) | Blackbox Exporter | No | Failures only | `--log.prober` defaults to `info`; `Beginning probe` and `Probe succeeded` log at `DEBUG` |
| `GET /api/v1/targets` | Prometheus | Scheduled targets | Scrape status only | Shows `activeTargets` and `droppedTargets`, not whether `probe_success` is `1` |
| `probe_success` (PromQL) | Prometheus TSDB | No | Yes (cluster-wide) | Definitive proof a probe executed and returned metrics, but cannot explain why a missing target disappeared |

Because no single endpoint has the full picture, finding which Helm-configured targets actually reached Blackbox Exporter requires tracing the full five-hop pipeline and reconciling Helm's declared inventory against Kubernetes CRDs, Prometheus `/api/v1/targets`, and `probe_success`.

## The 5-Hop Pipeline Where Helm Targets Silently Vanish

When you configure `serviceMonitor.targets` (or `probe.targets`) in `prometheus-blackbox-exporter`, each URL passes through five control-plane hops:

```mermaid
flowchart LR
    H1["Hop 1: Helm values.yaml"] -->|"serviceMonitor.enabled: true"| H2["Hop 2: ServiceMonitor / Probe CRDs"]
    H2 -->|"Prometheus selector match"| H3["Hop 3: Prometheus Operator Config Secret"]
    H3 -->|"Service discovery + relabeling"| H4["Hop 4: Prometheus /api/v1/targets"]
    H4 -->|"GET /probe?module=X&target=URL"| H5["Hop 5: Blackbox Exporter Pod"]
    H5 -->|"HTTP 200 + metricRelabelings"| TSDB["Prometheus TSDB (probe_success)"]

    H1 -.->|"enabled: false (default)"| D1["Silent drop: no CR rendered"]
    H2 -.->|"labels override drops release label"| D2["Silent drop: Operator ignores CR"]
    H3 -.->|"Selector/port/relabel mismatch"| D3["Silent drop: droppedTargets or 0 endpoints"]
    H4 -.->|"NetworkPolicy, TLS error, HTTP 400"| D4["up=0, no probe_success, not in BB UI"]
    H5 -.->|"history.limit=100 or multi-replica"| D5["Probed, but invisible on one pod / UI"]
```

Understanding the exact mechanics of each hop in the upstream chart and Prometheus Operator source eliminates guesswork during an incident.

### Hop 1: Helm `values.yaml` to `ServiceMonitor` or `Probe` CRDs

In [`prometheus-blackbox-exporter` v12.1.0 `values.yaml`](https://github.com/prometheus-community/helm-charts/blob/prometheus-blackbox-exporter-12.1.0/charts/prometheus-blackbox-exporter/values.yaml), both `serviceMonitor.enabled` and `probe.enabled` default to `false`. Listing URLs under `serviceMonitor.targets` without flipping `serviceMonitor.enabled: true` renders zero scrape manifests and succeeds silently.

When `serviceMonitor.enabled: true`, [`templates/servicemonitor.yaml`](https://github.com/prometheus-community/helm-charts/blob/prometheus-blackbox-exporter-12.1.0/charts/prometheus-blackbox-exporter/templates/servicemonitor.yaml) loops over `.Values.serviceMonitor.targets` and creates **one separate `ServiceMonitor` object per target**, named `{fullname}-{target.name}`:

| Chart Key (`v12.1.0`) | Default | Rendered Target | Merge vs Replace Behavior |
|---|---|---|---|
| `serviceMonitor.enabled` | `false` | Enables `templates/servicemonitor.yaml` | Boolean gate |
| `serviceMonitor.targets[].url` | None | `spec.endpoints[0].params.target` and `metricRelabelings` (`instance`) | Per-target required |
| `serviceMonitor.targets[].name` | None | `metadata.name` suffix and `metricRelabelings` (`target` label) | Per-target required |
| `serviceMonitor.targets[].module` | `defaults.module` (`http_2xx`) | `spec.endpoints[0].params.module` | Per-target overrides default |
| `serviceMonitor.targets[].labels` | `defaults.labels` (`{}`) | Kubernetes `ServiceMonitor` `metadata.labels` (NOT metric labels) | **Replaces** `defaults.labels` completely |
| `serviceMonitor.targets[].additionalMetricsRelabels` | `defaults.additionalMetricsRelabels` (`{}`) | `metricRelabelings` `action: replace` rules | **Replaces** `defaults.additionalMetricsRelabels` completely |
| `serviceMonitor.targets[].additionalRelabeling` | `[]` | `relabelings` (discovery-time) | **Concatenated** with `defaults.additionalRelabeling` |
| `commonLabels` (chart root) | `{}` | All chart resources via `prometheus-blackbox-exporter.labels` | Always rendered; NOT overwritten by `target.labels` |
| `probe.enabled` / `probe.targets` | `false` | One `monitoring.coreos.com/v1` `Probe` per target entry | Same `labels` replace trap as `serviceMonitor` |

Look closely at lines 10–14 of `templates/servicemonitor.yaml` (and the identical pattern in [`templates/probe.yaml`](https://github.com/prometheus-community/helm-charts/blob/prometheus-blackbox-exporter-12.1.0/charts/prometheus-blackbox-exporter/templates/probe.yaml)):

```yaml
  labels:
    {{- include "prometheus-blackbox-exporter.labels" $ | nindent 4 }}
    {{- if or $.Values.serviceMonitor.defaults.labels .labels }}
    {{- toYaml (.labels | default $.Values.serviceMonitor.defaults.labels) | nindent 4 }}
    {{- end }}
```

Because Helm's `default` function falls back only when `.labels` is empty, **setting any per-target `labels` completely replaces `serviceMonitor.defaults.labels` instead of merging with it**.

Here is a real reproduction rendered with `helm template` against chart `12.1.0`:

```yaml
# values-demo.yaml
serviceMonitor:
  enabled: true
  defaults:
    labels:
      release: kube-prometheus-stack
    interval: 30s
    scrapeTimeout: 10s
    module: http_2xx
  targets:
    - name: checkout-api
      url: https://api.example.com/checkout/health
    - name: billing-api
      url: https://api.example.com/billing/health
      labels:
        team: payments
```

Rendering this chart produces `release: kube-prometheus-stack` on `checkout-api`, while silently dropping it from `billing-api`:

```yaml
# Rendered output excerpt from helm template blackbox prometheus-blackbox-exporter --version 12.1.0
# (standard Helm metadata labels such as helm.sh/chart omitted for brevity)
kind: ServiceMonitor
metadata:
  name: blackbox-prometheus-blackbox-exporter-checkout-api
  namespace: monitoring
  labels:
    app.kubernetes.io/instance: blackbox
    release: kube-prometheus-stack
---
kind: ServiceMonitor
metadata:
  name: blackbox-prometheus-blackbox-exporter-billing-api
  namespace: monitoring
  labels:
    app.kubernetes.io/instance: blackbox
    team: payments    # <-- release: kube-prometheus-stack is GONE!
```

Engineers hit this bug constantly when trying to tag a target with `team: payments`, not realizing that `targets[].labels` modifies Kubernetes `ServiceMonitor` metadata labels (used for Prometheus Operator selection), whereas Prometheus metric labels belong under `additionalMetricsRelabels`.

### Hop 2: `ServiceMonitor` Selection by Prometheus Operator

In `kube-prometheus-stack`, `prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues` (and `probeSelectorNilUsesHelmValues`) defaults to `true`. That configures the `Prometheus` Custom Resource to select only `ServiceMonitor` or `Probe` objects carrying `release: <prometheus-release-name>` (and matching `serviceMonitorNamespaceSelector` / `probeNamespaceSelector`).

```mermaid
flowchart TD
    V["values.yaml: defaults.labels has release=kube-prometheus-stack"] --> T1["Target 1: checkout-api (no target.labels)"]
    V --> T2["Target 2: billing-api (sets target.labels: team=payments)"]
    T1 --> SM1["ServiceMonitor checkout-api: HAS release=kube-prometheus-stack"]
    T2 --> SM2["ServiceMonitor billing-api: ONLY team=payments (release stripped!)"]
    SM1 --> OP{"Prometheus CR serviceMonitorSelector matches release=kube-prometheus-stack?"}
    SM2 --> OP
    OP -->|"Yes"| G1["Operator writes serviceMonitor/monitoring/...-checkout-api/0 into prometheus.yaml.gz"]
    OP -->|"No"| G2["Operator silently ignores billing-api (0 scrape_configs, 0 errors)"]
```

When Prometheus Operator selects a resource, it writes the generated scrape configuration into the Kubernetes `Secret` named `prometheus-<prometheus-cr-name>` under key `prometheus.yaml.gz` (verified in [Prometheus Operator v0.95.2 `pkg/prometheus/promcfg.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go)):

- Each selected `ServiceMonitor` endpoint becomes a scrape job named `serviceMonitor/<namespace>/<servicemonitor-name>/<endpoint-index>`.
- Each selected `Probe` becomes a scrape job named `probe/<namespace>/<probe-name>`.

If your target's `ServiceMonitor` is missing from `prometheus.yaml.gz`, Prometheus itself has never even heard of that target.

### Hop 3: Prometheus Discovery, Relabeling, and the `instance` Label Split

Even after Prometheus loads the scrape job, a `ServiceMonitor` target can still disappear or mislead you inside `/api/v1/targets` for three distinct reasons:

1. **Service selector or port-name mismatch:** The chart's `ServiceMonitor` selects `Service` endpoints matching `app.kubernetes.io/name: prometheus-blackbox-exporter` and `app.kubernetes.io/instance: <release>` on port name `http`. If a custom `Service` renames the port or labels do not match, Prometheus discovers zero endpoints for the job.
2. **Relabeling drops:** Any `additionalRelabeling` rule with `action: keep` or `action: drop` executes during discovery. Dropped endpoints move from `activeTargets` into `droppedTargets` on `/api/v1/targets`. (If a relabeling rule accidentally overwrites `__param_target` with `__address__`, Blackbox ends up probing itself instead of the remote URL - see [Restore Blackbox Target Parameters in a ServiceMonitor](https://oneuptime.com/blog/post/2026-12-02-restore-blackbox-servicemonitor-target/view).)
3. **Why `/api/v1/targets` and `up` do NOT show the remote URL in `labels.instance` for `ServiceMonitor`:** Look at `templates/servicemonitor.yaml`: the chart rewrites `instance` to the remote URL inside `metricRelabelings`, NOT `relabelings`. In [Prometheus v3.16.0 `scrape/scrape.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go), `sampleMutator` applies `metric_relabel_configs` to scraped metrics (`probe_success`), while `reportSampleMutator` generates synthetic scrape metrics (`up`, `scrape_duration_seconds`) **without** `metric_relabel_configs`. As a result:
   - On `probe_success`, `instance` is `https://api.example.com/checkout/health` and `target` is `checkout-api`.
   - On `up` and inside `/api/v1/targets` (`labels.instance`), `instance` is still the Blackbox pod address (`10.244.0.15:9115`), and there is no `target` label. You must read `discoveredLabels.__param_target` or `scrapeUrl` to identify the URL!
   - By contrast, when you use `probe.enabled: true` (`kind: Probe`), Prometheus Operator (`generateProbeConfig` in `promcfg.go`) writes `__address__ -> __param_target -> instance` in discovery-time `relabel_configs`, so `/api/v1/targets`, `up`, and `probe_success` all show the remote URL as `instance`. Because `Probe` creates `__param_target` during relabeling rather than in static `params`, `discoveredLabels` on `/api/v1/targets` carries the remote URL in `__address__` (not `__param_target`) - a critical difference when inspecting `droppedTargets`.

### Hop 4: Prometheus Scraping `/probe` on the Blackbox Pod

Now Prometheus actually sends `GET /probe?module=<mod>&target=<url>` to Blackbox Exporter. Failure here produces `health: "down"` in `/api/v1/targets` and `up == 0` in TSDB, with **no `probe_success` series written** (for how to alert cleanly on scrape failures vs real remote outages, see [Alert Separately on Blackbox Scrape Failures and Target Probe Failures](https://oneuptime.com/blog/post/2026-12-04-alert-separately-blackbox-scrape-vs-target-probe-failures/view)):

- **Unknown module (`HTTP 400 Bad Request`):** If `serviceMonitor.targets[].module` names `http_2xx_strict` when `config.modules` only defines `http_2xx`, Blackbox returns `400 Bad Request` (`Unknown module "http_2xx_strict"`), increments `blackbox_module_unknown_total`, and returns **before** calling `rh.Add(...)` - meaning the request never appears in Blackbox's `/` UI at all!
- **NetworkPolicy, scheme, or TLS mismatch:** Blocking ingress from the Prometheus namespace to port `9115`, or enabling HTTPS on Blackbox (`webConfiguration`) without updating `serviceMonitor.scheme: https` and `tlsConfig`, prevents probes from reaching `/probe` (see [How to Keep Blackbox Exporter TLS Settings Separate from Probe Target mTLS](https://oneuptime.com/blog/post/2026-12-06-keep-blackbox-exporter-tls-separate-from-probe-target-mtls/view)).

### Hop 5: Inside Blackbox Exporter `v0.30.0` (`ResultHistory` Eviction and Multi-Replica Blind Spots)

Even when a target clears Hops 1 through 4 and Blackbox actively probes it, checking Blackbox's own web UI (`http://127.0.0.1:9115/`) frequently tricks engineers into thinking targets are missing.

Inspecting [Blackbox Exporter v0.30.0 `prober/history.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/history.go) reveals how `ResultHistory` actually works:

```mermaid
flowchart TD
    P["Incoming GET /probe?module=M&target=URL"] --> V{"Module valid and target non-empty?"}
    V -->|"No (HTTP 400)"| E400["Return 400 (unknown module also increments blackbox_module_unknown_total); NEVER added to history"]
    V -->|"Yes"| RUN["Execute probe + build DebugOutput"]
    RUN --> ADD["Append to pod-local ResultHistory.results (FIFO cap: --history.limit = 100)"]
    ADD --> FULL{"len(results) > 100?"}
    FULL -->|"No"| UI["Visible on GET / and GET /logs"]
    FULL -->|"Yes: oldest entry evicted"| OK{"Was oldest probe Success?"}
    OK -->|"Yes (Success)"| DROP["Permanently discarded: gone from /, /logs returns 404"]
    OK -->|"No (Failure)"| PRES["Moved to preservedFailedResults (separate cap: 100)"]
    PRES --> UI
```

We reproduced this live against `blackbox_exporter v0.30.0` started with `--history.limit=3 --log.prober=debug`, probing five local HTTP/1.1 targets (`target-1` pass, `fail-2` HTTP 503, `target-3` pass, `target-4` pass, `target-5` pass) plus one unknown module (`target-6`, `module=http_2xx_strict`):

```text
=== GET / (Recent Probes HTML rows, --history.limit=3) ===
<tr><th>Module</th><th>Target</th><th>Result</th><th>Debug</th>
<tr><td>http_2xx</td><td>http://127.0.0.1:18080/target-5</td><td>Success</td><td><a href='logs?id=4'>Logs</a></td></td>
<tr><td>http_2xx</td><td>http://127.0.0.1:18080/target-4</td><td>Success</td><td><a href='logs?id=3'>Logs</a></td></td>
<tr><td>http_2xx</td><td>http://127.0.0.1:18080/target-3</td><td>Success</td><td><a href='logs?id=2'>Logs</a></td></td>
<tr><td>http_2xx</td><td>http://127.0.0.1:18080/fail-2</td><td><strong>Failure</strong></td><td><a href='logs?id=1'>Logs</a></td></td>

=== GET /logs?target=http://127.0.0.1:18080/target-1 ===
HTTP/1.1 404 Not Found
Probe target not found

=== GET /metrics (blackbox_* subset) ===
blackbox_exporter_config_last_reload_successful 1
blackbox_module_unknown_total 1
```

Three operational consequences follow immediately:

1. **Passing targets disappear from `/` once you exceed 100 targets:** With the default `--history.limit=100` (`main.go` line 65) and 150 targets scraped every 30s, every scrape cycle evicts 50 healthy targets from `results` while keeping failed targets in `preservedFailedResults`. Absence from `/` does **not** prove a healthy target stopped being probed.
2. **History is strictly in-memory, per pod:** A pod restart wipes `ResultHistory`. With `replicas: 2` and `Probe` CRDs pointing at the ClusterIP `Service` (`<fullname>.<ns>.svc:9115`), kube-proxy splits requests across pods, so `kubectl port-forward pod/blackbox-0 9115:9115` only shows roughly half of your targets. (Conversely, with `ServiceMonitor` and `replicas: 2`, Prometheus discovers **every** Blackbox pod endpoint behind the `Service` and scrapes every target from **every** replica, doubling outbound probe traffic!)
3. **Healthy probes are silent in pod logs by default:** At the default `--log.prober=info`, `kubectl logs` only prints `Probe failed` (`ERROR`). To see successful probes in stdout temporarily, pass `--log.prober=debug` via `extraArgs` (never leave it on permanently in high-volume clusters).

## Step-by-Step 5-Hop Diagnostic Workflow

When a Helm-configured target appears missing, run these five checks in order to pinpoint the exact hop that dropped it.

| Symptom | Failed Hop | First Command to Run | Root Cause & Fix |
|---|---|---|---|
| Target in `values.yaml` has no `ServiceMonitor` / `Probe` in Kubernetes | Hop 1 (Helm -> CR) | `kubectl get servicemonitors,probes -n monitoring` | `serviceMonitor.enabled: false`, release not upgraded, or wrong namespace |
| `ServiceMonitor` exists in cluster, missing from `prometheus.yaml.gz` | Hop 2 (CR -> Operator) | Inspect `Prometheus` CR `serviceMonitorSelector` vs CR labels | `target.labels` replaced `defaults.labels` and dropped `release: ...` label; move selector label to `commonLabels` |
| Job exists in `prometheus.yaml.gz`, target only in `droppedTargets` or `0` active targets | Hop 3 (Discovery / Relabel) | Query `/api/v1/targets` for `droppedTargets` | `additionalRelabeling` dropped target, or `Service` labels/port `http` mismatched |
| Target in `activeTargets` with `health: "down"` | Hop 4 (Prometheus -> Blackbox) | Read `lastError` on `/api/v1/targets` and `blackbox_module_unknown_total` | Unknown module (`HTTP 400`), `NetworkPolicy` timeout, or TLS/scheme mismatch |
| `activeTargets` `health: "up"`, `probe_success == 1`, missing from Blackbox `/` | Hop 5 (Exporter UI) | Query `probe_success` in Prometheus | Evicted past `--history.limit=100` or served by another replica; target IS being probed |
| `probe_success == 0` in Prometheus | Remote target (past Hop 5) | `GET /probe?module=...&target=...&debug=true` | Pipeline works; remote endpoint failed the probe |

### Step 1: Verify Helm Declared Values vs Rendered Kubernetes CRs (Hop 1)

Extract the live values stored in your Helm release and compare them against the `ServiceMonitor` (or `Probe`) objects actually present in Kubernetes:

```bash
RELEASE=blackbox
NAMESPACE=monitoring

# 1. What Helm thinks you configured
helm get values "$RELEASE" -n "$NAMESPACE" --all -o json | jq '{
  sm_enabled: .serviceMonitor.enabled,
  sm_defaults_labels: .serviceMonitor.defaults.labels,
  sm_targets: [.serviceMonitor.targets[]? | {name, url, module, labels}],
  probe_enabled: .probe.enabled,
  probe_targets: [.probe.targets[]? | {name, url, urls, module, labels}]
}'

# 2. What Kubernetes actually has (ServiceMonitors, distinguishing selfMonitor /metrics)
kubectl get servicemonitors -n "$NAMESPACE" \
  -l "app.kubernetes.io/instance=${RELEASE}" -o json | jq -r '
  .items[] |
  [
    .metadata.name,
    (.metadata.labels.release // "MISSING_RELEASE_LABEL"),
    (.spec.endpoints[0].params.module[0] // "default"),
    (
      .spec.endpoints[0].params.target[0]
      // (if .spec.endpoints[0].path == "/metrics" then "(selfMonitor /metrics)" else "MISSING_TARGET" end)
    )
  ] | @tsv'

# 3. If using probe.enabled: true, inspect Probe CRs too
kubectl get probes -n "$NAMESPACE" \
  -l "app.kubernetes.io/instance=${RELEASE}" -o json 2>/dev/null | jq -r '
  .items[] |
  [
    .metadata.name,
    (.metadata.labels.release // "MISSING_RELEASE_LABEL"),
    (.spec.module // "default"),
    ((.spec.targets.staticConfig.static // []) | join(","))
  ] | @tsv'
```

If any row prints `MISSING_RELEASE_LABEL` on the second column while sibling rows print `kube-prometheus-stack`, you have found the `serviceMonitor.defaults.labels` override bug immediately.

### Step 2: Check Whether Prometheus Operator Selected the CR (Hop 2)

Inspect your `Prometheus` CR selectors, then decode the compressed `prometheus.yaml.gz` Secret that Prometheus Operator actually generated:

```bash
# 1. Check the Prometheus CR selectors
kubectl get prometheus -n "$NAMESPACE" -o json | jq '.items[] | {
  name: .metadata.name,
  serviceMonitorNamespaceSelector: .spec.serviceMonitorNamespaceSelector,
  serviceMonitorSelector: .spec.serviceMonitorSelector,
  probeNamespaceSelector: .spec.probeNamespaceSelector,
  probeSelector: .spec.probeSelector
}'

# 2. Inspect generated scrape job names inside the Operator-managed Secret
PROM_CR_NAME="kube-prometheus-stack-prometheus"
kubectl get secret "prometheus-${PROM_CR_NAME}" -n "$NAMESPACE" \
  -o jsonpath='{.data.prometheus\.yaml\.gz}' \
  | base64 -d | gunzip \
  | grep -E 'job_name:.*(blackbox|serviceMonitor/|probe/)'
```

Check Prometheus Operator logs if a matching CR still does not appear in `prometheus.yaml.gz` (for instance, due to an invalid regex in `additionalRelabeling` or missing RBAC permissions; see the [Prometheus Operator Troubleshooting Guide](https://prometheus-operator.dev/docs/platform/troubleshooting/)).

### Step 3: Query Prometheus `/api/v1/targets` for Active and Dropped Targets (Hops 3 and 4)

Port-forward Prometheus (`kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090`) and inspect both `activeTargets` and `droppedTargets` via the [Prometheus HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/#targets). Always read `discoveredLabels.__param_target` (or `scrapeUrl`), not `labels.instance`:

```bash
# Active Blackbox targets (showing target URL, module, health, and scrape error)
curl -fsS 'http://127.0.0.1:9090/api/v1/targets' | jq -r '
  .data.activeTargets[]
  | select((.discoveredLabels.__param_target // "") != "" or (.scrapeUrl | contains("/probe")))
  | [
      .scrapePool,
      (.discoveredLabels.__param_module // "default"),
      (.discoveredLabels.__param_target // .labels.instance // .scrapeUrl),
      .health,
      (.lastError // "")
    ] | @tsv'

# Dropped Blackbox targets (covers both ServiceMonitor __param_target and Probe __address__)
curl -fsS 'http://127.0.0.1:9090/api/v1/targets' | jq -r '
  .data.droppedTargets[]
  | select(
      (.discoveredLabels.__param_target // "") != ""
      or (.scrapePool | startswith("probe/"))
      or ((.discoveredLabels.__metrics_path__ // "") == "/probe")
    )
  | [
      .scrapePool,
      (.discoveredLabels.__param_module // "default"),
      (.discoveredLabels.__param_target // .discoveredLabels.__address__)
    ] | @tsv'
```

### Step 4: Verify Live `probe_success` Series in Prometheus TSDB (End-to-End Proof)

Querying `probe_success` proves definitively that Blackbox Exporter received the request, executed the probe, and returned metrics that survived `metricRelabelings`:

```promql
# Distinct targets actively returning probe_success across all Blackbox replicas
count by (target, instance) (probe_success)

# Targets that reached Blackbox and are currently failing their remote check
probe_success == 0

# Total distinct probed targets right now (deduplicated across multi-replica pods)
count(count by (target, instance) (probe_success))

# Scrape-level errors where Prometheus hit /probe with an unknown module
increase(blackbox_module_unknown_total[15m]) > 0
```

### Step 5: Inspect Blackbox Exporter `/` Only for Per-Pod Debug Logs (Hop 5)

Once Steps 1 through 4 confirm Prometheus is reaching Blackbox, use Blackbox's `/` UI or `/probe?...&debug=true` only to inspect probe-level TLS, DNS, redirect, or HTTP response diagnostics (and if an HTTP body regex fails without printing the body, see [How to Debug a Blackbox Body Match When Probe Logs Do Not Include the Response](https://oneuptime.com/blog/post/2026-12-07-debug-blackbox-body-match-without-response-in-logs/view) or [How to Let an HTTP Proxy Resolve Blackbox Probe Targets in a Restricted Network](https://oneuptime.com/blog/post/2026-12-07-let-http-proxy-resolve-blackbox-probe-targets-restricted-network/view)).

```bash
# Port-forward one Deployment pod (history is per-pod and capped at --history.limit)
POD=$(kubectl get pods -n monitoring -l app.kubernetes.io/instance=blackbox -o jsonpath='{.items[0].metadata.name}')
kubectl port-forward -n monitoring "pod/${POD}" 9115:9115

# Parse the Recent Probes HTML table from the terminal (includes <strong>Failure</strong> rows)
curl -fsS 'http://127.0.0.1:9115/' | grep -oE '<tr><td>[^<]+</td><td>[^<]+</td><td>(<strong>)?[^<]+'

# Run an immediate on-demand debug probe bypassing history limits
curl -fsS 'http://127.0.0.1:9115/probe?module=http_2xx&target=https://api.example.com/billing/health&debug=true'
```

## Automated 3-Way Reconciliation Script (`audit-blackbox-targets.sh`)

Checking four different systems manually after every Helm upgrade does not scale. Save the following script as `audit-blackbox-targets.sh` to reconcile Helm declared values, live Kubernetes `ServiceMonitor`/`Probe` objects, Prometheus `/api/v1/targets` (`activeTargets` + `droppedTargets`), Prometheus `probe_success`, and an optional Blackbox pod `/` index in one command.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Reconcile Helm-declared Blackbox targets across:
#   1. Helm release values (declared)
#   2. Kubernetes ServiceMonitor / Probe CRs (rendered)
#   3. Prometheus /api/v1/targets (scheduled: activeTargets + droppedTargets)
#   4. Prometheus /api/v1/query?query=probe_success (observed in TSDB)
#   5. Optional Blackbox Exporter / HTML (in-memory ResultHistory on one pod)

RELEASE="${RELEASE:-blackbox}"
NAMESPACE="${NAMESPACE:-monitoring}"
PROM_URL="${PROM_URL:-http://127.0.0.1:9090}"
BLACKBOX_URL="${BLACKBOX_URL:-}"

# Optional fixture overrides for offline or CI runs
HELM_VALUES_JSON="${HELM_VALUES_JSON:-}"
SM_JSON="${SM_JSON:-}"
PROBE_JSON="${PROBE_JSON:-}"
TARGETS_JSON="${TARGETS_JSON:-}"
QUERY_JSON="${QUERY_JSON:-}"

require_cmd() {
  if ! command -v "$1" >/dev/null 2>&1; then
    echo "ERROR: required command not found: $1" >&2
    exit 1
  fi
}

require_cmd python3

TMP_DIR="$(mktemp -d)"
trap 'rm -rf "$TMP_DIR"' EXIT

if [ -n "$HELM_VALUES_JSON" ]; then
  cp "$HELM_VALUES_JSON" "$TMP_DIR/helm_values.json"
else
  require_cmd helm
  helm get values "$RELEASE" -n "$NAMESPACE" --all -o json > "$TMP_DIR/helm_values.json"
fi

if [ -n "$SM_JSON" ]; then
  cp "$SM_JSON" "$TMP_DIR/servicemonitors.json"
else
  require_cmd kubectl
  kubectl get servicemonitors -n "$NAMESPACE" \
    -l "app.kubernetes.io/instance=${RELEASE}" -o json > "$TMP_DIR/servicemonitors.json"
fi

if [ -n "$PROBE_JSON" ]; then
  cp "$PROBE_JSON" "$TMP_DIR/probes.json"
else
  require_cmd kubectl
  kubectl get probes -n "$NAMESPACE" \
    -l "app.kubernetes.io/instance=${RELEASE}" -o json 2>/dev/null \
    > "$TMP_DIR/probes.json" || echo '{"items":[]}' > "$TMP_DIR/probes.json"
fi

if [ -n "$TARGETS_JSON" ]; then
  cp "$TARGETS_JSON" "$TMP_DIR/prom_targets.json"
else
  require_cmd curl
  curl -fsS --max-time 10 "${PROM_URL%/}/api/v1/targets" > "$TMP_DIR/prom_targets.json"
fi

if [ -n "$QUERY_JSON" ]; then
  cp "$QUERY_JSON" "$TMP_DIR/prom_query.json"
else
  require_cmd curl
  curl -fsS --max-time 10 --get \
    --data-urlencode 'query=probe_success' \
    "${PROM_URL%/}/api/v1/query" > "$TMP_DIR/prom_query.json"
fi

if [ -n "$BLACKBOX_URL" ]; then
  require_cmd curl
  curl -fsS --max-time 5 "${BLACKBOX_URL%/}/" > "$TMP_DIR/blackbox_index.html" || true
else
  : > "$TMP_DIR/blackbox_index.html"
fi

python3 - "$TMP_DIR" <<'PY'
import html
import json
import os
import re
import sys
from urllib.parse import parse_qs, urlsplit

tmp = sys.argv[1]

with open(os.path.join(tmp, "helm_values.json")) as f:
    hv = json.load(f)
with open(os.path.join(tmp, "servicemonitors.json")) as f:
    sms = json.load(f).get("items", [])
with open(os.path.join(tmp, "probes.json")) as f:
    probes = json.load(f).get("items", [])
with open(os.path.join(tmp, "prom_targets.json")) as f:
    pt_doc = json.load(f)
if pt_doc.get("status") != "success":
    sys.stderr.write(f"ERROR: Prometheus /api/v1/targets returned non-success: {pt_doc.get('error', pt_doc)}\n")
    sys.exit(2)
pt = pt_doc.get("data", {})
with open(os.path.join(tmp, "prom_query.json")) as f:
    pq_doc = json.load(f)
if pq_doc.get("status") != "success":
    sys.stderr.write(f"ERROR: Prometheus /api/v1/query returned non-success: {pq_doc.get('error', pq_doc)}\n")
    sys.exit(2)
pq = pq_doc.get("data", {}).get("result", [])
with open(os.path.join(tmp, "blackbox_index.html")) as f:
    bb_html = f.read()

# 1. Extract Helm-declared targets (ServiceMonitor and Probe)
declared = []
sm_cfg = hv.get("serviceMonitor") or {}
sm_def_mod = (sm_cfg.get("defaults") or {}).get("module") or "http_2xx"
for t in sm_cfg.get("targets") or []:
    declared.append({
        "kind": "ServiceMonitor",
        "enabled": bool(sm_cfg.get("enabled", False)),
        "name": t.get("name", ""),
        "url": t.get("url", ""),
        "module": t.get("module") or sm_def_mod,
    })

pr_cfg = hv.get("probe") or {}
pr_def_mod = (pr_cfg.get("defaults") or {}).get("module") or "http_2xx"
for t in pr_cfg.get("targets") or []:
    urls = list(t.get("urls") or [])
    if t.get("url"):
        urls.append(t["url"])
    for u in urls:
        declared.append({
            "kind": "Probe",
            "enabled": bool(pr_cfg.get("enabled", False)),
            "name": t.get("name", ""),
            "url": u,
            "module": t.get("module") or pr_def_mod,
        })

# 2. Index live Kubernetes ServiceMonitors and Probes by (kind, url, module)
k8s_crs = {}
for sm in sms:
    sm_name = sm.get("metadata", {}).get("name", "")
    sm_labels = sm.get("metadata", {}).get("labels", {})
    for ep in sm.get("spec", {}).get("endpoints") or []:
        params = ep.get("params") or {}
        targets = params.get("target") or []
        modules = params.get("module") or ["http_2xx"]
        for u in targets:
            k8s_crs[("ServiceMonitor", u, modules[0])] = {
                "cr_name": sm_name,
                "labels": sm_labels,
            }

for pr in probes:
    pr_name = pr.get("metadata", {}).get("name", "")
    pr_labels = pr.get("metadata", {}).get("labels", {})
    mod = pr.get("spec", {}).get("module") or "http_2xx"
    for u in (pr.get("spec", {}).get("targets", {}).get("staticConfig", {}).get("static") or []):
        k8s_crs[("Probe", u, mod)] = {
            "cr_name": pr_name,
            "labels": pr_labels,
        }

# 3. Index Prometheus activeTargets and droppedTargets by (url, module)
# Note: Probe CRs populate __param_target during relabeling, so dropped Probe
# targets carry the remote URL in discoveredLabels.__address__ instead.
def target_key_from_prom(t):
    dl = t.get("discoveredLabels") or {}
    u = dl.get("__param_target") or ""
    m = dl.get("__param_module") or ""
    if not u and t.get("scrapeUrl"):
        qs = parse_qs(urlsplit(t["scrapeUrl"]).query)
        u = (qs.get("target") or [""])[0]
        m = m or (qs.get("module") or [""])[0]
    if not u and not t.get("scrapeUrl"):
        pool = t.get("scrapePool") or ""
        if pool.startswith("probe/") or dl.get("__metrics_path__") == "/probe":
            u = dl.get("__address__") or ""
    return u, (m or "http_2xx")

active_by_key = {}
for t in pt.get("activeTargets") or []:
    u, m = target_key_from_prom(t)
    if u:
        active_by_key.setdefault((u, m), []).append(t)

dropped_by_key = {}
for t in pt.get("droppedTargets") or []:
    u, m = target_key_from_prom(t)
    if u:
        dropped_by_key.setdefault((u, m), []).append(t)

# 4. Index Prometheus probe_success series by (instance URL, target name)
# Keep unlabeled series separate so two targets sharing a URL cannot mask each other.
observed_by_url_name = {}
observed_unlabeled_by_url = {}
observed_all_urls = set()
for s in pq:
    metric = s.get("metric") or {}
    inst = metric.get("instance") or ""
    tname = metric.get("target") or ""
    val = (s.get("value") or [None, ""])[1]
    if inst:
        entry = {"target_label": tname, "value": val}
        observed_all_urls.add(inst)
        if tname:
            observed_by_url_name.setdefault((inst, tname), []).append(entry)
        else:
            observed_unlabeled_by_url.setdefault(inst, []).append(entry)

# 5. Parse optional Blackbox Exporter / HTML Recent Probes table
bb_recent = set()
if bb_html:
    row_re = re.compile(r"<tr><td>([^<]+)</td><td>([^<]+)</td><td>", re.I)
    for mod_raw, url_raw in row_re.findall(bb_html):
        bb_recent.add((html.unescape(url_raw), html.unescape(mod_raw)))

# 6. Classify every declared target
rows = []
declared_urls = set()
unhealthy_count = 0

for d in declared:
    key_cr = (d["kind"], d["url"], d["module"])
    key_pm = (d["url"], d["module"])
    declared_urls.add(d["url"])

    cr = k8s_crs.get(key_cr)
    actives = active_by_key.get(key_pm, [])
    dropped = dropped_by_key.get(key_pm, [])
    obs = observed_by_url_name.get((d["url"], d["name"])) or observed_unlabeled_by_url.get(d["url"], [])
    in_bb = "yes" if key_pm in bb_recent else ("no" if bb_html else "-")

    if not cr:
        status = "MISSING_CR"
        detail = f"{d['kind']} not in cluster (enabled={d['enabled']})"
    elif not actives and not dropped:
        status = "UNSELECTED_BY_PROMETHEUS"
        detail = f"CR {cr['cr_name']} exists; check selector labels={cr['labels']}"
    elif not actives and dropped:
        status = "DROPPED_BY_RELABEL"
        detail = f"Found only in droppedTargets ({len(dropped)} dropped)"
    else:
        up_targets = [a for a in actives if a.get("health") == "up"]
        if not up_targets:
            status = "SCRAPE_FAILING"
            err = actives[0].get("lastError") or "health != up"
            detail = f"Scrape error: {err}"
        elif not obs:
            status = "NO_PROBE_SERIES"
            detail = "Target active+up, but no probe_success series in TSDB"
        elif any(o["value"] == "0" for o in obs):
            status = "PROBED_DOWN"
            detail = "Reached Blackbox; remote target returned probe_success=0"
        else:
            status = "HEALTHY"
            if len(up_targets) < len(actives):
                detail = f"{len(up_targets)}/{len(actives)} active endpoint(s) up, probe_success=1"
            else:
                detail = f"{len(up_targets)} active endpoint(s), probe_success=1"

    if status != "HEALTHY":
        unhealthy_count += 1

    rows.append((d["name"], d["module"], d["url"], status, in_bb, detail))

header = f"{'NAME':<18} {'MODULE':<16} {'STATUS':<25} {'BB_UI':<6} {'URL':<38} DETAIL"
print(header)
print("-" * len(header))
for name, mod, url, status, in_bb, detail in rows:
    print(f"{name:<18} {mod:<16} {status:<25} {in_bb:<6} {url:<38} {detail}")

extra_urls = sorted(observed_all_urls - declared_urls)
if extra_urls:
    print("\nEXTRA_TARGETS_IN_PROMETHEUS (not declared in this Helm release):")
    for u in extra_urls:
        print(f"  - {u}")

print(f"\nSummary: {len(rows)} declared, {len(rows) - unhealthy_count} healthy, {unhealthy_count} require action.")
sys.exit(1 if unhealthy_count > 0 else 0)
PY
```

Run it against a live cluster after port-forwarding Prometheus (and optionally one Blackbox pod):

```bash
chmod +x audit-blackbox-targets.sh
RELEASE=blackbox NAMESPACE=monitoring PROM_URL=http://127.0.0.1:9090 \
  BLACKBOX_URL=http://127.0.0.1:9115 ./audit-blackbox-targets.sh
```

Here is the actual output observed when running `audit-blackbox-targets.sh` (validated with `bash -n` and `shellcheck -s bash`) against a test fixture set covering every failure hop plus a live `blackbox_exporter v0.30.0` instance:

```text
NAME               MODULE           STATUS                    BB_UI  URL                                    DETAIL
------------------------------------------------------------------------------------------------------------------
checkout-api       http_2xx         HEALTHY                   yes    http://127.0.0.1:18080/checkout        1 active endpoint(s), probe_success=1
auth-api           http_2xx         PROBED_DOWN               yes    http://127.0.0.1:18080/fail-auth       Reached Blackbox; remote target returned probe_success=0
billing-api        http_2xx         UNSELECTED_BY_PROMETHEUS  no     http://127.0.0.1:18080/billing         CR blackbox-prometheus-blackbox-exporter-billing-api exists; check selector labels={'team': 'payments'}
search-api         http_2xx_strict  SCRAPE_FAILING            no     http://127.0.0.1:18080/search          Scrape error: server returned HTTP status 400 Bad Request
legacy-api         http_2xx         DROPPED_BY_RELABEL        no     http://127.0.0.1:18080/legacy          Found only in droppedTargets (1 dropped)
new-orders-api     http_2xx         MISSING_CR                no     http://127.0.0.1:18080/orders          ServiceMonitor not in cluster (enabled=True)

EXTRA_TARGETS_IN_PROMETHEUS (not declared in this Helm release):
  - https://retired.example.com/health

Summary: 6 declared, 1 healthy, 5 require action.
```

Every classification maps directly to one engineering action:

| Audit Status | Reached Blackbox? | Meaning | Next Action |
|---|---|---|---|
| `HEALTHY` | Yes | Active target is `up` and `probe_success == 1` | None |
| `PROBED_DOWN` | Yes | Pipeline works; remote endpoint failed the probe (`probe_success == 0`) | Debug remote target via `/probe?...&debug=true` |
| `SCRAPE_FAILING` | Partial / No | Prometheus tried `/probe`, got HTTP 400/500, TLS error, or timeout | Check `lastError` and `blackbox_module_unknown_total` |
| `NO_PROBE_SERIES` | Yes | Scrape succeeded (`up == 1`), but `probe_success` absent in TSDB | Check `metricRelabelings` or wait one scrape interval |
| `DROPPED_BY_RELABEL` | No | Target discovered, then dropped by `relabel_configs` | Fix `additionalRelabeling` or Service port/selector |
| `UNSELECTED_BY_PROMETHEUS` | No | CR exists in Kubernetes, ignored by Prometheus Operator | Fix selector labels (`commonLabels`) or namespace selector |
| `MISSING_CR` | No | Declared in Helm values, no `ServiceMonitor`/`Probe` in cluster | Enable `serviceMonitor.enabled` / `probe.enabled` and re-run `helm upgrade` |
| `EXTRA_TARGETS_IN_PROMETHEUS` | Yes | Probed by Prometheus, not declared in this Helm release | Clean up orphaned `ServiceMonitor` / `Probe` or static scrape jobs |

## Permanent Fixes in Helm `values.yaml`

Once you identify why targets dropped, make four targeted changes in your `prometheus-blackbox-exporter` `values.yaml` so the failure cannot recur on the next PR:

1. **Move the Prometheus selector label (`release: kube-prometheus-stack`) into root-level `commonLabels`:** Because `templates/servicemonitor.yaml` and `templates/probe.yaml` always render `prometheus-blackbox-exporter.labels` independently of per-target `.labels`, selector labels in `commonLabels` survive even if a teammate adds per-target `labels`.
2. **Put metric dimensions like `team` in `additionalMetricsRelabels`, not `labels`:** This attaches `team="payments"` to `probe_success` in Prometheus instead of mutating Kubernetes object metadata.
3. **Enable `serviceMonitor.selfMonitor.enabled: true`:** Without self-scraping `/metrics`, `blackbox_module_unknown_total` is never collected and HTTP 400 unknown-module errors go unnoticed.
4. **Prefer `probe.enabled: true` over `serviceMonitor.enabled: true` when running `replicas > 1`:** A `Probe` CRD scrapes through the ClusterIP `Service` (`<fullname>.<ns>.svc:9115`) and sets `instance` to the remote URL at discovery time, avoiding duplicate probes from every replica pod.

```yaml
# Production-hardened values.yaml for prometheus-blackbox-exporter v12.1.0
replicas: 2

# Always injected onto every ServiceMonitor, Probe, selfMonitor, and PrometheusRule
# even if a target sets custom labels
commonLabels:
  release: kube-prometheus-stack

extraArgs:
  # Keep enough history to cover your full target list during live debugging
  - --history.limit=250

config:
  modules:
    http_2xx:
      prober: http
      timeout: 5s
      http:
        valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
        follow_redirects: true
        preferred_ip_protocol: "ip4"

serviceMonitor:
  # Self-scrape /metrics so blackbox_module_unknown_total and reload health are monitored
  selfMonitor:
    enabled: true
    interval: 30s
  # Disable ServiceMonitor targets if using Probe CRDs below
  enabled: false

probe:
  enabled: true
  defaults:
    interval: 30s
    scrapeTimeout: 10s
    module: http_2xx
  targets:
    - name: checkout-api
      url: https://api.example.com/checkout/health
      additionalMetricsRelabels:
        team: checkout
    - name: billing-api
      url: https://api.example.com/billing/health
      additionalMetricsRelabels:
        team: payments
```

If you stay on `serviceMonitor.enabled: true` (for clusters without the `Probe` CRD), the same `commonLabels` fix works identically - verified via `helm template` on chart `12.1.0`, both `release: kube-prometheus-stack` and any non-conflicting per-target `labels` are rendered side by side.

## Alert on Silent Target Disappearance (Verified with `promtool`)

A `probe_success == 0` alert only fires when a target reaches Blackbox and fails. When a Helm upgrade drops a target at Hop 1, 2, or 3, `probe_success` goes stale and disappears, leaving `probe_success == 0` completely silent.

Add inventory-drift and absence alerts (`blackbox-inventory-rules.yaml`) so Prometheus pages you whenever targets silently vanish or hit unknown modules:

```yaml
groups:
  - name: blackbox-target-inventory
    interval: 30s
    rules:
      - alert: BlackboxTotalProbeBlackout
        expr: absent(probe_success)
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Zero Blackbox probe_success series in Prometheus"
          description: "No probe_success metrics have been scraped for 5m. Check ServiceMonitor/Probe selectors and Helm values."

      - alert: BlackboxTargetInventoryDrop
        expr: |
          count(count by (target, instance) (probe_success))
            < count(count by (target, instance) (probe_success offset 15m))
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Blackbox probed target count dropped below 15m baseline"
          description: "Distinct probed targets fell to {{ $value }}. A Helm upgrade, label override, or relabel rule may have silently dropped targets."

      - alert: BlackboxCriticalTargetAbsent
        expr: absent(probe_success{target="billing-api",instance="https://api.example.com/billing/health"})
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Critical target billing-api is no longer being probed by Blackbox"
          description: "probe_success series for billing-api (https://api.example.com/billing/health) disappeared from Prometheus."

      - alert: BlackboxUnknownModuleRequests
        expr: increase(blackbox_module_unknown_total[5m]) > 0
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Blackbox Exporter rejected /probe requests for an unknown module"
          description: "blackbox_module_unknown_total increased by {{ $value | printf \"%.0f\" }} over 5m. Check ServiceMonitor params.module against config.modules."
```

Note two subtle details built into those rules:

- `count(count by (target, instance) (probe_success))` deduplicates targets across Blackbox replicas, so scaling `replicas: 2` to `replicas: 1` does not trigger a false inventory drop.
- `BlackboxTargetInventoryDrop` detects sudden drops right after a deploy (and auto-resolves 15 minutes later once the baseline window shifts), while `BlackboxCriticalTargetAbsent` stays firing indefinitely until your critical target returns.
- On Kubernetes with Prometheus Operator, wrap `groups:` inside a `PrometheusRule` CR (`spec.groups`) or paste the `rules:` list under `prometheusRule.rules` with `prometheusRule.enabled: true` in the Blackbox Helm chart's `values.yaml` (which also inherits `commonLabels`).

You can validate both the rule syntax and firing behavior in CI with `promtool` (`blackbox-inventory-rules-test.yaml`):

```yaml
rule_files:
  - blackbox-inventory-rules.yaml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'probe_success{target="checkout-api",instance="https://api.example.com/checkout/health",pod="bb-0"}'
        values: '1x25'
      - series: 'probe_success{target="checkout-api",instance="https://api.example.com/checkout/health",pod="bb-1"}'
        values: '1x25'
      - series: 'probe_success{target="billing-api",instance="https://api.example.com/billing/health",pod="bb-0"}'
        values: '1x10 stale _x14'
      - series: 'probe_success{target="billing-api",instance="https://api.example.com/billing/health",pod="bb-1"}'
        values: '1x10 stale _x14'
      - series: 'blackbox_module_unknown_total{pod="bb-0"}'
        values: '0x15 1+1x10'
    alert_rule_test:
      - eval_time: 5m
        alertname: BlackboxTargetInventoryDrop
        exp_alerts: []
      - eval_time: 20m
        alertname: BlackboxTargetInventoryDrop
        exp_alerts:
          - exp_labels:
              severity: warning
            exp_annotations:
              summary: "Blackbox probed target count dropped below 15m baseline"
              description: "Distinct probed targets fell to 1. A Helm upgrade, label override, or relabel rule may have silently dropped targets."
      - eval_time: 20m
        alertname: BlackboxCriticalTargetAbsent
        exp_alerts:
          - exp_labels:
              severity: critical
              target: billing-api
              instance: https://api.example.com/billing/health
            exp_annotations:
              summary: "Critical target billing-api is no longer being probed by Blackbox"
              description: "probe_success series for billing-api (https://api.example.com/billing/health) disappeared from Prometheus."
      - eval_time: 18m
        alertname: BlackboxUnknownModuleRequests
        exp_alerts:
          - exp_labels:
              severity: warning
              pod: bb-0
            exp_annotations:
              summary: "Blackbox Exporter rejected /probe requests for an unknown module"
              description: "blackbox_module_unknown_total increased by 3 over 5m. Check ServiceMonitor params.module against config.modules."
```

Running `promtool v3.16.0` locally confirms all four rules pass:

```bash
promtool check rules blackbox-inventory-rules.yaml
promtool test rules blackbox-inventory-rules-test.yaml
```

```text
Checking blackbox-inventory-rules.yaml
  SUCCESS: 4 rules found

Processing test file: blackbox-inventory-rules-test.yaml
  SUCCESS
```

## Routing Inventory Alerts and Adding an Out-of-Band Safety Net with OneUptime

In-cluster Blackbox probing and Prometheus alerting share one critical fate: if a broken Helm release or Prometheus Operator misconfiguration stops Prometheus from selecting your `ServiceMonitor` or `PrometheusRule` objects altogether, you want both fast routing for your Prometheus inventory alerts and an independent check outside Kubernetes.

```mermaid
flowchart LR
    H["Helm values + K8s CRDs"] --> A["audit-blackbox-targets.sh (post-upgrade CI gate)"]
    P["Prometheus (/api/v1/targets + probe_success)"] --> A
    P --> R["PrometheusRule: BlackboxTargetInventoryDrop / Absent"]
    R --> AM["Alertmanager Webhook"]
    AM -->|"POST https://oneuptime.com/heartbeat/{secret}"| IR["OneUptime Incoming Request Monitor"]
    IR --> INC["On-Call Incident + Auto-Resolve"]
    OU["OneUptime External Website / API Monitor"] -->|"Out-of-band synthetic probe"| API["Critical Public Endpoints"]
    OU --> INC
```

1. **Route your Prometheus inventory-drop and blackout alerts to OneUptime:** Follow the [OneUptime Prometheus Alertmanager integration guide](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager) to create an [Incoming Request monitor](https://oneuptime.com/docs/en/monitor/incoming-request-monitor) and point an Alertmanager webhook receiver at its `https://oneuptime.com/heartbeat/<secret-key>` URL. Each firing `BlackboxTargetInventoryDrop`, `BlackboxCriticalTargetAbsent`, or `BlackboxTotalProbeBlackout` alert opens an incident grouped by `requestBody.alerts[*].fingerprint` and auto-resolves once the missing target is restored.
2. **Keep an out-of-band probe on Tier-0 endpoints:** Pair your in-cluster Blackbox Exporter probes with external [OneUptime Website Monitors](https://oneuptime.com/docs/en/monitor/website-monitor) or [API Monitors](https://oneuptime.com/docs/en/monitor/api-monitor) on your highest-impact customer endpoints. Even if a broken Helm upgrade silently wipes out every in-cluster `ServiceMonitor`, your external synthetic checks keep probing independently from outside the cluster.

## Summary

- **Blackbox Exporter stores modules, never targets:** `blackbox.yaml` (`/config`), `/metrics`, and default pod logs will never list your Helm targets, and `/` only reflects a bounded, per-pod in-memory history (`--history.limit=100`).
- **Watch the `serviceMonitor.defaults.labels` replacement trap:** In `prometheus-blackbox-exporter` chart `12.1.0`, setting per-target `labels` replaces `defaults.labels` instead of merging, silently stripping Prometheus selector labels like `release: kube-prometheus-stack`. Put selector labels in root `commonLabels` and metric labels in `additionalMetricsRelabels`.
- **Inspect `discoveredLabels.__param_target`, not `labels.instance`:** For `ServiceMonitor` targets, `instance` is rewritten in `metricRelabelings` (which does not apply to `/api/v1/targets` or `up`). Check `discoveredLabels.__param_target`, `scrapeUrl`, and `droppedTargets` on `/api/v1/targets`, then verify live `probe_success` series.
- **Automate reconciliation and alert on absence:** Run `audit-blackbox-targets.sh` after Helm upgrades, alert on `BlackboxTargetInventoryDrop`, `BlackboxCriticalTargetAbsent`, and `BlackboxUnknownModuleRequests`, and pair in-cluster Blackbox probes with out-of-band synthetic monitoring in OneUptime.
