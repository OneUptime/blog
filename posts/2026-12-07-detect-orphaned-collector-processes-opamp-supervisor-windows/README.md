# Detect Orphaned Collector Processes After OpAMP Supervisor Stops on Windows

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OpAMP, Windows Server, Observability, SRE

Description: Learn why OpenTelemetry Collector processes outlive a stopped OpAMP Supervisor on Windows and how to detect PID-reuse orphans with PowerShell, Go, and OneUptime.

You stop or restart the OpenTelemetry OpAMP Supervisor Windows service during a maintenance window, or the Supervisor process crashes under memory pressure. Seconds later, Windows Service Control Manager (SCM) starts a fresh `opampsupervisor.exe` instance, and your telemetry pipeline breaks in one of two ways:

1. **Loud failure (`WSAEADDRINUSE`)**: The new Collector fails to start and crash-loops with `bind: Only one usage of each socket address (protocol/network address/port) is normally permitted` because an orphaned `otelcol-contrib.exe` from the dead Supervisor is still holding OTLP ports `4317`/`4318` or the Collector health check port.
2. **Silent failure (dual-Collector duplication)**: On Windows hosts running pull-based receivers (`hostmetrics`, `windowseventlog`, `windowsperfcounters`) with OTLP-push self-telemetry and no shared listening port, **both** the orphaned Collector and the newly spawned Collector run side by side, interleaving writes into `agent.log` and doubling metrics and logs sent to your observability backend.

