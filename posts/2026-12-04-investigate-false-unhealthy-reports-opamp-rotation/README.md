# How to Debug False Unhealthy Reports After OpAMP Endpoint or Credential Rotation

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, OpenTelemetry Collector, Security, Observability

Description: Investigate false ComponentHealth unhealthy alerts after OpAMP endpoint or credential rotation, separate control-plane bugs from real Collector outages, and verify the v0.162.0+ fix.

You rotate an OpAMP control-plane endpoint URL, Bearer token header, client certificate, or heartbeat interval by sending a `ConnectionSettingsOffers.opamp` message to your fleet of [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor) agents.

Seconds later, every rotated agent connects cleanly to the new endpoint with the new credentials, resets `sequence_num` to `0`, and immediately reports itself unhealthy with an empty `last_error` and an empty `component_health_map`:

```text
2026/12/04 16:45:53 [opamp-v1] AgentToServer seq=4 auth="Bearer token-v1" health={healthy=true last_error="" status="StatusOK" start_ns=1796402753159911912 status_ns=1796402753159911912 subcomponents=[extensions pipeline:traces]}
2026/12/04 16:45:59 [opamp-v1] >>> Pushed WS ConnectionSettingsOffers (endpoint="ws://127.0.0.1:14321/v1/opamp" hb=3)
2026/12/04 16:45:59 [opamp-v1] AgentToServer seq=6 auth="Bearer token-v1" health=<omitted> disconnect=true
2026/12/04 16:45:59 [opamp-v2] Agent connected (auth="Bearer token-v2")
2026/12/04 16:45:59 [opamp-v2] AgentToServer seq=0 auth="Bearer token-v2" health={healthy=false last_error="" status="" start_ns=0 status_ns=0 subcomponents=[]} remote_cfg=RemoteConfigStatuses_APPLIED(1)
2026/12/04 16:46:02 [opamp-v2] AgentToServer seq=1 auth="Bearer token-v2" health=<omitted>
2026/12/04 16:46:05 [opamp-v2] AgentToServer seq=2 auth="Bearer token-v2" health=<omitted>
```

The Supervisor's own `supervisor_agent_health_status` metric flips from `1` to `0`, your OpAMP fleet dashboard lights up red, and the agents stay stuck in `healthy: false` for hours. Yet if you check the hosts directly, every OpenTelemetry Collector still has the exact same PID, returns `200 OK` on its `health_check` endpoint, and keeps exporting spans, metrics, and logs without dropping a single batch.

