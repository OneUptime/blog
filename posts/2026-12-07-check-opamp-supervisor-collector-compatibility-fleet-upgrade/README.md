# How to Check OpAMP Supervisor and Collector Compatibility Before a Fleet Upgrade

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OpAMP, Fleet Management, Observability, SRE

Description: Verify OpenTelemetry OpAMP Supervisor and Collector version, component, template, and handshake compatibility before upgrading a fleet.

You upgrade the OpenTelemetry OpAMP Supervisor to `v0.166.0` on a host still running `otelcol-contrib v0.145.0` (or upgrade the Collector to `v0.166.0` under an older `v0.152.0` Supervisor) and the node never rejoins the fleet. Instead of steady telemetry, the Supervisor exits with:

```text
failed to start supervisor: could not get bootstrap info from the Collector: collector's OpAMP client never connected to the Supervisor
```

Enable `agent.passthrough_logs: true` and the real cause appears a few lines higher:

```text
Error: failed to get config: cannot unmarshal the configuration: decoding failed due to the following error(s):

'service.telemetry.resource[attributes]' expected type 'string', got unconvertible type '[]interface {}'
```

Both `cmd/opampsupervisor` and `extension/opampextension` are **alpha** components as of `v0.166.0`. As tracked in upstream issue [opentelemetry-collector-contrib#48739](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48739), there is not yet an enforced upstream compatibility matrix defining which Supervisor releases support which Collector releases, custom distributions, or config schemas. Related issues such as [#48365](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48365) (v0.3 resource schema collision), [#48042](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48042) (`ReportsHeartbeat` capability parity), and [#47272](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/47272) (Supervisor-managed package upgrades) show why version skew can fail silently or crash-loop an entire rollout wave.

This guide maps the five concrete coupling surfaces between the Supervisor and managed Collector binaries in `v0.166.0`, gives you a four-gate pre-upgrade test harness (Bash + Go) verified against real release binaries, and walks through canary rollout validation with [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry).

---

## Why Supervisor and Collector Version Skew Breaks Fleet Upgrades

The OpAMP Supervisor does not treat the Collector as an opaque subprocess. At startup and on every remote configuration update, the Supervisor probes the Collector CLI, synthesizes YAML configuration fragments from compiled-in Go templates, merges them with local and remote configs into `effective.yaml`, launches the Collector with specific flags, and exchanges OpAMP protobuf messages with the Collector's `opamp` extension over loopback WebSocket.

```mermaid
flowchart LR
    subgraph Sup["OpAMP Supervisor Binary (v0.166.0)"]
        CLI["1. CLI Prober & Commander"]
        TPL["2. Embedded YAML Templates"]
        SRV["4. Local OpAMP WS Server"]
        DISK["5. Storage Directory State"]
    end

    subgraph Col["Managed Collector Binary (otelcol)"]
        SUB["featuregate / validate / --config"]
        CONF["confmap + service.telemetry Unmarshaler"]
        COMP["3. Compiled Components (opamp, nop, otlp_http)"]
        EXT["extension/opampextension Client"]
    end

    CLI -->|"featuregate, validate, SIGHUP, SIGTERM"| SUB
    TPL -->|"effective.yaml (opamp + telemetry templates)"| CONF
    CONF -->|"requires compiled factories"| COMP
    EXT -->|"ws://127.0.0.1:{port}/v1/opamp"| SRV
    DISK -->|"persistent_state.yaml + *.dat replay"| TPL
```

If any of those five contracts drifts between the Supervisor release and the Collector release (or a custom OpenTelemetry Collector Builder distribution), the upgrade fails either immediately at bootstrap or later when the OpAMP server pushes a new config or own-telemetry offer.

| Coupling Surface | Upstream Source (`v0.166.0`) | What the Supervisor Expects | Typical Skew Failure Signature |
| --- | --- | --- | --- |
| **1. CLI & Signal Contract** | `cmd/opampsupervisor/supervisor/commander/commander.go` | `featuregate`, `validate --config`, `--config`, `--feature-gates`, `SIGTERM` / `SIGHUP` | Bootstrap falls back to `nop` pipeline, `validate_config` rejects valid YAML, or orphan Collector lingers |
| **2. Injected `effective.yaml` Templates** | `cmd/opampsupervisor/supervisor/templates/*.yaml` | Collector unmarshals injected `extensions.opamp` and `service.telemetry` schemas | `cannot unmarshal the configuration` or `resource::attributes cannot be used together with legacy inline resource attributes` |
| **3. Compiled Components** | `cmd/opampsupervisor/supervisor/supervisor.go` | `extensions/opamp` (always), `receivers/nop` + `exporters/nop` (if no `AllowNoPipelines`), fleet exporters | `'extensions' unknown type: "opamp" for id: "opamp"` |
| **4. Local OpAMP Handshake** | `extension/opampextension/opamp_agent.go` | Matching `instance_uid`, `AgentDescription`, `Health`, `EffectiveConfig`, optional `AvailableComponents` | Bootstrap timeout or `received collector instance UID does not match expected UID` |
| **5. Persisted Storage State** | `cmd/opampsupervisor/supervisor/persistence.go` | `persistent_state.yaml`, `last_recv_remote_config.dat`, `last_working_remote_config.dat`, `last_recv_own_telemetry_config.dat` | Replayed pre-upgrade protobuf config fails validation on the upgraded Collector binary |

---

## Tracing the Five Coupling Surfaces in `v0.166.0`

Understanding what actually changed across recent OpenTelemetry Collector Contrib releases makes it much easier to design pre-upgrade checks that catch real breakages instead of guessing.

### 1. Injected `effective.yaml` Templates and Config Merge Order

In [v0.166.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md), the Supervisor embeds five YAML templates in `cmd/opampsupervisor/supervisor/templates/` and composes `<storage.directory>/effective.yaml` through a deterministic pipeline:

```mermaid
flowchart TD
    OWN["1. $OWN_TELEMETRY_CONFIG (owntelemetry.yaml + extratelemetryconfig.yaml)"] --> MERGE["confmap MergeConf (default precedence 1 -> 4; concatenates service.extensions)"]
    LOCAL["2. agent.config_files (local YAML files in list order)"] --> MERGE
    EXT["3. $OPAMP_EXTENSION_CONFIG (opampextension.yaml)"] --> MERGE
    REM["4. $REMOTE_CONFIG (sorted OpAMP AgentConfigMap + required service.instance.id)"] --> MERGE
    MERGE --> NORM["normalizeTelemetryResourceConfig (converts mixed legacy + v0.3 attributes)"]
    NORM --> VAL{"agent.validate_config enabled?"}
    VAL -->|"Yes"| DRY["otelcol validate --config validate-config-*.yaml"]
    VAL -->|"No"| WRITE["Write storage.directory/effective.yaml"]
    DRY -->|"Exit 0"| WRITE
    DRY -->|"Non-zero"| KEEP["Reject update and keep previous config"]
```

During initial bootstrap (`getBootstrapInfo`), the Supervisor runs a short-lived Collector using `opampextension.yaml`, `nooptelemetry.yaml`, and (when the Collector lacks `service.AllowNoPipelines`) `nooppipeline.yaml`. Look closely at the `v0.166.0` `opampextension.yaml` template:

```yaml
extensions:
  opamp:
    instance_uid: "{{.InstanceUid}}"
    server:
      ws:
        endpoint: "ws://127.0.0.1:{{.SupervisorPort}}/v1/opamp"
        tls:
          insecure: true
    ppid: {{.PID}}
    ppid_poll_interval: {{.PPIDPollInterval}}
    capabilities:
      reports_available_components: {{.ReportsAvailableComponents}}
{{- if .IncludeResourceAttributes}}
    agent_description:
      include_resource_attributes: true
{{- end}}

service:
  extensions: [opamp]
  telemetry:
    resource:
      attributes:
        - name: service.instance.id
          value: "{{.InstanceUid}}"
```

That `service.telemetry.resource.attributes` list is the OpenTelemetry v0.3 declarative configuration format. Comparing upstream tags between `v0.120.0` and `v0.166.0` exposes the exact version boundaries where schema skew causes hard failures:

| Release Boundary | Component Changed | Exact Schema or Behavior Change | Bidirectional Compatibility Impact |
| --- | --- | --- | --- |
| **`v0.121.0`** | `opampextension` & `opampsupervisor` | `extensions.opamp.capabilities.reports_available_components` added to both the extension and Supervisor's `opampextension.yaml` template | Supervisor `>= v0.121.0` fails to boot Collector `<= v0.120.0` due to unknown `reports_available_components` key |
| **`v0.122.0`** | `opampsupervisor` | `last_recv_own_metrics_config.dat` replaced by `last_recv_own_telemetry_config.dat`; `owntelemetry.yaml` expanded from metrics-only to traces, metrics, and logs | Upgrading across `<= v0.121.0 -> v0.122.0+` ignores old cached own-metrics file until server resends `ConnectionSettingsOffers` |
| **`v0.125.0`** | `opampextension` | `agent_description.include_resource_attributes` added to `extension/opampextension` (later emitted conditionally by Supervisor starting in `v0.155.0`) | Enabling `agent.description.include_resource_attributes: true` on Supervisor `>= v0.155.0` fails to boot Collector `<= v0.124.0` |
| **`v0.151.0`** | Core `otelcol` (`otelconftelemetry`) | Added v0.3 `service.telemetry.resource.attributes` array syntax alongside legacy inline `map[string]*string` (mixing both is an error) | Collectors `<= v0.150.0` reject `service.telemetry.resource.attributes` as unconvertible `[]interface {}` |
| **`v0.155.0`** | `opampsupervisor` | Switched `opampextension.yaml` and `extratelemetryconfig.yaml` to v0.3 `resource.attributes`; added `normalizeTelemetryResourceConfig` (fixed [#48365](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48365)); emitted `include_resource_attributes` when enabled | Supervisor `>= v0.155.0` + Collector `<= v0.150.0` crashes on bootstrap. Supervisor `<= v0.154.0` + Collector `>= v0.151.0` crashes if local/remote config uses v0.3 `resource.attributes` |
| **`v0.158.0` / `v0.160.0`** | `opampsupervisor` | `confmap.MergeConf` began concatenating and deduplicating `service.extensions` (`v0.158.0`); added `nooptelemetry.yaml` (`service.telemetry.metrics.level: none`) to bootstrap config (`v0.160.0`) to avoid `:8888` port collisions | Older Supervisors (`<= v0.157.0`) overwrite `service.extensions` during merge; `v0.160.0+` relies on standard `service.telemetry.metrics.level: none` support during bootstrap |
| **`v0.163.0` / `v0.164.0`** | `opampextension` & `opampsupervisor` | `opampextension` added Unix/named-pipe `socket` transport (`v0.163.0`) and `capabilities.reports_heartbeat` (default `true`, [#48042](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48042)) (`v0.164.0`); `opampsupervisor` added `agent.stop_grace_period` (`v0.164.0`) | Standalone extensions `<= v0.163.0` lack `ReportsHeartbeat` negotiation (Supervisor handles upstream heartbeats itself); rolling back Supervisor below `v0.164.0` rejects `agent.stop_grace_period` |
| **`v0.166.0`** | `opampsupervisor` | Removed separate `capabilities.reports_remote_config` key (now folded into `accepts_remote_config`); added `agent.description.include_supervisor_instance_id` | Reusing a `v0.165.0` config with `reports_remote_config` fails on `v0.166.0`, and rolling back below `v0.166.0` rejects `include_supervisor_instance_id` |

Also watch out for Supervisor-side config drift across releases. For example, in `v0.152.0` through `v0.165.0`, `capabilities.reports_remote_config` was a separate toggle (folded into `accepts_remote_config` in `v0.166.0`), whereas `agent.stop_grace_period` (`v0.164.0`), `agent.description.include_resource_attributes` (`v0.155.0`), and `agent.description.include_supervisor_instance_id` (`v0.166.0`) did not yet exist in `v0.152.0`. Rolling back only the Supervisor binary while leaving a `v0.166.0` `supervisor.yaml` on disk causes `opampsupervisor` to exit immediately with invalid key decoding errors. See [How to Migrate OpAMP Supervisor Configs Away from reports_remote_config](https://oneuptime.com/blog/post/2026-12-03-opamp-migrate-reports-remote-config/view) if your fleet still spans older Supervisor configs.

### 2. Compiled Collector Components (`otelcol components`)

Custom Collectors built with the OpenTelemetry Collector Builder (OCB) - and the official core `otelcol` distribution - routinely omit components the Supervisor depends on:

- **`extensions/opamp`** (`extension/opampextension`): Mandatory on every supervised Collector. Without it, bootstrap fails immediately with `'extensions' unknown type: "opamp" for id: "opamp"`.
- **`receivers/nop` and `exporters/nop`**: Required whenever the Collector does not advertise the `service.AllowNoPipelines` feature gate, because the Supervisor injects `templates/nooppipeline.yaml` during bootstrap and when remote config is empty.
- **Pipeline exporters and auth extensions**: Check canonical names in `otelcol components` before upgrading. In `v0.166.0`, the OTLP HTTP exporter registers as `otlp_http` (with `otlphttp` still accepted as an alias) and OTLP gRPC registers as `otlp_grpc`. Confirm every receiver, processor, exporter, and extension referenced by both `agent.config_files` and your OpAMP server's remote configs exists in the candidate binary.

### 3. CLI Subcommands, Feature Gates, and Binary Version Inspection

Before starting the Collector for real, `opampsupervisor` invokes two CLI subcommands on `agent.executable`:

1. `<agent.executable> featuregate` via `StartOneShot()` with a 3-second timeout (`supervisor.go`). The Supervisor skips line 1 (headers) and scans column 1 for `service.AllowNoPipelines`. If found, it appends `--feature-gates service.AllowNoPipelines` to bootstrap, `validate`, and runtime invocations.
2. `<agent.executable> validate --config <path> [feature-gates] [agent.args...]` whenever `agent.validate_config: true` or `agent.startup_fallback_configs` is configured (`commander.go`, `config.go`).

One subtle gotcha caught during verification of `v0.166.0`: **`opampsupervisor` does not define a `--version` flag**. Running `opampsupervisor --version` exits non-zero with `flag provided but not defined: -version`. Because it is a Go binary, extract the exact module release and embedded `opamp-go` / `confmap` / `otelconf` versions using `go version -m` (or Go's standard library `debug/buildinfo` package without requiring the Go toolchain on target hosts):

```bash
go version -m ./opampsupervisor | grep -E '^[[:space:]]*(mod|dep[[:space:]]+(github\.com/open-telemetry/opamp-go|go\.opentelemetry\.io/(collector/confmap|contrib/otelconf))[[:space:]])'
```

On the official `v0.166.0` release binary, that outputs (module hashes omitted for brevity):

```text
	mod	github.com/open-telemetry/opentelemetry-collector-contrib/cmd/opampsupervisor	v0.166.0+dirty
	dep	github.com/open-telemetry/opamp-go	v0.25.0
	dep	go.opentelemetry.io/collector/confmap	v1.72.0
	dep	go.opentelemetry.io/contrib/otelconf	v0.27.0
```

### 4. Local OpAMP Handshake and Orphan Detection

When the bootstrap or steady-state Collector starts, its `opamp` extension dials the Supervisor's internal WebSocket server at `ws://127.0.0.1:<port>/v1/opamp`. The Supervisor enforces strict invariants on that local connection:

- The Collector's reported `InstanceUid` must match the Supervisor's persisted UUID byte-for-byte (`errNonMatchingInstanceUID`), otherwise bootstrap aborts and reports unhealthy upstream.
- The Collector must send `AgentDescription` (and full `AvailableComponents` when `reports_available_components` is enabled) within `agent.bootstrap_timeout` (default `3s`). If your Collector binary is large or starts slowly under CPU limits, see [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view).
- The injected `ppid` and `ppid_poll_interval` (default `5s`) drive orphan self-termination inside `opampextension/monitor_ppid.go` if the Supervisor dies unexpectedly. If your wrapper script spawns the Collector in a way that re-parents or changes PID namespaces, verify clean shutdown during pre-upgrade testing.

### 5. Persistent State Replay in `storage.directory`

Across restarts and binary upgrades, the Supervisor persists state inside `storage.directory` (default `/var/lib/otelcol/supervisor` on POSIX):

- `persistent_state.yaml`: `instance_id` and `last_remote_config_status`
- `last_recv_remote_config.dat`: raw protobuf `AgentRemoteConfig` last received from the OpAMP server
- `last_working_remote_config.dat`: last remote config that reached healthy state (used when `agent.automatic_config_rollback: true`)
- `last_recv_own_telemetry_config.dat`: raw protobuf `ConnectionSettingsOffers` for Collector own telemetry
- `effective.yaml` and `agent.log`: the merged config passed to the Collector and captured stdout/stderr when `passthrough_logs: false`

Because the Supervisor replays `last_recv_remote_config.dat` and `last_recv_own_telemetry_config.dat` on startup before contacting the server, an upgraded Collector that removes a deprecated processor or exporter key present in cached state will fail on first boot unless you validate the cached remote config against the candidate Collector first. For more on storage persistence, see [How to Preserve OpAMP Collector Identity and Cached Config Across Pod Restarts](https://oneuptime.com/blog/post/2026-12-03-opamp-persist-identity-cached-config/view) and [How to Validate OpAMP Remote Configs Without a Stale effective.yaml](https://oneuptime.com/blog/post/2026-12-03-opamp-validate-remote-config-stale-effective/view).

---

## Automated Four-Gate Pre-Upgrade Compatibility Check

Until upstream establishes a formal policy in [#48739](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48739), treat every candidate `(opampsupervisor, otelcol, local_configs, remote_config)` tuple as a release artifact that must clear four automated gates in CI before touching a single production host.

```mermaid
flowchart TD
    CAND["Candidate Upgrade Bundle (Supervisor + Collector + Local & Remote Configs)"] --> G1["Gate 1: Version & Provenance (go version -m + otelcol --version, max 2 minors)"]
    G1 -->|"Skew exceeds policy"| FAIL["Block Release & Report Diff"]
    G1 -->|"Pass"| G2["Gate 2: CLI & Component Inventory (validate, featuregate, components: opamp + fleet)"]
    G2 -->|"Missing component or subcommand"| FAIL
    G2 -->|"Pass"| G3["Gate 3: Synthetic effective.yaml Dry-Run (otelcol validate with Supervisor template)"]
    G3 -->|"Schema error"| FAIL
    G3 -->|"Pass"| G4["Gate 4: Live Ephemeral OpAMP Smoke Test (bootstrap + push + APPLIED + Healthy + SIGTERM)"]
    G4 -->|"Timeout / FAILED / Crash"| FAIL
    G4 -->|"Pass"| CANARY["Promote to Wave 1 Canary Fleet (1-5%)"]
    CANARY -->|"Monitor in OneUptime"| WAVE2["Promote to Wave 2 & Full Fleet"]
```

| Gate | Command / Tool | What It Catches | Fail Action |
| --- | --- | --- | --- |
| **Gate 1: Provenance & Skew** | `go version -m` + `otelcol --version` | Unintended version jumps (`> 2` minor releases apart, matching the draft window discussed in `#48739`) or mismatched `opamp-go` dependencies | Hard fail in CI (override only for intentional soak tests) |
| **Gate 2: CLI & Component Inventory** | `otelcol validate --help`, `featuregate`, `components` | Core `otelcol` or custom OCB builds missing `extensions/opamp`, missing `nop` when `service.AllowNoPipelines` is absent, or missing fleet exporters | Hard fail immediately |
| **Gate 3: Synthetic Config Dry-Run** | `otelcol validate` against Supervisor template + local + remote YAML | Breaking `service.telemetry.resource.attributes` schema skew (`<= v0.150.0`), deprecated exporter/processor keys, or invalid local extension merges | Hard fail before spinning up processes |
| **Gate 4: Live Ephemeral Handshake** | `opamp-compat-smoke` (Go mock OpAMP server) | Real `effective.yaml` merge bugs like `#48365`, Supervisor config key regressions, bootstrap timeouts, `RemoteConfigStatuses_FAILED`, or unclean `SIGTERM` teardown | Hard fail; attach Supervisor/Collector stderr to CI artifact |

### Step 1: Build the Ephemeral Go OpAMP Smoke Tester (`opamp-compat-smoke`)

Static `otelcol validate` catches most schema problems, but it cannot detect bugs inside the Supervisor's own `confmap` merge logic (such as `#48365` where an older Supervisor merges legacy inline resource attributes alongside v0.3 `attributes`) or Supervisor `supervisor.yaml` decoding changes. A ~350-line Go test binary using `github.com/open-telemetry/opamp-go` verifies the entire live lifecycle against an ephemeral loopback OpAMP server in under 5 seconds.

Initialize the module in your CI tools repository:

```bash
mkdir -p tools/opamp-compat-smoke && cd tools/opamp-compat-smoke
go mod init example.com/opamp-compat-smoke
go get github.com/open-telemetry/opamp-go@v0.25.0 go.yaml.in/yaml/v3@v3.0.4
```

Save the following as `tools/opamp-compat-smoke/main.go`:

```go
package main

import (
	"bytes"
	"context"
	"crypto/sha256"
	"debug/buildinfo"
	"encoding/json"
	"errors"
	"flag"
	"fmt"
	"net"
	"net/http"
	"os"
	"os/exec"
	"path/filepath"
	"strings"
	"sync"
	"syscall"
	"time"

	"github.com/open-telemetry/opamp-go/protobufs"
	"github.com/open-telemetry/opamp-go/server"
	"github.com/open-telemetry/opamp-go/server/types"
	"go.yaml.in/yaml/v3"
)

type noopLogger struct{}

func (noopLogger) Debugf(context.Context, string, ...any) {}
func (noopLogger) Errorf(context.Context, string, ...any) {}

type syncBuffer struct {
	mu  sync.Mutex
	buf bytes.Buffer
}

func (b *syncBuffer) Write(p []byte) (int, error) {
	b.mu.Lock()
	defer b.mu.Unlock()
	return b.buf.Write(p)
}

func (b *syncBuffer) String() string {
	b.mu.Lock()
	defer b.mu.Unlock()
	return b.buf.String()
}

type compatReport struct {
	SupervisorModuleVersion string `json:"supervisor_module_version"`
	SupervisorOpAMPGo       string `json:"supervisor_opamp_go_version"`
	CollectorServiceName    string `json:"collector_service_name"`
	CollectorServiceVersion string `json:"collector_service_version"`
	RemoteConfigStatus      string `json:"remote_config_status"`
	Healthy                 bool   `json:"healthy"`
	EffectiveConfigValid    bool   `json:"effective_config_valid"`
	CleanShutdown           bool   `json:"clean_shutdown"`
	Error                   string `json:"error,omitempty"`
}

func main() {
	supervisorBin := flag.String("supervisor", "", "Path to candidate opampsupervisor binary")
	collectorBin := flag.String("collector", "", "Path to candidate otelcol binary")
	remoteCfgPath := flag.String("remote-config", "", "Path to representative remote Collector config YAML")
	localCfgCSV := flag.String("local-configs", "", "Optional comma-separated local agent.config_files")
	timeout := flag.Duration("timeout", 25*time.Second, "Maximum duration to wait for bootstrap, apply, and healthy status")
	flag.Parse()

	if *supervisorBin == "" || *collectorBin == "" || *remoteCfgPath == "" {
		fmt.Fprintln(os.Stderr, "usage: opamp-compat-smoke -supervisor <path> -collector <path> -remote-config <path> [-local-configs a.yaml,b.yaml]")
		os.Exit(2)
	}

	report, err := runSmoke(*supervisorBin, *collectorBin, *remoteCfgPath, *localCfgCSV, *timeout)
	if err != nil {
		report.Error = err.Error()
	}

	enc := json.NewEncoder(os.Stdout)
	enc.SetIndent("", "  ")
	_ = enc.Encode(report)

	if err != nil {
		os.Exit(1)
	}
}

func inspectSupervisorBuildInfo(binPath string) (modVer, opampGoVer string) {
	info, err := buildinfo.ReadFile(binPath)
	if err != nil {
		return "unknown", "unknown"
	}
	modVer = info.Main.Version
	for _, dep := range info.Deps {
		if dep.Path == "github.com/open-telemetry/opamp-go" {
			opampGoVer = dep.Version
			break
		}
	}
	return modVer, opampGoVer
}

func runSmoke(supervisorBin, collectorBin, remoteCfgPath, localCfgCSV string, timeout time.Duration) (compatReport, error) {
	report := compatReport{}
	report.SupervisorModuleVersion, report.SupervisorOpAMPGo = inspectSupervisorBuildInfo(supervisorBin)

	remoteBody, err := os.ReadFile(remoteCfgPath)
	if err != nil {
		return report, fmt.Errorf("read remote config: %w", err)
	}
	configHash := sha256.Sum256(remoteBody)

	tmpDir, err := os.MkdirTemp("", "opamp-compat-smoke-*")
	if err != nil {
		return report, fmt.Errorf("create temp dir: %w", err)
	}
	defer os.RemoveAll(tmpDir)

	storageDir := filepath.Join(tmpDir, "storage")
	if err := os.MkdirAll(storageDir, 0o700); err != nil {
		return report, fmt.Errorf("create storage dir: %w", err)
	}

	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		return report, fmt.Errorf("reserve port: %w", err)
	}
	serverAddr := ln.Addr().String()
	_ = ln.Close()

	var (
		mu              sync.Mutex
		finished        bool
		applied         bool
		healthyAfterApp bool
		effectiveValid  bool
		doneCh          = make(chan error, 1)
		finishOnce      sync.Once
	)
	finish := func(err error) {
		finished = true
		finishOnce.Do(func() {
			doneCh <- err
		})
	}

	srv := server.New(noopLogger{})
	err = srv.Start(server.StartSettings{
		Settings: server.Settings{
			Callbacks: types.Callbacks{
				OnConnecting: func(*http.Request) types.ConnectionResponse {
					return types.ConnectionResponse{
						Accept:         true,
						HTTPStatusCode: http.StatusOK,
						ConnectionCallbacks: types.ConnectionCallbacks{
							OnMessage: func(_ context.Context, _ types.Connection, msg *protobufs.AgentToServer) *protobufs.ServerToAgent {
								mu.Lock()
								defer mu.Unlock()

								// Freeze report once steady-state assertions finish so shutdown
								// Health{Healthy: false} frames do not overwrite the result.
								if finished {
									return &protobufs.ServerToAgent{InstanceUid: msg.GetInstanceUid()}
								}

								if ad := msg.GetAgentDescription(); ad != nil {
									for _, kv := range ad.GetIdentifyingAttributes() {
										switch kv.GetKey() {
										case "service.name":
											report.CollectorServiceName = kv.GetValue().GetStringValue()
										case "service.version":
											report.CollectorServiceVersion = kv.GetValue().GetStringValue()
										}
									}
								}

								if rcs := msg.GetRemoteConfigStatus(); rcs != nil {
									report.RemoteConfigStatus = rcs.GetStatus().String()
									if bytes.Equal(rcs.GetLastRemoteConfigHash(), configHash[:]) {
										switch rcs.GetStatus() {
										case protobufs.RemoteConfigStatuses_RemoteConfigStatuses_APPLIED:
											applied = true
										case protobufs.RemoteConfigStatuses_RemoteConfigStatuses_FAILED:
											finish(fmt.Errorf("collector rejected remote config: %s", rcs.GetErrorMessage()))
										}
									}
								}

								if ec := msg.GetEffectiveConfig(); ec != nil && ec.GetConfigMap() != nil {
									if item, ok := ec.GetConfigMap().GetConfigMap()[""]; ok && len(item.GetBody()) > 0 {
										var parsed map[string]any
										if yErr := yaml.Unmarshal(item.GetBody(), &parsed); yErr == nil {
											if exts, ok := parsed["extensions"].(map[string]any); ok {
												if _, hasOpAMP := exts["opamp"]; hasOpAMP {
													effectiveValid = true
													report.EffectiveConfigValid = true
												}
											}
										}
									}
								}

								if h := msg.GetHealth(); h != nil {
									report.Healthy = h.GetHealthy()
									if applied && h.GetHealthy() {
										healthyAfterApp = true
									}
								}

								if applied && healthyAfterApp && effectiveValid && report.CollectorServiceVersion != "" {
									finish(nil)
								}

								return &protobufs.ServerToAgent{
									InstanceUid: msg.GetInstanceUid(),
									RemoteConfig: &protobufs.AgentRemoteConfig{
										Config: &protobufs.AgentConfigMap{
											ConfigMap: map[string]*protobufs.AgentConfigObject{
												"fleet-canary.yaml": {
													Body:        remoteBody,
													ContentType: "text/yaml",
												},
											},
										},
										ConfigHash: configHash[:],
									},
								}
							},
						},
					}
				},
			},
		},
		ListenEndpoint: serverAddr,
		ListenPath:     "/v1/opamp",
	})
	if err != nil {
		return report, fmt.Errorf("start mock OpAMP server: %w", err)
	}
	stopServer := sync.OnceFunc(func() {
		stopCtx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
		defer cancel()
		_ = srv.Stop(stopCtx)
	})
	defer stopServer()

	var localConfigs []string
	if strings.TrimSpace(localCfgCSV) != "" {
		for _, p := range strings.Split(localCfgCSV, ",") {
			if trimmed := strings.TrimSpace(p); trimmed != "" {
				localConfigs = append(localConfigs, trimmed)
			}
		}
	}

	supCfg := map[string]any{
		"server": map[string]any{
			"endpoint": fmt.Sprintf("ws://%s/v1/opamp", serverAddr),
			"tls": map[string]any{
				"insecure": true,
			},
		},
		"capabilities": map[string]any{
			"accepts_remote_config":        true,
			"reports_effective_config":     true,
			"reports_health":               true,
			"reports_own_metrics":          true,
			"reports_available_components": true,
		},
		"storage": map[string]any{
			"directory": storageDir,
		},
		"agent": map[string]any{
			"executable":           collectorBin,
			"passthrough_logs":     true,
			"validate_config":      true,
			"bootstrap_timeout":    "8s",
			"config_apply_timeout": "10s",
			"config_files":         localConfigs,
		},
	}

	supCfgBytes, err := yaml.Marshal(supCfg)
	if err != nil {
		return report, fmt.Errorf("marshal supervisor config: %w", err)
	}
	supCfgPath := filepath.Join(tmpDir, "supervisor.yaml")
	if err := os.WriteFile(supCfgPath, supCfgBytes, 0o600); err != nil {
		return report, fmt.Errorf("write supervisor config: %w", err)
	}

	var supLogs syncBuffer
	cmd := exec.Command(supervisorBin, "--config", supCfgPath)
	cmd.Stdout = &supLogs
	cmd.Stderr = &supLogs
	if err := cmd.Start(); err != nil {
		return report, fmt.Errorf("start supervisor: %w", err)
	}

	exitCh := make(chan error, 1)
	go func() {
		exitCh <- cmd.Wait()
	}()

	var smokeErr error
	timer := time.NewTimer(timeout)
	defer timer.Stop()

	select {
	case smokeErr = <-doneCh:
	case procErr := <-exitCh:
		mu.Lock()
		finished = true
		snap := report
		mu.Unlock()
		stopServer()
		smokeErr = fmt.Errorf("supervisor exited prematurely (%v):\n%s", procErr, tailLines(supLogs.String(), 25))
		return snap, smokeErr
	case <-timer.C:
		mu.Lock()
		finished = true
		mu.Unlock()
		smokeErr = fmt.Errorf("timed out after %s waiting for healthy APPLIED state:\n%s", timeout, tailLines(supLogs.String(), 25))
	}

	_ = cmd.Process.Signal(syscall.SIGTERM)
	cleanShutdown := false
	select {
	case shutdownErr := <-exitCh:
		if shutdownErr == nil {
			cleanShutdown = true
		} else {
			var exitErr *exec.ExitError
			if errors.As(shutdownErr, &exitErr) && exitErr.ExitCode() == 0 {
				cleanShutdown = true
			} else if smokeErr == nil {
				smokeErr = fmt.Errorf("supervisor unclean shutdown: %w", shutdownErr)
			}
		}
	case <-time.After(10 * time.Second):
		_ = cmd.Process.Kill()
		<-exitCh
		if smokeErr == nil {
			smokeErr = errors.New("supervisor did not exit within 10s after SIGTERM")
		}
	}

	stopServer()
	mu.Lock()
	report.CleanShutdown = cleanShutdown
	snap := report
	mu.Unlock()

	if smokeErr != nil {
		return snap, smokeErr
	}
	return snap, nil
}

func tailLines(s string, maxLines int) string {
	lines := strings.Split(strings.TrimSpace(s), "\n")
	if len(lines) <= maxLines {
		return strings.Join(lines, "\n")
	}
	return strings.Join(lines[len(lines)-maxLines:], "\n")
}
```

Compile it with:

```bash
go mod tidy && go vet ./... && go build -o ./bin/opamp-compat-smoke .
```

### Step 2: Wire All Four Gates into `check-opamp-compat.sh`

Save the following wrapper script as `scripts/check-opamp-compat.sh`. It works on both Linux and macOS (including macOS Bash 3.2), requires no third-party YAML CLI, and runs Gates 1 through 4 in sequence:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Pre-upgrade compatibility gate for an (opampsupervisor, otelcol) binary pair.
# Gates:
#   1. Binary provenance and version skew check (go version -m + otelcol --version)
#   2. Collector component inventory and CLI contract (components, featuregate, validate)
#   3. Synthetic Supervisor-injected config dry-run (otelcol validate)
#   4. Optional live bootstrap + remote config smoke test (opamp-compat-smoke)

SUPERVISOR_BIN="${1:-}"
COLLECTOR_BIN="${2:-}"
REMOTE_CONFIG="${3:-}"
REQUIRED_COMPONENTS="${REQUIRED_COMPONENTS:-extensions:opamp,exporters:otlp_http}"
MAX_MINOR_SKEW="${MAX_MINOR_SKEW:-2}"
SMOKE_BIN="${SMOKE_BIN:-}"
LOCAL_CONFIGS="${LOCAL_CONFIGS:-}"

if [[ -z "$SUPERVISOR_BIN" || -z "$COLLECTOR_BIN" || -z "$REMOTE_CONFIG" ]]; then
  echo "Usage: $0 <opampsupervisor-bin> <otelcol-bin> <remote-config.yaml>" >&2
  exit 2
fi

for f in "$SUPERVISOR_BIN" "$COLLECTOR_BIN" "$REMOTE_CONFIG"; do
  if [[ ! -e "$f" ]]; then
    echo "ERROR: path not found: $f" >&2
    exit 2
  fi
done

echo "=== Gate 1: Binary Provenance and Version Skew ==="
COLLECTOR_VER_LINE="$("$COLLECTOR_BIN" --version 2>&1)"
COLLECTOR_VER="$(printf '%s\n' "$COLLECTOR_VER_LINE" | awk '{for (i=1; i<=NF; i++) {tok=$i; sub(/^v/, "", tok); if (tok ~ /^[0-9]+\.[0-9]+\.[0-9]+/) {print tok; exit}}}')"
if [[ -z "$COLLECTOR_VER" ]]; then
  echo "FAIL [Gate 1]: could not parse Collector version from: $COLLECTOR_VER_LINE" >&2
  exit 1
fi

SUPERVISOR_VER="unknown"
OPAMP_GO_VER="unknown"
if command -v go >/dev/null 2>&1; then
  MOD_INFO="$(go version -m "$SUPERVISOR_BIN" 2>/dev/null || true)"
  SUPERVISOR_VER="$(printf '%s\n' "$MOD_INFO" | awk '$1=="mod" {sub(/^v/, "", $3); sub(/\+.*$/, "", $3); print $3; exit}')"
  OPAMP_GO_VER="$(printf '%s\n' "$MOD_INFO" | awk '$1=="dep" && $2=="github.com/open-telemetry/opamp-go" {print $3; exit}')"
fi

echo "  Supervisor version : ${SUPERVISOR_VER:-unknown} (opamp-go: ${OPAMP_GO_VER:-unknown})"
echo "  Collector version  : $COLLECTOR_VER ($COLLECTOR_VER_LINE)"

if [[ "$SUPERVISOR_VER" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ && "$COLLECTOR_VER" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
  SUP_MAJOR="$(printf '%s' "$SUPERVISOR_VER" | cut -d. -f1)"
  COL_MAJOR="$(printf '%s' "$COLLECTOR_VER" | cut -d. -f1)"
  if (( 10#$SUP_MAJOR != 10#$COL_MAJOR )); then
    echo "FAIL [Gate 1]: major version mismatch (Supervisor $SUPERVISOR_VER vs Collector $COLLECTOR_VER)" >&2
    exit 1
  fi
  SUP_MINOR="$(printf '%s' "$SUPERVISOR_VER" | cut -d. -f2)"
  COL_MINOR="$(printf '%s' "$COLLECTOR_VER" | cut -d. -f2)"
  SKEW=$(( 10#$SUP_MINOR - 10#$COL_MINOR ))
  if (( SKEW < 0 )); then
    SKEW=$(( -SKEW ))
  fi
  echo "  Minor version skew : $SKEW (max allowed: $MAX_MINOR_SKEW)"
  if (( SKEW > MAX_MINOR_SKEW )); then
    echo "FAIL [Gate 1]: minor version skew ($SKEW) exceeds policy limit ($MAX_MINOR_SKEW)" >&2
    exit 1
  fi
else
  echo "  WARN: skipping numeric skew check (go toolchain unavailable or non-semver build)"
fi

echo "=== Gate 2: Collector Components and CLI Contract ==="
if ! "$COLLECTOR_BIN" validate --help >/dev/null 2>&1; then
  echo "FAIL [Gate 2]: Collector binary does not support the 'validate' subcommand" >&2
  exit 1
fi

FG_OUT="$("$COLLECTOR_BIN" featuregate 2>&1)" || {
  echo "FAIL [Gate 2]: Collector binary failed on 'featuregate' subcommand" >&2
  exit 1
}

HAS_ALLOW_NO_PIPELINES=0
if printf '%s\n' "$FG_OUT" | awk 'NR>1 && $1=="service.AllowNoPipelines" {found=1} END {exit !found}'; then
  HAS_ALLOW_NO_PIPELINES=1
  echo "  Feature gate       : service.AllowNoPipelines detected"
else
  echo "  Feature gate       : service.AllowNoPipelines NOT found (nop receiver + exporter required)"
  REQUIRED_COMPONENTS="${REQUIRED_COMPONENTS},receivers:nop,exporters:nop"
fi

COMPONENTS_YAML="$("$COLLECTOR_BIN" components 2>&1)" || {
  echo "FAIL [Gate 2]: Collector binary failed on 'components' subcommand" >&2
  exit 1
}

IFS=',' read -r -a REQ_LIST <<< "$REQUIRED_COMPONENTS"
for req in "${REQ_LIST[@]}"; do
  section="${req%%:*}"
  comp_name="${req#*:}"
  if ! printf '%s\n' "$COMPONENTS_YAML" | awk -v sec="${section}:" -v target="$comp_name" '
    $0 == sec {in_sec=1; next}
    in_sec && /^[^[:space:]]/ {in_sec=0}
    in_sec && $1 == "-" && $2 == "name:" && $3 == target {found=1; exit}
    END {exit !found}
  '; then
    echo "FAIL [Gate 2]: required component '${section}/${comp_name}' missing from Collector build" >&2
    exit 1
  fi
  echo "  Component OK       : ${section}/${comp_name}"
done

echo "=== Gate 3: Synthetic Supervisor-Injected Config Validation ==="
TMP_DIR="$(mktemp -d "${TMPDIR:-/tmp}/opamp-compat-XXXXXX")"
trap 'rm -rf "$TMP_DIR"' EXIT

# Mirrors cmd/opampsupervisor/supervisor/templates/opampextension.yaml + nooptelemetry.yaml (v0.166.0)
cat <<'EOF' > "$TMP_DIR/injected-opamp.yaml"
extensions:
  opamp:
    instance_uid: "0193a8b4-7c2d-7e8f-a123-456789abcdef"
    server:
      ws:
        endpoint: "ws://127.0.0.1:4320/v1/opamp"
        tls:
          insecure: true
    ppid: 12345
    ppid_poll_interval: 5s
    capabilities:
      reports_available_components: true
    agent_description:
      include_resource_attributes: true
service:
  extensions: [opamp]
  telemetry:
    metrics:
      level: none
    resource:
      attributes:
        - name: service.instance.id
          value: "0193a8b4-7c2d-7e8f-a123-456789abcdef"
EOF

VALIDATE_ARGS=(validate)
if [[ -n "$LOCAL_CONFIGS" ]]; then
  IFS=',' read -r -a LOCAL_LIST <<< "$LOCAL_CONFIGS"
  for lcfg in "${LOCAL_LIST[@]}"; do
    lcfg="${lcfg#"${lcfg%%[![:space:]]*}"}"
    lcfg="${lcfg%"${lcfg##*[![:space:]]}"}"
    [[ -z "$lcfg" ]] && continue
    if [[ ! -e "$lcfg" ]]; then
      echo "ERROR: local config path not found: $lcfg" >&2
      exit 2
    fi
    VALIDATE_ARGS+=("--config=$lcfg")
  done
fi
VALIDATE_ARGS+=("--config=$TMP_DIR/injected-opamp.yaml" "--config=$REMOTE_CONFIG")
if (( HAS_ALLOW_NO_PIPELINES == 1 )); then
  VALIDATE_ARGS+=("--feature-gates" "service.AllowNoPipelines")
fi

if ! VALIDATE_OUT="$("$COLLECTOR_BIN" "${VALIDATE_ARGS[@]}" 2>&1)"; then
  echo "FAIL [Gate 3]: Collector rejected Supervisor-injected + fleet config:" >&2
  printf '%s\n' "$VALIDATE_OUT" >&2
  exit 1
fi
echo "  Synthetic validate : PASS"

if [[ -n "$SMOKE_BIN" ]]; then
  echo "=== Gate 4: Live Ephemeral OpAMP Handshake Smoke Test ==="
  SMOKE_ARGS=(-supervisor "$SUPERVISOR_BIN" -collector "$COLLECTOR_BIN" -remote-config "$REMOTE_CONFIG")
  if [[ -n "$LOCAL_CONFIGS" ]]; then
    SMOKE_ARGS+=(-local-configs "$LOCAL_CONFIGS")
  fi
  "$SMOKE_BIN" "${SMOKE_ARGS[@]}"
fi

echo "ALL COMPATIBILITY GATES PASSED"
```

### Step 3: Live Results Across Compatible and Broken Binary Pairs

Running this exact harness against official `opentelemetry-collector-releases` binaries demonstrates how each gate intercepts a distinct real-world failure mode before rollout:

#### Passing Pair: `opampsupervisor v0.166.0` + `otelcol-contrib v0.166.0` (with v0.3 Local Resource Config)

```bash
SMOKE_BIN=./bin/opamp-compat-smoke \
LOCAL_CONFIGS=./configs/local-v03-resource.yaml \
./scripts/check-opamp-compat.sh \
  ./bin/opampsupervisor-0.166.0 \
  ./bin/otelcol-contrib-0.166.0 \
  ./configs/fleet-remote.yaml
```

```text
=== Gate 1: Binary Provenance and Version Skew ===
  Supervisor version : 0.166.0 (opamp-go: v0.25.0)
  Collector version  : 0.166.0 (otelcol-contrib version 0.166.0)
  Minor version skew : 0 (max allowed: 2)
=== Gate 2: Collector Components and CLI Contract ===
  Feature gate       : service.AllowNoPipelines detected
  Component OK       : extensions/opamp
  Component OK       : exporters/otlp_http
=== Gate 3: Synthetic Supervisor-Injected Config Validation ===
  Synthetic validate : PASS
=== Gate 4: Live Ephemeral OpAMP Handshake Smoke Test ===
{
  "supervisor_module_version": "v0.166.0+dirty",
  "supervisor_opamp_go_version": "v0.25.0",
  "collector_service_name": "otelcol-contrib",
  "collector_service_version": "0.166.0",
  "remote_config_status": "RemoteConfigStatuses_APPLIED",
  "healthy": true,
  "effective_config_valid": true,
  "clean_shutdown": true
}
ALL COMPATIBILITY GATES PASSED
```

#### Caught at Gate 2: `opampsupervisor v0.166.0` + Core `otelcol v0.166.0` (Missing `opamp` Extension)

```text
=== Gate 1: Binary Provenance and Version Skew ===
  Supervisor version : 0.166.0 (opamp-go: v0.25.0)
  Collector version  : 0.166.0 (otelcol version 0.166.0)
  Minor version skew : 0 (max allowed: 2)
=== Gate 2: Collector Components and CLI Contract ===
  Feature gate       : service.AllowNoPipelines detected
FAIL [Gate 2]: required component 'extensions/opamp' missing from Collector build
```

#### Caught at Gate 1 and Gate 3: `opampsupervisor v0.166.0` + `otelcol-contrib v0.145.0`

With the default `MAX_MINOR_SKEW=2`, Gate 1 rejects the 21-minor-version gap immediately. Even if you relax `MAX_MINOR_SKEW=30`, Gate 3 catches the v0.3 `service.telemetry.resource.attributes` incompatibility immediately:

```text
=== Gate 3: Synthetic Supervisor-Injected Config Validation ===
FAIL [Gate 3]: Collector rejected Supervisor-injected + fleet config:
Error: failed to get config: cannot unmarshal the configuration: decoding failed due to the following error(s):

'service.telemetry.resource[attributes]' expected type 'string', got unconvertible type '[]interface {}'
```

#### Caught at Gate 4: `opampsupervisor v0.152.0` + `otelcol-contrib v0.166.0` (Issue `#48365`)

Static `otelcol validate` passes when `otelcol-contrib v0.166.0` reads the v0.3 local config alone, because `v0.166.0` supports v0.3 resource attributes. Gate 4 launches the real `opampsupervisor v0.152.0` binary and catches the runtime merge collision immediately:

```text
Error: service::telemetry::resource: resource::attributes cannot be used together with legacy inline resource attributes
Could not report OpAMP remote config status | error: ReportsRemoteConfig capability is not set
```

Notice the double failure Gate 4 exposed: `v0.152.0` not only generated an unstartable `effective.yaml`, it also could not report `RemoteConfigStatuses_FAILED` back to the OpAMP server without the older `reports_remote_config` capability key enabled.

---

## Pre-Cutover Checks on Existing Fleet Hosts

Before starting Wave 1 on live hosts that already have persisted state in `/var/lib/otelcol/supervisor`, run two host-side checks in addition to your CI gates:

1. **Validate the live `effective.yaml` against the candidate Collector binary** before stopping the running Supervisor:

```bash
/opt/otelcol/staging/otelcol-contrib-0.166.0 validate \
  --config=/var/lib/otelcol/supervisor/effective.yaml \
  --feature-gates=service.AllowNoPipelines
```

If that command fails, a deprecated key is sitting inside either `agent.config_files` or the cached `last_recv_remote_config.dat` payload. Push a cleaned remote config from your OpAMP server while the old Collector is still healthy so `last_working_remote_config.dat` updates before you swap binaries.

2. **Keep Supervisor and Collector upgrades paired within a tight wave plan**, upgrading both binaries together (or keeping skew `<= 2` minor versions with `agent.validate_config: true` and `agent.automatic_config_rollback: true` enabled). While Supervisor `v0.158.0+` concatenates `service.extensions` during merge, older Supervisors (`<= v0.157.0`) or a local `extensions.opamp` block can still drop or hijack the Supervisor's injected `opamp` extension (see [How to Keep the OpAMP Extension When Adding Collector Extensions Locally](https://oneuptime.com/blog/post/2026-12-03-opamp-keep-extension-local-extensions/view)).

| Rollout Wave | Scope | Soak Window | Required Promotion Criteria | Automatic Rollback Trigger |
| --- | --- | --- | --- | --- |
| **Wave 0 (CI)** | Ephemeral lab runner | Single run (< 1 min) | Gates 1-4 exit `0`; zero orphan processes | Block artifact promotion |
| **Wave 1 (Canary)** | 1-5% of hosts (`deployment.rollout.ring: canary`) | 30-60 min | `supervisor.agent.health_status == 1`, `fallback_status == 0`, `service.version` updated, zero export drop delta | Revert package pair if any canary fails health > 2 min |
| **Wave 2 (Regional)** | 20% of fleet (one AZ or cluster) | 2-4 hours | Stable Collector RSS memory, zero `otelcol_process_uptime` resets, clean remote config dry push | Halt rollout and restore previous Supervisor + Collector binaries |
| **Wave 3 (Full Fleet)** | Remaining 75-80% in batches | Ongoing | Fleet-wide `service.version` convergence and steady pipeline throughput | Freeze remaining batches and roll back failed batch |

---

## Verifying Canary Fleet Health in OneUptime Before Wave 2

In `v0.166.0`, the OpAMP Supervisor exposes two internal OpenTelemetry metrics (`cmd/opampsupervisor/supervisor/telemetry/metrics.go`):

- `supervisor.agent.health_status`: `1` when the managed Collector reports healthy over local OpAMP, `0` when unhealthy (initialized to `0` at startup).
- `supervisor.agent.fallback_status`: `1` when the Supervisor has fallen back to `agent.startup_fallback_configs`, `0` (or unset until fallback is triggered) during normal OpAMP operation.

Even better, setting `agent.description.include_supervisor_instance_id: true` stamps `supervisor.service.instance.id` onto the managed Collector's own telemetry resource so you can correlate Supervisor health directly with Collector uptime and exporter drops inside [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry).

```mermaid
sequenceDiagram
    participant Sup as Canary OpAMP Supervisor (v0.166.0)
    participant Col as Managed Collector (v0.166.0)
    participant OU as OneUptime OTLP (oneuptime.com/otlp)
    participant SRE as Rollout Gate / Alert

    Sup->>Col: Start Collector with effective.yaml and supervisor.service.instance.id
    Col-->>Sup: Local OpAMP Health{Healthy: true} + AgentDescription{service.version: 0.166.0}
    Sup->>OU: OTLP/HTTP metrics (supervisor.agent.health_status, supervisor.agent.fallback_status)
    Col->>OU: OTLP/HTTP telemetry (otelcol_process_uptime, otelcol_exporter_send_failed_*)
    SRE->>OU: Compare canary ring vs baseline ring metrics
    alt Healthy and zero export regression
        SRE->>SRE: Promote upgrade to Wave 2
    else Health == 0 or fallback == 1 or crash-loop
        SRE->>SRE: Halt rollout and roll back canary pair
    end
```

Configure the canary Supervisor (`supervisor.yaml`) to ship its internal metrics directly to OneUptime over OTLP/HTTP while tagging the rollout ring:

```yaml
server:
  endpoint: wss://opamp.internal.example/v1/opamp

capabilities:
  accepts_remote_config: true
  accepts_restart_command: true
  reports_effective_config: true
  reports_health: true
  reports_own_metrics: true
  reports_available_components: true
  reports_heartbeat: true

storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /usr/local/bin/otelcol-contrib
  passthrough_logs: true
  validate_config: true
  automatic_config_rollback: true
  bootstrap_timeout: 5s
  config_apply_timeout: 15s
  stop_grace_period: 10s
  description:
    include_resource_attributes: true
    include_supervisor_instance_id: true
    non_identifying_attributes:
      deployment.rollout.ring: canary

telemetry:
  logs:
    level: info
  metrics:
    level: detailed
    readers:
      - periodic:
          interval: 30000
          exporter:
            otlp:
              protocol: http/protobuf
              endpoint: https://oneuptime.com/otlp/v1/metrics
              headers:
                - name: x-oneuptime-token
                  value: "${env:ONEUPTIME_OTLP_TOKEN}"
  resource:
    attributes:
      - name: service.name
        value: opamp-supervisor
      - name: deployment.rollout.ring
        value: canary
```

And in your fleet remote Collector configuration, export both application signals and Collector telemetry using the canonical `otlp_http` exporter:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    send_batch_size: 1024
    timeout: 5s

exporters:
  otlp_http:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_OTLP_TOKEN}"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http]
```

During the Wave 1 soak window in OneUptime, verify four concrete signals comparing `deployment.rollout.ring = canary` against your baseline ring before promoting Wave 2:

1. **Supervisor health stays pinned at `1`**: Every canary instance reports `supervisor.agent.health_status == 1` and `supervisor.agent.fallback_status == 0`.
2. **Collector version converged cleanly**: Every canary Collector's `service.version` matches the target release (`0.166.0`) and links back via `supervisor.service.instance.id`.
3. **Zero crash-loops**: `otelcol_process_uptime` increases monotonically across the soak window with no unexpected resets.
4. **No exporter regressions**: `otelcol_exporter_send_failed_spans`, `otelcol_exporter_send_failed_metric_points`, and `otelcol_exporter_send_failed_log_records` stay flat relative to baseline hosts.

---

## Summary

Because the OpenTelemetry OpAMP Supervisor and Collector `opamp` extension are both alpha components without an enforced upstream compatibility matrix yet ([#48739](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48739)), safe fleet upgrades depend on verifying their actual runtime contracts rather than assuming backward compatibility:

- Inspect `opampsupervisor` binary versions with `go version -m` (or Go `debug/buildinfo`) since `--version` is not defined, and keep Supervisor and Collector binaries within a tight release window (ideally paired releases, and no more than 2 minor versions apart).
- Verify compiled Collector components (`otelcol components`) and CLI subcommands (`featuregate`, `validate`) before packaging custom OCB builds - especially `extensions/opamp` and `nop`.
- Run both a synthetic `otelcol validate` check against the Supervisor's injected `opampextension.yaml` schema and a live ephemeral OpAMP handshake smoke test (`opamp-compat-smoke`) with your actual local compliance configs and representative remote configs.
- Validate existing `storage.directory/effective.yaml` files before cutover, roll out in canary waves, and gate promotion on live `supervisor.agent.health_status`, `supervisor.agent.fallback_status`, and Collector exporter telemetry in OneUptime.

### References and Related Reading

- [opentelemetry-collector-contrib#48739: Define Supervisor and Collector compatibility policy](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48739)
- [opentelemetry-collector-contrib#48365: Supervisor fails to start agent when config file contains new v0.3 resource format](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48365)
- [opentelemetry-collector-contrib#48042: opampextension ReportsHeartbeat capability support](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48042)
- [opentelemetry-collector-contrib#47272: Implement Package Upgrades in the Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/47272)
- [OpAMP Supervisor README (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md)
- [OpAMP Supervisor Specification (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md)
- [OpAMP Extension README (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/README.md)
- [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view)
- [How to Validate OpAMP Remote Configs Without a Stale effective.yaml](https://oneuptime.com/blog/post/2026-12-03-opamp-validate-remote-config-stale-effective/view)
- [How to Connect the Collector OpAMP Extension Through a Unix Domain Socket](https://oneuptime.com/blog/post/2026-12-07-connect-otel-collector-opamp-extension-unix-domain-socket/view)
- [Verify Server-Requested Heartbeat Intervals in the OTel OpAMP Extension](https://oneuptime.com/blog/post/2026-12-07-verify-server-requested-heartbeat-intervals-opamp-extension/view)
