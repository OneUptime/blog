# How to Apply Custom Configuration Paths and Arguments to the Grafana Alloy Windows Service

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, PowerShell, Configuration

Description: Set Alloy Windows service arguments as registry multi-string values, validate a custom configuration path, preserve storage settings, and verify service-account access.

A configuration that works in an interactive PowerShell window may not be the configuration the Windows service uses. The official Alloy installer creates a service wrapper that reads its runtime arguments from the registry.

For the Default Engine, change `Arguments` under `HKEY_LOCAL_MACHINE\SOFTWARE\GrafanaLabs\Alloy`. It is a `REG_MULTI_SZ` value: every element is one argument. Do not put an entire command line into a single element or include the executable name in that list.

## Inspect the installed service and keep its current arguments

Open a 64-bit PowerShell session as Administrator. These examples apply to an installation made with Grafana's official Windows installer, not a separately configured third-party service wrapper.

```powershell
$ErrorActionPreference = 'Stop'
$key = 'HKLM:\SOFTWARE\GrafanaLabs\Alloy'
$registry = Get-Item -LiteralPath $key
$binary = $registry.GetValue('')
$oldArgs = [string[]]$registry.GetValue('Arguments')

Get-CimInstance Win32_Service -Filter "Name='Alloy'" |
    Select-Object Name, State, StartName, PathName

$backup = Join-Path $env:TEMP (
    'alloy-arguments-{0}.xml' -f (Get-Date -Format 'yyyyMMdd-HHmmss')
)
[pscustomobject]@{ Arguments = $oldArgs } | Export-Clixml -LiteralPath $backup
$oldArgs
```

The registry's default value identifies the managed Alloy binary. The service's `PathName` can identify the wrapper instead, so they need not be identical. Review the old arguments for required cluster, stability, storage, and listener settings before replacing them. Keep the backup private if arguments contain sensitive values.

The versioned [service configuration loader](https://github.com/grafana/alloy/blob/v1.22.0/internal/cmd/alloy-service/config_windows.go) reads the binary path and argument array separately. Its working directory is the binary's directory, which is another reason to use absolute configuration and storage paths.

## Validate the new configuration before updating the registry

Create the desired configuration file first. This example uses a path outside the installation directory:

```powershell
$configPath = 'C:\ProgramData\Company\Observability\config.alloy'
$storagePath = 'C:\ProgramData\GrafanaLabs\Alloy\data'

if (-not (Test-Path -LiteralPath $configPath -PathType Leaf)) {
    throw "Configuration file does not exist: $configPath"
}

& $binary validate $configPath
if ($LASTEXITCODE -ne 0) {
    throw 'Alloy configuration validation failed'
}
```

Use the actual existing storage path unless a storage migration is intentional. Changing it can make Alloy start with different WAL and position state. Validation checks configuration syntax and component wiring; it does not prove database credentials, destination connectivity, or the service account's filesystem access.

If the configuration uses features requiring a stability level, pass the matching `--stability.level` value to validation and retain it in runtime arguments. Check the installed binary's `validate --help` and `run --help`. The [run reference](https://grafana.com/docs/alloy/latest/reference/cli/run/) defines the configuration path as a positional argument, not a `--config.file` flag.

## Write one argument per registry element

The following is a minimal replacement array. Add any required options from your existing configuration before applying it:

```powershell
$newArgs = [string[]]@(
    'run'
    $configPath
    "--storage.path=$storagePath"
    '--server.http.listen-addr=127.0.0.1:12345'
)

New-ItemProperty -LiteralPath $key -Name 'Arguments' `
    -PropertyType MultiString -Value $newArgs -Force | Out-Null

(Get-ItemProperty -LiteralPath $key -Name 'Arguments').Arguments
Restart-Service -Name 'Alloy'
Get-Service -Name 'Alloy'
```

`MultiString` is the PowerShell registry-provider type for `REG_MULTI_SZ`; see Microsoft's [New-ItemProperty reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-itemproperty).

PowerShell quotes delimit strings in the script. They are not extra characters to store around each registry element. A path containing spaces is still one array element. Likewise, `--storage.path=C:\ProgramData\Company Name\Alloy\data` should be one complete element without embedding literal quote characters around its value.

Alloy's [service launcher](https://github.com/grafana/alloy/blob/v1.22.0/internal/cmd/alloy-service/service_windows.go) passes that array directly to process creation. It does not need a shell command assembled with spaces. Grafana's [Windows configuration instructions](https://grafana.com/docs/alloy/latest/configure/windows/) show the equivalent Registry Editor workflow, with one argument per line.

## Check the service identity and effective behavior

The account displayed in `StartName` needs read access to the configuration and referenced certificates or secret files, plus write access to the storage directory. Your administrator account successfully validating a file does not establish those permissions. Avoid mapped drive letters that exist only in an interactive login; use paths and credentials appropriate to the service account. Follow Grafana's [Windows access guidance](https://grafana.com/docs/alloy/latest/access_permissions/windows/).

After restarting, inspect service logs in Windows Event Viewer, open the local Alloy UI, and verify that the intended components are loaded. Confirm recent telemetry at the destination as well. A running service is insufficient evidence that it loaded the intended pipeline and can deliver data.

For rollback in the same PowerShell session:

```powershell
$saved = Import-Clixml -LiteralPath $backup
New-ItemProperty -LiteralPath $key -Name 'Arguments' `
    -PropertyType MultiString -Value ([string[]]$saved.Arguments) -Force |
    Out-Null
Restart-Service -Name 'Alloy'
```

Restore the corresponding configuration and storage arrangement if those changed too.

## Check engine selection and upgrade behavior

Current Windows installations can also run the OTel Engine. If `ALLOY_OTEL_MODE` selects that engine, it uses `OTelArguments`; changing Default Engine `Arguments` will not configure it. Confirm the intended engine before diagnosing an apparently ignored edit.

The current installer preserves existing registry values during upgrades by default. Re-running an installer with a different `/CONFIG` option is therefore not a reliable substitute for inspecting the installed service arguments. The [Windows installation reference](https://grafana.com/docs/alloy/latest/set-up/install/windows/) documents the registry types and upgrade options. Keep these settings in deployment management so subsequent maintenance reproduces the same configuration.
