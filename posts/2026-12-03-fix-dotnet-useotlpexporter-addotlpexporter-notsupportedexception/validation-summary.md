# Validation Summary: Fix NotSupportedException Mixing UseOtlpExporter and AddOtlpExporter in .NET

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry .NET (`OpenTelemetry.Exporter.OpenTelemetryProtocol` 1.21.0, `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Api.ProviderBuilderExtensions`, `OpenTelemetry`)
- OTLP (gRPC and HTTP/Protobuf)
- .NET / C# (`Microsoft.Extensions.Hosting`, `Microsoft.Extensions.DependencyInjection`, `IOptionsMonitor<OtlpExporterOptions>`)
- .NET Aspire (`ServiceDefaults` and Aspire Dashboard)
- OpenTelemetry Collector Contrib (`0.166.0`, `otlp` receiver, `otlp_http` and `otlp_grpc` exporters)
- OneUptime OTLP Ingestion

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Builder/OtlpExporterBuilder.cs - Verified `RegisterOtlpExporterServices` (L165-L175), `services.AddSingleton(UseOtlpExporterRegistration.Instance)`, `IOptionsMonitor<OtlpExporterOptions>` integration (L178), `skipUseOtlpExporterRegistrationCheck: true`, and `DefaultProcessorPipelineWeight = 10_000`.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Builder/OpenTelemetryBuilderServiceProviderExtensions.cs - Verified `EnsureSingleUseOtlpExporterRegistration` and `EnsureNoUseOtlpExporterRegistrations` (L10-L26) and exact `NotSupportedException` messages.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Builder/OpenTelemetryBuilderOtlpExporterExtensions.cs - Verified `UseOtlpExporter()` and `UseOtlpExporter(OtlpExportProtocol, Uri)` public overloads and behavior.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/Builder/UseOtlpExporterRegistration.cs - Verified private constructor preventing auto-instantiation by Unity/Grace DI containers.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpTraceExporterHelperExtensions.cs - Verified `EnsureNoUseOtlpExporterRegistrations` guard (L137-L140) and named `AddOtlpExporter(string?, Action<OtlpExporterOptions>?)` overloads.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpMetricExporterExtensions.cs - Verified `EnsureNoUseOtlpExporterRegistrations` guard (L176-L179) and named `AddOtlpExporter` overloads.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpLogExporterHelperExtensions.cs - Verified `EnsureNoUseOtlpExporterRegistrations` guard (L300-L303) and named `AddOtlpExporter` overloads on `LoggerProviderBuilder` and `OpenTelemetryLoggerOptions`.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptions.cs - Verified `Endpoint` setter setting `AppendSignalPathToEndpoint = false` (L163-L169), `ApplyDefaults`, and signal-specific vs default env var handling.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/OtlpExporterOptionsExtensions.cs - Verified `AppendPathIfNotPresent` inserts `/` when appending `v1/traces`, `v1/metrics`, and `v1/logs` to base URLs without a trailing slash (such as `https://oneuptime.com/otlp`).
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/CHANGELOG.md - Verified releases `1.8.0` (#5400), `1.10.0` (#5808), `1.18.0` (#7540), and `1.21.0` as latest stable release.
- https://github.com/open-telemetry/opentelemetry-dotnet/issues/4940, https://github.com/open-telemetry/opentelemetry-dotnet/pull/5400, https://github.com/open-telemetry/opentelemetry-dotnet/issues/5538, https://github.com/open-telemetry/opentelemetry-dotnet/pull/5808, https://github.com/open-telemetry/opentelemetry-dotnet/pull/7540 - Verified issue/PR titles, states (#5538 still open), and links.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/docs/trace/extending-the-sdk/README.md#registration-extension-method-guidance-for-library-authors and https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Extensions.Hosting/README.md - Verified library authoring guidance, anchor heading, and `TelemetryHostedService`/`TelemetryHostInitializer` startup lifecycle.
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry.Api.ProviderBuilderExtensions/ - Verified `ConfigureOpenTelemetryTracerProvider`, `ConfigureOpenTelemetryMeterProvider`, and `ConfigureOpenTelemetryLoggerProvider` extension methods and namespaces (`OpenTelemetry.Trace`, `OpenTelemetry.Metrics`, `OpenTelemetry.Logs`).
- https://github.com/dotnet/aspire/blob/main/src/Aspire.ProjectTemplates/templates/aspire-servicedefaults/Extensions.cs - Verified `AddOpenTelemetryExporters` conditional `UseOtlpExporter()` call based on `OTEL_EXPORTER_OTLP_ENDPOINT` and Aspire Dashboard OTLP gRPC container port `18889`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml, https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlpexporter/metadata.yaml, https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md, and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/provider/envprovider/README.md - Verified `otlp_http` and `otlp_grpc` exporter component types (replacing deprecated `otlphttp` and `otlp` aliases), `otlp` receiver config, `${env:VAR}` substitution syntax, and Collector Contrib `v0.166.0` release.
- https://oneuptime.com - Verified OneUptime OTLP HTTP endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` authentication header.

## Issues Found
No technical issues found.

## Review Notes
- All 17 external URLs in `README.md` returned HTTP 200 and every pinned `core-1.21.0` line anchor (`OtlpExporterBuilder.cs#L165-L175`, `OpenTelemetryBuilderServiceProviderExtensions.cs#L10-L26`, `OtlpTraceExporterHelperExtensions.cs#L137-L140`, `OtlpMetricExporterExtensions.cs#L176-L179`, `OtlpLogExporterHelperExtensions.cs#L300-L303`, `OtlpExporterOptions.cs#L163-L169`, and `#registration-extension-method-guidance-for-library-authors`) matches the exact upstream lines.
- All comparison table claims (signal-specific env vars, `HttpProtobuf` signal-path auto-appending, `services.Configure<OtlpExporterOptions>` support in `>= 1.18.0`, `PipelineWeight = 10_000`, and named `AddOtlpExporter` option-name collisions) match the verified SDK implementation.
- Markdown formatting passed all checks: zero em dashes, all 20 fenced code blocks have language tags and are properly closed, valid heading hierarchy, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, no relative internal blog links, and all three Mermaid diagrams use valid syntax.
- `README.md` required no edits.
