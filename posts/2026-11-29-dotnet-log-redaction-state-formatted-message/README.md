# How to Check Both Structured State and FormattedMessage in OpenTelemetry .NET Log Redaction

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Check structured attributes, FormattedMessage, and Body independently with an executable OpenTelemetry .NET redaction regression test.

A structured logging call can put the same sensitive value in more than one place. For example, `LogInformation("User {UserId}", userId)` preserves a named value for searching, while an exporter may also receive the rendered sentence. Redacting the named attribute alone does not prove that the rendered copy is safe.

This guide builds a small regression test for OpenTelemetry .NET **1.21.0**, using a **.NET 10** console application. It checks the structured attributes, `FormattedMessage`, and `Body` before anything is exported. The fake `SECRET_` values are deliberate test canaries; the pattern is not a general detector for real credentials or personal data.

## Know which representation you are checking

For ordinary `ILogger` message templates, inspect these separately:

| Location | Example before redaction | What the test needs to establish |
| --- | --- | --- |
| `LogRecord.Attributes` | `UserId = SECRET_ALPHA` | The named value is masked |
| `LogRecord.FormattedMessage` | `User SECRET_ALPHA job job-17` | The rendered copy is masked |
| `LogRecord.Body` | `User {UserId} job {JobId}` | Literal secrets in the template are also handled |

The [versioned logger implementation](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Logs/ILogger/OpenTelemetryLogger.cs) constructs these fields before calling processors. Replacing `Attributes` in a processor does not ask the logger to render the message again.

For normal templates, `IncludeFormattedMessage` controls whether the rendered message is included and defaults to false. Do not turn that into a blanket assumption that the property must always be null: the logger's fallback when it cannot find an original format populates both `Body` and `FormattedMessage` from the formatter or state. Check the fields that actually reach your pipeline. The [logger options](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Logs/ILogger/OpenTelemetryLoggerOptions.cs) document the configuration.

Use `Attributes` when inspecting structured state. The older `State` and `StateValues` properties are obsolete; `State` also has lifetime restrictions. The sample explicitly enables `ParseStateValues`, keeping the obsolete raw state out of this test pipeline. See the [LogRecord API implementation](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Logs/LogRecord.cs).

## Build an executable regression check

Create a console project with the pinned package:

```bash
dotnet new console -n RedactionCheck --framework net10.0
cd RedactionCheck
dotnet add package OpenTelemetry --version 1.21.0
```

Replace `Program.cs` with the following. The first run is a positive control proving that the test input really contains the canary. The second uses a redaction processor followed by a snapshot processor.

```csharp
using Microsoft.Extensions.Logging;
using OpenTelemetry;
using OpenTelemetry.Logs;
using System.Text.RegularExpressions;

var before = Capture(false);
var after = Capture(true);
if (before.Count != 2 || after.Count != 2) throw new Exception("Missing records");
if (!before[0].Formatted!.Contains("SECRET_ALPHA")) throw new Exception("Missing control");
if ((string?)before[0].Attributes["UserId"] != "SECRET_ALPHA") throw new Exception("Missing state control");
if ((string?)after[0].Attributes["UserId"] != "[REDACTED]") throw new Exception("State leaked");
if ((string?)after[0].Attributes["JobId"] != "job-17") throw new Exception("Safe field lost");
foreach (var row in after)
{
    if ((row.Body ?? "").Contains("SECRET_") || (row.Formatted ?? "").Contains("SECRET_"))
        throw new Exception("Text leaked");
}
Console.WriteLine("Structured state, formatted message, and body checks passed");

static List<Snapshot> Capture(bool redact)
{
    var capture = new SnapshotProcessor();
    using (var factory = LoggerFactory.Create(builder => builder.AddOpenTelemetry(options =>
    {
        options.IncludeFormattedMessage = true;
        options.ParseStateValues = true;
        if (redact) options.AddProcessor(new CanaryRedaction());
        options.AddProcessor(capture);
    })))
    {
        var logger = factory.CreateLogger("redaction-test");
        logger.LogInformation("User {UserId} job {JobId}", "SECRET_ALPHA", "job-17");
        logger.LogInformation("inline SECRET_BETA");
    }
    return capture.Rows;
}

sealed class CanaryRedaction : BaseProcessor<LogRecord>
{
    private static readonly Regex Pattern = new("SECRET_[A-Z]+", RegexOptions.CultureInvariant);
    private static string? Clean(string? text) => text is null ? null : Pattern.Replace(text, "[REDACTED]");
    public override void OnEnd(LogRecord record)
    {
        if (record.Attributes is not null)
            record.Attributes = record.Attributes.Select(pair =>
                new KeyValuePair<string, object?>(pair.Key,
                    pair.Value is string text ? Clean(text) : pair.Value)).ToArray();
        record.FormattedMessage = Clean(record.FormattedMessage);
        record.Body = Clean(record.Body);
    }
}

sealed record Snapshot(string? Body, string? Formatted, Dictionary<string, object?> Attributes);
sealed class SnapshotProcessor : BaseProcessor<LogRecord>
{
    public List<Snapshot> Rows { get; } = new();
    public override void OnEnd(LogRecord record) => Rows.Add(new Snapshot(
        record.Body, record.FormattedMessage,
        record.Attributes?.ToDictionary(p => p.Key, p => p.Value) ?? new()));
}
```

Run `dotnet run`. A successful run prints `Structured state, formatted message, and body checks passed`. This example was compiled and executed with .NET SDK 10.0.404 and OpenTelemetry 1.21.0.

The second logging call intentionally embeds a secret directly in the message. That catches a different mistake from forgetting the `UserId` attribute: an application can place sensitive data in a template itself, including through string interpolation before it reaches `ILogger`.

The snapshot copies the values during `OnEnd`. Do not store the original `LogRecord` for later assertions: the SDK pools records. This fixture uses strings and a copied dictionary; a real test containing mutable nested objects would need an appropriate deeper snapshot.

## Put the check at the right boundary

The sample registers `CanaryRedaction` before the snapshot processor. Keep that ordering when replacing the snapshot with an exporting processor: sanitization must happen before the record enters an exporter or its batch queue. The official [log redaction guide](https://opentelemetry.io/docs/languages/dotnet/logs/redaction/) describes processor-based redaction.

A useful failure check is to temporarily remove the assignment to `record.FormattedMessage`. The attribute assertion still succeeds, but the text assertion fails. Remove the `Body` assignment and the literal-message case fails. This demonstrates why checking only one representation misses a leak.

This processor only changes direct string attribute values and the two text properties. It does not sanitize exceptions, scope values, resource attributes, nested objects, or another logging provider's output. Add cases for those surfaces if your application uses them. Replacing this canary pattern with a production policy also needs explicit decisions about which fields to drop, which to mask, and which safe identifiers to retain.

Finally, add an integration test against your actual exporter and inspect the complete serialized output. The in-memory check establishes that these SDK fields are sanitized at the processor boundary; it does not establish what a separate provider or downstream enrichment step might add. Preserve assertions for useful fields such as `JobId` so a policy change cannot silently make the logs unusable while still passing the secret checks.
