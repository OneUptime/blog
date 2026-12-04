# Restore .NET OTLP HTTP Request Diagnostics After Logging Filters

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, .NET, HttpClient, Logging, Observability

Description: Restore .NET OTLP HTTP request diagnostics after OpenTelemetry 1.20+ adds exporter-specific Warning logging filters, without triggering telemetry loops.

You upgrade `OpenTelemetry.Exporter.OpenTelemetryProtocol` to `1.20.0` or later, deploy a service using `OtlpExportProtocol.HttpProtobuf`, and notice telemetry is not arriving at your OpenTelemetry Collector or observability backend. You open your application logs to look for the familiar `System.Net.Http.HttpClient.OtlpTraceExporter` entries and see nothing.

You lower `"System.Net.Http.HttpClient"` to `"Information"` - or even set `"Default": "Debug"` - in `appsettings.json` and restart. Still nothing. Even hard connection failures throwing `HttpRequestException` never show up in your `HttpClient` logs.

This happens because `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.20.0` (and `1.20.1` for `OpenTelemetryLoggerOptions.AddOtlpExporter`) automatically injects **exporter-specific `LogLevel.Warning` filter rules** for its three named HTTP clients, and `Microsoft.Extensions.Http` logs both routine requests and `HttpRequestException` failures at `LogLevel.Information`. Broad `appsettings.json` prefixes lose to the exporter's longer category names, leaving you blind unless you override the exact categories or switch to out-of-band SDK diagnostics.

## Why OpenTelemetry .NET Added Exporter-Specific Logging Filters

Before `1.20.0`, whenever an application registered `IHttpClientFactory` and exported OTLP over `HttpProtobuf`, every single export batch emitted four `Information` log entries (eight console lines) through `Microsoft.Extensions.Http`:

```text
info: System.Net.Http.HttpClient.OtlpMetricExporter.LogicalHandler[100]
      Start processing HTTP request POST https://localhost:4318/v1/metrics
info: System.Net.Http.HttpClient.OtlpMetricExporter.ClientHandler[100]
      Sending HTTP request POST https://localhost:4318/v1/metrics
info: System.Net.Http.HttpClient.OtlpMetricExporter.ClientHandler[101]
      Received HTTP response headers after 3.5605ms - 200
info: System.Net.Http.HttpClient.OtlpMetricExporter.LogicalHandler[101]
      End processing HTTP request after 8.6638ms - 200
```

