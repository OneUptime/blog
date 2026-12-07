# How to Capture Bounded Collector Crash Logs in OpAMP Failure Reports

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OpAMP, Logging, Debugging, Observability

Description: Configure OpenTelemetry OpAMP Supervisor collector_crash_log_snippet_kib to capture bounded crash tails, redact secrets, and ship failure logs to OneUptime.

You push a new pipeline configuration to 200 OpenTelemetry Collectors through OpAMP. Seconds later, your OpAMP control plane lights up with `RemoteConfigStatuses_FAILED` and unhealthy agent alerts. Every failure report says the exact same thing:

```text
ComponentHealth.LastError:
Agent process PID=51541 exited unexpectedly, exit code=1. Will restart in a bit...

RemoteConfigStatus.ErrorMessage:
Agent exited unexpectedly with exit code 1 while applying configuration
```

Neither message tells you *why* the Collector died. Was it an unknown processor name, an OTTL syntax mistake, a port bind conflict, or a missing TLS file? The actual error line sits stranded on each host inside `<storage.directory>/agent.log`:

```text
Error: invalid configuration: service::pipelines::logs: references processor "nonexistent_processor" which is not configured
```

Worse still, if you enabled `agent.automatic_config_rollback: true`, the Supervisor immediately restores the last working configuration and restarts the Collector, opening `agent.log` with `O_TRUNC` and wiping out the crash output on disk before anyone can SSH into the machine.

