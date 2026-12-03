# How to Investigate OpAMP Configs Stuck in APPLYING After a Supervisor Restart

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, Supervisor, Troubleshooting, Observability

Description: Debug OpenTelemetry OpAMP configurations stuck in APPLYING after a Supervisor restart, inspect persistent_state.yaml, recover live agents, and verify the v0.166.0 fix.

You push a remote configuration update to an OpenTelemetry Collector fleet managed by the [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor). A node reboots, a pod gets evicted, or `systemctl restart` hits the Supervisor right while the new config is being applied.

When the Supervisor comes back online, the Collector is healthy and serving traffic with the new configuration, yet your OpAMP control plane stays stuck on `APPLYING` forever:

```json
{
  "connected": true,
  "healthy": true,
  "remote_config_status": {
    "config_hash": "1111111111111111111111111111111111111111111111111111111111111111",
    "status": "RemoteConfigStatuses_APPLYING",
    "status_num": 2,
    "error_message": ""
  }
}
```

You wait well past `agent::config_apply_timeout`. Neither `APPLIED` nor `FAILED` ever arrives, and any control plane or CI rollout waiting for a terminal status before advancing is blocked.

This is the bug reported in [opentelemetry-collector-contrib issue #52300](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52300) (filed against Supervisor `v0.154.0`) and fixed by [PR #52538](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52538), which shipped in **`v0.166.0`** (released November 24, 2026). Both the OpAMP Supervisor and the Collector `opamp` extension are **alpha**, so re-check release notes when upgrading.

Everything below was verified against the pinned `v0.165.0` and `v0.166.0` Supervisor source code and reproduced locally with the official `opampsupervisor` `v0.165.0` and `v0.166.0` binaries, `otelcol-contrib` `v0.166.0`, and a spec-compliant test server built on [opamp-go](https://github.com/open-telemetry/opamp-go) `v0.25.0`.

## How the OpAMP RemoteConfigStatus State Machine Works

The [OpAMP specification](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#remoteconfigstatus-message) defines four values for `RemoteConfigStatus.status`, paired with `last_remote_config_hash` (the opaque `config_hash` bytes from `AgentRemoteConfig`) and an optional `error_message`:

| Enum name | Numeric value | Meaning | How the Supervisor handles it |
|---|---|---|---|
| `UNSET` | `0` | No remote config status recorded | Initial boot writes `last_remote_config_status: null` to `persistent_state.yaml`; `opamp-go` reports `UNSET` (`0`) until the first remote config is processed |
| `APPLIED` | `1` | Remote config applied and healthy | Written as `status: 1` after `config_apply_timeout` elapses with `healthy: true`, or immediately if merged YAML is unchanged |
| `APPLYING` | `2` | Applying a changed remote config | Written as `status: 2` right after `composeMergedConfig` sees a diff, before reloading or restarting the Collector |
| `FAILED` | `3` | Validation, reload, crash, timeout, or interrupted apply | Written as `status: 3` on compose/validate error, Collector crash during apply, apply timeout with unhealthy agent, or startup recovery on `v0.166.0+` |

Two implementation details in the Supervisor govern this lifecycle:

1. **`APPLYING` lasts for the entire `config_apply_timeout` window.** In [`processRemoteConfigMessage`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2670-L2709), when the merged YAML changes, [`saveAndReportConfigStatus`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2500-L2524) immediately writes `status: 2` (`APPLYING`) to `<storage::directory>/persistent_state.yaml` and sends it to the server. Then [`runAgentProcess`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2039-L2192) arms `configApplyTimeoutTimer` for `agent::config_apply_timeout` (default `5s`) and reloads or restarts the Collector. Even if the Collector reports `healthy: true` in 200 ms, the Supervisor waits the full `config_apply_timeout` before checking `lastHealthFromClient` and reporting `APPLIED`.
2. **Only status and hash are persisted, not the timer.** [`persistence.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go#L18-L38) stores `instance_id` and `last_remote_config_status` (`status`, hex-encoded `last_remote_config_hash`, and `error_message`), with no apply deadline on disk.

```mermaid
stateDiagram-v2
    [*] --> UNSET
    UNSET --> APPLYING: Merged YAML changed
    UNSET --> APPLIED: Merged YAML unchanged
    UNSET --> FAILED: Compose or validate fails

    APPLYING --> APPLIED: Apply timer fires + healthy
    APPLYING --> FAILED: Crash or unhealthy at timeout
    APPLYING --> StuckApplying: Restart on v0.165.0 or earlier
    APPLYING --> InterruptedFailed: Restart on v0.166.0+

    state "APPLYING (stuck forever)" as StuckApplying
    state "FAILED (interrupted by restart)" as InterruptedFailed

    APPLIED --> APPLYING: New remote config changes YAML
    FAILED --> APPLYING: New remote config changes YAML
    InterruptedFailed --> APPLYING: Retry changes YAML or after rollback
    InterruptedFailed --> APPLIED: Retry matches active YAML without rollback
```

## Why a Restart Deadlocks on Supervisor `<= v0.165.0`

When a Supervisor running `v0.165.0` or earlier stops during the `APPLYING` window and restarts with the same `storage::directory`, two behaviors lock into a permanent stalemate:

1. **The Supervisor starts with a stopped apply timer.** `startOpAMPClient()` passes `s.persistentState.GetLastRemoteConfigStatus()` directly into `opamp-go` `StartSettings` ([`v0.165.0 supervisor.go:715`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/cmd/opampsupervisor/supervisor/supervisor.go#L715)), sending `APPLYING` for hash `H1` on reconnect. `runAgentProcess()` then starts the Collector from `effective.yaml` and creates a stopped `configApplyTimeoutTimer` ([`v0.165.0 supervisor.go:2019-2020`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/cmd/opampsupervisor/supervisor/supervisor.go#L2019-L2020)). Because nothing signals `s.hasNewConfig`, the timer is never armed.
2. **A spec-compliant OpAMP server does not resend `H1`.** Per the [OpAMP specification](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#remoteconfigstatuslast_remote_config_hash), the server compares `RemoteConfigStatus.last_remote_config_hash` (`H1`) against its desired hash (`H1`) and includes `remote_config` in `ServerToAgent` only when the hashes differ. Because they match, the server waits indefinitely.

```mermaid
sequenceDiagram
    participant Srv as OpAMP Server
    participant Sup as Supervisor v0.165.0 or earlier
    participant Disk as persistent_state.yaml
    participant Col as Collector

    Srv->>Sup: ServerToAgent remote_config hash=H1
    Sup->>Disk: Write status 2 APPLYING hash=H1
    Sup->>Srv: RemoteConfigStatus APPLYING H1
    Sup->>Col: Reload or restart Collector and arm apply timer
    Note over Sup: SIGKILL, OOM kill, or graceful SIGTERM before timer fires
    Sup--xSrv: Connection closed with status 2 left on disk

    Note over Sup: Supervisor restarts with same storage directory
    Sup->>Disk: Load status 2 APPLYING hash=H1
    Sup->>Srv: Connect with RemoteConfigStatus APPLYING H1
    Note over Srv: Reported hash H1 matches desired hash H1
    Sup->>Col: Start Collector from cached config with stopped timer
    Col->>Sup: Healthy true and EffectiveConfig
    Sup->>Srv: Health healthy=true and EffectiveConfig
    Note over Srv,Sup: Deadlock - Collector is healthy, status stays APPLYING forever
```

One easy-to-miss finding from local testing: **this is not limited to `SIGKILL` or OOM kills.** [`Shutdown()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2364-L2432) stops the Collector, reports `Healthy: false` (`"Supervisor is shutdown"`), and disconnects without changing `RemoteConfigStatus`. On `v0.165.0`, sending a normal `SIGTERM` 1.5 seconds into a `12s` apply window left `status: 2` on disk and left the server stuck on `APPLYING` after restart. A routine Kubernetes rolling update or `systemctl restart` during a config push hits the exact same bug.

## Step-by-Step Investigation

Before changing state, confirm whether the agent is genuinely stuck or still inside its apply window, and check whether disk state and control-plane state agree.

```mermaid
flowchart TD
    A["Control plane shows APPLYING"] --> B{"Elapsed time past config_apply_timeout?"}
    B -->|No| C["Wait for full config_apply_timeout"]
    B -->|Yes| D["Read storage_dir/persistent_state.yaml"]
    D --> E{"status field on disk?"}
    E -->|"1 (APPLIED) or 3 (FAILED)"| F["Supervisor finished; check OpAMP connection logs or server state"]
    E -->|"2 (APPLYING)"| G["Check Collector health and Supervisor version"]
    G --> H{"Supervisor older than v0.166.0?"}
    H -->|Yes| I["Issue #52300: upgrade to v0.166.0+ or run live recovery"]
    H -->|No| J["Check persistent_state.yaml permissions and HUP/bootstrap logs"]
```

### Step 1: Confirm `config_apply_timeout` has elapsed

Check `agent::config_apply_timeout` (default `5s`). A Collector reporting healthy in 1 second does not end `APPLYING` early; if the timeout is `60s`, the agent stays in `APPLYING` for the full 60 seconds.

If `agent::use_hup_config_reload: true` is set, also check `agent::bootstrap_timeout` (default `3s`). Inside `runAgentProcess`, [`hupReloadAgent()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2254-L2285) calls `waitForAgentReady()`, which blocks the loop for up to `bootstrap_timeout` waiting for the first health report before sending `SIGHUP`. If `bootstrap_timeout` exceeds `config_apply_timeout`, status reporting waits until `waitForAgentReady()` returns.

### Step 2: Inspect `persistent_state.yaml`

Read `persistent_state.yaml` in `storage::directory` (default `/var/lib/otelcol/supervisor` on Linux and macOS, `%ProgramData%\Otelcol\Supervisor` on Windows):

```bash
STATE_DIR=/var/lib/otelcol/supervisor
ls -la "$STATE_DIR"
cat "$STATE_DIR/persistent_state.yaml"
```

On a stuck `v0.165.0` agent, `status` is `2` (`APPLYING`) with the hex-encoded hash and an empty `error_message`:

```yaml
instance_id: 01a23bd7-d20f-74d2-8a4b-ffc5cb26f029
last_remote_config_status:
    status: 2
    last_remote_config_hash: "1111111111111111111111111111111111111111111111111111111111111111"
    error_message: ""
```

Compare disk against your OpAMP server:

- **Disk shows `1` (`APPLIED`) or `3` (`FAILED`), server shows `APPLYING`:** The Supervisor finished. Check Supervisor logs for `Failed to connect to the OpAMP server` or `Server returned an error response`, and inspect server-side ingestion.
- **Disk shows `2` (`APPLYING`), server shows `APPLYING`:** The Supervisor itself never transitioned out of `APPLYING`. Continue to Step 3.

### Step 3: Check Collector health, `effective.yaml`, and Supervisor logs

Verify whether the Collector is healthy and which config it is actually running:

```bash
# Check Collector health_check endpoint (if enabled, default port 13133)
curl -s http://127.0.0.1:13133/

# Check what the Supervisor rendered for the Collector
head -n 40 "$STATE_DIR/effective.yaml"

# Inspect Collector logs (when agent::passthrough_logs is false)
tail -n 30 "$STATE_DIR/agent.log"
```

In our `v0.165.0` reproduction (`config_apply_timeout: 12s`, `SIGKILL` mid-apply, then waiting 15 seconds after restart), the Collector's `health_check` endpoint returned `200 OK` while both the server and `persistent_state.yaml` remained stuck on `APPLYING`:

```text
Collector health_check HTTP 200: {"status":"Server available","upSince":"2026-12-03T12:19:56.140659Z","uptime":"15.583065s"}
Server state after 15s wait: connected=true, healthy=true, status=RemoteConfigStatuses_APPLYING (2)
```

In Supervisor logs, check two things:

- **Restart during apply:** Look for `Supervisor starting` with the same `id` right after the `APPLYING` report. On any release `< v0.166.0`, that confirms issue #52300.
- **Persistence errors (any version):** Look for `Could not save last remote config status`. On `v0.166.0`, if `persistent_state.yaml` is unwritable, the in-memory status flips to `FAILED` while disk remains `status: 2`.

### Step 4: Check the Supervisor release version

Check your deployed release tag or container image (for example `ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-opampsupervisor:0.166.0`). Releases before `cmd/opampsupervisor/v0.166.0` do not clear an interrupted `APPLYING` state on startup.

## The Permanent Fix: Upgrade to Supervisor `v0.166.0`+

In `v0.166.0` ([PR #52538](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52538)), [`Supervisor.Start()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L392-L401) resolves an interrupted `APPLYING` state immediately after loading `persistent_state.yaml`, before bootstrapping the Collector, starting the OpAMP client, or composing initial config:

```go
lastRemoteConfigStatus := s.persistentState.GetLastRemoteConfigStatus()
if s.config.Capabilities.AcceptsRemoteConfig && lastRemoteConfigStatus.GetStatus() == protobufs.RemoteConfigStatuses_RemoteConfigStatuses_APPLYING {
	lastRemoteConfigStatus.Status = protobufs.RemoteConfigStatuses_RemoteConfigStatuses_FAILED
	lastRemoteConfigStatus.ErrorMessage = configApplyInterruptedMessage
	if saveErr := s.persistentState.SetLastRemoteConfigStatus(lastRemoteConfigStatus); saveErr != nil {
		s.telemetrySettings.Logger.Error("Could not save last remote config status", zap.Error(saveErr))
	}
}
```

Here `configApplyInterruptedMessage` is `"Remote configuration application was interrupted by a Supervisor restart"` ([`supervisor.go:91`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L91)).

Starting `v0.166.0` directly against a `storage::directory` left stuck by `v0.165.0` recovers it automatically while preserving `instance_id` and `last_remote_config_hash`. Here is the before-and-after output from our local upgrade test:

```text
BEFORE UPGRADE persistent_state.yaml:
instance_id: 01a23bda-c0f3-7a06-8da0-c23a9a905597
last_remote_config_status:
    status: 2
    last_remote_config_hash: "1111111111111111111111111111111111111111111111111111111111111111"
    error_message: ""

AFTER UPGRADE (v0.166.0) persistent_state.yaml:
instance_id: 01a23bda-c0f3-7a06-8da0-c23a9a905597
last_remote_config_status:
    status: 3
    last_remote_config_hash: "1111111111111111111111111111111111111111111111111111111111111111"
    error_message: Remote configuration application was interrupted by a Supervisor restart
```

### Enable `automatic_config_rollback: true` alongside the upgrade

What config the Collector runs after that restart depends on `agent::automatic_config_rollback` (`false` by default in [`config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L224)):

| After restart during `APPLYING` for `H1` | `v0.165.0` | `v0.166.0` (`rollback: false`) | `v0.166.0` (`rollback: true` with `H0`) |
|---|---|---|---|
| `persistent_state.yaml` | `status: 2` (`APPLYING`), `H1` | `status: 3` (`FAILED`), `H1` | `status: 3` (`FAILED`), `H1` |
| Status sent on reconnect | `APPLYING` for `H1` (stuck) | `FAILED` for `H1` | `FAILED` for `H1` |
| Active Collector config | `last_recv_remote_config.dat` (`H1`) | `last_recv_remote_config.dat` (`H1`) | `last_working_remote_config.dat` (`H0`) |
| Server pushes retry `H2` (same YAML as `H1`) | Reports `APPLIED` immediately | Reports `APPLIED` immediately | Full `APPLYING` -> reload -> `APPLIED` cycle |

With `automatic_config_rollback: false`, `v0.166.0` reports `FAILED` for `H1` while still booting the Collector with `last_recv_remote_config.dat` (`H1`). With `automatic_config_rollback: true`, [`remoteConfigForStartup`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1638-L1658) detects that `H1` failed and boots from `last_working_remote_config.dat` (`H0`) instead. We verified both modes locally: with rollback enabled, killing `v0.166.0` mid-apply on `H1` brought the Collector back on `H0`, reported `FAILED` for `H1`, and cleanly applied retry hash `H2` through the full `APPLYING` -> `APPLIED` cycle.

```yaml
# /etc/otelcol/supervisor.yaml
server:
  endpoint: wss://opamp-server.example.com:4320/v1/opamp

capabilities:
  accepts_remote_config: true
  reports_effective_config: true
  reports_health: true
  reports_own_metrics: true

agent:
  executable: /usr/local/bin/otelcol-contrib
  config_apply_timeout: 10s
  automatic_config_rollback: true
  validate_config: true
  use_hup_config_reload: true

storage:
  directory: /var/lib/otelcol/supervisor

telemetry:
  logs:
    level: info
```

Because `last_remote_config_hash` remains `H1` in the `FAILED` report, a spec-compliant server comparing only hashes will not auto-retry `H1` (preventing crash loops). Retry by publishing a new revision hash (`H2`) or explicitly re-pushing to `FAILED` agents.

## Live Recovery Workarounds on `<= v0.165.0`

If you cannot upgrade to `v0.166.0` immediately, you can clear stuck agents without breaking identity.

### Option 1: Push a new revision hash (or force-resend) from the server

When the Supervisor receives an `AgentRemoteConfig`, `processRemoteConfigMessage` compares the merged result against in-memory `cfgState`:

- **If the merged YAML matches the running config** (`configChanged == false`), the Supervisor skips restarting the Collector and immediately calls `saveAndReportConfigStatus(APPLIED, "")` ([`supervisor.go:2702-2705`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2702-L2705)). In our `v0.165.0` test, force-resending `H1` flipped `persistent_state.yaml` to `status: 1` and reported `APPLIED` in 273 ms with no Collector restart.
- **If the merged YAML differs** (note that `confmap` strips YAML comments, so only an actual key or value change sets `configChanged == true`), the Supervisor re-arms `configApplyTimeoutTimer`, reloads the Collector, and reports `APPLIED` or `FAILED` normally.

**Warning:** Only use an identical-YAML re-push after confirming the Collector is healthy and running the intended `effective.yaml`. When `configChanged == false`, `processRemoteConfigMessage` reports `APPLIED` without re-checking Collector health or confirming the Collector actually applied that config (see [issue #52299](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52299) for the related case where retrying identical YAML after a failed write reports `APPLIED` while the Collector still runs the previous config).

### Option 2: Never delete `persistent_state.yaml`

Do not run `rm /var/lib/otelcol/supervisor/persistent_state.yaml` to clear `status: 2`. Deleting that file wipes `instance_id`, generating a new UUIDv7 and leaving a disconnected ghost agent in your fleet (see [How to Preserve OpAMP Collector Identity and Cached Config Across Pod Restarts](https://oneuptime.com/blog/post/2026-12-03-opamp-persist-identity-cached-config/view)).

If your server cannot force-push or mint a new hash, stop the Supervisor, change **only** `status` to `3` and set `error_message` while keeping `instance_id` and `last_remote_config_hash` intact, and start the Supervisor again:

```yaml
instance_id: 01a23bd7-d20f-74d2-8a4b-ffc5cb26f029
last_remote_config_status:
    status: 3
    last_remote_config_hash: "1111111111111111111111111111111111111111111111111111111111111111"
    error_message: "Manually failed after interrupted Supervisor restart"
```

## How to Verify the Fix

Verify `v0.166.0` in staging in four quick steps:

1. Enable `automatic_config_rollback: true`, push baseline config `H0`, and wait past `config_apply_timeout` until the server shows `APPLIED` and `last_working_remote_config.dat` exists in `storage::directory`.
2. Push config `H1` and confirm `status: 2` (`APPLYING`) appears in `persistent_state.yaml` and on the OpAMP server.
3. Before `config_apply_timeout` elapses, restart the Supervisor (`kill -TERM`, or `kill -9` on both Supervisor and Collector).
4. Confirm after reconnect that `persistent_state.yaml` and the server report `status: 3` (`FAILED`) for `H1` with `"Remote configuration application was interrupted by a Supervisor restart"`, `instance_id` is unchanged, the Collector rolled back to `H0`, and pushing retry hash `H2` completes `APPLYING` -> `APPLIED`.

## Monitoring Stalled Rollouts

The Supervisor exports metrics for Collector health and startup fallback status, not for `RemoteConfigStatus` transitions. An agent stuck in `APPLYING` can look healthy in host and Collector metrics while silently stalling fleet rollouts.

To catch stalled rollouts early, emit a metric or structured log from your OpAMP server whenever a connected agent remains in `RemoteConfigStatuses_APPLYING` for longer than `2 * config_apply_timeout`, and send those OTLP signals to [OneUptime's OTLP endpoint](https://oneuptime.com/docs/telemetry/open-telemetry) (`https://oneuptime.com/otlp` with your `x-oneuptime-token` header) to alert on rollout stalls.

## Quick Checklist

| Check | Where to look | What confirms it |
|---|---|---|
| Timeout elapsed | `agent::config_apply_timeout` | Wait past the full duration (default `5s`); healthy Collector does not end `APPLYING` early |
| Disk state | `cat $STATE_DIR/persistent_state.yaml` | `status: 2` (`APPLYING`) vs `1` (`APPLIED`) or `3` (`FAILED`) |
| Collector health | `curl -s http://127.0.0.1:13133/` and `$STATE_DIR/agent.log` | Confirms whether Collector is healthy and which config is active |
| Supervisor version | Release tag / container image | Upgrade `< v0.166.0` to `v0.166.0`+ for the issue #52300 fix |
| Rollback safety | `agent::automatic_config_rollback: true` | Restores `last_working_remote_config.dat` on interrupted apply |
| Agent identity | `instance_id` in `persistent_state.yaml` | Never delete `persistent_state.yaml` just to clear `status: 2` |

## Related Reading

- [How to Preserve OpAMP Collector Identity and Cached Config Across Pod Restarts](https://oneuptime.com/blog/post/2026-12-03-opamp-persist-identity-cached-config/view)
- [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view)
- [How to Start an OpAMP-Managed Collector When the Server Is Down on First Boot](https://oneuptime.com/blog/post/2026-12-03-opamp-collector-first-boot-outage-fallback/view)
- [How to Configure the OpAMP Supervisor to Manage Collector Lifecycle](https://oneuptime.com/blog/post/2026-02-06-opamp-supervisor-collector-lifecycle-auto-restart/view)
- [opentelemetry-collector-contrib issue #52300](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52300) and [PR #52538](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52538)
- [OpAMP Specification: RemoteConfigStatus](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#remoteconfigstatus-message)
- [OpAMP Supervisor v0.166.0 README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md)
