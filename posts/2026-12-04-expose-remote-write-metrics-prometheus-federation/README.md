# Expose Remote-Write-Ingested Metrics Through a Prometheus Federation Endpoint

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Prometheus Federation, Remote Write, Observability, Monitoring

Description: Configure a Prometheus relay with the remote-write receiver so /federate exposes pushed metrics, and avoid the five label, lookback, and histogram gotchas.

Your edge clusters sit behind NAT or a strict DMZ firewall, so they cannot be scraped from your central network. Instead, they push metrics via Prometheus Remote Write (`POST /api/v1/write`) into a regional or DMZ Prometheus server. Downstream, a central Prometheus server (or a third-party scraper) needs to pull a curated slice of those series from `/federate`.

Teams hit a wall here because they either assume `/federate` only exposes metrics collected by local `scrape_configs`, or they try `/federate`, get an empty response or mangled labels, and end up deploying Pushgateway or a custom proxy that they do not need.

You do not need an extra bridge component. **Prometheus `/federate` exposes remote-write-ingested (and OTLP-ingested) metrics natively**, with zero local scrape jobs configured on the relay server. When it looks broken, one of five concrete behaviors in Prometheus ingestion, lookback windows, label precedence, or histogram encoding is almost always responsible.

Every configuration, CLI response, and code reference in this guide was verified against **Prometheus `v3.16.0`** (`quay.io/prometheus/prometheus:v3.16.0`) using a live three-server Docker chain (`edge-prom` -> `relay-prom` -> `hub-prom`) and pinned upstream source code.

## Why `/federate` Already Serves Remote-Write Metrics

Prometheus does not track whether a time series entered its TSDB from a pull scrape, a recording rule, a Remote Write POST, or an OTLP POST. Both halves of the push-to-pull bridge share the same local TSDB:

