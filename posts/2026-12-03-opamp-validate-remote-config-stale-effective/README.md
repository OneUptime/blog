# How to Validate OpAMP Remote Configs Without a Stale effective.yaml

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, OpenTelemetry Collector, Configuration, Observability

Description: Catch broken OpAMP remote configs before restarting the Collector by enabling validate_config on v0.160.0+ and avoiding stale effective.yaml merges.

You run OpenTelemetry Collectors under the [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor) and turn on `agent::validate_config: true` so a bad remote configuration never takes down a live Collector. Then someone pushes a remote config whose metrics pipeline references an exporter that does not exist under `exporters:`.

You expect the Supervisor to reject it and leave the Collector alone. Instead, the Supervisor logs `Config validation succeeded`, overwrites `effective.yaml`, restarts the Collector, and drops it into a crash loop.

This post explains why a stale `effective.yaml` can silently mask broken remote configs, which Supervisor version fixes it, three validation traps that still exist in **v0.166.0**, and how to validate remote configs in CI without ever touching a host's `effective.yaml`. Everything below was reproduced locally against official `opampsupervisor` **v0.159.0** and **v0.166.0** binaries with `otelcol-contrib` **v0.166.0** and a local OpAMP server built with `opamp-go` v0.25.0. Both the Supervisor and the Collector's OpAMP extension are **alpha**, so check the release notes again when you upgrade.

## The Symptom: Validation Passes, Then the Collector Crash-Loops

Suppose a Collector is running cleanly with a working remote config that exports metrics to `debug` (or your production OTLP exporter). Then the OpAMP server pushes an updated remote config with a typo in the pipeline exporter list:

```yaml
# Broken remote config pushed by the OpAMP server
extensions:
  health_check:
    endpoint: 127.0.0.1:13133
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
exporters:
  debug:
    verbosity: basic
service:
  extensions: [health_check, opamp]
  pipelines:
    metrics:
      receivers: [otlp]
      exporters: [otlp_http/missing_backend]
```

With `agent::validate_config: true` on `opampsupervisor` **v0.159.0**, the Supervisor validates the candidate file, declares victory, overwrites `<storage::directory>/effective.yaml`, and immediately crashes the Collector:

```text
{"level":"debug","logger":"supervisor","caller":"commander/commander.go:112","msg":"Validating agent config","config":"/var/lib/otelcol/supervisor/validate-config-1897219454.yaml"}
{"level":"debug","logger":"supervisor","caller":"commander/commander.go:127","msg":"Config validation succeeded"}
{"level":"debug","logger":"supervisor","caller":"supervisor/supervisor.go:2270","msg":"Configuration validation succeeded"}
{"level":"debug","logger":"supervisor","caller":"commander/commander.go:147","msg":"Agent process started","pid":76448}
{"level":"debug","logger":"supervisor","caller":"supervisor/supervisor.go:2060","msg":"Agent process exited unexpectedly. Will restart in a bit...","pid":76448,"exit_code":1}
{"level":"info","logger":"supervisor","caller":"supervisor/supervisor.go:2079","msg":"Agent crashed during config application, reporting FAILED status"}
```

Inside `effective.yaml`, `service::pipelines::metrics::exporters` now points to `otlp_http/missing_backend`, and the Collector keeps exiting with status `1` on every 5-second restart timer:

```text
Error: invalid configuration: service::pipelines::metrics: references exporter "otlp_http/missing_backend" which is not configured
```

You can reproduce the exact same false positive by hand with `otelcol-contrib validate`. Watch what happens when you pass the broken candidate config alone versus passing the stale working `effective.yaml` right after it:

```bash
# 1. Candidate config alone (what should happen)
otelcol-contrib validate --config validate-config-candidate.yaml
echo "Exit code: $?"

# 2. Candidate followed by stale effective.yaml (what v0.149.0-v0.159.0 actually ran)
otelcol-contrib validate \
  --config validate-config-candidate.yaml \
  --config effective.yaml
echo "Exit code: $?"
```

Actual output from `otelcol-contrib` v0.166.0:

