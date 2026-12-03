# How to Diagnose .NET OTLP HTTP Export Failures From Async DelegatingHandlers

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, .NET, HttpClient, Observability, Debugging

Description: Diagnose silent .NET OTLP HTTP export failures caused by synchronous HttpClient.Send calls hitting async-only DelegatingHandlers, and fix them cleanly.

You configure `OtlpExportProtocol.HttpProtobuf` in a .NET service, wire up `IHttpClientFactory` (perhaps with `AddExtendedHttpClientLogging()`, `ConfigureHttpClientDefaults()`, or a custom authentication `DelegatingHandler`), emit traces or metrics, and open your observability backend. Nothing arrives.

Even worse, your application logs show zero errors, and `TracerProvider.ForceFlush()` returns `true`. Or your OpenTelemetry Collector rejects every request with `401 Unauthorized` even though your `DelegatingHandler.SendAsync()` method clearly attaches the authentication header.

This happens because `OpenTelemetry.Exporter.OpenTelemetryProtocol` sends HTTP/1.1 OTLP payloads **synchronously** through `HttpClient.Send()` on modern .NET runtimes instead of `HttpClient.SendAsync()`. Any `DelegatingHandler`, `IHttpClientAsyncLogger`, or custom `HttpMessageHandler` in the pipeline that only supports asynchronous execution either throws `NotSupportedException` (silently swallowed away from `ILogger`) or is bypassed completely without warning.

## Why OTLP HTTP Export Calls Synchronous HttpClient.Send()

In OpenTelemetry .NET, `BaseExporter<T>.Export(...)` runs on a synchronous execution path. Blocking a thread with `SendAsync(...).GetAwaiter().GetResult()` inside an exporter risks thread-pool starvation under load, so the OTLP HTTP client uses the synchronous `HttpClient.Send()` API wherever the runtime and transport allow it.

