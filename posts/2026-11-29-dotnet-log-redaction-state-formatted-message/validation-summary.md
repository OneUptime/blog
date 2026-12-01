# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Logging, Security

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://opentelemetry.io/docs/languages/dotnet/logs/redaction/
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Logs/ILogger/OpenTelemetryLogger.cs
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Logs/ILogger/OpenTelemetryLoggerOptions.cs
- https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Logs/LogRecord.cs

## Review and checks

- {"check": "Native .NET SDK 10.0.404, net10.0, OpenTelemetry 1.21.0; dotnet-fixtures/project/Program.cs", "result": "Compiled and executed; positive control, masked UserId, preserved JobId, no canary in Body/FormattedMessage for structured and literal log calls", "limitation": "In-memory processor snapshots only, not a real exporter or exception/scope/nested-field integration"}
- {"check": "SDK provenance", "result": "Official macOS arm64 SDK archive SHA512 matched official release metadata; sdk-download.json records hash"}
- {"check": "Initial SDK6.0 execution", "result": "Same fixture passed but dependencies warned net6.0 unsupported; retained original csproj and logs, then reran supported net10.0 successfully", "limitation": "Initial run is not treated as supported-framework validation"}
- {"check": "Extracted Markdown code fence syntax", "result": {"bash": 1, "csharp": 1}, "limitation": "Syntax checks alone do not establish runtime semantics"}
- {"check": "Exact Markdown C# extracted and compiled; mutation controls", "result": [{"case": "without-formatted", "exit_code": 134, "expected_failure": true}, {"case": "without-body", "exit_code": 134, "expected_failure": true}, {"case": "exact-article", "exit_code": 0, "expected_failure": false}], "limitation": "Synthetic in-memory records only"}
- {"check": "Final examples matched archived fixtures; inspected recorded native outcomes and corresponding official source/docs", "fixtures": ["dotnet-fixtures/check-article.py", "dotnet-fixtures/exact-article.log", "dotnet-fixtures/net10-run.log", "dotnet-fixtures/without-formatted.log", "dotnet-fixtures/without-body.log"], "result": "matches final article", "rerun": false}

## Limitations

- Processor snapshots only; no real exporter, scopes, exception or nested-field integration.
- Reused original native test evidence without reviewer rerun.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `5c2b2fc50b8d6c78995292a4516669d92db5e102a795d98c42f0ca0c239d3469`