```text
Error: service::pipelines::metrics: references exporter "otlp_http/missing_backend" which is not configured
Exit code: 1

Exit code: 0
```

Passing the stale `effective.yaml` second turned an exit code `1` into an exit code `0`.

## Why a Stale effective.yaml Masks Invalid Remote Configs

Config validation before applying remote configs was added in **v0.149.0** via [issue #41068](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/41068) and [PR #46144](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/46144). The setting is `agent::validate_config` (a boolean that defaults to `false`), defined in [`supervisor/config/config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L226). As of `v0.166.0`, the flag is still missing from the [Supervisor specification README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md), so many operators only discover it in the source or changelog.

When `validate_config: true` is set, the Supervisor merges all local `config_files`, injected OpAMP snippets, and the incoming remote config in memory, writes that candidate YAML to `<storage::directory>/validate-config-*.yaml`, and runs `<agent::executable> validate`.

In **v0.149.0 through v0.159.0**, [`Commander.ValidateConfig`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.159.0/cmd/opampsupervisor/supervisor/commander/commander.go#L111-L115) constructed the command line like this:

```go
// v0.149.0 - v0.159.0 (buggy)
args := slices.Concat([]string{"validate", "--config", configPath}, c.args, c.cfg.Arguments)
```

The bug was `c.args`. When the Supervisor builds its `Commander`, `c.args` holds the flags used to start the live Collector: `--config <storage::directory>/effective.yaml` plus `--feature-gates service.AllowNoPipelines`. Appending `c.args` meant the Supervisor actually ran:

```text
otelcol-contrib validate \
  --config /var/lib/otelcol/supervisor/validate-config-1897219454.yaml \
  --config /var/lib/otelcol/supervisor/effective.yaml \
  --feature-gates service.AllowNoPipelines
```

In the OpenTelemetry Collector, [`confmap.Resolver.Resolve`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/resolver.go#L170-L186) loads `--config` URIs in order and merges each later file on top of the previous map. Later files overwrite scalar values and replace YAML lists wholesale. Because the stale, previously working `effective.yaml` came **after** `validate-config-*.yaml`, its valid `service::pipelines::metrics::exporters: [debug]` list silently overwrote the broken `[otlp_http/missing_backend]` list during validation.

[Issue #50153](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50153) reported this exact bug, and [PR #50154](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50154) fixed it in **v0.160.0**. In [`Commander.ValidateConfig` on v0.166.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go#L130-L148), `c.args` is gone and only explicit `additionalArgs` (`--feature-gates ...`) and `agent::args` are appended:

```go
// v0.160.0 - v0.166.0 (fixed)
func (c *Commander) ValidateConfig(ctx context.Context, configPath string, additionalArgs ...string) error {
	c.logger.Debug("Validating agent config", zap.String("config", configPath))

	args := slices.Concat([]string{"validate", "--config", configPath}, additionalArgs, c.cfg.Arguments)
```

```mermaid
flowchart LR
    subgraph Old["Pre-v0.160.0 (Bug #50153)"]
        A1["validate-config-*.yaml (exporters: missing_backend)"] --> M1["confmap merge"]
        E1["Stale effective.yaml (exporters: debug)"] --> M1
        M1 --> R1["Validates exporters: debug (exit 0)"]
        R1 --> C1["Overwrites effective.yaml and crash-loops"]
    end

    subgraph Fixed["v0.160.0+ (v0.166.0 verified)"]
        A2["validate-config-*.yaml (exporters: missing_backend)"] --> M2["confmap merge"]
        F2["--feature-gates only (no effective.yaml)"] --> M2
        M2 --> R2["Detects missing_backend (exit 1)"]
        R2 --> C2["effective.yaml untouched, Collector stays up"]
    end
```

Here is how validation behaves across Supervisor releases:

| Supervisor Version | `agent::validate_config` Available | Command Passed to Collector | Stale `effective.yaml` Masks Errors |
|---|---|---|---|
| `v0.148.0` and earlier | No | None (applies directly) | N/A |
| `v0.149.0` to `v0.159.0` | Yes (default `false`) | `validate --config <temp> --config effective.yaml <gates> <agent.args>` | Yes ([issue #50153](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50153)) |
| `v0.160.0` to `v0.166.0` | Yes (default `false`) | `validate --config <temp> <gates> <agent.args>` | No, unless `--config` is placed in `agent::args` |

## Fix 1: Upgrade to v0.160.0+ and Pair validate_config with Rollback

Upgrade the Supervisor binary (or container image `ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-opampsupervisor:0.166.0`, noting GHCR tags omit the `v` prefix) to at least **v0.160.0** (current release: **v0.166.0**). Then enable both `validate_config` and `automatic_config_rollback`, and add `collector_crash_log_snippet_kib` so runtime failures that slip past static validation still surface in OpAMP status reports:

```yaml
# /etc/otelcol/supervisor.yaml (verified on v0.166.0)
server:
  endpoint: wss://opamp.example.com/v1/opamp

capabilities:
  accepts_remote_config: true
  reports_effective_config: true
  reports_health: true
  reports_own_metrics: true

storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /opt/otelcol/bin/otelcol-contrib
  validate_config: true
  automatic_config_rollback: true
  collector_crash_log_snippet_kib: 4
  config_files:
    - /etc/otelcol/base.yaml
    - $OPAMP_EXTENSION_CONFIG
    - $OWN_TELEMETRY_CONFIG
    - $REMOTE_CONFIG
    - /etc/otelcol/compliance.yaml
  # Keep --config out of agent::args. Reserve args for flags like --feature-gates.
  args: []

telemetry:
  logs:
    level: info
```

Notice the placement of `$OPAMP_EXTENSION_CONFIG` and `$REMOTE_CONFIG` under `agent::config_files`. If you layer local files with remote config, make sure your merge order protects compliance rules (see [how to keep local compliance settings from being overwritten by OpAMP](https://oneuptime.com/blog/post/2026-12-03-opamp-local-compliance-config-precedence/view)) and keeps the injected `opamp` extension intact (see [how to keep the OpAMP extension when adding Collector extensions locally](https://oneuptime.com/blog/post/2026-12-03-opamp-keep-extension-local-extensions/view)).

On **v0.166.0**, [`composeMergedConfig`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1884-L1899) runs [`validateConfig`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2315-L2350) **before** updating in-memory `cfgState` or writing `effective.yaml`, and deletes the temp file via `defer os.Remove(tempFile.Name())`:

```mermaid
sequenceDiagram
    participant Srv as OpAMP Server
    participant Sup as Supervisor v0.166.0
    participant Val as otelcol-contrib validate
    participant Col as Live Collector

    Srv->>Sup: ServerToAgent with broken RemoteConfig V2
    Sup->>Sup: Merge config_files + V2 in memory
    Sup->>Sup: Write storage/validate-config-*.yaml
    Sup->>Val: validate --config validate-config-*.yaml --feature-gates ...
    Val-->>Sup: exit 1 (otlp_http/missing_backend not configured)
    Sup->>Sup: Remove temp file; leave effective.yaml untouched
    Sup->>Srv: RemoteConfigStatus FAILED with validation output
    Note over Col: Same PID; never restarted; stays healthy on V1
```

Running the exact same broken V2 push against `opampsupervisor` **v0.166.0** produced this output locally:

```text
{"level":"debug","logger":"supervisor","caller":"commander/commander.go:131","msg":"Validating agent config","config":"/var/lib/otelcol/supervisor/validate-config-1029573865.yaml"}
{"level":"error","logger":"supervisor","caller":"commander/commander.go:140","msg":"Config validation failed","output":"Error: service::pipelines::metrics: references exporter \"otlp_http/missing_backend\" which is not configured\n","error":"exit status 1"}
{"level":"warn","logger":"supervisor","caller":"supervisor/supervisor.go:1887","msg":"New configuration failed validation, keeping previous config. Note: Validation may fail for valid configs if resources (e.g., ports) are temporarily unavailable."}
{"level":"error","logger":"supervisor","caller":"supervisor/supervisor.go:2695","msg":"Error composing merged config. Reporting failed remote config status."}
```

Verification checks after the bad push:

- `effective.yaml` SHA-256 hash did not change (`14911e32ece7078e` before and after).
- The running `otelcol-contrib` PID did not change (`78384`), and `health_check` stayed `200 OK` throughout.
- `<storage::directory>/persistent_state.yaml` recorded `status: 3` (`FAILED`) with the exact error:

```yaml
instance_id: 01a23bdc-4023-71e8-860a-ae8ae68b77a1
last_remote_config_status:
    status: 3
    last_remote_config_hash: 5d6a2c76544d4d6265152dc66acaf29eff7c86d3367dba75b17044d935a78194
    error_message: |
        configuration validation failed: configuration validation failed: config validation failed: exit status 1, output: Error: service::pipelines::metrics: references exporter "otlp_http/missing_backend" which is not configured
```

## Three Validation Gaps That Still Bite on v0.166.0

Upgrading to `v0.160.0+` removes `effective.yaml` from the validate command, which fixes `#50153`. While auditing and testing the **v0.166.0** source, three other traps showed up on the same code path.

### 1. Putting `--config` in `agent::args` Reintroduces Config Masking

Look again at [`Commander.ValidateConfig` in v0.166.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go#L133):

```go
args := slices.Concat([]string{"validate", "--config", configPath}, additionalArgs, c.cfg.Arguments)
```

`c.cfg.Arguments` (`agent::args`) is still appended **after** `--config <tempFile>`. When we tested `v0.166.0` with `--config /path/to/override.yaml` in `agent::args` (where `override.yaml` defined a valid `metrics` pipeline), pushing the broken `otlp_http/missing_backend` remote config logged `Config validation succeeded`, wrote the broken exporter name into `effective.yaml`, and reported `RemoteConfigStatuses_APPLIED` to the OpAMP server. Worse, `agent::args` is also passed during Collector bootstrap, so a partial YAML file in `agent::args` can trigger a bootstrap failure before the Supervisor even connects (see [how to debug an OpAMP Supervisor bootstrap timeout](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view)).

Never put `--config` in `agent::args`. Put every local YAML overlay in `agent::config_files` so the Supervisor merges it into the single candidate file before running `validate`.

### 2. Startup Skips Validation, and Rejected Configs Still Hit Disk

In [`Supervisor.Start()` on v0.166.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L422-L448), the Supervisor starts its OpAMP client and calls `loadAndWriteInitialMergedConfig()` **before** constructing `s.commander`. Inside [`validateConfig()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2315-L2319):

```go
func (s *Supervisor) validateConfig(configContent string) error {
	if s.commander == nil {
		s.telemetrySettings.Logger.Debug("Skipping config validation: commander not initialized")
		return nil
	}
```

That interacts badly with [`processRemoteConfigMessage()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2680-L2697), which saves the incoming remote config to `<storage::directory>/last_recv_remote_config.dat` **before** calling `composeMergedConfig()` and `validateConfig()`.

Here is what happened when we tested restarting `v0.166.0` while the OpAMP server was unreachable, right after `validate_config` had rejected a broken V2 push:

```mermaid
flowchart TD
    A["Broken V2 pushed to v0.166.0 (validate_config: true)"] --> B["Saved to last_recv_remote_config.dat"]
    B --> C["validateConfig rejects V2; Collector stays on V1"]
    C --> D["Supervisor restarts while OpAMP server is down"]
    D --> E{"automatic_config_rollback enabled?"}
    E -->|"false (default)"| F["Loads broken V2; skips validate (commander == nil)"]
    F --> G["Writes broken V2 to effective.yaml; Collector crash-loops"]
    E -->|"true"| H["remoteConfigForStartup skips FAILED hash; loads V1"]
    H --> I["Writes working V1 to effective.yaml; Collector boots healthy"]
```

Observed output from our restart test on `v0.166.0`:

```text
# With validate_config: true, automatic_config_rollback: false (default)
Run 1 V1 STILL healthy after V2 rejected: True
# After Supervisor restart while OpAMP server is down:
{"level":"debug","caller":"supervisor/supervisor.go:2317","msg":"Skipping config validation: commander not initialized"}
Run 2 healthy after restart (rollback=False): False
effective.yaml contains missing_backend: True
agent.log: Error: invalid configuration: service::pipelines::metrics: references exporter "otlp_http/missing_backend" which is not configured

# With validate_config: true, automatic_config_rollback: true
Run 2 healthy after restart (rollback=True): True
effective.yaml contains missing_backend: False
agent.log: Everything is ready. Begin running and processing data.
```

That is why `validate_config: true` should always be paired with `automatic_config_rollback: true`: on restart, [`remoteConfigForStartup()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1638-L1658) compares `persistent_state.yaml`'s `FAILED` hash against `last_recv_remote_config.dat` and boots from `last_working_remote_config.dat` instead. For brand-new hosts booting while the OpAMP server is down, pair that with `startup_fallback_configs` (see [how to start an OpAMP-managed Collector when the server is down on first boot](https://oneuptime.com/blog/post/2026-12-03-opamp-collector-first-boot-outage-fallback/view)).

### 3. Static `otelcol validate` Cannot Catch Runtime Startup Failures

The Collector's `validate` subcommand calls [`Collector.DryRun`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/collector.go#L366-L395). It resolves config URIs, expands `${env:...}` references, unmarshals component settings, runs `confmap.Validate(cfg)`, and builds the pipeline graph via `service.Validate`. It does **not** call `Start()` on receivers, exporters, or extensions.

So `validate_config: true` will **not** catch:

- A receiver port already bound by another process (`bind: address already in use`).
- Missing or expired TLS files opened only at start time, or unreachable OTLP endpoints and invalid auth tokens.
- Validation taking longer than 10 seconds on a heavily loaded host (`validateConfig` hardcodes `10 * time.Second` at [`supervisor.go:2341`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2341)).

In our local test on `v0.166.0`, pushing a valid YAML that moved the OTLP receiver onto an occupied port passed `validate_config`, crashed on `Start()`, reported `FAILED` with the collector log tail (`listen tcp 127.0.0.1:19155: bind: address already in use`), and immediately rolled back to V1 via `automatic_config_rollback: true`.

One server-side caveat to watch when relying on rollback: in [`processRemoteConfigMessage()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2699-L2705), if your OpAMP server re-sends the exact same `RemoteConfig` on every message while a config that passed static validation is still applying, fails to write, or is crash-looping before rollback completes, `configChanged` evaluates to `false` and the Supervisor reports `APPLIED` and overwrites `last_working_remote_config.dat`. This was flagged in [comments on #50153](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50153) and related open [issue #52299](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52299). Make sure your OpAMP server only attaches `RemoteConfig` when the target `ConfigHash` actually changes.

| Failure Mode | Caught by CI `otelcol validate` | Caught by Supervisor `validate_config` (v0.160.0+) | Recovered by `automatic_config_rollback` |
|---|---|---|---|
| Undefined exporter/processor/receiver in pipeline | Yes | Yes (zero downtime) | Not needed (blocked before restart) |
| YAML syntax error or unknown component key | Yes | Yes (zero downtime) | Not needed |
| Missing `opamp` extension or invalid local merge | Yes (with stub + local files) | Yes (zero downtime) | Not needed |
| Receiver port already bound at `Start()` | No | No (`DryRun` skips `Start()`) | Yes (reverts to last working config) |
| Invalid local config on initial Supervisor boot | Yes (if checked in CI) | No (`commander == nil` at boot) | Only for persisted remote configs |
| Rejected remote config persisted across restart | Prevented before push | No (written to disk before check) | Yes (`remoteConfigForStartup` skips failed hash) |

## Fix 2: Validate Remote Configs in CI Without Touching effective.yaml

Supervisor-side validation protects each host, but you still want broken configs rejected in pull requests before the OpAMP server fans them out to a fleet.

A common mistake when validating remote configs with `otelcol-contrib validate` is grabbing a host's `/var/lib/otelcol/supervisor/effective.yaml` to satisfy the `opamp` extension reference. That happens because a remote config that preserves `service::extensions: [opamp]` fails standalone validation:

```text
Error: service::extensions: references extension "opamp" which is not configured
```

Never pull a host's `effective.yaml` into CI or local tests to work around that error. As shown earlier, merging a stale `effective.yaml` can hide broken pipeline lists, missing exporters, or typos in your candidate config.

Instead, commit a minimal, pipeline-free `opamp-stub.yaml` in your config repo and place it **before** your candidate remote config, mirroring the Supervisor's `agent::config_files` merge order:

```yaml
# ci/opamp-stub.yaml (no receivers, processors, exporters, or pipelines)
extensions:
  opamp:
    server:
      ws:
        endpoint: ws://127.0.0.1:4320/v1/opamp
        tls:
          insecure: true
service:
  extensions: [opamp]
```

Here is a realistic candidate remote config that exports OTLP/HTTP telemetry to [OneUptime's OTLP endpoint](https://oneuptime.com/docs/telemetry/open-telemetry), authenticating with the `x-oneuptime-token` header:

```yaml
# remote-configs/prod-gateway.yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
processors:
  batch: {}
exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}
service:
  extensions: [opamp]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime]
```

Validate the candidate in CI using the exact same `otelcol-contrib` version that runs in production, passing local overlays in the exact order defined in `agent::config_files`:

```bash
ONEUPTIME_TOKEN=ci-placeholder \
otelcol-contrib validate \
  --config ./local/base.yaml \
  --config ./ci/opamp-stub.yaml \
  --config ./remote-configs/prod-gateway.yaml \
  --config ./local/compliance.yaml \
  --feature-gates service.AllowNoPipelines
```

Why this order works cleanly:

1. `ci/opamp-stub.yaml` sits in the `$OPAMP_EXTENSION_CONFIG` slot and defines **only** the `opamp` extension, so it cannot mask missing exporters or processors in the remote config.
2. `remote-configs/prod-gateway.yaml` comes **after** base and stub files, preserving any broken pipeline list for validation.
3. `local/compliance.yaml` comes last only if hosts also place it after `$REMOTE_CONFIG`. Run a second pass with only `opamp-stub.yaml` and `prod-gateway.yaml` to ensure the remote config is valid even before compliance overrides.
4. `--feature-gates service.AllowNoPipelines` matches the gate the Supervisor detects via `otelcol-contrib featuregate`, and placeholder env vars (`ONEUPTIME_TOKEN=ci-placeholder`) mirror `agent::env` without exposing secrets.

Verified output on `otelcol-contrib` v0.166.0:

```text
# Valid prod-gateway.yaml with ci/opamp-stub.yaml
Exit: 0

# Same file after removing the batch processor definition
Error: service::pipelines::traces: references processor "batch" which is not configured
Exit: 1
```

### Fleet Rollout Verification Checklist

| Check | How to Verify | Expected Result |
|---|---|---|
| Supervisor version | Check binary or image tag | `v0.160.0` or newer (`v0.166.0` current; GHCR tag `0.166.0`) |
| Validation and rollback | Inspect `agent:` in `supervisor.yaml` | `validate_config: true` and `automatic_config_rollback: true` |
| No `--config` in `agent::args` | Inspect `agent::args` | Local overlays live only in `agent::config_files` |
| Clean CI dry-run | Run `otelcol-contrib validate` with `opamp-stub.yaml` | Exits `0` on valid config, `1` when a referenced component is missing |
| Canary bad-config test | Push a broken config to one canary host | Collector PID and `effective.yaml` hash unchanged, `FAILED` reported |

## Summary

- Upgrade `opampsupervisor` to **v0.160.0+** (**v0.166.0** is current) so `Commander.ValidateConfig` stops appending `--config <storage::directory>/effective.yaml` after the candidate file ([issue #50153](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50153)).
- Enable both `agent::validate_config: true` and `agent::automatic_config_rollback: true`: validation blocks broken configs with zero downtime while running, and rollback recovers from runtime startup errors and the startup validation skip after a restart.
- Keep `--config` out of `agent::args`; put local YAML overlays in `agent::config_files`.
- In CI, validate candidate remote configs with a pipeline-free `opamp-stub.yaml` before the candidate file rather than reusing a host's stale `effective.yaml`.
