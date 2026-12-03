# How to Diagnose OpAMP Supervisor Panics from Empty Persistent State Files

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, OpenTelemetry Collector, Troubleshooting, Persistence

Description: Diagnose and safely recover from OpAMP Supervisor startup panics caused by empty or corrupted persistent_state.yaml files without losing Collector identity or creating ghost agents.

A node runs out of disk space, suffers an OOM kill, or loses power while running the OpenTelemetry [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md). You free disk space, bring the host or pod back up, and expect the Supervisor to reconnect cleanly.

Instead, on **v0.165.0 and earlier**, the Supervisor exits immediately with code `2` and a Go nil-pointer panic inside `loadPersistentState`, trapping the unit or pod in a restart loop:

```text
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x1 addr=0x20 pc=0xbaf690]

goroutine 1 [running]:
github.com/open-telemetry/opentelemetry-collector-contrib/cmd/opampsupervisor/supervisor.loadPersistentState({0xdc0cf285100, 0x1c}, 0xdc0cf294d00)
	github.com/open-telemetry/opentelemetry-collector-contrib/cmd/opampsupervisor/supervisor/persistence.go:106 +0x70
github.com/open-telemetry/opentelemetry-collector-contrib/cmd/opampsupervisor/supervisor.loadOrCreatePersistentState({0xdc0cf285100, 0x1c}, {0x0, 0x0}, 0xdc0cf294d00)
	github.com/open-telemetry/opentelemetry-collector-contrib/cmd/opampsupervisor/supervisor/persistence.go:83 +0x34
github.com/open-telemetry/opentelemetry-collector-contrib/cmd/opampsupervisor/supervisor.(*Supervisor).Start(0xdc0cf25d208, {0x1be8f40?, 0xdc0cf2b05a0?})
	github.com/open-telemetry/opentelemetry-collector-contrib/cmd/opampsupervisor/supervisor/supervisor.go:386 +0x2e8
main.runInteractive()
	github.com/open-telemetry/opentelemetry-collector-contrib/cmd/opampsupervisor/main.go:51 +0x46c
```