1. **Ingress (`storage/remote/write_handler.go`)**: When `--web.enable-remote-write-receiver` is enabled, `POST /api/v1/write` decodes Remote Write 1.0 (`prometheus.WriteRequest`) and Remote Write 2.0 (`io.prometheus.write.v2.Request`) payloads and appends samples directly into local TSDB via `h.appendableV2.AppenderV2(ctx)` (see [storage/remote/write_handler.go](https://github.com/prometheus/prometheus/blob/v3.16.0/storage/remote/write_handler.go#L149-L164) and [lines 278-316](https://github.com/prometheus/prometheus/blob/v3.16.0/storage/remote/write_handler.go#L278-L316)). Enabling `--web.enable-otlp-receiver` writes `POST /api/v1/otlp/v1/metrics` into that same local storage.
2. **Egress (`web/federate.go`)**: When a client requests `GET /federate?match[]=...`, the handler opens `h.localStorage.Querier(mint, maxt)` over `[now - query.lookback-delta, now]`, selects matching series directly from local TSDB, picks the single latest non-stale sample per series, attaches missing `global.external_labels`, and encodes the exposition payload (see [web/federate.go](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go#L72-L158) and [lines 264-312](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go#L264-L312)).

Here is how samples and labels move across all three tiers:

```mermaid
flowchart LR
    EXP["Target Exporter (job=checkout, instance=demo-exporter:8000)"]
    PUSH["Push Agent or OTel Collector (no job, no instance)"]
    EDGE["Edge Prometheus (adds site=edge-eu, cluster=prod-eu before send)"]
    RELAY_IN["Relay /api/v1/write (--web.enable-remote-write-receiver)"]
    RELAY_TSDB["Relay Local TSDB (server mode, scrape_configs empty)"]
    RELAY_FED["Relay /federate (selects TSDB within 5m lookback, then adds missing relay=dmz-relay-1)"]
    HUB["Hub Prometheus (honor_labels: true, track_timestamps_staleness: true)"]

    EXP -->|"HTTP scrape"| EDGE
    EDGE -->|"POST /api/v1/write (PRW 1.0 or 2.0)"| RELAY_IN
    PUSH -->|"POST /api/v1/write"| RELAY_IN
    RELAY_IN -->|"AppenderV2 commit"| RELAY_TSDB
    RELAY_TSDB -->|"Querier(now-5m, now)"| RELAY_FED
    RELAY_FED -->|"GET /federate?match[]=..."| HUB
```

Notice one non-negotiable architectural constraint: **the edge sender can run in server mode or `--agent` mode, but the relay MUST run in server mode**. Prometheus Agent mode (`--agent`) uses WAL-only storage without a queryable TSDB. If you start the relay with `--agent --web.enable-remote-write-receiver` and request `/federate`, Prometheus `v3.16.0` returns HTTP `500`:

```text
HTTP/1.1 500 Internal Server Error
Content-Type: text/plain; charset=utf-8

unsupported operation with WAL-only storage
```

## Minimal Working Three-Tier Setup

The three configurations below reproduce the full `edge-prom -> relay-prom -> hub-prom` chain on Prometheus `v3.16.0`. All three configs pass `promtool check config` cleanly.

### 1. Edge Prometheus (`edge-prometheus.yml`)

The edge server scrapes its local targets, attaches `site` and `cluster` via `global.external_labels`, and streams samples to the relay over Remote Write 2.0:

```yaml
global:
  scrape_interval: 5s
  external_labels:
    site: edge-eu
    cluster: prod-eu

scrape_configs:
  - job_name: checkout
    static_configs:
      - targets: ['demo-exporter:8000']

  - job_name: edge-self
    scrape_native_histograms: true
    static_configs:
      - targets: ['localhost:9090']

remote_write:
  - url: http://relay-prom:9090/api/v1/write
    protobuf_message: io.prometheus.write.v2.Request
    send_native_histograms: true
```

### 2. Relay Prometheus (`relay-prometheus.yml` and startup flags)

The relay has **zero scrape jobs** (`scrape_configs: []`), sets its own `external_labels` (including an intentional `cluster` overlap to demonstrate precedence), and opens an out-of-order ingestion window so buffered or slightly delayed edge batches are not rejected:

```yaml
global:
  external_labels:
    relay: dmz-relay-1
    cluster: relay-default

storage:
  tsdb:
    out_of_order_time_window: 30m

scrape_configs: []
```

Start the relay in server mode with `--web.enable-remote-write-receiver`:

```bash
prometheus \
  --config.file=/etc/prometheus/relay-prometheus.yml \
  --web.enable-remote-write-receiver
```

In Prometheus `v3.16.0`, `--web.remote-write-receiver.accepted-protobuf-messages` defaults to accepting both `prometheus.WriteRequest` (Remote Write 1.0) and `io.prometheus.write.v2.Request` (Remote Write 2.0) (verified in [cmd/prometheus/main.go](https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/prometheus/main.go#L484-L489)). If you also ingest OTLP metrics from OpenTelemetry Collectors and want `/federate` to expose them too, add `--web.enable-otlp-receiver`.

### 3. Hub Prometheus (`hub-prometheus.yml`)

The hub scrapes `/federate` on the relay with `honor_labels: true`, `track_timestamps_staleness: true`, and `scrape_native_histograms: true`:

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: federate-relay
    honor_labels: true
    honor_timestamps: true
    track_timestamps_staleness: true
    scrape_native_histograms: true
    metrics_path: /federate
    params:
      'match[]':
        - '{__name__=~"demo_.*"}'
        - '{__name__="prometheus_http_request_duration_seconds"}'
    static_configs:
      - targets: ['relay-prom:9090']
```

Validate all three files before starting the servers:

```bash
for f in edge-prometheus.yml relay-prometheus.yml hub-prometheus.yml; do
  docker run --rm --entrypoint /bin/promtool \
    -v "$PWD:/cfg:ro" \
    quay.io/prometheus/prometheus:v3.16.0 \
    check config "/cfg/$f"
done
```

Expected validation output:

```text
Checking /cfg/edge-prometheus.yml
 SUCCESS: /cfg/edge-prometheus.yml is valid prometheus config file syntax

Checking /cfg/relay-prometheus.yml
 SUCCESS: /cfg/relay-prometheus.yml is valid prometheus config file syntax

Checking /cfg/hub-prometheus.yml
 SUCCESS: /cfg/hub-prometheus.yml is valid prometheus config file syntax
```

### Verify `/federate` Directly with `curl`

Query the relay's `/federate` endpoint directly using properly URL-encoded `match[]` parameters (see our [curl federation testing guide](https://oneuptime.com/blog/post/2026-11-30-how-to-test-prometheus-federation-with-curl-and-correctly-encoded-match-parameters/view) for quoting rules):

```bash
curl -sS -G http://relay-prom:9090/federate \
  --data-urlencode 'match[]={__name__=~"demo_.*"}'
```

Observed output from our live `v3.16.0` lab (where `demo_orders_total` and `demo_queue_depth` came from `edge-prom`, and `demo_push_jobs_total` was pushed directly via `POST /api/v1/write` without `job` or `instance`):

```text
# TYPE demo_orders_total untyped
demo_orders_total{cluster="prod-eu",instance="demo-exporter:8000",job="checkout",region="eu-west",service="checkout",site="edge-eu",relay="dmz-relay-1"} 106 1796393013760
# TYPE demo_push_jobs_total untyped
demo_push_jobs_total{env="prod",site="edge-eu",cluster="relay-default",instance="",relay="dmz-relay-1"} 42 1796393016431
# TYPE demo_queue_depth untyped
demo_queue_depth{cluster="prod-eu",instance="demo-exporter:8000",job="checkout",service="checkout",site="edge-eu",relay="dmz-relay-1"} 7 1796393013760
```

Every line in that response reveals an important rule about how Remote Write and `/federate` interact. Let's walk through the five gotchas that cause surprises in production.

## Five Gotchas When Federating Remote-Write Metrics

### Gotcha 1: Missing Receiver Flag (`404`) or Out-of-Order Rejections (`400`)

Before blaming `/federate`, verify samples actually landed in the relay's TSDB. Two ingestion errors stop data before `/federate` ever sees it:

- **Missing `--web.enable-remote-write-receiver`**: By default, `POST /api/v1/write` returns HTTP `404` (see [web/api/v1/api.go](https://github.com/prometheus/prometheus/blob/v3.16.0/web/api/v1/api.go#L2701-L2707)):

```text
HTTP 404 remote write receiver needs to be enabled with --web.enable-remote-write-receiver
```

- **Default `out_of_order_time_window: 0s`**: In Prometheus `v3.16.0`, out-of-order ingestion is configured in YAML under `storage.tsdb.out_of_order_time_window` (not as a CLI flag) and defaults to `0s` (see the [configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)). When HA edge pairs, retrying queues, or buffered collectors deliver a sample older than the latest ingested timestamp for that series, `storage/remote/write_handler.go` rejects it with HTTP `400 Bad Request`:
  - With `out_of_order_time_window: 0s`, delayed samples fail with `out of order sample`.
  - With `out_of_order_time_window: 30m`, a sample 2 minutes behind the head returned `HTTP 204` in our lab, while a sample 45 minutes behind returned `HTTP 400 too old sample` and logged `source=write_handler.go:239 msg="Out of order sample from remote write" err="too old sample"`.
- **PRW 1.0 vs. PRW 2.0 on HTTP 400**: Under Remote Write 1.0 (`prometheus.WriteRequest`), a single out-of-order sample causes `write()` to roll back the entire batch ([write_handler.go](https://github.com/prometheus/prometheus/blob/v3.16.0/storage/remote/write_handler.go#L155-L160)). Under Remote Write 2.0 (`io.prometheus.write.v2.Request`), `writeV2()` commits the valid samples in the batch as a partial write and returns `X-Prometheus-Remote-Write-Written-*` headers ([write_handler.go](https://github.com/prometheus/prometheus/blob/v3.16.0/storage/remote/write_handler.go#L299-L308)).

Check `prometheus_remote_storage_samples_failed_total` on the sender, and inspect `prometheus_http_requests_total{handler="/api/v1/write"}` (expect `code="204"`, watch for `code="400"` or `code="404"`), `prometheus_tsdb_out_of_order_samples_total`, `prometheus_tsdb_too_old_samples_total`, and `prometheus_api_remote_write_invalid_labels_samples_total` on the relay to confirm writes are succeeding.

### Gotcha 2: `{job=~".+"}` Drops Jobless Pushed Series (and the Hub Adds Its Own `job`)

Many federation examples copy `match[]={job=~".+"}` from older tutorials. That works for targets scraped by Prometheus because every scrape job attaches `job` and `instance`. Remote-write senders such as OpenTelemetry Collector, Telegraf, Grafana Alloy, or custom push scripts frequently emit metrics without `job` or `instance` (the same trap that affects [recording rules without a job label](https://oneuptime.com/blog/post/2026-11-30-how-to-include-recording-rules-without-a-job-label-in-prometheus-federation/view)).

In our lab, `demo_push_jobs_total{env="prod",site="edge-eu"}` had neither `job` nor `instance`. Filtering with `job=~".+"` silently omitted it:

```bash
curl -sS -G http://relay-prom:9090/federate \
  --data-urlencode 'match[]={__name__=~"demo_.*",job=~".+"}'
```

```text
# TYPE demo_orders_total untyped
demo_orders_total{cluster="prod-eu",instance="demo-exporter:8000",job="checkout",region="eu-west",service="checkout",site="edge-eu",relay="dmz-relay-1"} 106 1796393013760
# TYPE demo_queue_depth untyped
demo_queue_depth{cluster="prod-eu",instance="demo-exporter:8000",job="checkout",service="checkout",site="edge-eu",relay="dmz-relay-1"} 7 1796393013760
```

Even after you switch to `match[]={__name__=~"demo_.*"}`, watch what happens to `instance` versus `job` when `hub-prom` scrapes `/federate` with `honor_labels: true`:

- In [web/federate.go lines 176-178](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go#L176-L178), Prometheus injects `instance=""` into `externalLabels` if `instance` is unset. That causes `/federate` to emit `instance=""` on `demo_push_jobs_total`, which tells `hub-prom` (`honor_labels: true`) **not** to stamp `instance="relay-prom:9090"`.
- Prometheus does **not** inject `job=""`. Because `job` is absent from the exposition line, `hub-prom`'s `mutateSampleLabels()` ([scrape/scrape.go](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go#L650-L658)) attaches its own federation job name (`job="federate-relay"`).

Here is the exact JSON returned by `hub-prom` for `demo_push_jobs_total` in our live lab (where the test hub named its `honor_labels: true` job `federate-relay-honor` to compare it side by side with an `honor_labels: false` job in Gotcha 4):

```json
{
  "metric": {
    "__name__": "demo_push_jobs_total",
    "cluster": "relay-default",
    "env": "prod",
    "job": "federate-relay-honor",
    "relay": "dmz-relay-1",
    "site": "edge-eu"
  },
  "value": [1796393041.5, "42"]
}
```

**Fix:** Attach an explicit `job` label at the edge collector (for example via `write_relabel_configs` or an OpenTelemetry Collector `resource`/`attributes` processor), and filter `/federate` on `__name__` or a guaranteed routing label like `site` instead of assuming `job` is always present.

### Gotcha 3: `LookbackDelta` (`5m`) Hides Lagging or Backfilled Remote-Write Batches

This is the most confusing failure mode in push-to-pull bridges: a series is **confirmed inside the relay's TSDB**, shows up in `/api/v1/query_range`, and yet `/federate` returns **0 bytes**.

The cause is in [web/federate.go lines 73-74](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go#L73-L74) and [cmd/prometheus/main.go lines 646-647](https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/prometheus/main.go#L646-L647):

- `--query.lookback-delta` defaults to `5m` ("The maximum lookback duration for retrieving metrics during expression evaluations and federation").
- `/federate` only queries `[now - lookbackDelta, now]` and returns the single most recent sample per series in that window.

```mermaid
sequenceDiagram
    participant Edge as Edge Sender
    participant RelayTSDB as Relay TSDB (OOO window = 30m)
    participant RelayFed as Relay /federate (lookback = 5m)
    participant Hub as Hub Prometheus

    Edge->>RelayTSDB: POST /api/v1/write (sample timestamp = now - 6m)
    RelayTSDB-->>Edge: HTTP 204 No Content (stored in TSDB)
    Hub->>RelayFed: GET /federate?match[]={__name__="demo_delayed_batch_total"}
    RelayFed->>RelayTSDB: Querier(mint = now - 5m, maxt = now)
    RelayTSDB-->>RelayFed: 0 samples in [now - 5m, now]
    RelayFed-->>Hub: HTTP 200 OK (0 bytes)
```

In our live lab, we pushed `demo_delayed_batch_total` with timestamp `now - 6m` to `relay-prom` (`out_of_order_time_window: 30m`):

- `POST /api/v1/write` returned `HTTP 204`.
- `GET /api/v1/query_range?query=demo_delayed_batch_total&start=<now-10m>&end=<now>&step=60s` returned the series with value `"9"`.
- `GET /federate?match[]={__name__="demo_delayed_batch_total"}` returned **0 bytes**.

Keep two operational consequences in mind:

1. **Slow push intervals break federation.** If an edge exporter or batch pusher only flushes every 6-10 minutes, `/federate` will intermittently return nothing between flushes unless the push interval stays safely below `--query.lookback-delta` (keep flush intervals `<= 1m-2m` when using the default `5m` lookback).
2. **`/federate` never replays historical outages.** Even when `edge-prom` buffers 2 hours of WAL during a WAN outage and replays every sample into `relay-prom` once connectivity returns, `hub-prom` only scrapes the single latest sample inside the 5-minute window. Historical points older than `5m` remain on the relay and are never transferred over `/federate` (see [how to identify federation gaps that will not replay after an outage](https://oneuptime.com/blog/post/2026-11-30-how-to-identify-prometheus-federation-gaps-that-will-not-replay-after-a-network-outage/view)). Avoid raising `--query.lookback-delta` recklessly on the relay, because it is a global PromQL flag that also stretches how long dead metrics linger in instant queries and alert evaluations.

### Gotcha 4: Three-Tier `external_labels` Precedence and `honor_labels: false`

When `edge-prom`, `relay-prom`, and `hub-prom` each define labels, the exact stage where each label is added determines both **what you can filter on in `match[]`** and **which value wins on collision**:

- **Edge `external_labels`**: Added by `processExternalLabels()` in [storage/remote/queue_manager.go](https://github.com/prometheus/prometheus/blob/v3.16.0/storage/remote/queue_manager.go#L1406-L1412) *before* sending to the relay. They become **stored labels** inside `relay-prom`'s TSDB.
- **Relay `external_labels`**: Added in [web/federate.go lines 264-287](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go#L264-L287) *after* TSDB selection, and **only when that label name is not already present** on the stored series.
- **Hub scrape target labels**: Added by `mutateSampleLabels()` in [scrape/scrape.go](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go#L650-L697). With `honor_labels: false` (Prometheus's default for ordinary scrape configs), the hub overwrites `job` and `instance` with its own federation target labels and renames the originals to `exported_job` and `exported_instance`.

We verified all three behaviors live against `relay-prom`:

- `match[]={__name__=~"demo_.*",site="edge-eu"}` **returned all 3 series** because `site="edge-eu"` was stored in TSDB via remote write.
- `match[]={__name__=~"demo_.*",relay="dmz-relay-1"}` **returned 0 bytes** because `relay` is `relay-prom`'s own external label and does not exist in TSDB during selection (see [diagnosing empty federation results from external-label filters](https://oneuptime.com/blog/post/2026-11-30-how-to-diagnose-empty-federation-results-when-filtering-on-prometheus-external-labels/view)).
- On `demo_orders_total`, `edge-prom`'s `cluster="prod-eu"` beat `relay-prom`'s `cluster="relay-default"`. On `demo_push_jobs_total` (which arrived with no `cluster` label), `relay-prom` filled in `cluster="relay-default"`.

| Label Origin | Stored in Relay TSDB? | Filterable in Relay `match[]`? | On Collision Between Edge and Relay | On Hub (`honor_labels: true`) | On Hub (`honor_labels: false`) |
| --- | --- | --- | --- | --- | --- |
| Original scraped `job` / `instance` | Yes | Yes | N/A | Preserved (`job="checkout"`, `instance="demo-exporter:8000"`) | Renamed to `exported_job` / `exported_instance`; hub target values replace `job` / `instance` |
| Edge `global.external_labels` (`site`, `cluster`) | Yes (attached before remote write) | Yes | **Edge wins** (`cluster="prod-eu"`) | Preserved as stored | Preserved unless colliding with hub target labels |
| Relay `global.external_labels` (`relay`, `cluster`) | No (attached after TSDB select) | **No** (returns 0 series) | Relay fills only if absent (`cluster="relay-default"` on jobless push) | Preserved in hub TSDB | Preserved unless colliding with hub target labels |
| Missing `instance` on pushed series | Absent | Matches `instance=""` | Relay injects `instance=""` unless relay sets `instance` in `external_labels` | Kept absent (not overwritten by `relay-prom:9090`) | Set to `instance="relay-prom:9090"` |
| Missing `job` on pushed series | Absent | Matches `job=""` | Relay does **not** inject `job=""` | Hub stamps its own federation `job` name | Hub stamps its own federation `job` name |

Here is the side-by-side live `hub-prom` query output for `demo_orders_total` when scraped with `honor_labels: true` versus `honor_labels: false`:

```json
[
  {
    "metric": {
      "__name__": "demo_orders_total",
      "cluster": "prod-eu",
      "instance": "demo-exporter:8000",
      "job": "checkout",
      "region": "eu-west",
      "relay": "dmz-relay-1",
      "service": "checkout",
      "site": "edge-eu"
    },
    "value": [1796393041.474, "110"]
  },
  {
    "metric": {
      "__name__": "demo_orders_total",
      "cluster": "prod-eu",
      "exported_instance": "demo-exporter:8000",
      "exported_job": "checkout",
      "instance": "relay-prom:9090",
      "job": "federate-relay-nohonor",
      "region": "eu-west",
      "relay": "dmz-relay-1",
      "service": "checkout",
      "site": "edge-eu"
    },
    "value": [1796393041.474, "110"]
  }
]
```

Always set `honor_labels: true` on the hub's federation job unless you intentionally want the hub to re-key every series under the relay's identity.

### Gotcha 5: Native Histograms, `untyped` Metadata, and Timestamp Staleness

Three protocol details behave differently once metrics pass through `/federate`:

1. **Float metadata (`# HELP` and `# TYPE`) is dropped**: `web/federate.go` emits every float metric family as `dto.MetricType_UNTYPED` (`# TYPE demo_orders_total untyped`) with no `# HELP` lines ([web/federate.go](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go#L246-L256)). PromQL `rate()` and `increase()` still work on counters, but downstream tools relying on `/api/v1/metadata` on the hub will see `type: "unknown"` for federated floats.
2. **Native histograms silently disappear at two separate hops**:
   - **Edge -> Relay (`remote_write`)**: Even though the docs mention Remote Write 2.0 enables native histograms, in Prometheus `v3.16.0` `RemoteWriteConfig.UnmarshalYAML` ([config/config.go](https://github.com/prometheus/prometheus/blob/v3.16.0/config/config.go#L1554-L1588)) does not automatically flip `SendNativeHistograms` to `true`, and `QueueManager.AppendHistograms()` ([storage/remote/queue_manager.go](https://github.com/prometheus/prometheus/blob/v3.16.0/storage/remote/queue_manager.go#L1083-L1086)) skips all exponential native histograms when `send_native_histograms` is `false`. In our live test with `protobuf_message: io.prometheus.write.v2.Request` alone, `prometheus_remote_storage_histograms_total` stayed at `0` until we explicitly added `send_native_histograms: true`.
   - **Relay -> Hub (`/federate`)**: Standard exponential native histograms are skipped completely unless the client negotiates a protobuf exposition format (`TypeProtoDelim`, `TypeProtoText`, or `TypeProtoCompact`; see [web/federate.go lines 193-203](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go#L193-L203) and the [federation guide](https://prometheus.io/docs/prometheus/latest/federation/)). (Native histograms with custom buckets, schema `-53`, are converted to classic histogram buckets even over text.)

Verify native histogram federation on the relay with a protobuf `Accept` header (a plain `curl` with default text negotiation returns `0 bytes` for exponential native histograms):

```bash
# Default text negotiation -> 0 bytes for exponential native histograms
curl -sS -G http://relay-prom:9090/federate \
  --data-urlencode 'match[]={__name__="prometheus_http_request_duration_seconds",handler="/metrics"}'

# Protobuf text negotiation -> full native histogram payload
curl -sS -G http://relay-prom:9090/federate \
  -H 'Accept: application/vnd.google.protobuf;proto=io.prometheus.client.MetricFamily;encoding=text' \
  --data-urlencode 'match[]={__name__="prometheus_http_request_duration_seconds",handler="/metrics"}'
```

Observed protobuf response from our live `v3.16.0` relay:

```text
name:  "prometheus_http_request_duration_seconds"
type:  HISTOGRAM
metric:  {
  label:  { name: "cluster"  value: "prod-eu" }
  label:  { name: "handler"  value: "/metrics" }
  label:  { name: "instance" value: "localhost:9090" }
  label:  { name: "job"      value: "edge-self" }
  label:  { name: "site"     value: "edge-eu" }
  label:  { name: "relay"    value: "dmz-relay-1" }
  histogram:  {
    sample_count_float:  3
    sample_sum:  0.007170089
    schema:  3
    zero_threshold:  2.938735877055719e-39
    zero_count_float:  0
    positive_span:  { offset: -70  length: 3 }
    positive_count:  1
    positive_count:  1
    positive_count:  1
  }
  timestamp_ms:  1796393166357
}
```

Setting `scrape_native_histograms: true` on `hub-prom` puts `PrometheusProto` first in `scrape_protocols` and ingests the native histogram end to end (`histogram_count(prometheus_http_request_duration_seconds)` returned `"2"` on `hub-prom` from the previous scrape interval before the third `/metrics` request landed).

3. **Staleness across timestamped federation samples**: When an edge target goes down, `edge-prom` writes a stale NaN marker and streams it via `remote_write` into `relay-prom`. `web/federate.go` drops stale NaN markers ([lines 148-150](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go#L148-L150)), so the disappeared series stops showing up in `/federate`. Because every federated sample carries an explicit `timestamp_ms`, Prometheus disables automatic staleness marking on `hub-prom` unless you set `track_timestamps_staleness: true` in the hub's federation scrape config (covered in detail in our [timestamped federation staleness guide](https://oneuptime.com/blog/post/2026-11-30-how-to-configure-staleness-tracking-for-timestamped-prometheus-federation-samples/view)).

## Troubleshooting Empty or Missing Federated Series

Walk through this decision tree in order so you isolate ingestion, selector, lookback, and hub scrape issues in under two minutes:

```mermaid
flowchart TD
    START["Hub is missing remote-written series"] --> Q1{"Does relay /federate return HTTP 500 (or /api/v1/query_range return HTTP 422)?"}
    Q1 -->|"Yes"| FIX1["Remove --agent from relay; /federate and PromQL queries require server mode TSDB"]
    Q1 -->|"No"| Q2{"Does relay /api/v1/query_range (last 30m) return the series?"}
    Q2 -->|"No"| FIX2["Check sender logs, HTTP 404 (--web.enable-remote-write-receiver), or HTTP 400 (storage.tsdb.out_of_order_time_window)"]
    Q2 -->|"Yes"| Q3{"Is the latest sample newer than relay --query.lookback-delta (5m)?"}
    Q3 -->|"No"| FIX3["Fix edge flush interval or remote_write queue lag; /federate will not replay samples older than 5m"]
    Q3 -->|"Yes"| Q4{"Does curl /federate with match[]={__name__=SERIES} return lines?"}
    Q4 -->|"No (0 bytes)"| FIX4["If native histogram, test with protobuf Accept header and set send_native_histograms + scrape_native_histograms; otherwise check for stale NaN"]
    Q4 -->|"Yes"| Q5{"Does your actual match[] selector return lines on relay /federate?"}
    Q5 -->|"No"| FIX5["Remove relay external_labels or absent job matchers from match[]"]
    Q5 -->|"Yes"| FIX6["Inspect hub /api/v1/targets, honor_labels: true, sample_limit, and metric_relabel_configs"]
```

Use this reference table to map exact symptoms to fixes:

| Symptom | Verification Command or Metric | Root Cause | Fix |
| --- | --- | --- | --- |
| `POST /api/v1/write` returns `404` | `curl -i -X POST http://relay:9090/api/v1/write` | Remote write receiver disabled | Start relay with `--web.enable-remote-write-receiver` |
| `POST /api/v1/write` returns `400` (`out of order` or `too old sample`) | `rate(prometheus_remote_storage_samples_failed_total[5m])` on edge | Delayed or HA-replayed samples exceed `out_of_order_time_window` (`0s` default) | Set `storage.tsdb.out_of_order_time_window: 30m` on relay; consider PRW 2.0 for partial writes |
| `GET /federate` returns `500` (`unsupported operation with WAL-only storage`) | `curl -i -G http://relay:9090/federate --data-urlencode 'match[]={__name__=~".+"}'` | Relay started with `--agent` | Run relay in server mode (keep `--agent` on edge only) |
| Series exists in `query_range`, absent in `/federate` | Compare `timestamp(metric)` against `time()` on relay | Sample older than `--query.lookback-delta` (`5m`) or last sample is a stale NaN | Reduce remote-write flush lag below `5m`; do not rely on `/federate` for outage backfill |
| `match[]={relay="..."}` or `match[]={job=~".+"}` returns `0 bytes` | `curl -G http://relay:9090/api/v1/query --data-urlencode 'query=demo_push_jobs_total'` | Filtering on relay's own `external_labels` or a `job` label the pusher never sent | Filter only on stored labels (including edge `external_labels`) or `__name__` |
| Native histograms missing on hub | `prometheus_remote_storage_histograms_total` on edge; protobuf `Accept` test on relay | Missing `send_native_histograms: true` on edge or `scrape_native_histograms: true` on hub | Enable both flags; verify `PrometheusProto` negotiation on hub |
| `exported_job` / `exported_instance` appear on hub | Query series on hub `/api/v1/query` | `honor_labels: false` on hub federation scrape config | Set `honor_labels: true` on the hub's `/federate` job |

## When to Use Remote Write -> Relay -> Federation vs. Direct Remote Write

Before standardizing on a push-to-pull relay, weigh its trade-offs against direct Remote Write and pull-only federation (see our broader comparison of [Prometheus Remote Write vs. Federation vs. Remote Read](https://oneuptime.com/blog/post/2026-08-03-prometheus-remote-write-vs-federation-vs-remote-read/view) and [sending Remote Write between Prometheus servers](https://oneuptime.com/blog/post/2026-08-03-send-remote-write-data-between-prometheus-servers/view)):

| Capability | Edge -> Remote Write -> Relay -> `/federate` -> Hub | Edge -> Direct Remote Write -> Hub / Backend | Pull-Only Hierarchical Federation |
| --- | --- | --- | --- |
| Works when edge is behind NAT / outbound-only firewall | Yes (edge pushes to DMZ relay; hub pulls from DMZ) | Yes (edge pushes straight to central ingress) | No (hub must initiate connections into edge) |
| Replays historical data after edge-to-hub outage | Only up to relay; **hub misses gaps older than `5m`** | Yes (WAL replays directly to central store) | No |
| Downsampling via recording rules before central ingest | Yes (relay evaluates recording rules; hub federates aggregates only) | Only if edge runs in server mode with local rules | Yes |
| Preserves `# HELP`, `# TYPE`, and exemplars end to end | No (`# TYPE untyped`, no exemplars on `/federate`) | Yes (PRW 2.0 + `send_exemplars: true`) | No |
| Supports third-party pull-only scrapers downstream | Yes (`/federate` speaks standard Prometheus exposition) | No | Yes |

Use the Remote Write -> Relay -> `/federate` pattern when a security boundary splits push ingress from pull egress, when a DMZ relay must pre-aggregate high-cardinality edge series with recording rules before a hub pulls them, or when a downstream consumer can only scrape Prometheus exposition endpoints. If you need lossless historical replay across WAN outages, exemplars, and full metadata without managing a stateful relay TSDB, send Remote Write directly to your central storage backend instead.

## Monitor the Bridge and Query Centrally with OneUptime

A three-tier push-to-pull pipeline fails silently if nobody watches the queue between the edge and the relay. At minimum, alert on three signals:

- **Edge write failures**: `increase(prometheus_remote_storage_samples_failed_total[5m]) > 0`
- **Edge-to-relay lag approaching `LookbackDelta`**: `(prometheus_remote_storage_queue_highest_timestamp_seconds - prometheus_remote_storage_queue_highest_sent_timestamp_seconds) > 120` (gives you a 3-minute warning before samples fall out of the relay's 5-minute `/federate` window)
- **Relay federation errors**: `increase(prometheus_web_federation_errors_total[5m]) > 0` and `up{job="federate-relay"} == 0` on the hub

If your end goal is querying cross-cluster metrics, dashboards, and alerts in one place without chaining multiple Prometheus hops, you can also send OpenTelemetry or Prometheus metrics directly into [OneUptime's compatible telemetry endpoints](https://oneuptime.com/docs/en/telemetry/compatible-endpoints) and run [PromQL queries](https://oneuptime.com/docs/en/telemetry/promql) across every environment from a single backend.
