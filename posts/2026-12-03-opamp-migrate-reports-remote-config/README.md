# How to Migrate OpAMP Supervisor Configs Away from reports_remote_config

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, OpenTelemetry Collector, Configuration, Migration

Description: Fix OpAMP Supervisor startup errors in v0.166.0 by removing reports_remote_config, unifying on accepts_remote_config, and migrating fleet YAML cleanly.

You bump the [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor) container image or binary to **v0.166.0**, restart a node, and the Supervisor exits immediately before starting the Collector:

```text
2026/12/03 12:41:49 failed to load config: decoding failed due to the following error(s):

'capabilities' has invalid keys: reports_remote_config
```

The message gives no migration hint. Worse, it fails even if your Helm chart, Ansible template, or Kubernetes `ConfigMap` sets `reports_remote_config: false`. That surprises teams who upgraded through `v0.163.0` to `v0.165.0` without seeing a single warning because Phase 2 only rejected `reports_remote_config: true`.

This post walks through why `reports_remote_config` was removed in [issue #49763](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49763), what each Supervisor version from `v0.160.0` to `v0.166.0` actually does on startup and on the OpAMP wire, how `accepts_remote_config` and `reports_effective_config` differ, and how to audit and migrate a fleet without losing status reporting or automatic rollback during a rolling upgrade.

All errors, startup logs, wire capability bitmasks, `RemoteConfigStatus` transitions, and state files shown below were reproduced locally using the official release binaries of `opampsupervisor` (`v0.160.0`, `v0.161.0`, `v0.163.0`, `v0.165.0`, and `v0.166.0`), `otelcol-contrib` `v0.166.0`, and a minimal OpAMP test server built on [opamp-go](https://github.com/open-telemetry/opamp-go) `v0.25.0`. The OpAMP Supervisor is **alpha**, so check the [v0.166.0 CHANGELOG](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md) and release notes again on future upgrades.

## How `reports_remote_config` Changed from v0.160.0 to v0.166.0

Removing `reports_remote_config` followed a three-phase deprecation tracked in [issue #49763](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49763) (under parent [issue #48206](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48206)):

- **v0.160.0 and earlier**: `accepts_remote_config` and `reports_remote_config` were independent booleans, both defaulting to `false` in [`DefaultSupervisor()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.160.0/cmd/opampsupervisor/supervisor/config/config.go#L428-L470). Setting `accepts_remote_config: true` without `reports_remote_config: true` accepted remote configs silently without reporting status.
- **v0.161.0 to v0.162.0 (Phase 1, [PR #50684](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50684))**: `accepts_remote_config: true` began enabling both the `AcceptsRemoteConfig` and `ReportsRemoteConfig` OpAMP wire capabilities. The `reports_remote_config` YAML key still parsed, had no effect, and logged an `error`-level message inside [`Supervisor.Start()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.161.0/cmd/opampsupervisor/supervisor/supervisor.go#L387-L394) when set to `true`.
- **v0.163.0 to v0.165.0 (Phase 2, [PR #51728](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51728))**: [`Capabilities.Validate()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.163.0/cmd/opampsupervisor/supervisor/config/config.go#L112-L120) returned a startup error whenever `reports_remote_config: true`. Setting `reports_remote_config: false` still passed validation because `Validate()` only checked `if c.ReportsRemoteConfig`. Although the error text predicted removal in `v0.165.0`, the Phase 2 validation check remained in [`v0.165.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/cmd/opampsupervisor/supervisor/config/config.go#L112-L120).
- **v0.166.0 (Phase 3, [PR #52748](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52748))**: The `ReportsRemoteConfig` field and `Capabilities.Validate()` were deleted from [`Capabilities`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L92-L104). Because [`config.Load()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L53-L69) unmarshals YAML strictly through `confmap`, any config containing `reports_remote_config` (`true` or `false`) fails immediately at load time.

The exact point in the startup sequence where each version reacts explains why the error format changes between releases:

```mermaid
flowchart LR
    A["config.Load() (strict confmap unmarshal)"] --> B["telemetry.NewLogger()"]
    B --> C["supervisor.NewSupervisor() (confmap.Validate)"]
    C --> D["supervisor.Start() (deprecation log, bootstrap, OpAMP)"]

    A -.->|"v0.166.0: fails on true OR false"| E1["Exit 1: invalid keys"]
    C -.->|"v0.163.0-v0.165.0: fails on true only"| E2["Exit 1: deprecated error"]
    D -.->|"v0.161.0-v0.162.0: logs error on true"| E3["Continues starting"]
```

Notice that in `v0.166.0`, failure happens inside `config.Load()` in [`main.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/main.go#L33-L51), before the zap logger is created, before `agent::executable` is checked, and long before Collector bootstrap runs. (If your Supervisor makes it past config loading and later fails during bootstrap, see [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view).)

Here is the full behavior matrix confirmed against the official binaries:

| Supervisor version | `reports_remote_config: true` | `reports_remote_config: false` (with `accepts_remote_config: true`) | Wire `ReportsRemoteConfig` (`0x1000`) when `accepts_remote_config: true` |
|---|---|---|---|
| `v0.160.0` and earlier | Starts normally; reports status | Starts normally; does NOT report status | Only if `reports_remote_config: true` |
| `v0.161.0` to `v0.162.0` | Starts, logs `error` in `Start()` | Starts silently, no log | Always set |
| `v0.163.0` to `v0.165.0` | Exits `1` in `NewSupervisor()` | Starts silently, no log | Always set |
| `v0.166.0` | Exits `1` in `config.Load()` | Exits `1` in `config.Load()` | Always set (key must be absent) |

### Exact Error Messages Across Releases

On **v0.161.0** with `reports_remote_config: true`, the Supervisor logs an `error`-level zap entry and keeps booting (shown with `telemetry::logs::encoding: console`; the default encoding is `json`):

```text
2026-12-03T12:44:50.180Z	error	supervisor	supervisor/supervisor.go:388	The reports_remote_config capability is deprecated and has no effect. Remote config status is reported whenever accepts_remote_config is enabled. Remove reports_remote_config from the supervisor config; it will be removed in a future release. See https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49763 for details.
```

On **v0.163.0 through v0.165.0** with `reports_remote_config: true`, the Supervisor exits with status `1` inside `NewSupervisor()`:

```text
2026/12/03 12:41:48 failed to create supervisor: error validating config: capabilities: reports_remote_config is deprecated and has no effect; remote config status is reported whenever accepts_remote_config is enabled. Remove reports_remote_config from the supervisor config; it will be removed in v0.165.0. See https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49763
```

On **v0.166.0**, both `reports_remote_config: true` and `reports_remote_config: false` fail earlier inside `config.Load()`:

```text
2026/12/03 12:41:49 failed to load config: decoding failed due to the following error(s):

'capabilities' has invalid keys: reports_remote_config
```

## Why the Supervisor Unified Both Capabilities

A common source of confusion is assuming the OpAMP protocol itself removed `ReportsRemoteConfig`. It did not.

In the [OpAMP specification](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#agenttoservercapabilities), `AcceptsRemoteConfig` (`0x00000002`) and `ReportsRemoteConfig` (`0x00001000`) remain distinct bits in `AgentCapabilities`. Your OpAMP server does not need any protocol changes. What changed is only how the **Supervisor's YAML schema** maps to those wire bits in [`SupportedCapabilities()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L106-L161):

```mermaid
flowchart LR
    Y1["accepts_remote_config: true"] --> W1["AcceptsRemoteConfig (0x0002)"]
    Y1 --> W2["ReportsRemoteConfig (0x1000)"]
    Y2["reports_effective_config: true"] --> W3["ReportsEffectiveConfig (0x0004)"]
    Y3["accepts_packages: true"] --> W4["AcceptsPackages (0x0008)"]
    Y3 --> W5["ReportsPackageStatuses (0x0010)"]
```

Splitting `accepts_remote_config` and `reports_remote_config` in the Supervisor config was a footgun rather than a useful feature. When I ran **v0.160.0** locally with `accepts_remote_config: true`, `reports_remote_config: false`, `reports_own_metrics: false`, and `agent::automatic_config_rollback: true`, three things broke silently:

1. **The OpAMP server never received `APPLYING` or `APPLIED`.** The Supervisor advertised `CAPS=0x2807` (missing `0x1000`), applied the remote config, and reported healthy, while the control plane had no `RemoteConfigStatus` confirmation for that hash:

```text
2026/12/03 12:44:44 AGENT=01a23bef75a674e5a51437a3e4b12fbd CAPS=0x2807 [ReportsStatus(0x1), AcceptsRemoteConfig(0x2), ReportsEffectiveConfig(0x4), ReportsHealth(0x800), ReportsHeartbeat(0x2000)]
2026/12/03 12:44:44   RemoteConfigStatus: status=RemoteConfigStatuses_UNSET hash= err=""
2026/12/03 12:44:46   EffectiveConfig received: keys=[""(2836B)]
2026/12/03 12:44:46   Health: healthy=true last_error=""
```

2. **`persistent_state.yaml` never recorded the applied status.** It stayed stuck at `null`:

```yaml
instance_id: 01a23bef-75a6-74e5-a514-37a3e4b12fbd
last_remote_config_status: null
```

3. **`automatic_config_rollback` was silently disabled.** In [`v0.160.0/supervisor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.160.0/cmd/opampsupervisor/supervisor/supervisor.go#L2438-L2462), `saveAndReportConfigStatus()` returned early when `!s.config.Capabilities.ReportsRemoteConfig`, so `saveLastWorkingRemoteConfig()` never ran and `last_working_remote_config.dat` was never written to `storage::directory`. (For a full breakdown of how `persistent_state.yaml` and `last_working_remote_config.dat` protect restarts, see [How to Preserve OpAMP Collector Identity and Cached Config Across Pod Restarts](https://oneuptime.com/blog/post/2026-12-03-opamp-persist-identity-cached-config/view).)

In `v0.166.0`, [`saveAndReportConfigStatus()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2500-L2525) gates on `s.config.Capabilities.AcceptsRemoteConfig` instead, eliminating that broken half-enabled state.

### Do Not Confuse `reports_remote_config` with `reports_effective_config`

These two flags sound similar, so teams occasionally remove the wrong one:

- **`reports_remote_config` (removed)**: Controlled `AgentToServer.remote_config_status` (`UNSET`, `APPLYING`, `APPLIED`, `FAILED`, plus the server-assigned hash in `last_remote_config_hash`). Now always coupled to `accepts_remote_config`.
- **`reports_effective_config` (still supported, default `true`)**: Controls `AgentToServer.effective_config`, which reports the actual merged Collector YAML running on the host. It works independently even when `accepts_remote_config: false`, which is standard for read-only or GitOps-managed fleets where you want visibility into running configs without allowing remote pushes.

Two related notes to avoid dead ends while auditing your configs:

- **`reports_package_statuses` was removed earlier in `v0.158.0`** ([issue #49762](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49762)) and unified under `accepts_packages`. If an old template also sets `reports_package_statuses`, `v0.166.0` rejects it with `'capabilities' has invalid keys: reports_package_statuses`.
- **The standalone Collector `opamp` extension is unaffected.** Its [`Capabilities` struct](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/config.go#L85-L97) only supports `reports_effective_config`, `reports_health`, `reports_available_components`, `accepts_restart_command`, and `reports_heartbeat`. It never had `reports_remote_config`. (If you also customize extensions locally under the Supervisor, see [How to Keep the OpAMP Extension When Adding Collector Extensions Locally](https://oneuptime.com/blog/post/2026-12-03-opamp-keep-extension-local-extensions/view).)

### Complete `capabilities` Reference for v0.166.0

From [`config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L92-L161) and [`DefaultSupervisor()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L462-L474), these are the only valid keys under `capabilities:` in `v0.166.0`:

| Config key | Default | OpAMP wire capability bit(s) enabled |
|---|---|---|
| `accepts_remote_config` | `false` | `AcceptsRemoteConfig` (`0x0002`) and `ReportsRemoteConfig` (`0x1000`) |
| `accepts_restart_command` | `false` | `AcceptsRestartCommand` (`0x0400`) |
| `accepts_opamp_connection_settings` | `false` | `AcceptsOpAMPConnectionSettings` (`0x0100`) |
| `accepts_packages` | `false` | `AcceptsPackages` (`0x0008`) and `ReportsPackageStatuses` (`0x0010`) (not yet implemented; exits on startup if `true`) |
| `reports_effective_config` | `true` | `ReportsEffectiveConfig` (`0x0004`) |
| `reports_own_metrics` | `true` | `ReportsOwnMetrics` (`0x0040`) |
| `reports_own_logs` | `false` | `ReportsOwnLogs` (`0x0080`) |
| `reports_own_traces` | `false` | `ReportsOwnTraces` (`0x0020`) |
| `reports_health` | `true` | `ReportsHealth` (`0x0800`) |
| `reports_available_components` | `false` | `ReportsAvailableComponents` (`0x4000`) |
| `reports_heartbeat` | `true` | `ReportsHeartbeat` (`0x2000`) |

`ReportsStatus` (`0x0001`) is always enabled automatically as required by the OpAMP spec.

## Migrating Your Supervisor YAML: All Four Cases

Before deleting lines blindly, check what `accepts_remote_config` and `reports_remote_config` were set to together:

| Previous `accepts_remote_config` | Previous `reports_remote_config` | v0.166.0 migration action | Behavioral change vs `v0.160.0` |
|---|---|---|---|
| `true` | `true` | Delete `reports_remote_config`; keep `accepts_remote_config: true` | None. Identical wire bits and status reporting. |
| `true` | `false` | Delete `reports_remote_config`; keep `accepts_remote_config: true` | Supervisor now sets `ReportsRemoteConfig`, reports `RemoteConfigStatus`, persists status, and saves rollback snapshots. |
| `false` (or omitted) | `false` | Delete `reports_remote_config`; keep `accepts_remote_config: false` (or omit it) | None. Keep `reports_effective_config: true` for read-only visibility. |
| `false` (or omitted) | `true` | Review intent before editing | Previously nonsensical: reported status for remote configs the agent refused to accept. Either enable `accepts_remote_config: true` or drop both and rely on `reports_effective_config: true`. |

### Case 1: Remotely Managed Fleet (Most Common)

Remove `reports_remote_config: true` and leave `accepts_remote_config: true`:

```yaml
# Before (fails on v0.163.0+ and v0.166.0)
server:
  endpoint: wss://opamp.example.com/v1/opamp

capabilities:
  accepts_remote_config: true
  reports_remote_config: true
  reports_effective_config: true
  reports_health: true
  reports_own_metrics: true
  reports_heartbeat: true

agent:
  executable: /opt/otelcol/bin/otelcol-contrib
  automatic_config_rollback: true

storage:
  directory: /var/lib/otelcol/supervisor
```

```yaml
# After (valid on v0.166.0; enables both AcceptsRemoteConfig and ReportsRemoteConfig)
server:
  endpoint: wss://opamp.example.com/v1/opamp

capabilities:
  accepts_remote_config: true
  reports_effective_config: true
  reports_health: true
  reports_own_metrics: true
  reports_heartbeat: true

agent:
  executable: /opt/otelcol/bin/otelcol-contrib
  automatic_config_rollback: true

storage:
  directory: /var/lib/otelcol/supervisor
```

If you combine remote configuration with local compliance files or first-boot outage protection, the rest of your `agent::config_files` and `agent::startup_fallback_configs` blocks stay unchanged. See [How to Keep Local Compliance Settings from Being Overwritten by OpAMP](https://oneuptime.com/blog/post/2026-12-03-opamp-local-compliance-config-precedence/view) and [How to Start an OpAMP-Managed Collector When the Server Is Down on First Boot](https://oneuptime.com/blog/post/2026-12-03-opamp-collector-first-boot-outage-fallback/view) for those patterns.

### Case 2: Read-Only / GitOps-Managed Fleet

If your Collector configs come from local files (`agent::config_files`) and you only connect to an OpAMP server for inventory, effective config visibility, and health, delete `reports_remote_config: false` and keep `reports_effective_config: true`:

```yaml
# After (read-only fleet on v0.166.0)
server:
  endpoint: wss://opamp.example.com/v1/opamp

capabilities:
  accepts_remote_config: false
  reports_effective_config: true
  reports_health: true
  reports_own_metrics: false
  reports_heartbeat: true

agent:
  executable: /opt/otelcol/bin/otelcol-contrib
  config_files:
    - /etc/otelcol/collector.yaml

storage:
  directory: /var/lib/otelcol/supervisor
```

### Watch Out for Helm Charts and Config Templates

The most common `v0.166.0` failure after upgrading from `v0.163.0` to `v0.165.0` comes from templates that render a default `false` value into a Kubernetes `ConfigMap` or host file:

```gotmpl
# Dangerous Helm template: renders "reports_remote_config: false" and crashes v0.166.0
capabilities:
  accepts_remote_config: {{ .Values.supervisor.capabilities.acceptsRemoteConfig }}
  reports_remote_config: {{ .Values.supervisor.capabilities.reportsRemoteConfig | default false }}
```

Remove the `reports_remote_config` line from the template altogether rather than flipping the value to `false`.

## Safe Rollout Order for Mixed-Version Fleets

If your fleet is still running **v0.160.0 or earlier** with `reports_remote_config: true`, do not edit a shared config repository before upgrading the binary:

- **Deleting `reports_remote_config: true` while hosts still run `v0.160.0`** silently flips `ReportsRemoteConfig` to `false`. Those hosts immediately stop sending `RemoteConfigStatus`, stop updating `persistent_state.yaml`, and stop saving `last_working_remote_config.dat`.
- **Upgrading hosts directly to `v0.166.0` before removing the key** causes immediate startup crashes (`exit 1`).

Pick the rollout sequence that matches your current version and deployment pipeline:

```mermaid
flowchart TD
    S["What version is your fleet running today?"] --> V1["v0.163.0 - v0.165.0"]
    S --> V2["v0.161.0 - v0.162.0"]
    S --> V3["v0.160.0 or earlier"]

    V1 --> A1["Delete any reports_remote_config: false lines first"]
    A1 --> A2["Upgrade Supervisor binary/image to v0.166.0"]

    V2 --> B1["Delete reports_remote_config from all configs"]
    B1 --> B2["Upgrade Supervisor binary/image to v0.166.0"]

    V3 --> Q{"Can binary and config roll out atomically?"}
    Q -->|"Yes (K8s Pod/ConfigMap rev, immutable VM, Ansible)"| C1["Ship v0.166.0 + cleaned config in one rollout"]
    Q -->|"No (separate binary and config pipelines)"| D1["Step 1: Upgrade binaries to v0.161.0 or v0.162.0"]
    D1 --> D2["Step 2: Remove reports_remote_config across configs"]
    D2 --> D3["Step 3: Upgrade binaries to v0.166.0"]
```

Do **not** use `v0.163.0` to `v0.165.0` as the first stepping-stone if your configs still set `reports_remote_config: true`, because Phase 2 refuses to start with that flag enabled. `v0.161.0` and `v0.162.0` are the safe bridge releases: they already tie `ReportsRemoteConfig` to `accepts_remote_config`, while still tolerating legacy `reports_remote_config: true` configs until your config rollout finishes.

### Step 1: Audit Your Fleet Repositories

Start with a recursive search across manifests, Helm values, Ansible roles, and Terraform templates for both removed capability keys:

```bash
grep -rnE 'reports_remote_config|reports_package_statuses' ./infra ./k8s ./ansible
```

### Step 2: Classify and Clean Without Stripping Comments

Re-serializing YAML with generic parsers often reorders keys and drops comments inside Kubernetes `ConfigMap` block scalars or Jinja2 templates. The zero-dependency Python 3 script below scans `.yaml`, `.yml`, `.j2`, `.tmpl`, and `.tpl` files, flags ambiguous combinations (`reports_remote_config: true` without `accepts_remote_config: true`, or template expressions), and removes the deprecated lines in place only when you pass `--apply`:

```python
#!/usr/bin/env python3
"""Audit and optionally strip removed OpAMP Supervisor capability keys."""
import argparse
import pathlib
import re
import sys

REMOVED_KEY_RE = re.compile(
    r"^(\s*)(reports_remote_config|reports_package_statuses)\s*:\s*([^#\n]*)"
)
ACCEPTS_REMOTE_RE = re.compile(r"^\s*accepts_remote_config\s*:\s*([^#\n]*)")


def parse_bool_hint(raw: str) -> str:
    val = raw.strip().strip("\"'").lower()
    if val in ("true", "false"):
        return val
    return f"dynamic({val or 'empty'})"


def scan_file(path: pathlib.Path, apply: bool) -> list[str]:
    lines = path.read_text(encoding="utf-8").splitlines(keepends=True)

    accepts_val = "unset(default=false)"
    for line in lines:
        m = ACCEPTS_REMOTE_RE.match(line)
        if m:
            accepts_val = parse_bool_hint(m.group(1))
            break

    findings = []
    kept = []
    changed = False

    for idx, line in enumerate(lines, 1):
        m = REMOVED_KEY_RE.match(line)
        if not m:
            kept.append(line)
            continue

        key, raw_val = m.group(2), m.group(3)
        val = parse_bool_hint(raw_val)
        note = ""
        if key == "reports_remote_config":
            if val == "true" and accepts_val in ("false", "unset(default=false)"):
                note = " [REVIEW: reports_remote_config=true without accepts_remote_config=true]"
            elif val == "false" and accepts_val == "true":
                note = " [BEHAVIOR CHANGE vs <=v0.160.0: remote config status is now reported]"
            elif val.startswith("dynamic("):
                note = " [REVIEW: template/expression value]"
        findings.append(f"{path}:{idx}: {key}={val} (accepts_remote_config={accepts_val}){note}")
        changed = True

    if apply and changed:
        path.write_text("".join(kept), encoding="utf-8")

    return findings


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("root", type=pathlib.Path)
    parser.add_argument("--apply", action="store_true", help="Remove deprecated keys in place")
    args = parser.parse_args()

    all_findings = []
    for path in sorted(args.root.rglob("*")):
        if not path.is_file():
            continue
        if path.suffix.lower() not in (".yaml", ".yml", ".j2", ".tmpl", ".tpl"):
            continue
        all_findings.extend(scan_file(path, args.apply))

    for item in all_findings:
        print(item)

    if not all_findings:
        print("OK: no removed OpAMP Supervisor capability keys found.")
        return 0

    if args.apply:
        print(f"Updated {len(all_findings)} line(s). Re-run audit and validate with v0.166.0.")
        return 0
    return 1


if __name__ == "__main__":
    sys.exit(main())
```

Running it in audit mode first shows every affected file and flags configs that need a human decision:

```bash
python3 audit_opamp_configs.py ./fleet-configs
```

```text
fleet-configs/hosts/broken-old.yaml:6: reports_remote_config=true (accepts_remote_config=false) [REVIEW: reports_remote_config=true without accepts_remote_config=true]
fleet-configs/hosts/prod-gateway.yaml:6: reports_remote_config=true (accepts_remote_config=true)
fleet-configs/hosts/readonly-edge.yaml:6: reports_remote_config=false (accepts_remote_config=false)
fleet-configs/k8s/supervisor-configmap.yaml:12: reports_remote_config=true (accepts_remote_config=true)
```

Review any `[REVIEW: ...]` entries manually, then run with `--apply` and inspect `git diff`.

### Step 3: Gate CI Against the v0.166.0 Binary

In `v0.166.0`, `opampsupervisor` does not expose a `validate` subcommand (`--help` lists only `-config` and `-feature-gates`). However, because `config.Load()` runs **before** `NewSupervisor()` checks `agent::executable`, you can still catch invalid keys in CI even on runners where `otelcol-contrib` is not installed:

```bash
#!/usr/bin/env bash
set -euo pipefail

SUPERVISOR_BIN="./opampsupervisor-0.166.0"
[[ -x "$SUPERVISOR_BIN" ]] || { echo "Missing executable: $SUPERVISOR_BIN" >&2; exit 2; }

for cfg in "$@"; do
  out="$("$SUPERVISOR_BIN" --config="$cfg" 2>&1 || true)"
  if printf "%s\n" "$out" | grep -q "failed to load config:"; then
    echo "FAIL ($cfg):"
    printf "%s\n" "$out"
    exit 1
  fi
  echo "SCHEMA OK ($cfg)"
done
```

On a config that still contains `reports_remote_config`, `opampsupervisor` prints `failed to load config:` and the script exits non-zero. On a migrated config whose `agent::executable` path is absent on the CI runner, decoding succeeds and `NewSupervisor()` advances to:

```text
2026/12/03 12:45:18 failed to create supervisor: error validating config: agent: could not stat agent::executable path: stat /opt/otelcol/bin/otelcol-contrib: no such file or directory
```

Environment variable placeholders like `${env:OPAMP_TOKEN}` also decode cleanly during `config.Load()` without needing production secrets on the CI runner. Only run this check against standalone `supervisor.yaml` files (rendered Helm output or extracted ConfigMap data), and make sure you do not point it at a host where `agent::executable` and a writable `storage::directory` exist unless you also wrap it with a short `timeout` so it does not keep running.

## How to Verify the Migration End to End

After rolling out `v0.166.0` with a migrated config on a canary node, verify three things:

### 1. Clean Startup Logs

The Supervisor should start with no deprecation error and connect cleanly to the OpAMP server (shown with `telemetry::logs::encoding: console`; the default encoding is `json`):

```text
2026-12-03T12:45:32.349Z	info	supervisor	supervisor/supervisor.go:419	Supervisor starting	{"id": "01a23bf0-2dab-7ca6-a8f8-6f8c899d17d9"}
2026-12-03T12:45:32.366Z	info	supervisor	supervisor/supervisor.go:1618	No last received remote config found
2026-12-03T12:45:32.392Z	info	supervisor	supervisor/supervisor.go:1086	Connected to the OpAMP server.
```

### 2. Wire Capabilities and `RemoteConfigStatus` on the OpAMP Server

On the OpAMP server side, confirm the `AgentToServer.capabilities` bitmask and status transitions match the mode you configured.

For a **remote-managed** agent (`accepts_remote_config: true`, `reports_effective_config: true`, `reports_health: true`, `reports_own_metrics: false`, `reports_heartbeat: true`), `v0.166.0` advertises `0x3807` (including both `AcceptsRemoteConfig(0x2)` and `ReportsRemoteConfig(0x1000)`) and transitions through `APPLYING` to `APPLIED`:

```text
2026/12/03 12:45:32 AGENT=01a23bf02dab7ca6a8f86f8c899d17d9 CAPS=0x3807 [ReportsStatus(0x1), AcceptsRemoteConfig(0x2), ReportsEffectiveConfig(0x4), ReportsHealth(0x800), ReportsRemoteConfig(0x1000), ReportsHeartbeat(0x2000)]
2026/12/03 12:45:32   RemoteConfigStatus: status=RemoteConfigStatuses_UNSET hash= err=""
2026/12/03 12:45:32   RemoteConfigStatus: status=RemoteConfigStatuses_APPLYING hash=0ebd65cb1d0e4e53cba44e3770be17efb2e7cb8000f61bf553d6ea46e2a2298a err=""
2026/12/03 12:45:32   EffectiveConfig received: keys=[""(1453B)]
2026/12/03 12:45:32   RemoteConfigStatus: status=RemoteConfigStatuses_APPLIED hash=0ebd65cb1d0e4e53cba44e3770be17efb2e7cb8000f61bf553d6ea46e2a2298a err=""
2026/12/03 12:45:34   EffectiveConfig received: keys=[""(2836B)]
2026/12/03 12:45:34   Health: healthy=true last_error=""
```

For a **read-only** agent (`accepts_remote_config: false`, `reports_effective_config: true`, `reports_health: true`, `reports_own_metrics: false`, `reports_heartbeat: true`, with local `agent::config_files`), `v0.166.0` advertises `0x2805` (neither `0x2` nor `0x1000` is set, while `ReportsEffectiveConfig(0x4)` remains active) and still reports `EffectiveConfig` and `Health`:

```text
2026/12/03 12:46:35 AGENT=01a23bf135b27f0ba9afcdfb8c5a56ed CAPS=0x2805 [ReportsStatus(0x1), ReportsEffectiveConfig(0x4), ReportsHealth(0x800), ReportsHeartbeat(0x2000)]
2026/12/03 12:46:36   EffectiveConfig received: keys=[""(2836B)]
2026/12/03 12:46:36   Health: healthy=true last_error=""
```

### 3. Persisted Status and Rollback State on Disk

Inspect `storage::directory` (default `/var/lib/otelcol/supervisor` on Linux and macOS) on a remote-managed node:

```bash
ls -la /var/lib/otelcol/supervisor
cat /var/lib/otelcol/supervisor/persistent_state.yaml
```

You should see `last_remote_config_status.status: 1` (`APPLIED`), the matching hex-encoded `last_remote_config_hash`, and (when `agent::automatic_config_rollback: true`) a populated `last_working_remote_config.dat`:

```text
-rw-r--r--  1 root  root  5244 Dec  3 12:45 agent.log
-rw-------  1 root  root  1453 Dec  3 12:45 effective.yaml
-rw-------  1 root  root   309 Dec  3 12:45 last_recv_remote_config.dat
-rw-------  1 root  root   309 Dec  3 12:45 last_working_remote_config.dat
-rw-------  1 root  root   207 Dec  3 12:45 persistent_state.yaml
```

```yaml
instance_id: 01a23bf0-2dab-7ca6-a8f8-6f8c899d17d9
last_remote_config_status:
    status: 1
    last_remote_config_hash: 0ebd65cb1d0e4e53cba44e3770be17efb2e7cb8000f61bf553d6ea46e2a2298a
    error_message: ""
```

Once your canary Supervisors boot cleanly on `v0.166.0` and report `APPLIED`, your managed Collectors can keep shipping OTLP traces, metrics, and logs to your observability backend, such as [OneUptime](https://oneuptime.com/docs) over `otlp_http` (`https://oneuptime.com/otlp` with `x-oneuptime-token`), while Supervisor `healthcheck::endpoint` probes and log alerts catch any stray legacy config before you widen the rollout.

## Pre-Upgrade Checklist

Before upgrading an OpAMP Supervisor fleet to `v0.166.0`:

1. Search all host configs, Kubernetes ConfigMaps, Helm templates, and IaC modules for `reports_remote_config` and `reports_package_statuses`, including explicit `false` values and template defaults.
2. Audit any file where `reports_remote_config: true` appeared without `accepts_remote_config: true` and decide whether that host should accept remote config or stay read-only (`reports_effective_config: true`).
3. Keep `reports_effective_config` untouched unless you deliberately want to disable effective config reporting.
4. Coordinate config removal with the binary upgrade: either deploy `v0.166.0` and the cleaned config atomically, or hop through `v0.161.0` / `v0.162.0` first if config and binary pipelines are decoupled from a `<= v0.160.0` baseline.
5. Verify on a canary node that the OpAMP server sees `ReportsRemoteConfig` (`0x1000`) alongside `AcceptsRemoteConfig` (`0x0002`), receives `APPLYING` and `APPLIED` status updates, and writes `persistent_state.yaml` with `status: 1`.