In [OpenTelemetry.Exporter.OpenTelemetryProtocol `core-1.21.0`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Implementation/ExportClient/OtlpExportClient.cs#L295-L304), `OtlpExportClient.SendHttpRequest` branches by target framework, protocol, and OS platform:

```csharp
private HttpResponseMessage SendHttpRequest(HttpRequestMessage request, CancellationToken cancellationToken) =>
#if NET
    // Note: SendAsync must be used with HTTP/2 because synchronous send is
    // not supported.
    this.RequireHttp2 || !SynchronousSendSupportedByCurrentPlatform
        ? this.HttpClient.SendAsync(request, this.CompletionOption, cancellationToken).GetAwaiter().GetResult()
        : this.HttpClient.Send(request, this.CompletionOption, cancellationToken);
#else
    this.HttpClient.SendAsync(request, this.CompletionOption, cancellationToken).GetAwaiter().GetResult();
#endif
```

Here, `SynchronousSendSupportedByCurrentPlatform` is `true` on Linux, macOS, and Windows server runtimes, and `false` only on Android, iOS, tvOS, and browser WebAssembly (`OperatingSystem.IsBrowser()`).

### Automatic IHttpClientFactory Integration Pulls In Global Handlers

You do not need to set `OtlpExporterOptions.HttpClientFactory` yourself to hit this problem. In [`OtlpExporterOptionsExtensions.TryEnableIHttpClientFactoryIntegration`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptionsExtensions.cs#L167-L241), whenever all of the following are true:

- `Protocol == OtlpExportProtocol.HttpProtobuf`
- `OtlpExporterOptions.HttpClientFactory` is still at its default value
- Custom mTLS/CA certificates (`MtlsOptions`) are not enabled
- The app is not running in browser WebAssembly
- `Microsoft.Extensions.Http` (`IHttpClientFactory`) is registered in DI

the exporter automatically resolves a named `HttpClient` from `IHttpClientFactory` using one of three names defined in `OtlpExporterHttpClientNames`:

- `OtlpTraceExporter`
- `OtlpMetricExporter`
- `OtlpLogExporter`

That means any global `services.ConfigureHttpClientDefaults(...)` registration - including `services.AddExtendedHttpClientLogging()` from `Microsoft.Extensions.Http.Diagnostics`, as reported in [opentelemetry-dotnet#7299](https://github.com/open-telemetry/opentelemetry-dotnet/issues/7299) - silently attaches its handlers to all three OTLP exporters.

```mermaid
flowchart TD
    A["Exporter initializes HttpClient"] --> B{"IHttpClientFactory in DI and HttpProtobuf?"}
    B -->|Yes| C["CreateClient('OtlpTraceExporter')"]
    B -->|No| D["DefaultHttpClientFactory (raw HttpClient)"]
    C --> E["Global ConfigureHttpClientDefaults + named handlers"]
    D --> F["OtlpTraceExporter.Export() with SuppressInstrumentationScope"]
    E --> F
    F --> G["OtlpExportClient.SendHttpRequest()"]
    G --> H{"NET TFM, HTTP/1.1, and server OS?"}
    H -->|Yes| I["HttpClient.Send() (Synchronous)"]
    H -->|No| J["HttpClient.SendAsync().GetAwaiter().GetResult()"]
    I --> K["Async-only DelegatingHandler: SendAsync bypassed (401 or missing logic)"]
    I --> L["HttpClientLoggerHandler (Extended Logging): throws NotSupportedException"]
    I --> M["Async-only HttpMessageHandler mock: throws NotSupportedException"]
```

### Why Upgrades Suddenly Trigger This Bug

Because the synchronous `HttpClient.Send()` branch (`#if NET` in `1.10.0+`, `#if NET6_0_OR_GREATER` in `1.9.0`) depends on which target framework asset NuGet selects from `OpenTelemetry.Exporter.OpenTelemetryProtocol`, upgrading your runtime or exporter package can flip exports from `SendAsync()` to `Send()` overnight:

| Package Version | Package TFMs Using Synchronous `Send()` | Fallback TFMs (Uses `SendAsync()`) | Typical Surprise Upgrade Path |
| --- | --- | --- | --- |
| `1.9.0` | `net6.0`, `net8.0` | `netstandard2.1`, `netstandard2.0`, `net462` | Migrating from `.NET Framework 4.8` to `.NET 6/8` |
| `1.10.0` to `1.20.1` | `net8.0`, `net9.0`, `net10.0` (in later `1.x`) | `netstandard2.1`, `netstandard2.0`, `net462` | Upgrading a `net6.0` app to `net8.0` or `net10.0` |
| `1.21.0` | `net10.0`, `net11.0` (`net8.0`/`net9.0` dropped in `#6899`) | `netstandard2.1`, `netstandard2.0`, `net462` | Upgrading a `net8.0` app on `1.21.0` (using `netstandard2.1`) to `net10.0` |

A custom `DelegatingHandler` that worked for years on `.NET Framework`, or even on `.NET 8` when falling back to `netstandard2.1`, will suddenly stop executing or throw once the app resolves a modern `.NET` exporter assembly.

## Three Failure Modes When HttpClient.Send() Hits Async-Only Handlers

Not all async-only HTTP handlers fail the same way in .NET. Checking [`System.Net.Http.DelegatingHandler`](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Net.Http/src/System/Net/Http/DelegatingHandler.cs#L45-L51), [`System.Net.Http.HttpMessageHandler`](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Net.Http/src/System/Net/Http/HttpMessageHandler.cs#L22-L25), and [`Microsoft.Extensions.Http.Diagnostics`](https://github.com/dotnet/extensions/blob/main/src/Libraries/Microsoft.Extensions.Http.Diagnostics/Logging/Internal/HttpClientLogger.cs#L127-L134) reveals three distinct behaviors:

| Handler Type | What Happens on `HttpClient.Send()` | Hits Collector? | `EventSource` Signal (`1.21.0` / `< 1.18.0`) |
| --- | --- | --- | --- |
| Custom `DelegatingHandler` overriding only `SendAsync()` (or legacy Polly v7 `PolicyHttpMessageHandler`) | Base `DelegatingHandler.Send()` forwards directly to `_innerHandler.Send()`, **silently skipping** `SendAsync()` | Yes, without your headers or handler logic | Event ID `17` (`HttpRequestFailed`, e.g., `401 Unauthorized`) in `1.11.0+` if auth header was skipped, or no error at all (`< 1.11.0` or non-auth handlers) |
| Async-only `DelegatingHandler` or `IHttpClientAsyncLogger` rejecting sync calls (e.g., `AddExtendedHttpClientLogging()`) | Throws `NotSupportedException: Synchronous logging is not supported` before sending | No (0 requests sent) | Event ID `2` (`FailedToReachCollector`) in `1.18.0+`, or Event ID `12` (`TrySubmitRequestException`) in `< 1.18.0` |
| Custom `HttpMessageHandler` overriding only `SendAsync()` (common in unit/integration test mocks) | Base `HttpMessageHandler.Send()` throws `NotSupportedException: The synchronous method is not supported by '...'` | No (0 requests sent) | Event ID `2` (`FailedToReachCollector`) in `1.18.0+`, or Event ID `12` (`TrySubmitRequestException`) in `< 1.18.0` |

Note on `Microsoft.Extensions.Http.Resilience` (`AddStandardResilienceHandler()`): versions earlier than `8.8.0` did not override `ResilienceHandler.Send()`, so Polly v8 policies were silently skipped on synchronous calls. Starting with PR [dotnet/extensions#5333](https://github.com/dotnet/extensions/pull/5333) (`8.8.0+`), `ResilienceHandler.Send()` executes the Polly pipeline synchronously via `ResiliencePipeline.Execute()`. Even on `8.8.0+`, attaching global resilience handlers to OTLP clients stacks Polly retries and timeouts on top of the exporter's own deadline handling, which can stall `BatchExportProcessor` threads during backend outages.

```mermaid
sequenceDiagram
    participant Exp as OtlpHttpExportClient
    participant Pipe as Handler Pipeline
    participant Col as OTLP Receiver

    Note over Exp,Col: Case 1 - AddExtendedHttpClientLogging()
    Exp->>Pipe: HttpClient.Send(POST /v1/traces)
    Pipe-->>Exp: Throws NotSupportedException (Synchronous logging is not supported)
    Note right of Exp: Caught internally, EventSource only (0 ILogger errors)

    Note over Exp,Col: Case 2 - Custom DelegatingHandler (SendAsync only)
    Exp->>Pipe: HttpClient.Send(POST /v1/traces)
    Pipe->>Col: Base DelegatingHandler.Send() skips SendAsync (no auth header)
    Col-->>Pipe: 401 Unauthorized
    Pipe-->>Exp: 401 Unauthorized (EventId 17 HttpRequestFailed)

    Note over Exp,Col: Case 3 - Fixed handler (Send + SendAsync) or OtlpExporterOptions.Headers
    Exp->>Pipe: HttpClient.Send(POST /v1/traces)
    Pipe->>Col: POST /v1/traces (x-oneuptime-token present)
    Col-->>Pipe: 200 OK
    Pipe-->>Exp: ExportResult.Success (EventId 21 ExportSuccess)
```

## Live Reproduction of the Failure

You can reproduce all three failure modes locally in a single console project with an in-process `HttpListener` acting as an OTLP receiver that requires an `x-oneuptime-token` header.

> The outputs below were captured live on `.NET 6.0.201` using `OpenTelemetry.Exporter.OpenTelemetryProtocol 1.9.0` (which targets `net6.0` and compiles the synchronous `HttpClient.Send()` path) and `Microsoft.Extensions.Http.Diagnostics 8.10.0`. On `.NET 10` / `.NET 11` with `OpenTelemetry.Exporter.OpenTelemetryProtocol 1.21.0`, `OtlpExportClient.SendHttpRequest` executes the exact same synchronous `HttpClient.Send()` path; the only difference in the diagnostic log is that `1.18.0+` catches the exception inside `OtlpHttpExportClient.SendExportRequest` (Event ID `2`, `FailedToReachCollector`) instead of `OtlpExporterTransmissionHandler.TrySubmitRequest` (Event ID `12`, `TrySubmitRequestException`).

```csharp
using System.Diagnostics;
using System.Net;
using Microsoft.Extensions.Compliance.Redaction;
using Microsoft.Extensions.DependencyInjection;
using OpenTelemetry;
using OpenTelemetry.Exporter;
using OpenTelemetry.Trace;

// Scenario 1: Global AddExtendedHttpClientLogging() (issue #7299)
var services = new ServiceCollection();
services.AddLogging();
// Required by HttpRouteParser in bare ServiceCollection repros (or call services.AddRedaction())
services.AddSingleton<IRedactorProvider>(NullRedactorProvider.Instance);
services.AddHttpClient();
services.AddExtendedHttpClientLogging(); // calls ConfigureHttpClientDefaults()

services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource("repro")
        .AddOtlpExporter(options =>
        {
            options.Protocol = OtlpExportProtocol.HttpProtobuf;
            options.Endpoint = new Uri("http://127.0.0.1:4318/v1/traces");
            options.Headers = "x-oneuptime-token=demo-token";
            options.ExportProcessorType = ExportProcessorType.Simple;
        }));

using var sp = services.BuildServiceProvider();
var tracerProvider = sp.GetRequiredService<TracerProvider>();
using var source = new ActivitySource("repro");
using (source.StartActivity("checkout.process")) { }
tracerProvider.ForceFlush(5000);

// Scenario 2 handler: Async-only DelegatingHandler (SendAsync is NEVER called by HttpClient.Send())
sealed class AsyncOnlyTokenHandler : DelegatingHandler
{
    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        request.Headers.TryAddWithoutValidation("x-oneuptime-token", "demo-token");
        return base.SendAsync(request, cancellationToken);
    }
}

// Scenario 3 handler: Async-only HttpMessageHandler mock (inherits HttpMessageHandler.Send() which throws)
sealed class AsyncOnlyMockHandler : HttpMessageHandler
{
    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
        => Task.FromResult(new HttpResponseMessage(HttpStatusCode.OK));
}
```

### Observed Output Across the Three Failure Modes

**Scenario 1 - Global `AddExtendedHttpClientLogging()` (issue `#7299`):** zero requests reach the receiver, `ForceFlush` returns `True`, nothing is written to `ILogger`, and the internal `EventSource` records:

```text
[RESULT] ForceFlush=True | Receiver hits=0 (200=0, 401=0)
[EVENTS] Captured 1 OpenTelemetry-Exporter-OpenTelemetryProtocol event(s):
  - [EventId=12 TrySubmitRequestException Error] Unknown error in TrySubmitRequest method. Message: 'System.NotSupportedException: Synchronous logging is not supported
   at Microsoft.Extensions.Http.Logging.HttpClientLogger.LogRequestStart(HttpRequestMessage request)
   at Microsoft.Extensions.Http.Logging.HttpClientLoggerHandler.Send(HttpRequestMessage request, CancellationToken cancellationToken)
   at System.Net.Http.DelegatingHandler.Send(HttpRequestMessage request, CancellationToken cancellationToken)
   at System.Net.Http.HttpMessageInvoker.Send(HttpRequestMessage request, CancellationToken cancellationToken)
   at System.Net.Http.HttpClient.Send(HttpRequestMessage request, HttpCompletionOption completionOption, CancellationToken cancellationToken)
   at System.Net.Http.HttpClient.Send(HttpRequestMessage request, CancellationToken cancellationToken)
   at OpenTelemetry.Exporter.OpenTelemetryProtocol.Implementation.ExportClient.BaseOtlpHttpExportClient`1.SendHttpRequest(HttpRequestMessage request, CancellationToken cancellationToken)
   at OpenTelemetry.Exporter.OpenTelemetryProtocol.Implementation.ExportClient.BaseOtlpHttpExportClient`1.SendExportRequest(TRequest request, DateTime deadlineUtc, CancellationToken cancellationToken)
   at OpenTelemetry.Exporter.OpenTelemetryProtocol.Implementation.Transmission.OtlpExporterTransmissionHandler`1.TrySubmitRequest(TRequest request)'
```

**Scenario 2 - Async-only `DelegatingHandler` attached to `"OtlpTraceExporter"`:** `AsyncOnlyTokenHandler.SendAsync()` never executes, and the request hits the receiver without the auth header (on `1.9.0`, `401` also emits zero `EventSource` errors; `1.11.0+` emits Event ID `17`, `HttpRequestFailed`):

```text
[RECEIVER] POST /v1/traces -> 401 Unauthorized (bytes=269, token=<missing>)
[RESULT] ForceFlush=True | Receiver hits=1 (200=0, 401=1)
```

**Scenario 3 - Async-only `HttpMessageHandler` passed through `OtlpExporterOptions.HttpClientFactory`:** zero requests reach `SendAsync()`, and `HttpMessageHandler.Send()` throws:

```text
[RESULT] ForceFlush=True | Receiver hits=0 (200=0, 401=0)
[EVENTS] Captured 1 OpenTelemetry-Exporter-OpenTelemetryProtocol event(s):
  - [EventId=12 TrySubmitRequestException Error] Unknown error in TrySubmitRequest method. Message: 'System.NotSupportedException: The synchronous method is not supported by 'AsyncOnlyMockHandler'. If you're using a custom 'HttpMessageHandler' and wish to use synchronous HTTP methods, you must override its 'Send' virtual method.
   at System.Net.Http.HttpMessageHandler.Send(HttpRequestMessage request, CancellationToken cancellationToken)
   at System.Net.Http.HttpMessageInvoker.Send(HttpRequestMessage request, CancellationToken cancellationToken)
   at System.Net.Http.HttpClient.Send(HttpRequestMessage request, HttpCompletionOption completionOption, CancellationToken cancellationToken)
   ...
```

## Why Errors Disappear and How to Diagnose Them

### Why ILogger Stays Silent (and What Changed in 1.18.0 and 1.20.0)

OpenTelemetry .NET intentionally does **not** log exporter failures through `Microsoft.Extensions.Logging.ILogger`. As maintainers noted on [issue #7299](https://github.com/open-telemetry/opentelemetry-dotnet/issues/7299), if the OTLP log exporter is failing, emitting an `ILogger` error about that failure feeds straight back into the failing log exporter and creates a failure spiral.

Instead, every OTLP exporter failure goes to the `OpenTelemetry-Exporter-OpenTelemetryProtocol` `EventSource`:

- **Before `1.18.0` (`1.9.0` through `1.17.0`):** `OtlpHttpExportClient.SendExportRequest` (called `BaseOtlpHttpExportClient<TRequest>.SendExportRequest` in `1.9.0`/`1.10.0`) lacked a catch-all `catch (Exception)` block (it caught only `HttpRequestException` in `1.9.0` through `1.16.0`, plus timeout and unexpected cancellation exceptions starting in `1.17.0`), so `NotSupportedException` escaped to `OtlpExporterTransmissionHandler.TrySubmitRequest` and logged **Event ID `12` (`TrySubmitRequestException`)**.
- **`1.18.0` to `1.21.0` (PR [#7597](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7597)):** `OtlpHttpExportClient.SendExportRequest` added a catch-all `catch (Exception ex)` block that logs **Event ID `2` (`FailedToReachCollector`)** and returns a failed `ExportClientHttpResponse` so the persistent-storage retry thread does not terminate.
- **Bypassed auth handlers returning `401` or `403`:** Starting in `1.11.0`, `OtlpHttpExportClient` logs **Event ID `17` (`HttpRequestFailed`)** with the HTTP status code, adding the response body in `1.14.0+` and capping the logged response body at 4 KiB in `1.20.1+`.

In addition, starting in `1.20.0` (PR [#7743](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7743), fixed for `OpenTelemetryLoggerOptions.AddOtlpExporter` in `1.20.1` [#7959](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7959)), OTLP registration adds default `Warning` logging filters for all three named HTTP client categories in `OtlpServiceCollectionExtensions`. Because `Microsoft.Extensions.Http` reports routine requests and `HttpRequestException` messages at `Information`, those framework HTTP client logs are also hidden unless you explicitly raise the specific categories in `appsettings.json`:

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

A broader rule like `"System.Net.Http.HttpClient": "Information"` does not override the more specific `Warning` rules added by the exporter.

### Turn On OpenTelemetry Self-Diagnostics Without Code Changes

Starting in `OpenTelemetry 1.20.0` (and auto-bound from `OpenTelemetry:SelfDiagnostics` in `1.21.0`), you can stream all `OpenTelemetry-*` `EventSource` events directly to stderr or rolling log files using environment variables documented in the [OpenTelemetry .NET troubleshooting guide](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/docs/troubleshooting/README.md):

```bash
# Stream internal SDK and OTLP exporter errors to stderr (OpenTelemetry 1.20.0+)
export OTEL_DOTNET_SELF_DIAGNOSTICS_SINKS=stderr
export OTEL_LOG_LEVEL=debug

# Or write rolling diagnostic files to a directory
export OTEL_DOTNET_SELF_DIAGNOSTICS_LOG_DIRECTORY=./otel-logs
```

On older SDK releases (`< 1.20.0`), drop a legacy `OTEL_DIAGNOSTICS.json` file in the current working directory (note that this mechanism is superseded by `SelfDiagnosticsOptions` in `1.20.0+`):

```json
{
  "LogDirectory": ".",
  "FileSize": 1024,
  "LogLevel": "Warning"
}
```

To inspect a running production process without restarting or modifying config, attach `dotnet-trace` directly to the exporter `EventSource`:

```bash
dotnet-trace collect --process-id <PID> \
  --providers "OpenTelemetry-Exporter-OpenTelemetryProtocol:0:4"
```

### Catch Regressions Automatically in CI With an EventListener

Because a single line like `services.AddExtendedHttpClientLogging()` added later in `Program.cs` can break OTLP export silently, add a lightweight `EventListener` to your integration test suite:

```csharp
using System.Collections.Concurrent;
using System.Diagnostics.Tracing;

public sealed class OtlpDiagnosticsListener : EventListener
{
    public ConcurrentQueue<string> Errors { get; } = new();

    protected override void OnEventSourceCreated(EventSource eventSource)
    {
        if (eventSource.Name == "OpenTelemetry-Exporter-OpenTelemetryProtocol")
        {
            EnableEvents(eventSource, EventLevel.Warning);
        }
    }

    protected override void OnEventWritten(EventWrittenEventArgs eventData)
    {
        if (eventData.Level <= EventLevel.Error)
        {
            var payload = eventData.Payload is not null
                ? string.Join(" | ", eventData.Payload)
                : string.Empty;
            Errors.Enqueue($"[EventId={eventData.EventId} {eventData.EventName}] {payload}");
        }
    }
}
```

Assert `Assert.Empty(listener.Errors)` after flushing your `TracerProvider` in a smoke test against a local loopback server. That catches any incompatible `DelegatingHandler` before it reaches production.

```mermaid
flowchart LR
    A["Telemetry missing at backend"] --> B["Set OTEL_DOTNET_SELF_DIAGNOSTICS_SINKS=stderr and OTEL_LOG_LEVEL=info"]
    B --> C{"Which EventId appears?"}
    C -->|"EventId 2 or 12 (NotSupportedException)"| D["Check stack trace: HttpClientLoggerHandler or custom HttpMessageHandler"]
    C -->|"EventId 17 (HTTP 401/403)"| E["Async-only auth DelegatingHandler bypassed; check Send() or Headers"]
    C -->|"EventId 21 (ExportSuccess)"| F["Export succeeded; check Collector pipeline or backend ingestion key"]
    D --> G["Opt OTLP clients out of global handlers OR implement Send()"]
    E --> H["Move static tokens to OtlpExporterOptions.Headers OR override Send()"]
```

## Clean Fixes for Each Scenario

### Fix 1: Use OtlpExporterOptions.Headers for Static Auth Tokens

If your custom `DelegatingHandler` exists only to inject a static ingestion key or API token (such as OneUptime's `x-oneuptime-token` header), remove the `DelegatingHandler` completely. `OtlpExporterOptions.Headers` (or the `OTEL_EXPORTER_OTLP_HEADERS` environment variable) adds those headers directly inside `OtlpExportClient.CreateHttpRequest`, works identically for both `HttpProtobuf` and `Grpc`, and never depends on `IHttpClientFactory` handler pipelines.

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="https://oneuptime.com/otlp"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_HEADERS="x-oneuptime-token=YOUR_INGESTION_KEY"
export OTEL_SERVICE_NAME="checkout-api"
```

Or in C# with `OpenTelemetry.Extensions.Hosting` (choose **either** `UseOtlpExporter` **or** per-signal `AddOtlpExporter`, never both on the same `IServiceCollection` - see [Fix NotSupportedException Mixing UseOtlpExporter and AddOtlpExporter in .NET](https://oneuptime.com/blog/post/2026-12-03-fix-dotnet-useotlpexporter-addotlpexporter-notsupportedexception/view)):

```csharp
using OpenTelemetry.Exporter;

// Option 1: All signals with UseOtlpExporter
// Reads x-oneuptime-token from OTEL_EXPORTER_OTLP_HEADERS (or services.Configure<OtlpExporterOptions> in 1.18.0+)
builder.Services.AddOpenTelemetry()
    .UseOtlpExporter(OtlpExportProtocol.HttpProtobuf, new Uri("https://oneuptime.com/otlp"));
```

```csharp
using OpenTelemetry.Exporter;

// Option 2: Per-signal registration with AddOtlpExporter
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource("checkout-api")
        .AddOtlpExporter(options =>
        {
            options.Protocol = OtlpExportProtocol.HttpProtobuf;
            options.Endpoint = new Uri("https://oneuptime.com/otlp/v1/traces");
            options.Headers = $"x-oneuptime-token={builder.Configuration["OneUptime:IngestionKey"]}";
        }));
```

### Fix 2: Separate OTLP Named HttpClients From Global ConfigureHttpClientDefaults Handlers

When your application legitimately wants `AddExtendedHttpClientLogging()` or global resilience policies for business HTTP calls, you have three clean ways to isolate the OTLP exporter:

**Option A - Opt all three OTLP named clients out of extended logging:**

In `Microsoft.Extensions.Http`, `ConfigureHttpClientDefaults(...)` (which `AddExtendedHttpClientLogging()` calls internally) inserts default `IConfigureOptions<HttpClientFactoryOptions>` descriptors ahead of named client registrations, so named client overrides always run afterwards and win. Calling `.RemoveAllLoggers()` on the three OTLP named clients strips the async-only `HttpClientLogger` cleanly (keeping it after `AddExtendedHttpClientLogging()` also protects against any library that calls `services.ConfigureAll<HttpClientFactoryOptions>(...)` directly):

```csharp
builder.Services.AddHttpClient();
builder.Services.AddExtendedHttpClientLogging();

string[] otlpClientNames =
[
    "OtlpTraceExporter",
    "OtlpMetricExporter",
    "OtlpLogExporter",
];

foreach (var clientName in otlpClientNames)
{
    builder.Services.AddHttpClient(clientName)
        .RemoveAllLoggers()
        // Optional: restore the sync-compatible default LoggingHttpMessageHandler if needed
        // .AddDefaultLogger()
        // Match the exporter's built-in redirect protection (1.20.1+)
        .ConfigurePrimaryHttpMessageHandler(() => new HttpClientHandler
        {
            AllowAutoRedirect = false,
        });
}
```

Configuring `AllowAutoRedirect = false` on named OTLP clients matches the built-in `DefaultHttpClientFactory` security behavior introduced in `1.20.1` (PR [#7958](https://github.com/open-telemetry/opentelemetry-dotnet/pull/7958)), preventing credentials like `x-oneuptime-token` from being forwarded if an endpoint unexpectedly returns a `3xx` redirect.

**Option B - Scope `AddExtendedHttpClientLogging()` per client instead of globally:**

```csharp
// Apply extended logging only to async application clients
builder.Services.AddHttpClient("payments-api")
    .AddExtendedHttpClientLogging();
```

**Option C - Bypass `IHttpClientFactory` with a dedicated `OtlpExporterOptions.HttpClientFactory`:**

Setting `options.HttpClientFactory` explicitly causes `TryEnableIHttpClientFactoryIntegration` to leave your factory untouched, isolating OTLP exports from every global `ConfigureHttpClientDefaults` handler (including both extended logging and global resilience pipelines):

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource("checkout-api")
        .AddOtlpExporter(options =>
        {
            options.Protocol = OtlpExportProtocol.HttpProtobuf;
            options.Endpoint = new Uri("https://oneuptime.com/otlp/v1/traces");
            options.Headers = $"x-oneuptime-token={builder.Configuration["OneUptime:IngestionKey"]}";
            options.HttpClientFactory = () => new HttpClient(new SocketsHttpHandler
            {
                AllowAutoRedirect = false,
                PooledConnectionLifetime = TimeSpan.FromMinutes(5),
            })
            {
                Timeout = TimeSpan.FromMilliseconds(options.TimeoutMilliseconds),
                // MaxResponseSizeBytes requires 1.18.0+ (defaults to 4 MiB); use 4 * 1024 * 1024 on older 1.x
                MaxResponseContentBufferSize = options.MaxResponseSizeBytes,
            };
        }));
```

### Fix 3: Implement Both Send() and SendAsync() on Dynamic Auth DelegatingHandlers

If you genuinely need a `DelegatingHandler` on OTLP exports - for example, rotating short-lived OAuth2 / Entra ID tokens or signing each payload - the [official OTLP Exporter README](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#configure-httpclient) states that custom `DelegatingHandler` implementations on .NET 5+ must override **both** `Send()` and `SendAsync()`.

To keep synchronous `Send()` safe and fast, read a pre-cached token on the hot path and only fall back to a thread-safe refresh (with `ConfigureAwait(false)`) when the cached token is missing or near expiry:

```csharp
using System.Net.Http.Headers;

public sealed class OtlpBearerTokenHandler : DelegatingHandler
{
    private readonly ITokenCache _tokenCache;

    public OtlpBearerTokenHandler(ITokenCache tokenCache)
    {
        _tokenCache = tokenCache;
    }

    protected override HttpResponseMessage Send(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        // Fast path: non-blocking read from memory cache.
        // Fallback: safe on BatchExportProcessor's background thread (no SynchronizationContext).
        var token = _tokenCache.TryGetValidToken(out var cached)
            ? cached
            : _tokenCache.RefreshTokenAsync(cancellationToken).ConfigureAwait(false).GetAwaiter().GetResult();

        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
        return base.Send(request, cancellationToken);
    }

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        var token = _tokenCache.TryGetValidToken(out var cached)
            ? cached
            : await _tokenCache.RefreshTokenAsync(cancellationToken).ConfigureAwait(false);

        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
        return await base.SendAsync(request, cancellationToken).ConfigureAwait(false);
    }
}
```

If you write unit or integration tests with a custom mock subclass of `HttpMessageHandler`, override `Send()` there as well so tests execute the same synchronous path used in production.

### Guard Token-Refresh Traffic With SuppressInstrumentationScope

When you also instrument outbound HTTP calls with `AddHttpClientInstrumentation()` (see [How to Instrument HttpClient Calls with OpenTelemetry in .NET](https://oneuptime.com/blog/post/2026-02-06-instrument-httpclient-opentelemetry-dotnet/view)), you might worry that OTLP HTTP exports will generate spans for themselves in an infinite loop.

Inside `OpenTelemetry.Exporter.OpenTelemetryProtocol`, `OtlpTraceExporter.Export`, `OtlpMetricExporter.Export`, and `OtlpLogExporter.Export` all wrap the entire export call in `using var scope = SuppressInstrumentationScope.Begin();`. Because `SuppressInstrumentationScope` stores its state in an `AsyncLocal` slot, both the OTLP POST itself and any inline HTTP call executed synchronously on the export thread are automatically suppressed.

However, if you refresh OTLP authentication tokens on a **separate background timer or `IHostedService`** using an instrumented `HttpClient`, that background thread runs outside `Export()`'s `ExecutionContext`. Wrap that token-refresh HTTP call in `SuppressInstrumentationScope.Begin()` so export auth traffic does not flood your trace backend or create feedback loops when your OTLP collector is unreachable:

```csharp
using OpenTelemetry;

public async Task<string> RefreshTokenAsync(CancellationToken cancellationToken)
{
    using var scope = SuppressInstrumentationScope.Begin();

    using var response = await _authHttpClient
        .PostAsync("https://auth.example.com/oauth/token", _tokenRequestContent, cancellationToken)
        .ConfigureAwait(false);

    response.EnsureSuccessStatusCode();
    return await ParseAccessTokenAsync(response, cancellationToken).ConfigureAwait(false);
}
```

### Decision Matrix: Picking the Right Fix

| Use Case | Recommended Fix | Handles Global `ConfigureHttpClientDefaults`? | Works for Both HTTP and gRPC? |
| --- | --- | --- | --- |
| Static API key / `x-oneuptime-token` | `OtlpExporterOptions.Headers` or `OTEL_EXPORTER_OTLP_HEADERS` | Combine with Fix 2 if global extended logging is enabled | Yes |
| Global `AddExtendedHttpClientLogging()` in app | `.RemoveAllLoggers()` on all 3 OTLP named clients, or scope extended logging per client | Yes | N/A (HTTP-only integration) |
| Global resilience/auth handlers in `ConfigureHttpClientDefaults` | Dedicated `OtlpExporterOptions.HttpClientFactory` with `SocketsHttpHandler` | Yes (bypasses `IHttpClientFactory`) | N/A (HTTP-only) |
| Dynamic OAuth2 bearer token / request signing | Custom `DelegatingHandler` implementing both `Send()` and `SendAsync()` + cached fast path + `SuppressInstrumentationScope` on background refresh | Yes (when registered on OTLP named clients) | No (`DelegatingHandler` is HTTP-only) |

## Verify Your Fix End-to-End

After applying your fix, verify three things against a local receiver or your [OneUptime OTLP endpoint](https://oneuptime.com/docs/telemetry/open-telemetry) (`https://oneuptime.com/otlp`):

1. **The synchronous path runs and attaches required headers.** In our live verification run after implementing `Send()` on `SyncAndAsyncTokenHandler`, opting out `OtlpTraceExporter` with `.RemoveAllLoggers()`, and switching to a dedicated `HttpClientFactory`, every run succeeded with zero exporter errors:

```text
================ FIX 1: DelegatingHandler implementing both Send() and SendAsync() ================
  [SyncAndAsyncTokenHandler] Send called!
  [RECEIVER] POST /v1/traces -> 200 OK (bytes=269, token=present)
  [RESULT] ForceFlush=True | Receiver hits=1 (200=1, 401=0)
  [EVENTS] Captured 0 OpenTelemetry-Exporter-OpenTelemetryProtocol event(s):

================ FIX 2: Global AddExtendedHttpClientLogging() + RemoveAllLoggers() on OtlpTraceExporter ================
  [RECEIVER] POST /v1/traces -> 200 OK (bytes=269, token=present)
  [RESULT] ForceFlush=True | Receiver hits=1 (200=1, 401=0)
  [EVENTS] Captured 0 OpenTelemetry-Exporter-OpenTelemetryProtocol event(s):

================ FIX 3: Global AddExtendedHttpClientLogging() + dedicated OtlpExporterOptions.HttpClientFactory ================
  [RECEIVER] POST /v1/traces -> 200 OK (bytes=269, token=present)
  [RESULT] ForceFlush=True | Receiver hits=1 (200=1, 401=0)
  [EVENTS] Captured 0 OpenTelemetry-Exporter-OpenTelemetryProtocol event(s):
```

2. **No recursive HTTP spans are created.** With `AddHttpClientInstrumentation()` active alongside the OTLP exporter, only the application span (`checkout.process`) is recorded while the OTLP POST returns `200 OK`:

```text
================ FIX 4: Verify SuppressInstrumentationScope prevents export trace loops ================
  [PROCESSOR] Activity ended: checkout.process (Source=otlp4.demo)
  [RECEIVER] POST /v1/traces -> 200 OK (bytes=269, token=present)
  [RESULT] ForceFlush=True | Receiver hits=1 (200=1, 401=0)
  [EVENTS] Captured 0 OpenTelemetry-Exporter-OpenTelemetryProtocol event(s):
```

3. **Self-diagnostics confirms delivery.** Run briefly with `OTEL_DOTNET_SELF_DIAGNOSTICS_SINKS=stderr` and `OTEL_LOG_LEVEL=info` (on `OpenTelemetry 1.20.0+`) to confirm Event ID `21` (`ExportSuccess`) appears and zero `FailedToReachCollector` (`2`), `TrySubmitRequestException` (`12`), or `HttpRequestFailed` (`17`) events are logged. When exporting directly to OneUptime, you should see traces, metrics, and logs appear under your project's Telemetry view within a few seconds using `https://oneuptime.com/otlp` and your `x-oneuptime-token` ingestion key.

## Summary

- On modern .NET server runtimes (`#if NET`), `OtlpExportClient.SendHttpRequest` exports `http/protobuf` telemetry synchronously through `HttpClient.Send()`.
- When `IHttpClientFactory` is registered in DI, the OTLP exporter automatically binds to named clients (`OtlpTraceExporter`, `OtlpMetricExporter`, `OtlpLogExporter`), inheriting any global `ConfigureHttpClientDefaults` handlers such as `AddExtendedHttpClientLogging()`.
- Async-only handlers fail in three ways: custom `DelegatingHandler`s silently skip `SendAsync()`, async-only loggers like `HttpClientLoggerHandler` throw `NotSupportedException("Synchronous logging is not supported")`, and async-only `HttpMessageHandler` mocks throw `NotSupportedException` from the base class.
- Always check the `OpenTelemetry-Exporter-OpenTelemetryProtocol` `EventSource` via `OTEL_DOTNET_SELF_DIAGNOSTICS_SINKS=stderr` (or an `EventListener` in CI) because export errors intentionally stay out of `ILogger`.
- Prefer `OtlpExporterOptions.Headers` for static headers like `x-oneuptime-token`, isolate the three OTLP named clients from incompatible global `IHttpClientFactory` defaults, override both `Send()` and `SendAsync()` when dynamic handlers are required, and keep background token-refresh calls wrapped in `SuppressInstrumentationScope.Begin()`.
