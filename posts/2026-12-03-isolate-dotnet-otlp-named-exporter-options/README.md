# How to Keep .NET OTLP Destinations from Sharing Named Exporter Options

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, .NET, C#, Observability

Description: Stop multiple .NET OTLP exporters from overwriting endpoints or leaking headers by isolating named OtlpExporterOptions per destination and signal.

## The Symptom: Missing Telemetry and Leaked Auth Headers

You wire up a .NET service to dual-export OpenTelemetry data: once to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) (`https://oneuptime.com/otlp`) with your `x-oneuptime-token` ingestion key, and once to an internal OpenTelemetry Collector inside your VPC. The service starts with zero warnings. Then you check both backends:

- OneUptime receives zero spans.
- Your internal Collector receives every span twice, and the HTTP headers on both requests include your production `x-oneuptime-token`.
- Or, after adding metrics and logs under the same destination name, traces and metrics suddenly POST to `/v1/logs` and fail with HTTP 400 protobuf decode errors.

Nothing threw an exception at startup. Both exporters silently bound to the same `OtlpExporterOptions` instance in `Microsoft.Extensions.Options`, ran every configuration delegate against it in registration order, and sent traffic to whichever `Endpoint` ran last while keeping every header set by earlier delegates.

This guide explains why this happens in `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.21.0` (`opentelemetry-dotnet` tag `core-1.21.0`), reproduces each failure mode locally against two capture listeners, and walks through the exact fixes and when to move fan-out into an OpenTelemetry Collector instead.

## Why Separate .NET OTLP Exporters Share Options

In `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.21.0`, all three signal registration helpers resolve the same CLR options class, `OpenTelemetry.Exporter.OtlpExporterOptions`:

