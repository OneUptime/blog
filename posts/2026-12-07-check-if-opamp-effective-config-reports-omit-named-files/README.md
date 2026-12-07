# Check If OpAMP Effective Config Reports Omit Named Config Files

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OpAMP, Configuration, Observability, SRE

Description: Detect when OpAMP Supervisor or Collector effective_config reports drop named files like raw, verify multi-file merges, and ship audit alerts to OneUptime.

You split your OpenTelemetry Collector configuration into modular named files (`10-receivers.yaml`, `20-oneuptime-exporter.yaml`, and a root pipeline file), enable `reports_raw_config: true` so your OpAMP control plane can audit unexpanded `${env:...}` references under the `raw` key, or manage a custom OpAMP agent that reports named configuration objects such as `collector.yaml` and `oneuptime.yaml`. Then you inspect `AgentToServer.effective_config.config_map` on your OpAMP server and see only a single empty-string key (`""`) with a blank `content_type` - or, for a named-key-only agent, your server never receives the agent's effective configuration at all.

When named config files vanish from OpAMP `EffectiveConfig` reports, two completely different mechanisms can be responsible:

1. **A real bug in OpAMP Supervisor `<= v0.159.0`** ([opentelemetry-collector-contrib#49902](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49902)), where the Supervisor extracted only `config_map[""]`, discarded every other named key, stripped `content_type`, and rejected reports that lacked an empty-string key. That bug was fixed in [PR #49909](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49909) and shipped in **`v0.160.0`**.
2. **Intentional single-document merging inside the Collector and Supervisor** (still true in **`v0.166.0`**), where CLI `--config` layers, local `agent.config_files`, and multi-file `AgentRemoteConfig` maps are collapsed into one `effective.yaml` and reported under `""` (plus `"raw"` when opt-in raw config reporting is enabled), alongside a subtle behavior where missing or unreadable local `agent.config_files` entries are logged and silently skipped without failing startup.

Both `cmd/opampsupervisor` and `extension/opampextension` are **alpha** components as of `v0.166.0`. Every behavior, log line, byte count, and code snippet below was verified directly against pinned upstream source code and live runs of the official **`opampsupervisor v0.159.0`**, **`opampsupervisor v0.166.0`**, and **`otelcol-contrib v0.166.0`** release binaries using a local test server built on [opamp-go v0.25.0](https://github.com/open-telemetry/opamp-go/releases/tag/v0.25.0).

---

## Release Support Timeline for Multi-File EffectiveConfig Reporting

Because the OpAMP Supervisor, the Collector's `opamp` extension, and `opamp-go` are evolving rapidly across minor releases, check your deployed versions before diagnosing missing named keys.

| Component and Release | Upstream Change | EffectiveConfig Behavior for Named Files |
| --- | --- | --- |
| `opampsupervisor <= v0.159.0` | Bug tracked in [#49902](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49902) | Stores only `config_map[""].Body` as a string; silently drops all other keys (including `"raw"`), strips `content_type`, and rejects reports that do not include `""`. |
| **`opampsupervisor v0.160.0+`** | Fixed by [PR #49909](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49909) | Stores and forwards the full `*protobufs.EffectiveConfig` map intact (all named keys and their `content_type`); falls back to `cfgState.mergedConfig` under `""` only until the agent sends its first non-empty report. |
| **`otelcol-contrib v0.161.0+`** | Added by [PR #49692](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49692) | Adds opt-in `extensions.opamp.reports_raw_config: true`, emitting both `""` (expanded YAML with `[REDACTED]` opaque fields) and `"raw"` (unexpanded YAML preserving `${env:...}` references), both with `content_type: "text/yaml"`. |
| **`opamp-go v0.24.0` / `v0.25.0`** | OpAMP spec `0.20.0` proto update | Renames `protobufs.AgentConfigFile` to `protobufs.AgentConfigObject` (adding optional `role` alongside `body` and `content_type`); adopted by `v0.166.0`. |
| **`v0.166.0` (verified release)** | Both PR `#49909` and PR `#49692` included | Supervisor forwards `"raw"` and any custom agent keys intact. To turn on `"raw"` via Supervisor in `v0.166.0`, merge a local file setting `extensions.opamp.reports_raw_config: true` after `$OPAMP_EXTENSION_CONFIG`. |
| **Post-`v0.166.0` (`main`)** | Merged in [PR #52349](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52349) (`2026-11-25`) | Adds native `agent.report_raw_config: true` to `supervisor.yaml` so the Supervisor injects `reports_raw_config: true` directly into its generated `opamp` extension template. |

---

## Under the Hood: Two Reasons Named Config Files Are Missing

### What the OpAMP Specification Says About Named Keys

In the [OpAMP specification](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md) (`Configuration Objects` and `EffectiveConfig Message`), an agent's configuration is explicitly a map of named configuration objects rather than a single blob:

```protobuf
message EffectiveConfig {
  AgentConfigMap config_map = 1;
}

message AgentConfigMap {
  map<string, AgentConfigObject> config_map = 1;
}

message AgentConfigObject {
  bytes body = 1;
  string content_type = 2;
  string role = 3;
}
```

Two rules in the specification matter directly here:

1. **The empty string (`""`) is optional.** It is valid for single-object agents or backward-compatible primary configs, but an agent is allowed to report only named keys (such as `collector.yaml` and `oneuptime.yaml`) with no `""` entry at all.
2. **Multiple keys may represent either distinct files or alternative representations.** An agent may use separate keys for separate files, or expose multiple views of the same configuration (which is exactly how `otelcol-contrib v0.161.0+` exposes expanded YAML under `""` and unexpanded YAML under `"raw"`).

### Layer 1: Supervisor Key-Stripping in `<= v0.159.0` (Issue `#49902`)

In [`cmd/opampsupervisor/supervisor/supervisor.go` at `v0.159.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.159.0/cmd/opampsupervisor/supervisor/supervisor.go) (lines 896-911 and 1687-1707), the Supervisor assumed every agent report had a single instance configuration under `""`:

```go
// opampsupervisor v0.159.0 (pre-fix): extracts ONLY config_map[""]
if message.EffectiveConfig != nil {
	span.AddEvent("Received effectiveConfig")
	if cfg, ok := message.EffectiveConfig.GetConfigMap().GetConfigMap()[""]; ok {
		s.telemetrySettings.Logger.Debug("Received effective config from agent")
		s.effectiveConfig.Store(string(cfg.Body))
		err := s.opampClient.UpdateEffectiveConfig(ctx)
		// ...
	} else {
		msg := "Got effective config message, but the instance config was not present. Ignoring effective config."
		span.SetStatus(codes.Error, msg)
		s.telemetrySettings.Logger.Error(msg)
	}
}
```

Then `createEffectiveConfigMsg()` reconstructed a brand-new map with a single empty key and no `ContentType`:

```go
// opampsupervisor v0.159.0 (pre-fix): drops every named key AND ContentType
cfg := &protobufs.EffectiveConfig{
	ConfigMap: &protobufs.AgentConfigMap{
		ConfigMap: map[string]*protobufs.AgentConfigFile{
			"": {Body: []byte(cfgStr)},
		},
	},
}
```

That produced three symptoms in production fleets:

- **Silent named-key drop:** When `otelcol-contrib v0.161.0+` sent `{ "": ..., "raw": ... }`, Supervisor `<= v0.159.0` dropped `"raw"` with **zero error logs**.
- **Metadata loss (useful fingerprint):** Even on the `""` key that survived, `ContentType: "text/yaml"` was overwritten with `""`.
- **Total report rejection:** When a spec-compliant multi-file agent reported only named keys without `""`, Supervisor `<= v0.159.0` logged `"Got effective config message, but the instance config was not present. Ignoring effective config."` and kept forwarding its own unexpanded `cfgState.mergedConfig` fallback under `""`.

[PR #49909](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49909) fixed both functions in [`supervisor.go` (`v0.166.0` lines 930-944 and 1766-1785)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go). The Supervisor now stores the complete `*protobufs.EffectiveConfig` protobuf when `len(configMap.GetConfigMap()) > 0` and returns it unchanged from `createEffectiveConfigMsg()`.

One subtle edge case remains even in **`v0.166.0`**:

- **Pre-agent fallback window:** Before the child Collector boots, connects over the local OpAMP WebSocket, and fires `NotifyConfigSnapshot`, `s.effectiveConfig.Load()` is still `nil`. During `RemoteConfigStatuses_APPLYING`, `createEffectiveConfigMsg()` falls back to `cfgState.mergedConfig` under `""` with `ContentType: ""`. If you audit a fleet during boot or if `opamp` extension fails to report back, you will see only `""` with empty `ContentType` until the agent's report arrives.

### Layer 2: Intentional Input Merging and Silent Local File Skips

Even when both Supervisor and Collector are on **`v0.166.0`**, pushing a multi-file `AgentRemoteConfig` or starting the Collector with multiple `--config` flags will **never** make those source filenames appear as keys in `EffectiveConfig`:

1. **Multi-file `AgentRemoteConfig` merging (`supervisor.go:1237-1278`):** `createRemoteConfigComposers()` collects all non-empty remote keys, sorts them lexicographically (`sort.Strings(names)`), appends `""` last so the instance config has highest precedence among remote files, and merges them with local `agent.config_files` into a single `<storage.directory>/effective.yaml`.
2. **Collector `opamp` extension reporting (`opamp_agent.go:467-508`):** [`composeEffectiveConfig()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go) always marshals the merged `confmap.Conf` under `""` (`ContentType: "text/yaml"`). Only when `reports_raw_config: true` is enabled does it add a second key named `"raw"` (`const rawConfigMapKey = "raw"`). Individual `--config=file:a.yaml` filenames are discarded once `confmap` merges them.
3. **Silent skip of missing or broken local files (`supervisor.go:1471-1481`):** Inside `composeAgentConfigFiles()`, if a local entry in `agent.config_files` cannot be read or contains invalid YAML, the Supervisor logs `"Could not read local config file"` and executes `continue`! The Collector still starts, the Supervisor still reports `RemoteConfigStatuses_APPLIED`, and that local file's settings are silently omitted from `effective.yaml` and `EffectiveConfig`.

```mermaid
flowchart TD
    RC["OpAMP Server AgentRemoteConfig (10-receivers.yaml, 20-oneuptime-exporter.yaml, empty key)"] --> MERGE["Supervisor composeAgentConfigFiles (v0.166.0)"]
    LOC["Local agent.config_files (enable-raw.yaml, policy.yaml, overrides)"] --> CHECK{"Local file readable and valid YAML?"}
    CHECK -->|"Yes"| MERGE
    CHECK -->|"No"| SKIP["Log error at supervisor.go:1473 and continue (silently omitted!)"]
    MERGE --> EFFDISK["Single merged storage/effective.yaml on disk"]
    EFFDISK --> COL["Collector otelcol-contrib v0.166.0 opamp extension"]
    COL -->|"NotifyConfigSnapshot"| EXT["composeEffectiveConfig: empty key (expanded, REDACTED) + raw key (if reports_raw_config=true)"]
    EXT --> SUPVER{"Supervisor version?"}
    SUPVER -->|"v0.159.0 or older (#49902)"| DROP["Keeps ONLY empty key body; drops raw and all named keys; strips ContentType"]
    SUPVER -->|"v0.160.0+ (PR #49909)"| PASS["Forwards full EffectiveConfig map intact (all keys + text/yaml ContentType)"]
    DROP --> SRV["OpAMP Server receives incomplete EffectiveConfig"]
    PASS --> SRV2["OpAMP Server receives complete EffectiveConfig"]
```

Notice the wire-level sequence difference between `v0.159.0` and `v0.166.0` for both `otelcol-contrib` (emitting `""` + `"raw"`) and a named-key-only agent (emitting `collector.yaml` + `oneuptime.yaml` with no `""`):

```mermaid
sequenceDiagram
    participant Agent as Managed Agent (Collector or Multi-File Agent)
    participant Sup159 as Supervisor v0.159.0
    participant Sup166 as Supervisor v0.166.0
    participant Server as OpAMP Server

    Note over Agent,Server: Case A - Collector with reports_raw_config=true
    Agent->>Sup159: EffectiveConfig keys=[empty, raw], content_type=text/yaml
    Sup159->>Server: EffectiveConfig keys=[empty], content_type=empty (raw dropped!)
    Agent->>Sup166: EffectiveConfig keys=[empty, raw], content_type=text/yaml
    Sup166->>Server: EffectiveConfig keys=[empty, raw], content_type=text/yaml

    Note over Agent,Server: Case B - Spec-compliant named-key-only agent (no empty key)
    Agent->>Sup159: EffectiveConfig keys=[collector.yaml, oneuptime.yaml]
    Note right of Sup159: Logs error at supervisor.go:909 and ignores report
    Sup159-->>Server: Server stays on fallback cfgState under empty key
    Agent->>Sup166: EffectiveConfig keys=[collector.yaml, oneuptime.yaml]
    Sup166->>Server: EffectiveConfig keys=[collector.yaml, oneuptime.yaml], content_type=text/yaml
```

### EffectiveConfig Key and ContentType Behavior Matrix

| Deployment Scenario | Keys Emitted by Agent | Keys Received by OpAMP Server | `ContentType` on `""` | Why Named Files Are Absent or Present |
| --- | --- | --- | --- | --- |
| Standalone `otelcol-contrib v0.166.0` with 3 `--config` files (`reports_raw_config: false`) | `[""]` | `[""]` | `"text/yaml"` | Collector intentionally merges `--config` inputs into one `confmap.Conf`. |
| Standalone `otelcol-contrib v0.166.0` with 3 `--config` files (`reports_raw_config: true`) | `["", "raw"]` | `["", "raw"]` | `"text/yaml"` | Both expanded (`""`) and unexpanded (`"raw"`) snapshots reach the server; CLI filenames do not. |
| `opampsupervisor v0.159.0` + `otelcol-contrib v0.166.0` (`reports_raw_config: true`) | `["", "raw"]` | `[""]` | `""` (stripped) | **Bug `#49902`**: Supervisor drops `"raw"` and strips `ContentType` with no error log. |
| `opampsupervisor v0.159.0` + named-key-only agent (no `""`) | `["collector.yaml", "oneuptime.yaml"]` | `[""]` (stale fallback) | `""` | **Bug `#49902`**: Supervisor logs error at `supervisor.go:909` and rejects the agent's report. |
| `opampsupervisor v0.166.0` during `APPLYING` (before agent reports) | None yet | `[""]` | `""` | Temporary pre-agent fallback from `cfgState.mergedConfig` (`supervisor.go:1778`). |
| `opampsupervisor v0.166.0` + `otelcol-contrib v0.166.0` (`reports_raw_config: true`) + multi-file `RemoteConfig` | `["", "raw"]` | `["", "raw"]` | `"text/yaml"` | **Fixed (PR `#49909`)**: `"raw"` and `ContentType` survive; remote file names were merged into `effective.yaml`. |
| `opampsupervisor v0.166.0` + named-key-only agent (no `""`) | `["collector.yaml", "oneuptime.yaml"]` | `["collector.yaml", "oneuptime.yaml"]` | n/a (no `""` key) | **Fixed (PR `#49909`)**: Full map forwarded intact with `ContentType: "text/yaml"`. |

---

## Live Verification: Reproducing Omissions on `v0.159.0` vs `v0.166.0`

To prove every row of that matrix without guesswork, we ran five live experiments against a local `opamp-go v0.25.0` WebSocket capture server using the official Darwin ARM64 binaries of `otelcol-contrib v0.166.0`, `opampsupervisor v0.159.0`, and `opampsupervisor v0.166.0`.

In all supervised runs, the server pushed a three-file `AgentRemoteConfig`:

- `10-receivers.yaml`: OTLP gRPC receiver on `127.0.0.1:19417`
- `20-oneuptime-exporter.yaml`: `otlp_http/oneuptime` exporter pointing to `https://oneuptime.com/otlp` with `headers: { x-oneuptime-token: "${env:ONEUPTIME_TOKEN}" }`
- `""`: `batch` processor (`send_batch_size: 512`) and `service.pipelines.logs`

### Key Finding 1: How `""` vs `"raw"` Serialize Opaque OneUptime Headers

In Experiment 1 (standalone `otelcol-contrib v0.166.0` launched with `--config=file:base.yaml --config=file:processors.yaml --config=file:oneuptime.yaml` and `reports_raw_config: true`), the server received two keys:

```text
msg#1 status=RemoteConfigStatuses_UNSET keys=["" "raw"]
  key=""    -> content_type="text/yaml" role="" bytes=2990
  key="raw" -> content_type="text/yaml" role="" bytes=827
```

Look closely at how `otlp_http/oneuptime` headers serialized in the two keys:

```yaml
# Inside config_map[""] (expanded, 2990 bytes - defaults populated, opaque list format):
exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      - name: x-oneuptime-token
        value: '[REDACTED]'

# Inside config_map["raw"] (unexpanded, 827 bytes - exact authored syntax preserved):
exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}
```

That format difference matters when writing a server-side config auditor: in `v0.166.0`, `otlp_http` headers appear as a YAML mapping in authored files and `"raw"`, but marshal as a sequence of `{name, value: '[REDACTED]'}` objects inside `""`.

### Key Finding 2: Side-by-Side `opampsupervisor v0.159.0` vs `v0.166.0`

Using the exact same `otelcol-contrib v0.166.0` binary, the exact same multi-file `AgentRemoteConfig`, and a local `enable-raw.yaml` placed after `$OPAMP_EXTENSION_CONFIG`, the wire captures diverged immediately:

```text
# Experiment 2: opampsupervisor v0.159.0 (PRE-FIX #49902)
msg#1 status=RemoteConfigStatuses_UNSET  keys=[""]       key="" -> content_type="" bytes=0
msg#2 status=                            keys=[""]       key="" -> content_type="" bytes=1662
msg#4 status=                            keys=[""]       key="" -> content_type="" bytes=3597
# effective.yaml on disk: 1662 bytes (reports_raw_config: true IS present)
# Result: "raw" was silently dropped, ContentType was stripped to "", zero error logs!

# Experiment 3: opampsupervisor v0.166.0 (POST-FIX PR #49909)
msg#1 status=RemoteConfigStatuses_UNSET    keys=[]
msg#2 status=RemoteConfigStatuses_APPLYING keys=[""]          key="" -> content_type="" bytes=1662
msg#3 status=RemoteConfigStatuses_APPLIED  keys=[]
msg#5 status=                              keys=["" "raw"]    key="" -> content_type="text/yaml" bytes=3597
                                                              key="raw" -> content_type="text/yaml" bytes=1662
```

Notice two bonus details captured live:

1. In `v0.159.0`, `msg#1` emitted a zero-byte `""` entry on connect, and even after the Collector reported its 3597-byte expanded YAML (`msg#4`), `content_type` remained `""`.
2. In `v0.166.0`, `msg#2` shows the brief fallback window (`1662` bytes matching `effective.yaml`, `content_type=""`) while the Collector is starting, followed by `msg#5` where both `""` (`3597` bytes) and `"raw"` (`1662` bytes) arrive with `content_type="text/yaml"`.

### Key Finding 3: Named-Key-Only Agent and Missing Local Policy Files

| Live Experiment | Supervisor Version | Agent / Local Setup | Observed OpAMP Server Keys | Observed Supervisor Log / Outcome |
| --- | --- | --- | --- | --- |
| **EXP 1** | None (standalone) | `otelcol-contrib v0.166.0` with 3 `--config` files + `reports_raw_config: true` | `["", "raw"]` (`text/yaml`) | All 3 `--config` files merged; `x-oneuptime-token` `[REDACTED]` in `""`, `${env:ONEUPTIME_TOKEN}` in `"raw"`. |
| **EXP 2** | `v0.159.0` | `otelcol-contrib v0.166.0` + `enable-raw.yaml` + 3-file `RemoteConfig` | `[""]` (`content_type=""`) | `"raw"` silently dropped and `content_type` stripped; zero errors logged. |
| **EXP 3** | `v0.166.0` | Same as EXP 2 | `["", "raw"]` (`text/yaml`) | Both keys preserved after `APPLYING` fallback; 3 remote files merged into `effective.yaml`. |
| **EXP 4A** | `v0.159.0` | Named-key-only agent (`collector.yaml`, `oneuptime.yaml`, no `""`) | `[""]` (`1344` bytes fallback only) | Error at `supervisor.go:909`: `"Got effective config message, but the instance config was not present. Ignoring effective config."` |
| **EXP 4B** | `v0.166.0` | Same named-key-only agent | `["collector.yaml", "oneuptime.yaml"]` (`80` and `75` bytes, `text/yaml`) | Forwarded cleanly with no `""` key. |
| **EXP 5** | `v0.166.0` | `missing-policy.yaml` + post-`$REMOTE_CONFIG` `local-override.yaml` (`send_batch_size: 2048`) | `["", "raw"]` (`text/yaml`) | Error at `supervisor.go:1473`: `"Could not read local config file"`, yet status reported `APPLIED`; `send_batch_size` silently overridden from `512` to `2048`. |

---

## Diagnostic Workflow: Pinpointing Why Named Files Are Omitted

Use this decision tree whenever your OpAMP server reports fewer keys or settings than expected:

```mermaid
flowchart TD
    START["Inspect EffectiveConfig.ConfigMap on OpAMP Server"] --> EMPTY{"Is config_map empty or missing expected named keys?"}
    EMPTY -->|"No - all expected named keys present"| SEM["Run semantic YAML diff for merged remote/local files"]
    EMPTY -->|"Yes"| CT{"Only empty key present with blank ContentType?"}
    CT -->|"Yes"| VER["Check Supervisor binary version (go version -m opampsupervisor)"]
    VER -->|"v0.159.0 or older"| BUG["Hit issue #49902: upgrade Supervisor to v0.160.0+ (v0.166.0+ recommended)"]
    VER -->|"v0.160.0 or newer"| WAIT["Check if agent is still booting (APPLYING fallback) or failed to send EffectiveConfig"]
    CT -->|"No - non-blank ContentType or empty map"| KEYTYPE{"What is missing?"}
    KEYTYPE -->|"Map is empty"| CAPCHK["Verify capabilities.reports_effective_config: true and check agent startup logs"]
    KEYTYPE -->|"raw key"| RAWCHK["Verify otelcol v0.161.0+ and reports_raw_config: true in effective.yaml"]
    KEYTYPE -->|"RemoteConfig or local filename"| MERGECHK["Expected for Collector: files merge into empty key - verify settings via semantic YAML diff"]
    MERGECHK --> SEM
    SEM --> MISS{"Settings missing or different in empty key?"}
    MISS -->|"Missing"| LOCERR["Check Supervisor logs for supervisor.go:1473 unreadable local agent.config_files or stale effective.yaml"]
    MISS -->|"Different value"| PREC["Check agent.config_files ordering after $REMOTE_CONFIG for local precedence overrides"]
    MISS -->|"All match"| OK["Healthy: no silent omissions"]
```

### Host-Side Pre-Flight and Live Check Script

Because `opampsupervisor` does not expose a `--version` CLI flag, inspecting the binary's embedded Go module metadata (`go version -m`) is the fastest way to verify whether a host is running a pre-`v0.160.0` binary affected by `#49902`.

The script below works on Linux and stock macOS (Bash 3.2+ with zero third-party Python packages; it uses only Python's standard library). Save it as `check-opamp-effective-config-omissions.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Check an OpAMP Supervisor host for named-file effective config omissions:
#   1. Supervisor binary version (< v0.160.0 hits issue #49902 and drops named keys + ContentType)
#   2. Collector binary version (< v0.161.0 lacks reports_raw_config from PR #49692)
#   3. Missing/unreadable local agent.config_files (silently skipped at supervisor.go:1473)
#   4. Whether reports_raw_config landed in storage/effective.yaml and local overrides follow $REMOTE_CONFIG

SUPERVISOR_CFG="${1:-/etc/otelcol/supervisor.yaml}"
SUPERVISOR_BIN="${2:-$(command -v opampsupervisor || true)}"

FAILURES=0
WARNINGS=0

fail() {
  printf '[FAIL] %s\n' "$1"
  FAILURES=$((FAILURES + 1))
}

warn() {
  printf '[WARN] %s\n' "$1"
  WARNINGS=$((WARNINGS + 1))
}

pass() {
  printf '[PASS] %s\n' "$1"
}

semver_ge() {
  # Compare two vX.Y.Z strings (returns 0 if $1 >= $2)
  local a b a_maj a_min a_pat b_maj b_min b_pat
  a="${1#v}"
  a="${a%%+*}"
  a="${a%%-*}"
  b="${2#v}"
  b="${b%%+*}"
  b="${b%%-*}"
  IFS='.' read -r a_maj a_min a_pat <<EOF
$a
EOF
  IFS='.' read -r b_maj b_min b_pat <<EOF
$b
EOF
  a_maj=$((10#${a_maj:-0})); a_min=$((10#${a_min:-0})); a_pat=$((10#${a_pat:-0}))
  b_maj=$((10#${b_maj:-0})); b_min=$((10#${b_min:-0})); b_pat=$((10#${b_pat:-0}))
  if [ "$a_maj" -ne "$b_maj" ]; then
    [ "$a_maj" -gt "$b_maj" ]
    return
  fi
  if [ "$a_min" -ne "$b_min" ]; then
    [ "$a_min" -gt "$b_min" ]
    return
  fi
  [ "$a_pat" -ge "$b_pat" ]
}

if [ ! -r "$SUPERVISOR_CFG" ]; then
  echo "Usage: $0 <supervisor.yaml> [opampsupervisor-binary]" >&2
  echo "Cannot read Supervisor config: $SUPERVISOR_CFG" >&2
  exit 1
fi

printf '=== 1. OpAMP Supervisor binary check (PR #49909 / issue #49902) ===\n'
if [ -n "$SUPERVISOR_BIN" ] && [ -x "$SUPERVISOR_BIN" ]; then
  if command -v go >/dev/null 2>&1; then
    SUP_VER="$(go version -m "$SUPERVISOR_BIN" 2>/dev/null | awk '$1=="mod" && $2 ~ /cmd\/opampsupervisor$/ {print $3; exit}')"
    if [ -n "$SUP_VER" ] && printf '%s' "$SUP_VER" | grep -qE '^v?[0-9]+\.[0-9]+\.[0-9]+'; then
      if semver_ge "$SUP_VER" "v0.160.0"; then
        pass "opampsupervisor version $SUP_VER >= v0.160.0 (forwards full EffectiveConfig map and ContentType)"
      else
        fail "opampsupervisor version $SUP_VER < v0.160.0 (affected by #49902: drops all named keys except \"\" and strips ContentType)"
      fi
    elif [ -n "$SUP_VER" ]; then
      warn "opampsupervisor module version '$SUP_VER' is not a release semver (e.g., local build); verify PR #49909 is included"
    else
      warn "Could not parse opampsupervisor module version from $SUPERVISOR_BIN"
    fi
  else
    warn "go binary not found; cannot inspect embedded module version via 'go version -m $SUPERVISOR_BIN'"
  fi
else
  warn "opampsupervisor binary not provided or not executable ($SUPERVISOR_BIN)"
fi

printf '\n=== 2. Supervisor YAML & local agent.config_files audit ===\n'
if ! command -v python3 >/dev/null 2>&1; then
  fail "python3 is required to inspect $SUPERVISOR_CFG"
  exit 1
fi

PARSED_ENV="$(python3 - "$SUPERVISOR_CFG" <<'PY'
import sys

cfg_path = sys.argv[1]
with open(cfg_path, "r", encoding="utf-8") as fh:
    raw_lines = fh.readlines()

def strip_comment(s):
    in_sq = in_dq = False
    for i, ch in enumerate(s):
        if ch == "'" and not in_dq:
            in_sq = not in_sq
        elif ch == '"' and not in_sq:
            in_dq = not in_dq
        elif ch == "#" and not in_sq and not in_dq and (i == 0 or s[i - 1].isspace()):
            return s[:i].rstrip()
    return s.rstrip()

def unquote(v):
    v = v.strip()
    if len(v) >= 2 and ((v[0] == '"' and v[-1] == '"') or (v[0] == "'" and v[-1] == "'")):
        return v[1:-1]
    return v

section = ""
in_config_files = False
cfg_indent = -1
reports_eff = "true"
storage_dir = "/var/lib/otelcol/supervisor"
agent_bin = ""
report_raw = "false"
cfg_files = []

for raw in raw_lines:
    line = strip_comment(raw)
    if not line.strip():
        continue
    indent = len(line) - len(line.lstrip(" "))
    stripped = line.strip()

    if indent == 0 and stripped.endswith(":"):
        section = stripped[:-1].strip()
        in_config_files = False
        continue

    if in_config_files:
        is_seq_item = stripped == "-" or stripped.startswith("- ") or stripped.startswith("-\t")
        if indent >= cfg_indent and is_seq_item:
            item = unquote(stripped[1:].strip())
            if item:
                cfg_files.append(item)
            continue
        if indent <= cfg_indent:
            in_config_files = False

    if ":" in stripped and not stripped.startswith("-"):
        key, val = stripped.split(":", 1)
        key = key.strip()
        val = val.strip()
        if section == "capabilities" and key == "reports_effective_config":
            reports_eff = unquote(val).lower()
        elif section == "storage" and key == "directory":
            storage_dir = unquote(val)
        elif section == "agent" and key == "executable":
            agent_bin = unquote(val)
        elif section == "agent" and key == "report_raw_config":
            report_raw = unquote(val).lower()
        elif section == "agent" and key == "config_files":
            if val.startswith("[") and val.endswith("]"):
                inner = val[1:-1].strip()
                if inner:
                    for part in inner.split(","):
                        item = unquote(part)
                        if item:
                            cfg_files.append(item)
            else:
                in_config_files = True
                cfg_indent = indent

print(f"REPORTS_EFF={reports_eff}")
print(f"STORAGE_DIR={storage_dir}")
print(f"AGENT_BIN={agent_bin}")
print(f"REPORT_RAW={report_raw}")
for item in cfg_files:
    print(f"CFG_FILE={item}")
PY
)"

REPORTS_EFF="true"
STORAGE_DIR=""
AGENT_BIN=""
REPORT_RAW="false"
SEEN_REMOTE=0

while IFS= read -r line; do
  case "$line" in
    REPORTS_EFF=*) REPORTS_EFF="${line#REPORTS_EFF=}" ;;
    STORAGE_DIR=*) STORAGE_DIR="${line#STORAGE_DIR=}" ;;
    AGENT_BIN=*) AGENT_BIN="${line#AGENT_BIN=}" ;;
    REPORT_RAW=*) REPORT_RAW="${line#REPORT_RAW=}" ;;
    CFG_FILE=*)
      entry="${line#CFG_FILE=}"
      case "$entry" in
        "\$REMOTE_CONFIG")
          SEEN_REMOTE=1
          ;;
        \$*)
          ;;
        *)
          clean_path="${entry#file:}"
          if [ ! -r "$clean_path" ]; then
            fail "Local agent.config_files entry is missing or unreadable: $clean_path (Supervisor silently skips it at supervisor.go:1473)"
          else
            pass "Local agent.config_files entry is readable: $clean_path"
          fi
          if [ "$SEEN_REMOTE" -eq 1 ]; then
            warn "Local file appears AFTER \$REMOTE_CONFIG and can override remote named files: $clean_path"
          fi
          ;;
      esac
      ;;
  esac
done <<EOF
$PARSED_ENV
EOF

if [ "$REPORTS_EFF" = "true" ]; then
  pass "capabilities.reports_effective_config is enabled"
else
  fail "capabilities.reports_effective_config is disabled; EffectiveConfig will not be forwarded"
fi

if [ "$REPORT_RAW" = "true" ]; then
  pass "agent.report_raw_config is set (requires Supervisor commit >= PR #52349 / post-v0.166.0)"
fi

printf '\n=== 3. Managed Collector binary check (PR #49692 raw key support) ===\n'
if [ -n "$AGENT_BIN" ] && [ -x "$AGENT_BIN" ]; then
  COL_VER="$("$AGENT_BIN" --version 2>/dev/null | awk '{print $NF; exit}' || true)"
  if [ -n "$COL_VER" ] && printf '%s' "$COL_VER" | grep -qE '^v?[0-9]+\.[0-9]+\.[0-9]+'; then
    if semver_ge "$COL_VER" "v0.161.0"; then
      pass "Collector binary version $COL_VER >= v0.161.0 (supports opamp.reports_raw_config \"raw\" key)"
    else
      warn "Collector binary version $COL_VER < v0.161.0 (emits only \"\" key; lacks reports_raw_config)"
    fi
  else
    warn "Could not parse Collector version from $AGENT_BIN (custom or non-otelcol OpAMP agent)"
  fi
else
  warn "agent.executable not found or not executable: $AGENT_BIN"
fi

printf '\n=== 4. Storage directory effective.yaml check ===\n'
if [ -n "$STORAGE_DIR" ] && [ -r "$STORAGE_DIR/effective.yaml" ]; then
  if grep -qE '^[[:space:]]*reports_raw_config:[[:space:]]*true([[:space:]]*(#.*)?)?$' "$STORAGE_DIR/effective.yaml"; then
    pass "effective.yaml enables extensions.opamp.reports_raw_config: true (\"raw\" key expected on OpAMP server)"
  else
    warn "effective.yaml does not set reports_raw_config: true (Collector will emit only \"\" key)"
  fi
else
  warn "No readable effective.yaml found in storage.directory ($STORAGE_DIR)"
fi

printf '\n=== Summary: %d failure(s), %d warning(s) ===\n' "$FAILURES" "$WARNINGS"
if [ "$FAILURES" -gt 0 ]; then
  exit 1
fi
if [ "$WARNINGS" -gt 0 ]; then
  exit 2
fi
exit 0
```

Running this script against our live `v0.159.0` host immediately flags the Supervisor bug (`EXIT=1`), while running it against our `v0.166.0` host with a missing policy file catches both the silent skip and the post-`$REMOTE_CONFIG` override:

```text
# On v0.159.0 host:
=== 1. OpAMP Supervisor binary check (PR #49909 / issue #49902) ===
[FAIL] opampsupervisor version v0.159.0+dirty < v0.160.0 (affected by #49902: drops all named keys except "" and strips ContentType)
...
=== Summary: 1 failure(s), 0 warning(s) ===

# On v0.166.0 host with missing local policy + post-remote override:
=== 1. OpAMP Supervisor binary check (PR #49909 / issue #49902) ===
[PASS] opampsupervisor version v0.166.0+dirty >= v0.160.0 (forwards full EffectiveConfig map and ContentType)
=== 2. Supervisor YAML & local agent.config_files audit ===
[PASS] Local agent.config_files entry is readable: /etc/otelcol/enable-raw.yaml
[FAIL] Local agent.config_files entry is missing or unreadable: /etc/otelcol/missing-policy.yaml (Supervisor silently skips it at supervisor.go:1473)
[PASS] Local agent.config_files entry is readable: /etc/otelcol/local-override.yaml
[WARN] Local file appears AFTER $REMOTE_CONFIG and can override remote named files: /etc/otelcol/local-override.yaml
```

---

## Configuration Fixes: Preserving Named Keys on `v0.166.0` and Beyond

### 1. Upgrade `opampsupervisor` to `>= v0.160.0` (Recommended: `v0.166.0+`)

No configuration flag can work around `#49902` on Supervisor `<= v0.159.0`. Upgrade the Supervisor binary to at least `v0.160.0` (preferably `v0.166.0` or later to pick up crash log capture and validation fixes as well).

### 2. Enable the `"raw"` Named Key Today on `v0.166.0`

In **`v0.166.0`**, the Collector's `opamp` extension already supports `reports_raw_config: true`, and `opampsupervisor v0.166.0` already forwards `"raw"` intact, **but `supervisor.yaml` does not yet have the `agent.report_raw_config` shortcut** (that landed on `main` in [PR #52349](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52349) one day after `v0.166.0` was tagged).

To enable `"raw"` right now on `v0.166.0`, place a small local overlay file **after `$OPAMP_EXTENSION_CONFIG`** in `agent.config_files`:

```yaml
# /etc/otelcol/enable-raw.yaml
extensions:
  opamp:
    reports_raw_config: true
```

```yaml
# /etc/otelcol/supervisor.yaml (verified on opampsupervisor v0.166.0)
server:
  endpoint: wss://opamp.internal.example/v1/opamp

capabilities:
  accepts_remote_config: true
  reports_effective_config: true
  reports_health: true

storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /usr/local/bin/otelcol-contrib
  validate_config: true
  automatic_config_rollback: true
  config_apply_timeout: 15s
  config_files:
    - "$OWN_TELEMETRY_CONFIG"
    - "$OPAMP_EXTENSION_CONFIG"
    - "/etc/otelcol/enable-raw.yaml"
    - "$REMOTE_CONFIG"
```

Once your fleet moves to a Supervisor release containing [PR #52349](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52349), you can drop `/etc/otelcol/enable-raw.yaml` and set `agent.report_raw_config: true` directly in `supervisor.yaml`.

> **Security note on `reports_raw_config: true`:** As documented in [`extension/opampextension/README.md`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/README.md), provider expressions like `x-oneuptime-token: "${env:ONEUPTIME_TOKEN}"` stay unexpanded in `"raw"` and are not leaked, while fields typed with `configopaque.String` are redacted. However, any plaintext secret typed directly into a non-opaque field in your YAML will be sent as-is in `"raw"`. Always reference credentials via `${env:...}` or a secrets provider, and only enable `reports_raw_config` if your OpAMP server is trusted to hold authored configs.

### 3. Validate Multi-File Collector Configs Before Pushing

Before publishing modular remote config files (`10-receivers.yaml`, `20-oneuptime-exporter.yaml`, `""`) to an OpAMP fleet, run `otelcol-contrib validate` across the exact set of files in merge order (lexicographical non-empty keys first, `""` last):

```bash
ONEUPTIME_TOKEN=validation-placeholder \
otelcol-contrib validate \
  --config=file:10-receivers.yaml \
  --config=file:20-oneuptime-exporter.yaml \
  --config=file:root-pipelines.yaml
```

---

## Server-Side Auditing and Shipping Drift Alerts to OneUptime

Checking individual hosts works during an incident, but across hundreds of Collectors you need continuous **server-side auditing** inside your OpAMP control plane. A naive check that only verifies `_, ok := configMap["10-receivers.yaml"]` will false-alarm on every healthy OpenTelemetry Collector (because the Collector merges remote files into `""`), while a check that ignores missing named keys will miss `#49902` regressions on unupgraded `v0.159.0` Supervisors.

The clean solution is a two-stage server-side auditor that checks **both structural key preservation** (for keys expected literally, like `"raw"` or a multi-file agent's `"collector.yaml"`) **and semantic YAML survival** inside `""` (handling `[REDACTED]` opaque values, `otlp_http` list-of-headers serialization, and `${env:...}` references), then ships structured audit events over OTLP/HTTP JSON to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry):

```mermaid
flowchart LR
    AGENT["OpAMP Agent / Supervisor"] -->|"AgentToServer.EffectiveConfig"| HOOK["OpAMP Server OnMessage Hook"]
    HOOK --> AUDIT["opampaudit.AuditEffectiveConfig"]
    EXP["Expected Named Keys + Multi-File RemoteConfig + Local Policy Manifests"] --> AUDIT
    AUDIT --> KEYS["Stage 1: Key Presence + ContentType Fingerprint (detects pre-v0.160.0 #49902)"]
    AUDIT --> SEM["Stage 2: Semantic YAML Diff against empty key + raw key (handles REDACTED headers)"]
    KEYS --> VERDICT["AuditReport (per-file AuditStatus)"]
    SEM --> VERDICT
    VERDICT -->|"HasOmissions or HasOverrides"| SHIP["OneUptimeAuditShipper (OTLP/HTTP JSON)"]
    SHIP -->|"POST /otlp/v1/logs + x-oneuptime-token"| OU["OneUptime Logs and Alerts"]
```

### Audit Classification Codes and Operator Actions

| Audit Status | Meaning | Typical Root Cause | Recommended Action |
| --- | --- | --- | --- |
| `MATCHED_BY_KEY` | Expected named key exists directly in `EffectiveConfig.ConfigMap` with non-empty body. | Healthy `"raw"` key on `v0.160.0+` Supervisor + `v0.161.0+` Collector, or multi-file custom agent. | No action required. |
| `MERGED_INTO_UNNAMED_KEY` | Named input file is not a literal key, and every component/setting it declared survived in `""` (accounting for `[REDACTED]` opaque fields). | Normal Collector / Supervisor merge of multi-file `AgentRemoteConfig` or local `agent.config_files`. | Expected for OpenTelemetry Collectors; treat as healthy. |
| `OMITTED_NAMED_KEY` | Expected literal key (such as `"raw"` or `"collector.yaml"`) is missing from `EffectiveConfig.ConfigMap`. | Supervisor `<= v0.159.0` (`#49902`, especially when `SuspectedPreV0160Supervisor=true`), pre-agent fallback window, or `reports_raw_config` disabled. | Check `empty_key_content_type`; upgrade Supervisor to `>= v0.160.0` or verify `enable-raw.yaml` in `effective.yaml`. |
| `OMITTED_FROM_EFFECTIVE_CONFIG` | Named input file is absent both as a key and semantically from `""`. | Unreadable/invalid local `agent.config_files` silently skipped at `supervisor.go:1473`, or stale `effective.yaml`. | Inspect host Supervisor logs for `Could not read local config file` and verify disk permissions. |
| `OVERRIDDEN_BY_PRECEDENCE` | Settings from the named input file exist in `""` with different values. | A local file listed after `$REMOTE_CONFIG` (or a lexicographically later remote file / `""`) overrode the setting. | Verify intentional compliance precedence or adjust `agent.config_files` order. |

### Go Auditor and OneUptime OTLP Log Shipper (`opampaudit`)

Save the following tested package (built against `github.com/open-telemetry/opamp-go@v0.25.0` and `go.yaml.in/yaml/v3`) as `pkg/opampaudit/audit.go`:

```go
package opampaudit

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"reflect"
	"sort"
	"strconv"
	"strings"
	"time"

	"github.com/open-telemetry/opamp-go/protobufs"
	"go.yaml.in/yaml/v3"
)

// AuditStatus classifies how an expected named config file appears in an
// OpAMP EffectiveConfig report.
type AuditStatus string

const (
	StatusMatchedByKey         AuditStatus = "MATCHED_BY_KEY"
	StatusMergedIntoUnnamedKey AuditStatus = "MERGED_INTO_UNNAMED_KEY"
	StatusOmittedNamedKey      AuditStatus = "OMITTED_NAMED_KEY"
	StatusOmittedFromEffective AuditStatus = "OMITTED_FROM_EFFECTIVE_CONFIG"
	StatusOverriddenPrecedence AuditStatus = "OVERRIDDEN_BY_PRECEDENCE"
)

// AuditRequest describes what the OpAMP control plane expects to see in an
// agent's EffectiveConfig report.
type AuditRequest struct {
	InstanceUID      string
	RemoteConfigHash string
	// ExpectedNamedKeys are config_map keys that must appear directly in
	// EffectiveConfig.ConfigMap.ConfigMap (for example, "raw" when
	// reports_raw_config is enabled, or "collector.yaml" for multi-file agents).
	ExpectedNamedKeys []string
	// ExpectedMergedFiles maps logical file names (from multi-file
	// AgentRemoteConfig or local compliance manifests) to their YAML bodies.
	// When an agent merges inputs into config_map[""], every declared key/value
	// in these files is checked semantically against config_map[""].
	ExpectedMergedFiles map[string][]byte
	EffectiveConfig     *protobufs.EffectiveConfig
	ObservedAt          time.Time
}

// PathMismatch records a single YAML path that was omitted or overridden.
type PathMismatch struct {
	Path     string `json:"path"`
	Expected string `json:"expected"`
	Actual   string `json:"actual"`
}

// FileAuditResult captures the audit verdict for one expected named file.
type FileAuditResult struct {
	FileName     string         `json:"file_name"`
	Status       AuditStatus    `json:"status"`
	ContentType  string         `json:"content_type,omitempty"`
	MissingPaths []string       `json:"missing_paths,omitempty"`
	Overrides    []PathMismatch `json:"overrides,omitempty"`
	Detail       string         `json:"detail"`
}

// AuditReport summarizes an EffectiveConfig inspection for one OpAMP agent.
type AuditReport struct {
	InstanceUID                 string            `json:"instance_uid"`
	RemoteConfigHash            string            `json:"remote_config_hash,omitempty"`
	ObservedAt                  time.Time         `json:"observed_at"`
	ReportedKeys                []string          `json:"reported_keys"`
	EmptyKeyContentType         string            `json:"empty_key_content_type,omitempty"`
	SuspectedPreV0160Supervisor bool              `json:"suspected_pre_v0_160_supervisor"`
	HasOmissions                bool              `json:"has_omissions"`
	HasOverrides                bool              `json:"has_overrides"`
	Results                     []FileAuditResult `json:"results"`
}

// AuditEffectiveConfig verifies both key-level preservation and semantic merge
// survival for named config files in an OpAMP EffectiveConfig message.
func AuditEffectiveConfig(req AuditRequest) AuditReport {
	observedAt := req.ObservedAt
	if observedAt.IsZero() {
		observedAt = time.Now().UTC()
	}

	report := AuditReport{
		InstanceUID:      req.InstanceUID,
		RemoteConfigHash: req.RemoteConfigHash,
		ObservedAt:       observedAt,
		ReportedKeys:     []string{},
		Results:          []FileAuditResult{},
	}

	cm := req.EffectiveConfig.GetConfigMap().GetConfigMap()
	for k := range cm {
		report.ReportedKeys = append(report.ReportedKeys, k)
	}
	sort.Strings(report.ReportedKeys)

	emptyObj, hasEmpty := cm[""]
	if hasEmpty && emptyObj != nil {
		report.EmptyKeyContentType = emptyObj.GetContentType()
	}

	// Fingerprint: Supervisor <= v0.159.0 rebuilds EffectiveConfig with only ""
	// and strips ContentType (leaving it empty). Supervisor >= v0.160.0 also
	// emits "" with empty ContentType during the brief pre-agent fallback window.
	onlyEmptyWithNoContentType := len(cm) == 1 && hasEmpty && report.EmptyKeyContentType == ""

	// 1. Check keys expected to appear literally in EffectiveConfig.ConfigMap.
	expectedNamed := append([]string(nil), req.ExpectedNamedKeys...)
	sort.Strings(expectedNamed)
	for _, key := range expectedNamed {
		obj, ok := cm[key]
		if ok && obj != nil && len(obj.GetBody()) > 0 {
			report.Results = append(report.Results, FileAuditResult{
				FileName:    key,
				Status:      StatusMatchedByKey,
				ContentType: obj.GetContentType(),
				Detail:      fmt.Sprintf("named key %q present (%d bytes)", key, len(obj.GetBody())),
			})
			continue
		}

		report.HasOmissions = true
		detail := fmt.Sprintf("expected named key %q missing from effective_config.config_map (reported keys: %q)", key, report.ReportedKeys)
		if onlyEmptyWithNoContentType {
			report.SuspectedPreV0160Supervisor = true
			detail += "; only unnamed key with empty content_type detected (pre-v0.160.0 Supervisor stripping or pre-agent fallback)"
		}
		report.Results = append(report.Results, FileAuditResult{
			FileName: key,
			Status:   StatusOmittedNamedKey,
			Detail:   detail,
		})
	}

	// 2. Parse merged unnamed YAML ("") and optional raw YAML ("raw") once.
	var emptyDoc map[string]any
	if hasEmpty && emptyObj != nil && len(emptyObj.GetBody()) > 0 {
		_ = yaml.Unmarshal(emptyObj.GetBody(), &emptyDoc)
	}
	var rawDoc map[string]any
	if rawObj, ok := cm["raw"]; ok && rawObj != nil && len(rawObj.GetBody()) > 0 {
		_ = yaml.Unmarshal(rawObj.GetBody(), &rawDoc)
	}

	// 3. Check named input files expected to survive either by key or via merge.
	mergedNames := make([]string, 0, len(req.ExpectedMergedFiles))
	for name := range req.ExpectedMergedFiles {
		mergedNames = append(mergedNames, name)
	}
	sort.Strings(mergedNames)

	for _, name := range mergedNames {
		expectedBytes := req.ExpectedMergedFiles[name]
		if obj, ok := cm[name]; ok && obj != nil && len(obj.GetBody()) > 0 && name != "" {
			report.Results = append(report.Results, FileAuditResult{
				FileName:    name,
				Status:      StatusMatchedByKey,
				ContentType: obj.GetContentType(),
				Detail:      fmt.Sprintf("named file %q reported directly as config_map key", name),
			})
			continue
		}

		if emptyDoc == nil {
			report.HasOmissions = true
			report.Results = append(report.Results, FileAuditResult{
				FileName: name,
				Status:   StatusOmittedFromEffective,
				Detail:   "unnamed effective config body is empty or unparseable YAML",
			})
			continue
		}

		var expectedDoc map[string]any
		if err := yaml.Unmarshal(expectedBytes, &expectedDoc); err != nil {
			report.HasOmissions = true
			report.Results = append(report.Results, FileAuditResult{
				FileName: name,
				Status:   StatusOmittedFromEffective,
				Detail:   fmt.Sprintf("could not parse expected YAML for %q: %v", name, err),
			})
			continue
		}

		missing, overrides := diffExpectedIntoMerged("", expectedDoc, emptyDoc, rawDoc)
		sort.Strings(missing)
		sort.Slice(overrides, func(i, j int) bool { return overrides[i].Path < overrides[j].Path })

		switch {
		case len(missing) > 0:
			report.HasOmissions = true
			report.Results = append(report.Results, FileAuditResult{
				FileName:     name,
				Status:       StatusOmittedFromEffective,
				ContentType:  report.EmptyKeyContentType,
				MissingPaths: missing,
				Overrides:    overrides,
				Detail:       fmt.Sprintf("%d expected path(s) missing from merged effective config", len(missing)),
			})
		case len(overrides) > 0:
			report.HasOverrides = true
			report.Results = append(report.Results, FileAuditResult{
				FileName:    name,
				Status:      StatusOverriddenPrecedence,
				ContentType: report.EmptyKeyContentType,
				Overrides:   overrides,
				Detail:      fmt.Sprintf("%d expected path(s) overridden in merged effective config", len(overrides)),
			})
		default:
			report.Results = append(report.Results, FileAuditResult{
				FileName:    name,
				Status:      StatusMergedIntoUnnamedKey,
				ContentType: report.EmptyKeyContentType,
				Detail:      fmt.Sprintf("all expected settings from %q verified inside unnamed key", name),
			})
		}
	}

	return report
}

func diffExpectedIntoMerged(prefix string, expected map[string]any, actual map[string]any, raw map[string]any) ([]string, []PathMismatch) {
	var missing []string
	var overrides []PathMismatch

	for k, expVal := range expected {
		path := k
		if prefix != "" {
			path = prefix + "." + k
		}

		actVal, ok := actual[k]
		if !ok {
			missing = append(missing, path)
			continue
		}

		// Default-configured Collector components are often authored as YAML null
		// (e.g., "batch:") and expand to populated maps in effective config.
		if expVal == nil {
			if actVal == nil {
				continue
			}
			if _, isActMap := actVal.(map[string]any); isActMap {
				continue
			}
		}

		// Handle Collector otlp_http headers: authored as map[string]any in input/raw,
		// marshaled as []any of {name, value: "[REDACTED]"} in expanded effective config.
		if expMap, isExpMap := expVal.(map[string]any); isExpMap {
			var rawSub map[string]any
			if raw != nil {
				rawSub, _ = raw[k].(map[string]any)
			}
			if actList, isActList := actVal.([]any); isActList && k == "headers" {
				headerMissing, headerOverrides := compareHeadersMapToList(path, expMap, actList, rawSub)
				missing = append(missing, headerMissing...)
				overrides = append(overrides, headerOverrides...)
				continue
			}
			actMap, isActMap := actVal.(map[string]any)
			if !isActMap {
				overrides = append(overrides, PathMismatch{
					Path:     path,
					Expected: fmt.Sprintf("%v", expVal),
					Actual:   fmt.Sprintf("%v", actVal),
				})
				continue
			}
			subMissing, subOverrides := diffExpectedIntoMerged(path, expMap, actMap, rawSub)
			missing = append(missing, subMissing...)
			overrides = append(overrides, subOverrides...)
			continue
		}

		var rawVal any
		if raw != nil {
			rawVal = raw[k]
		}
		if !valuesEquivalent(expVal, actVal, rawVal) {
			overrides = append(overrides, PathMismatch{
				Path:     path,
				Expected: fmt.Sprintf("%v", expVal),
				Actual:   fmt.Sprintf("%v", actVal),
			})
		}
	}

	return missing, overrides
}

func compareHeadersMapToList(path string, expHeaders map[string]any, actList []any, rawHeaders map[string]any) ([]string, []PathMismatch) {
	var missing []string
	var overrides []PathMismatch

	actualByName := make(map[string]any, len(actList))
	for _, entry := range actList {
		m, ok := entry.(map[string]any)
		if !ok {
			continue
		}
		name, _ := m["name"].(string)
		if name != "" {
			actualByName[name] = m["value"]
		}
	}

	for hk, expVal := range expHeaders {
		hp := path + "." + hk
		actVal, ok := actualByName[hk]
		if !ok {
			missing = append(missing, hp)
			continue
		}
		var rawVal any
		if rawHeaders != nil {
			rawVal = rawHeaders[hk]
		}
		if !valuesEquivalent(expVal, actVal, rawVal) {
			actualDesc := fmt.Sprintf("%v", actVal)
			if rawVal != nil && actualDesc == "[REDACTED]" {
				actualDesc = fmt.Sprintf("[REDACTED] (raw: %v)", rawVal)
			}
			overrides = append(overrides, PathMismatch{
				Path:     hp,
				Expected: fmt.Sprintf("%v", expVal),
				Actual:   actualDesc,
			})
		}
	}
	return missing, overrides
}

func valuesEquivalent(expected, actual, raw any) bool {
	if reflect.DeepEqual(expected, actual) {
		return true
	}
	actStr, actIsStr := actual.(string)
	expStr, expIsStr := expected.(string)

	// Opaque fields (configopaque.String) marshal as "[REDACTED]" in effective config.
	if actIsStr && actStr == "[REDACTED]" {
		if raw != nil {
			return reflect.DeepEqual(expected, raw)
		}
		return true
	}

	// Provider references such as ${env:TOKEN} expand in "" while staying literal in "raw".
	if expIsStr && strings.Contains(expStr, "${") {
		if raw != nil {
			return reflect.DeepEqual(expected, raw)
		}
		return actIsStr && actStr != ""
	}

	// YAML slice equivalence for lists like pipeline receivers/processors/exporters.
	if expSlice, ok := expected.([]any); ok {
		if actSlice, ok2 := actual.([]any); ok2 {
			for _, want := range expSlice {
				found := false
				for _, got := range actSlice {
					if reflect.DeepEqual(want, got) {
						found = true
						break
					}
				}
				if !found {
					return false
				}
			}
			return true
		}
	}

	return fmt.Sprintf("%v", expected) == fmt.Sprintf("%v", actual)
}

// OneUptimeAuditShipper forwards AuditReport findings to an OTLP/HTTP JSON logs
// endpoint such as https://oneuptime.com/otlp/v1/logs.
type OneUptimeAuditShipper struct {
	Endpoint    string
	Token       string
	ServiceName string
	HTTPClient  *http.Client
}

// Ship emits a single structured OTLP log record summarizing an AuditReport.
func (s *OneUptimeAuditShipper) Ship(ctx context.Context, rep AuditReport) error {
	if s.Endpoint == "" {
		return fmt.Errorf("otlp endpoint is required")
	}
	httpClient := s.HTTPClient
	if httpClient == nil {
		httpClient = &http.Client{Timeout: 5 * time.Second}
	}
	serviceName := s.ServiceName
	if serviceName == "" {
		serviceName = "opamp-config-auditor"
	}

	observedAt := rep.ObservedAt
	if observedAt.IsZero() || observedAt.UnixNano() < 0 {
		observedAt = time.Now().UTC()
	}
	tsNano := strconv.FormatUint(uint64(observedAt.UnixNano()), 10)

	severityNum := 9 // INFO
	severityText := "INFO"
	summary := fmt.Sprintf("OpAMP effective config audit passed for %s", rep.InstanceUID)
	if rep.HasOmissions {
		severityNum = 17 // ERROR
		severityText = "ERROR"
		summary = fmt.Sprintf("OpAMP effective config omitted expected named file(s) for %s", rep.InstanceUID)
	} else if rep.HasOverrides {
		severityNum = 13 // WARN
		severityText = "WARN"
		summary = fmt.Sprintf("OpAMP effective config contains local precedence override(s) for %s", rep.InstanceUID)
	}

	results := rep.Results
	if results == nil {
		results = []FileAuditResult{}
	}
	resultsJSON, err := json.Marshal(results)
	if err != nil {
		return fmt.Errorf("marshal audit results: %w", err)
	}

	payload := map[string]any{
		"resourceLogs": []map[string]any{
			{
				"resource": map[string]any{
					"attributes": []map[string]any{
						kvString("service.name", serviceName),
						kvString("opamp.agent.instance_uid", rep.InstanceUID),
					},
				},
				"scopeLogs": []map[string]any{
					{
						"scope": map[string]any{
							"name": "opamp.effective_config_auditor",
						},
						"logRecords": []map[string]any{
							{
								"timeUnixNano":         tsNano,
								"observedTimeUnixNano": tsNano,
								"severityNumber":       severityNum,
								"severityText":         severityText,
								"body": map[string]any{
									"stringValue": summary,
								},
								"attributes": []map[string]any{
									kvString("opamp.remote_config.hash", rep.RemoteConfigHash),
									kvString("opamp.effective_config.reported_keys", strings.Join(rep.ReportedKeys, ",")),
									kvString("opamp.effective_config.empty_key_content_type", rep.EmptyKeyContentType),
									kvBool("opamp.effective_config.has_omissions", rep.HasOmissions),
									kvBool("opamp.effective_config.has_overrides", rep.HasOverrides),
									kvBool("opamp.supervisor.suspected_pre_v0_160", rep.SuspectedPreV0160Supervisor),
									kvString("opamp.effective_config.audit_results_json", string(resultsJSON)),
								},
							},
						},
					},
				},
			},
		},
	}

	body, err := json.Marshal(payload)
	if err != nil {
		return fmt.Errorf("marshal otlp log payload: %w", err)
	}

	req, err := http.NewRequestWithContext(ctx, http.MethodPost, s.Endpoint, bytes.NewReader(body))
	if err != nil {
		return fmt.Errorf("build otlp request: %w", err)
	}
	req.Header.Set("Content-Type", "application/json")
	if s.Token != "" {
		req.Header.Set("x-oneuptime-token", s.Token)
	}

	resp, err := httpClient.Do(req)
	if err != nil {
		return fmt.Errorf("post otlp log: %w", err)
	}
	defer resp.Body.Close()
	_, _ = io.Copy(io.Discard, io.LimitReader(resp.Body, 4096))

	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		return fmt.Errorf("otlp endpoint returned HTTP %d", resp.StatusCode)
	}
	return nil
}

func kvString(k, v string) map[string]any {
	return map[string]any{"key": k, "value": map[string]any{"stringValue": v}}
}

func kvBool(k string, v bool) map[string]any {
	return map[string]any{"key": k, "value": map[string]any{"boolValue": v}}
}
```

We verified `opampaudit` with `go vet ./...` and `go test -race -v ./pkg/opampaudit/...`, including strict OTLP payload validation via `plogotlp.NewExportRequest().UnmarshalJSON(body)`:

```text
=== RUN   TestAuditEffectiveConfig_PreV0160DropsRawAndStripsContentType
--- PASS: TestAuditEffectiveConfig_PreV0160DropsRawAndStripsContentType (0.00s)
=== RUN   TestAuditEffectiveConfig_V0166PreservesRawAndMergesRemoteFiles
--- PASS: TestAuditEffectiveConfig_V0166PreservesRawAndMergesRemoteFiles (0.00s)
=== RUN   TestAuditEffectiveConfig_DetectsMissingLocalFileAndLocalOverride
--- PASS: TestAuditEffectiveConfig_DetectsMissingLocalFileAndLocalOverride (0.00s)
=== RUN   TestAuditEffectiveConfig_NamedKeyOnlyAgent
--- PASS: TestAuditEffectiveConfig_NamedKeyOnlyAgent (0.00s)
=== RUN   TestOneUptimeAuditShipper_ValidOTLPJSON
--- PASS: TestOneUptimeAuditShipper_ValidOTLPJSON (0.00s)
PASS
```

Call `AuditEffectiveConfig` inside your OpAMP server's `ConnectionCallbacks.OnMessage` handler (skipping transient frames while `RemoteConfigStatus == APPLYING` so you do not page on the brief pre-agent fallback) and forward reports where `HasOmissions` or `HasOverrides` is `true` to `https://oneuptime.com/otlp/v1/logs` with your project's `x-oneuptime-token`. Inside OneUptime Logs, alert on `opamp.supervisor.suspected_pre_v0_160 = true` to catch straggler `<= v0.159.0` hosts during fleet rollouts and on `opamp.effective_config.has_omissions = true` to catch silently skipped local policy files immediately.

---

## End-to-End Verification Checklist

Before declaring a fleet migration or multi-file OpAMP rollout complete, verify all five checks in staging:

1. **Confirm Supervisor binary version across all nodes.** Run `check-opamp-effective-config-omissions.sh /etc/otelcol/supervisor.yaml /usr/local/bin/opampsupervisor` and confirm exit code `0` (`opampsupervisor >= v0.160.0` and all local `agent.config_files` entries readable).
2. **Confirm `ContentType` on the OpAMP server.** Inspect the latest settled `EffectiveConfig` after `RemoteConfigStatuses_APPLIED` and verify `content_type == "text/yaml"` on `""` (not `""`, which indicates either a pre-`v0.160.0` Supervisor or a stuck fallback).
3. **Verify `"raw"` round-trip if enabled.** Enable `reports_raw_config: true` on a canary host (via `enable-raw.yaml` on `v0.166.0` or `agent.report_raw_config: true` on builds with PR `#52349`) and confirm the server receives both `""` (with `[REDACTED]` on `x-oneuptime-token`) and `"raw"` (with `${env:ONEUPTIME_TOKEN}` unexpanded).
4. **Test named-key-only agents against the upgraded Supervisor.** If your fleet includes non-Collector OpAMP agents that omit `""`, verify Supervisor logs contain zero `"instance config was not present"` errors and all named keys arrive on the OpAMP server.
5. **Run semantic merge auditing for local compliance files.** Temporarily rename a non-critical local test file in staging to verify `opampaudit` flags `OMITTED_FROM_EFFECTIVE_CONFIG` and triggers an `ERROR` log record in OneUptime even though the Supervisor reports `RemoteConfigStatuses_APPLIED`.

---

## Related Reading

- [How to Verify an OpAMP APPLIED Status Matches Collector Config on Disk](https://oneuptime.com/blog/post/2026-12-03-opamp-verify-applied-status-disk-config/view)
- [How to Validate OpAMP Remote Configs Without a Stale effective.yaml](https://oneuptime.com/blog/post/2026-12-03-opamp-validate-remote-config-stale-effective/view)
- [How to Keep Local Compliance Settings from Being Overwritten by OpAMP](https://oneuptime.com/blog/post/2026-12-03-opamp-local-compliance-config-precedence/view)
- [How to Check OpAMP Supervisor and Collector Compatibility Before a Fleet Upgrade](https://oneuptime.com/blog/post/2026-12-07-check-opamp-supervisor-collector-compatibility-fleet-upgrade/view)
- [How to Capture Bounded Collector Crash Logs in OpAMP Failure Reports](https://oneuptime.com/blog/post/2026-12-07-capture-bounded-collector-crash-logs-opamp-failure-reports/view)

---

## Summary

Missing named config files in OpAMP `EffectiveConfig` reports stem from two separate layers: Supervisor `<= v0.159.0` stripping every key except `""` and blanking `content_type` ([issue #49902](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49902), fixed in `v0.160.0` via [PR #49909](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49909)), and the Collector's normal behavior of merging `--config`, local `agent.config_files`, and multi-file `AgentRemoteConfig` inputs into a single `effective.yaml` reported under `""` (plus `"raw"` when `reports_raw_config: true` is enabled on `v0.161.0+`). Upgrade `opampsupervisor` to `v0.166.0+`, inspect host binaries and local file readability with `check-opamp-effective-config-omissions.sh`, and run both key-level and semantic YAML auditing in your OpAMP server to forward silent omissions and precedence overrides straight to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry).