Both `cmd/opampsupervisor` and `extension/opampextension` are **alpha** components as of `v0.166.0`. Early Supervisor design work in [opentelemetry-collector-contrib#21072](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/21072) concluded that normal Collector runtime logs should flow over OTLP (`capabilities.reports_own_logs`), not be proxied line-by-line by the Supervisor. That works while a Collector is healthy, but OTLP self-telemetry cannot emit logs when the Collector crashes during config unmarshaling, fails to bind a receiver port, or dies abruptly via `SIGKILL`.

To close that blind spot without flooding the OpAMP control plane, OpenTelemetry Collector Contrib added bounded crash log capture via `agent.collector_crash_log_snippet_kib` in `v0.157.0` ([PR #48968](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/48968)), followed by append-mode `agent.log` rotation safety in `v0.162.0` ([PR #50454](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50454)) and final-line passthrough pipe draining in `v0.165.0` ([PR #52732](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52732)).

This guide walks through how `collector_crash_log_snippet_kib` works under the hood in `v0.166.0`, compares live failure reports across four real crash modes, shows how to size and rotate `agent.log` safely, and provides a tested Go package to redact secrets and ship structured OpAMP crash diagnostics to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry).

---

## Release Support Timeline for Bounded Crash Capture

Because the OpAMP Supervisor is an alpha binary that evolves quickly between minor releases, check your deployed Supervisor version before relying on crash snippets or external log rotation.

| Release | Upstream Change | Operational Impact |
| --- | --- | --- |
| Pre-`v0.157.0` | [#21072](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/21072) (closed as not planned after OTLP own-logs adoption) | Supervisor only reported `exit code=N`; operators had to SSH into hosts to inspect `agent.log` or rely on `passthrough_logs: true`. |
| **`v0.157.0`** | [PR #48968](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/48968) (fixes [#44836](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/44836)) | Introduced `agent.collector_crash_log_snippet_kib` (default `0`, max `1024` KiB) to append bounded log tails to `ComponentHealth.LastError` and `RemoteConfigStatus.ErrorMessage`. |
| **`v0.162.0`** | [PR #50454](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50454) | Changed `openAgentLogFile` to use `O_APPEND` on Unix and `FILE_APPEND_DATA` on Windows so `logrotate` `copytruncate` reclaims space instead of leaving zero-filled holes. |
| **`v0.165.0`** | [PR #52732](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52732) | Replaced `cmd.StdoutPipe`/`StderrPipe` with `io.Pipe` plus a `5s` `WaitDelay` in passthrough mode so final error lines are no longer dropped when the Collector exits. |
| **`v0.166.0`** | Verified in [README.md](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md) and [collector_crash_log.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/collector_crash_log.go) | All three pieces work together. Structured passthrough log unwrapping remains an open enhancement tracked in [#50639](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50639). |

---

## How Bounded Crash Log Capture Works Under the Hood (`v0.166.0`)

In [cmd/opampsupervisor/supervisor/config/config.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go), `Agent.CollectorCrashLogSnippetKiB` defaults to `0` (disabled) and enforces strict startup bounds (`0` to `1024` KiB, i.e., up to 1 MiB). Passing an out-of-range value fails Supervisor startup immediately:

```text
collector_crash_log_snippet_kib: -1
-> failed to create supervisor: error validating config: agent: agent::collector_crash_log_snippet_kib must be non-negative

collector_crash_log_snippet_kib: 1025
-> failed to create supervisor: error validating config: agent: agent::collector_crash_log_snippet_kib must be less than or equal to 1024
```

The feature is disabled by default for a clear security reason documented in the [v0.166.0 README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md): **the Supervisor performs zero secret redaction** on the captured log tail. `collectorCrashLogSnippet()` in [collector_crash_log.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/collector_crash_log.go) only runs `strings.ToValidUTF8(strings.TrimSpace(s.collectorLogTail()), "")`.

When a managed Collector process exits unexpectedly, `collectorLogTail()` follows one of two code paths depending on `agent.passthrough_logs`:

```mermaid
flowchart TD
    CRASH["Managed Collector exits unexpectedly (commander.Exited)"] --> MODE{"agent.passthrough_logs?"}

    MODE -->|"false (default)"| FILE["openAgentLogFile wrote stdout+stderr to storage.directory/agent.log"]
    FILE --> SEEK["readFileTail(agent.log, snippet_kib * 1024)"]
    SEEK --> ALIGN["If file exceeds budget, drop first partial line up to next newline"]

    MODE -->|"true"| PIPE["startWithPassthroughLogging reads io.Pipe (WaitDelay = 5s)"]
    PIPE --> DRAIN["WaitForOutputDrain(2s) waits for stdout/stderr readers to reach EOF"]
    DRAIN --> RING["logRingBuffer.Tail(snippet_kib * 1024) raw last N bytes"]

    ALIGN --> UTF8["strings.ToValidUTF8(strings.TrimSpace(tail), empty)"]
    RING --> UTF8

    UTF8 --> HEALTH["ComponentHealth: Healthy=false, LastError + Collector log tail"]
    UTF8 --> APPLY{"configApplyTimeoutTimer still running?"}
    APPLY -->|"Yes (crash during apply)"| RCS["RemoteConfigStatus: FAILED, ErrorMessage + Collector log tail"]
    APPLY -->|"No (mid-flight crash / SIGKILL)"| NO_RCS["RemoteConfigStatus unchanged (remains APPLIED)"]
    RCS --> DISK["Write FAILED status + snippet to storage.directory/persistent_state.yaml (0600)"]
```

Look closely at three subtle implementation details in [commander.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go), [collector_crash_log.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/collector_crash_log.go), and [supervisor.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go):

1. **Line alignment differs between normal mode and passthrough mode.** When `passthrough_logs: false`, `readFileTail` seeks to `max(fileSize - maxBytes, 0)` and, if `start > 0`, discards everything up to the first `\n` so the snippet begins on a clean line boundary. When `passthrough_logs: true`, `logRingBuffer.Append` slices `b.data[len(b.data)-b.maxBytes:]` on raw bytes without advancing to a newline. Under tight budgets (`1 KiB`), a passthrough snippet can begin mid-JSON line (and invalid split UTF-8 bytes are stripped by `strings.ToValidUTF8`).
2. **Every start clears the previous run's output.** In normal mode, `startNormal()` opens `agent.log` with `os.O_TRUNC`, wiping the prior run's log. In passthrough mode, `startAgent()` and `handleRestartCommand()` call `s.resetPassthroughLogBuffer()` so old crash lines never bleed into a subsequent failure report.
3. **Rollback destroys `agent.log`, making crash snippets essential.** When `agent.automatic_config_rollback: true` is enabled, a runtime failure triggers the following sequence:

```mermaid
sequenceDiagram
    participant Server as OpAMP Server
    participant Sup as OpAMP Supervisor (v0.166.0)
    participant Col as Collector Process
    participant Disk as storage.directory

    Server->>Sup: Push remote config hash d69154f1 (port bind conflict)
    Sup->>Disk: Write temp validate-config-*.yaml and run otelcol validate (passes)
    Sup->>Server: RemoteConfigStatus APPLYING (d69154f1)
    Sup->>Disk: Write effective.yaml and openAgentLogFile(agent.log) with O_TRUNC
    Sup->>Col: Start Collector
    Col-->>Disk: Write startup logs + bind: address already in use
    Col-->>Sup: Exit code 1
    Sup->>Disk: readFileTail(agent.log, 4096)
    Sup->>Server: ComponentHealth Healthy=false + Collector log tail
    Sup->>Disk: Save FAILED + Collector log tail to persistent_state.yaml
    Sup->>Server: RemoteConfigStatus FAILED (d69154f1) + Collector log tail
    Sup->>Disk: Restore last_working_remote_config.dat (065da04a)
    Sup->>Disk: openAgentLogFile(agent.log) with O_TRUNC (wipes crash log!)
    Sup->>Col: Start restored Collector
    Col-->>Sup: Healthy report via loopback OpAMP
    Sup->>Server: RemoteConfigStatus APPLIED (065da04a)
```

Notice what happened on disk in that sequence: because `restoreLastWorkingRemoteConfig()` immediately restarts the working Collector, `agent.log` is truncated within a second of the crash. Because `reportActiveConfigStatus` saves the failed status to [persistent_state.yaml](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go) before rollback (and does not overwrite it when reporting the restored config's `APPLIED` status), `collector_crash_log_snippet_kib` is the only reason that failure context survives both in the OpAMP Server and on disk.

---

## Live Verification Against `opampsupervisor v0.166.0` and `otelcol-contrib v0.166.0`

To verify every wire payload and edge case, we ran the official `opampsupervisor v0.166.0` and `otelcol-contrib v0.166.0` binaries against a local `opamp-go v0.25.0` WebSocket server across four real failure modes plus pre-start validation (hostnames anonymized to `edge-collector-01`).

### Summary Matrix of Live `v0.166.0` Failure Reports

| Failure Scenario | `snippet_kib` / `passthrough` / `validate` | `ExitCode` | `ComponentHealth.LastError` | `RemoteConfigStatus` | Persisted in `persistent_state.yaml`? |
| --- | --- | --- | --- | --- | --- |
| **Baseline: unknown processor** | `0` / `false` / `false` | `1` | 82 bytes: `exit code=1` only | `FAILED` (71 bytes, no log tail) | Yes, without log tail (`276` bytes) |
| **1. Unknown processor** | `4` / `false` / `false` | `1` | 227 bytes with `Collector log tail:` | `FAILED` (216 bytes) with exact missing processor error | Yes (`448` bytes) |
| **2. Bad OTTL syntax (`transform`)** | `4` / `false` / `false` | `1` | 220 bytes with OTTL parser position `1:41` | `FAILED` (209 bytes) with exact OTTL syntax error | Yes (`441` bytes) |
| **3. Port bind conflict (`otlp` HTTP)** | `4` / `false` / `false` | `1` | 3,908 bytes (9 JSON lines + final bind error) | `FAILED` (3,897 bytes) with `address already in use` | Yes (`4,201` bytes) |
| **4. External `SIGKILL` (OOM simulation)** | `4` / `false` / `false` | `-1` | 2,529 bytes (`exit code=-1` + last healthy logs, no shutdown log) | **Unchanged (`APPLIED`)** because apply timer was not running | No (`error_message: ""` stays from `APPLIED`) |
| **5a. Debug port conflict (`1 KiB` file)** | `1` / `false` / `false` | `1` | 1,075 bytes (3 whole lines; line-aligned drop) | `FAILED` (1,064 bytes); `agent.log` was `9,161` bytes | Yes (`1,312` bytes) |
| **5b. Debug port conflict (`1 KiB` passthrough)** | `1` / `true` / `false` | `1` | 1,127 bytes (starts mid-JSON line; no `agent.log`) | `FAILED` (1,116 bytes = 71 header + 21 marker + 1,024 tail) | Yes (`1,372` bytes) |
| **6a. Unknown processor (`validate_config: true`)** | `4` / `false` / `true` | `1` (validate) | Unchanged (Collector never restarted) | `FAILED` (217 bytes from `otelcol validate` `CombinedOutput`) | Yes (`431` bytes) |
| **6b. Port conflict (`validate` + `rollback`)** | `4` / `false` / `true` | `1` | 3,908 bytes with bind error, then recovers | `FAILED` (3,897 bytes for bad hash), then `APPLIED` (for good hash) | Keeps `FAILED` + snippet even after rollback |

### Exact Live Payloads Worth Knowing

**1. Bad OTTL syntax (`collector_crash_log_snippet_kib: 4`, `passthrough_logs: false`):**

```text
Status: RemoteConfigStatuses_FAILED
ErrorMessage (len=209 bytes):
Agent exited unexpectedly with exit code 1 while applying configuration
Collector log tail:
Error: invalid configuration: processors::transform: 1:41: statement has invalid syntax near `(`: (expected ")" Key*)
```

**2. External `SIGKILL` / Linux OOM Killer (`exit code=-1`, `ComponentHealth` only):**

When the kernel kills a running Collector outside a config push, Go's `ProcessState.ExitCode()` returns `-1` and `RemoteConfigStatus` never changes from `APPLIED`. Your OpAMP server must monitor `ComponentHealth.LastError`, not just `RemoteConfigStatus`:

```text
Healthy: false
LastError (len=2529 bytes):
Agent process PID=52007 exited unexpectedly, exit code=-1. Will restart in a bit...
Collector log tail:
{"level":"info","ts":"2026-12-07T09:41:42.096Z","caller":"otelconftelemetry/tracer.go:47","msg":"Internal trace telemetry disabled",...}
{"level":"info","ts":"2026-12-07T09:41:42.111Z","caller":"service@v0.166.0/service.go:258","msg":"Everything is ready. Begin running and processing data.",...}
```

Seeing `exit code=-1` with `"Everything is ready."` as the last log line and zero `"Starting shutdown..."` output is a textbook signature of an OOM kill or external `SIGKILL`.

**3. Why `1 KiB` is too small for JSON logs (and how passthrough vs file truncation compare):**

In `v0.166.0`, each default JSON Collector log line carries a full `resource` object (`host.arch`, `host.name`, `os.description`, `service.instance.id`, `service.name`, `service.version`) and measures roughly **380 to 480 bytes**. With `collector_crash_log_snippet_kib: 1` (1,024 bytes), only 2 to 3 lines fit. Under `passthrough_logs: true`, the raw ring buffer slices mid-line:

```text
Agent exited unexpectedly with exit code 1 while applying configuration
Collector log tail:
"otelcol.component.kind":"extension","client":"ws"}
{"level":"info","ts":"2026-12-07T09:42:01.574Z","caller":"opampextension@v0.166.0/opamp_agent.go:301","msg":"discarding event received after shutdown","resource":{"host.arch":"arm64","host.name":"edge-collector-01","service.name":"otelcol-contrib","service.version":"0.166.0"},"otelcol.component.id":"opamp","otelcol.component.kind":"extension","source":{},"event":{}}
{"level":"info","ts":"2026-12-07T09:42:01.574Z","caller":"service@v0.166.0/service.go:310","msg":"Shutdown complete.","resource":{"host.arch":"arm64","host.name":"edge-collector-01","service.name":"otelcol-contrib","service.version":"0.166.0"}}
Error: cannot start pipelines: failed to start "otlp" receiver: listen tcp 127.0.0.1:62546: bind: address already in use
```

With `collector_crash_log_snippet_kib: 4` (4,096 bytes), all 9 JSON startup/shutdown lines plus the structured `graph/graph.go:486` `"Failed to start component"` error and final stderr line fit cleanly inside a single 3,897-byte payload.

**4. Watch out for `validate_config: true`:**

When `agent.validate_config: true` catches a bad config before launching the Collector, `commander.ValidateConfig()` returns raw `otelcol validate` `CombinedOutput()` straight into `RemoteConfigStatus.ErrorMessage`. It is **not** bounded by `collector_crash_log_snippet_kib` and still cannot catch runtime failures like port conflicts, TLS file permissions, or unreachable backends. Combine `validate_config: true`, `automatic_config_rollback: true`, and `collector_crash_log_snippet_kib: 4` so static errors are stopped before restart while runtime crashes still report bounded diagnostics before rolling back. (For deeper details on avoiding stale validation artifacts, see [How to Validate OpAMP Remote Configs Without a Stale effective.yaml](https://oneuptime.com/blog/post/2026-12-03-opamp-validate-remote-config-stale-effective/view).)

---

## Choosing Between `passthrough_logs: false`, `passthrough_logs: true`, and `reports_own_logs`

Each logging mechanism solves a different layer of Collector observability. Most production fleets pair `reports_own_logs` (or container stdout) for steady-state telemetry with `collector_crash_log_snippet_kib` for fatal startup and crash failures.

| Capability / Tradeoff | Normal Mode (`passthrough_logs: false`) + `snippet_kib` | Passthrough Mode (`passthrough_logs: true`) + `snippet_kib` | Collector Own OTLP Logs (`capabilities.reports_own_logs: true`) |
| --- | --- | --- | --- |
| **Captures pre-startup config/YAML/OTTL crashes** | Yes (written to `agent.log`, tailed via `readFileTail`) | Yes (captured over `io.Pipe` into `logRingBuffer`) | **No** (Collector exits before OTLP log exporter starts) |
| **Captures port bind & runtime startup crashes** | Yes | Yes (requires Supervisor `>= v0.165.0` to avoid losing final lines) | Partial (often lost during abrupt shutdown) |
| **Captures `SIGKILL` / OOM context** | Yes (last N KiB before kill in `ComponentHealth.LastError`) | Yes (last N KiB from ring buffer in `ComponentHealth.LastError`) | **No** (process dies before OTLP batch flushes) |
| **Snippet truncation alignment** | Whole-line aligned (drops partial first line when `file > budget`) | Raw byte slice (first line may start mid-JSON; valid UTF-8 enforced) | N/A (structured OTLP log records) |
| **Disk I/O & `agent.log` growth** | Appends to `<storage.directory>/agent.log` until rotated or Collector restarts | None (`agent.log` is not created; bounded RAM buffer = `snippet_kib` KiB) | None on Supervisor disk |
| **Kubernetes `kubectl logs` visibility** | Supervisor logs only (Collector logs stay in `agent.log`) | Collector stdout/stderr forwarded into Supervisor stdout/stderr (wrapped as JSON string; see [#50639](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50639)) | Sent to OTLP backend, not `kubectl logs` unless configured |
| **Minimum Supervisor version** | `v0.157.0` (`v0.162.0` for safe `logrotate` `copytruncate`) | `v0.165.0` ([PR #52732](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52732) final-line drain) | Stable across recent `v0.15x+` releases |

---

## Payload Budgets, Control-Plane Amplification, and Secret Exposure

Before setting `collector_crash_log_snippet_kib` fleet-wide, account for how OpAMP transmits and persists error strings.

```mermaid
flowchart LR
    SNIP["collector_crash_log_snippet_kib = K KiB"] --> H["1x in ComponentHealth.LastError"]
    SNIP --> R["1x in RemoteConfigStatus.ErrorMessage"]
    SNIP --> P["1x in persistent_state.yaml on disk"]
    H --> WS["OpAMP AgentToServer Frame"]
    R --> WS
    WS --> LIM["OpAMP Server / Proxy Limit (opamp-spec default 64 MiB; WS 1009 / HTTP 413)"]
    LIM --> FLEET["Fleet Storm: 5,000 crashing agents x 2K KiB (approx. 10K MiB total)"]
```

In the [OpAMP specification](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md) and [opamp-go v0.25.0 (`internal/limits.go`)](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/internal/limits.go), `DefaultMaxMessageSize` is `64 MiB`. However, reverse proxies (Envoy, NGINX, API gateways) and OpAMP server databases routinely impose much tighter limits (often `64 KiB` to `1 MiB`), closing oversized connections with WebSocket status `1009 (Message Too Big)` or `HTTP 413 Content Too Large`.

Even when `1024 KiB` fits inside the protocol limit, a single bad fleet config push hitting 5,000 Collectors sends **2x** the snippet per Collector (once in `ComponentHealth.LastError`, once in `RemoteConfigStatus.ErrorMessage`):

| Setting (`collector_crash_log_snippet_kib`) | Typical JSON Lines Captured | Per-Crash OpAMP Payload (`Health` + `RemoteConfigStatus`) | 5,000-Agent Bad Rollout Storm | Recommendation |
| --- | --- | --- | --- | --- |
| `0` (default) | 0 | ~160 bytes | ~0.8 MiB | Only if regulatory policy forbids any log snippets over OpAMP |
| `1` (1 KiB) | 2 to 3 lines | ~2.2 KiB | ~11 MiB | Too small for JSON logs; can cut off the structured error line |
| **`4` to `8` (4 to 8 KiB)** | **8 to 18 lines** | **~8 to 16 KiB** | **~40 to 80 MiB** | **Recommended production default** (fits full startup error + shutdown trace) |
| `16` to `32` (16 to 32 KiB) | 35 to 75 lines | ~32 to 64 KiB | ~160 to 320 MiB | Useful when capturing Go panic stack traces in staging or canary waves |
| `256` to `1024` (256 KiB to 1 MiB) | 500 to 2,200 lines | ~0.5 to 2.0 MiB | **2.5 to 10 GiB** | Avoid in production; bloats `persistent_state.yaml`, control-plane DBs, and UI rendering |

### Hygiene Checklist for Secrets and `storage.directory`

| Area | Risk Without Safeguards | Concrete Mitigation |
| --- | --- | --- |
| **Secret leakage in crash snippets** | Collector debug logs or misconfigured exporters can print `x-oneuptime-token`, `Authorization: Bearer ...`, or URL credentials directly into stderr, and Supervisor `v0.166.0` does **not** redact snippets. | Keep Collector `service.telemetry.logs.level: info` (avoid `debug` in prod), disable `debug` exporter `verbosity: detailed` on untrusted pipelines, and enforce server-side regex redaction before persisting or shipping failure reports. |
| **Unbounded `agent.log` on long-lived VMs** | With `passthrough_logs: false`, a healthy Collector that runs for months without restarting appends continuously to `<storage.directory>/agent.log`. | Configure `logrotate` with `copytruncate` on Supervisor `>= v0.162.0` (which opens `agent.log` with `O_APPEND` on Linux/macOS and `FILE_APPEND_DATA` on Windows). |
| **Rollback wiping crash evidence** | `automatic_config_rollback: true` truncates `agent.log` on restart. | Pair `automatic_config_rollback: true` with `collector_crash_log_snippet_kib: 4` so the failure snippet lands in both the OpAMP report and `persistent_state.yaml`. |
| **Persistent state volume sizing** | `persistent_state.yaml` stores the full `LastRemoteConfigStatus.ErrorMessage` (`0600`). | Keep `collector_crash_log_snippet_kib` at `4` to `8` KiB and monitor disk free space on `storage.directory` (see [How to Diagnose OpAMP Supervisor Panics from Empty Persistent State Files](https://oneuptime.com/blog/post/2026-12-03-opamp-empty-persistent-state-panic/view)). |

---

## Production Configuration for `opampsupervisor v0.166.0`

### 1. Supervisor Configuration (VM / Systemd and Kubernetes)

Use `passthrough_logs: false` with external `copytruncate` log rotation on VMs, or `passthrough_logs: true` on Kubernetes where container runtimes collect stdout/stderr and you want zero disk growth from `agent.log`:

```yaml
# /etc/otelcol/supervisor.yaml (tested on opampsupervisor v0.166.0)
server:
  endpoint: wss://opamp.internal.example.com:4320/v1/opamp
  tls:
    ca_file: /etc/otelcol/certs/ca.crt

capabilities:
  accepts_remote_config: true
  accepts_restart_command: true
  reports_effective_config: true
  reports_health: true
  reports_own_metrics: true
  reports_own_logs: true
  reports_heartbeat: true

storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /usr/local/bin/otelcol-contrib
  config_apply_timeout: 15s
  bootstrap_timeout: 10s
  stop_grace_period: 10s

  # Capture up to 4 KiB of the Collector's final stdout/stderr in
  # ComponentHealth.LastError and RemoteConfigStatus.ErrorMessage.
  # Valid range: 0 (disabled) to 1024 (1 MiB). Recommended: 4 to 8.
  collector_crash_log_snippet_kib: 4

  # false = write to <storage.directory>/agent.log (use logrotate copytruncate on VMs)
  # true  = stream via io.Pipe into Supervisor logs + 4 KiB in-memory ring buffer (best on K8s; requires >= v0.165.0)
  passthrough_logs: false

  # Catch static YAML/OTTL/component errors before restarting the running Collector,
  # and automatically roll back runtime failures (e.g., port conflicts) AFTER reporting FAILED + snippet.
  validate_config: true
  automatic_config_rollback: true

telemetry:
  logs:
    level: info
    encoding: json
```

### 2. Safe `agent.log` Rotation with `logrotate` (`passthrough_logs: false`)

Because [PR #50454](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50454) (`v0.162.0+`) opens `agent.log` with `O_APPEND`, `logrotate`'s `copytruncate` safely bounds `agent.log` on disk without restarting the Collector or creating sparse zero-filled holes:

```conf
# /etc/logrotate.d/opampsupervisor-agent
/var/lib/otelcol/supervisor/agent.log {
    su otelcol otelcol
    daily
    maxsize 50M
    rotate 5
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

> **Note:** On Supervisor versions older than `v0.162.0`, `agent.log` was opened without `O_APPEND`. Truncating it externally caused the inherited child file offset to remain at the old byte position, immediately re-expanding the file with NUL bytes on the next write. Upgrade to `>= v0.162.0` before enabling `copytruncate`. Use `maxsize` (not `size`, which overrides `daily`) and `su otelcol otelcol` (matching your Supervisor service user) because `logrotate` ignores `create` under `copytruncate` and skips directories writable by non-root users without `su`.

### 3. Host Diagnostic Script (`check-opamp-crash-capture.sh`)

Run this script on hosts or in CI/CD configuration checks to verify bounds, Supervisor release support, and `storage.directory` state:

```bash
#!/usr/bin/env bash
set -euo pipefail

SUPERVISOR_CONFIG="${1:-/etc/otelcol/supervisor.yaml}"
SUPERVISOR_BIN="${2:-/usr/local/bin/opampsupervisor}"

if [[ ! -f "${SUPERVISOR_CONFIG}" ]]; then
  echo "ERROR: Supervisor config not found: ${SUPERVISOR_CONFIG}" >&2
  exit 1
fi

echo "==> Checking OpAMP Supervisor crash-log capture settings"
echo "    Config: ${SUPERVISOR_CONFIG}"

extract_val() {
  local key="$1"
  awk -v k="${key}" '
    /^[[:space:]]*#/ { next }
    $0 ~ "^[[:space:]]*" k "[[:space:]]*:" {
      sub(/^[^:]+:[[:space:]]*/, "", $0)
      sub(/[[:space:]]*#.*/, "", $0)
      sub(/[[:space:]\r]+$/, "", $0)
      gsub(/^["'\'']|["'\'']$/, "", $0)
      print $0
      exit
    }
  ' "${SUPERVISOR_CONFIG}"
}

SNIPPET_KIB="$(extract_val "collector_crash_log_snippet_kib")"
PASSTHROUGH="$(extract_val "passthrough_logs")"
VALIDATE_CFG="$(extract_val "validate_config")"
AUTO_ROLLBACK="$(extract_val "automatic_config_rollback")"
STORAGE_DIR="$(extract_val "directory")"

SNIPPET_KIB="${SNIPPET_KIB:-0}"
PASSTHROUGH="${PASSTHROUGH:-false}"
VALIDATE_CFG="${VALIDATE_CFG:-false}"
AUTO_ROLLBACK="${AUTO_ROLLBACK:-false}"
STORAGE_DIR="${STORAGE_DIR:-/var/lib/otelcol/supervisor}"

echo "    collector_crash_log_snippet_kib : ${SNIPPET_KIB}"
echo "    passthrough_logs                : ${PASSTHROUGH}"
echo "    validate_config                 : ${VALIDATE_CFG}"
echo "    automatic_config_rollback       : ${AUTO_ROLLBACK}"
echo "    storage.directory               : ${STORAGE_DIR}"

if ! [[ "${SNIPPET_KIB}" =~ ^[0-9]+$ ]]; then
  echo "FAIL: collector_crash_log_snippet_kib must be an integer between 0 and 1024." >&2
  exit 2
fi

SNIPPET_KIB="$((10#${SNIPPET_KIB}))"

if (( SNIPPET_KIB == 0 )); then
  echo "WARN: collector_crash_log_snippet_kib is 0 (disabled). OpAMP failure reports will only include exit codes."
elif (( SNIPPET_KIB > 1024 )); then
  echo "FAIL: collector_crash_log_snippet_kib=${SNIPPET_KIB} exceeds Supervisor maximum of 1024 KiB." >&2
  exit 2
elif (( SNIPPET_KIB > 32 )); then
  echo "WARN: collector_crash_log_snippet_kib=${SNIPPET_KIB} KiB is large. At fleet scale, 4-16 KiB avoids control-plane amplification."
else
  echo "OK:   Bounded crash snippet enabled (${SNIPPET_KIB} KiB)."
fi

if [[ "${AUTO_ROLLBACK}" == "true" && "${SNIPPET_KIB}" -eq 0 ]]; then
  echo "WARN: automatic_config_rollback=true with snippet_kib=0 will truncate agent.log on rollback before you can inspect the crash."
fi

if command -v go >/dev/null 2>&1 && [[ -x "${SUPERVISOR_BIN}" ]]; then
  MOD_VER="$(go version -m "${SUPERVISOR_BIN}" 2>/dev/null | awk '$1 == "mod" { print $3; exit }' || true)"
  if [[ -n "${MOD_VER}" ]]; then
    echo "    Supervisor module version       : ${MOD_VER}"
  fi
fi

AGENT_LOG="${STORAGE_DIR}/agent.log"
PERSIST_FILE="${STORAGE_DIR}/persistent_state.yaml"

if [[ "${PASSTHROUGH}" == "true" ]]; then
  echo "INFO: passthrough_logs=true uses an in-memory ring buffer (requires Supervisor >= v0.165.0 to avoid dropping final crash lines)."
elif [[ -f "${AGENT_LOG}" ]]; then
  LOG_BYTES="$(wc -c < "${AGENT_LOG}" | tr -d ' ')"
  echo "OK:   ${AGENT_LOG} exists (${LOG_BYTES} bytes). Use logrotate with copytruncate (safe on Supervisor >= v0.162.0)."
else
  echo "INFO: ${AGENT_LOG} not present yet (Supervisor has not started a Collector in normal mode)."
fi

if [[ -f "${PERSIST_FILE}" ]]; then
  STATE_BYTES="$(wc -c < "${PERSIST_FILE}" | tr -d ' ')"
  echo "OK:   ${PERSIST_FILE} exists (${STATE_BYTES} bytes)."
  if grep -q "Collector log tail:" "${PERSIST_FILE}"; then
    echo "INFO: persistent_state.yaml contains a persisted Collector crash snippet from the last failed remote config."
  fi
fi
```

---

## Redacting Secrets and Shipping OpAMP Crash Reports to OneUptime

Because the OpAMP Supervisor sends raw stdout/stderr tails without redaction, treat your OpAMP server's `OnMessage` callback as the defense-in-depth boundary:

```mermaid
flowchart LR
    A2S["OpAMP AgentToServer (Health + RemoteConfigStatus)"] --> EXT["ExtractFailureReports()"]
    EXT --> RED["RedactSecrets() (x-oneuptime-token, Bearer, Basic, API keys, URL passwords)"]
    RED --> CAP["BoundUTF8Tail() (server-side cap + clean UTF-8 & line boundary)"]
    CAP --> DB["OpAMP Fleet UI / Status Store"]
    CAP --> OTLP["POST https://oneuptime.com/otlp/v1/logs (x-oneuptime-token)"]
    OTLP --> OU["OneUptime Logs, Dashboards & Rollout Alerts"]
```

The Go package below (`opampcrash`, tested with `go vet` and `go test -race` against `github.com/open-telemetry/opamp-go@v0.25.0`) extracts crash reports from both `RemoteConfigStatus` (`FAILED`) and `ComponentHealth` (`!Healthy`), redacts common secrets in both key-value and JSON formats, enforces a server-side UTF-8 byte ceiling, and forwards each incident as a structured OTLP/HTTP JSON log record to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) (`https://oneuptime.com/otlp/v1/logs`):

```go
package opampcrash

import (
	"bytes"
	"context"
	"encoding/hex"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"regexp"
	"strconv"
	"strings"
	"time"
	"unicode/utf8"

	"github.com/open-telemetry/opamp-go/protobufs"
)

const (
	crashTailMarker       = "\nCollector log tail:\n"
	defaultMaxSnippetSize = 4096 // 4 KiB matches recommended Supervisor setting
	redactedPlaceholder   = "[REDACTED]"
)

// FailureReport is a normalized, redacted crash record extracted from an
// OpAMP AgentToServer message.
type FailureReport struct {
	ObservedAt   time.Time
	InstanceUID  string
	Source       string // "remote_config_status" or "component_health"
	ConfigHash   string
	ExitCode     int
	Summary      string
	CrashSnippet string
	Truncated    bool
	Redactions   int
}

type secretPattern struct {
	re          *regexp.Regexp
	secretGroup int
}

var (
	exitCodeRe = regexp.MustCompile(`exit code[= ](-?\d+)`)

	// Redact common ingestion tokens, bearer/basic auth headers, key/value,
	// YAML, raw/escaped JSON secret fields, and credentials embedded in URLs.
	// Keeping x-oneuptime-token in the same alternation as token avoids
	// overlapping matches and double-redaction.
	secretPatterns = []secretPattern{
		{
			re:          regexp.MustCompile(`(?i)(authorization(?:\\?["'])?\s*[:=]\s*(?:\\?["'])?(?:bearer|basic)\s+)(\[REDACTED\]|[^\s"'\\,;}\]]+)`),
			secretGroup: 2,
		},
		{
			re:          regexp.MustCompile(`(?i)((?:x-oneuptime-token|api[_-]?key|access[_-]?token|secret(?:[_-]?key)?|password|passwd|token)(?:\\?["'])?\s*[:=]\s*(?:\\?["'])?)(\[REDACTED\]|[^\s"'\\,;}\]]+)`),
			secretGroup: 2,
		},
		{
			re:          regexp.MustCompile(`(?i)(https?://[^/\s:@]+:)(\[REDACTED\]|[^/\s@]+)(@)`),
			secretGroup: 2,
		},
	}
)

// ExtractFailureReports inspects an incoming OpAMP AgentToServer message and
// returns zero, one, or two normalized FailureReports (from RemoteConfigStatus
// and/or ComponentHealth) with secrets redacted and size bounded to maxBytes.
func ExtractFailureReports(msg *protobufs.AgentToServer, maxBytes int) []FailureReport {
	if msg == nil {
		return nil
	}
	if maxBytes <= 0 {
		maxBytes = defaultMaxSnippetSize
	}

	now := time.Now().UTC()
	uid := hex.EncodeToString(msg.GetInstanceUid())
	var reports []FailureReport

	if rcs := msg.GetRemoteConfigStatus(); rcs != nil &&
		rcs.GetStatus() == protobufs.RemoteConfigStatuses_RemoteConfigStatuses_FAILED &&
		rcs.GetErrorMessage() != "" {
		reports = append(reports, parseFailure(
			now,
			uid,
			"remote_config_status",
			hex.EncodeToString(rcs.GetLastRemoteConfigHash()),
			rcs.GetErrorMessage(),
			maxBytes,
		))
	}

	if h := msg.GetHealth(); h != nil && !h.GetHealthy() && h.GetLastError() != "" {
		reports = append(reports, parseFailure(
			now,
			uid,
			"component_health",
			"",
			h.GetLastError(),
			maxBytes,
		))
	}

	return reports
}

func parseFailure(observedAt time.Time, uid, source, cfgHash, raw string, maxBytes int) FailureReport {
	summary := raw
	snippet := ""
	if idx := strings.Index(raw, crashTailMarker); idx >= 0 {
		summary = strings.TrimSpace(raw[:idx])
		snippet = raw[idx+len(crashTailMarker):]
	}

	exitCode := 0
	if m := exitCodeRe.FindStringSubmatch(summary); len(m) == 2 {
		if parsed, err := strconv.Atoi(m[1]); err == nil {
			exitCode = parsed
		}
	}

	redactedSummary, c1 := RedactSecrets(summary)
	boundedSummary, summaryTruncated := BoundUTF8Tail(redactedSummary, maxBytes)
	redactedSnippet, c2 := RedactSecrets(snippet)
	boundedSnippet, snippetTruncated := BoundUTF8Tail(redactedSnippet, maxBytes)

	return FailureReport{
		ObservedAt:   observedAt,
		InstanceUID:  uid,
		Source:       source,
		ConfigHash:   cfgHash,
		ExitCode:     exitCode,
		Summary:      boundedSummary,
		CrashSnippet: boundedSnippet,
		Truncated:    summaryTruncated || snippetTruncated,
		Redactions:   c1 + c2,
	}
}

// RedactSecrets replaces sensitive token and credential values while keeping
// the surrounding key name intact for debugging. Already-redacted placeholders
// are left untouched so repeated calls remain idempotent.
func RedactSecrets(input string) (string, int) {
	if input == "" {
		return "", 0
	}
	total := 0
	out := input
	for _, pat := range secretPatterns {
		matches := pat.re.FindAllStringSubmatchIndex(out, -1)
		if len(matches) == 0 {
			continue
		}
		var b strings.Builder
		last := 0
		for _, m := range matches {
			valStart := m[pat.secretGroup*2]
			valEnd := m[pat.secretGroup*2+1]
			if valStart < 0 || valEnd < 0 {
				continue
			}
			if out[valStart:valEnd] == redactedPlaceholder {
				continue
			}
			b.WriteString(out[last:valStart])
			b.WriteString(redactedPlaceholder)
			last = valEnd
			total++
		}
		if last > 0 {
			b.WriteString(out[last:])
			out = b.String()
		}
	}
	return out, total
}

// BoundUTF8Tail trims input to at most maxBytes from the end, advancing to a
// valid UTF-8 rune boundary and dropping an incomplete leading line when
// truncation occurs.
func BoundUTF8Tail(input string, maxBytes int) (string, bool) {
	clean := strings.ToValidUTF8(strings.TrimSpace(input), "")
	if maxBytes <= 0 || len(clean) <= maxBytes {
		return clean, false
	}

	start := len(clean) - maxBytes
	for start < len(clean) && !utf8.RuneStart(clean[start]) {
		start++
	}
	tail := clean[start:]

	if nl := strings.IndexByte(tail, '\n'); nl >= 0 && nl+1 < len(tail) {
		tail = tail[nl+1:]
	}
	return strings.TrimSpace(tail), true
}

// OneUptimeLogShipper forwards FailureReports to an OTLP/HTTP JSON logs
// endpoint such as https://oneuptime.com/otlp/v1/logs.
type OneUptimeLogShipper struct {
	Endpoint    string
	Token       string
	ServiceName string
	HTTPClient  *http.Client
}

// Ship sends a single FailureReport as a structured OTLP log record.
func (s *OneUptimeLogShipper) Ship(ctx context.Context, rep FailureReport) error {
	if s.Endpoint == "" {
		return fmt.Errorf("otlp endpoint is required")
	}
	client := s.HTTPClient
	if client == nil {
		client = &http.Client{Timeout: 5 * time.Second}
	}
	serviceName := s.ServiceName
	if serviceName == "" {
		serviceName = "opamp-server"
	}

	observedAt := rep.ObservedAt
	if observedAt.IsZero() {
		observedAt = time.Now().UTC()
	}
	tsNano := strconv.FormatInt(observedAt.UnixNano(), 10)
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
							"name": "opamp.crash_report_ingestor",
						},
						"logRecords": []map[string]any{
							{
								"timeUnixNano":         tsNano,
								"observedTimeUnixNano": tsNano,
								"severityNumber":       17, // ERROR
								"severityText":         "ERROR",
								"body": map[string]any{
									"stringValue": rep.Summary,
								},
								"attributes": []map[string]any{
									kvString("opamp.failure.source", rep.Source),
									kvString("opamp.remote_config.hash", rep.ConfigHash),
									kvInt("process.exit.code", rep.ExitCode),
									kvString("otelcol.crash.log_tail", rep.CrashSnippet),
									kvBool("otelcol.crash.truncated", rep.Truncated),
									kvInt("otelcol.crash.redactions", rep.Redactions),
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

	resp, err := client.Do(req)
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

func kvInt(k string, v int) map[string]any {
	return map[string]any{"key": k, "value": map[string]any{"intValue": strconv.Itoa(v)}}
}

func kvBool(k string, v bool) map[string]any {
	return map[string]any{"key": k, "value": map[string]any{"boolValue": v}}
}
```

Wire `ExtractFailureReports` into your `opamp-go` server's `ConnectionCallbacks.OnMessage` handler (using a bounded worker queue or short timeout so shipping logs never stalls WebSocket reads). Once ingested into OneUptime Logs, you can filter directly by `opamp.remote_config.hash`, group fleet crashes by `process.exit.code = -1` (OOM/SIGKILL spikes) vs `1` (config/bind failures), and inspect redacted `otelcol.crash.log_tail` lines directly inside incident timelines.

---

## End-to-End Verification Checklist

Before rolling `collector_crash_log_snippet_kib` out across production clusters, validate all five checks in a staging or canary wave:

1. **Verify Supervisor config validation and module version.** Run `check-opamp-crash-capture.sh /etc/otelcol/supervisor.yaml /usr/local/bin/opampsupervisor` and confirm `collector_crash_log_snippet_kib` is between `4` and `8` and the binary is `>= v0.165.0` (if using `passthrough_logs: true`) or `>= v0.162.0` (if rotating `agent.log` with `copytruncate`).
2. **Push a known-bad canary config (port bind conflict).** Use a runtime error rather than a YAML typo so it passes `validate_config: true` and exercises the actual crash-tail capture and rollback path. Confirm both `RemoteConfigStatus.ErrorMessage` and `ComponentHealth.LastError` contain `Collector log tail:` followed by `address already in use`.
3. **Simulate a `SIGKILL` on the Collector child PID.** Confirm `ComponentHealth.LastError` reports `exit code=-1` with the final pre-kill log tail even though `RemoteConfigStatus` remains `APPLIED`.
4. **Confirm redaction and byte limits on your OpAMP server.** Inject a synthetic token pattern into a staging test and verify your server-side processor replaces it with `[REDACTED]` before storing it or forwarding to `https://oneuptime.com/otlp/v1/logs`.
5. **Confirm `persistent_state.yaml` and `agent.log` sizes stay bounded.** Verify `persistent_state.yaml` remains a few KiB and test `logrotate -f /etc/logrotate.d/opampsupervisor-agent` to confirm `agent.log` shrinks cleanly without restarting the Collector.

---

## Related Reading

- [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view)
- [How to Validate OpAMP Remote Configs Without a Stale effective.yaml](https://oneuptime.com/blog/post/2026-12-03-opamp-validate-remote-config-stale-effective/view)
- [How to Investigate OpAMP Configs Stuck in APPLYING After a Supervisor Restart](https://oneuptime.com/blog/post/2026-12-03-opamp-config-stuck-applying-supervisor-restart/view)
- [How to Check OpAMP Supervisor and Collector Compatibility Before a Fleet Upgrade](https://oneuptime.com/blog/post/2026-12-07-check-opamp-supervisor-collector-compatibility-fleet-upgrade/view)
- [How to Connect the Collector OpAMP Extension Through a Unix Domain Socket](https://oneuptime.com/blog/post/2026-12-07-connect-otel-collector-opamp-extension-unix-domain-socket/view)

---

## Summary

Opaque `exit code=1` OpAMP failures disappear once you turn on `agent.collector_crash_log_snippet_kib` (starting at `4` to `8` KiB) on `opampsupervisor v0.165.0+` (verified in `v0.166.0`). Pair it with `validate_config: true` and `automatic_config_rollback: true` so static mistakes fail safely before restart and runtime failures preserve their crash tail before rollback truncates `agent.log`. Because the Supervisor forwards raw stdout/stderr tails without redaction, enforce secret scrubbing and byte budgets on your OpAMP server before persisting failure reports or forwarding them as structured OTLP logs to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry).