- [`OtlpTraceExporterHelperExtensions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpTraceExporterHelperExtensions.cs#L42-L84)
- [`OtlpMetricExporterExtensions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpMetricExporterExtensions.cs#L41-L91)
- [`OtlpLogExporterHelperExtensions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpLogExporterHelperExtensions.cs#L165-L220)

`Microsoft.Extensions.Options` keys options strictly by `(Type, string name)`. It has no built-in concept of signal (traces vs. metrics vs. logs) or destination (OneUptime vs. an internal Collector). `Options.DefaultName` is `string.Empty` (`""`).

Inside `AddOtlpExporter(string? name, Action<OtlpExporterOptions>? configure)`, `core-1.21.0` takes two very different paths depending on whether `name` is `null` or non-null:

```csharp
var finalOptionsName = name ?? Options.DefaultName;

builder.ConfigureServices(services =>
{
    if (name != null && configure != null)
    {
        services.Configure(finalOptionsName, configure);
    }

    services.AddOtlpExporterTracingServices();
});
```

And when the provider builds each exporter:

```csharp
if (name == null)
{
    // Creates a fresh instance from Options.DefaultName ("") so inline
    // delegates do not mix across unnamed AddOtlpExporter(o => ...) calls
    // (see opentelemetry-dotnet#4043).
    exporterOptions = sp.GetRequiredService<IOptionsFactory<OtlpExporterOptions>>()
        .Create(finalOptionsName);
    configure?.Invoke(exporterOptions);
}
else
{
    // Returns the SINGLE cached instance for finalOptionsName after running
    // every IConfigureNamedOptions<OtlpExporterOptions> registered for that name.
    exporterOptions = sp.GetRequiredService<IOptionsMonitor<OtlpExporterOptions>>()
        .Get(finalOptionsName);
}
```

That branch explains both why some simple inline setups appear to work and why real-world DI setups still collide.

```mermaid
flowchart TD
    subgraph Shared["Collision: Reused Name or Unnamed Configure"]
        D1["Module 1: OneUptime (Endpoint=oneuptime, Headers=x-oneuptime-token, Delay=1000ms)"]
        D2["Module 2: Internal Collector (Endpoint=internal:4318, Headers not set)"]
        Pipe["IConfigureNamedOptions Pipeline (Key: OtlpExporterOptions + same name)"]
        Cached["Single Resolved Options (Endpoint=internal:4318, Headers=x-oneuptime-token, Delay=1000ms)"]
        E1["Exporter 1 (intended for OneUptime)"]
        E2["Exporter 2 (intended for Internal)"]
        Int["Internal Collector (receives 2x spans + leaked token)"]
        OU["OneUptime (receives 0 spans)"]

        D1 --> Pipe
        D2 --> Pipe
        Pipe --> Cached
        Cached --> E1
        Cached --> E2
        E1 --> Int
        E2 --> Int
        E1 -. "never called" .-> OU
    end
```

### How Each Overload Resolves Options in `core-1.21.0`

| Registration pattern | `OtlpExporterOptions` resolution | `MetricReaderOptions` / `LogRecordExportProcessorOptions` | Collision risk |
| :--- | :--- | :--- | :--- |
| `AddOtlpExporter()` + `services.Configure<OtlpExporterOptions>(...)` | `IOptionsFactory.Create("")` runs all unnamed `Configure` delegates | `IOptionsMonitor.Get("")` (shared singleton) | High: every unnamed `Configure` merges into every unnamed exporter |
| `AddOtlpExporter(o => ...)` (`name == null`) | Fresh instance via `IOptionsFactory.Create("")`, then inline `o => ...` | `IOptionsMonitor.Get("")` (shared singleton) | Medium: inline `OtlpExporterOptions` is fresh, but still inherits unnamed `Configure` and shares reader/processor options |
| `AddOtlpExporter("", o => ...)` or `Options.DefaultName` | Registers `services.Configure("", ...)` and caches in `IOptionsMonitor.Get("")` | `IOptionsMonitor.Get("")` (shared singleton) | Critical: `""` is non-null, so all calls share one cached instance |
| `AddOtlpExporter("oneuptime", o => ...)` reused across signals or destinations | Registers `services.Configure("oneuptime", ...)` and caches in `IOptionsMonitor.Get("oneuptime")` | `IOptionsMonitor.Get("oneuptime")` (shared singleton) | Critical: last `Endpoint` wins across all callers sharing `"oneuptime"` |
| `AddOtlpExporter("oneuptime-traces", ...)` unique per `(destination, signal)` | Dedicated cached instance per unique name | Dedicated cached instance per unique name | Low: isolated, as long as you guard global env vars and shared `HttpClient` |

Notice a subtle detail in [`OtlpExporterOptions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptions.cs#L163-L169): setting `options.Endpoint` in code sets `AppendSignalPathToEndpoint = false`. When using `OtlpExportProtocol.HttpProtobuf`, you must include the full signal path (`/v1/traces`, `/v1/metrics`, or `/v1/logs`). That means you cannot reuse a single named `OtlpExporterOptions` across traces, metrics, and logs when setting `Endpoint` in code or `appsettings.json`, because each signal requires a different URI path.

```mermaid
sequenceDiagram
    participant App as Startup (DI Setup)
    participant Opts as IOptionsMonitor ("oneuptime")
    participant TP as TracerProvider
    participant MP as MeterProvider
    participant LP as LoggerProvider
    participant OU as OneUptime HTTP Receiver

    App->>Opts: WithTracing: Configure("oneuptime", Endpoint=.../v1/traces, Headers=traces_tok)
    App->>Opts: WithMetrics: Configure("oneuptime", Endpoint=.../v1/metrics, Headers=metrics_tok)
    App->>Opts: WithLogging: Configure("oneuptime", Endpoint=.../v1/logs, Headers=logs_tok)
    TP->>Opts: Get("oneuptime") -> runs all 3 delegates in order
    Opts-->>TP: Cached instance: Endpoint=.../v1/logs, Headers=logs_tok
    MP->>Opts: Get("oneuptime") -> returns same cached instance
    LP->>Opts: Get("oneuptime") -> returns same cached instance
    TP->>OU: POST /otlp/v1/logs (ExportTraceServiceRequest protobuf!)
    MP->>OU: POST /otlp/v1/logs (ExportMetricsServiceRequest protobuf!)
    LP->>OU: POST /otlp/v1/logs (ExportLogsServiceRequest protobuf)
```

## Reproducing the Six Collision and Leak Modes Locally

To verify every collision path directly against `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.21.0`, we ran a small .NET console app against two local Python HTTP capture listeners:

- `http://127.0.0.1:19701` simulating OneUptime (`oneuptime`)
- `http://127.0.0.1:19702` simulating an internal Collector (`internal`)

Each listener inspects incoming POST paths, headers, and protobuf payload markers (`checkout.charge` for traces, `orders.created` for metrics, `payment_captured_log` for logs).

### Failure 1: Two Unnamed `Configure<OtlpExporterOptions>` Registrations

This happens frequently when two internal libraries or DI extension methods each configure `OtlpExporterOptions` without a name and call `AddOtlpExporter()`:

```csharp
// Registration 1 (OneUptime telemetry module)
services.Configure<OtlpExporterOptions>(o =>
{
    o.Protocol = OtlpExportProtocol.HttpProtobuf;
    o.Endpoint = new Uri("http://127.0.0.1:19701/otlp/v1/traces");
    o.Headers = "x-oneuptime-token=ou_prod_secret_9876";
    o.BatchExportProcessorOptions.ScheduledDelayMilliseconds = 1000;
});
services.AddOpenTelemetry().WithTracing(t => t
    .AddSource("Demo.Checkout")
    .AddOtlpExporter());

// Registration 2 (Internal Collector module - no auth headers required)
services.Configure<OtlpExporterOptions>(o =>
{
    o.Protocol = OtlpExportProtocol.HttpProtobuf;
    o.Endpoint = new Uri("http://127.0.0.1:19702/v1/traces");
});
services.AddOpenTelemetry().WithTracing(t => t
    .AddOtlpExporter());
```

Captured output from emitting a single `checkout.charge` span:

```text
[broken-default-configure] DefaultName Endpoint=http://127.0.0.1:19702/v1/traces Headers=x-oneuptime-token=ou_prod_secret_9876 DelayMs=1000
--- CAPTURED REQUESTS (total=2) ---
  1. [internal:19702] POST /v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_prod_secret_9876}
  2. [internal:19702] POST /v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_prod_secret_9876}
```

OneUptime received zero spans. The internal Collector received two duplicate trace batches, both leaking `x-oneuptime-token=ou_prod_secret_9876` and inheriting `ScheduledDelayMilliseconds = 1000`.

### Failure 2: Reusing a Non-Null Name Across Two Destinations

Passing the same name (such as `"otlp"` or an explicit `Options.DefaultName` / `""`) to two `AddOtlpExporter` calls produces the exact same overwrite, plus both exporters share the exact same object reference (`ReferenceEquals == True`):

```csharp
services.AddOpenTelemetry().WithTracing(t => t
    .AddSource("Demo.Checkout")
    .AddOtlpExporter("otlp", o =>
    {
        o.Protocol = OtlpExportProtocol.HttpProtobuf;
        o.Endpoint = new Uri("http://127.0.0.1:19701/otlp/v1/traces");
        o.Headers = "x-oneuptime-token=ou_prod_secret_9876";
        o.BatchExportProcessorOptions.ScheduledDelayMilliseconds = 1000;
    })
    .AddOtlpExporter("otlp", o =>
    {
        o.Protocol = OtlpExportProtocol.HttpProtobuf;
        o.Endpoint = new Uri("http://127.0.0.1:19702/v1/traces");
    }));
```

Captured output:

```text
[broken-shared-name] SameInstance=True Endpoint=http://127.0.0.1:19702/v1/traces Headers=x-oneuptime-token=ou_prod_secret_9876 DelayMs=1000
--- CAPTURED REQUESTS (total=2) ---
  1. [internal:19702] POST /v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_prod_secret_9876}
  2. [internal:19702] POST /v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_prod_secret_9876}
```

### Failure 3: Reusing One Destination Name Across Traces, Metrics, and Logs

A very natural mistake is naming the exporter after the backend (`"oneuptime"`) in `WithTracing`, `WithMetrics`, and `WithLogging`:

```csharp
services.AddOpenTelemetry()
    .WithTracing(t => t
        .AddSource("Demo.Checkout")
        .AddOtlpExporter("oneuptime", o =>
        {
            o.Protocol = OtlpExportProtocol.HttpProtobuf;
            o.Endpoint = new Uri("http://127.0.0.1:19701/otlp/v1/traces");
            o.Headers = "x-oneuptime-token=ou_traces_tok";
        }))
    .WithMetrics(m => m
        .AddMeter("Demo.Checkout.Metrics")
        .AddOtlpExporter("oneuptime", o =>
        {
            o.Protocol = OtlpExportProtocol.HttpProtobuf;
            o.Endpoint = new Uri("http://127.0.0.1:19701/otlp/v1/metrics");
            o.Headers = "x-oneuptime-token=ou_metrics_tok";
        }))
    .WithLogging(l => l
        .AddOtlpExporter("oneuptime", o =>
        {
            o.Protocol = OtlpExportProtocol.HttpProtobuf;
            o.Endpoint = new Uri("http://127.0.0.1:19701/otlp/v1/logs");
            o.Headers = "x-oneuptime-token=ou_logs_tok";
        }));
```

Captured output after emitting one span, one counter sample, and one log record (metrics flushed twice: once on `ForceFlush` and once on `Shutdown`):

```text
[broken-cross-signal] Shared 'oneuptime' Endpoint=http://127.0.0.1:19701/otlp/v1/logs Headers=x-oneuptime-token=ou_logs_tok
--- CAPTURED REQUESTS (total=4) ---
  1. [oneuptime:19701] POST /otlp/v1/logs (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_logs_tok}
  2. [oneuptime:19701] POST /otlp/v1/logs (323B) payload=[METRIC(orders.created)] headers={x-oneuptime-token=ou_logs_tok}
  3. [oneuptime:19701] POST /otlp/v1/logs (323B) payload=[METRIC(orders.created)] headers={x-oneuptime-token=ou_logs_tok}
  4. [oneuptime:19701] POST /otlp/v1/logs (330B) payload=[LOG(payment_captured_log)] headers={x-oneuptime-token=ou_logs_tok}
```

All three signals posted to `/otlp/v1/logs` with `ou_logs_tok`. A real OTLP endpoint rejects the trace and metric batches on `/v1/logs` as invalid log payloads.

### Failure 4: Three Hidden Leaks Even When Options Look Separate

Even after you separate `OtlpExporterOptions` names, `core-1.21.0` has three secondary sharing paths that catch teams off guard:

1. **Global `OTEL_EXPORTER_OTLP_*` environment variables seed every named option.** Inside [`DelegatingOptionsFactory.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/Shared/Options/DelegatingOptionsFactory.cs#L17-L23) and [`OtlpExporterOptions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptions.cs#L344-L350), the SDK constructs each named `OtlpExporterOptions` from global `OTEL_EXPORTER_OTLP_*` keys (ignoring signal-specific `OTEL_EXPORTER_OTLP_<SIGNAL>_*` variables, as covered in [Discussion #5236](https://github.com/open-telemetry/opentelemetry-dotnet/discussions/5236) and [How to Fix Ignored Signal-Specific OTLP Environment Variables in .NET](https://oneuptime.com/blog/post/2026-12-03-fix-ignored-otlp-signal-variables-dotnet/view)) before running your named `IConfigureNamedOptions` delegates. If `OTEL_EXPORTER_OTLP_HEADERS` holds a OneUptime token and `"internal-traces"` does not overwrite `o.Headers`, the token still leaks:

```text
[broken-env-leak] internal-traces Endpoint=http://127.0.0.1:19702/v1/traces Headers=x-oneuptime-token=ou_env_secret_5555
--- CAPTURED REQUESTS (total=2) ---
  1. [oneuptime:19701] POST /otlp/v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_env_secret_5555}
  2. [internal:19702] POST /v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_env_secret_5555}
```

2. **`MetricReaderOptions` and `LogRecordExportProcessorOptions` stay shared when `name == null`.** In [`OtlpMetricExporterExtensions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpMetricExporterExtensions.cs#L145-L147) (and identically for logs in [`OtlpLogExporterHelperExtensions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpLogExporterHelperExtensions.cs#L260-L263)), the two-argument `AddOtlpExporter((o, r) => ...)` fetches `MetricReaderOptions` from `IOptionsMonitor<MetricReaderOptions>.Get(Options.DefaultName)` and mutates it in place. Setting `Delta` temporality and a `5000ms` interval on exporter 1 silently mutates the shared object passed to exporter 2:

```text
[broken-unnamed-metric-reader] SameReaderOptsInstance=True Exporter2InheritedTemporality=Delta Exporter2InheritedIntervalMs=5000
```

3. **Named `IHttpClientFactory` defaults are per signal, not per exporter name.** [`OtlpExporterHttpClientNames.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Implementation/OtlpExporterHttpClientNames.cs#L6-L11) hardcodes `"OtlpTraceExporter"`, `"OtlpMetricExporter"`, and `"OtlpLogExporter"`. If you attach auth headers via `services.AddHttpClient("OtlpTraceExporter", ...)`, every HTTP trace exporter using the default `HttpClientFactory` sends those headers:

```text
SCENARIO: broken-shared-httpclient
--- CAPTURED REQUESTS (total=2) ---
  1. [oneuptime:19701] POST /otlp/v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_httpclient_secret_7777}
  2. [internal:19702] POST /v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_httpclient_secret_7777}
```

## The Fix: Unique Per-(Destination, Signal) Named Options

The reliable rule in .NET OpenTelemetry is simple: **treat every `(destination, signal)` pair as its own named option**, using a consistent naming convention like `<destination>-<signal>`:

- `oneuptime-traces`, `oneuptime-metrics`, `oneuptime-logs`
- `internal-traces`, `internal-metrics`, `internal-logs`

Note that you cannot use the cross-cutting `UseOtlpExporter()` helper for multi-destination export. As documented in the [OTLP Exporter README](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#enable-otlp-exporter-for-all-signals) and detailed in [Fix NotSupportedException Mixing UseOtlpExporter and AddOtlpExporter in .NET](https://oneuptime.com/blog/post/2026-12-03-fix-dotnet-useotlpexporter-addotlpexporter-notsupportedexception/view), `UseOtlpExporter()` can only be called once and throws `NotSupportedException` if called twice or combined with signal-specific `AddOtlpExporter(...)`. Use signal-specific `AddOtlpExporter(name, ...)` registrations instead.

### Fix 1: Configure Named Options in Code with `Configure<T>(name, ...)`

Register each destination's `OtlpExporterOptions` (plus `MetricReaderOptions` and `LogRecordExportProcessorOptions` under the exact same name), explicitly setting `Headers` (use `string.Empty` if a destination has no auth headers so global `OTEL_EXPORTER_OTLP_HEADERS` cannot leak in):

```csharp
using OpenTelemetry.Exporter;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

// 1. Tracing options (one unique name per destination)
builder.Services.Configure<OtlpExporterOptions>("oneuptime-traces", o =>
{
    o.Protocol = OtlpExportProtocol.HttpProtobuf;
    o.Endpoint = new Uri("https://oneuptime.com/otlp/v1/traces");
    o.Headers = $"x-oneuptime-token={builder.Configuration["OneUptime:IngestToken"]}";
    o.BatchExportProcessorOptions.ScheduledDelayMilliseconds = 1000;
});

builder.Services.Configure<OtlpExporterOptions>("internal-traces", o =>
{
    o.Protocol = OtlpExportProtocol.HttpProtobuf;
    o.Endpoint = new Uri("http://otel-collector.internal:4318/v1/traces");
    o.Headers = "x-internal-cluster=eu-west-1"; // or string.Empty if unauthenticated
    o.BatchExportProcessorOptions.ScheduledDelayMilliseconds = 5000;
});

// 2. Metrics options + isolated MetricReaderOptions per destination
builder.Services.Configure<OtlpExporterOptions>("oneuptime-metrics", o =>
{
    o.Protocol = OtlpExportProtocol.HttpProtobuf;
    o.Endpoint = new Uri("https://oneuptime.com/otlp/v1/metrics");
    o.Headers = $"x-oneuptime-token={builder.Configuration["OneUptime:IngestToken"]}";
});
builder.Services.Configure<MetricReaderOptions>("oneuptime-metrics", r =>
{
    r.TemporalityPreference = MetricReaderTemporalityPreference.Cumulative;
    r.PeriodicExportingMetricReaderOptions.ExportIntervalMilliseconds = 15000;
});

builder.Services.Configure<OtlpExporterOptions>("internal-metrics", o =>
{
    o.Protocol = OtlpExportProtocol.HttpProtobuf;
    o.Endpoint = new Uri("http://otel-collector.internal:4318/v1/metrics");
    o.Headers = "x-internal-cluster=eu-west-1";
});
builder.Services.Configure<MetricReaderOptions>("internal-metrics", r =>
{
    r.TemporalityPreference = MetricReaderTemporalityPreference.Delta;
    r.PeriodicExportingMetricReaderOptions.ExportIntervalMilliseconds = 60000;
});

// 3. Logging options + isolated LogRecordExportProcessorOptions if needed
builder.Services.Configure<OtlpExporterOptions>("oneuptime-logs", o =>
{
    o.Protocol = OtlpExportProtocol.HttpProtobuf;
    o.Endpoint = new Uri("https://oneuptime.com/otlp/v1/logs");
    o.Headers = $"x-oneuptime-token={builder.Configuration["OneUptime:IngestToken"]}";
});
builder.Services.Configure<OtlpExporterOptions>("internal-logs", o =>
{
    o.Protocol = OtlpExportProtocol.HttpProtobuf;
    o.Endpoint = new Uri("http://otel-collector.internal:4318/v1/logs");
    o.Headers = "x-internal-cluster=eu-west-1";
});

// 4. Attach each named exporter to its signal builder
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t
        .AddSource("Demo.Checkout")
        .AddOtlpExporter("oneuptime-traces", configure: null)
        .AddOtlpExporter("internal-traces", configure: null))
    .WithMetrics(m => m
        .AddMeter("Demo.Checkout.Metrics")
        .AddOtlpExporter("oneuptime-metrics", configure: null)
        .AddOtlpExporter("internal-metrics", configure: null))
    .WithLogging(l => l
        .AddOtlpExporter("oneuptime-logs", configureExporter: null)
        .AddOtlpExporter("internal-logs", configureExporter: null));
```

Watch the named parameter on `LoggerProviderBuilder.AddOtlpExporter`: in `1.21.0`, the second parameter is named `configureExporter` (whereas `TracerProviderBuilder` and `MeterProviderBuilder` name it `configure`). Writing `configure: null` inside `WithLogging(...)` triggers compiler error `CS1929`.

### Fix 2: Bind Named Exporters from `appsettings.json`

To avoid hardcoding endpoints or tokens in code (see [How to Avoid the Anti-Pattern of Hardcoding Exporter Endpoints](https://oneuptime.com/blog/post/2026-02-06-avoid-hardcoding-exporter-endpoints/view)), give each `(destination, signal)` its own configuration section and bind it directly to the matching option name:

```json
{
  "OtlpExporters": {
    "OneUptime": {
      "Traces": {
        "Endpoint": "https://oneuptime.com/otlp/v1/traces",
        "Protocol": "HttpProtobuf",
        "Headers": "x-oneuptime-token=REPLACE_VIA_ENV_OR_SECRET",
        "TimeoutMilliseconds": 10000
      },
      "Metrics": {
        "Endpoint": "https://oneuptime.com/otlp/v1/metrics",
        "Protocol": "HttpProtobuf",
        "Headers": "x-oneuptime-token=REPLACE_VIA_ENV_OR_SECRET",
        "TimeoutMilliseconds": 10000
      },
      "Logs": {
        "Endpoint": "https://oneuptime.com/otlp/v1/logs",
        "Protocol": "HttpProtobuf",
        "Headers": "x-oneuptime-token=REPLACE_VIA_ENV_OR_SECRET",
        "TimeoutMilliseconds": 10000
      }
    },
    "Internal": {
      "Traces": {
        "Endpoint": "http://otel-collector.internal:4318/v1/traces",
        "Protocol": "HttpProtobuf",
        "Headers": "x-internal-cluster=eu-west-1",
        "TimeoutMilliseconds": 5000
      },
      "Metrics": {
        "Endpoint": "http://otel-collector.internal:4318/v1/metrics",
        "Protocol": "HttpProtobuf",
        "Headers": "x-internal-cluster=eu-west-1",
        "TimeoutMilliseconds": 5000
      },
      "Logs": {
        "Endpoint": "http://otel-collector.internal:4318/v1/logs",
        "Protocol": "HttpProtobuf",
        "Headers": "x-internal-cluster=eu-west-1",
        "TimeoutMilliseconds": 5000
      }
    }
  }
}
```

Bind each section to its unique name in `Program.cs`:

```csharp
var otlp = builder.Configuration.GetSection("OtlpExporters");

builder.Services.Configure<OtlpExporterOptions>("oneuptime-traces", otlp.GetSection("OneUptime:Traces"));
builder.Services.Configure<OtlpExporterOptions>("oneuptime-metrics", otlp.GetSection("OneUptime:Metrics"));
builder.Services.Configure<OtlpExporterOptions>("oneuptime-logs", otlp.GetSection("OneUptime:Logs"));

builder.Services.Configure<OtlpExporterOptions>("internal-traces", otlp.GetSection("Internal:Traces"));
builder.Services.Configure<OtlpExporterOptions>("internal-metrics", otlp.GetSection("Internal:Metrics"));
builder.Services.Configure<OtlpExporterOptions>("internal-logs", otlp.GetSection("Internal:Logs"));
```

In Kubernetes or CI, override secrets through .NET configuration environment variables such as `OtlpExporters__OneUptime__Traces__Headers` instead of the global `OTEL_EXPORTER_OTLP_HEADERS` variable.

### Fix 3: Isolate Custom `HttpClient` Pipelines Per Destination

If you need per-destination TLS settings, proxies, or a custom `DelegatingHandler` (such as OAuth token refresh), do not attach credentials to the shared `"OtlpTraceExporter"` client name. Register one named `HttpClient` per destination with `AllowAutoRedirect = false` (matching the built-in exporter's redirect safety documented in the [OTLP Exporter README](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#configure-httpclient)), and wire it through `AddOptions<OtlpExporterOptions>(name)`:

```csharp
builder.Services.AddHttpClient("otlp-oneuptime", client =>
{
    client.DefaultRequestHeaders.Add("x-oneuptime-token", oneUptimeToken);
}).ConfigurePrimaryHttpMessageHandler(() => new HttpClientHandler { AllowAutoRedirect = false });

builder.Services.AddHttpClient("otlp-internal", client =>
{
    client.DefaultRequestHeaders.Add("x-internal-cluster", "eu-west-1");
}).ConfigurePrimaryHttpMessageHandler(() => new HttpClientHandler { AllowAutoRedirect = false });

builder.Services.AddOptions<OtlpExporterOptions>("oneuptime-traces")
    .Configure<IHttpClientFactory>((o, factory) =>
    {
        o.Protocol = OtlpExportProtocol.HttpProtobuf;
        o.Endpoint = new Uri("https://oneuptime.com/otlp/v1/traces");
        o.Headers = string.Empty; // prevent global OTEL_EXPORTER_OTLP_HEADERS bleed
        o.HttpClientFactory = () => factory.CreateClient("otlp-oneuptime");
    });

builder.Services.AddOptions<OtlpExporterOptions>("internal-traces")
    .Configure<IHttpClientFactory>((o, factory) =>
    {
        o.Protocol = OtlpExportProtocol.HttpProtobuf;
        o.Endpoint = new Uri("http://otel-collector.internal:4318/v1/traces");
        o.Headers = string.Empty; // prevent global OTEL_EXPORTER_OTLP_HEADERS bleed
        o.HttpClientFactory = () => factory.CreateClient("otlp-internal");
    });
```

One extra caveat in `1.21.0`: if you also enable the experimental disk retry feature (`OTEL_DOTNET_EXPERIMENTAL_OTLP_RETRY=disk`), the retry storage subdirectory hash is derived from `(Protocol, AppendSignalPathToEndpoint, Endpoint, Headers)` ([`OtlpExporterOptionsExtensions.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptionsExtensions.cs#L284-L303)). Two exporters targeting the same `Endpoint` whose credentials live only inside custom `HttpClient` headers share a retry directory. Keeping credentials in `options.Headers` avoids that overlap.

### Summary of All Six Leaks and Their Fixes

| Leak vector | Symptom | Exact fix |
| :--- | :--- | :--- |
| Unnamed `Configure<OtlpExporterOptions>(...)` | Last delegate overwrites `Endpoint`; earlier `Headers` leak to every unnamed exporter | Pass a unique name to `Configure<OtlpExporterOptions>(name, ...)` and `AddOtlpExporter(name, ...)` |
| Reused name on one signal (`"otlp"`, `""`) | Both exporters share one cached instance; Destination 1 gets 0 requests, Destination 2 gets 2x | Use distinct destination names (`"oneuptime-traces"`, `"internal-traces"`) |
| Reused name across signals (`"oneuptime"`) | Traces and metrics POST to `/v1/logs` under `HttpProtobuf`; headers/timeouts merge | Include the signal in every option name (`<destination>-<signal>`) |
| Global `OTEL_EXPORTER_OTLP_*` env vars | Named options inherit `OTEL_EXPORTER_OTLP_HEADERS` via `DelegatingOptionsFactory` | Set `o.Headers = string.Empty` (or destination-specific value) on every named option, or avoid global `OTEL_EXPORTER_OTLP_HEADERS` |
| Unnamed `MetricReaderOptions` / `LogRecordExportProcessorOptions` | Mutating `Delta` temporality or batch delays on exporter 1 silently mutates the shared default instance used by exporter 2 | Configure `MetricReaderOptions` and `LogRecordExportProcessorOptions` under the same unique option name passed to `AddOtlpExporter(name, ...)` |
| Shared `AddHttpClient("OtlpTraceExporter")` (or metric/log equivalent) | Default request headers attached to the signal-wide `HttpClient` name bleed into every HTTP exporter for that signal | Register destination-specific named `HttpClient` pipelines with `AllowAutoRedirect = false` and wire them via `options.HttpClientFactory` |

## Verifying the Fix Locally

Running the fixed configuration against our two local capture listeners (`127.0.0.1:19701` and `127.0.0.1:19702`) with a global `OTEL_EXPORTER_OTLP_HEADERS` fallback intentionally set in configuration produces clean separation across every signal:

```text
SCENARIO: fixed-named
[fixed-named] oneuptime-metrics=Cumulative/15000ms internal-metrics=Delta/60000ms
[EmitAllSignals] actCreated=True Flush(T/M/L)=True/True/True
--- CAPTURED REQUESTS (total=8) ---
  1. [oneuptime:19701] POST /otlp/v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_prod_secret_9876}
  2. [internal:19702] POST /v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-internal-cluster=eu-west-1}
  3. [oneuptime:19701] POST /otlp/v1/metrics (323B) payload=[METRIC(orders.created)] headers={x-oneuptime-token=ou_prod_secret_9876}
  4. [internal:19702] POST /v1/metrics (323B) payload=[METRIC(orders.created)] headers={x-internal-cluster=eu-west-1}
  5. [oneuptime:19701] POST /otlp/v1/logs (330B) payload=[LOG(payment_captured_log)] headers={x-oneuptime-token=ou_prod_secret_9876}
  6. [internal:19702] POST /v1/logs (330B) payload=[LOG(payment_captured_log)] headers={x-internal-cluster=eu-west-1}
  7. [oneuptime:19701] POST /otlp/v1/metrics (323B) payload=[METRIC(orders.created)] headers={x-oneuptime-token=ou_prod_secret_9876}
  8. [internal:19702] POST /v1/metrics (203B) payload=[UNKNOWN(203B)] headers={x-internal-cluster=eu-west-1}
```

Look closely at requests 7 and 8 (the shutdown metric flush): `oneuptime:19701` still exports the `323B` cumulative counter (`orders.created`), while `internal:19702` exports a `203B` empty delta batch because its `Delta` reader already reset after request 4. Both `OtlpExporterOptions` and `MetricReaderOptions` are completely isolated, and zero OneUptime headers reached `internal:19702`.

The `fixed-isolated-httpclient` test confirms the same clean split when credentials live on dedicated named `HttpClient` instances:

```text
SCENARIO: fixed-isolated-httpclient
[EmitSpan] actCreated=True ForceFlush=True Shutdown=True
--- CAPTURED REQUESTS (total=2) ---
  1. [oneuptime:19701] POST /otlp/v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-oneuptime-token=ou_httpclient_secret_7777}
  2. [internal:19702] POST /v1/traces (326B) payload=[TRACE_SPAN(checkout.charge)] headers={x-internal-cluster=eu-west-1}
```

You can also add a quick startup self-check (or integration test) that resolves `IOptionsMonitor<OtlpExporterOptions>` for every registered name and asserts that endpoints are distinct and no internal destination contains `x-oneuptime-token`:

```csharp
var monitor = app.Services.GetRequiredService<IOptionsMonitor<OtlpExporterOptions>>();
var oneUptime = monitor.Get("oneuptime-traces");
var internalCol = monitor.Get("internal-traces");

if (oneUptime.Endpoint == internalCol.Endpoint)
{
    throw new InvalidOperationException("OTLP trace destinations resolved to the same endpoint.");
}
if (internalCol.Headers?.Contains("x-oneuptime-token", StringComparison.OrdinalIgnoreCase) == true)
{
    throw new InvalidOperationException("OneUptime token leaked into internal-traces options.");
}
```

## When to Fan Out in an OpenTelemetry Collector Instead

In-process dual export with named options works well when a single service needs two destinations during a short migration or when you cannot run a sidecar Collector. As the `opentelemetry-dotnet` maintainers note in [Discussion #6002](https://github.com/open-telemetry/opentelemetry-dotnet/discussions/6002), once multiple services need to fan out telemetry, moving routing into an [OpenTelemetry Collector](https://oneuptime.com/blog/post/2026-02-06-opentelemetry-collector-pipeline-receivers-processors-exporters/view) is usually cleaner and safer.

```mermaid
flowchart LR
    subgraph InProcess["Option A: In-Process Named Exporters"]
        AppA[".NET Service (6 named options, 2x serialization)"]
        AppA -->|"x-oneuptime-token"| OUA["OneUptime (oneuptime.com/otlp)"]
        AppA -->|"x-internal-cluster"| IntA["Internal Backend"]
    end

    subgraph Collector["Option B: Collector Fan-Out (Recommended at Scale)"]
        AppB[".NET Service (1 UseOtlpExporter call, no vendor secrets)"]
        Col["OpenTelemetry Collector (isolated queues and retries)"]
        AppB -->|"OTLP gRPC :4317"| Col
        Col -->|"otlp_http/oneuptime"| OUB["OneUptime (oneuptime.com/otlp)"]
        Col -->|"otlp_http/internal"| IntB["Internal Backend"]
    end
```

### Collector Fan-Out Example (OneUptime + Internal Backend)

With a Collector handling fan-out, your .NET app goes back to a single `services.AddOpenTelemetry().UseOtlpExporter()` call pointing at `http://otel-collector:4317`, and the Collector routes every signal with isolated queues and credentials (using the canonical `otlp_http` exporter name in OpenTelemetry Collector `v0.166.0`; older collectors use `otlphttp`):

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
      x-oneuptime-token: "${env:ONEUPTIME_INGEST_TOKEN}"
  otlp_http/internal:
    endpoint: "http://internal-backend.svc:4318"
    headers:
      x-internal-cluster: "eu-west-1"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime, otlp_http/internal]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime, otlp_http/internal]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime, otlp_http/internal]