This panic was tracked in [issue #52720](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52720) and fixed in [PR #52733](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52733), which shipped in **v0.166.0** (released November 24, 2026).

Upgrading to v0.166.0 stops the crash, but it does **not** eliminate the operational fallout:

1. `writeState()` still uses non-atomic `os.WriteFile`, so a full disk or crash mid-write can still truncate `persistent_state.yaml` to `0` bytes.
2. When v0.166.0 encounters an empty, `null`, or `{}` state file, it silently regenerates a brand-new UUIDv7 (unless `agent::instance_id` is pinned), leaving the old Collector behind as a disconnected ghost agent in your OpAMP server.
3. A partially written UUID or malformed YAML still fails startup on both v0.165.0 and v0.166.0.

All stack traces, file states, disk-full reproductions, and OpAMP server outputs below were reproduced locally using the official **v0.165.0** and **v0.166.0** `opampsupervisor` release binaries and container images, `otelcol-contrib` **v0.166.0**, a 64 KiB Linux `tmpfs` in Docker for `ENOSPC`, and a local test server built on [opamp-go](https://github.com/open-telemetry/opamp-go) v0.25.0. Because the OpAMP Supervisor is **alpha**, check release notes when upgrading.

## Why `persistent_state.yaml` Ends Up Empty or Corrupted

The Supervisor stores two fields in `<storage::directory>/persistent_state.yaml` (binary default `/var/lib/otelcol/supervisor/persistent_state.yaml`; `/var/lib/opampsupervisor/persistent_state.yaml` in the official `.deb`/`.rpm` package config): `instance_id` and `last_remote_config_status`. Every update goes through `writeState()` in [`persistence.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go#L70-L77):

```go
func (p *persistentState) writeState() error {
	by, err := yaml.Marshal(p)
	if err != nil {
		return err
	}

	return os.WriteFile(p.configPath, by, 0o600)
}
```

That implementation is identical in v0.165.0, v0.166.0, and `main`. Under the hood, `os.WriteFile` opens the target path with `O_WRONLY|O_CREATE|O_TRUNC`, writes the buffer, and closes the descriptor without writing to a temporary file, calling `fsync`, or performing an atomic `rename`.

That creates a narrow but real truncation window during:

- **Full storage volume (`ENOSPC`).** `open(..., O_TRUNC)` either creates a `0`-byte inode on first boot or truncates an existing valid `persistent_state.yaml` to `0` bytes, and then `write()` fails with `no space left on device`. On small Kubernetes PVCs, leaving `agent::passthrough_logs: false` (the default) lets `agent.log` grow without rotation until the volume fills up.
- **Sudden power loss or kernel panic.** Any crash between `O_TRUNC` and the filesystem flushing dirty pages leaves a `0`-byte file or partial YAML line on disk. The Supervisor calls `writeState()` on first boot, on every remote config status transition (`APPLYING`, `APPLIED`, `FAILED`) in `SetLastRemoteConfigStatus`, and on server identity reassignment in `SetInstanceID`.
- **OOM kill mid-write.** If the cgroup OOM killer terminates the Supervisor right after `open(..., O_TRUNC)` and before `write()` completes, the file is left empty or truncated.
- **Manual or automation edits.** Pre-creating an empty `persistent_state.yaml` with `touch`, templating a comment-only file, or resetting it to `null` or `{}` triggers the exact same code path.

```mermaid
sequenceDiagram
    participant S as OpAMP Supervisor
    participant FS as Storage Filesystem
    participant O as OpAMP Server
    S->>FS: open persistent_state.yaml with O_WRONLY and O_TRUNC
    Note over FS: Existing UUID is truncated to 0 bytes
    S->>FS: write YAML bytes
    FS-->>S: ENOSPC (no space left on device) or power loss
    Note over FS: 0-byte persistent_state.yaml remains on disk
    Note over S: Operator frees disk space and restarts Supervisor
    S->>FS: read persistent_state.yaml (0 bytes)
    alt Supervisor v0.165.0 or earlier
        S-->>S: SIGSEGV nil-pointer panic in loadPersistentState
    else Supervisor v0.166.0 or later
        S->>FS: Generate new UUIDv7 and overwrite file
        S->>O: Connect with new UUID (old UUID becomes ghost agent)
    end
```

You can reproduce the `ENOSPC` failure directly against the official v0.165.0 container image using a tiny `tmpfs` mount:

```text
--- Run 1: disk full ---
2026/12/03 12:40:29 failed to start supervisor: write /state/persistent_state.yaml: no space left on device
--- ls -la /state after disk full ---
-rw-r--r--    1 opampsupervisor opampsupervisor     65536 Dec  3 12:40 filler
-rw-------    1 opampsupervisor opampsupervisor         0 Dec  3 12:40 persistent_state.yaml
--- Free space and Run 2 ---
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x1 addr=0x20 pc=0xbaf690]
```

Freeing disk space alone did not heal the v0.165.0 Supervisor because the `0`-byte file remained on disk.

## What Fails Inside `loadPersistentState` (v0.165.0 vs v0.166.0)

In **v0.165.0**, [`loadPersistentState`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/cmd/opampsupervisor/supervisor/persistence.go#L94-L110) declared a nil struct pointer and unmarshaled YAML directly into `&state`:

```go
func loadPersistentState(file string, logger *zap.Logger) (*persistentState, error) {
	var state *persistentState

	by, err := os.ReadFile(file)
	if err != nil {
		return nil, err
	}

	if err := yaml.Unmarshal(by, &state); err != nil {
		return nil, err
	}

	state.configPath = file // Line 106: panics when state == nil
	state.logger = logger

	return state, nil
}
```

In Go's `yaml.v3`, unmarshaling an empty byte slice, whitespace, comments, `null`, or `~` into `&state` returns `err == nil` and leaves `state == nil`. Line 106 then dereferences `state.configPath`, crashing with `SIGSEGV`. Notice also that `agent::instance_id` in `supervisor.yaml` does **not** prevent this panic on v0.165.0, because `loadPersistentState` crashes before `createNewPersistentState` is ever called.

### The `{}` Trap on v0.165.0: All-Zero UUID and Bootstrap Timeout

An empty YAML mapping (`{}`) behaves even more subtly on v0.165.0. `yaml.Unmarshal` allocates `&persistentState{}` with `InstanceID` set to `uuid.Nil` (`00000000-0000-0000-0000-000000000000`). The Supervisor does **not** panic. Instead, it writes `effective.yaml` with `instance_uid: 00000000-0000-0000-0000-000000000000` and launches the Collector to gather bootstrap info.

The Collector's `opamp` extension rejects the all-zero UUID and exits immediately, which shows up in `agent.log`:

```text
2026-12-03T12:40:05.833Z	error	extensions/extensions.go:61	Failed to start extension	{"resource": {"service.instance.id": "00000000-0000-0000-0000-000000000000", "service.name": "otelcol-contrib", "service.version": "0.166.0"}, "otelcol.component.id": "opamp", "otelcol.component.kind": "extension", "error": "cannot set instance uid to empty value"}
Error: failed to start extensions: cannot set instance uid to empty value
```

Meanwhile, the Supervisor only reports a generic bootstrap timeout:

```text
2026/12/03 12:40:08 failed to start supervisor: could not get bootstrap info from the Collector: collector's OpAMP client never connected to the Supervisor
```

If you hit that error without obvious port or binary issues, check `persistent_state.yaml` and `agent.log` (see also [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view)).

### What PR #52733 Changed in v0.166.0

[PR #52733](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52733) updated [`persistence.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go#L82-L116) with two guards:

```go
// In loadPersistentState:
if state == nil {
	state = &persistentState{}
}

// In loadOrCreatePersistentState:
switch {
case errors.Is(err, os.ErrNotExist):
	return createNewPersistentState(file, instanceID, logger)
case err != nil:
	return nil, err
case state.InstanceID == uuid.Nil:
	return createNewPersistentState(file, instanceID, logger)
default:
	return state, nil
}
```

Here is the full matrix of state-file failure modes verified locally across both releases:

| `persistent_state.yaml` contents | v0.165.0 behavior | v0.166.0 behavior |
|---|---|---|
| `0` bytes (empty file) | `SIGSEGV` panic at `persistence.go:106` (exit `2`) | Overwrites file with new UUIDv7 (or `agent::instance_id`) and starts |
| Whitespace or `# comment` only | `SIGSEGV` panic at `persistence.go:106` (exit `2`) | Overwrites file with new UUIDv7 (or `agent::instance_id`) and starts |
| `null` or `~` | `SIGSEGV` panic at `persistence.go:106` (exit `2`) | Overwrites file with new UUIDv7 (or `agent::instance_id`) and starts |
| `{}` (empty mapping) | Loads `00000000-0000-0000-0000-000000000000`; Collector rejects empty UID and bootstrap times out | Overwrites file with new UUIDv7 (or `agent::instance_id`) and starts |
| `0` bytes with `agent::instance_id` set | Still `SIGSEGV` panics at `persistence.go:106` | Re-seeds `persistent_state.yaml` with configured `agent::instance_id` |
| Truncated UUID (`instance_id: 01a23bb2-9691-`) | Clean error exit (`1`): `invalid UUID length: 14` | Clean error exit (`1`): `invalid UUID length: 14` |
| Broken YAML (`instance_id: [broken`) | Clean error exit (`1`): `yaml: line 1: did not find expected ',' or ']'` | Clean error exit (`1`): `yaml: line 1: did not find expected ',' or ']'` |

```mermaid
flowchart TD
    A["Supervisor Start reads persistent_state.yaml"] --> B{"File missing (ENOENT)?"}
    B -->|Yes| C["createNewPersistentState: use agent::instance_id or new UUIDv7"]
    B -->|No| D{"yaml.Unmarshal succeeds?"}
    D -->|No| E["Exit 1: failed to start supervisor (v0.165.0 and v0.166.0)"]
    D -->|Yes| F{"Result is nil (empty, whitespace, null)?"}
    F -->|Yes| G{"Supervisor version?"}
    G -->|"v0.165.0 or earlier"| H["SIGSEGV panic at persistence.go:106 (exit 2)"]
    G -->|"v0.166.0 or later"| C
    F -->|No| I{"instance_id is all-zero UUID?"}
    I -->|Yes| J{"Supervisor version?"}
    J -->|"v0.165.0 or earlier"| K["Injects all-zero UUID; Collector rejects it and bootstrap times out"]
    J -->|"v0.166.0 or later"| C
    I -->|No| L["Keep persisted instance_id and last_remote_config_status"]
```

Notice the last two rows of the table: even on **v0.166.0**, a mid-line crash truncation (`instance_id: 01a23bb2-9691-` or invalid YAML) returns a non-nil `err` from `yaml.Unmarshal`, so the Supervisor exits with status `1` instead of regenerating state.

## Triage First: Inspect Storage Before Deleting or Restarting

Your first instinct when seeing a `0`-byte `persistent_state.yaml` is often `rm /var/lib/otelcol/supervisor/persistent_state.yaml` and restart. **Do not delete it yet.**

Wait until you capture the agent's existing UUID. Deleting `persistent_state.yaml` on v0.165.0, or blindly letting v0.166.0 restart over a `0`-byte file without `agent::instance_id` pinned, generates a new UUIDv7 and creates a ghost agent in your OpAMP server.

In my local test, a healthy agent (`01a23bec-b7b7-7c19-8987-2d563a11a3b2`) had its `persistent_state.yaml` truncated to `0` bytes. Restarting **v0.166.0** directly without recovering the UUID first avoided the panic, but immediately created a second agent record in the OpAMP server while leaving the original UUID stuck offline:

```json
{
  "01a23bec-b7b7-7c19-8987-2d563a11a3b2": {
    "instance_id": "01a23bec-b7b7-7c19-8987-2d563a11a3b2",
    "service_instance_id": "01a23bec-b7b7-7c19-8987-2d563a11a3b2",
    "connected": false,
    "healthy": false,
    "remote_config_status": "RemoteConfigStatuses_APPLIED",
    "remote_config_hash": "0ae4f0dc52690d045399bc746ca5d806b82d4ea5bda29d052b020af7220ff930",
    "connections_seen": 2
  },
  "01a23bec-ef4a-75f7-ad04-96eda7034b5e": {
    "instance_id": "01a23bec-ef4a-75f7-ad04-96eda7034b5e",
    "service_instance_id": "01a23bec-ef4a-75f7-ad04-96eda7034b5e",
    "connected": true,
    "healthy": true,
    "remote_config_status": "RemoteConfigStatuses_APPLIED",
    "remote_config_hash": "0ae4f0dc52690d045399bc746ca5d806b82d4ea5bda29d052b020af7220ff930",
    "connections_seen": 1
  }
}
```

Because the Supervisor also injects `instance_id` as `service.instance.id` into Collector self-telemetry, a silent UUID change splits metric time series and per-Collector alerts in your observability backend.

### Inspect the Storage Directory and Disk Space

On a Linux host, stop the Supervisor service so it does not overwrite `effective.yaml` during crash loops, then inspect the storage directory and free space:

```bash
sudo systemctl stop opampsupervisor
df -h /var/lib/otelcol/supervisor
df -ih /var/lib/otelcol/supervisor
ls -la /var/lib/otelcol/supervisor
```

Typical post-`ENOSPC` output looks like this:

```text
-rw-r--r--  1 otel  otel   4863 Dec  3 12:41 agent.log
-rw-------  1 otel  otel   1388 Dec  3 12:41 effective.yaml
-rw-------  1 otel  otel    243 Dec  3 12:41 last_recv_remote_config.dat
-rw-------  1 otel  otel    243 Dec  3 12:41 last_working_remote_config.dat
-rw-------  1 otel  otel      0 Dec  3 12:41 persistent_state.yaml
```

In Kubernetes, if the pod is in `CrashLoopBackOff` and uses a `StatefulSet` PVC, either scale the `StatefulSet` replica or attach a short-lived maintenance pod mounting the same PVC so the Supervisor container is not racing with your edits.

Check **every** file in `storage::directory`, not just `persistent_state.yaml`:

- **`persistent_state.yaml` is `0` bytes, whitespace, `null`, `{}`, or invalid YAML:** Recover the original UUID before starting (next section).
- **`last_recv_remote_config.dat` or `last_working_remote_config.dat` is `0` bytes:** Because `os.WriteFile` is also used for `.dat` cache files, the same `ENOSPC` event can leave a `0`-byte `.dat` file. Unlike `persistent_state.yaml`, removing a `0`-byte `.dat` file is safe: if left at `0` bytes, `hasPersistedRemoteConfig()` still treats the file as present (blocking `startup_fallback_configs`), and `proto.Unmarshal` decodes it as an empty remote config. Removing a `0`-byte `.dat` file lets the Supervisor fall back cleanly to `startup_fallback_configs` during an outage (see [How to Start an OpAMP-Managed Collector When the Server Is Down on First Boot](https://oneuptime.com/blog/post/2026-12-03-opamp-collector-first-boot-outage-fallback/view)) or fetch a fresh config on reconnect.
- **`agent.log` consumed the volume:** Free space by truncating or removing `agent.log`, then enable `agent::passthrough_logs: true` so it does not happen again.

## Safe Recovery Without Losing Identity or Creating Ghost Agents

Follow this four-step flow to bring the Supervisor back with its exact original UUID on both v0.165.0 and v0.166.0:

```mermaid
flowchart LR
    A["1. Stop Supervisor and free disk space"] --> B["2. Extract original UUID (effective.yaml, logs, or server)"]
    B --> C["3. Write persistent_state.yaml atomically (mode 0600)"]
    C --> D["4. Start Supervisor and verify single agent + OTLP"]
```

### Step 1: Recover the Original `instance_id` Before Restarting

Because `writeState()` truncated `persistent_state.yaml` and not `effective.yaml`, the fastest place to recover the original UUID is usually sitting right next to the empty file in `storage::directory`.

| Source | Where to look | Caveat |
|---|---|---|
| `effective.yaml` (fastest) | `extensions.opamp.instance_uid` and `service.instance.id` in `<storage::directory>/effective.yaml` | Read **before** starting the Supervisor; startup overwrites `effective.yaml` |
| Previous Supervisor logs | `Supervisor starting {"id": "..."}` via `journalctl` or `kubectl logs --previous` | Requires log retention from before the crash loop |
| OpAMP server registry | Agents list filtered by `host.name`, `k8s.pod.name`, or `k8s.node.name` | Shows the exact UUID the control plane expects back |
| Collector self-telemetry | `service.instance.id` resource attribute in your metrics or logs backend | Useful when both local files and local logs were wiped |

Extract the UUID from `effective.yaml`:

```bash
grep -n -C 1 -E "instance_uid|service\.instance\.id" /var/lib/otelcol/supervisor/effective.yaml
```

```text
5:        instance_uid: 01a23bec-b7b7-7c19-8987-2d563a11a3b2
--
21:                - name: service.instance.id
22-                  value: 01a23bec-b7b7-7c19-8987-2d563a11a3b2
```

If `effective.yaml` was already overwritten with `00000000-0000-0000-0000-000000000000` (the `{}` case on v0.165.0) or missing, pull the last `"Supervisor starting"` line from `journalctl -u opampsupervisor | grep "Supervisor starting" | tail -n 5`, from your OpAMP server's disconnected agent list, or from your observability backend (for example, querying the previous `service.instance.id` for that `host.name` or `k8s.pod.name` in [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry)).

### Step 2: Rewrite `persistent_state.yaml` Atomically with `0600` Permissions

Once you have the original UUID, validate its format and write `persistent_state.yaml` via a temporary file in the **same directory** followed by `mv` (an atomic rename on the same filesystem). Preserve `0600` mode and the Supervisor's file owner (`10001:10001` in the official container image):

```bash
STATE_DIR="/var/lib/otelcol/supervisor"
RECOVERED_ID=$(awk '/^[[:space:]]*instance_uid:[[:space:]]*/ {gsub(/["'\'']/, "", $2); print $2; exit}' "$STATE_DIR/effective.yaml")

# Abort if the extracted value is missing, all-zero, or not a valid UUID
if [ -z "$RECOVERED_ID" ] || \
   [ "$RECOVERED_ID" = "00000000-0000-0000-0000-000000000000" ] || \
   ! printf '%s\n' "$RECOVERED_ID" | grep -Eq '^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$'; then
  echo "Could not extract a valid UUID from effective.yaml; set RECOVERED_ID manually." >&2
  exit 1
fi

umask 077
printf 'instance_id: %s\n' "$RECOVERED_ID" > "$STATE_DIR/.persistent_state.yaml.tmp"
chmod 0600 "$STATE_DIR/.persistent_state.yaml.tmp"
# On Linux/Kubernetes, ensure ownership matches the Supervisor UID (10001:10001 in official images)
# chown 10001:10001 "$STATE_DIR/.persistent_state.yaml.tmp"
mv "$STATE_DIR/.persistent_state.yaml.tmp" "$STATE_DIR/persistent_state.yaml"
```

You do **not** need to hand-craft `last_remote_config_status`:

- Omitting `last_remote_config_status` sets it to `nil` (`UNSET`) in memory.
- On startup, the Supervisor still loads `last_recv_remote_config.dat` from `storage::directory`, so the Collector keeps serving traffic even if the OpAMP server is unreachable at the same time.
- As soon as the Supervisor reconnects to the OpAMP server, it sends `RemoteConfigStatuses_UNSET`, confirms the active remote config, and rewrites `persistent_state.yaml` with `status: 1` (`APPLIED`) and the full `last_remote_config_hash`.
- One edge case: if the Collector had **failed** its most recent config push right before `persistent_state.yaml` was lost, omitting `last_remote_config_status` means `remoteConfigForStartup()` loads `last_recv_remote_config.dat` instead of pre-selecting `last_working_remote_config.dat`. Because `configApplyTimeoutTimer` is not armed for the initial startup config, `agent::automatic_config_rollback: true` will not roll back that broken cached config until a new remote config push arrives. If you know the last pushed config failed and `last_working_remote_config.dat` is intact, copy `last_working_remote_config.dat` over `last_recv_remote_config.dat` (keeping mode `0600`) before starting the Supervisor, or push a known-good config from the OpAMP server.

If you already assign a **unique** per-host or per-pod UUID via `agent::instance_id` (for example from a per-instance environment variable), v0.166.0 re-seeds that same UUID automatically on an empty or `{}` file, and deleting a broken YAML file lets either release re-seed it cleanly. Never reuse one static `agent::instance_id` across multiple replicas; see [How to Preserve OpAMP Collector Identity and Cached Config Across Pod Restarts](https://oneuptime.com/blog/post/2026-12-03-opamp-persist-identity-cached-config/view) for the duplicate-ID failure modes.

### Step 3: Start the Supervisor and Verify Continuity

Start the Supervisor again (`sudo systemctl start opampsupervisor` or restore the pod replica) and verify three things:

1. **Same UUID in Supervisor logs.** In my local v0.165.0 recovery test, the Supervisor immediately booted with the recovered ID:

```text
2026-12-03T12:41:49.279Z	info	supervisor	supervisor/supervisor.go:407	Supervisor starting	{"id": "01a23bec-b7b7-7c19-8987-2d563a11a3b2"}
2026-12-03T12:41:49.283Z	info	supervisor	supervisor/supervisor.go:1074	Connected to the OpAMP server.
```

2. **Single agent in the OpAMP server (zero ghost agents) and repopulated state file.** Reconnecting incremented `connections_seen` on the existing agent record instead of registering a new UUID, and `persistent_state.yaml` regained its full `APPLIED` status:

```json
{
  "01a23bec-b7b7-7c19-8987-2d563a11a3b2": {
    "instance_id": "01a23bec-b7b7-7c19-8987-2d563a11a3b2",
    "service_instance_id": "01a23bec-b7b7-7c19-8987-2d563a11a3b2",
    "connected": true,
    "healthy": true,
    "remote_config_status": "RemoteConfigStatuses_APPLIED",
    "remote_config_hash": "0ae4f0dc52690d045399bc746ca5d806b82d4ea5bda29d052b020af7220ff930",
    "connections_seen": 2
  }
}
```

```yaml
instance_id: 01a23bec-b7b7-7c19-8987-2d563a11a3b2
last_remote_config_status:
    status: 1
    last_remote_config_hash: 0ae4f0dc52690d045399bc746ca5d806b82d4ea5bda29d052b020af7220ff930
    error_message: ""
```

3. **Cached config and Supervisor healthcheck both pass.** Even when I tested the same recovery with the OpAMP server unreachable, the Supervisor booted from `last_recv_remote_config.dat` with the recovered UUID and the Collector's OTLP HTTP endpoint returned `200`:

```bash
curl -sf http://127.0.0.1:13133/health
curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST -H 'Content-Type: application/json' \
  -d '{"resourceLogs":[]}' \
  http://127.0.0.1:4318/v1/logs
```

```text
200
```

## Hardening and Prevention

Fixing one broken node gets telemetry flowing again. Four small changes keep the incident from repeating across your fleet:

### 1. Upgrade to OpAMP Supervisor v0.166.0 or Later

Upgrading from v0.165.0 to **v0.166.0+** brings in [PR #52733](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52733), eliminating both the `SIGSEGV` startup panic and the `{}` all-zero UUID bootstrap failure.

### 2. Enable `agent::passthrough_logs: true`

When `agent::passthrough_logs` is left at its default (`false`), the Supervisor writes Collector stdout and stderr into `<storage::directory>/agent.log` without rotation. On a 100 MiB PVC or small `/var/lib` partition, a noisy Collector can fill the filesystem and trigger `ENOSPC` during the next `writeState()` call. Forward logs through the Supervisor instead:

```yaml
storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /usr/local/bin/otelcol-contrib
  passthrough_logs: true
  automatic_config_rollback: true

healthcheck:
  endpoint: 0.0.0.0:13133
```

### 3. Add a Pre-Start Identity Guard (systemd `ExecStartPre` or `initContainer`)

Because v0.166.0's `writeState()` still truncates in place with `os.WriteFile` and silently regenerates a new UUIDv7 when `persistent_state.yaml` is empty, a short POSIX `sh` guard run **before** `opampsupervisor` starts protects both v0.165.0 and v0.166.0 against losing identity after a crash or disk-full event:

```sh
#!/bin/sh
set -eu

STATE_DIR="${1:-/var/lib/otelcol/supervisor}"
STATE_FILE="$STATE_DIR/persistent_state.yaml"
EFFECTIVE_FILE="$STATE_DIR/effective.yaml"
UUID_RE='^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$'

needs_repair=0
if [ -f "$STATE_FILE" ]; then
  current_id=$(awk '/^[[:space:]]*instance_id:[[:space:]]*/ {gsub(/["'\'']/, "", $2); print $2; exit}' "$STATE_FILE")
  if [ -z "$current_id" ] || [ "$current_id" = "00000000-0000-0000-0000-000000000000" ] || ! printf '%s\n' "$current_id" | grep -Eq "$UUID_RE"; then
    needs_repair=1
  fi
fi

if [ "$needs_repair" -eq 1 ]; then
  recovered_id=""
  if [ -f "$EFFECTIVE_FILE" ]; then
    recovered_id=$(awk '/^[[:space:]]*instance_uid:[[:space:]]*/ {gsub(/["'\'']/, "", $2); print $2; exit}' "$EFFECTIVE_FILE")
  fi

  if [ -n "$recovered_id" ] && [ "$recovered_id" != "00000000-0000-0000-0000-000000000000" ] && printf '%s\n' "$recovered_id" | grep -Eq "$UUID_RE"; then
    tmp_file="$STATE_DIR/.persistent_state.yaml.recover.$$"
    umask 077
    printf 'instance_id: %s\n' "$recovered_id" > "$tmp_file"
    chmod 0600 "$tmp_file"
    mv "$tmp_file" "$STATE_FILE"
    echo "Recovered persistent_state.yaml with instance_id=$recovered_id"
  else
    echo "WARNING: persistent_state.yaml is invalid and no valid UUID was found in effective.yaml" >&2
    exit 1
  fi
fi
```

Note that this guard checks missing, empty, nil, or truncated `instance_id` values; if a crash truncated `persistent_state.yaml` further down inside `last_remote_config_status`, pair it with a YAML parser check (such as `yq` or `python3 -c 'import yaml, sys; yaml.safe_load(open(sys.argv[1]))'`) if available on your image.

### 4. Alert on Storage Pressure and State-Write Errors

Do not wait for a restart to discover that `writeState()` failed. Ship Supervisor logs and host/PVC disk metrics over OTLP to your observability platform - for example, to [OneUptime's OTLP endpoint](https://oneuptime.com/docs/telemetry/open-telemetry) using the `x-oneuptime-token` header - and alert on:

- Storage volume utilization above 80% or inode exhaustion on the `storage::directory` mount.
- Supervisor error logs containing `Could not save last remote config status`, `Failed to persist new instance ID`, or `no space left on device`.
- Sudden spikes in newly registered OpAMP `instance_uid` values from existing hosts or `StatefulSet` pods, which signal silent state regeneration on v0.166.0+.

## Recovery and Prevention Checklist

| Check | Why it matters |
|---|---|
| Run `opampsupervisor` v0.166.0 or newer | Fixes the `SIGSEGV` nil-pointer panic and `{}` all-zero UUID failure ([PR #52733](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52733)) |
| Stop the Supervisor and read `effective.yaml` before deleting `persistent_state.yaml` | Preserves the original `instance_id` so the agent does not split into a ghost agent |
| Rewrite `persistent_state.yaml` via temp file + `chmod 0600` + `mv` | Avoids leaving another truncated file and keeps expected permissions |
| Check `.dat` cache files for `0` bytes after `ENOSPC` | Prevents an empty `last_recv_remote_config.dat` from blocking `startup_fallback_configs` |
| Enable `agent::passthrough_logs: true` | Stops unrotated `agent.log` from filling small PVCs and triggering `ENOSPC` |
| Alert on disk pressure and `Could not save last remote config status` | Catches state-write failures before the next pod or host restart |
