# Validation Summary: How to Keep .NET OTLP Destinations from Sharing Named Exporter Options

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry .NET (`OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.21.0`, `opentelemetry-dotnet` tag `core-1.21.0`)
- OTLP (`OtlpExportProtocol.HttpProtobuf` and gRPC)
- .NET / C# (`Microsoft.Extensions.Options`, `IOptionsFactory<T>`, `IOptionsMonitor<T>`, `IHttpClientFactory`, `appsettings.json` configuration binding)
- OpenTelemetry Collector (`v0.166.0`, `otlp` receiver, `batch` processor, `otlp_http` exporter)
- OneUptime OpenTelemetry OTLP ingestion (`https://oneuptime.com/otlp`, `x-oneuptime-token`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpTraceExporterHelperExtensions.cs#L42-L84 - Verified `AddOtlpExporter(string? name, Action<OtlpExporterOptions>? configure)` branching (`IOptionsFactory.Create` for `name == null` vs `services.Configure` + `IOptionsMonitor.Get` for non-null `name`) and issue `#4043` comment.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpMetricExporterExtensions.cs#L41-L91 - Verified metric `AddOtlpExporter` overloads (`configure` parameter name), `MetricReaderOptions` resolution via `IOptionsMonitor.Get(finalOptionsName)`, and lines 145-147 in-place mutation when `name == null`.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpLogExporterHelperExtensions.cs#L165-L220 - Verified `LoggerProviderBuilder.AddOtlpExporter` parameter name `configureExporter` (vs `OpenTelemetryLoggerOptions.AddOtlpExporter` parameter `configure` causing `CS1929`) and lines 260-263 `LogRecordExportProcessorOptions` resolution.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptions.cs#L163-L169 - Verified `Endpoint` setter sets `AppendSignalPathToEndpoint = false` and `CreateOtlpExporterOptions` (lines 344-350) constructs options with `OtlpExporterOptionsConfigurationType.Default` reading global `OTEL_EXPORTER_OTLP_*` variables.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/Shared/Options/DelegatingOptionsFactory.cs#L17-L23 - Verified factory delegate runs `IConfiguration` / environment variable defaults before `IConfigureOptions<TOptions>` delegates.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Implementation/OtlpExporterHttpClientNames.cs#L6-L11 - Verified signal-wide `IHttpClientFactory` client names `"OtlpLogExporter"`, `"OtlpMetricExporter"`, and `"OtlpTraceExporter"`.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptionsExtensions.cs#L284-L303 - Verified experimental disk retry directory hash (`GetDestinationStorageDirectoryName`) depends on `(Protocol, AppendSignalPathToEndpoint, Endpoint.AbsoluteUri, Headers)` and `ExperimentalOptions.cs` env var `OTEL_DOTNET_EXPERIMENTAL_OTLP_RETRY=disk`.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md#enable-otlp-exporter-for-all-signals - Verified `UseOtlpExporter()` single-call constraint and `NotSupportedException` when combined with `AddOtlpExporter(...)`, as well as `#configure-httpclient` redirect safety (`AllowAutoRedirect = false`) and `MetricReaderOptions`/`LogRecordExportProcessorOptions` APIs.
- https://github.com/open-telemetry/opentelemetry-dotnet/issues/4043, https://github.com/open-telemetry/opentelemetry-dotnet/discussions/5236, and https://github.com/open-telemetry/opentelemetry-dotnet/discussions/6002 - Verified issue and discussion context for unnamed option mixing, ignored signal-specific env vars with `AddOtlpExporter`, and Collector fan-out guidance.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md - Verified canonical `otlp_http` exporter name (`deprecated_type: otlphttp`) in Collector `v0.166.0`, `endpoint` base URL behavior, `headers` schema, and `otlp` receiver config.
- https://oneuptime.com/docs/telemetry/open-telemetry - Verified OneUptime OTLP endpoint (`https://oneuptime.com/otlp`, `/v1/traces`, `/v1/metrics`, `/v1/logs`) and `x-oneuptime-token` header.

## Issues Found
No technical issues found.

## Review Notes
- Verified every pinned GitHub source link, line range, README anchor, GitHub discussion/issue URL, OneUptime docs URL, and all seven internal OneUptime blog post links (all returned HTTP 200 and exist locally).
- Compiled and ran Fix 1 (named code registration), Fix 2 (`appsettings.json` binding and `OtlpExporters__OneUptime__Traces__Headers` override), Fix 3 (isolated named `HttpClient` pipelines), and the startup self-check against `OpenTelemetry.Exporter.OpenTelemetryProtocol` `1.21.0` on .NET 6.0; confirmed `OTEL_EXPORTER_OTLP_HEADERS` inheritance on unconfigured named options, isolation with `o.Headers = string.Empty`, and compiler error `CS1929` when using `configure: null` on `LoggerProviderBuilder.AddOtlpExporter`.
- Validated JSON and Collector YAML blocks for syntax and schema conformance, checked all three Mermaid diagrams against Mermaid's flowchart and sequenceDiagram grammars, and confirmed all formatting rules (no em dashes, all 22 code fences closed with language tags, valid heading hierarchy, no relative blog links, no forbidden single-letter generics).