```

### Decision Matrix: Named Exporters vs. Collector Fan-Out

| Factor | In-process named `AddOtlpExporter` | OpenTelemetry Collector fan-out |
| :--- | :--- | :--- |
| Serialization & memory cost | Serializes protobuf and maintains batch queues once per exporter inside app memory | App serializes once; Collector buffers and retries out-of-process |
| Secret management | Every app pod holds `x-oneuptime-token` and internal keys | Only Collector pods hold backend tokens |
| `UseOtlpExporter()` + signal env vars | Not available (incompatible with multiple `AddOtlpExporter` calls) | Fully supported in the .NET app |
| Changing or adding a destination | Requires app config/code change and rollout across services | Update Collector config once for all services |
| Best fit | Serverless/PaaS without a sidecar, temporary dual-write during migration, or per-signal app-level filtering | Kubernetes or VM fleets with multiple services exporting to OneUptime plus an internal sink |

If you are diagnosing why an OTLP backend returns `401`/`403` after separating options, see [How to Fix OpenTelemetry Exporter Authentication Failures](https://oneuptime.com/blog/post/2026-02-06-fix-opentelemetry-exporter-authentication-failures/view), or check [How to Configure OpenTelemetry Protocol (OTLP)](https://oneuptime.com/blog/post/2026-01-24-configure-opentelemetry-protocol-otlp/view) and [How to Instrument .NET Apps with OpenTelemetry](https://oneuptime.com/blog/post/2026-01-29-opentelemetry-instrumentation-dotnet/view) for broader .NET setup patterns.

## Key Takeaways

- `OtlpExporterOptions` is a single options type shared across traces, metrics, logs, and every OTLP destination in DI.
- Always give each `(destination, signal)` pair a unique option name such as `"oneuptime-traces"` and `"internal-traces"`, and configure `MetricReaderOptions` and `LogRecordExportProcessorOptions` under those same names.
- Explicitly set `Headers` (or `string.Empty`) on every named option so global `OTEL_EXPORTER_OTLP_HEADERS` does not bleed into unauthenticated endpoints, and never attach destination-specific secrets to the shared `"OtlpTraceExporter"` `HttpClient`.
- Once more than a couple of services need dual export, send one OTLP stream from .NET to an OpenTelemetry Collector and fan out to OneUptime and internal backends from there.