In development environments with aggressive export intervals - such as `.NET Aspire` exporting metrics every second, as documented in [opentelemetry-dotnet#5717](https://github.com/open-telemetry/opentelemetry-dotnet/issues/5717) - those framework logs drowned out application output even when the service was idle.

At the same time, OpenTelemetry .NET deliberately keeps its own exporter failures out of `Microsoft.Extensions.Logging.ILogger`. As maintainers explained on [opentelemetry-dotnet#7299](https://github.com/open-telemetry/opentelemetry-dotnet/issues/7299), logging exporter errors back into `ILogger` risks feeding errors straight into a failing OTLP log pipeline and causing a failure spiral. Instead, internal exporter diagnostics go exclusively to the `OpenTelemetry-Exporter-OpenTelemetryProtocol` `EventSource`.

### What Changed Across 1.20.0, 1.20.1, and 1.21.0

To silence routine `HttpClient` chatter without breaking explicit application logging configuration, upstream added per-signal `LoggerFilterRule` entries during exporter registration:

| Package Version | Change | Registration APIs Covered | Upstream PR / Source |
| --- | --- | --- | --- |
| `< 1.20.0` | No exporter-specific `LoggerFilterRule` added | None (all `System.Net.Http.HttpClient.Otlp*` logs follow app defaults) | Baseline behavior |
| `1.20.0` | Adds `Warning` filters for `OtlpTraceExporter`, `OtlpMetricExporter`, and `OtlpLogExporter` during DI service registration; documents overrides in README | `UseOtlpExporter()`, `WithTracing().AddOtlpExporter()`, `WithMetrics().AddOtlpExporter()`, `WithLogging().AddOtlpExporter()` | PR [#7743](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7743), Docs PR [#7854](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7854) |
| `1.20.1` | Extends default `Warning` filter to legacy `OpenTelemetryLoggerOptions.AddOtlpExporter()` registrations and preserves it across `IConfiguration.Reload()` | Adds `logging.AddOpenTelemetry(o => o.AddOtlpExporter())` (named and unnamed, `PostConfigure` included) | PR [#7959](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7959) |
| `1.21.0` / `1.22.0-rc.1` | Same filter rules; adds auto-bound `OpenTelemetry:SelfDiagnostics` section (`1.21.0`) and disk-retry instrumentation suppression fix (`1.22.0-rc.1`, PR [#8164](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8164)) | All OTLP exporter registration paths | [RELEASENOTES.md](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/RELEASENOTES.md) |

In [`OtlpServiceCollectionExtensions.cs` (`core-1.21.0`)](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Implementation/OtlpServiceCollectionExtensions.cs#L74-L105), each signal registers a `Configure<LoggerFilterOptions>` callback for its own named client category:

```csharp
private static void AddOtlpExporterSharedServices(
    IServiceCollection services,
    bool registerSdkLimitOptions,
    string httpClientCategoryName)
{
    services.Configure<LoggerFilterOptions>(loggerFilterOptions =>
    {
        AddOtlpHttpClientLoggerFilter(loggerFilterOptions, httpClientCategoryName);
    });

    services.RegisterOptionsFactory(OtlpExporterOptions.CreateOtlpExporterOptions);
    services.RegisterOptionsFactory(configuration => new ExperimentalOptions(configuration));

    if (registerSdkLimitOptions)
    {
        services.RegisterOptionsFactory(configuration => new SdkLimitOptions(configuration));
    }
}

private static void AddOtlpHttpClientLoggerFilter(LoggerFilterOptions loggerFilterOptions, string categoryName)
{
    if (!loggerFilterOptions.Rules.Any(rule =>
        rule.ProviderName == null
        && string.Equals(rule.CategoryName, categoryName, StringComparison.OrdinalIgnoreCase)))
    {
        loggerFilterOptions.Rules.Add(new LoggerFilterRule(
            providerName: null,
            categoryName,
            LogLevel.Warning,
            filter: null));
    }
}
```

The three category prefixes come from [`OtlpExporterHttpClientNames.cs` (`core-1.21.0`)](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Implementation/OtlpExporterHttpClientNames.cs#L6-L11):

- `System.Net.Http.HttpClient.OtlpTraceExporter`
- `System.Net.Http.HttpClient.OtlpMetricExporter`
- `System.Net.Http.HttpClient.OtlpLogExporter`

When `OpenTelemetryLoggerOptions.AddOtlpExporter()` is used instead of `WithLogging().AddOtlpExporter()`, [`OtlpLogExporterHelperExtensions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpLogExporterHelperExtensions.cs#L60) records `AddOtlpLogExporterHttpClientLoggerFilter` in `OpenTelemetryLoggerOptions.LoggerFilterConfigurations`, and [`OpenTelemetryLoggerFilterOptions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Logs/ILogger/OpenTelemetryLoggerFilterOptions.cs#L28-L47) publishes it and invalidates any cached `IOptionsMonitor<LoggerFilterOptions>` entry once logger options finish configuring. That avoids circular DI dependencies and keeps the rule intact after `IConfiguration.Reload()`.

### The Hidden Catch: Microsoft.Extensions.Http Logs Failures at Information

You might expect a `LogLevel.Warning` filter to silence `200 OK` chatter while still surfacing connection errors. That is **not** what `Microsoft.Extensions.Http` does.

Checking [`LogHelper.cs` in `dotnet/runtime`](https://github.com/dotnet/runtime/blob/main/src/libraries/Microsoft.Extensions.Http/src/Logging/LogHelper.cs#L14-L66) shows that **every** request lifecycle message emitted by `LoggingScopeHttpMessageHandler` (`.LogicalHandler`) and `LoggingHttpMessageHandler` (`.ClientHandler`) - including `HttpRequestException` failures - is logged at `LogLevel.Information` or `LogLevel.Trace`, never `Warning` or `Error`:

| Handler Suffix | EventId | Event Name | LogLevel | Message Template | Hidden by OTLP `Warning` Filter? |
| --- | --- | --- | --- | --- | --- |
| `.LogicalHandler` | `100` | `RequestPipelineStart` | `Information` | `Start processing HTTP request {HttpMethod} {Uri}` | Yes |
| `.LogicalHandler` | `101` | `RequestPipelineEnd` | `Information` | `End processing HTTP request after {ElapsedMilliseconds}ms - {StatusCode}` | Yes |
| `.LogicalHandler` | `102` / `103` | `RequestPipelineRequestHeader` / `RequestPipelineResponseHeader` | `Trace` | Redacted request / response headers | Yes |
| `.LogicalHandler` | `104` | `RequestPipelineFailed` | `Information` | `HTTP request failed after {ElapsedMilliseconds}ms` (with `HttpRequestException`) | **Yes** |
| `.ClientHandler` | `100` | `RequestStart` | `Information` | `Sending HTTP request {HttpMethod} {Uri}` | Yes |
| `.ClientHandler` | `101` | `RequestEnd` | `Information` | `Received HTTP response headers after {ElapsedMilliseconds}ms - {StatusCode}` | Yes |
| `.ClientHandler` | `102` / `103` | `RequestHeader` / `ResponseHeader` | `Trace` | Redacted request / response headers | Yes |
| `.ClientHandler` | `104` | `RequestFailed` | `Information` | `HTTP request failed after {ElapsedMilliseconds}ms` (with `HttpRequestException`) | **Yes** |

Because `RequestFailed` and `RequestPipelineFailed` are `Information`-level events, the exporter's `Warning` filter hides DNS failures, TLS handshake errors, refused connections, and non-2xx status codes from `ILogger` equally.

## How .NET LoggerFilterOptions Precedence Hides Broad Overrides

To restore those logs reliably, it helps to trace the exact rule-selection algorithm in [`Microsoft.Extensions.Logging.LoggerRuleSelector.IsBetter`](https://github.com/dotnet/runtime/blob/main/src/libraries/Microsoft.Extensions.Logging/src/LoggerRuleSelector.cs#L41-L110) alongside OTLP's de-duplication guard.

For each `ILoggerProvider` and logger category (for example, `System.Net.Http.HttpClient.OtlpTraceExporter.ClientHandler`), `LoggerRuleSelector.Select` walks `LoggerFilterOptions.Rules` in order and picks the single winning rule using three strict tie-breakers:

1. **Provider match beats provider-agnostic (`ProviderName == null`):** A rule scoped to a specific provider (such as `"Console"` or `ConsoleLoggerProvider`) ALWAYS beats a provider-agnostic rule, **even if the provider-agnostic rule has a longer category name**.
2. **Longest matching `CategoryName` wins within the same provider tier:** Prefix and single-wildcard rules are ranked purely by `CategoryName.Length` (longer string wins).
3. **Last matching rule wins on a tie:** If two rules share the same provider tier and the same `CategoryName.Length`, the later rule in `Rules` wins.

Meanwhile, `AddOtlpHttpClientLoggerFilter` checks whether `Rules` already contains a rule with `ProviderName == null` and the exact same `CategoryName` (case-insensitive). If one is already present, OTLP does not add its `Warning` rule at all.

```mermaid
flowchart TD
    A["Logger requested: System.Net.Http.HttpClient.OtlpTraceExporter.ClientHandler"] --> B["Collect all rules in LoggerFilterOptions.Rules"]
    B --> C{"Any matching rule targets this specific provider (e.g. Console)?"}
    C -->|Yes| D["Discard all ProviderName == null rules (including OTLP Warning rule)"]
    C -->|No| E["Evaluate ProviderName == null rules"]
    D --> F["Pick matching rule with longest CategoryName"]
    E --> G{"Did app add exact OtlpTraceExporter or .ClientHandler rule?"}
    G -->|No| H["OTLP rule (44 chars) beats Default (0) and System.Net.Http.HttpClient (26) -> Warning"]
    G -->|"Yes (before OTLP)"| I["Exact rule: OTLP skips Warning; longer rule: wins on length -> App level wins"]
    G -->|"Yes (after OTLP)"| J["Equal or longer CategoryName later in list -> App level wins"]
    F --> K["Apply winning rule LogLevel to this provider"]
    H --> K
    I --> K
    J --> K
```

### Verified Rule Precedence Matrix

Tracing `LoggerRuleSelector.IsBetter` directly against `ConsoleLoggerProvider` (alias `"Console"`) and `OpenTelemetryLoggerProvider` (alias `"OpenTelemetry"`) yields the exact effective minimum levels below for `OtlpTraceExporter` (`44` chars):

| Application Configuration Rule | `CategoryName` Length | `Console` (`ClientHandler`) | `Console` (`LogicalHandler`) | `OpenTelemetry` (`ClientHandler`) | Why |
| --- | --- | --- | --- | --- | --- |
| `"Logging:LogLevel:Default": "Information"` | `0` (`null`) | `Warning` | `Warning` | `Warning` | OTLP `44`-char rule beats `Default` |
| `"Logging:LogLevel:System.Net.Http.HttpClient": "Information"` | `26` | `Warning` | `Warning` | `Warning` | OTLP `44`-char rule beats `26`-char prefix |
| `"Logging:LogLevel:System.Net.Http.HttpClient.Otlp*": "Information"` | `32` | `Warning` | `Warning` | `Warning` | Matches (empty suffix), but `32` chars loses to `44` chars (`OtlpLogExporter` is `42`, `OtlpMetricExporter` is `45`) |
| `"Logging:LogLevel:System.Net.Http.HttpClient.Otlp*Exporter": "Information"` | `40` | `Warning` | `Warning` | `Warning` | Does not match `.ClientHandler` or `.LogicalHandler` at all (`LoggerRuleSelector` enforces `EndsWith("Exporter")` when text follows `*`) |
| `"Logging:LogLevel:System.Net.Http.HttpClient.Otlp*.ClientHandler": "Information"` | `46` | `Information` | `Warning` | `Information` | Matches all three `.ClientHandler` loggers (`StartsWith("...Otlp")` and `EndsWith(".ClientHandler")`) and beats all three OTLP rules (`42`/`44`/`45`) on length |
| `"Logging:LogLevel:System.Net.Http.HttpClient.OtlpTraceExporter": "Information"` (before or after OTLP) | `44` | `Information` | `Information` | `Information` | Before: OTLP skips adding rule; after: equal length, later rule wins |
| `"Logging:LogLevel:System.Net.Http.HttpClient.OtlpTraceExporter.ClientHandler": "Information"` | `58` | `Information` | `Warning` | `Information` | `58` chars beats `44` chars for `ClientHandler` only; cuts log lines in half |
| `"Logging:Console:LogLevel:System.Net.Http.HttpClient.OtlpTraceExporter": "Information"` | `44` (provider-scoped) | `Information` | `Information` | `Warning` | Provider-scoped rule isolates logs to `Console` only |
| `"Logging:Console:LogLevel:Default": "Information"` | `0` (provider-scoped) | `Information` | `Information` | `Warning` | Provider-scoped rule overrides provider-agnostic OTLP rule even at `Default` |

That last row explains a common head-scratcher: if your `appsettings.Development.json` defines `"Logging": { "Console": { "LogLevel": { "Default": "Information" } } }`, you still see OTLP HTTP logs locally in Development even on `1.20.0+` because the provider-scoped `Console` rule overrides OTLP's provider-agnostic `Warning` rule - while staging and production (which only set `Logging:LogLevel`) stay completely silent.

## Prerequisite Check: When IHttpClientFactory Logging Does Not Run at All

Before spending time on `LoggerFilterOptions`, verify that your OTLP exporter is actually sending through `IHttpClientFactory`. In [`OtlpExporterOptionsExtensions.TryEnableIHttpClientFactoryIntegration` (`core-1.21.0`)](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptionsExtensions.cs#L167-L241), `IHttpClientFactory` named clients are **only** wired up when all five prerequisites hold, and default logging handlers are only present if nothing removed them:

| Condition | Uses `System.Net.Http.HttpClient.Otlp*`? | What to Do Instead |
| --- | --- | --- |
| `Protocol == OtlpExportProtocol.Grpc` (the default on `.NET` if unset) | No - creates a raw `HttpClient` directly | Use Method 3 (Self-Diagnostics) or Method 4 (`dotnet-trace`) |
| `OtlpExporterOptions.HttpClientFactory` set to a custom delegate | No - skips `IHttpClientFactory` completely | Attach a diagnostic `DelegatingHandler` inside your factory, or use Method 3 / Method 4 |
| Custom TLS/mTLS (`OTEL_EXPORTER_OTLP_CERTIFICATE`, `OTEL_EXPORTER_OTLP_CLIENT_CERTIFICATE`, etc. - tracked internally as `MtlsOptions`) enabled on `.NET` | No - bypasses `IHttpClientFactory` | Use Method 3 (Self-Diagnostics) or Method 4 (`dotnet-trace`) |
| `Microsoft.Extensions.Http` (`services.AddHttpClient()`) not registered in DI (common in bare console apps) | No - falls back to `DefaultHttpClientFactory` | Register `services.AddHttpClient()`, or use Method 3 / Method 4 |
| Running in browser WebAssembly (`OperatingSystem.IsBrowser()`) | No - bypasses `IHttpClientFactory` to avoid sync-over-async deadlock | Inspect browser DevTools Network tab |
| App called `.RemoveAllLoggers()` on the OTLP named clients (for example, to work around `AddExtendedHttpClientLogging()`) | No - `HttpClientFactoryOptions.SuppressDefaultLogging` disables both `LogicalHandler` and `ClientHandler` | Call `.AddDefaultLogger()` after `.RemoveAllLoggers()`, or use Method 3 / Method 5 |

If your service uses `AddExtendedHttpClientLogging()` or another async-only `DelegatingHandler` that breaks OTLP's synchronous `HttpClient.Send()` calls, see [How to Diagnose .NET OTLP HTTP Export Failures From Async DelegatingHandlers](https://oneuptime.com/blog/post/2026-12-03-diagnose-dotnet-otlp-http-async-delegatinghandler/view) for isolating OTLP named clients safely. Likewise, if your exporter unexpectedly fell back to gRPC because a signal-specific environment variable was ignored, see [How to Fix Ignored Signal-Specific OTLP Environment Variables in .NET](https://oneuptime.com/blog/post/2026-12-03-fix-ignored-otlp-signal-variables-dotnet/view).

## Five Safe Ways to Restore OTLP HTTP Request Diagnostics

Pick the lightest mechanism that matches your transport and environment:

```mermaid
flowchart LR
    A["Need OTLP HTTP request diagnostics"] --> B{"Using HttpProtobuf + IHttpClientFactory (without RemoveAllLoggers)?"}
    B -->|No| C{"Can restart or edit config?"}
    B -->|Yes| D{"Live prod incident (no restart)?"}
    D -->|Yes| E["Method 4: dotnet-trace (EventSource)"]
    D -->|No| F{"Want every request or failures only?"}
    F -->|"Every request (temporary)"| G["Method 1 or 2: Provider-scoped Console filter on .ClientHandler"]
    F -->|"Failures only (always-on safe)"| H["Method 5: Sync+Async failure-only DelegatingHandler"]
    C -->|Yes| I["Method 3: OpenTelemetry Self-Diagnostics (OTEL_LOG_LEVEL=info)"]
    C -->|No| E
```

### Method 1: Restore Exact Categories in appsettings.json or Environment Variables

This is the official mechanism documented in the [OpenTelemetry .NET OTLP Exporter README](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#httpclient-logging). Specify the exact exporter categories rather than `System.Net.Http.HttpClient`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "System.Net.Http.HttpClient.OtlpTraceExporter": "Information",
      "System.Net.Http.HttpClient.OtlpMetricExporter": "Information",
      "System.Net.Http.HttpClient.OtlpLogExporter": "Information"
    }
  }
}
```

In production or staging, two refinements make this dramatically safer and less noisy:

1. **Scope to `Console` only** so diagnostic logs do not get forwarded by third-party HTTP/OTLP `ILoggerProvider` sinks (such as a Serilog or NLog HTTP sink).
2. **Target `.ClientHandler` only** (`56`-to-`59` chars, vs. `42`-to-`45` for OTLP's default rules) to cut log volume in half (two lines per request instead of four) while still capturing method, URL, status code, duration, and `HttpRequestException` failures:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    },
    "Console": {
      "LogLevel": {
        "System.Net.Http.HttpClient.OtlpTraceExporter.ClientHandler": "Information",
        "System.Net.Http.HttpClient.OtlpMetricExporter.ClientHandler": "Information",
        "System.Net.Http.HttpClient.OtlpLogExporter.ClientHandler": "Information"
      }
    }
  }
}
```

If you need to inspect HTTP headers on the wire, lower a single signal's `.ClientHandler` temporarily to `"Trace"`. By default, `HttpClientFactoryOptions.ShouldRedactHeaderValue` returns `true` for every header, so sensitive headers like `x-oneuptime-token` and `Authorization` appear as `*` instead of leaking secrets. Never override `ShouldRedactHeaderValue` to return `false` globally on OTLP clients.

To toggle diagnostics in Kubernetes or Docker without editing `appsettings.json`, pass the equivalent double-underscore keys directly in your container `env` spec (Kubernetes Pod `env` and `docker run -e` accept `.` in variable names):

```yaml
# Kubernetes container env (direct env entries allow dots in names)
env:
  - name: Logging__Console__LogLevel__System.Net.Http.HttpClient.OtlpTraceExporter.ClientHandler
    value: "Information"
  - name: Logging__Console__LogLevel__System.Net.Http.HttpClient.OtlpMetricExporter.ClientHandler
    value: "Information"
  - name: Logging__Console__LogLevel__System.Net.Http.HttpClient.OtlpLogExporter.ClientHandler
    value: "Information"
```

Note that POSIX shells (`bash`, `sh`, `zsh`) reject `.` in `export` identifiers (`not a valid identifier`). For local shell testing on Linux or macOS, pass dotted names through `env` (or as `--Logging:...` CLI arguments) instead of `export`:

```bash
env \
  "Logging__Console__LogLevel__System.Net.Http.HttpClient.OtlpTraceExporter.ClientHandler=Information" \
  "Logging__Console__LogLevel__System.Net.Http.HttpClient.OtlpMetricExporter.ClientHandler=Information" \
  "Logging__Console__LogLevel__System.Net.Http.HttpClient.OtlpLogExporter.ClientHandler=Information" \
  dotnet MyApp.dll
```

In ASP.NET Core and Generic Host apps with reloadable JSON configuration (`reloadOnChange: true`), editing `appsettings.json` takes effect live without restarting - and `1.20.1+` ensures OTLP's default filter never clobbers your explicit override across configuration reloads (verified in [`OtlpHttpClientLoggingTests.OpenTelemetryLoggerOptionsPreservesApplicationFilterAfterReload`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/test/OpenTelemetry.Exporter.OpenTelemetryProtocol.Tests/OtlpHttpClientLoggingTests.cs#L162-L189)).

### Method 2: Override Filters Programmatically With ILoggingBuilder.AddFilter

When your service builds logging in code (or only wants OTLP HTTP logs in non-production environments), register explicit rules with `ILoggingBuilder.AddFilter`:

```csharp
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Console;
using OpenTelemetry;
using OpenTelemetry.Exporter;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHttpClient();

// Works whether registered before or after UseOtlpExporter() / AddOtlpExporter()
if (builder.Environment.IsDevelopment() || builder.Configuration.GetValue<bool>("Diagnostics:LogOtlpHttp"))
{
    builder.Logging.AddFilter<ConsoleLoggerProvider>(
        "System.Net.Http.HttpClient.OtlpTraceExporter.ClientHandler",
        LogLevel.Information);
    builder.Logging.AddFilter<ConsoleLoggerProvider>(
        "System.Net.Http.HttpClient.OtlpMetricExporter.ClientHandler",
        LogLevel.Information);
    builder.Logging.AddFilter<ConsoleLoggerProvider>(
        "System.Net.Http.HttpClient.OtlpLogExporter.ClientHandler",
        LogLevel.Information);
}

// Use EITHER UseOtlpExporter() OR per-signal AddOtlpExporter(), never both
builder.Services.AddOpenTelemetry()
    .UseOtlpExporter(OtlpExportProtocol.HttpProtobuf, new Uri("https://oneuptime.com/otlp"));
```

Two important notes when registering exporters in code:

- **Order does not matter for exact-category or provider-scoped rules:** If you register a provider-agnostic exact rule before OTLP, `AddOtlpHttpClientLoggerFilter` detects it and skips adding its `Warning` rule; if you register it after OTLP, `LoggerRuleSelector` picks the later rule. A provider-scoped rule like `AddFilter<ConsoleLoggerProvider>(...)` always wins for `ConsoleLoggerProvider` in any order.
- **Avoid mixing `UseOtlpExporter()` with per-signal `AddOtlpExporter()`:** Mixing both on the same `IServiceCollection` throws `NotSupportedException` at runtime (see [Fix NotSupportedException Mixing UseOtlpExporter and AddOtlpExporter in .NET](https://oneuptime.com/blog/post/2026-12-03-fix-dotnet-useotlpexporter-addotlpexporter-notsupportedexception/view)). If you route signals to separate destinations with named options, see [How to Keep .NET OTLP Destinations from Sharing Named Exporter Options](https://oneuptime.com/blog/post/2026-12-03-isolate-dotnet-otlp-named-exporter-options/view) - note that named OTLP options still share the same three `IHttpClientFactory` client names (`OtlpTraceExporter`, `OtlpMetricExporter`, `OtlpLogExporter`).

### Method 3: Enable OpenTelemetry Self-Diagnostics (Works for Every Transport)

If your service uses `Grpc`, custom `OtlpExporterOptions.HttpClientFactory`, mTLS certificates, or `.RemoveAllLoggers()`, `ILogger` HTTP client filters will never show export traffic. OpenTelemetry .NET's built-in self-diagnostics bypasses `ILogger` completely, captures the `OpenTelemetry-Exporter-OpenTelemetryProtocol` `EventSource`, and **can never trigger an `ILogger` feedback loop**.

On `OpenTelemetry 1.20.0+`, turn it on via environment variables with zero code changes:

```bash
# Write internal SDK and OTLP exporter events directly to stderr
export OTEL_DOTNET_SELF_DIAGNOSTICS_SINKS=stderr
# MinimumLevel defaults to Warning in .NET (differs from OTel spec's info);
# set info to also see EventId 21 (ExportSuccess)
export OTEL_LOG_LEVEL=info
```

To write rolling diagnostic files instead (created owner-only `0700`/`0600` on Linux and macOS since `1.20.1` so redacted preambles and headers stay private):

```bash
export OTEL_DOTNET_SELF_DIAGNOSTICS_LOG_DIRECTORY=/var/log/otel
export OTEL_LOG_LEVEL=debug
```

Starting in `OpenTelemetry 1.21.0`, [`SelfDiagnosticsOptions`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Diagnostics/SelfDiagnosticsOptions.cs#L27-L155) also auto-binds from `OpenTelemetry:SelfDiagnostics` in `appsettings.json` and supports live configuration reload:

```json
{
  "OpenTelemetry": {
    "SelfDiagnostics": {
      "MinimumLevel": "Information",
      "LogToStderr": true,
      "LogToStdout": false
    }
  }
}
```

Key `OpenTelemetry-Exporter-OpenTelemetryProtocol` Event IDs to watch for (from [`OpenTelemetryProtocolExporterEventSource.cs` (`core-1.21.0`)](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Implementation/OpenTelemetryProtocolExporterEventSource.cs#L124-L202)):

| Event ID | Event Name | Level | What It Tells You |
| --- | --- | --- | --- |
| `2` | `FailedToReachCollector` | `Error` | `HttpRequestException` or unhandled pipeline exception (including async-only `NotSupportedException` on `1.18.0+`) |
| `12` | `TrySubmitRequestException` | `Error` | Unexpected exception in transmission handler |
| `16` | `TransientHttpError` | `Warning` | Retryable HTTP failure (when experimental retry is enabled) |
| `17` | `HttpRequestFailed` | `Error` | Non-2xx HTTP response (`401`, `403`, `404`, `429`, `500`), including up to the first 4 KiB of the response body (`1.20.1+`) |
| `18` | `OperationUnexpectedlyCanceled` | `Warning` | Export request canceled before caller requested cancellation |
| `19` | `RequestTimedOut` | `Warning` | Export exceeded `TimeoutMilliseconds` or batch/reader export timeout |
| `21` | `ExportSuccess` | `Informational` | Confirms end-to-end HTTP or gRPC export delivery (requires `OTEL_LOG_LEVEL=info` or `debug`) |

Note that `SelfDiagnosticsOptions.MinimumLevel` defaults to `LogLevel.Warning` (unlike the OpenTelemetry spec default of `info`). Leave `OTEL_LOG_LEVEL` unset to see only warnings and errors (`2`, `12`, `16`, `17`, `18`, `19`), or set `OTEL_LOG_LEVEL=info` when you also want positive confirmation via Event ID `21` (`ExportSuccess`). On `1.21.0+`, legacy `OTEL_DIAGNOSTICS.json` still works for backward compatibility but now writes rolling `otel-dotnet-*.log` files instead of `{executable}.{pid}.log`.

### Method 4: Capture Live HTTP and Exporter Events With dotnet-trace

When an export outage happens in production and you cannot restart the pod or edit configuration, attach `dotnet-trace` directly to both the OTLP exporter `EventSource` and the runtime's [`System.Net.Http` `EventSource`](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Net.Http/src/System/Net/Http/HttpTelemetry.cs#L12-L174):

```bash
# Format: ProviderName:KeywordsHex:EventLevel
# EventLevel 4 = Informational (Critical=1, Error=2, Warning=3, Informational=4, Verbose=5)
# System.Net.Http keyword 0x1 = RequestFailedDetailed (full exception stack on failure)
dotnet-trace collect \
  --process-id <PID> \
  --duration 00:01:00 \
  --output otlp-http-diag.nettrace \
  --providers "OpenTelemetry-Exporter-OpenTelemetryProtocol:0:4,System.Net.Http:0x1:4"
```

This single trace captures two complementary layers simultaneously with zero application changes and zero risk of `ILogger` recursion:

- **`OpenTelemetry-Exporter-OpenTelemetryProtocol`** gives you OTLP export outcomes (`ExportSuccess`, `HttpRequestFailed` with status and body excerpt, `FailedToReachCollector`, `RequestTimedOut`).
- **`System.Net.Http`** gives you low-level `SocketsHttpHandler` events (`RequestStart`, `ConnectionEstablished` with HTTP/1.1 vs HTTP/2 and remote IP, `RequestHeadersStart`/`Stop`, `ResponseHeadersStop` with status code, `RequestStop`, and `RequestFailedDetailed` with the full exception). Because it instruments `SocketsHttpHandler` directly, it works for **both** `HttpProtobuf` and `Grpc`, even when `IHttpClientFactory` is bypassed.

### Method 5: Log Failures Only With a Sync-and-Async Diagnostic DelegatingHandler

If you want persistent production visibility into **failed** OTLP HTTP requests (status codes like `401`, `403`, `429`, `502`, latency, and serialized byte sizes) without emitting four `Information` lines on every healthy `200 OK` export, attach a lightweight `DelegatingHandler` to the three OTLP named clients.

Three rules make this handler safe:

1. **Override both `Send()` and `SendAsync()`:** On modern `.NET` server runtimes, `OtlpExportClient` calls synchronous `HttpClient.Send()` for `HttpProtobuf` requests. An async-only handler is silently bypassed.
2. **Write diagnostics out-of-band (never into `ILogger`):** Writing directly to `Console.Error` (or a custom `EventSource`) guarantees zero recursion with `OpenTelemetryLoggerProvider` or third-party `ILoggerProvider` sinks.
3. **Never print sensitive headers or URL credentials** (strip headers such as `x-oneuptime-token` and `Authorization`, plus URI userinfo/query strings), and set `AllowAutoRedirect = false` and `UseCookies = false` on the primary handler (matching the exporter's built-in redirect and cookie hardening in `1.20.1` PR [#7958](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7958) and `1.22.0-rc.1` PR [#8131](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8131)).

```csharp
using System.Diagnostics;
using System.Net.Http;

public sealed class OtlpFailureDiagnosticsHandler : DelegatingHandler
{
    private readonly string _clientName;

    public OtlpFailureDiagnosticsHandler(string clientName)
    {
        _clientName = clientName;
    }

    protected override HttpResponseMessage Send(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        var start = Stopwatch.GetTimestamp();
        try
        {
            var response = base.Send(request, cancellationToken);
            LogIfFailed(request, response, Stopwatch.GetElapsedTime(start));
            return response;
        }
        catch (Exception ex)
        {
            LogException(request, ex, Stopwatch.GetElapsedTime(start));
            throw;
        }
    }

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        var start = Stopwatch.GetTimestamp();
        try
        {
            var response = await base.SendAsync(request, cancellationToken).ConfigureAwait(false);
            LogIfFailed(request, response, Stopwatch.GetElapsedTime(start));
            return response;
        }
        catch (Exception ex)
        {
            LogException(request, ex, Stopwatch.GetElapsedTime(start));
            throw;
        }
    }

    private void LogIfFailed(HttpRequestMessage request, HttpResponseMessage response, TimeSpan elapsed)
    {
        if (response.IsSuccessStatusCode)
        {
            return;
        }

        var contentBytes = request.Content?.Headers.ContentLength;
        Console.Error.WriteLine(
            $"[OTLP-DIAG] {_clientName} {request.Method} {FormatSafeUri(request.RequestUri)} " +
            $"returned {(int)response.StatusCode} ({response.StatusCode}) in {elapsed.TotalMilliseconds:F1}ms " +
            $"(bytes={contentBytes?.ToString() ?? "chunked"})");
    }

    private void LogException(HttpRequestMessage request, Exception ex, TimeSpan elapsed)
    {
        Console.Error.WriteLine(
            $"[OTLP-DIAG] {_clientName} {request.Method} {FormatSafeUri(request.RequestUri)} " +
            $"threw {ex.GetType().Name} after {elapsed.TotalMilliseconds:F1}ms: {ex.Message}");
    }

    // Strips userinfo, query string, and fragment so credentials/tokens in URIs are never logged
    private static string FormatSafeUri(Uri? uri) =>
        uri is null
            ? "<null>"
            : uri.IsAbsoluteUri
                ? uri.GetComponents(UriComponents.SchemeAndServer | UriComponents.Path, UriFormat.UriEscaped)
                : uri.ToString();
}
```

Register it on all three named OTLP clients:

```csharp
string[] otlpClientNames =
[
    "OtlpTraceExporter",
    "OtlpMetricExporter",
    "OtlpLogExporter",
];

foreach (var clientName in otlpClientNames)
{
    builder.Services.AddHttpClient(clientName)
        .AddHttpMessageHandler(() => new OtlpFailureDiagnosticsHandler(clientName))
        .ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler
        {
            AllowAutoRedirect = false,
            UseCookies = false,
        });
}
```

Healthy exports produce zero output; the moment a gateway returns `401 Unauthorized`, `429 Too Many Requests`, or `503 Service Unavailable` - or a TLS handshake throws - you get a single line on stderr with the client name, path, status code, latency, and payload size.

## Avoiding Telemetry Recursion and Log Amplification Loops

Restoring OTLP HTTP logs raises an immediate safety question: if you re-enable `System.Net.Http.HttpClient.OtlpLogExporter` at `Information`, will every log export trigger four more HTTP client logs and spin into an infinite loop?

The answer depends on **which sink** receives those logs. There are three distinct recursion paths to understand:

```mermaid
sequenceDiagram
    participant Exp as OtlpLogExporter.Export()
    participant Http as HttpClient (OtlpLogExporter)
    participant OTelLog as OpenTelemetryLoggerProvider
    participant Con as ConsoleLoggerProvider (stdout)
    participant Ship as K8s Log Shipper / OTel filelog
    participant Back as OTLP Backend

    Note over Exp,Back: Path 1 - In-process OpenTelemetryLoggerProvider (SAFE)
    Exp->>Exp: SuppressInstrumentationScope.Begin()
    Exp->>Http: HttpClient.Send(POST /v1/logs)
    Http->>OTelLog: ILogger Info (RequestStart / RequestEnd)
    OTelLog-->>OTelLog: IsEnabled checks !Sdk.SuppressInstrumentation -> DROPPED

    Note over Exp,Back: Path 2 - Container stdout log shipper (AMPLIFICATION RISK)
    Http->>Con: ILogger Info (4 entries per batch)
    Con->>Ship: Container stdout scraped by DaemonSet
    Ship->>Back: Ships 4 new log records per OTLP batch

    Note over Exp,Back: Path 3 - Self-Diagnostics or dotnet-trace (ALWAYS SAFE)
    Exp->>Back: POST /v1/logs fails (e.g. 401 or timeout)
    Exp-->>Exp: Writes EventId 2 or 17 to EventSource only (bypasses ILogger)
```

1. **In-process `OpenTelemetryLoggerProvider` is protected by `SuppressInstrumentationScope`:** All three exporters (`OtlpTraceExporter`, `OtlpMetricExporter`, and `OtlpLogExporter`) wrap `Export(...)` in `using var scope = SuppressInstrumentationScope.Begin();`. Inside [`OpenTelemetryLogger.IsEnabled`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Logs/ILogger/OpenTelemetryLogger.cs#L116-L117), `OpenTelemetryLogger` returns `logLevel != LogLevel.None && !Sdk.SuppressInstrumentation`, so logs emitted synchronously on the export thread are automatically dropped by `OpenTelemetryLoggerProvider`. One version caveat: if you use the experimental `OTEL_DOTNET_EXPERIMENTAL_OTLP_RETRY=disk` feature, upgrade to `1.22.0-rc.1+` (PR [#8164](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8164)), which fixed disk-retry threads running without `SuppressInstrumentationScope`.
2. **Third-party `ILoggerProvider` sinks and `EventListener` bridges are NOT automatically suppressed:** Providers like Serilog or NLog shipping logs over HTTP/OTLP do not inspect `OpenTelemetry.Sdk.SuppressInstrumentation`. Likewise, writing a custom `EventListener` that forwards `OpenTelemetry-Exporter-OpenTelemetryProtocol` events into an `ILogger` pipeline that exports via OTLP creates an active feedback storm during collector outages - the exact trap maintainers warned against on [issue #7299](https://github.com/open-telemetry/opentelemetry-dotnet/issues/7299).
3. **Container stdout scrapers create out-of-process log amplification:** In Kubernetes clusters running Fluent Bit, Vector, or an OpenTelemetry Collector DaemonSet (`filelog` receiver) tailing container `stdout`, enabling `Console` logging for `System.Net.Http.HttpClient.Otlp*` at `Information` turns every metric, trace, and log export batch into two to four new ingested log lines. Treat `Information` / `Trace` overrides on `Otlp*` clients as temporary diagnostic settings, or use Method 5 (`OtlpFailureDiagnosticsHandler`) so healthy traffic emits nothing.

## Comparison Table: Choosing the Right Diagnostic Method

| Method | Code Change? | Restart Required? | Works for gRPC / Custom `HttpClientFactory` / mTLS? | Captures `HttpRequestException` + Status Code? | Captures Failed Response Body? | Log Amplification Risk |
| --- | --- | --- | --- | --- | --- | --- |
| 1. `appsettings.json` / env var exact override (`.ClientHandler`) | No | No (with reloadable JSON) / Yes (env var) | No (`HttpProtobuf` + `IHttpClientFactory` only) | Yes | No | Moderate if left on in containers scraped from stdout; keep temporary and `Console`-scoped |
| 2. `ILoggingBuilder.AddFilter<ConsoleLoggerProvider>` | Yes | Yes | No (`HttpProtobuf` + `IHttpClientFactory` only) | Yes | No | Low if gated to Development or feature flag |
| 3. OpenTelemetry Self-Diagnostics (`OTEL_DOTNET_SELF_DIAGNOSTICS_*` / `OpenTelemetry:SelfDiagnostics`) | No | No (`1.21.0+` JSON reload) / Yes (env var) | **Yes (all transports)** | Yes (`EventId 2`, `17`, `19`, `21`) | **Yes** (up to 4 KiB in `1.20.1+`) | **None** (bypasses `ILogger`) |
| 4. `dotnet-trace` (`OpenTelemetry-Exporter-OpenTelemetryProtocol` + `System.Net.Http`) | No | **No** | **Yes (all transports)** | Yes (plus TCP/TLS/HTTP version) | **Yes** (via OTLP `EventId 17`) | **None** (external trace file) |
| 5. Sync+Async failure-only `DelegatingHandler` | Yes | Yes | No (`HttpProtobuf` + `IHttpClientFactory` or custom factory) | Yes (failures only) | Optional (if read safely) | **None** on healthy traffic when written to stderr |

## Verifying OTLP Delivery to Your Collector or OneUptime

After enabling your chosen diagnostic path, confirm delivery end-to-end against your local OpenTelemetry Collector or directly against [OneUptime's OTLP endpoint](https://oneuptime.com/docs/en/telemetry/open-telemetry) (`https://oneuptime.com/otlp` with `x-oneuptime-token`):

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="https://oneuptime.com/otlp"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_HEADERS="x-oneuptime-token=YOUR_INGESTION_KEY"
export OTEL_SERVICE_NAME="orders-api"

# Temporarily verify delivery with Self-Diagnostics (OpenTelemetry 1.20.0+)
export OTEL_DOTNET_SELF_DIAGNOSTICS_SINKS=stderr
export OTEL_LOG_LEVEL=info
```

Check three concrete signals before closing out your investigation:

1. **If using Method 1 or 2 (`.ClientHandler` override):** Verify `Sending HTTP request POST https://oneuptime.com/otlp/v1/traces` is followed by `Received HTTP response headers after ...ms - 200` (Event IDs `100` and `101`) with zero `RequestFailed` (Event ID `104`) entries.
2. **If using Method 3 or 4 (`SelfDiagnostics` / `dotnet-trace`):** Confirm Event ID `21` (`ExportSuccess`) appears for each signal and zero `FailedToReachCollector` (`2`), `HttpRequestFailed` (`17`), or `RequestTimedOut` (`19`) events are emitted.
3. **Clean up temporary overrides:** Once traces, metrics, and logs appear in your OneUptime project's Telemetry view, remove temporary `Information` or `Trace` overrides on `System.Net.Http.HttpClient.Otlp*` and set `OTEL_DOTNET_SELF_DIAGNOSTICS_SINKS=none` (or remove the env vars) so production containers do not ship diagnostic noise.

## Summary

- Starting in `OpenTelemetry.Exporter.OpenTelemetryProtocol 1.20.0` (PR `#7743`, extended to `OpenTelemetryLoggerOptions.AddOtlpExporter` in `1.20.1` PR `#7959`), OTLP registration adds default `LogLevel.Warning` rules for `System.Net.Http.HttpClient.OtlpTraceExporter`, `System.Net.Http.HttpClient.OtlpMetricExporter`, and `System.Net.Http.HttpClient.OtlpLogExporter`.
- Because `Microsoft.Extensions.Http` logs both successful requests and `HttpRequestException` failures (`RequestFailed` / `RequestPipelineFailed`, Event ID `104`) at `LogLevel.Information`, the default `Warning` filter hides HTTP client errors as well as routine `200 OK` logs.
- Broad overrides like `"System.Net.Http.HttpClient": "Information"` lose to OTLP's longer `42`-to-`45`-character category rules in `LoggerRuleSelector`. Override the exact exporter category - or `.ClientHandler` alone for half the log volume - and scope the rule under `"Console"` to keep other log providers clean.
- Verify that `HttpProtobuf` and `IHttpClientFactory` are actually active; for gRPC, mTLS, custom `HttpClientFactory`, or `.RemoveAllLoggers()`, `System.Net.Http.HttpClient.Otlp*` loggers never run.
- For zero-loop diagnostics across all transports, prefer OpenTelemetry Self-Diagnostics (`OTEL_DOTNET_SELF_DIAGNOSTICS_SINKS=stderr` with `OTEL_LOG_LEVEL=info`), live `dotnet-trace` capture of `OpenTelemetry-Exporter-OpenTelemetryProtocol` and `System.Net.Http`, or a sync-and-async failure-only `DelegatingHandler`.
