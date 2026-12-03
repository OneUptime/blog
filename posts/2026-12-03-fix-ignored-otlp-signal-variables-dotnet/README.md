# How to Fix Ignored Signal-Specific OTLP Environment Variables in .NET

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, .NET, C#, Troubleshooting

Description: Learn why OpenTelemetry .NET ignores signal-specific OTLP environment variables with AddOtlpExporter and how to fix it with UseOtlpExporter or manual configuration.

You configure `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT`, and `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` in your container environment so each signal routes to its own destination or uses a separate `x-oneuptime-token` header. When the .NET service starts, none of those per-signal endpoints receive a single request.

Instead, you see one of two symptoms:

- If `OTEL_EXPORTER_OTLP_ENDPOINT` is also set, all three signals go to that generic endpoint with the generic headers, silently ignoring every `OTEL_EXPORTER_OTLP_<SIGNAL>_*` variable.
- If `OTEL_EXPORTER_OTLP_ENDPOINT` is unset, the exporter falls back to `http://localhost:4317` over gRPC on modern .NET (or `http://localhost:4318` over `http/protobuf` on .NET Framework / .NET Standard 2.0), even when `OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf` is set, and logs a connection error on the `OpenTelemetry-Exporter-OpenTelemetryProtocol` EventSource:

```text
[Warning] TransientHttpError: http://localhost:4317/opentelemetry.proto.collector.trace.v1.TraceService/Export, System.Net.Http.HttpRequestException: Connection refused (localhost:4317)
```

