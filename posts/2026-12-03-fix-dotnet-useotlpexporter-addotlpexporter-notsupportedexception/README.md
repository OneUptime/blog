# Fix NotSupportedException Mixing UseOtlpExporter and AddOtlpExporter in .NET

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, .NET, C#, Troubleshooting

Description: Learn why OpenTelemetry .NET throws NotSupportedException when UseOtlpExporter and AddOtlpExporter share an IServiceCollection, and how libraries and hosts should fix it.

You add .NET Aspire `ServiceDefaults` or a shared internal telemetry package to a service, deploy it with `OTEL_EXPORTER_OTLP_ENDPOINT` set, and the application crashes at startup with this exception:

```text
System.NotSupportedException: Signal-specific AddOtlpExporter methods and the cross-cutting UseOtlpExporter method being invoked on the same IServiceCollection is not supported.
   at OpenTelemetry.Exporter.OpenTelemetryBuilderServiceProviderExtensions.EnsureNoUseOtlpExporterRegistrations(IServiceProvider serviceProvider)
   at OpenTelemetry.Trace.OtlpTraceExporterHelperExtensions.BuildOtlpExporterProcessor(...)
   ...
   at OpenTelemetry.Trace.TracerProviderSdk..ctor(IServiceProvider serviceProvider, Boolean ownsServiceProvider, IDisposable selfDiagnosticsRegistration)
   ...
   at OpenTelemetry.Extensions.Hosting.Implementation.TelemetryHostInitializer.Initialize()
   at OpenTelemetry.Extensions.Hosting.Implementation.TelemetryHostedService.Initialize()
   at OpenTelemetry.Extensions.Hosting.Implementation.TelemetryHostedService.StartingAsync(CancellationToken cancellationToken)
   ...
   at Microsoft.Extensions.Hosting.Internal.Host.StartAsync(CancellationToken cancellationToken)
```

Or you see its sibling exception when two libraries both call `UseOtlpExporter()`:

```text
System.NotSupportedException: Multiple calls to UseOtlpExporter on the same IServiceCollection are not supported.
   at OpenTelemetry.Exporter.OpenTelemetryBuilderServiceProviderExtensions.EnsureSingleUseOtlpExporterRegistration(IServiceProvider serviceProvider)
   at OpenTelemetry.Exporter.OtlpExporterBuilder.<RegisterOtlpExporterServices>g__GetBuilderOptionsAndValidateRegistrations|14_4(IServiceProvider sp, String name)
   ...
   at Microsoft.Extensions.Hosting.HostApplicationBuilder.Build()
```

