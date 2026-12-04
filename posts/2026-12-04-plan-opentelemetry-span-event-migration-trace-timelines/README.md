# Plan an OpenTelemetry Span Event Migration Without Losing Trace Timelines

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Distributed Tracing, Logging, Observability, Migration

Description: Plan a zero-blind-spot OpenTelemetry migration from Span Events to log-based events without breaking trace timelines, sampling, Collector OTTL rules, or error alerts.

After OpenTelemetry published its March 17, 2026 announcement, [Deprecating Span Events API](https://opentelemetry.io/blog/2026/deprecating-span-events/), many teams rushed to replace `span.addEvent()` and `span.recordException()` calls with `logger.emit()`. In production, a naive find-and-replace breaks trace timelines immediately: milestone markers vanish from the trace waterfall, unsampled traffic inflates log ingestion by orders of magnitude, and OpenTelemetry Collector redaction rules targeting `spanevent` silently stop matching.

You do not have to rip out every span event this week, and you do not have to lose span-level timelines when you migrate. This guide maps out what actually changed in the 2026 OpenTelemetry specification, the five traps that break trace timelines during migration, and a five-phase rollout plan backed by live-tested Node.js, Python, and OpenTelemetry Collector Contrib `v0.166.0` configurations.

## What Changed in 2026 and What Stays Safe

The migration strategy is defined in [OTEP 4430: Span Event API deprecation plan](https://github.com/open-telemetry/opentelemetry-specification/blob/main/oteps/4430-span-event-api-deprecation-plan.md) and grounded in design discussions in [opentelemetry-specification#4414](https://github.com/open-telemetry/opentelemetry-specification/issues/4414) and [opentelemetry-specification#4393](https://github.com/open-telemetry/opentelemetry-specification/issues/4393). Understanding the boundary between API deprecation and wire-format stability prevents panic rewrites:

- **What is deprecated or shifting:** OpenTelemetry is converging on a single event model where events are named `LogRecord`s carrying a non-empty `event_name` (field `12` in OTLP `logs.proto`, available since OTLP `v1.5.0`). The semantic conventions for [exceptions on spans](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/exceptions/exceptions-spans.md) are already marked **Deprecated** in favor of [semantic conventions for exceptions in logs](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/exceptions/exceptions-logs.md). New application code and next major versions of OpenTelemetry instrumentations should emit events and exceptions via the Logs API rather than `Span.AddEvent` or `Span.RecordException`.
- **What is NOT disappearing overnight:** Existing OTLP `Span.Event` payloads remain valid parts of the OpenTelemetry `v1.x` trace wire format. Even as of OpenTelemetry Specification `v1.63.0` (November 2026), `Span.AddEvent` and `Span.RecordException` remain supported under `v1.x` backward-compatibility guarantees. Existing stable instrumentations keep their current major versions compatible (with an opt-in `OTEL_SEMCONV_EXCEPTION_SIGNAL_OPT_IN` variable and at least six months of maintenance after adding dual-emit support).
- **Why OpenTelemetry unified on log-based events:** Span events cannot be flushed until their parent span finishes (see [Diagnose Span Events Delayed Until Long Operations Finish](https://oneuptime.com/blog/post/2026-11-30-how-to-diagnose-span-events-that-appear-only-after-long-running-operations-finish/view)), have no native severity field for verbosity filtering, cannot be recorded when tracing is disabled or a span is not recording, and duplicate the structured `LogRecord` event model. Log-based events carry `trace_id`, `span_id`, and `flags` (trace flags) from active context automatically, support structured `AnyValue` bodies and complex attributes, and flush independently of span lifetime.
- **Built-in backward compatibility for trace-only backends:** Specification `v1.56.0` (April 2026, [PR #5006](https://github.com/open-telemetry/opentelemetry-specification/pull/5006)) added the Development-stage **Event to span event bridge** `LogRecordProcessor` in `specification/logs/sdk.md`. It lets instrumented services emit log-based events while optionally copying them back onto the active span for legacy trace UIs or pipelines that still depend on `Span.Events`.

## Architecture: Span Events vs Log-Based Events

The biggest operational change is that events move from riding inside the `/v1/traces` span envelope to traveling over `/v1/logs` with explicit trace correlation fields.

```mermaid
flowchart LR
    subgraph Legacy["Legacy Model (Coupled to Span Envelope)"]
        direction TB
        LApp["App Code: span.addEvent() / recordException()"]
        LSpan["In-Memory Span Buffer (Held until Span.End)"]
        LOTLP["OTLP /v1/traces"]
        LStore["Trace Store & Waterfall UI"]
        LApp --> LSpan --> LOTLP --> LStore
    end

    subgraph Unified["Unified 2026 Model (Log-Based Events)"]
        direction TB
        UApp["App Code: tracer.startActiveSpan() + logger.emit(event_name)"]
        USpan["Span (Status + Attributes)"]
        ULog["LogRecord (event_name + trace_id + span_id + flags + severity)"]
        UBridge["Optional SDK EventToSpanEventBridge (Spec v1.56.0)"]
        UTraces["OTLP /v1/traces"]
        ULogs["OTLP /v1/logs"]
        UBackend["Observability Backend (Traces + Correlated Logs + Exceptions)"]
        UApp --> USpan --> UTraces --> UBackend
        UApp --> ULog --> ULogs --> UBackend
        ULog -.->|"Backcompat opt-in"| UBridge -.->|"Copies to active span"| USpan
    end
```

The behavioral differences explain both why the new model is cleaner and where migration gaps appear:

| Capability | Legacy Span Events (`Span.AddEvent`) | Log-Based Events (`Logger.Emit` + `event_name`) | Migration Implication |
| :--- | :--- | :--- | :--- |
| **OTLP transport path** | Embedded in `Span.events` on `/v1/traces` | Separate `LogRecord` on `/v1/logs` | Services must have an active `LoggerProvider` and OTLP logs exporter |
| **Export timing** | Buffered in memory until `Span.End()` | Flushed on `BatchLogRecordProcessor` schedule immediately | Long-running batch/job milestones appear in real time |
| **Trace correlation** | Implicit (nested inside parent span) | Explicit `trace_id`, `span_id`, `flags` from active context | Breaking async context drops the event from the trace waterfall |
| **Sampling coupling** | Automatically matches head and tail trace sampling | Independent by default; requires `trace_based` or Collector rules | Unsampled traces can flood logs; tail-sampled traces need log retention planning |
| **Severity and filtering** | None built-in | Native `SeverityNumber` + `LoggerConfig.minimum_severity` | Drop noisy `DEBUG`/`INFO` events without touching spans |
| **Payload richness** | Flat/limited attributes, no body field | Structured `AnyValue` body + attributes + `exception` parameter | Richer structured payloads without stuffing large strings into span tags |
| **Collector OTTL context** | `spanevent` (`trace_statements`) | `log` (`log_statements`, `log.event_name != ""`) | Every OTTL PII scrubber, drop rule, and router must migrate |

## Not Every Span Event Should Become a Log-Based Event

Before touching application code, classify what your existing `addEvent` calls actually represent. Both [opentelemetry-specification#4414](https://github.com/open-telemetry/opentelemetry-specification/issues/4414) and OTEP 4430 explicitly warn against turning every span event into a log record. Many legacy span events were workarounds for flat span attributes or missing child spans.

| Current Span Event Pattern | Target Primitive | Why This Target Fits Better | Concrete Replacement |
| :--- | :--- | :--- | :--- |
| Static summary metadata (`cache.lookup` with `{hit: true}`) that needs no independent timestamp | **Span Attribute** | Stays atomic inside the span, indexes cheaply, zero log-pipeline overhead | `span.setAttribute("cache.hit", true)` |
| Multi-millisecond sub-step (`db.acquire_lock` + `db.release_lock`) | **Child Span** | Captures actual duration, latency percentiles, and waterfall bar width | `tracer.startActiveSpan("db.lock", ...)` |
| Point-in-time milestone (`payment.retry_scheduled`, `tx.savepoint_created`, progress tick in a 30-minute job) | **Log-Based Event** | Preserves exact timestamp, severity, and streams before parent span ends | `logger.emit({ eventName: "payment.retry_scheduled", ... })` |
| Caught or escaping error (`span.recordException(err)`) | **Log-Based Exception Event + `Span.SetStatus(ERROR)`** | Unified severity, stacktrace attributes, and accurate span error rate | `logger.emit({ eventName: "payment.charge.exception", exception: err, ... })` + `span.setStatus(ERROR)` |

Moving static facts to span attributes first typically cuts the volume of events you actually need to migrate to `/v1/logs` by 30% to 60%.

## Five Traps That Break Trace Timelines During Migration

Operator feedback in [open-telemetry/community#3312](https://github.com/open-telemetry/community/issues/3312) highlights five recurring production failures when teams migrate without guardrails.

### 1. Missing `/v1/logs` Pipeline or Unregistered `LoggerProvider`

Many microservices instrumented only for distributed tracing either never register a global `LoggerProvider` or ship with `OTEL_LOGS_EXPORTER=none` and a signal-specific `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`. In OpenTelemetry, calling `logger.emit()` without a registered `LoggerProvider` routes to the `NoOpLogger` and succeeds silently with zero error output. Every migrated span event simply evaporates.

Always verify that the OTLP logs path (`/v1/logs` over HTTP or `opentelemetry.proto.collector.logs.v1.LogsService/Export` over gRPC) is enabled in the SDK, Collector, firewall/ingress rules, and backend before migrating a single call site.

### 2. Sampling Mismatch Across Head Sampling and Tail Sampling

With span events, sampling alignment was free: if a trace was kept, its events came along; if a trace was dropped, its events were discarded too. Once events travel over `/v1/logs`, two opposite failure modes emerge:

- **Head-sampling cost explosion:** If your tracer samples 1% of requests (`TraceIdRatioBasedSampler(0.01)`), the other 99% still execute inside a non-recording span that carries an unsampled `SpanContext`. By default (`LoggerConfig.trace_based = false`), `logger.emit()` exports events for all 100% of requests, multiplying log volume 100x with events pointing to traces that do not exist.
- **Tail-sampling mismatch:** If your apps sample 100% at the head (or keep `flags` unset) and an OpenTelemetry Collector `tail_sampling` processor decides 10 seconds later to keep only error or slow traces, `LogRecord.flags` only reflects the head-sampling bit set when the log was emitted. It cannot predict a downstream Collector's later tail-sampling decision. We cover this mechanics gap in detail in [Retain Logs When Tail-Sampling Decisions Are Separate](https://oneuptime.com/blog/post/2026-12-01-retain-logs-when-tail-sampling-decisions-are-separate/view).

```mermaid
sequenceDiagram
    participant App as App SDK (Tracer + Logger)
    participant Col as OTel Collector (Logs + Tail Sampler)
    participant Back as Observability Backend

    Note over App,Back: Case A - Head-Sampled Trace (1% ratio) WITHOUT trace_based or flag filter
    App->>App: Span unsampled (flags=0 or flags=2), span dropped
    App->>Col: POST /v1/logs (event_name=tx.commit, flags=2)
    Col->>Back: Stores orphan event for a trace that was never exported

    Note over App,Back: Case B - Head-Sampled Trace WITH SDK trace_based=true (or Collector flags 0/2 filter)
    App->>App: Span unsampled (flags=0 or flags=2), event dropped at SDK or Collector
    App->>Col: Sampled trace (flags=1 or flags=3), both /v1/traces and /v1/logs exported
    Col->>Back: Waterfall joins span and correlated log-based events cleanly

    Note over App,Back: Case C - Collector Tail-Sampling (Decision happens 10s later)
    App->>Col: POST /v1/logs (event_name=payment.charge.exception, ERROR) immediately
    App->>Col: POST /v1/traces (Span ends, buffered in tail_sampling for 10s)
    Col->>Back: Keep ERROR/FATAL events unconditionally (or use SDK EventToSpanEventBridge)
    Col->>Back: Tail sampler keeps error trace, backend correlates trace_id and span_id
```

**Watch out for the W3C Trace Context Level 2 `flags` pitfall:** In modern SDKs such as `opentelemetry-python 1.45.3`, the `random-trace-id` bit (`0x02`) is set alongside the `sampled` bit (`0x01`). That means:

- Sampled traces can carry `flags = 1` (`0b01`) **or** `flags = 3` (`0b11`).
- Unsampled traces can carry `flags = 0` (`0b00`) **or** `flags = 2` (`0b10`).

If you write a Collector OTTL rule checking `log.flags == 0`, you will miss every unsampled event carrying `flags == 2`. Because OTTL in Collector Contrib `v0.166.0` does not provide a bitwise `&` operator, test both unsampled values explicitly: `(log.flags == 0 or log.flags == 2)`.

### 3. Lost Active Span Context or Missing `event_name`

When a log-based event is emitted outside an active span - for example inside an unbound `setTimeout`, a background worker queue, or after `span.end()` - the SDK still exports the `LogRecord`, but `trace_id` and `span_id` are empty. Worse, per Specification `v1.50.0` ([PR #4612](https://github.com/open-telemetry/opentelemetry-specification/pull/4612)), `LoggerConfig.trace_based = true` only drops logs that carry a valid `SpanId` with an unsampled flag; records with no trace context bypass trace-based filtering and leak into storage as unattached logs.

Similarly, omitting `event_name` turns a migrated span event into a generic log line. Collector `routing` rules, backend timeline overlays, and the SDK `EventToSpanEventBridge` (which requires a non-empty `event_name`) will all ignore it.

### 4. Backend Waterfall Gaps and Forgetting `Span.SetStatus(ERROR)`

Two timeline regressions happen on the query and UI side:

1. **Forgetting span status:** Just like `span.recordException()`, emitting a log-based exception event does **not** automatically mark the active span's status as `ERROR` (see [Why Exception Events Do Not Set OpenTelemetry Span Status to Error](https://oneuptime.com/blog/post/2026-11-30-how-to-diagnose-why-exception-span-events-do-not-set-an-opentelemetry-span-to-error/view)). You must still call `span.setStatus(ERROR, message)` when the operation represented by the span fails.
2. **Backend correlation and deduplication:** Verify how your observability backend surfaces log-based events in trace views and issue trackers. For example, [OneUptime's OpenTelemetry ingestion](https://oneuptime.com/docs/en/telemetry/open-telemetry#exceptions-from-logs) ingests both `/v1/traces` and `/v1/logs`, extracts structured `exception.type`, `exception.message`, and `exception.stacktrace` attributes from logs into the unified **Exceptions** view, and shares fingerprint grouping across trace and log exceptions so dual-emitted errors collapse into a single issue during migration. Note also that OneUptime skips plain-text body stack-trace scanning for logs written inside a span, making structured `exception.*` attributes mandatory when migrating exception events.

### 5. Collector OTTL Rules, Scrubbers, and Alerts Still Stuck on `spanevent`

If your Collector runs PII redaction, error normalization, or drop policies in `trace_statements` with `context: spanevent`, those rules will silently ignore migrated log-based events until you mirror them under `log_statements` with `context: log` and `log.event_name != ""`. The same applies to alert monitors or dashboards filtering on span event counts instead of log event names or span error status.

## Current SDK and Bridge Readiness (Verified December 2026)

SDK readiness varies across languages. Check your target runtimes before setting cutover dates:

| Language | Verified Latest Release | Logs API `event_name` & `exception` Support | SDK `EventToSpanEventBridge` Status | Key Version Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Node.js / TypeScript** | `@opentelemetry/api@1.10.0`, `@opentelemetry/sdk-logs@3.1.2`, `@opentelemetry/sdk-trace@3.1.2` | `logs.getLogger(...).emit({ eventName, exception, ... })`; `createLoggerConfigurator([{ pattern: "*", config: { traceBased: true } }])` | Custom `LogRecordProcessor` (declarative config throws not supported yet) | In JS v3, `logs` lives directly in `@opentelemetry/api` (`>=1.10.0`) and trace SDK packages consolidated into `@opentelemetry/sdk-trace@3.1.2` |
| **Python** | `opentelemetry-api` / `opentelemetry-sdk` `1.45.3` | `logger.emit(event_name=..., exception=...)` via `opentelemetry._logs` | Custom `LogRecordProcessor` (shown in Phase 3 below) | Public non-underscored `opentelemetry.logs` / `opentelemetry.sdk.logs` is staged on `main` for `1.46.0` |
| **Java** | `opentelemetry-java` `v1.68.0` | `LogRecordBuilder.setEventName` (since `1.50.0`), `setException` (since `1.60.0`) | Built-in `EventToSpanEventBridge.create()` in `opentelemetry-sdk-extension-incubator` + declarative config | Implements all four spec `v1.56.0` bridge invariants out of the box |
| **Go** | `opentelemetry-go` `v1.48.0` | `log.Record.SetEventName(string)` in `go.opentelemetry.io/otel/log` | Open prototype in `opentelemetry-go-contrib#8760` (`spaneventbridge`) | Explicit `context.Context` is required on `logger.Emit(ctx, rec)`, reducing accidental context loss |
| **.NET** | `opentelemetry-dotnet` `core-1.21.0` | `ILogger` EventId/structured state bridged to OTLP `LogRecord` | `AttachLogsToActivityEvent` in `OpenTelemetry.Extensions` contrib | Caps bridged events at 128 per `Activity` (separate from `OTEL_SPAN_EVENT_COUNT_LIMIT`) |

## The 5-Phase Zero-Blind-Spot Migration Playbook

Treat this as an infrastructure pipeline migration first and an application code refactor second.

```mermaid
flowchart TD
    P1["Phase 1: Audit addEvent, recordException, and Collector spanevent rules"]
    P2["Phase 2: Enable /v1/logs, mirror OTTL rules to log context, align sampling"]
    P3["Phase 3: Roll out dual-emit (logs/dup) or SDK EventToSpanEventBridge"]
    G1{"Do trace timelines, redaction, and exception alerts match?"}
    B1["Fix context propagation, flags filter, or keep EventToSpanEventBridge active"]
    P4["Phase 4: Migrate app code (Attributes / Child Spans / Log-Based Events)"]
    P5["Phase 5: Switch OTEL_SEMCONV_EXCEPTION_SIGNAL_OPT_IN=logs & retire spanevent rules"]

    P1 --> P2 --> P3 --> G1
    G1 -->|"No"| B1 --> P3
    G1 -->|"Yes"| P4 --> P5
```

### Phase 1: Audit Span Events, Collector Rules, and Disabled Log Exporters

Inventory three places before changing code: application call sites, Collector OTTL configs, and deployment manifests that disable OTLP logs.

```bash
#!/usr/bin/env bash
set -euo pipefail

TARGET_DIR="${1:-.}"

echo "=== 1. Application Span Event & RecordException calls ==="
grep -rnE \
  --include='*.ts' --include='*.tsx' --include='*.js' --include='*.mjs' \
  --include='*.py' --include='*.go' --include='*.java' --include='*.cs' \
  '\.(addEvent|add_event|AddEvent|recordException|record_exception|RecordException)\s*\(' \
  "$TARGET_DIR" || true

echo "=== 2. Collector OTTL rules referencing spanevent context ==="
grep -rnE \
  --include='*.yaml' --include='*.yml' \
  '(context:\s*spanevent|spanevent\.)' \
  "$TARGET_DIR" || true

echo "=== 3. Services with OTLP logs disabled or missing ==="
grep -rnE \
  --include='*.yaml' --include='*.yml' --include='*.env*' --include='Dockerfile*' \
  'OTEL_LOGS_EXPORTER\s*=\s*none|OTEL_EXPORTER_OTLP_TRACES_ENDPOINT' \
  "$TARGET_DIR" || true
```

Tag every discovered call site with one of three target labels from the decision matrix above: `attribute`, `child-span`, or `log-event`.

### Phase 2: Prepare `/v1/logs`, Dual-Context OTTL Redaction, and Sampling Filters

Upgrade your OpenTelemetry Collector first so it safely processes **both** legacy `Span.Events` and incoming log-based events (`log.event_name != ""`) simultaneously.

The configuration below was validated and runtime-tested on **`otel/opentelemetry-collector-contrib:0.166.0`**. Note two `v0.166.0` specifics: OTLP HTTP export uses the `otlp_http` exporter component name, and explicit OTTL context prefixes (`spanevent.attributes`, `log.event_name`, `log.flags`) eliminate parser rewrite warnings.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024

  # Keep BOTH spanevent and log contexts active during phased migration
  transform/migrate_events:
    error_mode: ignore
    trace_statements:
      - context: spanevent
        statements:
          - replace_pattern(spanevent.attributes["exception.message"], "Bearer\\s+[A-Za-z0-9._-]+", "Bearer [REDACTED]")
    log_statements:
      - context: log
        conditions:
          - log.event_name != ""
        statements:
          - replace_pattern(log.attributes["exception.message"], "Bearer\\s+[A-Za-z0-9._-]+", "Bearer [REDACTED]")

  # Head-sampled correlation filter: drop trace-bound non-error events whose parent trace
  # has the W3C SAMPLED bit (bit 0) unset. Checks flags == 0 (unsampled) and flags == 2
  # (unsampled + W3C random-trace-id flag bit 1). Preserves standalone logs and ERROR/FATAL events.
  filter/drop_unsampled_trace_events:
    error_mode: ignore
    logs:
      log_record:
        - 'log.event_name != "" and log.span_id != SpanID(0x0000000000000000) and (log.flags == 0 or log.flags == 2) and log.severity_number < SEVERITY_NUMBER_ERROR'

connectors:
  # Separate log-based events (non-empty event_name) from standard application logs
  routing/events:
    default_pipelines: [logs/standard]
    table:
      - context: log
        condition: log.event_name != ""
        pipelines: [logs/events]

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [transform/migrate_events, batch]
      exporters: [otlp_http/oneuptime]
    logs/ingress:
      receivers: [otlp]
      processors: [transform/migrate_events]
      exporters: [routing/events]
    logs/events:
      receivers: [routing/events]
      processors: [filter/drop_unsampled_trace_events, batch]
      exporters: [otlp_http/oneuptime]
    logs/standard:
      receivers: [routing/events]
      processors: [batch]
      exporters: [otlp_http/oneuptime]
```

Validate the config before deploying:

```bash
docker run --rm -e ONEUPTIME_TOKEN=test-token \
  -v "$PWD/otelcol-config.yaml:/etc/otel/config.yaml:ro" \
  otel/opentelemetry-collector-contrib:0.166.0 validate --config=/etc/otel/config.yaml
```

In our live runtime test against `otel/opentelemetry-collector-contrib:0.166.0` posting four OTLP/JSON log records to `/v1/logs`, the routing, redaction, and flag-filtering pipelines behaved as designed:

- `payment.retry_scheduled` (`WARN`, `flags: 3` = sampled + random bit) -> **kept** in `logs/events`.
- `payment.retry_scheduled` (`WARN`, `flags: 2` = unsampled + random bit) -> **dropped** by `filter/drop_unsampled_trace_events`.
- `payment.charge.exception` (`ERROR`, `flags: 0`, message containing `Bearer secret123`) -> **kept** in `logs/events` with `exception.message` redacted to `failed with Bearer [REDACTED]`.
- Plain application log (`INFO`, empty `eventName`, `flags: 0`) -> **routed untouched** to `logs/standard`.

If you export directly to OneUptime, verify your ingestion key and OTLP endpoint before rolling out SDK changes:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="https://oneuptime.com/otlp"
export OTEL_EXPORTER_OTLP_HEADERS="x-oneuptime-token=YOUR_ONEUPTIME_INGESTION_KEY"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_SERVICE_NAME="checkout-service"

curl -i -H "x-oneuptime-token: YOUR_ONEUPTIME_INGESTION_KEY" \
  https://oneuptime.com/otlp/v1/validate
```

### Phase 3: Enable Dual-Emit or the SDK Event-to-Span-Event Bridge

During transition, you have two official zero-blind-spot mechanisms depending on whether you are upgrading third-party instrumentations or preserving trace-only backend views:

1. **Dual-emit for OTel instrumentations:** Set `OTEL_SEMCONV_EXCEPTION_SIGNAL_OPT_IN=logs/dup` on canary deployments for instrumentations that support the semantic convention opt-in. Both legacy exception span events and log-based exception events are emitted side-by-side so you can verify backend correlation and alert parity before cutting over to `logs`. If you also have custom catch blocks, review [Avoid Duplicate Exception Events from Manual and Automatic Instrumentation](https://oneuptime.com/blog/post/2026-11-30-how-to-avoid-recording-the-same-exception-in-both-manual-and-automatic-span-events/view) so a single failure is not recorded twice at the same layer.
2. **SDK Event-to-Span-Event Bridge (Spec `v1.56.0`, PR #5006):** If your trace UI or tail-sampling pipeline still requires events embedded directly on the span envelope, attach the bridge `LogRecordProcessor`. In OpenTelemetry declarative configuration ([opentelemetry-configuration#588](https://github.com/open-telemetry/opentelemetry-configuration/pull/588), merged April 2026, available in file format `1.1`+), enable it like this:

```yaml
file_format: "1.2"
logger_provider:
  processors:
    - event_to_span_event_bridge/development:
    # Keep the batch OTLP log exporter below for dual-signal verification,
    # or remove it to emit bridged events on /v1/traces only.
    - batch:
        exporter:
          otlp_http:

tracer_provider:
  processors:
    - batch:
        exporter:
          otlp_http:
```

In Java (`opentelemetry-java v1.68.0`), register `EventToSpanEventBridge.create()` from `opentelemetry-sdk-extension-incubator`. In Python (`opentelemetry-sdk 1.45.3`), where the built-in bridge is not bundled yet, you can implement the exact four specification `v1.56.0` invariants in 25 lines:

```python
from opentelemetry import trace
from opentelemetry.sdk._logs import LogRecordProcessor, ReadWriteLogRecord


class EventToSpanEventBridgeProcessor(LogRecordProcessor):
    """Implements OTel Logs SDK Event-to-SpanEvent bridge rules (spec v1.56.0, PR #5006)."""

    def on_emit(self, log_record: ReadWriteLogRecord) -> None:
        rec = log_record.log_record
        if not rec.event_name:
            return
        if not rec.trace_id or not rec.span_id:
            return
        current_span = trace.get_current_span(rec.context)
        if not current_span.is_recording():
            return
        sc = current_span.get_span_context()
        if sc.trace_id != rec.trace_id or sc.span_id != rec.span_id:
            return
        ts = rec.timestamp or rec.observed_timestamp
        current_span.add_event(
            name=rec.event_name,
            attributes=dict(rec.attributes or {}),
            timestamp=ts,
        )

    def shutdown(self) -> None:
        pass

    def force_flush(self, timeout_millis: int = 30000) -> bool:
        return True
```

Verified live on Python 3.13 with `opentelemetry-sdk 1.45.3`: emitting `logger.emit(event_name="inventory.lock_acquired", ...)` plus an ordinary log line without `event_name` inside an active span bridges **only** `inventory.lock_acquired` onto `span.events` while letting both records flow onward to the log exporter (`BRIDGED_SPAN_EVENTS: [('inventory.lock_acquired', {'inventory.sku': 'SKU-42', 'inventory.wait_ms': 14})]`, `TOTAL_EXPORTED_LOGS: 2`).

### Phase 4: Migrate Application Code (Before and After)

Once `/v1/logs`, Collector rules, and backend correlation are verified, migrate custom instrumentation call sites. Keep four rules consistent across every language:

1. Always emit inside the active span context (or pass the captured `context` explicitly across async boundaries).
2. Set a stable, low-cardinality dot-separated `event_name` (and use `<operation>.exception` or `exception` for errors per semantic conventions).
3. Pass the native `exception` object when supported by your SDK so `exception.type`, `exception.message`, and `exception.stacktrace` are populated consistently.
4. Continue setting `span.setStatus(ERROR, message)` whenever the span's operation failed.

#### Node.js / TypeScript (`@opentelemetry/api@1.10.0`, `@opentelemetry/sdk-trace@3.1.2`, `@opentelemetry/sdk-logs@3.1.2`)

Note that in OpenTelemetry JS `v3.1.2`, `logs` and `SeverityNumber` are exported directly from `@opentelemetry/api`, `TracerProvider` lives in `@opentelemetry/sdk-trace`, and processor constructors take an options object (`{ exporter }`). Using `createLoggerConfigurator` with `traceBased: true` drops trace-bound events on unsampled spans right inside the SDK.

**Before (legacy Span Events):**

```typescript
import { trace, SpanStatusCode } from "@opentelemetry/api";

const tracer = trace.getTracer("checkout.service", "1.0.0");

export function chargeOrderLegacy() {
  return tracer.startActiveSpan("checkout.charge", (span) => {
    try {
      span.addEvent("payment.retry_scheduled", {
        "payment.attempt": 2,
        "payment.backoff_ms": 500,
      });

      throw new Error("gateway authorization timed out after 3000ms");
    } catch (err) {
      span.recordException(err as Error);
      span.setStatus({
        code: SpanStatusCode.ERROR,
        message: (err as Error).message,
      });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

**After (unified Log-Based Events + SDK `traceBased` sampling alignment):**

```typescript
import {
  context,
  logs,
  SeverityNumber,
  SpanStatusCode,
  trace,
} from "@opentelemetry/api";
import { AsyncLocalStorageContextManager } from "@opentelemetry/context-async-hooks";
import {
  BatchSpanProcessor,
  TracerProvider,
} from "@opentelemetry/sdk-trace";
import {
  BatchLogRecordProcessor,
  createLoggerConfigurator,
  LoggerProvider,
} from "@opentelemetry/sdk-logs";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { OTLPLogExporter } from "@opentelemetry/exporter-logs-otlp-http";

context.setGlobalContextManager(new AsyncLocalStorageContextManager().enable());

const tracerProvider = new TracerProvider({
  spanProcessors: [new BatchSpanProcessor({ exporter: new OTLPTraceExporter() })],
});
trace.setGlobalTracerProvider(tracerProvider);

const loggerProvider = new LoggerProvider({
  processors: [new BatchLogRecordProcessor({ exporter: new OTLPLogExporter() })],
  // Drop events attached to head-unsampled spans; keep standalone logs & sampled trace events
  loggerConfigurator: createLoggerConfigurator([
    {
      pattern: "checkout.*",
      config: { traceBased: true, minimumSeverity: SeverityNumber.INFO },
    },
  ]),
});
logs.setGlobalLoggerProvider(loggerProvider);

const tracer = trace.getTracer("checkout.service", "1.0.0");
const logger = logs.getLogger("checkout.service", "1.0.0");

export function chargeOrder() {
  return tracer.startActiveSpan("checkout.charge", (span) => {
    try {
      logger.emit({
        eventName: "payment.retry_scheduled",
        severityNumber: SeverityNumber.WARN,
        severityText: "WARN",
        body: "Retrying payment gateway authorization",
        attributes: {
          "payment.attempt": 2,
          "payment.backoff_ms": 500,
        },
      });

      throw new Error("gateway authorization timed out after 3000ms");
    } catch (err) {
      const error = err as Error;
      logger.emit({
        eventName: "payment.charge.exception",
        severityNumber: SeverityNumber.ERROR,
        severityText: "ERROR",
        exception: error,
        attributes: { "payment.provider": "stripe" },
      });
      span.setStatus({ code: SpanStatusCode.ERROR, message: error.message });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

When live-tested on Node.js `v26.13.1` with `@opentelemetry/api@1.10.0`, `@opentelemetry/sdk-trace@3.1.2`, and `@opentelemetry/sdk-logs@3.1.2` (using `InMemorySpanExporter` and `InMemoryLogRecordExporter`), the sampled span's two events exported with exact `traceId`/`spanId` parity and automatic `exception.*` attributes, an identical event inside an `AlwaysOffSampler` span was dropped at the SDK by `traceBased: true`, and an event emitted outside any active span exported with `traceId: null, spanId: null`:

```json
{"eventName":"payment.retry_scheduled","traceId":"c4e2db597182b4a8c57b800e4c08c80f","spanId":"27017046878d56d3","traceFlags":1,"severityText":"WARN","severityNumber":13,"body":"Retrying payment gateway authorization","attributes":{"payment.attempt":2,"payment.backoff_ms":500}}
{"eventName":"payment.charge.exception","traceId":"c4e2db597182b4a8c57b800e4c08c80f","spanId":"27017046878d56d3","traceFlags":1,"severityText":"ERROR","severityNumber":17,"attributes":{"payment.provider":"stripe","exception.type":"Error","exception.message":"gateway authorization timed out after 3000ms","exception.stacktrace":"Error: gateway authorization timed out after 3000ms..."}}
{"eventName":"payment.orphan_check","traceId":null,"spanId":null,"traceFlags":null,"severityText":"INFO","severityNumber":9,"body":"Emitted outside an active span","attributes":{}}
```

#### Python (`opentelemetry-api` & `opentelemetry-sdk` `1.45.3`)

In `opentelemetry-api 1.45.3`, import the Logs API from `opentelemetry._logs` (OpenTelemetry Python's public non-underscored `opentelemetry.logs` module is staged on `main` for `1.46.0`). Notice two Python-specific details: `logger.emit()` accepts `event_name` and `exception` directly as keyword arguments while automatically binding active span context, and `tracer.start_as_current_span()` defaults to `record_exception=True`, so pass `record_exception=False` on spans that re-raise exceptions to prevent the context manager from continuing to emit a legacy `exception` span event on exit.

**Before (legacy Span Events):**

```python
from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode

tracer = trace.get_tracer("checkout.service", "1.0.0")


def charge_order_legacy() -> None:
    with tracer.start_as_current_span("checkout.charge", record_exception=False) as span:
        span.add_event(
            "payment.retry_scheduled",
            {"payment.attempt": 2, "payment.backoff_ms": 500},
        )
        try:
            raise TimeoutError("gateway authorization timed out after 3000ms")
        except TimeoutError as exc:
            span.record_exception(exc, attributes={"payment.provider": "stripe"})
            span.set_status(Status(StatusCode.ERROR, str(exc)))
            raise
```

**After (unified Log-Based Events):**

```python
from opentelemetry import trace
# Note: opentelemetry._logs in 1.45.3; public opentelemetry.logs lands in 1.46.0
from opentelemetry._logs import SeverityNumber, get_logger
from opentelemetry.trace import Status, StatusCode

tracer = trace.get_tracer("checkout.service", "1.0.0")
logger = get_logger("checkout.service", "1.0.0")


def charge_order() -> None:
    with tracer.start_as_current_span("checkout.charge", record_exception=False) as span:
        logger.emit(
            event_name="payment.retry_scheduled",
            severity_number=SeverityNumber.WARN,
            severity_text="WARN",
            body="Retrying payment gateway authorization",
            attributes={"payment.attempt": 2, "payment.backoff_ms": 500},
        )
        try:
            raise TimeoutError("gateway authorization timed out after 3000ms")
        except TimeoutError as exc:
            logger.emit(
                event_name="payment.charge.exception",
                severity_number=SeverityNumber.ERROR,
                severity_text="ERROR",
                exception=exc,
                attributes={"payment.provider": "stripe"},
            )
            span.set_status(Status(StatusCode.ERROR, str(exc)))
            raise
```

Verified live on Python 3.13 (`opentelemetry-api 1.45.3`, `opentelemetry-sdk 1.45.3`), the span finishes with `StatusCode.ERROR` and zero legacy `span.events`, while both log records inherit the exact active `trace_id` and `span_id`, populate `exception.*` fields automatically, and carry `trace_flags: 3` (W3C `sampled` bit `0x01` + `random` bit `0x02`):

```json
{"event_name": "payment.retry_scheduled", "trace_id": "8d8d9e957421e3379b610c2536cc149a", "span_id": "0454bbc48648ff7c", "trace_flags": 3, "severity_text": "WARN", "severity_number": 13, "body": "Retrying payment gateway authorization", "attributes": {"payment.attempt": 2, "payment.backoff_ms": 500}}
{"event_name": "payment.charge.exception", "trace_id": "8d8d9e957421e3379b610c2536cc149a", "span_id": "0454bbc48648ff7c", "trace_flags": 3, "severity_text": "ERROR", "severity_number": 17, "body": null, "attributes": {"exception.type": "TimeoutError", "exception.message": "gateway authorization timed out after 3000ms", "exception.stacktrace": "Traceback (most recent call last)...", "payment.provider": "stripe"}}
```

### Phase 5: Verify Trace Timelines, Cut Over, and Retire Legacy Rules

Do not switch off dual-emit or remove `spanevent` Collector rules until every row in this verification checklist passes on production canary traffic:

| Layer | Verification Check | Pass Criterion |
| :--- | :--- | :--- |
| **SDK / App** | Inject a synthetic error and milestone event in staging | Exported `LogRecord` has non-empty `event_name`, valid `trace_id` and `span_id` matching the parent span, and parent span has `status = ERROR` |
| **Async Boundaries** | Trigger callbacks, promises, or thread-pool workers | Zero unexpected events arriving with empty `trace_id`/`span_id` for operations meant to appear on trace timelines |
| **Sampling Cost** | Compare log ingest GB/hour before and after rollout on a head-sampled service | Unsampled `INFO`/`WARN` trace events are dropped by `traceBased: true` or Collector `(log.flags == 0 or log.flags == 2)` filter |
| **Collector OTTL** | Send synthetic sensitive token in `exception.message` | Both `spanevent` and `log` contexts redact the token before export |
| **Backend Waterfall & Exceptions** | Open the canary trace in OneUptime (or your trace UI) | Correlated events appear alongside the span timeline; exceptions group into one issue in **Exceptions** without duplicate alert noise |
| **Alerts & SLOs** | Review every monitor and dashboard | Error-rate monitors read `span.status == ERROR` or log `event_name`, not deprecated `spanevent` counts |

Once every check passes for at least one full release cycle:

1. Switch instrumentations from `OTEL_SEMCONV_EXCEPTION_SIGNAL_OPT_IN=logs/dup` to `logs`.
2. Remove `EventToSpanEventBridge` once your trace UI renders correlated log-based events natively on the waterfall.
3. Keep `spanevent` OTTL redaction rules until Collector metrics confirm zero legacy `Span.Events` arrive from older deployed binaries or third-party services, then retire them cleanly.

## Verification Scope

Every technical claim and runnable example in this guide was checked against primary sources and local test runs as of December 2026:

- **Live-tested locally:** OpenTelemetry Collector Contrib `v0.166.0` (`validate` and live `/v1/logs` OTLP/JSON routing, OTTL redaction, and `flags == 0 or flags == 2` filtering), Node.js `v26.13.1` with `@opentelemetry/api@1.10.0`, `@opentelemetry/sdk-trace@3.1.2`, and `@opentelemetry/sdk-logs@3.1.2` (including `traceBased: true` drop verification and orphan context reproduction), Python `3.13` with `opentelemetry-api 1.45.3` and `opentelemetry-sdk 1.45.3` (including `logger.emit(event_name=..., exception=...)` and `EventToSpanEventBridgeProcessor`), and `bash -n` syntax validation for the audit script.
- **Verified against upstream documentation and source repositories:** OpenTelemetry March 17, 2026 blog announcement, OTEP 4430, OpenTelemetry Specification `v1.50.0` (`#4612`), `v1.56.0` (`#5006`), and `v1.63.0`, `opentelemetry-specification` issues `#4414` and `#4393`, `opentelemetry-configuration` PR `#588`, `semantic-conventions` (`exceptions-spans.md`, `exceptions-logs.md`), `opentelemetry-java v1.68.0`, `opentelemetry-go v1.48.0`, `opentelemetry-dotnet core-1.21.0`, and OneUptime OpenTelemetry documentation ([oneuptime.com/docs/en/telemetry/open-telemetry](https://oneuptime.com/docs/en/telemetry/open-telemetry)).

Migrating off the Span Event API does not mean giving up span-level debugging timelines. By moving static fields to span attributes, enabling `/v1/logs` and dual-context OTTL rules first, aligning W3C trace flags with your sampling strategy, and leaning on `logs/dup` or the `EventToSpanEventBridge` during transition, you gain real-time event flushing and native severity filtering without creating a single blind spot in production traces.