This is not a parsing bug in your container orchestrator. As of `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.21.0` (the latest stable release), **all `AddOtlpExporter()` overloads intentionally ignore signal-specific OTLP exporter environment variables** ([official OTLP Exporter README](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#exporter-configuration)). That applies both to manual `Sdk.CreateTracerProviderBuilder()` / `Sdk.CreateMeterProviderBuilder()` setups and to dependency-injection setups that call `AddOtlpExporter()` inside `WithTracing`, `WithMetrics`, or `WithLogging`.

## Reproduce the problem locally

Suppose a .NET application creates its providers manually using `OpenTelemetry` `1.21.0` and `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.21.0`:

```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;
using Microsoft.Extensions.Logging;
using OpenTelemetry;
using OpenTelemetry.Exporter;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

const string SourceName = "OneUptime.Repro";

var direct = new OtlpExporterOptions();
Console.WriteLine(
    $"new OtlpExporterOptions() => Endpoint={direct.Endpoint}, Protocol={direct.Protocol}, " +
    $"Headers={direct.Headers ?? "<null>"}, Compression={direct.Compression}");

using var tracerProvider = Sdk.CreateTracerProviderBuilder()
    .AddSource(SourceName)
    .AddOtlpExporter()
    .Build();

using var meterProvider = Sdk.CreateMeterProviderBuilder()
    .AddMeter(SourceName)
    .AddOtlpExporter()
    .Build();

using var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.AddOpenTelemetry(options => options.AddOtlpExporter());
});

using var source = new ActivitySource(SourceName);
using (var activity = source.StartActivity("checkout.process"))
{
    activity?.SetTag("order.id", "ord-1001");
}

using var meter = new Meter(SourceName);
meter.CreateCounter<long>("checkout.orders").Add(1);

loggerFactory.CreateLogger("CheckoutWorker").LogInformation("Processed order {OrderId}", "ord-1001");

tracerProvider.ForceFlush();
meterProvider.ForceFlush();
```

Run this program with both generic fallback variables (pointing at local capture port `19918`) and signal-specific overrides (pointing at distinct local capture ports `19921`, `19922`, and `19923`):

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:19918/otlp"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_HEADERS="x-oneuptime-token=generic-token"

export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="http://127.0.0.1:19921/otlp/v1/traces"
export OTEL_EXPORTER_OTLP_TRACES_HEADERS="x-oneuptime-token=traces-token"
export OTEL_EXPORTER_OTLP_TRACES_COMPRESSION="gzip"

export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT="http://127.0.0.1:19922/otlp/v1/metrics"
export OTEL_EXPORTER_OTLP_METRICS_HEADERS="x-oneuptime-token=metrics-token"

export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT="http://127.0.0.1:19923/otlp/v1/logs"
export OTEL_EXPORTER_OTLP_LOGS_HEADERS="x-oneuptime-token=logs-token"

dotnet run
```

Capturing every incoming POST across all four local ports produces:

```text
new OtlpExporterOptions() => Endpoint=http://127.0.0.1:19918/otlp, Protocol=HttpProtobuf, Headers=x-oneuptime-token=generic-token, Compression=None
--- Captured HTTP requests ---
  [GENERIC_FALLBACK :19918] POST /otlp/v1/traces | content-type=application/x-protobuf | encoding=none | x-oneuptime-token=generic-token | bytes=331
  [GENERIC_FALLBACK :19918] POST /otlp/v1/metrics | content-type=application/x-protobuf | encoding=none | x-oneuptime-token=generic-token | bytes=320
  [GENERIC_FALLBACK :19918] POST /otlp/v1/logs | content-type=application/x-protobuf | encoding=none | x-oneuptime-token=generic-token | bytes=319
```

Every signal hit `:19918` with `generic-token` and `encoding=none`. Ports `19921`, `19922`, and `19923` received zero requests.

If you unset the generic `OTEL_EXPORTER_OTLP_*` variables and leave only `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, `OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf`, and `OTEL_EXPORTER_OTLP_TRACES_HEADERS` set, the result is even starker:

```text
new OtlpExporterOptions() => Endpoint=http://localhost:4317/, Protocol=Grpc, Headers=<null>, Compression=None
--- Captured HTTP requests ---
  (no HTTP requests received on ports 19918, 19921, 19922, 19923)
```

Switching to DI with `services.AddOpenTelemetry().WithTracing(t => t.AddOtlpExporter())` produces the exact same result. The issue is not "manual vs DI" alone; it is `AddOtlpExporter()` vs `UseOtlpExporter()`.

## Why OpenTelemetry .NET ignores per-signal OTLP variables

This behavior traces back to the SDK's options architecture (tracked in [opentelemetry-dotnet#4154](https://github.com/open-telemetry/opentelemetry-dotnet/issues/4154) and discussed in [opentelemetry-dotnet#5236](https://github.com/open-telemetry/opentelemetry-dotnet/discussions/5236)).

In `OpenTelemetry.Exporter.OpenTelemetryProtocol`, traces, metrics, and logs all share one public options class: [`OtlpExporterOptions`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptions.cs). Inside `OtlpExporterOptions.ApplyConfiguration`, the SDK branches on an internal enum called `OtlpExporterOptionsConfigurationType` (`Default`, `Logs`, `Metrics`, or `Traces`):

- Calling `new OtlpExporterOptions()` passes `OtlpExporterOptionsConfigurationType.Default`, which reads only the generic `OTEL_EXPORTER_OTLP_*` variables (`ENDPOINT`, `PROTOCOL`, `HEADERS`, `TIMEOUT`, `COMPRESSION`, plus the generic TLS/mTLS certificate variables on supported .NET targets).
- Calling `AddOtlpExporter()` on a `TracerProviderBuilder`, `MeterProviderBuilder`, `LoggerProviderBuilder`, or `OpenTelemetryLoggerOptions` resolves `OtlpExporterOptions` through `OtlpExporterOptions.CreateOtlpExporterOptions`. Because `OtlpExporterOptions` is shared across all signals, that factory always passes `OtlpExporterOptionsConfigurationType.Default` as well.
- Only [`UseOtlpExporter()`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Builder/OpenTelemetryBuilderOtlpExporterExtensions.cs) (introduced in `1.8.0-beta.1` / `1.8.0`) constructs the internal [`OtlpExporterBuilderOptions`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Builder/OtlpExporterBuilderOptions.cs), which creates four separate `OtlpExporterOptions` instances: `Default`, `Logging`, `Metrics`, and `Tracing`. Each signal instance reads its `OTEL_EXPORTER_OTLP_<SIGNAL>_*` variables and then merges missing properties from `DefaultOptionsInstance` via `ApplyDefaults()`.

```mermaid
flowchart TD
    Env["Environment Variables / IConfiguration"] --> Branch{"Registration API"}

    Branch -->|"AddOtlpExporter() or new OtlpExporterOptions()"| DefaultOnly["OtlpExporterOptions (ConfigurationType.Default)"]
    DefaultOnly --> ReadGeneric["Reads OTEL_EXPORTER_OTLP_* only"]
    ReadGeneric --> Ignored["Ignores OTEL_EXPORTER_OTLP_TRACES_*, METRICS_*, LOGS_*"]

    Branch -->|"UseOtlpExporter()"| BuilderOpts["OtlpExporterBuilderOptions (internal)"]
    BuilderOpts --> DefInst["DefaultOptionsInstance (Default)"]
    BuilderOpts --> TraceInst["TracingOptionsInstance (Traces)"]
    BuilderOpts --> MetricInst["MetricsOptionsInstance (Metrics)"]
    BuilderOpts --> LogInst["LoggingOptionsInstance (Logs)"]

    DefInst -->|"ApplyDefaults() fallback"| TraceInst
    DefInst -->|"ApplyDefaults() fallback"| MetricInst
    DefInst -->|"ApplyDefaults() fallback"| LogInst
```

One nuance often trips developers up during debugging: some signal-specific environment variables **do** work with `AddOtlpExporter()`, because they bind to processor or reader options rather than `OtlpExporterOptions`.

| Environment variable group | Bound options type | `AddOtlpExporter()` | `UseOtlpExporter()` |
| --- | --- | --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT`, `PROTOCOL`, `HEADERS`, `TIMEOUT`, `COMPRESSION` | `OtlpExporterOptions` (`Default`) | Supported | Supported (fallback) |
| `OTEL_EXPORTER_OTLP_CERTIFICATE`, `CLIENT_CERTIFICATE`, `CLIENT_KEY` (.NET 10+ in `1.21.0`; .NET 8+ in `1.20.1`) | `OtlpExporterOptions` (`MtlsOptions`) | Supported | Supported |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, `PROTOCOL`, `HEADERS`, `TIMEOUT`, `COMPRESSION` | `OtlpExporterOptions` (`Traces`) | Not supported | Supported |
| `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT`, `PROTOCOL`, `HEADERS`, `TIMEOUT`, `COMPRESSION` | `OtlpExporterOptions` (`Metrics`) | Not supported | Supported |
| `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`, `PROTOCOL`, `HEADERS`, `TIMEOUT`, `COMPRESSION` | `OtlpExporterOptions` (`Logs`) | Not supported | Supported |
| `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE`, `OTEL_EXPORTER_OTLP_METRICS_DEFAULT_HISTOGRAM_AGGREGATION` | `MetricReaderOptions` | Supported | Supported |
| `OTEL_BSP_*`, `OTEL_BLRP_*`, `OTEL_METRIC_EXPORT_*` | Batch processor / periodic reader options | Supported | Supported |

That explains why setting `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta` takes effect under `AddOtlpExporter()`, while `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` sitting right next to it does nothing.

## Two traps that hide behind manual configuration

When migrating away from broken environment variable setups, two subtle SDK behaviors frequently create a second outage right after you fix the first one.

### Trap 1: Setting `options.Endpoint` in code disables `/v1/<signal>` suffixing

Inside [`OtlpExporterOptions.Endpoint`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptions.cs#L163-L169), the property setter flips an internal flag:

```csharp
set
{
    Guard.ThrowIfNull(value);

    this.endpoint = value;
    this.AppendSignalPathToEndpoint = false;
}
```

When using `OtlpExportProtocol.HttpProtobuf`, setting `options.Endpoint = new Uri("http://127.0.0.1:19921/otlp")` inside `AddOtlpExporter(options => ...)` causes `OtlpHttpExportClient` to POST directly to `/otlp` rather than `/otlp/v1/traces`:

```text
[TRACES_SPECIFIC :19921] POST /otlp | content-type=application/x-protobuf | encoding=none | x-oneuptime-token=generic-token | bytes=331
```

Most OTLP/HTTP servers, including the OpenTelemetry Collector and OneUptime, return HTTP `404` for a POST to the base path without `/v1/traces`, `/v1/metrics`, or `/v1/logs`. This also mirrors the [OpenTelemetry OTLP exporter specification](https://opentelemetry.io/docs/specs/otel/protocol/exporter/) rule for environment variables (covered in detail in [why `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` overrides the base OTLP endpoint](https://oneuptime.com/blog/post/2026-11-19-why-otel-exporter-otlp-traces-endpoint-overrides-the-base-endpoint-and-breaks-only-one-signal/view)):

| Configuration method (with `http/protobuf`) | Value configured | `AppendSignalPathToEndpoint` | Effective trace request URL |
| --- | --- | --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `https://oneuptime.com/otlp` | `true` | `https://oneuptime.com/otlp/v1/traces` |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | `https://oneuptime.com/otlp/v1/traces` | `false` | `https://oneuptime.com/otlp/v1/traces` |
| `UseOtlpExporter(HttpProtobuf, baseUrl)` | `https://oneuptime.com/otlp` | `true` (via fallback) | `https://oneuptime.com/otlp/v1/traces` |
| `AddOtlpExporter(o => o.Endpoint = ...)` | `https://oneuptime.com/otlp` | `false` | `https://oneuptime.com/otlp` (missing `/v1/traces`) |

```mermaid
sequenceDiagram
    participant Env as Environment / IConfiguration
    participant Def as DefaultOptionsInstance
    participant Sig as TracingOptionsInstance
    participant Http as OtlpHttpExportClient

    Env->>Def: OTEL_EXPORTER_OTLP_ENDPOINT="https://oneuptime.com/otlp"
    Note over Def: AppendSignalPathToEndpoint = true
    Env->>Sig: OTEL_EXPORTER_OTLP_TRACES_ENDPOINT (if set)
    alt Signal-specific endpoint is set
        Note over Sig: AppendSignalPathToEndpoint = false
        Sig->>Def: ApplyDefaults() keeps signal endpoint
        Sig->>Http: Use exact URL as configured
    else Only generic endpoint or UseOtlpExporter(protocol, baseUrl) is set
        Sig->>Def: ApplyDefaults() copies Default endpoint
        Note over Sig: AppendSignalPathToEndpoint remains true
        Sig->>Http: Append /v1/traces automatically
    end
```

### Trap 2: Manual builders only read OS environment variables by default

In ASP.NET Core and Generic Host apps, the host registers an `IConfiguration` containing `appsettings.json`, environment variables, and command-line arguments. When you instead call `Sdk.CreateTracerProviderBuilder()`, `Sdk.CreateMeterProviderBuilder()`, or `OpenTelemetrySdk.Create()`, the SDK registers a fallback singleton via `services.TryAddSingleton<IConfiguration>(sp => EnvironmentVariablesConfiguration.Create())`.

That fallback reads process environment variables, which is why `OTEL_EXPORTER_OTLP_ENDPOINT` works out of the box in console apps, but any values placed in `appsettings.json` or an in-memory configuration provider are invisible unless you explicitly register your `IConfiguration` into the builder's service collection.

## How to fix it

Pick the fix pattern that matches how your application is hosted and whether you need multiple OTLP exporters in the same process.

```mermaid
flowchart LR
    Start["Need signal-specific OTLP env vars in .NET"] --> Multi{"Need multiple OTLP exporters per signal?"}
    Multi -->|"Yes"| Named["Use named AddOtlpExporter() options or custom helper"]
    Multi -->|"No"| Hosted{"Using ASP.NET Core or Generic Host DI?"}
    Hosted -->|"Yes"| UseDi["Fix 1: services.AddOpenTelemetry().UseOtlpExporter()"]
    Hosted -->|"No"| OwnDi{"Already managing your own ServiceCollection?"}
    OwnDi -->|"No"| SdkCreate["Option 2A: OpenTelemetrySdk.Create(...) with UseOtlpExporter()"]
    OwnDi -->|"Yes"| LightDi["Option 2B: ServiceCollection + AddLogging + UseOtlpExporter()"]
```

### Fix 1: Switch to `UseOtlpExporter()` in hosted DI apps (Recommended)

In ASP.NET Core, Worker Services, or any app using `OpenTelemetry.Extensions.Hosting` (`1.8.0+`, verified on `1.21.0`), remove the per-signal `AddOtlpExporter()` calls and chain `UseOtlpExporter()` once on `AddOpenTelemetry()`:

```csharp
using OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource("OneUptime.Checkout")
        .AddAspNetCoreInstrumentation())
    .WithMetrics(metrics => metrics
        .AddMeter("OneUptime.Checkout")
        .AddAspNetCoreInstrumentation())
    .WithLogging() // Optional (1.9.0+); UseOtlpExporter() enables logging automatically
    .UseOtlpExporter();
```

`UseOtlpExporter()` automatically enables logging, metrics, and tracing, adds the OTLP processor at the end of the trace and log pipelines, and binds every signal-specific `OTEL_EXPORTER_OTLP_<SIGNAL>_*` variable from `IConfiguration` (both environment variables and `appsettings.json`).

Running our test harness with `UseOtlpExporter()` and the same environment variables as before produces:

```text
--- Captured HTTP requests ---
  [TRACES_SPECIFIC :19921] POST /otlp/v1/traces | content-type=application/x-protobuf | encoding=gzip | x-oneuptime-token=traces-token | bytes=294
  [METRICS_SPECIFIC :19922] POST /otlp/v1/metrics | content-type=application/x-protobuf | encoding=none | x-oneuptime-token=metrics-token | bytes=320
  [LOGS_SPECIFIC :19923] POST /otlp/v1/logs | content-type=application/x-protobuf | encoding=none | x-oneuptime-token=logs-token | bytes=319
```

When only `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` and `OTEL_EXPORTER_OTLP_TRACES_HEADERS` are set alongside `OTEL_EXPORTER_OTLP_ENDPOINT` and `OTEL_EXPORTER_OTLP_HEADERS`, traces override while metrics and logs inherit the generic fallback and automatically append `/v1/metrics` and `/v1/logs`:

```text
--- Captured HTTP requests ---
  [TRACES_SPECIFIC :19921] POST /otlp/v1/traces | content-type=application/x-protobuf | encoding=none | x-oneuptime-token=traces-token | bytes=331
  [GENERIC_FALLBACK :19918] POST /otlp/v1/metrics | content-type=application/x-protobuf | encoding=none | x-oneuptime-token=generic-token | bytes=320
  [GENERIC_FALLBACK :19918] POST /otlp/v1/logs | content-type=application/x-protobuf | encoding=none | x-oneuptime-token=generic-token | bytes=319
```

Two important rules to keep in mind with `UseOtlpExporter()`:

1. **Never mix `UseOtlpExporter()` and `AddOtlpExporter()` on the same `IServiceCollection`.** Doing so throws at provider resolution time:

```text
System.NotSupportedException: Signal-specific AddOtlpExporter methods and the cross-cutting UseOtlpExporter method being invoked on the same IServiceCollection is not supported.
```

2. **Code defaults still allow per-signal env overrides.** If you set a code default via `UseOtlpExporter(OtlpExportProtocol.HttpProtobuf, new Uri("https://oneuptime.com/otlp"))` or `services.Configure<OtlpExporterOptions>(...)` (fixed to work with `UseOtlpExporter` in `1.18.0`, [PR #7540](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7540)), those values populate `DefaultOptionsInstance`. Any `OTEL_EXPORTER_OTLP_<SIGNAL>_*` variable still overrides that specific signal while other signals inherit the code default with `/v1/<signal>` appended.

### Fix 2: Use `UseOtlpExporter()` without a Generic Host (Console, CLI, Serverless)

You do not need ASP.NET Core or `Host.CreateApplicationBuilder()` to get `UseOtlpExporter()`.

#### Option 2A: `OpenTelemetrySdk.Create()` for all three signals (no hosting package)

Starting with `OpenTelemetry` `1.10.0-beta.1` / `1.10.0` ([`OpenTelemetrySdk.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/OpenTelemetrySdk.cs)), the core `OpenTelemetry` package exposes `OpenTelemetrySdk.Create(Action<IOpenTelemetryBuilder>)` along with [`sdk.GetLoggerFactory()`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/OpenTelemetrySdkExtensions.cs) for `ILogger` logs. Because `UseOtlpExporter()` extends `IOpenTelemetryBuilder` and automatically enables logging, metrics, and tracing, all three signals work directly without `OpenTelemetry.Extensions.Hosting`:

```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using OpenTelemetry;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

// Optional: include appsettings.json alongside environment variables
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: true)
    .AddEnvironmentVariables()
    .Build();

using var sdk = OpenTelemetrySdk.Create(builder =>
{
    // Registering IConfiguration overrides the default EnvironmentVariablesConfiguration fallback
    builder.Services.AddSingleton<IConfiguration>(configuration);

    builder
        .WithTracing(t => t.AddSource("OneUptime.BatchJob"))
        .WithMetrics(m => m.AddMeter("OneUptime.BatchJob"))
        .WithLogging()
        .UseOtlpExporter();
});

var logger = sdk.GetLoggerFactory().CreateLogger("BatchWorker");
logger.LogInformation("Batch job started");

// Emit activities and metrics...

sdk.TracerProvider.ForceFlush();
sdk.MeterProvider.ForceFlush();
sdk.LoggerProvider.ForceFlush();
```

Note that the low-level OpenTelemetry Logs Bridge `LoggerProvider.GetLogger` API remains internal in stable `1.21.0` builds, so always emit logs through `sdk.GetLoggerFactory().CreateLogger(...)`.

#### Option 2B: Lightweight `ServiceCollection` when you manage your own DI container

If your console app or serverless function already builds its own `ServiceCollection` so `ILogger<T>`, `TracerProvider`, and `MeterProvider` can be injected into application services, register `AddOpenTelemetry().UseOtlpExporter()` on that container using `OpenTelemetry.Extensions.Hosting`:

```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: true)
    .AddEnvironmentVariables()
    .Build();

var services = new ServiceCollection();
services.AddSingleton<IConfiguration>(configuration);
services.AddLogging();
services.AddOpenTelemetry()
    .WithTracing(t => t.AddSource("OneUptime.Cli"))
    .WithMetrics(m => m.AddMeter("OneUptime.Cli"))
    .WithLogging() // Optional (1.9.0+); UseOtlpExporter() enables logging automatically
    .UseOtlpExporter();

using var serviceProvider = services.BuildServiceProvider();

var tracerProvider = serviceProvider.GetRequiredService<TracerProvider>();
var meterProvider = serviceProvider.GetRequiredService<MeterProvider>();
var logger = serviceProvider.GetRequiredService<ILoggerFactory>().CreateLogger("CliWorker");

logger.LogInformation("Job started");
tracerProvider.ForceFlush();
meterProvider.ForceFlush();
```

### Fix 3: Stay on `Sdk.Create*ProviderBuilder()` or `AddOtlpExporter()` safely

Sometimes you cannot switch to `UseOtlpExporter()` right away: for example, you run two OTLP exporters for the same signal (dual-shipping during a backend migration), or you are maintaining a library that exposes `Sdk.CreateTracerProviderBuilder()`.

#### Option 3A: Apply signal-specific overrides in a shared helper (manual SDK)

When calling `AddOtlpExporter(Action<OtlpExporterOptions>)`, the SDK has already populated `options` from the generic `OTEL_EXPORTER_OTLP_*` variables. Only overwrite a property when the corresponding signal-specific variable is actually set, especially `options.Endpoint`: leaving `options.Endpoint` untouched when `OTEL_EXPORTER_OTLP_<SIGNAL>_ENDPOINT` is absent keeps `AppendSignalPathToEndpoint = true` for the generic fallback.

```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using OpenTelemetry;
using OpenTelemetry.Exporter;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

var config = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: true)
    .AddEnvironmentVariables()
    .Build();

using var tracerProvider = Sdk.CreateTracerProviderBuilder()
    .ConfigureServices(s => s.AddSingleton<IConfiguration>(config))
    .AddSource("OneUptime.LegacyWorker")
    .AddOtlpExporter(o => ApplySignalEnvOverrides(o, config, "TRACES"))
    .Build();

using var meterProvider = Sdk.CreateMeterProviderBuilder()
    .ConfigureServices(s => s.AddSingleton<IConfiguration>(config))
    .AddMeter("OneUptime.LegacyWorker")
    .AddOtlpExporter(o => ApplySignalEnvOverrides(o, config, "METRICS"))
    .Build();

using var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.Services.AddSingleton<IConfiguration>(config);
    builder.AddOpenTelemetry(options =>
        options.AddOtlpExporter(o => ApplySignalEnvOverrides(o, config, "LOGS")));
});

static void ApplySignalEnvOverrides(OtlpExporterOptions options, IConfiguration config, string signal)
{
    // Leave options.Endpoint untouched if unset so generic OTEL_EXPORTER_OTLP_ENDPOINT
    // still appends /v1/traces, /v1/metrics, or /v1/logs automatically.
    var endpoint = config[$"OTEL_EXPORTER_OTLP_{signal}_ENDPOINT"];
    if (!string.IsNullOrWhiteSpace(endpoint) && Uri.TryCreate(endpoint, UriKind.Absolute, out var uri))
    {
        options.Endpoint = uri;
    }

    var protocol = config[$"OTEL_EXPORTER_OTLP_{signal}_PROTOCOL"];
    if (!string.IsNullOrWhiteSpace(protocol))
    {
        options.Protocol = protocol.Trim().ToLowerInvariant() switch
        {
            "grpc" => OtlpExportProtocol.Grpc,
            "http/protobuf" => OtlpExportProtocol.HttpProtobuf,
            _ => options.Protocol,
        };
    }

    var headers = config[$"OTEL_EXPORTER_OTLP_{signal}_HEADERS"];
    if (!string.IsNullOrWhiteSpace(headers))
    {
        options.Headers = headers;
    }

    var timeout = config[$"OTEL_EXPORTER_OTLP_{signal}_TIMEOUT"];
    if (int.TryParse(timeout, out var timeoutMs) && timeoutMs > 0)
    {
        options.TimeoutMilliseconds = timeoutMs;
    }

    var compression = config[$"OTEL_EXPORTER_OTLP_{signal}_COMPRESSION"];
    if (!string.IsNullOrWhiteSpace(compression))
    {
        options.Compression = compression.Trim().ToLowerInvariant() switch
        {
            "gzip" => OtlpExportCompression.GZip,
            "none" => OtlpExportCompression.None,
            _ => options.Compression,
        };
    }
}
```

Verified locally, this helper handles both full per-signal overrides (`:19921`, `:19922`, `:19923` with gzip on traces only) and partial overrides where unset signals cleanly fall back to `:19918/otlp/v1/metrics` and `:19918/otlp/v1/logs`.

#### Option 3B: Named `OtlpExporterOptions` in DI (structured config or multiple exporters)

If your team configures endpoints through `appsettings.json` sections (or exports the same signal to two backends), pass an explicit options `name` to `AddOtlpExporter`:

```csharp
builder.Services.Configure<OtlpExporterOptions>(
    "tracing",
    builder.Configuration.GetSection("OpenTelemetry:Tracing:Otlp"));
builder.Services.Configure<OtlpExporterOptions>(
    "metrics",
    builder.Configuration.GetSection("OpenTelemetry:Metrics:Otlp"));
builder.Services.Configure<OtlpExporterOptions>(
    "logging",
    builder.Configuration.GetSection("OpenTelemetry:Logging:Otlp"));

builder.Services.AddOpenTelemetry()
    .WithTracing(t => t.AddSource("OneUptime.Api").AddOtlpExporter("tracing", configure: null))
    .WithMetrics(m => m.AddMeter("OneUptime.Api").AddOtlpExporter("metrics", configure: null))
    .WithLogging(l => l.AddOtlpExporter("logging", configureExporter: null));
```

Because `OtlpExporterOptions.Endpoint` is bound directly here, include the full `/v1/traces`, `/v1/metrics`, or `/v1/logs` suffix in each HTTP section when using `HttpProtobuf`.

### Fix pattern comparison

| Pattern | Requires Host / DI | Reads `OTEL_EXPORTER_OTLP_<SIGNAL>_*` natively | Supports multiple OTLP exporters | Minimum OpenTelemetry .NET version |
| --- | --- | --- | --- | --- |
| `services.AddOpenTelemetry().UseOtlpExporter()` | `IServiceCollection` + `OpenTelemetry.Extensions.Hosting` | Yes | No (`NotSupportedException`) | `1.8.0` (`1.18.0` for `Configure<OtlpExporterOptions>`) |
| `OpenTelemetrySdk.Create(b => b.UseOtlpExporter())` | No | Yes (all signals) | No | `1.10.0` |
| `Sdk.Create*` + `AddOtlpExporter` + override helper | No | Yes (via helper) | Yes | `1.4.0+` (`1.7.0+` for logs `IConfiguration`, `1.16.0+` for `Compression`) |
| Named `AddOtlpExporter("name", ...)` | `IServiceCollection` | No (binds config sections) | Yes | `1.4.0+` (`1.7.0+` for `OpenTelemetryLoggerOptions`, `1.9.0+` for `WithLogging`) |

## Routing .NET signals to OneUptime

OneUptime accepts OTLP/HTTP telemetry at `https://oneuptime.com/otlp` (or `https://<your-oneuptime-host>/otlp` for self-hosted deployments) with your project ingestion key in the `x-oneuptime-token` header.

With `UseOtlpExporter()` in place, you can send all signals to OneUptime using the generic base URL and still override a single signal, such as splitting traces into a dedicated OneUptime project or sending metrics to a local OpenTelemetry Collector first:

```bash
export OTEL_SERVICE_NAME="checkout-api"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_ENDPOINT="https://oneuptime.com/otlp"
export OTEL_EXPORTER_OTLP_HEADERS="x-oneuptime-token=YOUR_DEFAULT_ONEUPTIME_TOKEN"

# Override traces only: full signal path is required on *_TRACES_ENDPOINT
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="https://oneuptime.com/otlp/v1/traces"
export OTEL_EXPORTER_OTLP_TRACES_HEADERS="x-oneuptime-token=YOUR_TRACES_PROJECT_TOKEN"
export OTEL_EXPORTER_OTLP_TRACES_COMPRESSION="gzip"

# Route metrics through a local OpenTelemetry Collector
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT="http://localhost:4318/v1/metrics"
export OTEL_EXPORTER_OTLP_METRICS_PROTOCOL="http/protobuf"
```

With this environment and `UseOtlpExporter()`:

- Traces POST gzip-compressed protobuf to `https://oneuptime.com/otlp/v1/traces` with `YOUR_TRACES_PROJECT_TOKEN`.
- Metrics POST to `http://localhost:4318/v1/metrics`.
- Logs inherit the generic fallback and POST to `https://oneuptime.com/otlp/v1/logs` with `YOUR_DEFAULT_ONEUPTIME_TOKEN`.

## Verify the effective destination

Before rolling the change out, confirm which URL, protocol, and headers each exporter actually uses instead of assuming environment variables were picked up:

1. **Check the exporter's internal EventSource.** Attach a temporary `EventListener` to `"OpenTelemetry-Exporter-OpenTelemetryProtocol"` in staging or local dev so export events print the destination host, port, and standard path (for example, `/v1/traces` or `/opentelemetry.proto.collector.trace.v1.TraceService/Export`). Note that starting in `1.21.0` ([PR #8016](https://github.com/open-telemetry/opentelemetry-dotnet/pull/8016)), nonstandard or prefixed paths such as `/otlp/v1/traces` or `/otlp` are logged as `/[REDACTED]` (for example, `https://oneuptime.com/[REDACTED]`). The EventSource still immediately shows whether the exporter dialed the wrong host/port or fell back to `http://localhost:4317`:

```csharp
using System.Diagnostics.Tracing;

public sealed class OtlpDiagnosticListener : EventListener
{
    protected override void OnEventSourceCreated(EventSource eventSource)
    {
        if (eventSource.Name == "OpenTelemetry-Exporter-OpenTelemetryProtocol")
        {
            EnableEvents(eventSource, EventLevel.Informational);
        }
    }

    protected override void OnEventWritten(EventWrittenEventArgs eventData)
    {
        var payload = eventData.Payload is null ? "" : string.Join(", ", eventData.Payload);
        Console.WriteLine($"[{eventData.Level}] {eventData.EventName}: {payload}");
    }
}
```

2. **Re-enable named `HttpClient` logs to verify prefixed request paths.** When using `HttpProtobuf` with `IHttpClientFactory` registered in DI (standard in ASP.NET Core / Generic Host apps or via `services.AddHttpClient()`), the OTLP exporter suppresses informational logs for its internal HTTP clients to `Warning` ([README: HttpClient logging](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#httpclient-logging)). Temporarily override these exact category names in `appsettings.Development.json` (a broader `System.Net.Http.HttpClient` setting will not override them) to inspect full outgoing URLs including `/otlp/v1/<signal>`:

```json
{
  "Logging": {
    "LogLevel": {
      "System.Net.Http.HttpClient.OtlpTraceExporter": "Information",
      "System.Net.Http.HttpClient.OtlpMetricExporter": "Information",
      "System.Net.Http.HttpClient.OtlpLogExporter": "Information"
    }
  }
}
```

3. **Check your package and target framework versions.** `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.21.0` targets `.NET 10.0`, `.NET 11.0`, `.NET Standard 2.0/2.1`, and `.NET Framework 4.6.2` ([CHANGELOG](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/CHANGELOG.md#1210-rc1)). If your application still targets `.NET 8.0` or `.NET 9.0`, pin `1.20.1` across `OpenTelemetry`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`, and `OpenTelemetry.Extensions.Hosting` so all three packages align cleanly with your runtime.
