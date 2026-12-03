# How to Verify an OpAMP APPLIED Status Matches Collector Config on Disk

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, OpenTelemetry Collector, Troubleshooting, Observability

Description: Cross-check OpAMP RemoteConfigStatus APPLIED against persistent_state.yaml, last_recv_remote_config.dat, effective.yaml, and the running Collector.

You push a new Collector configuration from your OpAMP control plane. The dashboard updates `RemoteConfigStatus` to `APPLIED` for the new `ConfigHash`, and on the host `persistent_state.yaml` records `status: 1`. Yet the new OTLP receiver port refuses connections, the new `health_check` port returns nothing, and the old pipeline keeps running as if the push never happened.

In the [OpenTelemetry OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor), `RemoteConfigStatuses_APPLIED` does not prove that the new configuration was written to `effective.yaml` or loaded by the running Collector process. Two separate bugs in **v0.166.0** can produce a false `APPLIED` status: retrying a failed HUP reload with a new `ConfigHash` ([issue #52299](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52299)), and a silent `effective.yaml` write error in the default stop-and-restart reload path. Both remain unfixed in v0.166.0 (fix [PR #53388](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53388), which addresses both paths, is still open and unmerged).

This guide explains why `APPLIED` diverges from disk and process state, walks through a four-layer verification runbook (control plane, storage directory, decoded protobuf cache, and live Collector process), and shows which recovery actions actually rewrite `effective.yaml` and which ones leave the stale config in place.

Everything below was verified against the official **v0.166.0** release binaries of `opampsupervisor` and `otelcol-contrib` using a local test server built on [opamp-go](https://github.com/open-telemetry/opamp-go) v0.25.0. Both the Supervisor and the Collector's `opamp` extension are **alpha**, so re-verify these paths after upgrading.

## Four Places Configuration State Lives

In the [OpAMP specification](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#remoteconfigstatus-message), `RemoteConfigStatus` only conveys the Agent's self-reported outcome (`UNSET`, `APPLYING`, `APPLIED`, or `FAILED`) paired with `last_remote_config_hash`. The actual configuration running in the Agent is a separate message, [`EffectiveConfig`](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#effectiveconfig-message).

Inside the v0.166.0 Supervisor, those concepts map onto four distinct places that are written at different points in the pipeline:

```mermaid
flowchart LR
    S["OpAMP Server"] -->|"1. AgentRemoteConfig"| R["last_recv_remote_config.dat"]
    R -->|"2. composeMergedConfig"| M["Supervisor memory (s.cfgState)"]
    M -->|"3. writeAgentConfig"| E["effective.yaml on disk"]
    E -->|"4. SIGHUP or restart"| C["Running Collector (in memory)"]
    C -->|"5. NotifyConfigSnapshot"| EC["EffectiveConfig to Server"]
    M -->|"status written independently"| PS["persistent_state.yaml and RemoteConfigStatus"]
```

| Layer | Location | Format | When v0.166.0 updates it | Can disagree with running Collector? |
|---|---|---|---|---|
| Reported status | OpAMP server and `<storage>/persistent_state.yaml` | Protobuf / YAML (`status: 1` = `APPLIED`) | Sets `APPLYING` on change, `FAILED` on error, and `APPLIED` on compose no-op, empty config, or healthy `config_apply_timeout` | Yes |
| Cached remote config | `<storage>/last_recv_remote_config.dat` | Binary protobuf (`AgentRemoteConfig`) | Immediately on receipt, before merging or writing `effective.yaml` | Yes |
| Rendered disk config | `<storage>/effective.yaml` | Merged YAML | Inside `writeAgentConfig()` during restart or HUP reload | Yes (if write fails or Collector never reloaded) |
| Live process config | Collector memory, forwarded via `EffectiveConfig` | Expanded YAML (`config_map[""]`) | When the Collector starts or reloads and `opamp` extension fires `NotifyConfigSnapshot` | Ground truth (if `reports_effective_config: true`) |

Notice the ordering inside [`processRemoteConfigMessage`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2670-L2709) and [`composeMergedConfig`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1832-L1902):

1. `saveLastReceivedConfig(msg)` writes `last_recv_remote_config.dat` first, before the config is merged or written to `effective.yaml`.
2. `composeMergedConfig()` merges the remote config with local `agent::config_files`, compares the marshaled YAML against `s.cfgState`, and stores the new merged config in `s.cfgState` **in memory before `effective.yaml` is written to disk**.
3. Only after `processRemoteConfigMessage` returns does `runAgentProcess` try to write `effective.yaml` and reload or restart the Collector.

That gap between updating `s.cfgState` (step 2) and writing `effective.yaml` (step 3) is where false `APPLIED` statuses come from.

## Three Ways `APPLIED` Diverges from Disk in v0.166.0

Two of these paths are bugs in the v0.166.0 Supervisor source; the third covers normal configuration behaviors that can look like drift until you check local files.

### 1. Failed HUP Write Followed by a Retry with a New Hash (Issue #52299)

When `agent::use_hup_config_reload: true` is set, [`runAgentProcess`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2058-L2085) handles a new remote config by calling `hupReloadAgent()`, which calls `writeAgentConfig()` to overwrite `effective.yaml`.

If writing `effective.yaml` fails (for example, a permission mismatch, a read-only mount, disk full, or a path collision), `hupReloadAgent()` returns an error and the Supervisor reports `FAILED` for hash `H1`. Two things are now broken in Supervisor memory:

- `s.cfgState` already holds Config B, even though `effective.yaml` on disk still holds Config A and the Collector is still running Config A.
- `configApplyTimeoutTimer` was armed at line 2067 and is never stopped on the `hupErr != nil` continue path at line 2080. When the timeout expires, it fires anyway and overwrites the real disk error in `persistent_state.yaml` with `Config apply timeout exceeded` (or reports `APPLIED` if the still-running Collector sends a healthy update in the meantime).

Now suppose the disk issue is fixed and the control plane retries the exact same YAML for Config B under a new `ConfigHash` `H2` (common when a deployment ID or retry counter is folded into the hash):

```mermaid
sequenceDiagram
    participant S as OpAMP Server
    participant Sup as Supervisor v0.166.0
    participant D as Disk effective.yaml
    participant C as Collector running A

    S->>Sup: Push Config B (hash H1)
    Sup->>Sup: Save last_recv_remote_config.dat = B (H1)
    Sup->>Sup: Store s.cfgState = B in memory
    Sup->>D: writeAgentConfig fails
    Sup-->>S: RemoteConfigStatus FAILED (H1)
    Note over D,C: effective.yaml and Collector are still on A
    S->>Sup: Retry Config B (hash H2)
    Sup->>Sup: Save last_recv_remote_config.dat = B (H2)
    Sup->>Sup: composeMergedConfig compares s.cfgState B == B
    Note over Sup: configChanged = false, skips write and SIGHUP
    Sup-->>S: RemoteConfigStatus APPLIED (H2)
    C-->>Sup: EffectiveConfig still reports A
```

Because `s.cfgState` already contains Config B, `composeMergedConfig` returns `configChanged = false`. Line 2704 immediately executes `saveAndReportConfigStatus(RemoteConfigStatuses_APPLIED, "")` for `H2` without touching `effective.yaml` or sending `SIGHUP`.

In our local v0.166.0 reproduction (using local test ports instead of standard Collector ports: Config A with OTLP gRPC on `19251` and `health_check` on `19253`; Config B on `19252` and `19254`), blocking `effective.yaml`, pushing B (`H1`), restoring `effective.yaml`, and retrying B (`H2`) produced this exact split:

```text
Health A (19253): 200
Health B (19254): 000 (connection refused)

Server status:
  remote_config_status: RemoteConfigStatuses_APPLIED
  remote_config_hash:   bbbb000000000000000000000000000000000000000000000000000000000002
  effective_config:     ['endpoint: 127.0.0.1:19253', 'endpoint: 127.0.0.1:19251']
```

Adding a YAML comment to force a retry (`# retry with comment only` with hash `H3`) did not help either. Because `composeMergedConfig` parses YAML through `confmap` and re-marshals it before comparing `oldConfigState.equal(newConfigState)`, comments and whitespace disappear and v0.166.0 still reports `APPLIED` without writing `effective.yaml`.

### 2. Default Stop-and-Restart Mode Silently Swallows Write Errors

You do not even need HUP mode or a retry to hit a false `APPLIED` in v0.166.0. Look at [`stopAgentApplyConfig`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2352-L2362), which runs when `agent::use_hup_config_reload` is `false` (the default):

```go
func (s *Supervisor) stopAgentApplyConfig() {
	s.telemetrySettings.Logger.Debug("Stopping the agent to apply new config")
	err := s.commander.Stop(s.runCtx)
	if err != nil {
		s.telemetrySettings.Logger.Error("Could not stop agent process", zap.Error(err))
	}

	if err := s.writeAgentConfig(); err != nil {
		s.telemetrySettings.Logger.Error("Failed to write agent config", zap.Error(err))
	}
}
```

`stopAgentApplyConfig()` logs the write failure and returns no error. `runAgentProcess()` immediately calls `startAgent()`, which boots the Collector using the **previous** `effective.yaml` still sitting on disk. The Collector comes up cleanly on Config A, reports `Healthy: true`, and once `config_apply_timeout` elapses, the Supervisor reports `APPLIED` and `Healthy: true` for Config B on the very first push.

We reproduced this on v0.166.0 in a separate local run (Config A `health_check` on test port `19233`, Config B on `19234`) by setting `chmod 0400 effective.yaml` (simulating a root-owned or read-only file inside a writable storage directory) and pushing Config B once:

```text
2026-12-03T12:23:38.343Z debug supervisor supervisor/supervisor.go:2689 Received remote config from server {"hash": "bbbb...0011"}
2026-12-03T12:23:38.388Z debug supervisor supervisor/supervisor.go:1882 Merged config changed.
2026-12-03T12:23:38.389Z debug supervisor supervisor/supervisor.go:2353 Stopping the agent to apply new config
2026-12-03T12:23:38.457Z error supervisor supervisor/supervisor.go:2360 Failed to write agent config {"error": "open .../effective.yaml: permission denied"}
2026-12-03T12:23:38.458Z debug supervisor supervisor/supervisor.go:2086 Agent is not running, starting new instance
2026-12-03T12:23:39.735Z debug supervisor supervisor/supervisor.go:936  Received effective config from agent
```

After `config_apply_timeout`, both `RemoteConfigStatus` (`APPLIED` for `bbbb...0011`) and `Health` (`healthy: True`) looked completely green on the OpAMP server, while the Collector was still serving Config A (`19233` returned `200`, `19234` refused connections).

### 3. Legitimate Divergence You Should Rule Out First

Not every difference between a remote config push and `effective.yaml` is a bug:

- **Local config precedence:** Any file listed after `$REMOTE_CONFIG` in `agent::config_files` intentionally overwrites remote keys during merge. See [How to Keep Local Compliance Settings from Being Overwritten by OpAMP](https://oneuptime.com/blog/post/2026-12-03-opamp-local-compliance-config-precedence/view).
- **Automatic rollback:** With `agent::automatic_config_rollback: true`, a bad remote config triggers a fallback to `last_working_remote_config.dat`. In `reportActiveConfigStatus()`, the Supervisor reports `APPLIED` with the *previous working* hash to the OpAMP server without overwriting `persistent_state.yaml`, so `persistent_state.yaml` retains `status: 3` (`FAILED`) for the failed hash and `last_recv_remote_config.dat` keeps the failed remote config.
- **Startup fallback:** On a fresh host with no `last_recv_remote_config.dat` during a control-plane outage, the Collector runs `startup_fallback_configs`. See [How to Start an OpAMP-Managed Collector When the Server Is Down on First Boot](https://oneuptime.com/blog/post/2026-12-03-opamp-collector-first-boot-outage-fallback/view).
- **External disk edits:** Editing `effective.yaml` directly on disk does not reload a running Collector until `SIGHUP` or restart, and the Supervisor overwrites manual edits on the next config change.

## How to Verify `APPLIED` Against Disk and the Running Collector

Work from the cheapest check (your OpAMP server) down to the host filesystem and the live Collector process:

```mermaid
flowchart TD
    A["Server reports RemoteConfigStatus APPLIED"] --> B{"1. Server EffectiveConfig matches pushed YAML?"}
    B -->|"No"| C["Confirmed mismatch: Collector is running older config"]
    B -->|"Yes, or EffectiveConfig disabled"| D{"2. persistent_state.yaml status is APPLIED and hash matches server and last_recv?"}
    D -->|"No"| E["Check rollback (last_working_remote_config.dat) or interrupted apply"]
    D -->|"Yes"| F{"3. Decoded last_recv_remote_config.dat matches effective.yaml?"}
    F -->|"No"| G["Disk desync: effective.yaml was not rewritten or local config_files overrode keys"]
    F -->|"Yes"| H{"4. Live Collector sockets and probes match effective.yaml?"}
    H -->|"No"| I["Process desync: Collector did not reload effective.yaml"]
    H -->|"Yes"| J["Verified: APPLIED matches disk and running Collector"]
```

### Step 1: Check OpAMP `EffectiveConfig` on the Control Plane First

Before SSHing into hosts, check the `EffectiveConfig` reported by the agent on your OpAMP server (`capabilities::reports_effective_config` defaults to `true` in both the Supervisor and `opampextension`).

Here is why `EffectiveConfig` catches both v0.166.0 bugs above: when the Collector starts or reloads, its `opamp` extension implements `ConfigSnapshotWatcher` ([`NotifyConfigSnapshot`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go#L262-L273)) and sends the Collector's actual loaded `confmap.Conf` to the Supervisor. The Supervisor stores it in `s.effectiveConfig` ([line 937](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L930-L944)), and [`createEffectiveConfigMsg`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1766-L1785) returns that Collector-reported config in preference to `s.cfgState`:

```go
func (s *Supervisor) createEffectiveConfigMsg() *protobufs.EffectiveConfig {
	if cfg, ok := s.effectiveConfig.Load().(*protobufs.EffectiveConfig); ok && cfg != nil {
		return cfg
	}

	// Fallback: construct a single-file EffectiveConfig from the merged config
	// (used when the agent has not yet reported its effective config).
	cfgState, ok := s.cfgState.Load().(*configState)
	...
```

Watch out for that fallback comment. If the Collector's `opamp` extension has never reported an `EffectiveConfig` (for example, `reports_effective_config` was turned off in the Collector or the extension never connected), `createEffectiveConfigMsg()` falls back to `s.cfgState.mergedConfig` - which holds the unwritten Config B in memory and hides the mismatch.

In both of our v0.166.0 reproductions where the Collector had connected on Config A, the OpAMP server showed `RemoteConfigStatus: APPLIED` for Config B's hash while `EffectiveConfig` (`config_map[""]`) still listed Config A's endpoints.

### Step 2: Inspect `storage::directory` Timestamps, Permissions, and `persistent_state.yaml`

On the host or inside the Collector pod, inspect the Supervisor's `storage::directory` (default `/var/lib/otelcol/supervisor` on Linux and macOS):

```bash
STATE_DIR=/var/lib/otelcol/supervisor
ls -la --full-time "$STATE_DIR" 2>/dev/null || ls -laT "$STATE_DIR"
cat "$STATE_DIR/persistent_state.yaml"
```

In [`persistence.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go#L31-L38), `persistent_state.yaml` stores the numeric `RemoteConfigStatuses` enum (`0` = `UNSET`, `1` = `APPLIED`, `2` = `APPLYING`, `3` = `FAILED`) and the hex-encoded `last_remote_config_hash`:

```yaml
instance_id: 01a23bdf-7bb7-7acd-bbb7-5363fe91ee24
last_remote_config_status:
    status: 1
    last_remote_config_hash: bbbb000000000000000000000000000000000000000000000000000000000002
    error_message: ""
```

Look closely at two signals in `ls -la`:

- **Permissions and ownership on `effective.yaml`:** Normal mode is `0600`, owned by the Supervisor user. Mode `0400` or root ownership when the Supervisor runs non-root explains silent write failures in default restart mode.
- **Modification times:** Compare `effective.yaml` against `last_recv_remote_config.dat` and `persistent_state.yaml`. If `effective.yaml` is older than `last_recv_remote_config.dat`, the Supervisor did **not** rewrite `effective.yaml` for the latest push. (An older `effective.yaml` is normal if the server legitimately pushed an unchanged config with a new hash; Step 3 distinguishes a benign no-op from a missed write.)

### Step 3: Decode `last_recv_remote_config.dat` and Compare It with `effective.yaml`

`last_recv_remote_config.dat` is a serialized binary [`AgentRemoteConfig`](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#configuration-objects) protobuf (field `1` = `AgentConfigMap`, field `2` = `config_hash`). Because it is binary, `cat` will not give you a clean diff.

The script below uses only the Python 3 standard library (no `protoc`, `protobuf`, or `PyYAML` required). It decodes `last_recv_remote_config.dat`, compares its hash against `persistent_state.yaml`, checks permissions and mtimes, and verifies that scalar settings from the remote config appear in `effective.yaml` (including `service.telemetry.resource` keys that v0.166.0 normalizes into `name`/`value` attribute pairs):

```python
#!/usr/bin/env python3
"""Verify persistent_state.yaml, last_recv_remote_config.dat, and effective.yaml."""
import os
import re
import sys
import time
from pathlib import Path

STATUS_NAMES = {0: "UNSET", 1: "APPLIED", 2: "APPLYING", 3: "FAILED"}


def read_varint(buf: bytes, pos: int) -> tuple[int, int]:
    val, shift = 0, 0
    while True:
        b = buf[pos]
        pos += 1
        val |= (b & 0x7F) << shift
        if not (b & 0x80):
            return val, pos
        shift += 7


def iter_pb_fields(buf: bytes):
    pos, end = 0, len(buf)
    while pos < end:
        tag, pos = read_varint(buf, pos)
        fnum, wtype = tag >> 3, tag & 0x07
        if wtype == 0:
            val, pos = read_varint(buf, pos)
            yield fnum, wtype, val
        elif wtype == 2:
            length, pos = read_varint(buf, pos)
            yield fnum, wtype, buf[pos : pos + length]
            pos += length
        elif wtype == 1:
            yield fnum, wtype, buf[pos : pos + 8]
            pos += 8
        elif wtype == 5:
            yield fnum, wtype, buf[pos : pos + 4]
            pos += 4
        else:
            raise ValueError(f"Unsupported protobuf wire type: {wtype}")


def decode_remote_config(raw: bytes) -> tuple[str, dict[str, str]]:
    config_hash = ""
    configs: dict[str, str] = {}
    for fnum, wtype, val in iter_pb_fields(raw):
        if fnum == 1 and wtype == 2:
            for mfnum, mwtype, mval in iter_pb_fields(val):
                if mfnum == 1 and mwtype == 2:
                    key, body = "", b""
                    for efnum, ewtype, eval_ in iter_pb_fields(mval):
                        if efnum == 1 and ewtype == 2:
                            key = eval_.decode("utf-8", errors="replace")
                        elif efnum == 2 and ewtype == 2:
                            for ofnum, owtype, oval in iter_pb_fields(eval_):
                                if ofnum == 1 and owtype == 2:
                                    body = oval
                    configs[key] = body.decode("utf-8", errors="replace")
        elif fnum == 2 and wtype == 2:
            config_hash = val.hex()
    return config_hash, configs


def parse_persistent_state(text: str) -> dict[str, str]:
    out: dict[str, str] = {}
    for line in text.splitlines():
        m = re.match(r"^\s*(instance_id|status|last_remote_config_hash|error_message):\s*(.*)$", line)
        if m:
            out[m.group(1)] = m.group(2).strip().strip("'\"")
    return out


def extract_scalar_pairs(yaml_text: str) -> list[tuple[str, str]]:
    pairs: list[tuple[str, str]] = []
    for raw_line in yaml_text.splitlines():
        line = raw_line.split("#", 1)[0].strip()
        if not line or line.startswith("-"):
            continue
        m = re.match(r"^([A-Za-z0-9_./-]+):\s+(.+)$", line)
        if m:
            k, v = m.group(1), m.group(2).strip().strip("'\"")
            if v and v not in ("{}", "[]", "null", "~") and not v.startswith("["):
                pairs.append((k, v))
    return pairs


def fmt_ts(ts: float) -> str:
    return time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime(ts))


def main() -> int:
    storage = Path(sys.argv[1] if len(sys.argv) > 1 else "/var/lib/otelcol/supervisor")
    ps_path = storage / "persistent_state.yaml"
    dat_path = storage / "last_recv_remote_config.dat"
    eff_path = storage / "effective.yaml"

    errors: list[str] = []
    warnings: list[str] = []

    for p in (ps_path, dat_path, eff_path):
        if not p.is_file():
            print(f"FAIL: {p} is missing or not a regular file")
            return 1

    ps = parse_persistent_state(ps_path.read_text())
    status_num = int(ps.get("status", "0"))
    status_name = STATUS_NAMES.get(status_num, f"UNKNOWN({status_num})")
    ps_hash = ps.get("last_remote_config_hash", "")

    dat_hash, dat_configs = decode_remote_config(dat_path.read_bytes())
    eff_text = eff_path.read_text()

    ps_st, dat_st, eff_st = ps_path.stat(), dat_path.stat(), eff_path.stat()

    print(f"Storage directory : {storage}")
    print(f"Instance ID       : {ps.get('instance_id', 'unknown')}")
    print(f"Reported status   : {status_name} ({status_num})")
    print(f"State file hash   : {ps_hash}")
    print(f"Cached dat hash   : {dat_hash}")
    print(f"File mtimes       : persistent_state={fmt_ts(ps_st.st_mtime)}  "
          f"last_recv={fmt_ts(dat_st.st_mtime)}  effective={fmt_ts(eff_st.st_mtime)}")
    print(f"effective.yaml    : mode={oct(eff_st.st_mode & 0o777)} writable={os.access(eff_path, os.W_OK)}")

    if not os.access(eff_path, os.W_OK):
        errors.append("effective.yaml is not writable by the current user")

    if ps_hash != dat_hash:
        errors.append(f"hash mismatch: persistent_state.yaml ({ps_hash}) != last_recv_remote_config.dat ({dat_hash})")

    if status_name != "APPLIED":
        warnings.append(f"persistent_state.yaml reports {status_name}, not APPLIED")

    if status_name == "APPLIED" and eff_st.st_mtime + 1 < dat_st.st_mtime:
        warnings.append(
            f"effective.yaml ({fmt_ts(eff_st.st_mtime)}) is older than "
            f"last_recv_remote_config.dat ({fmt_ts(dat_st.st_mtime)})"
        )

    missing: list[str] = []
    for cfg_name, body in dat_configs.items():
        for k, v in extract_scalar_pairs(body):
            direct = re.search(rf"^\s*{re.escape(k)}:\s*['\"]?{re.escape(v)}['\"]?\s*$", eff_text, re.M)
            as_attr = re.search(
                rf"-\s*name:\s*{re.escape(k)}\s*\n\s*value:\s*['\"]?{re.escape(v)}['\"]?\s*$",
                eff_text,
                re.M,
            )
            if not direct and not as_attr:
                missing.append(f"[{cfg_name or '<default>'}] {k}: {v}")

    if missing:
        errors.append("values in last_recv_remote_config.dat not found in effective.yaml:")
        for item in missing:
            errors.append(f"  - {item}")

    for w in warnings:
        print(f"WARN: {w}")
    if errors:
        for e in errors:
            print(f"FAIL: {e}")
        return 1

    print("OK: persistent_state.yaml, last_recv_remote_config.dat, and effective.yaml agree.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Running this script against our local v0.166.0 reproduction storage directory right after reproducing issue #52299 (after `H2` reported `APPLIED`) catches the mismatch immediately and exits `1`:

```text
Storage directory : /tmp/opamp-repro/storage
Instance ID       : 01a23bdf-7bb7-7acd-bbb7-5363fe91ee24
Reported status   : APPLIED (1)
State file hash   : bbbb000000000000000000000000000000000000000000000000000000000002
Cached dat hash   : bbbb000000000000000000000000000000000000000000000000000000000002
File mtimes       : persistent_state=2026-12-03T12:27:35Z  last_recv=2026-12-03T12:27:35Z  effective=2026-12-03T12:27:18Z
effective.yaml    : mode=0o600 writable=True
WARN: effective.yaml (2026-12-03T12:27:18Z) is older than last_recv_remote_config.dat (2026-12-03T12:27:35Z)
FAIL: values in last_recv_remote_config.dat not found in effective.yaml:
FAIL:   - [<default>] endpoint: 127.0.0.1:19252
FAIL:   - [<default>] endpoint: 127.0.0.1:19254
```

Note one expected exception: if your Supervisor config intentionally places a local override file *after* `$REMOTE_CONFIG` in `agent::config_files`, those overridden keys will appear in the `missing` list because the local file won the merge. Cross-check any reported key against your local override files before flagging it as a bug.

### Step 4: Verify the Live Collector Process Matches `effective.yaml`

Even when `effective.yaml` on disk matches `last_recv_remote_config.dat`, confirm that the Collector process has actually loaded it:

```bash
# Find the Collector PID launched with effective.yaml
PID=$(pgrep -f "otelcol-contrib.*effective.yaml" | head -n 1)

# 1. Compare process start time (non-HUP) and command line
ps -o pid,ppid,lstart,command -p "$PID"

# 2. Check the listening TCP ports owned by that PID
# Linux:
ss -tlnp | grep "pid=${PID},"
# macOS:
lsof -nP -iTCP -sTCP:LISTEN -p "$PID"

# 3. Probe your target health_check endpoint (for example, 13134 when rolling from 13133)
curl -fsS -o /dev/null -w "health_check HTTP %{http_code}\n" http://127.0.0.1:13134/
```

If `use_hup_config_reload: true` is enabled, the Collector keeps the same PID across reloads, so process start time will be older than `effective.yaml`. In that case, confirm the reload in `<storage>/agent.log` (or the Supervisor's stdout when `agent::passthrough_logs: true`). On a real HUP reload in `otelcol-contrib` v0.166.0, you will see:

```text
{"level":"info","ts":"2026-12-03T12:25:36.073Z","caller":"otelcol@v0.166.0/collector.go:476","msg":"Received signal from OS","signal":"hangup"}
{"level":"warn","ts":"2026-12-03T12:25:36.073Z","caller":"otelcol@v0.166.0/collector.go:310","msg":"Config updated, restart service"}
{"level":"info","ts":"2026-12-03T12:25:36.190Z","caller":"service@v0.166.0/service.go:258","msg":"Everything is ready. Begin running and processing data.","resource":{"config.revision":"rev-2",...}}
```

If you see no `Received signal from OS` (`"signal":"hangup"`) line after the timestamp in `last_recv_remote_config.dat`, the Collector never reloaded.

## How to Recover When `APPLIED` and Disk Disagree

Once the Supervisor's in-memory `s.cfgState` has drifted ahead of `effective.yaml`, several intuitive fixes fail completely. We tested all five options live on v0.166.0:

| Recovery action | Rewrites `effective.yaml`? | Collector runs new config? | Why (verified in v0.166.0 source) |
|---|---|---|---|
| Retry identical YAML with a new `ConfigHash` | No | No | `composeMergedConfig` compares against stale `s.cfgState`, returns `configChanged = false`, reports `APPLIED` |
| Retry with a YAML comment or whitespace change | No | No | `confmap` strips comments and normalizes YAML before `oldConfigState.equal(newConfigState)` |
| Send OpAMP `CommandType_Restart` | No | No (worse: clears error) | [`handleRestartCommand`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1996-L2011) stops and restarts the Collector with the old `effective.yaml`; health flips back to `healthy: True` while Config A stays live |
| Push a structural change (such as `config.revision`) | **Yes** | **Yes** | `mergedConfig` changes, `configChanged = true`, Supervisor rewrites `effective.yaml` and reloads/restarts Collector |
| Fix disk permissions and restart the Supervisor process | **Yes** | **Yes** | [`loadAndWriteInitialMergedConfig`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1561-L1589) loads `last_recv_remote_config.dat`, writes `effective.yaml`, and starts the Collector |

Watch out for the `CommandType_Restart` trap. In our reproduction of issue #52299, right after the false `APPLIED` for `H2`, `Health` was still `healthy: False` (left over from the earlier write error on `H1`). Sending an OpAMP `Restart` command restarted the Collector on the stale `effective.yaml` (Config A), which cleared `Health` back to `healthy: True` - making every dashboard indicator green while Config B still was not running.

### Option A: Recover Remotely by Bumping a Revision Resource Attribute

After fixing whatever caused the write failure, add or increment a revision attribute under `service::telemetry::resource` in the remote config you push:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

extensions:
  health_check:
    endpoint: 127.0.0.1:13133

service:
  extensions: [health_check]
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [otlp_http/oneuptime]
  telemetry:
    resource:
      config.revision: "rev-2"
```

Because `config.revision` alters the marshaled `confmap` output, `composeMergedConfig` detects `configChanged = true`, writes `effective.yaml`, and reloads the Collector. Re-running the verification script on our local reproduction after pushing `config.revision: "rev-2"` confirms all three disk files agree:

```text
Storage directory : /tmp/opamp-repro/storage
Instance ID       : 01a23bdf-7bb7-7acd-bbb7-5363fe91ee24
Reported status   : APPLIED (1)
State file hash   : bbbb000000000000000000000000000000000000000000000000000000000004
Cached dat hash   : bbbb000000000000000000000000000000000000000000000000000000000004
File mtimes       : persistent_state=2026-12-03T12:27:59Z  last_recv=2026-12-03T12:27:44Z  effective=2026-12-03T12:27:44Z
effective.yaml    : mode=0o600 writable=True
OK: persistent_state.yaml, last_recv_remote_config.dat, and effective.yaml agree.
```

### Option B: Recover on the Host by Restarting the Supervisor Process

If you already fixed the permissions or disk full condition on the host and do not want to push another remote revision, restart the Supervisor process itself (not just the Collector):

```bash
# Ensure storage directory and effective.yaml are owned by the Supervisor user and writable
chmod 0700 /var/lib/otelcol/supervisor
chmod 0600 /var/lib/otelcol/supervisor/effective.yaml

# Restart the Supervisor (systemd example; in Kubernetes, roll the pod)
sudo systemctl restart opampsupervisor
```

On startup, `loadAndWriteInitialMergedConfig()` reads `last_recv_remote_config.dat` (which already contains Config B), writes a fresh `effective.yaml`, and launches the Collector on Config B. (If startup fails with a bootstrap error instead, see [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view).)

## Guardrails to Prevent Silent Config Drift

Until [issue #52299](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52299) and the silent write error in `stopAgentApplyConfig()` are fixed in a future release, build four checks into your rollout workflow:

1. **Stamp every remote config push with a unique `service::telemetry::resource` revision** (for example, `config.revision: "<git-sha-or-deploy-id>"`). Every retry becomes a real `confmap` change, breaking the `s.cfgState` equality trap, and the attribute automatically appears inside `effective.yaml`, OpAMP `EffectiveConfig`, and the Collector's own logs and metrics.
2. **Gate fleet rollouts on `EffectiveConfig`, not `RemoteConfigStatus == APPLIED` alone.** Keep `capabilities::reports_effective_config: true` enabled and assert that the reported `EffectiveConfig` contains your expected `config.revision` (or target endpoints) before moving to the next canary batch.
3. **Alert on Supervisor write errors.** Ship Supervisor logs (and Collector self-telemetry) to your observability backend - for example, over OTLP to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) using the `x-oneuptime-token` header - and alert on `Failed to write agent config` and `Failed to HUP restart agent`. In default restart mode, that single log line is the only signal that `effective.yaml` was not updated before `APPLIED` was reported.
4. **Verify end-to-end telemetry carries the new revision.** When your Collectors export their own telemetry or pipeline data to OneUptime, filtering by `config.revision` confirms not only that `effective.yaml` changed on disk, but that live traffic is actually flowing through the updated Collector configuration.