This is the bug tracked in [opentelemetry-collector-contrib#51009](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/51009). It affects every OpAMP Supervisor release from **v0.98.0** through **v0.161.0** when `capabilities::accepts_opamp_connection_settings: true` is enabled (it defaults to `false`), and was fixed in **v0.162.0** by [PR #51015](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51015). Both the OpAMP Supervisor and the Collector `opamp` extension are **alpha**, so re-check release notes whenever you upgrade.

Every wire trace, Supervisor JSON log, Prometheus metric reading, recovery test, and failure mode below was reproduced locally using the official **v0.161.0** and **v0.166.0** `opampsupervisor` Linux release binaries, `otelcol-contrib` **v0.166.0**, and a spec-compliant mock server built on [opamp-go](https://github.com/open-telemetry/opamp-go) **v0.25.0** across both WebSocket (`ws://`) and HTTP (`http://`) transports.

## Why OpAMP Rotation Reports a Healthy Collector as Unhealthy

When an OpAMP server sends `ConnectionSettingsOffers.opamp` to a Supervisor with `accepts_opamp_connection_settings: true`, the Supervisor does not update headers or sockets in place. Instead, [`onOpampConnectionSettings`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.161.0/cmd/opampsupervisor/supervisor/supervisor.go#L1091-L1161) tears down the existing `opamp-go` client (`stopOpAMPClient()`) and constructs a brand-new client (`startOpAMPClient()`).

That client replacement hits an old startup assumption left over from before [PR #30237](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/30237) added runtime connection settings handling:

1. **`opamp-go` refuses to start without an initial `ComponentHealth`.** In [`validateCapabilities`](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/clientcommon.go#L80-L83), `opamp-go` returns `ErrHealthMissing` if `AgentCapabilities_ReportsHealth` is enabled and `ClientSyncedState.Health()` is `nil`.
2. **Supervisor `<= v0.161.0` hardcoded `Healthy: false` inside `startOpAMPClient()`.** At [`v0.161.0 supervisor.go:761-763`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.161.0/cmd/opampsupervisor/supervisor/supervisor.go#L761-L763), every call to `startOpAMPClient()` unconditionally executed:
   ```go
   if err := s.SetHealth(&protobufs.ComponentHealth{Healthy: false}); err != nil {
       return err
   }
   ```
   On initial boot, before the Collector starts, publishing `Healthy: false` is harmless because the Collector immediately starts and reports `Healthy: true`. During a runtime endpoint or credential rotation, however, the Collector is already running and healthy, so that call overwrites its real status with a synthetic `{Healthy: false, LastError: ""}`, decrements `supervisor_agent_health_status` from `1` to `0` ([`telemetry/metrics.go:52-61`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/telemetry/metrics.go#L52-L61)), and queues that poisoned health message onto the new client's first `AgentToServer` frame (`sequence_num = 0`).
3. **The bug hits both WebSocket and HTTP transports, plus failed-offer fallbacks.** Over WebSocket (`ws://` / `wss://`), [`wsClient.Stop()`](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/wsclient.go#L148-L157) sends a final `agent_disconnect` frame before closing the old socket; over HTTP polling (`http://` / `https://`), [`httpClient.Stop()`](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/httpclient.go#L94-L96) simply cancels the old poller and starts polling the new endpoint at `seq=0`. Both paths call `startOpAMPClient()` and transmit `healthy: false`. Worse, if `startOpAMPClient()` fails synchronously (for example on malformed offered PEM bytes) and rolls back to `oldServerConfig` at [`v0.161.0 supervisor.go:1155`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.161.0/cmd/opampsupervisor/supervisor/supervisor.go#L1155), the rollback calls `startOpAMPClient()` again and still publishes `Healthy: false`.

### Why the False Unhealthy State Never Self-Heals

You might expect the next heartbeat or a `ReportFullState` request from the OpAMP server to clear the bad status. Neither does, for three distinct protocol and implementation reasons:

- **The Collector `opamp` extension suppresses unchanged health reports (per spec).** The [OpAMP specification for `AgentToServer.health`](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#agenttoserverhealth) states that `health` may be omitted if nothing changed. Inside the Collector, [`initHealthReporting()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go#L575-L593) subscribes to the Collector's `status.Aggregator` once at startup, and [`statusAggregatorEventLoop()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go#L716-L749) zeroes timestamps and compares `proto.Equal(currentHealth, lastHealth)`. While pipelines remain `StatusOK`, the Collector never sends another `ComponentHealth` update to the Supervisor.
- **The internal Supervisor-to-Collector OpAMP link stays untouched.** Replacing the upstream `s.opampClient` does not restart the Supervisor's local `s.opampServer` listening for the Collector, and the Supervisor never sends `ServerToAgentFlags_ReportFullState` down to the Collector.
- **Sending `ReportFullState` from the remote server only echoes the poisoned cache.** When the remote OpAMP server sets `ServerToAgentFlags_ReportFullState`, `opamp-go`'s [`receivedProcessor`](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/receivedprocessor.go#L241-L252) copies `r.clientSyncedState.Health()` directly into the reply. Because `startOpAMPClient()` seeded that client with `{Healthy: false}`, `ReportFullState` faithfully replies `healthy=false` again.

```mermaid
sequenceDiagram
    participant Srv1 as OpAMP Server (Old Endpoint / Token)
    participant Srv2 as OpAMP Server (New Endpoint / Token)
    participant Sup as OpAMP Supervisor (v0.98.0 - v0.161.0)
    participant Col as Collector (opamp extension)

    Col->>Sup: ComponentHealth healthy=true, status=StatusOK
    Sup->>Srv1: AgentToServer seq=4 healthy=true, start_ns > 0
    Srv1-->>Sup: ConnectionSettingsOffers (OpAMP endpoint or headers)
    Note over Sup: onOpampConnectionSettings() stops old client
    Sup->>Srv1: AgentToServer seq=6 agent_disconnect (WS only)
    Note over Sup: startOpAMPClient() calls SetHealth(Healthy=false)
    Note over Sup: supervisor_agent_health_status drops from 1 to 0
    Sup->>Srv2: AgentToServer seq=0 healthy=false, last_error="", start_ns=0
    Note over Col: Same PID, StatusOK unchanged, omits duplicate health
    Sup->>Srv2: AgentToServer seq=1..N health omitted
    Srv2-->>Sup: ServerToAgentFlags_ReportFullState
    Sup->>Srv2: Replies with cached healthy=false (still poisoned)
```

In our live reproduction on **v0.161.0**, pushing `ReportFullState` to the affected Supervisor confirmed this exact behavior:

```text
2026/12/04 16:46:09 [opamp-v2] >>> Pushed WS ReportFullState
2026/12/04 16:46:09 [opamp-v2] AgentToServer seq=4 auth="Bearer token-v2" health={healthy=false last_error="" status="" start_ns=0 status_ns=0 subcomponents=[]} remote_cfg=RemoteConfigStatuses_APPLIED(1) conn_stat= disconnect=false
```

And over HTTP polling (`http://`), the exact same reset occurred on the first poll after the offer was delivered:

```text
2026/12/04 16:47:54 [opamp-v1] AgentToServer seq=3 auth="Bearer token-v1" health={healthy=true last_error="" status="StatusOK" start_ns=1796402874743000767 status_ns=1796402874743000767 subcomponents=[extensions pipeline:traces]} remote_cfg=RemoteConfigStatuses_APPLIED(1)
2026/12/04 16:48:24 [opamp-v1] >>> Sending ConnectionSettingsOffers (endpoint="http://127.0.0.1:14321/v1/opamp" hb=3)
2026/12/04 16:48:24 [opamp-v2] AgentToServer seq=0 auth="Bearer token-v2" health={healthy=false last_error="" status="" start_ns=0 status_ns=0 subcomponents=[]} remote_cfg=RemoteConfigStatuses_APPLIED(1)
2026/12/04 16:48:27 [opamp-v2] AgentToServer seq=1 auth="Bearer token-v2" health=<omitted>
```

## How to Distinguish a False Rotation Report from a Real Outage

When unhealthy alerts fire right after an OpAMP endpoint or credential rotation, your first job during incident triage is deciding whether telemetry collection is actually broken or only control-plane health reporting is wrong.

```mermaid
flowchart TD
    A["Control plane alerts agent unhealthy after OpAMP rotation"] --> B{"Is agent still connected to rotated OpAMP endpoint?"}
    B -->|No| C["Check Supervisor error logs for 401, TLS, or dial errors"]
    C --> D{"Collector health_check 200 and exporter sent_* rising?"}
    D -->|Yes| E["Control-plane rotation auth/network failure; data plane healthy"]
    D -->|No| F["Genuine Collector or host outage"]
    B -->|Yes| G{"Inspect latest ComponentHealth fields on server"}
    G -->|"healthy=false, last_error='', status='', start_ns=0, seq reset to 0"| H["Check Supervisor version and debug logs"]
    G -->|"last_error non-empty OR status=StatusRecoverableError / StatusPermanentError"| F
    H --> I{"Unpaired Setting health=false AND Collector PID unchanged + exporter sent_* rising?"}
    I -->|Yes| J["Confirmed false unhealthy report (Issue #51009 on <= v0.161.0)"]
    I -->|No| F
```

### Signal Matrix: False Report vs Control-Plane Auth Failure vs Genuine Outage

Use this matrix to separate the three failure modes in under two minutes:

| Diagnostic Signal | Issue `#51009` False Unhealthy (`<= v0.161.0`) | Rotation Auth/TLS Failure (Any Version, e.g., `401` Loop) | Genuine Collector Crash or Pipeline Outage |
|---|---|---|---|
| `ComponentHealth.healthy` | `false` immediately on `seq=0` after rotation | Server sees agent disconnected / stale last state | `false` from Collector or Supervisor crash handler |
| `ComponentHealth.last_error` | `""` (empty string) | N/A (disconnected) | Populated (for example `Agent process PID=... exited unexpectedly, exit code=1` or component error string) |
| `ComponentHealth.status` and `component_health_map` | `status=""`, empty map `[]` | N/A (disconnected) | `StatusRecoverableError`, `StatusPermanentError`, `StatusStopping`, or non-empty subcomponent map |
| `start_time_unix_nano` / `status_time_unix_nano` | Both `0` | N/A | Non-zero `status_time_unix_nano` from Collector, or `0` paired with Supervisor crash `last_error` |
| `sequence_num` and `remote_config_status` | `seq=0`, `remote_config_status=APPLIED` preserved | No new `AgentToServer` messages arrive on server | `seq` increments monotonically on existing connection |
| Supervisor metric `supervisor_agent_health_status` | Drops `1 -> 0` at exact rotation timestamp | Stays `1` on `v0.162.0+` (Collector still healthy locally); drops `1 -> 0` on `<= v0.161.0` | Drops `1 -> 0` |
| Supervisor HTTP `/health` (`healthcheck::endpoint`) | `200 OK` (does **not** inspect Collector health) | `200 OK` | Still `200 OK` (only checks `persistentState` and `cfgState` are non-nil) |
| Collector PID and `health_check` (`:13133/`) | Same PID; `200 OK` (`"status":"Server available"`) with continuous `uptime` | Same PID; `200 OK` with continuous `uptime` | PID missing/restarting, or `health_check` returns `503` / connection refused |
| Collector `otelcol_exporter_sent_*` and `send_failed_*` | `sent_*` keeps rising; `send_failed_*` flat | `sent_*` keeps rising; `send_failed_*` flat | `sent_*` stalls or `send_failed_*` spikes |

Watch out for the Supervisor's own `/health` endpoint trap: [`startHealthCheckServer()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L811-L837) returns `200 OK` whenever `s.persistentState != nil` and `s.cfgState != nil`. It is a liveness check for the Supervisor process itself, **not** an indicator of Collector pipeline health or OpAMP server connectivity. Always verify the Collector's `health_check` extension and exporter counters directly.

### OpAMP Wire Fields Reference (and the `ConnectionSettingsStatus` Gap)

When inspecting captures or server logs against the [OpAMP specification](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#componenthealth-message), check these exact fields:

| Protobuf Message / Field | OpAMP Spec Semantics | What `opampsupervisor` Actually Emits (`v0.166.0`) |
|---|---|---|
| `ComponentHealth.healthy` | `true` if agent is up and healthy | `false` at initial boot (`v0.161.0` also resets to `false` on every `OpAMPConnectionSettings` offer); `v0.162.0+` preserves `lastReportedHealth` |
| `ComponentHealth.last_error` | Human-readable error; spec says SHOULD be set when `healthy == false` | Empty `""` on the `#51009` synthetic reset; populated on Collector crash (`supervisor.go:2126-2139`), HUP reload error (`supervisor.go:2074`), or `"Supervisor is shutdown"` (`supervisor.go:2406`) |
| `ComponentHealth.status` | Agent-defined status string | Collector emits `StatusStarting`, `StatusOK`, `StatusRecoverableError`, `StatusPermanentError`, `StatusStopping`; synthetic Supervisor resets leave it `""` |
| `ComponentHealth.start_time_unix_nano` | Collector start timestamp (`0` if not running) | Set to `status_time_unix_nano` by [`opampextension`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go#L542-L548) when healthy (stays constant while `StatusOK`, `0` when unhealthy); zeroed by `#51009`, preserved verbatim on `v0.162.0+` |
| `ComponentHealth.status_time_unix_nano` | Timestamp when status was observed | Non-zero on every Collector-originated health message; `0` on synthetic Supervisor resets |
| `ComponentHealth.component_health_map` | Nested subcomponent health (`extensions`, `pipeline:traces`, etc.) | Populated by Collector `status.Aggregator`; empty on synthetic Supervisor resets |
| `ConnectionSettingsStatus` (`APPLYING` / `APPLIED` / `FAILED`) | Reports whether offered connection settings succeeded | **Always omitted by `opampsupervisor`.** [`SupportedCapabilities()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L106-L161) does not advertise `ReportsConnectionSettingsStatus` in `v0.166.0`; infer offer acceptance from `sequence_num` resetting to `0` on the new connection and Supervisor logs |

That last row catches a lot of teams off guard. Even though [opamp-go v0.25.0](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/receivedprocessor.go#L96-L118) implements `ConnectionSettingsStatus`, `cmd/opampsupervisor` does not enable `AgentCapabilities_ReportsConnectionSettingsStatus`, and its `OnOpampConnectionSettings` callback spawns `go s.onOpampConnectionSettings(...)` and returns `nil` immediately ([`supervisor.go:737-741`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L737-L741)). Do not wait for `ConnectionSettingsStatus=APPLIED` from the Supervisor.

## Step-by-Step Investigation Commands

### Step 1: Check Supervisor Debug Logs for an Unpaired `Setting health`

With `telemetry::logs::level: debug`, every real health update forwarded from the Collector prints a matched pair: `"Received health status from agent"` followed immediately by `"Setting health"`. On an affected **v0.161.0** Supervisor, a connection-settings rotation prints `"Setting health"` with `"healthy": false` and `"lastError": ""` right after `"Connecting to OpAMP server..."` with **no** `"Received health status from agent"` line before it:

```json
{"level":"debug","ts":1796402753.1601062,"logger":"supervisor","caller":"supervisor/supervisor.go:954","msg":"Received health status from agent","healthy":true}
{"level":"debug","ts":1796402753.1601114,"logger":"supervisor","caller":"supervisor/supervisor.go:2504","msg":"Setting health","healthy":true,"lastError":""}
{"level":"debug","ts":1796402759.888705,"logger":"supervisor","caller":"supervisor/supervisor.go:1044","msg":"Stopping OpAMP client..."}
{"level":"debug","ts":1796402759.8947325,"logger":"supervisor","caller":"supervisor/supervisor.go:706","msg":"Connecting to OpAMP server...","endpoint":"ws://127.0.0.1:14321/v1/opamp","headers":{"Authorization":["[REDACTED]"]}}
{"level":"debug","ts":1796402759.8947995,"logger":"supervisor","caller":"supervisor/supervisor.go:2504","msg":"Setting health","healthy":false,"lastError":""}
{"level":"info","ts":1796402759.8952668,"logger":"supervisor","caller":"supervisor/supervisor.go:1066","msg":"Connected to the OpAMP server."}
```

Filter JSON Supervisor logs with `jq` to spot rotation-induced resets or connection errors immediately:

```bash
jq -R -r 'fromjson? | select(type == "object")
  | select((.msg // "") | test("Stopping OpAMP client|Connecting to OpAMP server|Connected to the OpAMP server|Received health status|Setting health|New OpAMP settings|Failed to connect|Cannot connect|Server responded"))
  | "\(.ts // "-") [\(.level // "-")] \(.caller // "-") \(.msg) healthy=\(if has("healthy") then (.healthy | tostring) else "-" end) lastError=\(if has("lastError") then (.lastError | tojson) else "-" end) endpoint=\(.endpoint // "-") error=\(.error // "-")"' \
  /var/log/opamp-supervisor/supervisor.log
```

### Step 2: Verify Collector Health, PID Continuity, and Live Export Throughput

Run this quick host-side (or `kubectl exec`) triage script to verify whether the Collector data plane is actually healthy while OpAMP reports unhealthy:

```bash
#!/usr/bin/env bash
set -euo pipefail

COLLECTOR_HEALTH_URL="${COLLECTOR_HEALTH_URL:-http://127.0.0.1:13133/}"
COLLECTOR_METRICS_URL="${COLLECTOR_METRICS_URL:-http://127.0.0.1:18888/metrics}"
SUPERVISOR_METRICS_URL="${SUPERVISOR_METRICS_URL:-http://127.0.0.1:18889/metrics}"
WINDOW_SECONDS="${WINDOW_SECONDS:-10}"

echo "=== 1. Process Check ==="
ps -eo pid,ppid,etime,comm,args | grep -E 'opampsupervisor|otelcol' | grep -v grep || true

echo ""
echo "=== 2. Supervisor Health Metric ==="
curl -sf "$SUPERVISOR_METRICS_URL" | grep -E '^supervisor_agent_(health|fallback)_status' || echo "Supervisor metrics unreachable"

echo ""
echo "=== 3. Collector health_check Extension ==="
curl -sS -w "\nHTTP %{http_code}\n" "$COLLECTOR_HEALTH_URL" || true

echo ""
echo "=== 4. Collector Exporter Counters (t=0s vs t=${WINDOW_SECONDS}s) ==="
read_exporter_metrics() {
  curl -sf "$COLLECTOR_METRICS_URL" \
    | grep -E '^otelcol_exporter_(sent|send_failed)_(spans|metric_points|log_records)' || true
}
echo "-- t=0s --"
read_exporter_metrics
sleep "$WINDOW_SECONDS"
echo "-- t=${WINDOW_SECONDS}s --"
read_exporter_metrics
```

In our live **v0.161.0** test right after rotation, this check produced the exact smoking-gun split between control plane and data plane:

```text
Collector PID after rotation: 504214 (unchanged=1)
Collector health_check: {"status":"Server available","upSince":"2026-12-04T16:45:53.159915778Z","uptime":"14.777096641s"}
Supervisor /health HTTP: 200
Supervisor metric: supervisor_agent_health_status{otel_scope_name="opamp-supervisor",otel_scope_schema_url="",otel_scope_version=""} 0
OTLP POST after rotation HTTP: 200
Collector exported spans after: otelcol_exporter_sent_spans{exporter="otlp_http",server_address="127.0.0.1",server_port="14319",url_path="/v1/traces"} 2
```

Notice the combination: `supervisor_agent_health_status` is `0`, yet Collector PID `504214` never restarted, `health_check` reports continuous uptime, and `otelcol_exporter_sent_spans` incremented from `1` to `2`.

## Other Rotation Pitfalls to Rule Out (Even on `v0.162.0+` and `v0.166.0`)

Upgrading past `v0.161.0` fixes `#51009`, but five other behaviors in [`onOpampConnectionSettings`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1111-L1192) still cause control-plane health alerts during endpoint or credential rotations if your OpAMP server is not careful:

1. **Omitting `destination_endpoint` in a header-only or cert-only offer silently fails validation.** In [`supervisor.go:1119-1158`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1119-L1158), `onOpampConnectionSettings` starts with an empty `config.OpAMPServer` struct and only copies `Endpoint` when `settings.DestinationEndpoint != ""`. If your server rotates only `Headers` or `Certificate` without repeating `DestinationEndpoint`, `newServerConfig.Validate()` rejects the offer and logs:
   ```json
   {"level":"error","caller":"supervisor/supervisor.go:1156","msg":"New OpAMP settings resulted in invalid configuration","error":"server::endpoint must be specified"}
   ```
   The Supervisor stays on the old connection, and because it does not emit `ConnectionSettingsStatus=FAILED`, your server sees no error until the old credential expires and the agent drops offline.
2. **A bad rotated token (`401 Unauthorized`), wrong mTLS cert, or unreachable endpoint does NOT roll back.** Look closely at [`supervisor.go:1180-1190`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1180-L1190): the rollback to `oldServerConfig` only triggers if `s.startOpAMPClient()` returns a synchronous error (such as invalid PEM bytes in `LoadTLSConfig`). Both `wsClient.Start()` ([`wsclient.go:143-145`](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/wsclient.go#L143-L145)) and `httpClient.Start()` ([`httpclient.go:88-90`](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/httpclient.go#L88-L90)) dial in a background goroutine and return `nil` immediately (also discussed in [opamp-go#261](https://github.com/open-telemetry/opamp-go/issues/261)). When we pushed a wrong Bearer token (`Bearer wrong-token`) on **v0.166.0**, the Supervisor closed `opamp-v1`, did not roll back, and retried `opamp-v2` indefinitely while the Collector kept exporting traces and `supervisor_agent_health_status` stayed `1`:
   ```json
   {"level":"error","caller":"client/wsclient.go:300","msg":"Server responded with status=401 Unauthorized"}
   {"level":"error","caller":"supervisor/supervisor.go:731","msg":"Failed to connect to the OpAMP server","error":"websocket: bad handshake"}
   {"level":"error","caller":"client/wsclient.go:352","msg":"Connection failed (websocket: bad handshake), will retry."}
   ```
3. **Omitting `certificate` clears startup mTLS client certificates, and `tls` server settings are not dynamically updated.** Per the [OpAMP spec](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#opampconnectionsettingscertificate), [`supervisor.go:1133-1153`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1133-L1153) always clears `CertFile`/`KeyFile`/`CertPem`/`KeyPem` before applying `settings.Certificate`, so an endpoint or header offer that omits `Certificate` strips mTLS client auth. Also note that on **v0.119.0–v0.164.0**, [GHSA-c35f-chp7-9chr](https://github.com/open-telemetry/opentelemetry-collector-contrib/security/advisories/GHSA-c35f-chp7-9chr) wiped `server::tls` verification entirely on offers without `Certificate` (fixed in **v0.165.0**; see [How to Preserve TLS Server Verification When OpAMP Connection Settings Change](https://oneuptime.com/blog/post/2026-12-03-opamp-preserve-tls-server-verification/view)).
4. **Non-positive `heartbeat_interval_seconds` broke HTTP clients on `v0.136.0`–`v0.159.0`.** In [issue #50268](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50268) (introduced with heartbeat support in `v0.136.0` and fixed in **v0.160.0** via [PR #50305](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50305)), an offer that omitted `heartbeat_interval_seconds` (leaving it `0`) caused `opamp-go`'s HTTP client to refuse startup with `heartbeat interval for httpclient must be greater than zero` and fail to restore the old interval on rollback.
5. **Rotated `OpAMPConnectionSettings` live in memory only.** The Supervisor does not persist server-pushed `OpAMPConnectionSettings` to `storage::directory` (see [How to Preserve OpAMP Collector Identity and Cached Config Across Pod Restarts](https://oneuptime.com/blog/post/2026-12-03-opamp-persist-identity-cached-config/view)). If you rotate an endpoint or token via OpAMP without also updating `supervisor.yaml` (or your Kubernetes Secret), the next pod restart reverts to the old credentials.

## How PR `#51015` Fixes It (and Why Naive Fixes Were Unsafe)

A naive fix for `#51009` would have seeded the replacement client from `s.lastHealthFromClient`. That introduces a subtle regression: `lastHealthFromClient` only records health messages arriving *from the Collector*, and also drives `config_apply_timeout` decisions ([`supervisor.go:2184-2191`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2184-L2191)). It is **not** updated when the Supervisor itself detects an unexpected Collector crash and calls `s.SetHealth(&protobufs.ComponentHealth{Healthy: false, LastError: "Agent process PID=... exited unexpectedly..."})`. If a connection-settings offer arrived while the Collector was dead in its 5-second restart backoff, reseeding from `lastHealthFromClient` would revive the stale `Healthy: true` value and hide a real crash.

[PR #51015](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51015) (shipped in **v0.162.0**) solves this cleanly by keeping the two states separate:

- `lastHealthFromClient` stays dedicated to Collector-originated health for `config_apply_timeout`.
- A new mutex-guarded `lastReportedHealth` field ([`v0.166.0 supervisor.go:177-187`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L177-L187)) clones (`proto.Clone`) every `ComponentHealth` published through `SetHealth`, whether it came from the Collector or from process supervision (PR `#51015` also routed the remaining direct `s.opampClient.SetHealth(...)` calls in `runAgentProcess` and `Shutdown` through `s.SetHealth`).
- Inside `startOpAMPClient()`, [`publishLastReportedHealth()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2567-L2579) locks `healthMu`, publishes `Healthy: false` only when `lastReportedHealth == nil` (initial boot), and otherwise replays the exact cloned `lastReportedHealth` onto the replacement client without racing concurrent updates.

```mermaid
stateDiagram-v2
    [*] --> BootUnhealthy: startOpAMPClient() with lastReportedHealth == nil
    BootUnhealthy --> RunningHealthy: Collector reports StatusOK (healthy=true)
    RunningHealthy --> FalseUnhealthyBug: OpAMPConnectionSettings on v0.98.0 - v0.161.0
    FalseUnhealthyBug --> RunningHealthy: Only after Collector restart or status transition
    RunningHealthy --> RunningHealthy: OpAMPConnectionSettings on v0.162.0+ (replays cloned lastReportedHealth)
    RunningHealthy --> ProcessCrashUnhealthy: Collector exits unexpectedly (Supervisor SetHealth false + LastError)
    ProcessCrashUnhealthy --> ProcessCrashUnhealthy: OpAMPConnectionSettings on v0.162.0+ (preserves crash LastError)
    ProcessCrashUnhealthy --> RunningHealthy: Collector restarts and reports StatusOK
```

Repeating the exact same WebSocket rotation on **opampsupervisor v0.166.0** confirms that not only `healthy=true`, but also the original `start_ns`, `status_ns`, `status="StatusOK"`, and full `subcomponents` map survive verbatim on `seq=0` of the new connection, with zero dip in `supervisor_agent_health_status`:

```text
2026/12/04 16:46:16 [opamp-v1] AgentToServer seq=5 auth="Bearer token-v1" health={healthy=true last_error="" status="StatusOK" start_ns=1796402776877652713 status_ns=1796402776877652713 subcomponents=[extensions pipeline:traces]}
2026/12/04 16:46:23 [opamp-v1] >>> Pushed WS ConnectionSettingsOffers (endpoint="ws://127.0.0.1:14321/v1/opamp" hb=3)
2026/12/04 16:46:23 [opamp-v1] AgentToServer seq=7 auth="Bearer token-v1" health=<omitted> disconnect=true
2026/12/04 16:46:23 [opamp-v2] Agent connected (auth="Bearer token-v2")
2026/12/04 16:46:23 [opamp-v2] AgentToServer seq=0 auth="Bearer token-v2" health={healthy=true last_error="" status="StatusOK" start_ns=1796402776877652713 status_ns=1796402776877652713 subcomponents=[extensions pipeline:traces]} remote_cfg=RemoteConfigStatuses_APPLIED(1)
```

And in the **v0.166.0** Supervisor debug log:

```json
{"level":"debug","ts":1796402783.6751957,"logger":"supervisor","caller":"supervisor/supervisor.go:1064","msg":"Stopping OpAMP client..."}
{"level":"debug","ts":1796402783.6806617,"logger":"supervisor","caller":"supervisor/supervisor.go:721","msg":"Connecting to OpAMP server...","endpoint":"ws://127.0.0.1:14321/v1/opamp","headers":{"Authorization":["[REDACTED]"]}}
{"level":"debug","ts":1796402783.6807382,"logger":"supervisor","caller":"supervisor/supervisor.go:2586","msg":"Setting health","healthy":true,"lastError":""}
{"level":"info","ts":1796402783.681224,"logger":"supervisor","caller":"supervisor/supervisor.go:1086","msg":"Connected to the OpAMP server."}
```

### Release Matrix: Why You Should Upgrade Directly to `v0.166.0`

If you are upgrading specifically for rotation reliability, do not stop at `v0.162.0`. Several closely related fixes landed between `v0.160.0` and `v0.166.0`:

| OpAMP Supervisor Release | Issue `#50268` (Heartbeat `0` Breaks HTTP) | Issue `#51009` (False `Healthy: false` on Rotation) | `GHSA-c35f-chp7-9chr` (TLS Verification Wiped on Offer) | Issue `#52300` (`APPLYING` Stuck Across Restart) |
|---|---|---|---|---|
| `v0.98.0` to `v0.159.0` | Affected (`>= v0.136.0`) | Affected | Affected (`>= v0.119.0`) | Affected (`>= v0.128.0`) |
| `v0.160.0` to `v0.161.0` | Fixed ([PR #50305](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50305)) | Affected | Affected | Affected |
| `v0.162.0` to `v0.164.0` | Fixed | Fixed ([PR #51015](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51015)) | Affected | Affected |
| `v0.165.0` | Fixed | Fixed | Fixed (`4ee3b7a`) | Affected |
| **`v0.166.0`** | **Fixed** | **Fixed** | **Fixed** | **Fixed** ([guide](https://oneuptime.com/blog/post/2026-12-03-opamp-config-stuck-applying-supervisor-restart/view)) |

## Recovering Stuck Agents and Running Safe Rotations

### Recovering Live Agents Still Running `v0.98.0` to `v0.161.0`

If you hit `#51009` in production before you can roll out `v0.166.0`, avoid the two common mistakes:

1. **Do not waste time pushing `ReportFullState` or a no-op remote config.** `ReportFullState` echoes the cached `Healthy: false`, and pushing an unchanged remote config produces no diff in `composeMergedConfig` so the Collector does not restart.
2. **Be careful restarting the Supervisor itself.** Because `OpAMPConnectionSettings` is never persisted to disk, restarting the Supervisor resets `server::endpoint`, `server::headers`, and client certificates back to `supervisor.yaml`. If your old endpoint or token was already revoked, restarting the Supervisor strands the agent offline; if the old endpoint is still up and immediately re-sends the same rotation offer, the agent lands right back in `Healthy: false`. Only restart the Supervisor after updating `supervisor.yaml` (or upgrading the binary to `v0.166.0`).
3. **Prefer `CommandType_Restart` for immediate remote recovery (if enabled).** When `capabilities::accepts_restart_command: true`, sending `ServerToAgentCommand{Type: CommandType_Restart}` calls [`handleRestartCommand()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1996-L2011), which restarts **only** the child Collector process while leaving the Supervisor connected to the rotated endpoint and credentials. In our live **v0.161.0** test, sending `CommandType_Restart` restarted Collector PID `504214 -> 505449`, kept the agent authenticated on `opamp-v2` with `Bearer token-v2`, emitted a fresh `StatusOK` (`healthy=true`, full `subcomponents`), and flipped `supervisor_agent_health_status` back to `1`:
   ```text
   2026/12/04 16:46:11 [opamp-v2] >>> Pushed WS CommandType_Restart
   2026/12/04 16:46:11 [opamp-v2] AgentToServer seq=6 auth="Bearer token-v2" health={healthy=false last_error="" status="StatusStopping" ...}
   2026/12/04 16:46:11 [opamp-v2] AgentToServer seq=13 auth="Bearer token-v2" health={healthy=true last_error="" status="StatusOK" start_ns=1796402771651626520 status_ns=1796402771651626520 subcomponents=[extensions pipeline:traces]}
   ```
   Stagger `CommandType_Restart` in small batches because restarting the Collector briefly pauses local telemetry ingestion.

### Rotating Credentials Without Replacing the OpAMP Client

If your only reason for enabling `accepts_opamp_connection_settings: true` is periodic Bearer token or Basic Auth rotation, consider using Supervisor auth extensions (`oauth2client`, `bearertokenauth`, or `basic_auth`) via `--feature-gates=opampsupervisor.Extensions` on **v0.153.0+** instead of server-pushed `OpAMPConnectionSettings`. Over HTTP, `opamp-go` invokes `HeaderFunc` on every poll without replacing the client; over WebSocket, dropping the socket triggers an internal reconnect on the existing `wsClient` instance while keeping `ClientSyncedState.Health()` intact. See [How to Enable Experimental Authentication Extensions in the OpAMP Supervisor](https://oneuptime.com/blog/post/2026-12-04-enable-experimental-auth-extensions-opamp-supervisor/view) for the full configuration and transport tradeoffs.

### Safe Zero-Downtime OpAMP Rotation Workflow

```mermaid
flowchart LR
    S1["1. Upgrade Supervisor fleet to v0.166.0"] --> S2["2. Enable dual-credential / dual-endpoint overlap on server"]
    S2 --> S3["3. Update supervisor.yaml or K8s Secret with new config"]
    S3 --> S4["4. Push OpAMPConnectionSettings to 1-5% canary ring"]
    S4 --> S5{"Canary seq=0 healthy=true AND exporter sent_* steady?"}
    S5 -->|No| S6["Halt rollout; check Supervisor logs for 401/TLS/validate errors"]
    S5 -->|Yes| S7["5. Roll offer to remaining rings"]
    S7 --> S8["6. Verify 100% fleet on new endpoint/token, then revoke old credential"]
```

Use this pre-flight and post-rotation checklist before every endpoint, token, or mTLS rotation:

| Phase | Check | Why It Matters |
|---|---|---|
| Pre-flight | Confirm `opampsupervisor` is **`v0.166.0`** (or at minimum `>= v0.165.0` for TLS safety + `>= v0.162.0` for `#51009`) | Eliminates `#51009`, `GHSA-c35f-chp7-9chr`, `#50268`, and `#52300` |
| Pre-flight | Keep both old and new endpoints/tokens valid simultaneously during cutover | Prevents permanent agent loss if an offer fails validation or a pod restarts before config persistence |
| Pre-flight | Always populate `destination_endpoint`, positive `heartbeat_interval_seconds`, and `certificate` (if using mTLS) in every `OpAMPConnectionSettings` offer | Avoids empty-endpoint validation rejection (`supervisor.go:1156`) and accidental client-cert removal (`supervisor.go:1138-1153`) |
| Canary | Verify rotated canary sends `seq=0` with `healthy=true`, non-zero `start_time_unix_nano`, and `supervisor_agent_health_status == 1` | Proves end-to-end auth, TLS, and health preservation before fleet rollout |
| Post-rotation | Persist the new endpoint/credentials into `supervisor.yaml` / Helm values / Secrets before retiring old credentials | Prevents restarts from reverting to revoked startup credentials |

## Preventing False Fleet-Wide Paging in OneUptime

A single control-plane bug like `#51009` should never page on-call as a P1 telemetry blackout when every Collector is still shipping data. You can make alerting resilient in [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) by pairing control-plane health signals with data-plane signals:

1. **Expose Supervisor self-telemetry and Collector health cleanly.** Enable the Supervisor's Prometheus reader (for `supervisor_agent_health_status`) alongside the Collector's `health_check` extension and internal metrics:
   ```yaml
   # supervisor.yaml excerpt (verified on opampsupervisor v0.166.0)
   capabilities:
     accepts_remote_config: true
     reports_effective_config: true
     reports_health: true
     accepts_opamp_connection_settings: true
     accepts_restart_command: true
     reports_heartbeat: true
   telemetry:
     logs:
       level: info
     metrics:
       level: detailed
       readers:
         - pull:
             exporter:
               prometheus:
                 host: 127.0.0.1
                 port: 18889
   ```
   If you add `health_check` locally alongside remote configs, make sure you preserve the injected `opamp` extension (see [How to Keep the OpAMP Extension When Adding Collector Extensions Locally](https://oneuptime.com/blog/post/2026-12-03-opamp-keep-extension-local-extensions/view)).
2. **Ingest Collector and Supervisor internal metrics into OneUptime via OTLP** (promoting a shared host label such as `host_name` from the `host.name` resource attribute or Prometheus scrape relabeling, since `supervisor_agent_health_status` only emits `otel_scope_*` labels natively) and split alerting into two severities using [OneUptime Metrics Monitors](https://oneuptime.com/docs/en/monitor/metrics-monitor) and [OneUptime API Monitors](https://oneuptime.com/docs/en/monitor/api-monitor) against `:13133/`. For metrics-only or logs-only Collectors, substitute `otelcol_exporter_sent_metric_points` / `otelcol_exporter_send_failed_metric_points` or `otelcol_exporter_sent_log_records` / `otelcol_exporter_send_failed_log_records`:
   - **Critical (Page On-Call) - Genuine Pipeline Outage:** Collector `health_check` fails (`!= 200`), or `supervisor_agent_health_status == 0` while Collector export throughput drops to zero or goes absent after a crash (`unless`), or export failures spike:
     ```promql
     (
       (supervisor_agent_health_status == 0)
         unless on(host_name) (
           sum by (host_name) (rate(otelcol_exporter_sent_spans[5m])) > 0
         )
     )
     or (
       (supervisor_agent_health_status == 0)
         and on(host_name) (
           sum by (host_name) (rate(otelcol_exporter_send_failed_spans[5m])) > 0
         )
     )
     ```
   - **Warning (Ticket / Slack, No Page) - Control-Plane Health Mismatch:** `supervisor_agent_health_status == 0` while Collector data-plane export rate stays healthy with zero send failures:
     ```promql
     (supervisor_agent_health_status == 0)
       and on(host_name) (
         sum by (host_name) (rate(otelcol_exporter_sent_spans[5m])) > 0
       )
       unless on(host_name) (
         sum by (host_name) (rate(otelcol_exporter_send_failed_spans[5m])) > 0
       )
     ```

That two-tier split turns an OpAMP rotation glitch or control-plane `401` reconnect loop into a clear, actionable engineering ticket instead of a false midnight outage alert, while still paging immediately if a Collector actually crashes or stops exporting telemetry.

## Related Reading

- [How to Preserve TLS Server Verification When OpAMP Connection Settings Change](https://oneuptime.com/blog/post/2026-12-03-opamp-preserve-tls-server-verification/view)
- [How to Enable Experimental Authentication Extensions in the OpAMP Supervisor](https://oneuptime.com/blog/post/2026-12-04-enable-experimental-auth-extensions-opamp-supervisor/view)
- [How to Investigate OpAMP Configs Stuck in APPLYING After a Supervisor Restart](https://oneuptime.com/blog/post/2026-12-03-opamp-config-stuck-applying-supervisor-restart/view)
- [How to Preserve OpAMP Collector Identity and Cached Config Across Pod Restarts](https://oneuptime.com/blog/post/2026-12-03-opamp-persist-identity-cached-config/view)