Both errors come from an intentional registration guard in `OpenTelemetry.Exporter.OpenTelemetryProtocol`. It was introduced in version `1.8.0` (proposed in [opentelemetry-dotnet#4940](https://github.com/open-telemetry/opentelemetry-dotnet/issues/4940) and implemented in [PR #5400](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5400)) and is still active in the latest stable `1.21.0` release (tracked in the open issue [opentelemetry-dotnet#5538](https://github.com/open-telemetry/opentelemetry-dotnet/issues/5538)).

This guide explains how the guard works in the SDK source, why the crash often hides until deployment, and the exact fixes for library authors, Aspire services, and multi-destination hosts.

## Why OpenTelemetry .NET Throws This Exception

When `UseOtlpExporter()` is called on an `IOpenTelemetryBuilder`, it enables logging, metrics, and tracing, and [`OtlpExporterBuilder.RegisterOtlpExporterServices`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Builder/OtlpExporterBuilder.cs#L165-L175) registers the OTLP signal services and appends a marker singleton into `IServiceCollection`:

```csharp
// Inside OtlpExporterBuilder.RegisterOtlpExporterServices (core-1.21.0)
services.AddSingleton(UseOtlpExporterRegistration.Instance);
```

Notice it uses `AddSingleton`, not `TryAddSingleton`. Every call to `UseOtlpExporter()` appends another `UseOtlpExporterRegistration` entry to the container.

Later, when the SDK actually builds `LoggerProvider`, `MeterProvider`, or `TracerProvider`, it runs two validation helpers in [`OpenTelemetryBuilderServiceProviderExtensions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Builder/OpenTelemetryBuilderServiceProviderExtensions.cs#L10-L26):

```csharp
public static void EnsureSingleUseOtlpExporterRegistration(this IServiceProvider serviceProvider)
{
    var registrations = serviceProvider.GetServices<UseOtlpExporterRegistration>();
    if (registrations.Count() > 1)
    {
        throw new NotSupportedException(
            "Multiple calls to UseOtlpExporter on the same IServiceCollection are not supported.");
    }
}

public static void EnsureNoUseOtlpExporterRegistrations(this IServiceProvider serviceProvider)
{
    var registrations = serviceProvider.GetServices<UseOtlpExporterRegistration>();
    if (registrations.Any())
    {
        throw new NotSupportedException(
            "Signal-specific AddOtlpExporter methods and the cross-cutting UseOtlpExporter method being invoked on the same IServiceCollection is not supported.");
    }
}
```

The cross-cutting callbacks registered by `UseOtlpExporter()` call `EnsureSingleUseOtlpExporterRegistration()` and pass `skipUseOtlpExporterRegistrationCheck: true` to the internal exporter builders. Every public signal-specific `AddOtlpExporter(...)` method (for traces, metrics, `LoggerProviderBuilder`, and `OpenTelemetryLoggerOptions`) passes `skipUseOtlpExporterRegistrationCheck: false`, so it always triggers `EnsureNoUseOtlpExporterRegistrations()`.

### Why DI Registration Succeeds and Startup Crashes Later

Neither `UseOtlpExporter()` nor `AddOtlpExporter()` throws when you register services in `Program.cs`. Both only queue deferred configuration callbacks on `IServiceCollection`. The check runs only when the DI container constructs the OpenTelemetry providers, and the exact failure point depends on which signal conflicts:

```mermaid
sequenceDiagram
    participant App as Program.cs + Libraries
    participant DI as IServiceCollection
    participant Build as builder.Build()
    participant Host as host.StartAsync()

    App->>DI: UseOtlpExporter() adds UseOtlpExporterRegistration
    App->>DI: AddOtlpExporter() queues signal builder callback
    Note over App,DI: No exception during registration

    App->>Build: Build host and resolve Host logger
    alt Log conflict or duplicate UseOtlpExporter
        Build-->>App: NotSupportedException in LoggerProviderSdk
    else Trace or Metric conflict
        Build-->>App: Host builds cleanly
        App->>Host: Start host (TelemetryHostedService / IMetricsListener)
        Host-->>App: NotSupportedException in TracerProviderSdk / MeterProviderSdk
    end
```

That timing difference explains why the stack trace changes depending on where the conflicting call lives:

| Conflict pattern | Guard method | Throws during | Exception message |
| --- | --- | --- | --- |
| `UseOtlpExporter()` + `.WithTracing(t => t.AddOtlpExporter())` | `EnsureNoUseOtlpExporterRegistrations` | `host.StartAsync()` (`TelemetryHostedService`) | `Signal-specific AddOtlpExporter methods and the cross-cutting UseOtlpExporter method being invoked on the same IServiceCollection is not supported.` |
| `UseOtlpExporter()` + `.WithMetrics(m => m.AddOtlpExporter("secondary", ...))` | `EnsureNoUseOtlpExporterRegistrations` | `host.StartAsync()` (`IMetricsListener` / `MeterProviderSdk`) | `Signal-specific AddOtlpExporter methods and the cross-cutting UseOtlpExporter method being invoked on the same IServiceCollection is not supported.` |
| `UseOtlpExporter()` + `builder.Logging.AddOpenTelemetry(o => o.AddOtlpExporter())` or `.WithLogging(l => l.AddOtlpExporter())` | `EnsureNoUseOtlpExporterRegistrations` | `builder.Build()` (`HostBuilder.ResolveHost`) | `Signal-specific AddOtlpExporter methods and the cross-cutting UseOtlpExporter method being invoked on the same IServiceCollection is not supported.` |
| `UseOtlpExporter()` called twice | `EnsureSingleUseOtlpExporterRegistration` | `builder.Build()` (`LoggerProviderSdk`) | `Multiple calls to UseOtlpExporter on the same IServiceCollection are not supported.` |

### Three Traps That Catch Teams Off Guard

1. **The .NET Aspire `ServiceDefaults` environment-variable trap.** The standard Aspire `ServiceDefaults` template ([`Extensions.cs`](https://github.com/dotnet/aspire/blob/main/src/Aspire.ProjectTemplates/templates/aspire-servicedefaults/Extensions.cs)) only calls `UseOtlpExporter()` when `OTEL_EXPORTER_OTLP_ENDPOINT` is non-empty:

   ```csharp
   var useOtlpExporter = !string.IsNullOrWhiteSpace(
       builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]);

   if (useOtlpExporter)
   {
       builder.Services.AddOpenTelemetry().UseOtlpExporter();
   }
   ```

   If a service or shared library also calls `AddOtlpExporter()`, unit tests and local runs without `OTEL_EXPORTER_OTLP_ENDPOINT` pass completely fine. The crash only appears when launching under Aspire or deploying to an environment with `OTEL_EXPORTER_OTLP_ENDPOINT` configured.

2. **Named `AddOtlpExporter("name", ...)` calls still throw.** Teams often try to keep `UseOtlpExporter()` from Aspire and add a second named exporter such as `.AddOtlpExporter("oneuptime", ...)` or `.AddOtlpExporter("prometheus", ...)`. In `core-1.21.0`, [`OtlpTraceExporterHelperExtensions`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpTraceExporterHelperExtensions.cs#L137-L140), [`OtlpMetricExporterExtensions`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpMetricExporterExtensions.cs#L176-L179), and [`OtlpLogExporterHelperExtensions`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpLogExporterHelperExtensions.cs#L300-L303) all run `EnsureNoUseOtlpExporterRegistrations()` regardless of whether a `name` argument is passed.

3. **Older SDKs on third-party DI containers (Unity, Grace).** If you hit this error on `OpenTelemetry.Exporter.OpenTelemetryProtocol` versions older than `1.10.0` without ever calling `UseOtlpExporter()`, upgrade the package. Containers that auto-instantiate unregistered concrete types used to construct `UseOtlpExporterRegistration` on their own; [PR #5808](https://github.com/open-telemetry/opentelemetry-dotnet/pull/5808) fixed that by giving [`UseOtlpExporterRegistration`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Builder/UseOtlpExporterRegistration.cs) a private constructor.

## UseOtlpExporter vs AddOtlpExporter: Key Differences

Before choosing which registration style to keep, check the behavioral differences in [`OpenTelemetry.Exporter.OpenTelemetryProtocol` 1.21.0](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md):

| Capability | `UseOtlpExporter()` | Signal-specific `AddOtlpExporter()` |
| --- | --- | --- |
| Signals enabled | Automatically enables logs, metrics, and traces | Only the signal builder you call it on |
| Signal-specific env vars (`OTEL_EXPORTER_OTLP_TRACES_*`, `*_METRICS_*`, `*_LOGS_*`) | Supported | Not supported (reads `OTEL_EXPORTER_OTLP_*` defaults only) |
| Auto-appending `/v1/traces`, `/v1/metrics`, `/v1/logs` for `HttpProtobuf` | Yes, for the default endpoint, `OTEL_EXPORTER_OTLP_ENDPOINT`, and `UseOtlpExporter(OtlpExportProtocol.HttpProtobuf, baseUri)` (signal-specific `*_ENDPOINT` env vars are used as-is) | Only for the default endpoint or `OTEL_EXPORTER_OTLP_ENDPOINT`; setting `options.Endpoint` in code disables path appending |
| `services.Configure<OtlpExporterOptions>(...)` | Supported starting in `1.18.0` ([PR #7540](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7540)) | Supported |
| Multiple OTLP destinations in one app | Not supported | Supported via uniquely named registrations |
| Processor ordering (logs and traces) | Pinned at the end (`PipelineWeight = 10_000`) | Added in registration order |
| Safe to call inside reusable libraries | No | No (exporters belong in the application host) |

## How to Choose the Right Fix

Use this decision flow to pick the right pattern for your codebase:

```mermaid
flowchart TD
    Start["NotSupportedException on OTLP registration"] --> Q1{"Do you own a shared library calling UseOtlpExporter or AddOtlpExporter?"}
    Q1 -- "Yes" --> Fix1["Fix 1: Remove exporter calls from library; use ConfigureOpenTelemetry* for sources and meters only"]
    Q1 -- "No (Application Host)" --> Q2{"Does the app export OTLP to one destination?"}
    Q2 -- "Yes" --> Q3{"Does an unmodifiable third-party package already call AddOtlpExporter?"}
    Q3 -- "No" --> Fix2["Fix 2: Keep one UseOtlpExporter() in the host or ServiceDefaults"]
    Q3 -- "Yes" --> Fix3["Fix 3: Remove UseOtlpExporter(); align on signal-specific AddOtlpExporter()"]
    Q2 -- "No (Multiple OTLP destinations)" --> Q4{"Can you run an OpenTelemetry Collector?"}
    Q4 -- "Yes" --> FixCol["Keep one UseOtlpExporter() pointing at the Collector and fan out there"]
    Q4 -- "No" --> Fix3
```

| Role | What it should register | What it should avoid |
| --- | --- | --- |
| Shared NuGet or internal domain library | `ConfigureOpenTelemetryTracerProvider`, `ConfigureOpenTelemetryMeterProvider`, `ConfigureOpenTelemetryLoggerProvider` | Calling `AddOpenTelemetry()`, `UseOtlpExporter()`, or `AddOtlpExporter()` |
| Company `ServiceDefaults` / hosting template | Instrumentation + one opt-in or toggleable `UseOtlpExporter()` | Unconditional `UseOtlpExporter()` with no opt-out flag |
| Single-destination application host | One `UseOtlpExporter()` call in the composition root | Mixing signal-specific `AddOtlpExporter()` in `Program.cs` |
| Multi-destination application host (no Collector) | Per-signal `AddOtlpExporter(uniqueName, ...)` calls | Calling `UseOtlpExporter()` anywhere in the same `IServiceCollection` |

### Fix 1 (Library Authors): Register Instrumentation Only, Never Exporters

The official [OpenTelemetry .NET library authoring guide](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/docs/trace/extending-the-sdk/README.md#registration-extension-method-guidance-for-library-authors) and [`OpenTelemetry.Extensions.Hosting` README](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Extensions.Hosting/README.md) are explicit: **libraries should register telemetry sources, meters, and processors, never exporters or `AddOpenTelemetry()`.**

The problem usually starts with a shared package doing this:

```csharp
// Anti-pattern inside a shared library: forces an exporter onto every consuming host
public static IServiceCollection AddPaymentsClient(this IServiceCollection services)
{
    services.AddOpenTelemetry()
        .WithTracing(tracing => tracing
            .AddSource("MyCompany.Payments")
            .AddOtlpExporter()); // Crashes any host that calls UseOtlpExporter()

    return services;
}
```

Replace that with `ConfigureOpenTelemetryTracerProvider`, `ConfigureOpenTelemetryMeterProvider`, and `ConfigureOpenTelemetryLoggerProvider` (available from `OpenTelemetry.Api.ProviderBuilderExtensions` or `OpenTelemetry`). These extensions are safe to call multiple times from as many libraries as you want, and they do nothing if a host never enables OpenTelemetry:

```csharp
using Microsoft.Extensions.DependencyInjection;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

public static class PaymentsServiceCollectionExtensions
{
    public static IServiceCollection AddPaymentsClient(this IServiceCollection services)
    {
        services.ConfigureOpenTelemetryTracerProvider(tracing =>
            tracing.AddSource("MyCompany.Payments"));

        services.ConfigureOpenTelemetryMeterProvider(metrics =>
            metrics.AddMeter("MyCompany.Payments"));

        services.ConfigureOpenTelemetryLoggerProvider(logging =>
            logging.AddProcessor(new PaymentsRedactionProcessor()));

        return services;
    }
}
```

This establishes a clean ownership boundary between libraries and the application composition root:

```mermaid
flowchart LR
    LibA["Payments Library (AddSource, AddMeter)"] --> Host["Application Host Composition Root"]
    LibB["Messaging Library (AddSource, AddProcessor)"] --> Host
    Host --> Single["Single UseOtlpExporter()"]
    Single --> Dest["OneUptime or OpenTelemetry Collector"]
```

If you maintain an internal company `ServiceDefaults` package that intentionally configures exporters for most services, expose a toggle so services that need custom multi-exporter routing can opt out cleanly:

```csharp
public sealed class CompanyTelemetryOptions
{
    public bool UseDefaultOtlpExporter { get; set; } = true;
}

public static TBuilder AddCompanyServiceDefaults<TBuilder>(
    this TBuilder builder,
    Action<CompanyTelemetryOptions>? configureTelemetry = null)
    where TBuilder : IHostApplicationBuilder
{
    var options = new CompanyTelemetryOptions();
    configureTelemetry?.Invoke(options);

    builder.Services.AddOpenTelemetry()
        .WithTracing(t => t.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation())
        .WithMetrics(m => m.AddAspNetCoreInstrumentation().AddRuntimeInstrumentation());

    if (options.UseDefaultOtlpExporter
        && !string.IsNullOrWhiteSpace(builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]))
    {
        builder.Services.AddOpenTelemetry().UseOtlpExporter();
    }

    return builder;
}
```

### Fix 2 (Single-Destination Hosts and Aspire): Standardize on UseOtlpExporter

If your application only needs one OTLP destination (such as the Aspire Dashboard in development and an observability backend or Collector in production), keep a single `UseOtlpExporter()` call and remove every signal-specific `AddOtlpExporter()` call from your application code.

Many teams originally added `AddOtlpExporter(o => ...)` because they needed to set headers or timeouts in code and older SDKs ignored `services.Configure<OtlpExporterOptions>(...)` when `UseOtlpExporter()` was used. Starting in `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.18.0` ([PR #7540](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7540)), `UseOtlpExporter()` resolves its default options through `IOptionsMonitor<OtlpExporterOptions>`, so you can configure headers, compression, or timeouts through the standard Options API without switching to `AddOtlpExporter()`:

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using OpenTelemetry;
using OpenTelemetry.Exporter;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = Host.CreateApplicationBuilder(args);

// Library code registers instrumentation only
builder.Services.ConfigureOpenTelemetryTracerProvider(t => t.AddSource("Checkout.Service"));
builder.Services.ConfigureOpenTelemetryMeterProvider(m => m.AddMeter("Checkout.Service"));

// Host configures shared OTLP options (respected by UseOtlpExporter in SDK >= 1.18.0)
builder.Services.Configure<OtlpExporterOptions>(options =>
{
    options.Headers = $"x-oneuptime-token={builder.Configuration["OneUptime:IngestionKey"]}";
    options.TimeoutMilliseconds = 15_000;
});

// Single cross-cutting UseOtlpExporter registration; /v1/traces, /v1/metrics, /v1/logs
// are appended automatically for HttpProtobuf
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("checkout-api"))
    .UseOtlpExporter(
        OtlpExportProtocol.HttpProtobuf,
        new Uri("https://oneuptime.com/otlp"));
```

If you are on SDK `< 1.18.0`, configure headers, endpoint, and protocol through `IConfiguration` or environment variables (`OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_EXPORTER_OTLP_HEADERS`), which `UseOtlpExporter()` has supported since `1.8.0`.

### Fix 3 (Multi-Destination Hosts or Third-Party Libraries): Switch to Named AddOtlpExporter Calls

You must drop `UseOtlpExporter()` and use signal-specific `AddOtlpExporter()` calls in two cases:

- You must send telemetry directly from the .NET process to **two OTLP destinations** at the same time (for example, the Aspire Dashboard and a second OTLP backend).
- A third-party NuGet package you cannot modify already calls `AddOtlpExporter()` on the same `IServiceCollection`.

When switching from `UseOtlpExporter()` to named `AddOtlpExporter(name, configure)` calls over `HttpProtobuf`, watch out for two gotchas in the SDK source:

1. **Use a unique option name per `(destination, signal)` pair.** Because `OtlpExporterOptions` is shared across traces, metrics, and logs, calling `.AddOtlpExporter("oneuptime", o => o.Endpoint = ...)` on all three signals registers three `services.Configure("oneuptime", ...)` delegates against the **same** named option. The last signal registered (for example, logs) overwrites `Endpoint` for traces and metrics, silently sending span and metric payloads to `/v1/logs`.
2. **Include the full signal path (`/v1/traces`, `/v1/metrics`, `/v1/logs`) when setting `options.Endpoint` in code.** Setting `OtlpExporterOptions.Endpoint` directly flips `AppendSignalPathToEndpoint` to `false` ([`OtlpExporterOptions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptions.cs#L163-L169)).

Here is the safe multi-destination registration pattern:

```csharp
using OpenTelemetry.Exporter;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var collectorBase = "http://localhost:4318";
var oneUptimeBase = "https://oneuptime.com/otlp";
var oneUptimeHeader = $"x-oneuptime-token={builder.Configuration["OneUptime:IngestionKey"]}";

// Do NOT call UseOtlpExporter() when registering signal-specific AddOtlpExporter()
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("checkout-api"))
    .WithTracing(tracing => tracing
        .AddSource("Checkout.Service")
        .AddOtlpExporter("collector-traces", o =>
        {
            o.Protocol = OtlpExportProtocol.HttpProtobuf;
            o.Endpoint = new Uri($"{collectorBase}/v1/traces");
        })
        .AddOtlpExporter("oneuptime-traces", o =>
        {
            o.Protocol = OtlpExportProtocol.HttpProtobuf;
            o.Endpoint = new Uri($"{oneUptimeBase}/v1/traces");
            o.Headers = oneUptimeHeader;
        }))
    .WithMetrics(metrics => metrics
        .AddMeter("Checkout.Service")
        .AddOtlpExporter("collector-metrics", o =>
        {
            o.Protocol = OtlpExportProtocol.HttpProtobuf;
            o.Endpoint = new Uri($"{collectorBase}/v1/metrics");
        })
        .AddOtlpExporter("oneuptime-metrics", o =>
        {
            o.Protocol = OtlpExportProtocol.HttpProtobuf;
            o.Endpoint = new Uri($"{oneUptimeBase}/v1/metrics");
            o.Headers = oneUptimeHeader;
        }))
    .WithLogging(logging => logging
        .AddOtlpExporter("collector-logs", o =>
        {
            o.Protocol = OtlpExportProtocol.HttpProtobuf;
            o.Endpoint = new Uri($"{collectorBase}/v1/logs");
        })
        .AddOtlpExporter("oneuptime-logs", o =>
        {
            o.Protocol = OtlpExportProtocol.HttpProtobuf;
            o.Endpoint = new Uri($"{oneUptimeBase}/v1/logs");
            o.Headers = oneUptimeHeader;
        }));
```

If an unmodifiable third-party library already called unnamed `AddOtlpExporter()` on tracing, remove `UseOtlpExporter()` from your host, let the third-party trace exporter read `OTEL_EXPORTER_OTLP_*` defaults, and add `AddOtlpExporter()` only on the remaining signals (`WithMetrics` and `WithLogging`) so you do not export duplicate traces.

## Exporting Cleanly to OneUptime

Once your libraries only register instrumentation and your host owns a single `UseOtlpExporter()` call (including the default Aspire `ServiceDefaults` template), sending all three signals to [OneUptime](https://oneuptime.com) requires zero code changes between local development and production. Point standard OTLP environment variables at OneUptime's OTLP/HTTP endpoint and supply your ingestion key in the `x-oneuptime-token` header:

```bash
export OTEL_SERVICE_NAME="checkout-api"
export OTEL_EXPORTER_OTLP_ENDPOINT="https://oneuptime.com/otlp"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_HEADERS="x-oneuptime-token=YOUR_ONEUPTIME_INGESTION_KEY"
```

Because `UseOtlpExporter()` reads `OTEL_EXPORTER_OTLP_ENDPOINT` as a base URI with `http/protobuf`, the .NET SDK automatically posts to `/otlp/v1/traces`, `/otlp/v1/metrics`, and `/otlp/v1/logs` with the `x-oneuptime-token` header attached.

If you want telemetry to go to both a local Aspire Dashboard (or another backend) and OneUptime without duplicating exporters in every .NET service, keep `UseOtlpExporter()` pointing at an OpenTelemetry Collector and fan out in Collector config instead:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch: {}

exporters:
  otlp_http/oneuptime:
    endpoint: "https://oneuptime.com/otlp"
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_INGESTION_KEY}"
  otlp_grpc/aspire:
    endpoint: "aspire-dashboard:18889"
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime, otlp_grpc/aspire]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime, otlp_grpc/aspire]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime, otlp_grpc/aspire]
```

## Verify the Fix Locally

Before deploying, confirm that no duplicate or mixed OTLP registrations remain in your solution, test all three telemetry signals against a local receiver, and lock the behavior in with a startup regression test.

### 1. Audit Your Solution for Conflicting Calls

Search every project in your solution (including `ServiceDefaults` and shared packages) to confirm you do not mix both APIs:

```bash
grep -rnE "UseOtlpExporter|AddOtlpExporter" src/
```

For a `UseOtlpExporter()` host, the command should return exactly one `UseOtlpExporter` call and zero `AddOtlpExporter` calls.

### 2. Verify All Three Signals Against a Local OpenTelemetry Collector

Run a local Collector with the `debug` exporter (`otel/opentelemetry-collector-contrib:0.166.0`) and start your service with `OTEL_EXPORTER_OTLP_ENDPOINT` set:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT="http://localhost:4318" \
OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf" \
OTEL_EXPORTER_OTLP_HEADERS="x-oneuptime-token=local-test" \
dotnet run --project src/Checkout.Api
```

In our local verification against `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.21.0` and `otel/opentelemetry-collector-contrib:0.166.0`, the host started with zero `NotSupportedException` errors, posted all three signals to the expected signal paths with the auth header intact on an HTTP capture receiver, and delivered spans, metrics, and logs to the Collector `debug` exporter:

```text
POST /v1/traces bytes=385 content-type=application/x-protobuf x-oneuptime-token=local-test
POST /v1/metrics bytes=353 content-type=application/x-protobuf x-oneuptime-token=local-test
POST /v1/logs bytes=617 content-type=application/x-protobuf x-oneuptime-token=local-test
```

```text
info  Traces  {"otelcol.signal": "traces", "resource spans": 1, "spans": 1}
     -> service.name: Str(checkout-api)
    Name           : checkout.process
info  Metrics {"otelcol.signal": "metrics", "resource metrics": 1, "metrics": 1, "data points": 1}
     -> service.name: Str(checkout-api)
     -> Name: demo.requests
info  Logs    {"otelcol.signal": "logs", "resource logs": 1, "log records": 1}
     -> service.name: Str(checkout-api)
Body: Str(Processed checkout for ord-42)
```

### 3. Add a Startup Regression Test in CI

Because Aspire `ServiceDefaults` only triggers `UseOtlpExporter()` when `OTEL_EXPORTER_OTLP_ENDPOINT` is populated, add an integration test that explicitly sets that configuration key and calls both `Build()` and `StartAsync()`. That way, any future library upgrade or PR that reintroduces a conflicting `AddOtlpExporter()` fails fast in CI rather than during deployment:

```csharp
[Fact]
public async Task Host_Starts_Cleanly_When_Otlp_Endpoint_Is_Configured()
{
    var builder = Host.CreateApplicationBuilder();
    builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"] = "http://localhost:4318";

    builder.AddServiceDefaults();
    builder.Services.AddPaymentsClient();

    using var host = builder.Build();

    // Must call StartAsync() too: trace and metric conflicts only throw when
    // host startup resolves TracerProvider and MeterProvider.
    await host.StartAsync();
    await host.StopAsync();
}
```

## Summary

`OpenTelemetry.Exporter.OpenTelemetryProtocol` enforces a hard separation between cross-cutting `UseOtlpExporter()` and signal-specific `AddOtlpExporter()` on the same `IServiceCollection`. Keep reusable libraries strictly to `ConfigureOpenTelemetry*` instrumentation calls, own a single `UseOtlpExporter()` call in your composition root (or `ServiceDefaults`), and only switch to uniquely named per-signal `AddOtlpExporter()` calls when you genuinely need multiple in-process OTLP destinations without a Collector.