Both symptoms stem from the same Windows process-lifecycle gap tracked in [opentelemetry-collector-contrib#51076](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/51076).

> **Alpha component and version scope:** Both `cmd/opampsupervisor` (see the [OpAMP Supervisor specification](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md)) and `extension/opampextension` are **alpha** components in `opentelemetry-collector-contrib`. All source references, configuration keys, and behavior in this guide are verified against **`v0.166.0`** (released November 24, 2026), with issue `#51076` confirmed still open on `main` as of December 2026. Configuration options and Windows process management may change in future releases.

---

## Why Collector Processes Survive a Stopped Supervisor on Windows

Understanding why orphans happen requires tracing both the Supervisor's graceful stop path and what happens when the Supervisor exits abnormally.

### What `v0.166.0` Already Fixes vs. What Remains Unprotected

Recent releases closed the graceful-stop bugs that used to leave Windows Collectors running even during normal stops:

- **[PR #50000](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50000)** (fixing [#49999](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49999)) changed [`Commander.Stop`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go) so a failed shutdown signal no longer returns early. It always waits out the grace period and falls through to `c.cmd.Process.Signal(os.Kill)` (`TerminateProcess` on Windows).
- **[PR #51499](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51499)** added `minAgentAgeForShutdownSignal = 500 * time.Millisecond` in [`commander_windows.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander_windows.go) because the Go runtime on Windows can swallow a `CTRL_BREAK_EVENT` sent while the Collector is still bootstrapping.
- **[PR #50916](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50916)** made `agent.stop_grace_period` configurable (default `10s`, must be positive).

Look at what [`main_windows.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/main_windows.go) and [`commander_windows.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander_windows.go) actually do in `v0.166.0`:

1. At startup, `main_windows.go` calls `AllocConsole()` because Windows Services launch without a console, and [`GenerateConsoleCtrlEvent`](https://learn.microsoft.com/en-us/windows/console/generateconsolectrlevent) requires an attached console to send `CTRL_BREAK_EVENT` to the child Collector.
2. When `Commander.Start` spawns `otelcol-contrib.exe`, `sysProcAttrs()` sets only `CreationFlags: syscall.CREATE_NEW_PROCESS_GROUP` so `CTRL_BREAK_EVENT` targets the Collector's process group rather than shutting down the Supervisor itself.
3. On a clean Windows Service stop (`svc.Stop` or `svc.Shutdown` in [`supervisor_windows.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor_windows.go)), `ws.sup.Shutdown()` triggers `Commander.Stop`, which sends `CTRL_BREAK_EVENT` and forcibly terminates the Collector after `agent.stop_grace_period`.

**The gap tracked in [#51076](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/51076):** `commander_windows.go` does **not** bind the Collector to a [Windows Job Object](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects) with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`. On Windows, parent-child process relationships carry no kernel-enforced lifetime guarantee. Whenever `opampsupervisor.exe` terminates without running `Commander.Stop` - via `taskkill /F`, `Stop-Process -Force`, Task Manager End Task, an unhandled panic or OOM crash, or Windows SCM force-killing the service during shutdown (`WaitToKillServiceTimeout`) - the Windows kernel leaves `otelcol-contrib.exe` running indefinitely.

```mermaid
flowchart TD
    S["opampsupervisor.exe exits on Windows"] --> Path{"How did Supervisor stop?"}

    Path -->|"Graceful: Stop-Service / Ctrl+C"| Clean["ws.sup.Shutdown() runs Commander.Stop()"]
    Clean --> WaitMin["Wait minAgentAge (500ms) if newly started"]
    WaitMin --> CtrlBreak["GenerateConsoleCtrlEvent(CTRL_BREAK_EVENT, pid)"]
    CtrlBreak --> Grace{"Collector exits within agent.stop_grace_period (10s)?"}
    Grace -->|"Yes"| OK1["Clean exit (no orphan)"]
    Grace -->|"No"| ForceKill["c.cmd.Process.Signal(os.Kill) invokes TerminateProcess"]
    ForceKill --> OK2["Terminated by Supervisor (no orphan)"]

    Path -->|"Abnormal: taskkill /F, crash, OOM, SCM timeout"| NoStop["Commander.Stop() NEVER runs"]
    NoStop --> NoJob["No Windows Job Object in v0.166.0 (Issue #51076)"]
    NoJob --> Fallback["Fallback: opampextension monitorPPID polling"]

    Fallback --> Gap1["Polling gap: up to orphan_detection_interval (default 5s)"]
    Fallback --> Gap2["PID reuse: gopsutil OpenProcess(SYNCHRONIZE) sees reused PID and returns true"]
    Fallback --> Gap3["Hung shutdown: fatal event triggers graceful drain only"]
    Fallback --> Gap4["Config override: ppid=0 disables monitorPPID completely"]

    Gap1 --> Orphan["ORPHANED otelcol-contrib.exe keeps running"]
    Gap2 --> Orphan
    Gap3 --> Orphan
    Gap4 --> Orphan
```

### Why Built-In `opampextension` Orphan Detection Is Not Enough on Windows

By default, the Supervisor injects `extensions.opamp` into `<storage.directory>\effective.yaml` using [`templates/opampextension.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/opampextension.yaml):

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
```

Inside the Collector, [`extension/opampextension/monitor_ppid.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/monitor_ppid.go) polls `ppid` every `ppid_poll_interval` (default `5s`) using `shirou/gopsutil/v4`:

```go
exists, err := process.PidExistsWithContext(ctx, ppid)
if err != nil {
    statusErr := fmt.Errorf("collector was orphaned, failed to find process with pid %d: %w", ppid, err)
    status := componentstatus.NewFatalErrorEvent(statusErr)
    reportStatus(status)
    return
}

if !exists {
    statusErr := fmt.Errorf("collector was orphaned, process with pid %d does not exist", ppid)
    status := componentstatus.NewFatalErrorEvent(statusErr)
    reportStatus(status)
    return
}
```

That polling loop fails to prevent Windows orphans in four concrete ways:

1. **Windows PID reuse blinds `gopsutil` (`PidExistsWithContext`)**: In [`gopsutil/v4@v4.26.10/process/process_windows.go`](https://github.com/shirou/gopsutil/blob/v4.26.10/process/process_windows.go), `PidExistsWithContext` opens the integer PID via `windows.OpenProcess(windows.SYNCHRONIZE, false, uint32(pid))` and returns `true, nil` either when `WaitForSingleObject(h, 0) == WAIT_TIMEOUT` **or immediately when `OpenProcess` returns `ERROR_ACCESS_DENIED`**. Windows allocates PIDs as multiples of 4 and aggressively reuses a dead PID as soon as its last kernel handle closes. If any process (such as `svchost.exe`, a scheduled task, an elevated SYSTEM/PPL process, or even a freshly restarted `opampsupervisor.exe`) receives that same PID before the 5-second poll fires, `monitorPPID` sees `exists == true` and never triggers.
2. **Polling window vs. fast Windows Service restarts**: During the default 5-second `orphan_detection_interval` window, Windows SCM recovery (`sc.exe failure ... actions= restart/1000`) can start a new `opampsupervisor.exe` before the old Collector polls again. The replacement Collector immediately collides on OTLP ports `4317`/`4318`, or starts alongside the old Collector and writes concurrently to `agent.log` (in `v0.166.0`, `openAgentLogFile` in `commander_windows.go` opens `agent.log` with `FILE_SHARE_READ|FILE_SHARE_WRITE|FILE_SHARE_DELETE`, so the new Supervisor truncates and appends while the orphan's inherited `FILE_APPEND_DATA` handle keeps writing into the same file).
3. **Cooperative shutdown only**: `monitorPPID` emits a `StatusFatalError` event that invokes the Collector's normal shutdown sequence. If an exporter flush, memory queue drain, or Windows Event Log bookmark flush is wedged, the orphaned Collector remains alive indefinitely even after logging `collector was orphaned`.
4. **Disabled if `ppid` is zeroed or overridden**: In `extension/opampextension/opamp_agent.go`, `monitorPPID` starts only when `o.cfg.PPID != 0`. If a user-supplied file placed after `$OPAMP_EXTENSION_CONFIG` in `agent.config_files` overrides `extensions.opamp`, orphan polling never starts at all.

### Windows Supervisor Termination Scenarios (`v0.166.0`)

| Termination Scenario | Does `Commander.Stop` Run? | Expected Collector Outcome (`v0.166.0`) | Residual Orphan Risk |
| :--- | :--- | :--- | :--- |
| Clean `Stop-Service opampsupervisor` | Yes | `CTRL_BREAK_EVENT`, then `TerminateProcess` after `agent.stop_grace_period` (`10s`) | Low, unless `stop_grace_period` exceeds SCM stop timeout (~30s without checkpoint updates) |
| Interactive `Ctrl+C` in console | Yes | Same `Commander.Stop` sequence | Low |
| OS shutdown (`svc.Shutdown`) with long `stop_grace_period` | Partially | SCM enforces `WaitToKillServiceTimeout` (often 5s to 20s) and can kill Supervisor mid-drain | Medium (bounded by OS reboot, but causes dirty shutdown/data loss) |
| `taskkill /F` or `Stop-Process -Force` on Supervisor | **No** | Relies entirely on `opampextension` `monitorPPID` (up to `5s` delay) | **High** (5s overlap window, hung Collector stays alive, PID reuse blinds check) |
| Supervisor crash / OOM + fast SCM auto-restart (`restart/1000`) | **No** | New Supervisor starts while old Collector still holds ports or writes `agent.log` | **High** (`WSAEADDRINUSE` crash-loop or dual-Collector overlap) |
| Supervisor crash + Windows reuses dead Supervisor PID | **No** | `gopsutil` `PidExistsWithContext` returns `true` (or `ERROR_ACCESS_DENIED` -> `true`) | **Critical** (orphan runs indefinitely until host reboot or manual kill) |
| Collector wedged in shutdown / hung exporter after Supervisor dies | **No** | `monitorPPID` logs fatal error, but graceful shutdown never finishes | **Critical** (orphan holds ports/RAM indefinitely) |

---

## Symptom Anatomy: Port Collisions vs. Silent Duplicate Telemetry

Not every orphaned Collector produces an obvious bind error. Notice that in `v0.166.0`, the Supervisor's bootstrap phase already merges [`nooptelemetry.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/nooptelemetry.yaml) (`service.telemetry.metrics.level: none`), so the short-lived bootstrap Collector no longer collides on default Prometheus port `:8888`. That means a restarted Supervisor can **pass bootstrap** and fail only when launching the real Collector - or never fail at all if the Collector only pulls local host data!

```mermaid
sequenceDiagram
    participant SCM as Windows SCM
    participant Sup1 as opampsupervisor.exe (PID 4212)
    participant Col1 as otelcol-contrib.exe (PID 5504)
    participant Sup2 as opampsupervisor.exe (PID 8840)
    participant Col2 as otelcol-contrib.exe (PID 9100)
    participant OU as OneUptime OTLP

    Sup1->>Col1: Spawn with --config effective.yaml (ppid=4212)
    Col1->>OU: Export metrics and logs (supervisor.service.instance.id=AAA)
    Note over Sup1: Supervisor crashes or is force-killed (PID 4212 gone)
    Note over Col1: Still alive (5s poll gap, PID reuse, or wedged drain)
    SCM->>Sup2: Auto-restart after 1s recovery delay (PID 8840)
    Sup2->>Sup2: Overwrites effective.yaml (ppid=8840, new supervisor ID=BBB)
    Sup2->>Col2: Spawn replacement Collector (PID 9100)
    alt Collector binds fixed ports (4317 / 4318 / 13134)
        Col2-->>Sup2: Exit 1 - bind WSAEADDRINUSE (port held by PID 5504)
        Note over Sup2,Col2: Replacement Collector crash-loops while orphan serves stale config
    else Collector uses pull-only receivers (hostmetrics / windowseventlog)
        Col1->>OU: Continues exporting (supervisor.service.instance.id=AAA)
        Col2->>OU: Starts exporting same host (supervisor.service.instance.id=BBB)
        Note over Col1,Col2: Silent duplicate telemetry and interleaved agent.log writes
    end
```

### Orphan Classification Matrix

| Classification | Process & Parent Evidence | `agent.log` / Socket Clues | Root Cause |
| :--- | :--- | :--- | :--- |
| `parent_missing` | Collector `--config` points to `<storage>\effective.yaml`; `ParentProcessId` not in `Win32_Process` | Repeated `actively refused it` to `127.0.0.1:{SupervisorPort}`; holds `4317`/`4318` | Supervisor exited abnormally; Collector is inside polling window, wedged in shutdown, or has `ppid: 0` |
| `parent_pid_reused` | `ParentProcessId` exists, **but** image is not `opampsupervisor.exe` OR `parent.CreationDate > child.CreationDate` | Collector stays healthy to OTLP clients; never logs `collector was orphaned` | Windows reassigned the dead Supervisor's PID before `monitorPPID` polled; `gopsutil` is permanently fooled |
| `dual_collector_orphan` | 2+ Collectors share `<storage>\effective.yaml`; older Collector's `ParentProcessId` is dead | New Collector fails with `WSAEADDRINUSE` **or** both push duplicate data to OneUptime | Restarted Supervisor launched a new Collector before stale orphan exited |
| `dual_collector_stale` | Collector's `ParentProcessId` does not match `extensions.opamp.ppid` in current `effective.yaml` | Two distinct `supervisor.service.instance.id` values reported from one host | Stale Collector from an earlier Supervisor generation still running alongside the current Supervisor |
| `unmanaged_standalone` | `otelcol*.exe` whose `--config` does **not** point to `<storage>\effective.yaml` | Normal standalone Collector behavior | Deliberately unmanaged Collector - **must not** be killed by OpAMP orphan remediation |

---

## Fast Triage on a Live Windows Server

Before terminating any process during an incident, gather four pieces of evidence so you know whether you are dealing with a `WSAEADDRINUSE` blocker, a PID-reuse ghost, or a wedged shutdown.

### 1. Inspect Running Supervisor and Collector Processes with Creation Times

Run an elevated PowerShell prompt (`Run as Administrator`) so `CommandLine` and `CreationDate` are visible across `LocalSystem` / service accounts:

```powershell
# Inspect all Supervisor and Collector processes with parent PIDs and exact creation timestamps
Get-CimInstance -ClassName Win32_Process |
    Where-Object { $_.Name -match 'opampsupervisor|otelcol' } |
    Select-Object ProcessId, ParentProcessId, Name, CreationDate, CommandLine |
    Format-Table -AutoSize -Wrap
```

Look for two immediate red flags:

- An `otelcol*.exe` process whose `ParentProcessId` does not appear in the `opampsupervisor.exe` rows.
- Two `otelcol*.exe` processes sharing the same `--config C:\ProgramData\Otelcol\Supervisor\effective.yaml` path.

### 2. Check Which PID Owns OTLP and Health Check Ports

```powershell
# Map listening Collector and Supervisor ports to their owning PIDs
$ports = @(4317, 4318, 8888, 13133, 13134)
Get-NetTCPConnection -State Listen -ErrorAction SilentlyContinue |
    Where-Object { $ports -contains $_.LocalPort } |
    Select-Object LocalAddress, LocalPort, OwningProcess,
        @{ Name = 'ProcessName'; Expression = { (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName } } |
    Sort-Object LocalPort |
    Format-Table -AutoSize
```

### 3. Compare `effective.yaml` Against Running Processes

The Supervisor's default Windows storage directory is `C:\ProgramData\Otelcol\Supervisor` (from `config.go`: `%ProgramData%\Otelcol\Supervisor`). Inspect `effective.yaml` to see the **latest** Supervisor PID (`ppid`) and ephemeral `supervisor.service.instance.id` that the Supervisor injected:

```powershell
# Extract injected OpAMP ppid, poll interval, and instance IDs from effective.yaml
$effectivePath = Join-Path $env:ProgramData 'Otelcol\Supervisor\effective.yaml'
Select-String -Path $effectivePath -Pattern 'instance_uid:|ppid:|ppid_poll_interval:|supervisor\.service\.instance\.id' -Context 0,1
```

When we ran `opampsupervisor v0.166.0` with `otelcol-contrib v0.166.0` locally (on `darwin/arm64` to verify the exact rendered YAML and log lines), the generated `effective.yaml` contained:

```yaml
extensions:
    opamp:
        capabilities:
            reports_available_components: false
        instance_uid: 01a25034-8db3-7868-b4e4-2070bd3e7952
        ppid: 71672
        ppid_poll_interval: 2s
        server:
            ws:
                endpoint: ws://127.0.0.1:55352/v1/opamp
                tls:
                    insecure: true
```

### 4. Check `agent.log` and the Windows Application Event Log

When `opampsupervisor.exe` runs as a Windows Service, [`supervisor_windows.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor_windows.go) writes Supervisor logs to the Windows **Application** Event Log under the service name (for example `opampsupervisor`), while Collector stdout/stderr goes to `<storage.directory>\agent.log`:

```powershell
# 1. Check recent Supervisor events in Windows Application Event Log
Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'opampsupervisor' } -MaxEvents 20 |
    Select-Object TimeCreated, LevelDisplayName, Id, Message |
    Format-Table -Wrap

# 2. Check agent.log for OpAMP disconnects, orphan detection events, or port bind failures
$agentLog = Join-Path $env:ProgramData 'Otelcol\Supervisor\agent.log'
Get-Content -Path $agentLog -Tail 50 |
    Select-String -Pattern 'collector was orphaned|actively refused|Only one usage|Starting shutdown'
```

In our live `v0.166.0` force-kill verification (`kill -9` on `opampsupervisor`), `otelcol-contrib` logged two distinct messages in `agent.log` - first local OpAMP reconnect failures, and only later (after `ppid_poll_interval` elapsed) the orphan fatal event:

```json
{"level":"error","msg":"Connection failed (dial tcp 127.0.0.1:55352: connect: connection refused), will retry.","otelcol.component.id":"opamp","otelcol.component.kind":"extension"}
{"level":"error","msg":"Asynchronous error received, terminating process","error":"collector was orphaned, process with pid 71120 does not exist"}
```

If you see repeated `Connection failed (... actively refused it)` lines in `agent.log` **without** a subsequent `collector was orphaned` line after `ppid_poll_interval` has elapsed, you are looking directly at either **Windows PID reuse** or an overridden `ppid: 0`. If you see `collector was orphaned` and `Starting shutdown...` **without** `Shutdown complete.`, the Collector is wedged during shutdown.

---

## Detection Option 1: PID-Reuse-Safe PowerShell Audit & Remediation

A naive check like `if (-not (Get-Process -Id $col.ParentProcessId))` misses **both** Windows PID reuse and dual-Collector overlap. Instead, combine five signals so false negatives and accidental kills of standalone Collectors are both eliminated:

```mermaid
flowchart LR
    P["Enumerate Win32_Process (CIM)"] --> F["Filter Collector processes matching --config {storage}/effective.yaml"]
    F --> C1{"Does ParentProcessId exist?"}
    C1 -->|"No"| O1["Classify: parent_missing or dual_collector_orphan"]
    C1 -->|"Yes"| C2{"Is parent image opampsupervisor*?"}
    C2 -->|"No"| O2["Classify: parent_pid_reused"]
    C2 -->|"Yes"| C3{"Is parent.CreationDate earlier than or equal to child.CreationDate?"}
    C3 -->|"No (parent younger)"| O2
    C3 -->|"Yes"| C4{"Matches effective.yaml ppid and single active supervisor?"}
    C4 -->|"No"| O3["Classify: dual_collector_stale"]
    C4 -->|"Yes"| OK["Healthy managed Collector"]
    O1 --> S["Correlate Get-NetTCPConnection listening ports"]
    O2 --> S
    O3 --> S
    S --> Out["Emit JSON + OTLP log to OneUptime + exit 2"]
```

### `Find-OpAMPOrphanCollectors.ps1` (Windows PowerShell 5.1 and PowerShell 7+)

Save this script as `C:\Program Files\Otelcol\Scripts\Find-OpAMPOrphanCollectors.ps1`. It avoids PowerShell 7-only operators and deprecated `Get-WmiObject`, so it runs identically on Windows Server 2016/2019/2022/2025 (PowerShell 5.1) and PowerShell 7+.

```powershell
<#
.SYNOPSIS
    Detects orphaned OpenTelemetry Collector processes left behind by an OpAMP Supervisor on Windows.
.DESCRIPTION
    Correlates Win32_Process parent PIDs, CreationDate timestamps (catching Windows PID reuse),
    --config paths matching storage.directory\effective.yaml, effective.yaml extensions.opamp.ppid,
    and Get-NetTCPConnection listening ports. Optionally ships an OTLP/HTTP JSON log event to OneUptime.
    Exit codes: 0 = healthy, 2 = orphaned Collector(s) detected, 1 = script error.
#>
[CmdletBinding()]
param(
    [string]$StorageDir = (Join-Path $env:ProgramData 'Otelcol\Supervisor'),
    [string]$SupervisorNamePattern = 'opampsupervisor',
    [string]$CollectorNamePattern = 'otelcol',
    [string]$OtlpLogsEndpoint = '',
    [string]$OneUptimeToken = $env:ONEUPTIME_TOKEN,
    [switch]$Json
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

function Normalize-WindowsPath {
    param([string]$PathValue)
    if ([string]::IsNullOrWhiteSpace($PathValue)) { return '' }
    $clean = $PathValue.Trim().Trim('"').Trim("'")
    # Strip optional OTel Collector file: URI scheme (e.g. --config=file:C:\...\effective.yaml)
    if ($clean.Length -ge 5 -and $clean.Substring(0, 5).ToLowerInvariant() -eq 'file:') {
        $clean = $clean.Substring(5)
    }
    $clean = $clean.Replace('/', '\').ToLowerInvariant()
    $isUnc = $clean.StartsWith('\\')
    while ($clean.Contains('\\')) {
        $clean = $clean.Replace('\\', '\')
    }
    if ($isUnc) {
        $clean = '\' + $clean
    }
    return $clean
}

function Get-ConfigFlagPaths {
    param([string]$CommandLine)
    $paths = New-Object System.Collections.Generic.List[string]
    if ([string]::IsNullOrWhiteSpace($CommandLine)) { return ,$paths.ToArray() }
    # Match all --config="path with spaces", --config=path, --config "path with spaces", or --config path
    $matches = [regex]::Matches(
        $CommandLine,
        '(?i)(?:^|\s)--config(?:=|\s+)(?:"([^"]+)"|''([^'']+)''|(\S+))'
    )
    foreach ($m in $matches) {
        for ($i = 1; $i -le 3; $i++) {
            if ($m.Groups[$i].Success) {
                $paths.Add($m.Groups[$i].Value)
                break
            }
        }
    }
    return ,$paths.ToArray()
}

function Get-EffectiveConfigPPID {
    param([string]$EffectiveYamlPath)
    if (-not (Test-Path -LiteralPath $EffectiveYamlPath)) { return 0 }
    $inExtensions = $false
    $inOpamp = $false
    $opampIndent = -1
    foreach ($rawLine in (Get-Content -LiteralPath $EffectiveYamlPath -ErrorAction SilentlyContinue)) {
        $noComment = ($rawLine -split '#', 2)[0]
        $trimmed = $noComment.Trim()
        if ($trimmed -eq '') { continue }
        $indent = $rawLine.Length - $rawLine.TrimStart(' ').Length
        if ($indent -eq 0) {
            $inExtensions = ($trimmed -eq 'extensions:')
            $inOpamp = $false
            $opampIndent = -1
            continue
        }
        if (-not $inExtensions) { continue }
        if ($inOpamp -and $indent -le $opampIndent) {
            $inOpamp = $false
            $opampIndent = -1
        }
        if (-not $inOpamp -and $trimmed -eq 'opamp:') {
            $inOpamp = $true
            $opampIndent = $indent
            continue
        }
        if ($inOpamp -and $trimmed -match '^ppid:\s*(\d+)\s*$') {
            return [int]$Matches[1]
        }
    }
    return 0
}

function Send-OneUptimeOtlpLog {
    param(
        [string]$Endpoint,
        [string]$Token,
        [hashtable]$Report
    )
    # Windows PowerShell 5.1 on Server 2016/2019 can default to TLS 1.0 unless TLS 1.2 is enabled
    if ($PSVersionTable.PSEdition -eq 'Desktop') {
        [Net.ServicePointManager]::SecurityProtocol = `
            [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
    }

    $nowNano = ([string]([DateTimeOffset]::UtcNow.ToUnixTimeMilliseconds() * 1000000L))
    $orphanList = @($Report.orphans)
    $orphanCount = $orphanList.Count
    $sevNum = 9
    $sevText = 'INFO'
    $orphanPids = @()
    $classes = @()
    $ports = @()

    foreach ($o in $orphanList) {
        $orphanPids += [string]$o.pid
        $classes += [string]$o.classification
        foreach ($sock in @($o.listening_sockets)) {
            $ports += ("{0}:{1}" -f $sock.local_addr, $sock.local_port)
        }
    }

    if ($orphanCount -gt 0) {
        $sevNum = 17
        $sevText = 'ERROR'
        $bodyText = "Detected $orphanCount orphaned OpenTelemetry Collector process(es) on $($Report.host_name) (pids=$($orphanPids -join ','), classes=$($classes -join ','))"
    } else {
        $bodyText = "opamp-orphan-audit clean on $($Report.host_name): $($Report.managed_collectors) managed collector(s), 0 orphans"
    }

    $payload = @{
        resourceLogs = @(
            @{
                resource = @{
                    attributes = @(
                        @{ key = 'service.name'; value = @{ stringValue = 'opamp-orphan-audit' } }
                        @{ key = 'host.name'; value = @{ stringValue = [string]$Report.host_name } }
                        @{ key = 'os.type'; value = @{ stringValue = 'windows' } }
                    )
                }
                scopeLogs = @(
                    @{
                        scope = @{ name = 'opamp.windows.orphan_audit' }
                        logRecords = @(
                            @{
                                timeUnixNano         = $nowNano
                                observedTimeUnixNano = $nowNano
                                severityNumber       = $sevNum
                                severityText         = $sevText
                                body                 = @{ stringValue = $bodyText }
                                attributes           = @(
                                    @{ key = 'opamp.storage_dir'; value = @{ stringValue = [string]$Report.storage_dir } }
                                    @{ key = 'opamp.managed_collectors'; value = @{ intValue = [string]$Report.managed_collectors } }
                                    @{ key = 'opamp.orphan_count'; value = @{ intValue = [string]$orphanCount } }
                                    @{ key = 'opamp.orphan_pids'; value = @{ stringValue = ($orphanPids -join ',') } }
                                    @{ key = 'opamp.orphan_classifications'; value = @{ stringValue = ($classes -join ',') } }
                                    @{ key = 'opamp.orphan_listening_ports'; value = @{ stringValue = ($ports -join ',') } }
                                )
                            }
                        )
                    }
                )
            }
        )
    }

    $headers = @{}
    if (-not [string]::IsNullOrWhiteSpace($Token)) {
        $headers['x-oneuptime-token'] = $Token
    }

    # IMPORTANT: Always pass -InputObject and -Depth 10; PowerShell's default depth of 2 truncates nested OTLP JSON,
    # and -InputObject avoids Windows PowerShell 5.1 pipeline unwrapping on single-element arrays.
    $jsonBody = ConvertTo-Json -InputObject $payload -Depth 10 -Compress
    Invoke-RestMethod -Method Post -Uri $Endpoint -Headers $headers -ContentType 'application/json' -Body $jsonBody -TimeoutSec 10 | Out-Null
}

try {
    $effectivePath = $StorageDir
    if (-not $effectivePath.ToLowerInvariant().EndsWith('effective.yaml')) {
        $effectivePath = Join-Path $StorageDir 'effective.yaml'
    }
    $normEffective = Normalize-WindowsPath $effectivePath
    $effectivePpid = Get-EffectiveConfigPPID -EffectiveYamlPath $effectivePath

    $allProcs = @(Get-CimInstance -ClassName Win32_Process)
    $procById = @{}
    $activeSupervisors = New-Object System.Collections.Generic.List[int]

    foreach ($p in $allProcs) {
        if ($null -eq $p) { continue }
        $procById[[int]$p.ProcessId] = $p
        if (-not [string]::IsNullOrEmpty($p.Name) -and $p.Name.ToLowerInvariant().Contains($SupervisorNamePattern.ToLowerInvariant())) {
            $activeSupervisors.Add([int]$p.ProcessId)
        }
    }

    # Build listening TCP socket index keyed by OwningProcess
    $socketsByPid = @{}
    $listeners = @(Get-NetTCPConnection -State Listen -ErrorAction SilentlyContinue)
    foreach ($conn in $listeners) {
        if ($null -eq $conn) { continue }
        $owner = [int]$conn.OwningProcess
        if (-not $socketsByPid.ContainsKey($owner)) {
            $socketsByPid[$owner] = New-Object System.Collections.Generic.List[hashtable]
        }
        $socketsByPid[$owner].Add(@{
            local_addr = [string]$conn.LocalAddress
            local_port = [int]$conn.LocalPort
        })
    }

    # Select only Collector processes managed by this Supervisor's storage.directory
    $managedCollectors = New-Object System.Collections.Generic.List[object]
    foreach ($p in $allProcs) {
        if ($null -eq $p -or [string]::IsNullOrEmpty($p.Name) -or -not $p.Name.ToLowerInvariant().Contains($CollectorNamePattern.ToLowerInvariant())) {
            continue
        }
        $cfgPaths = @(Get-ConfigFlagPaths -CommandLine ([string]$p.CommandLine))
        foreach ($cfgPath in $cfgPaths) {
            if ((Normalize-WindowsPath $cfgPath) -eq $normEffective) {
                $managedCollectors.Add($p)
                break
            }
        }
    }

    $orphans = New-Object System.Collections.Generic.List[hashtable]
    foreach ($col in $managedCollectors) {
        $pidInt = [int]$col.ProcessId
        $ppidInt = [int]$col.ParentProcessId
        $parent = $null
        if ($procById.ContainsKey($ppidInt)) {
            $parent = $procById[$ppidInt]
        }

        $classification = ''
        $reason = ''

        if ($null -eq $parent) {
            if ($managedCollectors.Count -gt 1) {
                $classification = 'dual_collector_orphan'
                $reason = "Parent supervisor PID $ppidInt is gone while $($managedCollectors.Count) collectors share $effectivePath"
            } else {
                $classification = 'parent_missing'
                $reason = "Parent supervisor PID $ppidInt no longer exists"
            }
        } elseif ([string]::IsNullOrEmpty($parent.Name) -or -not $parent.Name.ToLowerInvariant().Contains($SupervisorNamePattern.ToLowerInvariant())) {
            $classification = 'parent_pid_reused'
            $reason = "Parent PID $ppidInt now belongs to '$($parent.Name)' (created $($parent.CreationDate)); opampextension ppid polling is blinded"
        } elseif ($null -ne $parent.CreationDate -and $null -ne $col.CreationDate -and $parent.CreationDate -gt $col.CreationDate) {
            $classification = 'parent_pid_reused'
            $reason = "Parent PID $ppidInt ($($parent.Name)) started at $($parent.CreationDate) AFTER collector start $($col.CreationDate)"
        } elseif ($effectivePpid -gt 0 -and $ppidInt -ne $effectivePpid) {
            $classification = 'dual_collector_stale'
            $reason = "Collector parent PID $ppidInt does not match effective.yaml extensions.opamp.ppid=$effectivePpid"
        } elseif ($managedCollectors.Count -gt 1 -and $activeSupervisors.Count -eq 1 -and $ppidInt -ne $activeSupervisors[0]) {
            $classification = 'dual_collector_stale'
            $reason = "Collector parent PID $ppidInt differs from active supervisor PID $($activeSupervisors[0])"
        }

        if ($classification -ne '') {
            $boundSockets = @()
            if ($socketsByPid.ContainsKey($pidInt)) {
                $boundSockets = $socketsByPid[$pidInt].ToArray()
            }
            $createdUtc = ''
            if ($null -ne $col.CreationDate) {
                $createdUtc = $col.CreationDate.ToUniversalTime().ToString('o')
            }
            $orphans.Add(@{
                pid               = $pidInt
                parent_pid        = $ppidInt
                name              = [string]$col.Name
                creation_time_utc = $createdUtc
                command_line      = [string]$col.CommandLine
                classification    = $classification
                reason            = $reason
                listening_sockets = $boundSockets
            })
        }
    }

    $hostName = $env:COMPUTERNAME
    if ([string]::IsNullOrWhiteSpace($hostName)) {
        $hostName = [System.Net.Dns]::GetHostName()
    }

    $report = @{
        host_name              = $hostName
        checked_at_utc         = [DateTime]::UtcNow.ToString('o')
        storage_dir            = $StorageDir
        effective_config_path  = $effectivePath
        effective_config_ppid  = $effectivePpid
        active_supervisor_pids = $activeSupervisors.ToArray()
        managed_collectors     = $managedCollectors.Count
        orphans                = $orphans.ToArray()
    }

    if ($Json) {
        ConvertTo-Json -InputObject $report -Depth 6
    } else {
        Write-Host ("Host={0} ManagedCollectors={1} ActiveSupervisors=[{2}] Orphans={3}" -f `
            $report.host_name, $report.managed_collectors, ($activeSupervisors -join ','), $orphans.Count)
        foreach ($o in $orphans) {
            $portList = (@($o.listening_sockets) | ForEach-Object { "$($_.local_addr):$($_.local_port)" }) -join ', '
            Write-Warning ("ORPHAN PID={0} PPID={1} Class={2} Ports=[{3}] Reason={4}" -f `
                $o.pid, $o.parent_pid, $o.classification, $portList, $o.reason)
        }
    }

    if (-not [string]::IsNullOrWhiteSpace($OtlpLogsEndpoint)) {
        Send-OneUptimeOtlpLog -Endpoint $OtlpLogsEndpoint -Token $OneUptimeToken -Report $report
    }

    if ($orphans.Count -gt 0) {
        exit 2
    }
    exit 0
} catch {
    Write-Error $_
    exit 1
}
```

### Safe TOCTOU-Protected Remediation (`Stop-OpAMPOrphanCollectors.ps1`)

Never pipe PIDs blindly into `Stop-Process -Force` without re-verifying `CreationDate` immediately before terminating. On a busy Windows Server, an orphaned Collector could exit on its own between discovery and termination and have its PID reassigned to an unrelated process.

```powershell
<#
.SYNOPSIS
    Safely terminates verified orphaned OpAMP Collector processes with -WhatIf support
    and CreationDate re-verification to prevent TOCTOU PID-reuse kills.
#>
[CmdletBinding(SupportsShouldProcess = $true)]
param(
    [string]$AuditScriptPath = 'C:\Program Files\Otelcol\Scripts\Find-OpAMPOrphanCollectors.ps1',
    [string]$StorageDir = (Join-Path $env:ProgramData 'Otelcol\Supervisor'),
    [string]$ServiceName = 'opampsupervisor',
    [switch]$RestartServiceAfterCleanup
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$global:LASTEXITCODE = 0
$rawJson = & $AuditScriptPath -StorageDir $StorageDir -Json
$auditExit = if (Test-Path variable:LASTEXITCODE) { $LASTEXITCODE } else { 1 }
if ($auditExit -eq 0) {
    Write-Host 'No orphaned OpenTelemetry Collector processes detected.'
    exit 0
}
if ($auditExit -ne 2) {
    throw "Audit script failed with exit code $auditExit"
}

# Join lines before ConvertFrom-Json so Windows PowerShell 5.1 does not choke on multi-line arrays
$report = (@($rawJson) -join [Environment]::NewLine) | ConvertFrom-Json

# Preserve tail of agent.log before cleanup so crash/wedged-shutdown evidence is not lost
$agentLog = Join-Path $StorageDir 'agent.log'
if (Test-Path -LiteralPath $agentLog) {
    $snapshotPath = Join-Path $StorageDir ("orphan-forensics-{0}.log" -f (Get-Date -Format 'yyyyMMdd-HHmmss'))
    if ($PSCmdlet.ShouldProcess($snapshotPath, 'Save agent.log forensics snapshot')) {
        Get-Content -LiteralPath $agentLog -Tail 200 | Set-Content -LiteralPath $snapshotPath -Encoding UTF8
        Write-Host "Saved agent.log tail to $snapshotPath"
    }
}

foreach ($orphan in @($report.orphans)) {
    $targetPid = [int]$orphan.pid
    if ([string]::IsNullOrWhiteSpace([string]$orphan.creation_time_utc)) {
        Write-Warning "Skipping PID $($targetPid): missing creation_time_utc; refusing unsafe kill without TOCTOU verification."
        continue
    }
    $expectedCreatedUtc = [DateTimeOffset]::Parse(
        [string]$orphan.creation_time_utc,
        [System.Globalization.CultureInfo]::InvariantCulture,
        [System.Globalization.DateTimeStyles]::RoundtripKind
    ).UtcDateTime

    # Re-query Win32_Process right before termination to guarantee PID has not been reused
    $live = Get-CimInstance -ClassName Win32_Process -Filter "ProcessId = $targetPid" -ErrorAction SilentlyContinue
    if ($null -eq $live) {
        Write-Host "PID $targetPid already exited before remediation."
        continue
    }
    if ($null -eq $live.CreationDate) {
        Write-Warning "Skipping PID $($targetPid): unable to read live CreationDate; refusing unsafe kill."
        continue
    }

    $liveCreatedUtc = $live.CreationDate.ToUniversalTime()
    $skewSeconds = [Math]::Abs(($liveCreatedUtc - $expectedCreatedUtc).TotalSeconds)
    if ($skewSeconds -gt 1.0 -or $live.Name -ne $orphan.name) {
        Write-Warning "Skipping PID $($targetPid): process identity changed (TOCTOU PID reuse guard triggered)."
        continue
    }

    $actionDesc = "Terminate orphaned $($orphan.name) (PID $targetPid, class=$($orphan.classification))"
    if ($PSCmdlet.ShouldProcess("PID $targetPid", $actionDesc)) {
        Stop-Process -Id $targetPid -Force -ErrorAction Stop
        Write-Host "Terminated orphaned PID $targetPid ($($orphan.classification))."
    }
}

if ($RestartServiceAfterCleanup) {
    if ($PSCmdlet.ShouldProcess($ServiceName, 'Restart Windows service after orphan cleanup')) {
        Restart-Service -Name $ServiceName -Force
        Write-Host "Restarted Windows service '$ServiceName'."
    }
}
```

Test it in dry-run mode first:

```powershell
& 'C:\Program Files\Otelcol\Scripts\Stop-OpAMPOrphanCollectors.ps1' -WhatIf
```

---

## Detection Option 2: Zero-CGO Native Windows Go Audit Binary

On heavily loaded Windows Servers or hosts locked down with PowerShell Constrained Language Mode, spawning PowerShell and querying WMI/CIM every minute adds unnecessary CPU and memory overhead. A tiny, zero-CGO Go binary (`opamp-orphan-audit.exe`) using `golang.org/x/sys/windows` reads process metadata, kernel `CreationTime`, command lines (`NtQueryInformationProcess` with `ProcessCommandLineInformation`, which requires only `PROCESS_QUERY_LIMITED_INFORMATION` on Windows Server 2012 R2+), Job Object membership (`IsProcessInJob`), and IPv4/IPv6 TCP listeners (`GetExtendedTcpTable`) directly through Win32 APIs in milliseconds.

### Core Classifier and OTLP Log Exporter (`audit.go`)

Keeping the classifier independent of Win32 syscalls lets you unit-test every Windows PID-reuse and dual-Collector edge case on any OS in CI:

```go
package main

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"os"
	"path/filepath"
	"slices"
	"strconv"
	"strings"
	"time"
)

type ProcessInfo struct {
	PID            uint32    `json:"pid"`
	ParentPID      uint32    `json:"parent_pid"`
	Name           string    `json:"name"`
	ExecutablePath string    `json:"executable_path,omitempty"`
	CommandLine    string    `json:"command_line,omitempty"`
	CreationTime   time.Time `json:"creation_time"`
	InJob          bool      `json:"in_job"`
}

type ListeningSocket struct {
	Protocol  string `json:"protocol"`
	LocalAddr string `json:"local_addr"`
	LocalPort uint16 `json:"local_port"`
	OwningPID uint32 `json:"owning_pid"`
}

type OrphanFinding struct {
	PID                  uint32            `json:"pid"`
	ParentPID            uint32            `json:"parent_pid"`
	Name                 string            `json:"name"`
	CommandLine          string            `json:"command_line"`
	CreationTime         time.Time         `json:"creation_time"`
	InJob                bool              `json:"in_job"`
	Classification       string            `json:"classification"`
	Reason               string            `json:"reason"`
	ListeningSockets     []ListeningSocket `json:"listening_sockets,omitempty"`
	ObservedParentName   string            `json:"observed_parent_name,omitempty"`
	ObservedParentCreate *time.Time        `json:"observed_parent_creation_time,omitempty"`
}

type AuditReport struct {
	HostName             string          `json:"host_name"`
	CheckedAt            time.Time       `json:"checked_at"`
	StorageDir           string          `json:"storage_dir"`
	EffectiveConfigPath  string          `json:"effective_config_path"`
	EffectiveConfigPPID  uint32          `json:"effective_config_ppid,omitempty"`
	ActiveSupervisorPIDs []uint32        `json:"active_supervisor_pids"`
	ManagedCollectors    int             `json:"managed_collectors"`
	Orphans              []OrphanFinding `json:"orphans"`
}

type AuditOptions struct {
	HostName           string
	StorageDir         string
	SupervisorExeMatch string
	CollectorExeMatch  string
	EffectivePPID      uint32
	Now                time.Time
}

func normalizeWindowsPath(p string) string {
	trimmed := strings.TrimSpace(strings.Trim(p, `"'`))
	if len(trimmed) >= 5 && strings.EqualFold(trimmed[:5], "file:") {
		trimmed = trimmed[5:]
	}
	replaced := strings.ReplaceAll(trimmed, "/", `\`)
	cleaned := strings.ToLower(replaced)
	isUNC := strings.HasPrefix(cleaned, `\\`)
	for strings.Contains(cleaned, `\\`) {
		cleaned = strings.ReplaceAll(cleaned, `\\`, `\`)
	}
	if isUNC {
		cleaned = `\` + cleaned
	}
	return cleaned
}

func resolveEffectiveConfigPath(storageDir string) string {
	if strings.HasSuffix(strings.ToLower(storageDir), "effective.yaml") {
		return storageDir
	}
	if strings.Contains(storageDir, `\`) {
		return strings.TrimRight(storageDir, `\`) + `\effective.yaml`
	}
	return filepath.Join(storageDir, "effective.yaml")
}

func splitCommandLine(cmdLine string) []string {
	var out []string
	var cur strings.Builder
	inQuotes := false
	for i := 0; i < len(cmdLine); i++ {
		ch := cmdLine[i]
		switch {
		case ch == '"':
			inQuotes = !inQuotes
		case (ch == ' ' || ch == '\t') && !inQuotes:
			if cur.Len() > 0 {
				out = append(out, cur.String())
				cur.Reset()
			}
		default:
			cur.WriteByte(ch)
		}
	}
	if cur.Len() > 0 {
		out = append(out, cur.String())
	}
	return out
}

func extractConfigFlagPaths(cmdLine string) []string {
	tokens := splitCommandLine(cmdLine)
	var paths []string
	for i := 0; i < len(tokens); i++ {
		tok := tokens[i]
		lower := strings.ToLower(tok)
		if strings.HasPrefix(lower, "--config=") {
			paths = append(paths, tok[len("--config="):])
		} else if lower == "--config" && i+1 < len(tokens) {
			paths = append(paths, tokens[i+1])
			i++
		}
	}
	return paths
}

func ParseEffectiveConfigPPID(content string) uint32 {
	inExtensions := false
	inOpAMP := false
	opampIndent := -1
	for _, raw := range strings.Split(content, "\n") {
		line := strings.TrimRight(raw, "\r")
		if idx := strings.IndexByte(line, '#'); idx >= 0 {
			line = line[:idx]
		}
		trimmed := strings.TrimSpace(line)
		if trimmed == "" {
			continue
		}
		indent := len(line) - len(strings.TrimLeft(line, " "))
		if indent == 0 {
			inExtensions = (trimmed == "extensions:")
			inOpAMP = false
			opampIndent = -1
			continue
		}
		if !inExtensions {
			continue
		}
		if inOpAMP && indent <= opampIndent {
			inOpAMP = false
			opampIndent = -1
		}
		if !inOpAMP && trimmed == "opamp:" {
			inOpAMP = true
			opampIndent = indent
			continue
		}
		if inOpAMP && strings.HasPrefix(trimmed, "ppid:") {
			val := strings.TrimSpace(strings.TrimPrefix(trimmed, "ppid:"))
			if n, err := strconv.ParseUint(val, 10, 32); err == nil {
				return uint32(n)
			}
		}
	}
	return 0
}

func ReadEffectiveConfigPPID(effectiveConfigPath string) uint32 {
	data, err := os.ReadFile(effectiveConfigPath)
	if err != nil {
		return 0
	}
	return ParseEffectiveConfigPPID(string(data))
}

func AnalyzeOrphans(procs []ProcessInfo, sockets []ListeningSocket, opts AuditOptions) AuditReport {
	now := opts.Now
	if now.IsZero() {
		now = time.Now().UTC()
	}
	supMatch := strings.ToLower(opts.SupervisorExeMatch)
	if supMatch == "" {
		supMatch = "opampsupervisor"
	}
	colMatch := strings.ToLower(opts.CollectorExeMatch)
	if colMatch == "" {
		colMatch = "otelcol"
	}

	effectivePath := resolveEffectiveConfigPath(opts.StorageDir)
	normEffective := normalizeWindowsPath(effectivePath)

	byPID := make(map[uint32]ProcessInfo, len(procs))
	activeSupervisors := []uint32{}
	for _, p := range procs {
		byPID[p.PID] = p
		if strings.Contains(strings.ToLower(p.Name), supMatch) {
			activeSupervisors = append(activeSupervisors, p.PID)
		}
	}
	slices.Sort(activeSupervisors)

	socketsByPID := make(map[uint32][]ListeningSocket)
	for _, s := range sockets {
		socketsByPID[s.OwningPID] = append(socketsByPID[s.OwningPID], s)
	}

	var managed []ProcessInfo
	for _, p := range procs {
		if !strings.Contains(strings.ToLower(p.Name), colMatch) {
			continue
		}
		for _, cfgPath := range extractConfigFlagPaths(p.CommandLine) {
			if cfgPath != "" && normalizeWindowsPath(cfgPath) == normEffective {
				managed = append(managed, p)
				break
			}
		}
	}

	findings := []OrphanFinding{}
	for _, c := range managed {
		parent, parentExists := byPID[c.ParentPID]
		var classification, reason, parentName string
		var parentCreate *time.Time

		switch {
		case !parentExists:
			classification = "parent_missing"
			reason = fmt.Sprintf("parent supervisor PID %d no longer exists", c.ParentPID)
		case !strings.Contains(strings.ToLower(parent.Name), supMatch):
			t := parent.CreationTime
			parentName = parent.Name
			parentCreate = &t
			classification = "parent_pid_reused"
			reason = fmt.Sprintf(
				"parent PID %d now belongs to %q (created %s) rather than %s; opampextension ppid polling is blinded by PID reuse",
				c.ParentPID, parent.Name, parent.CreationTime.UTC().Format(time.RFC3339), supMatch,
			)
		case !parent.CreationTime.IsZero() && !c.CreationTime.IsZero() && parent.CreationTime.After(c.CreationTime):
			t := parent.CreationTime
			parentName = parent.Name
			parentCreate = &t
			classification = "parent_pid_reused"
			reason = fmt.Sprintf(
				"parent PID %d (%s) was created at %s, AFTER collector start %s (same-name PID reuse after restart)",
				c.ParentPID, parent.Name, parent.CreationTime.UTC().Format(time.RFC3339), c.CreationTime.UTC().Format(time.RFC3339),
			)
		case opts.EffectivePPID != 0 && c.ParentPID != opts.EffectivePPID:
			t := parent.CreationTime
			parentName = parent.Name
			parentCreate = &t
			classification = "dual_collector_stale"
			reason = fmt.Sprintf(
				"collector parent PID %d does not match effective.yaml extensions.opamp.ppid=%d; stale collector overlaps a restarted supervisor",
				c.ParentPID, opts.EffectivePPID,
			)
		case len(managed) > 1 && len(activeSupervisors) == 1 && c.ParentPID != activeSupervisors[0]:
			t := parent.CreationTime
			parentName = parent.Name
			parentCreate = &t
			classification = "dual_collector_stale"
			reason = fmt.Sprintf(
				"collector parent PID %d differs from active supervisor PID %d while %d collectors share %s",
				c.ParentPID, activeSupervisors[0], len(managed), effectivePath,
			)
		}

		if classification != "" {
			if classification == "parent_missing" && len(managed) > 1 {
				classification = "dual_collector_orphan"
				reason = fmt.Sprintf(
					"parent supervisor PID %d is gone while %d collectors share %s (port conflict or duplicate telemetry risk)",
					c.ParentPID, len(managed), effectivePath,
				)
			}
			findings = append(findings, OrphanFinding{
				PID:                  c.PID,
				ParentPID:            c.ParentPID,
				Name:                 c.Name,
				CommandLine:          c.CommandLine,
				CreationTime:         c.CreationTime,
				InJob:                c.InJob,
				Classification:       classification,
				Reason:               reason,
				ListeningSockets:     socketsByPID[c.PID],
				ObservedParentName:   parentName,
				ObservedParentCreate: parentCreate,
			})
		}
	}

	return AuditReport{
		HostName:             opts.HostName,
		CheckedAt:            now.UTC(),
		StorageDir:           opts.StorageDir,
		EffectiveConfigPath:  effectivePath,
		EffectiveConfigPPID:  opts.EffectivePPID,
		ActiveSupervisorPIDs: activeSupervisors,
		ManagedCollectors:    len(managed),
		Orphans:              findings,
	}
}

func BuildOTLPLogsPayload(report AuditReport) ([]byte, error) {
	ts := report.CheckedAt
	if ts.IsZero() || ts.UnixNano() < 0 {
		ts = time.Now().UTC()
	}
	nowNano := strconv.FormatInt(ts.UnixNano(), 10)
	sevNumber, sevText := 9, "INFO"
	body := fmt.Sprintf("opamp-orphan-audit clean on %s: %d managed collector(s), 0 orphans",
		report.HostName, report.ManagedCollectors)

	orphanPIDs := make([]string, 0, len(report.Orphans))
	classifications := make([]string, 0, len(report.Orphans))
	boundPorts := make([]string, 0)
	for _, o := range report.Orphans {
		orphanPIDs = append(orphanPIDs, strconv.FormatUint(uint64(o.PID), 10))
		classifications = append(classifications, o.Classification)
		for _, s := range o.ListeningSockets {
			boundPorts = append(boundPorts, fmt.Sprintf("%s:%d", s.LocalAddr, s.LocalPort))
		}
	}

	if len(report.Orphans) > 0 {
		sevNumber, sevText = 17, "ERROR"
		body = fmt.Sprintf("Detected %d orphaned OpenTelemetry Collector process(es) on %s (pids=%s, classes=%s)",
			len(report.Orphans), report.HostName, strings.Join(orphanPIDs, ","), strings.Join(classifications, ","))
	}

	payload := map[string]any{
		"resourceLogs": []map[string]any{
			{
				"resource": map[string]any{
					"attributes": []map[string]any{
						{"key": "service.name", "value": map[string]any{"stringValue": "opamp-orphan-audit"}},
						{"key": "host.name", "value": map[string]any{"stringValue": report.HostName}},
						{"key": "os.type", "value": map[string]any{"stringValue": "windows"}},
					},
				},
				"scopeLogs": []map[string]any{
					{
						"scope": map[string]any{"name": "opamp.windows.orphan_audit"},
						"logRecords": []map[string]any{
							{
								"timeUnixNano":         nowNano,
								"observedTimeUnixNano": nowNano,
								"severityNumber":       sevNumber,
								"severityText":         sevText,
								"body":                 map[string]any{"stringValue": body},
								"attributes": []map[string]any{
									{"key": "opamp.storage_dir", "value": map[string]any{"stringValue": report.StorageDir}},
									{"key": "opamp.managed_collectors", "value": map[string]any{"intValue": strconv.Itoa(report.ManagedCollectors)}},
									{"key": "opamp.orphan_count", "value": map[string]any{"intValue": strconv.Itoa(len(report.Orphans))}},
									{"key": "opamp.orphan_pids", "value": map[string]any{"stringValue": strings.Join(orphanPIDs, ",")}},
									{"key": "opamp.orphan_classifications", "value": map[string]any{"stringValue": strings.Join(classifications, ",")}},
									{"key": "opamp.orphan_listening_ports", "value": map[string]any{"stringValue": strings.Join(boundPorts, ",")}},
								},
							},
						},
					},
				},
			},
		},
	}

	return json.Marshal(payload)
}

func SendOTLPLogs(ctx context.Context, endpoint, oneUptimeToken string, payload []byte) error {
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, endpoint, bytes.NewReader(payload))
	if err != nil {
		return err
	}
	req.Header.Set("Content-Type", "application/json")
	if oneUptimeToken != "" {
		req.Header.Set("x-oneuptime-token", oneUptimeToken)
	}

	client := &http.Client{Timeout: 10 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()

	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		return fmt.Errorf("OTLP logs export failed with HTTP %d", resp.StatusCode)
	}
	return nil
}
```

### Native Win32 Collector (`collect_windows.go`) and CLI (`main.go`)

```go
//go:build windows

package main

import (
	"fmt"
	"net/netip"
	"runtime"
	"time"
	"unsafe"

	"golang.org/x/sys/windows"
)

var (
	kernel32DLL             = windows.NewLazySystemDLL("kernel32.dll")
	isProcessInJobProc      = kernel32DLL.NewProc("IsProcessInJob")
	iphlpapiDLL             = windows.NewLazySystemDLL("iphlpapi.dll")
	getExtendedTcpTableProc = iphlpapiDLL.NewProc("GetExtendedTcpTable")
)

const (
	tcpTableOwnerPidListener = 3
	mibTcpStateListen        = 2
)

type mibTCPRowOwnerPID struct {
	State      uint32
	LocalAddr  uint32
	LocalPort  uint32
	RemoteAddr uint32
	RemotePort uint32
	OwningPID  uint32
}

type mibTCP6RowOwnerPID struct {
	LocalAddr     [16]byte
	LocalScopeID  uint32
	LocalPort     uint32
	RemoteAddr    [16]byte
	RemoteScopeID uint32
	RemotePort    uint32
	State         uint32
	OwningPID     uint32
}

func collectSystemSnapshot() ([]ProcessInfo, []ListeningSocket, error) {
	procs, err := listWindowsProcesses()
	if err != nil {
		return nil, nil, err
	}
	sockets, err := listWindowsListeningSockets()
	if err != nil {
		return procs, nil, err
	}
	return procs, sockets, nil
}

func listWindowsProcesses() ([]ProcessInfo, error) {
	snap, err := windows.CreateToolhelp32Snapshot(windows.TH32CS_SNAPPROCESS, 0)
	if err != nil {
		return nil, fmt.Errorf("CreateToolhelp32Snapshot: %w", err)
	}
	defer windows.CloseHandle(snap)

	var entry windows.ProcessEntry32
	entry.Size = uint32(unsafe.Sizeof(entry))
	if err := windows.Process32First(snap, &entry); err != nil {
		return nil, fmt.Errorf("Process32First: %w", err)
	}

	var procs []ProcessInfo
	for {
		info := ProcessInfo{
			PID:       entry.ProcessID,
			ParentPID: entry.ParentProcessID,
			Name:      windows.UTF16ToString(entry.ExeFile[:]),
		}
		enrichWindowsProcess(&info)
		procs = append(procs, info)

		if err := windows.Process32Next(snap, &entry); err != nil {
			if err == windows.ERROR_NO_MORE_FILES {
				break
			}
			return nil, fmt.Errorf("Process32Next: %w", err)
		}
	}
	return procs, nil
}

func enrichWindowsProcess(info *ProcessInfo) {
	h, err := windows.OpenProcess(windows.PROCESS_QUERY_LIMITED_INFORMATION, false, info.PID)
	if err != nil {
		return
	}
	defer windows.CloseHandle(h)

	var creation, exitT, kernelT, userT windows.Filetime
	if err := windows.GetProcessTimes(h, &creation, &exitT, &kernelT, &userT); err == nil {
		info.CreationTime = time.Unix(0, creation.Nanoseconds()).UTC()
	}

	exeBuf := make([]uint16, 1024)
	exeLen := uint32(len(exeBuf))
	if err := windows.QueryFullProcessImageName(h, 0, &exeBuf[0], &exeLen); err == nil {
		info.ExecutablePath = windows.UTF16ToString(exeBuf[:exeLen])
	}

	// IsProcessInJob(h, 0, ...) reports membership in *any* Job Object (Windows SCM or OS
	// subsystems can assign jobs without KILL_ON_JOB_CLOSE). in_job=false proves no job is
	// attached; in_job=true alone does not prove issue #51076 kill-on-close enforcement.
	var inJob int32
	if r, _, _ := isProcessInJobProc.Call(uintptr(h), 0, uintptr(unsafe.Pointer(&inJob))); r != 0 {
		info.InJob = inJob != 0
	}

	if cmdLine, err := queryProcessCommandLine(h); err == nil {
		info.CommandLine = cmdLine
	}
}

func queryProcessCommandLine(h windows.Handle) (string, error) {
	var needed uint32
	_ = windows.NtQueryInformationProcess(h, windows.ProcessCommandLineInformation, nil, 0, &needed)
	minSize := uint32(unsafe.Sizeof(windows.NTUnicodeString{}))
	if needed < minSize {
		needed = 4096
	}
	buf := make([]byte, needed)
	if err := windows.NtQueryInformationProcess(
		h,
		windows.ProcessCommandLineInformation,
		unsafe.Pointer(&buf[0]),
		uint32(len(buf)),
		&needed,
	); err != nil {
		return "", err
	}
	us := (*windows.NTUnicodeString)(unsafe.Pointer(&buf[0]))
	res := us.String()
	runtime.KeepAlive(buf)
	return res, nil
}

func decodeNetworkPort(raw uint32) uint16 {
	return uint16((raw&0xff)<<8 | (raw>>8)&0xff)
}

func fetchExtendedTcpTable(family uint32) ([]byte, error) {
	var size uint32
	_, _, _ = getExtendedTcpTableProc.Call(0, uintptr(unsafe.Pointer(&size)), 1, uintptr(family), tcpTableOwnerPidListener, 0)
	if size == 0 {
		return nil, nil
	}
	// Retry up to 3 times if active TCP listeners grow between the size probe and table copy
	for attempt := 0; attempt < 3; attempt++ {
		buf := make([]byte, size)
		ret, _, _ := getExtendedTcpTableProc.Call(
			uintptr(unsafe.Pointer(&buf[0])),
			uintptr(unsafe.Pointer(&size)),
			1,
			uintptr(family),
			tcpTableOwnerPidListener,
			0,
		)
		if ret == 0 {
			return buf, nil
		}
		if ret != uintptr(windows.ERROR_INSUFFICIENT_BUFFER) {
			return nil, fmt.Errorf("GetExtendedTcpTable(family=%d) returned %d", family, ret)
		}
	}
	return nil, fmt.Errorf("GetExtendedTcpTable(family=%d) returned ERROR_INSUFFICIENT_BUFFER after retries", family)
}

func listWindowsListeningSockets() ([]ListeningSocket, error) {
	v4, err := listTCPListenersIPv4()
	if err != nil {
		return nil, err
	}
	v6, err := listTCPListenersIPv6()
	if err != nil {
		return v4, nil
	}
	return append(v4, v6...), nil
}

func listTCPListenersIPv4() ([]ListeningSocket, error) {
	buf, err := fetchExtendedTcpTable(windows.AF_INET)
	if err != nil || len(buf) < 4 {
		return nil, err
	}

	count := *(*uint32)(unsafe.Pointer(&buf[0]))
	rowSize := unsafe.Sizeof(mibTCPRowOwnerPID{})
	var sockets []ListeningSocket
	for i := uint32(0); i < count; i++ {
		offset := uintptr(4) + uintptr(i)*rowSize
		if offset+rowSize > uintptr(len(buf)) {
			break
		}
		row := (*mibTCPRowOwnerPID)(unsafe.Pointer(&buf[offset]))
		if row.State != mibTcpStateListen {
			continue
		}
		addr := [4]byte{byte(row.LocalAddr), byte(row.LocalAddr >> 8), byte(row.LocalAddr >> 16), byte(row.LocalAddr >> 24)}
		sockets = append(sockets, ListeningSocket{
			Protocol:  "tcp4",
			LocalAddr: netip.AddrFrom4(addr).String(),
			LocalPort: decodeNetworkPort(row.LocalPort),
			OwningPID: row.OwningPID,
		})
	}
	return sockets, nil
}

func listTCPListenersIPv6() ([]ListeningSocket, error) {
	buf, err := fetchExtendedTcpTable(windows.AF_INET6)
	if err != nil || len(buf) < 4 {
		return nil, err
	}

	count := *(*uint32)(unsafe.Pointer(&buf[0]))
	rowSize := unsafe.Sizeof(mibTCP6RowOwnerPID{})
	var sockets []ListeningSocket
	for i := uint32(0); i < count; i++ {
		offset := uintptr(4) + uintptr(i)*rowSize
		if offset+rowSize > uintptr(len(buf)) {
			break
		}
		row := (*mibTCP6RowOwnerPID)(unsafe.Pointer(&buf[offset]))
		if row.State != mibTcpStateListen {
			continue
		}
		sockets = append(sockets, ListeningSocket{
			Protocol:  "tcp6",
			LocalAddr: netip.AddrFrom16(row.LocalAddr).String(),
			LocalPort: decodeNetworkPort(row.LocalPort),
			OwningPID: row.OwningPID,
		})
	}
	return sockets, nil
}
```

Add `collect_other.go` so `go test` runs cleanly on macOS and Linux CI runners:

```go
//go:build !windows

package main

import "errors"

func collectSystemSnapshot() ([]ProcessInfo, []ListeningSocket, error) {
	return nil, nil, errors.New("live process auditing requires Windows; run `go test ./...` for platform-independent verification")
}
```

Then add `main.go` as the CLI entry point:

```go
package main

import (
	"context"
	"encoding/json"
	"flag"
	"fmt"
	"os"
	"path/filepath"
	"time"
)

func defaultStorageDir() string {
	programData := os.Getenv("ProgramData")
	if programData == "" {
		programData = `C:\ProgramData`
	}
	return filepath.Join(programData, "Otelcol", "Supervisor")
}

func main() {
	storageDir := flag.String("storage-dir", defaultStorageDir(), "OpAMP Supervisor storage.directory path")
	supervisorMatch := flag.String("supervisor-name", "opampsupervisor", "Substring matching the Supervisor executable name")
	collectorMatch := flag.String("collector-name", "otelcol", "Substring matching the Collector executable name")
	otlpEndpoint := flag.String("otlp-endpoint", "", "Optional OTLP/HTTP logs endpoint (e.g. https://oneuptime.com/otlp/v1/logs)")
	oneUptimeToken := flag.String("oneuptime-token", os.Getenv("ONEUPTIME_TOKEN"), "OneUptime ingestion token (x-oneuptime-token)")
	flag.Parse()

	hostName, err := os.Hostname()
	if err != nil {
		hostName = "unknown-windows-host"
	}

	procs, sockets, err := collectSystemSnapshot()
	if err != nil {
		fmt.Fprintf(os.Stderr, "error collecting process snapshot: %v\n", err)
		os.Exit(1)
	}

	effectivePath := resolveEffectiveConfigPath(*storageDir)

	report := AnalyzeOrphans(procs, sockets, AuditOptions{
		HostName:           hostName,
		StorageDir:         *storageDir,
		SupervisorExeMatch: *supervisorMatch,
		CollectorExeMatch:  *collectorMatch,
		EffectivePPID:      ReadEffectiveConfigPPID(effectivePath),
		Now:                time.Now().UTC(),
	})

	enc := json.NewEncoder(os.Stdout)
	enc.SetIndent("", "  ")
	if err := enc.Encode(report); err != nil {
		fmt.Fprintf(os.Stderr, "error encoding report: %v\n", err)
		os.Exit(1)
	}

	if *otlpEndpoint != "" {
		payload, err := BuildOTLPLogsPayload(report)
		if err != nil {
			fmt.Fprintf(os.Stderr, "error building OTLP logs payload: %v\n", err)
			os.Exit(1)
		}
		if err := SendOTLPLogs(context.Background(), *otlpEndpoint, *oneUptimeToken, payload); err != nil {
			fmt.Fprintf(os.Stderr, "error exporting OTLP logs: %v\n", err)
			os.Exit(1)
		}
	}

	if len(report.Orphans) > 0 {
		os.Exit(2)
	}
}
```

### Build and Test Verification

Initialize the Go module, cross-compile for Windows (`amd64`), and run the platform-independent unit tests (verified locally with Go 1.26 / `golang.org/x/sys v0.50.0`: `go test -race` passed across classifier, YAML `ppid`, HTTP export, and `go.opentelemetry.io/collector/pdata/plog/plogotlp` `ExportRequest.UnmarshalJSON` checks, while `collect_windows.go` was verified via `GOOS=windows GOARCH=amd64 go vet` and `go build` cross-compilation rather than live Windows kernel execution):

```bash
go mod init opamp-orphan-audit
go get golang.org/x/sys/windows
go test -race -v ./...
GOOS=windows GOARCH=amd64 go vet ./...
GOOS=windows GOARCH=amd64 go build -o opamp-orphan-audit.exe .
```

Schedule `opamp-orphan-audit.exe` on Windows Server via Task Scheduler under `SYSTEM` every 60 seconds (set `ONEUPTIME_TOKEN` as a Machine-level environment variable or pass `-oneuptime-token` securely):

```powershell
# Include -RepetitionDuration on Windows Server 2016/2019/2022 where -RepetitionInterval requires it
$action = New-ScheduledTaskAction `
    -Execute 'C:\Program Files\Otelcol\opamp-orphan-audit.exe' `
    -Argument '-storage-dir "C:\ProgramData\Otelcol\Supervisor" -otlp-endpoint "https://oneuptime.com/otlp/v1/logs"'
$trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) `
    -RepetitionInterval (New-TimeSpan -Minutes 1) `
    -RepetitionDuration (New-TimeSpan -Days 9999)
Register-ScheduledTask -TaskName 'OpAMPOrphanAudit' -Action $action -Trigger $trigger -User 'SYSTEM' -RunLevel Highest
```

### Comparing Detection Approaches vs. Upstream Job Objects

| Capability | PowerShell (`Find-OpAMPOrphanCollectors.ps1`) | Go Binary (`opamp-orphan-audit.exe`) | Upstream Windows Job Object (`#51076`, Not Yet Shipped) |
| :--- | :--- | :--- | :--- |
| Works today on `v0.166.0` | Yes (PowerShell 5.1 & 7+) | Yes (zero-CGO `windows/amd64`) | No (open enhancement as of `v0.166.0`) |
| Catches Windows PID reuse | Yes (`Win32_Process.CreationDate`) | Yes (`GetProcessTimes` kernel `FILETIME`) | N/A (OS kills child instantly on Supervisor exit) |
| Catches dual-Collector overlap | Yes (`effective.yaml` `ppid` + multi-PID) | Yes (`effective.yaml` `ppid` + multi-PID) | Prevents overlap when old Supervisor dies |
| Maps bound TCP ports (`4317`/`4318`) | Yes (`Get-NetTCPConnection`) | Yes (`GetExtendedTcpTable` IPv4 + IPv6) | Releases ports automatically on job close |
| Runtime overhead per 60s check | Moderate (PowerShell + CIM startup) | Minimal (single native PE32+ binary) | Zero polling (kernel handle teardown) |
| Works under PowerShell Constrained Language Mode | Requires signing/allowlisting | Yes (native binary) | Yes (built into `opampsupervisor.exe`) |

---

## Hardening Supervisor Config and Windows Service Recovery

Detection catches orphans quickly, but tuning `supervisor.yaml` and Windows SCM recovery rules prevents the most common race conditions in the first place.

### Hardened Windows `supervisor.yaml` (`v0.166.0`-Verified)

```yaml
server:
  endpoint: wss://opamp.internal.example.com:4320/v1/opamp

capabilities:
  accepts_remote_config: true
  reports_effective_config: true
  reports_health: true
  reports_own_metrics: true
  reports_own_logs: true
  reports_heartbeat: true

storage:
  directory: C:\ProgramData\Otelcol\Supervisor

# Keep Supervisor healthcheck (13133) separate from Collector health_check (13134)
healthcheck:
  endpoint: 127.0.0.1:13133

agent:
  executable: C:\Program Files\Otelcol\otelcol-contrib.exe
  # Tighten default 5s orphan poll window to 2s
  orphan_detection_interval: 2s
  # Must stay well below Windows SCM's ~30s StopPending limit
  stop_grace_period: 10s
  bootstrap_timeout: 5s
  config_apply_timeout: 15s
  collector_crash_log_snippet_kib: 4
  automatic_config_rollback: true
  startup_fallback_configs:
    - C:\ProgramData\Otelcol\fallback.yaml
  description:
    include_resource_attributes: true
    # Stamps every Collector with its parent Supervisor's ephemeral UUID (crucial for OneUptime!)
    include_supervisor_instance_id: true

telemetry:
  logs:
    level: info
    encoding: json
```

### Align Windows SCM Restart Delay with `orphan_detection_interval`

Do **not** configure Windows Service recovery with an immediate `restart/1000` (1-second) delay while `agent.orphan_detection_interval` is `5s` or even `2s`. If the Supervisor crashes, a 1-second restart guarantees the replacement Supervisor spawns a new Collector while the old Collector is still alive and bound to `4317`/`4318`.

Set the first SCM failure restart delay to at least `15000` ms (15 seconds) - longer than `orphan_detection_interval` (`2s`) plus normal Collector pipeline drain time:

```powershell
# Configure Windows Service recovery so the old Collector can self-exit via monitorPPID
# before the replacement Supervisor starts and binds OTLP ports
sc.exe failure opampsupervisor reset= 86400 actions= restart/15000/restart/30000/restart/60000
sc.exe failureflag opampsupervisor 1
```

### Windows `v0.166.0` Lifecycle Knobs Summary

| Configuration Knob | Default (`v0.166.0`) | Recommended Windows Value | Why It Matters for Orphan Prevention |
| :--- | :--- | :--- | :--- |
| `agent.orphan_detection_interval` | `5s` | `2s` | Narrows the race window after an abnormal Supervisor exit (must be positive; `0s` fails validation) |
| `agent.stop_grace_period` | `10s` | `10s` (max `20s`) | Caps `Commander.Stop` before `TerminateProcess`; exceeding SCM's ~30s stop window risks SCM killing Supervisor mid-stop |
| `agent.description.include_supervisor_instance_id` | `false` | `true` | Adds ephemeral `supervisor.service.instance.id` so OneUptime can spot two active Collector generations on one host |
| `agent.collector_crash_log_snippet_kib` | `0` (disabled) | `4` | Includes bounded tail of `agent.log` (showing `WSAEADDRINUSE` bind errors) in OpAMP health/failure reports |
| `healthcheck.endpoint` | Disabled | `127.0.0.1:13133` | Avoid colliding with the Collector's `health_check` extension (move Collector to `13134`) |
| Windows SCM `sc.exe failure` delay | None | `restart/15000` | Gives `monitorPPID` time to trigger and drain before a new Supervisor binds OTLP ports |

### What Upstream Issue `#51076` Will Enforce at the Kernel Level

For context on why `opamp-orphan-audit.exe` also records `in_job` (note that `IsProcessInJob(h, 0, ...)` checks membership in *any* Job Object, so `in_job: false` proves no job is attached while `in_job: true` alone does not guarantee kill-on-close semantics), issue [#51076](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/51076) proposes adding a [Windows Job Object](https://learn.microsoft.com/en-us/windows/win32/api/jobapi2/nf-jobapi2-setinformationjobobject) directly inside `commander_windows.go` with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`. In Win32 Go (`golang.org/x/sys/windows`), the kernel guarantee requires two exact invariants - a **non-inheritable** job handle (`nil` `SecurityAttributes`, so the child Collector does not inherit a reference that keeps the job open) and assigning the Collector handle right after spawn:

```go
//go:build windows

package jobobj

import (
	"fmt"
	"unsafe"

	"golang.org/x/sys/windows"
)

func CreateKillOnCloseJob() (windows.Handle, error) {
	// nil SecurityAttributes keeps bInheritHandle = FALSE so the child Collector
	// cannot keep the job handle open after the Supervisor exits.
	job, err := windows.CreateJobObject(nil, nil)
	if err != nil {
		return 0, fmt.Errorf("CreateJobObject: %w", err)
	}

	var info windows.JOBOBJECT_EXTENDED_LIMIT_INFORMATION
	info.BasicLimitInformation.LimitFlags = windows.JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE

	if _, err := windows.SetInformationJobObject(
		job,
		windows.JobObjectExtendedLimitInformation,
		uintptr(unsafe.Pointer(&info)),
		uint32(unsafe.Sizeof(info)),
	); err != nil {
		_ = windows.CloseHandle(job)
		return 0, fmt.Errorf("SetInformationJobObject: %w", err)
	}
	return job, nil
}

func AssignProcessToJob(job, procHandle windows.Handle) error {
	if err := windows.AssignProcessToJobObject(job, procHandle); err != nil {
		return fmt.Errorf("AssignProcessToJobObject: %w", err)
	}
	return nil
}
```

Until that lands in a released `opampsupervisor` binary, host-level detection (`Find-OpAMPOrphanCollectors.ps1` or `opamp-orphan-audit.exe`) plus backend telemetry checks provide your production safety net.

---

## Fleet-Wide Orphan Detection and Alerting in OneUptime

Host scripts catch orphans on individual servers, while [OneUptime's native OpenTelemetry ingestion](https://oneuptime.com/docs/telemetry/open-telemetry) lets you detect and page on Windows orphan incidents across your entire fleet from one place.

```mermaid
flowchart LR
    Host["Windows Server (opampsupervisor + otelcol-contrib)"] --> Audit["opamp-orphan-audit.exe or PowerShell Task (60s)"]
    Host --> ColOTLP["Collector Self-Telemetry (OTLP HTTP)"]
    Audit -->|"POST /otlp/v1/logs (x-oneuptime-token)"| OU["OneUptime OTLP Endpoint (https://oneuptime.com/otlp)"]
    ColOTLP -->|"POST /otlp/v1/metrics and /v1/logs"| OU
    OU --> LM["OneUptime Logs Monitor (opamp.orphan_count above 0 or orphaned error logs)"]
    OU --> MM["OneUptime Metrics Monitor (2+ supervisor.service.instance.id per host)"]
    LM --> Inc["Incident + On-Call Escalation + Runbook Link"]
    MM --> Inc
```

### 1. Alert Immediately on Host Audit Logs ([OneUptime Logs Monitor](https://oneuptime.com/docs/monitor/logs-monitor))

Both `Find-OpAMPOrphanCollectors.ps1` and `opamp-orphan-audit.exe` post standard OTLP/HTTP JSON directly to `https://oneuptime.com/otlp/v1/logs` with the `x-oneuptime-token` header. Create a **Logs Monitor** in OneUptime filtering on:

- `resource.service.name = "opamp-orphan-audit"`
- `severityText = "ERROR"` (emitted only when `opamp.orphan_count > 0`)

Each alert carries `host.name`, `opamp.orphan_pids`, `opamp.orphan_classifications` (`parent_missing`, `parent_pid_reused`, `dual_collector_orphan`), and `opamp.orphan_listening_ports` so the on-call engineer immediately sees whether OTLP port `4317`/`4318` is blocked before remoting into the Windows host.

### 2. Catch Silent Dual-Collector Orphans via `supervisor.service.instance.id`

In `v0.166.0`, the Supervisor persists the Collector's `service.instance.id` (UUIDv7) in `persistent_state.yaml`, **but generates a brand-new random UUIDv4 for its own `service.instance.id` on every process start** (`cmd/opampsupervisor/supervisor/resource_config.go`). When you enable `agent.description.include_supervisor_instance_id: true`, we verified directly against `opampsupervisor v0.166.0` across two consecutive starts on the same storage directory that the Collector's `target_info` and self-telemetry emit:

```text
# Supervisor Run 1:
service_instance_id="01a25034-8db3-7868-b4e4-2070bd3e7952"  supervisor_service_instance_id="cf250bc0-4e1e-4165-9f38-d0beace77fab"

# Supervisor Run 2 (same storage directory after restart):
service_instance_id="01a25034-8db3-7868-b4e4-2070bd3e7952"  supervisor_service_instance_id="a11c1aa3-4f53-40ee-ab7b-8e7fef279628"
```

That creates a clean fleet-wide orphan fingerprint in [OneUptime Metrics Monitors](https://oneuptime.com/docs/monitor/metrics-monitor):

- On a healthy Windows host, a single `service.instance.id` reports `otelcol_process_uptime` under **one** active `supervisor.service.instance.id` at a time.
- If an orphaned Collector from Run 1 keeps exporting alongside Run 2's Collector (for example after Windows PID reuse or a wedged shutdown on a pull-only `hostmetrics` host), OneUptime receives **two concurrent active `supervisor.service.instance.id` values for the exact same `service.instance.id` and `host.name`** over a rolling 5-minute window.

### 3. Watch Collector Self-Telemetry Logs for Hidden Supervisor Crashes

Even when `monitorPPID` eventually cleans up an orphan after 5 seconds, seeing `collector was orphaned, process with pid` in Collector logs forwarded to OneUptime means `opampsupervisor.exe` died abnormally without running `Commander.Stop`. Pair that log filter with `Only one usage of each socket address` in a OneUptime Logs Monitor to catch unstable Windows Supervisors before a PID-reuse collision leaves a permanent zombie behind.

---

## Related Reading

- [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view)
- [How to Investigate OpAMP Configs Stuck in APPLYING After a Supervisor Restart](https://oneuptime.com/blog/post/2026-12-03-opamp-config-stuck-applying-supervisor-restart/view)
- [How to Capture Bounded Collector Crash Logs in OpAMP Failure Reports](https://oneuptime.com/blog/post/2026-12-07-capture-bounded-collector-crash-logs-opamp-failure-reports/view)
- [How to Check OpAMP Supervisor and Collector Compatibility Before a Fleet Upgrade](https://oneuptime.com/blog/post/2026-12-07-check-opamp-supervisor-collector-compatibility-fleet-upgrade/view)
- [How to Verify TLS Settings for Collector Self-Telemetry Offered Through OpAMP](https://oneuptime.com/blog/post/2026-12-07-verify-tls-settings-collector-self-telemetry-offered-opamp/view)

## Summary

Until Windows Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, tracked in `opentelemetry-collector-contrib#51076`) ship in `cmd/opampsupervisor`, any abnormal Supervisor stop on Windows relies on `opampextension`'s polling-based `monitorPPID` check - which leaves a multi-second port-collision window, cannot stop wedged Collectors, and can be permanently blinded by Windows PID reuse. Protect your Windows Server fleet today by:

1. **Correlating `Win32_Process` parent PIDs with `CreationDate`, `--config` paths, `effective.yaml` `ppid`, and `Get-NetTCPConnection` listeners** using either `Find-OpAMPOrphanCollectors.ps1` or the zero-CGO `opamp-orphan-audit.exe` Go binary.
2. **Re-verifying `CreationDate` before killing** (`Stop-OpAMPOrphanCollectors.ps1`) so TOCTOU PID reuse never terminates an unrelated process.
3. **Tuning `agent.orphan_detection_interval: 2s`, `agent.stop_grace_period: 10s`, and Windows SCM recovery (`restart/15000`)** so a restarting Supervisor does not race a draining Collector for ports `4317`/`4318`.
4. **Enabling `agent.description.include_supervisor_instance_id: true` and forwarding audit logs to OneUptime (`https://oneuptime.com/otlp/v1/logs`)** so both port-blocking orphans and silent dual-Collector duplicates trigger immediate alerts across every Windows host.
