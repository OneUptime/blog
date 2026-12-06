# How to Keep Request Tenant IDs Out of Process-Wide OpenTelemetry Resources

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Resource Attributes, Multi-Tenancy, Observability, OpenTelemetry Collector

Description: Keep OpenTelemetry Resources immutable for process identity while attaching request-scoped tenant IDs safely across traces, logs, metrics, and Collectors.

A shared multi-tenant API handles requests for thousands of customers inside the same Kubernetes pod. You want every span, log record, and latency breakdown tagged with the active tenant ID so on-call engineers can isolate noisy neighbors during an incident, without repeating `span.set_attribute(...)` in every handler.

Putting `tenant.id` into the OpenTelemetry `Resource` looks like the shortest path. In practice, it breaks in one of three ways: every span exports with no tenant ID at all, concurrent requests overwrite each other and leak Tenant B's ID onto Tenant A's spans, or per-tenant provider workarounds explode Prometheus `target_info` series, Grafana Loki streams, and OpenTelemetry Collector memory.

There is also a quieter backend risk highlighted in [Stack Overflow question 79072721](https://stackoverflow.com/questions/79072721/do-the-opentelemetry-spec-docs-recommend-require-otlp-consumer-behavior-for-attr): the OpenTelemetry specification intentionally does not force telemetry backends to ingest unrecognized custom Resource attributes. Some OTLP consumers accept every custom span, log, and metric attribute you send, yet silently ignore or drop Resource keys outside their built-in infrastructure allowlist.

The fix is architectural, not a hack around SDK immutability: keep `Resource` strictly immutable for process and infrastructure identity, carry verified tenant identity in request-scoped OpenTelemetry `Context`, stamp spans and logs automatically with processors, bound metric cardinality with Views and Exemplars, and push tenant-based routing to the OpenTelemetry Collector only when downstream storage truly requires isolation.

## Why Request Tenant IDs Do Not Belong on an OpenTelemetry Resource

The [OpenTelemetry Resource Data Model](https://opentelemetry.io/docs/specs/otel/resource/data-model/) defines a `Resource` as an immutable representation of the observed entity producing telemetry - a service instance, container, Kubernetes pod, or host. Its attributes identify the source of telemetry and must not change during the lifetime of that resource.

The [OpenTelemetry Resource SDK specification](https://opentelemetry.io/docs/specs/otel/resource/sdk/) enforces that lifecycle across all three signals:

- A `Resource` is bound to a `TracerProvider`, `MeterProvider`, or `LoggerProvider` when the provider is created, and that association cannot be changed afterward.
- Every span, metric stream, and log record emitted by that provider inherits the same `Resource`.
- Newer entity modeling in [`resource.proto` (`v1.12.0`)](https://github.com/open-telemetry/opentelemetry-proto/blob/v1.12.0/opentelemetry/proto/resource/v1/resource.proto) formalizes this via `entity_refs`, where identifying attributes must remain constant for the entity's lifetime.

On the wire, OTLP encodes that hierarchy directly. In [`trace.proto` (`v1.12.0`)](https://github.com/open-telemetry/opentelemetry-proto/blob/v1.12.0/opentelemetry/proto/trace/v1/trace.proto), a `TracesData` payload contains a list of `ResourceSpans`, each holding one `Resource` envelope wrapped around many `ScopeSpans` and individual `Span` messages. `ResourceLogs` and `ResourceMetrics` follow the exact same shape.

```mermaid
flowchart TD
    RES["Immutable Process Resource (1 per pod or process)"] --> RATTR["service.name, service.version, service.instance.id, deployment.environment.name, k8s.pod.name"]
    RES --> RS["ResourceSpans / ScopeSpans (/v1/traces)"]
    RES --> RL["ResourceLogs / ScopeLogs (/v1/logs)"]
    RES --> RM["ResourceMetrics / ScopeMetrics (/v1/metrics)"]

    RS --> SP1["Span A: acme.tenant.id = tenant-acme"]
    RS --> SP2["Span B: acme.tenant.id = tenant-globex"]

    RL --> LG1["Log A: acme.tenant.id = tenant-acme"]
    RL --> LG2["Log B: acme.tenant.id = tenant-globex"]

    RM --> DP["Metric DataPoints: bounded acme.tenant.tier = enterprise or starter"]
    DP --> EX["Exemplars: trace_id + filtered acme.tenant.id"]
```

When one process serves 5,000 tenants, the process identity does not change between HTTP requests. The tenant ID is a property of the *operation* being executed, not of the running binary.

| OTel Scope | Mutability | Cardinality Budget | OTLP Wire Placement | Safe for Multi-Tenant SaaS? |
| --- | --- | --- | --- | --- |
| `Resource` | Immutable after provider creation | Very low (1 per process/pod) | Outer `ResourceSpans`, `ResourceLogs`, `ResourceMetrics` envelope | Only for dedicated single-tenant deployments (1 pod = 1 tenant) |
| `InstrumentationScope` | Immutable per tracer/meter/logger | Very low (1 per library/module) | `ScopeSpans`, `ScopeLogs`, `ScopeMetrics` | No - identifies instrumentation code, not customers |
| `Span` and `LogRecord` attributes | Set per span or log event | High (safe for thousands of tenant IDs) | Inside each `Span` and `LogRecord` | Yes - primary home for exact `tenant.id` |
| `Metric` DataPoint attributes | Set per measurement | Strictly bounded (avoid raw tenant IDs at scale) | Inside `NumberDataPoint` / `HistogramDataPoint` | Use bounded `tenant.tier` or small allowlists |
| `Exemplar` filtered attributes | Sampled per bucket/window | Bounded by reservoir size | Attached to metric data points | Yes - preserves exact `tenant.id` + `trace_id` without series explosion |
| W3C `Baggage` | Immutable copy-on-write per `Context` | Per request (keep payload small) | HTTP/gRPC `baggage` header across internal hops | Only across trusted internal services after edge sanitization |

## Naming Your Tenant Attribute Without Colliding With Semantic Conventions

Before writing processors, choose an attribute key that will not clash with OpenTelemetry Semantic Conventions or surprise downstream backends.

Three common attribute names cause unnecessary friction in `semantic-conventions v1.45.0`:

1. **`enduser.id` is deprecated in core conventions.** The [Enduser registry (`v1.45.0`)](https://opentelemetry.io/docs/specs/semconv/registry/attributes/enduser/) marks `enduser.id` and `enduser.pseudo.id` as deprecated and moved to the client-side semantic conventions repository, with explicit PII warnings.
2. **`user.id` identifies an individual user, not a tenant.** The [User registry (`v1.45.0`)](https://opentelemetry.io/docs/specs/semconv/registry/attributes/user/) models an authenticated human or account principal. Many users belong to one tenant, so overloading `user.id` for organization IDs breaks user-level auditing.
3. **`app.tenant.id` sits inside an active OpenTelemetry namespace.** The [App registry (`v1.45.0`)](https://opentelemetry.io/docs/specs/semconv/registry/attributes/app/) now owns `app.*` for client-side application metadata (`app.build_id`, `app.installation.id`, `app.screen.id`). The [Semantic Conventions naming guidelines](https://opentelemetry.io/docs/specs/semconv/general/naming/) explicitly advise application developers *not* to place custom company attributes inside existing OpenTelemetry namespaces, because future convention additions can collide with your key.

Follow the naming specification's recommendation for custom application attributes: use lowercase dot-delimited `snake_case` under your company or reverse-domain prefix, such as `com.acme.tenant.id` (across vendor boundaries) or `acme.tenant.id` and `acme.tenant.tier` (inside your own platform). That also avoids collisions if you later verify custom key ingestion across multiple observability backends.

## Three Common Per-Tenant Resource Anti-Patterns and How Each Fails

Engineers rarely put tenant IDs in `Resource` because they disagree with the specification. They try it because they want automatic propagation across every signal. Inspecting pinned upstream SDK source code shows why every workaround breaks in production.

### Anti-Pattern 1: Reading `ContextVar` or `AsyncLocalStorage` Inside a `ResourceDetector`

In [`opentelemetry-python v1.46.1` (`sdk/resources/__init__.py`)](https://github.com/open-telemetry/opentelemetry-python/blob/v1.46.1/opentelemetry-sdk/src/opentelemetry/sdk/resources/__init__.py), `get_aggregated_resources()` runs every `ResourceDetector.detect()` once inside a temporary `ThreadPoolExecutor` and merges the results into a single `Resource`. [`TracerProvider.__init__()` (`sdk/trace/__init__.py`)](https://github.com/open-telemetry/opentelemetry-python/blob/v1.46.1/opentelemetry-sdk/src/opentelemetry/sdk/trace/__init__.py) stores that object once on `self._resource`. Go's [`NewTracerProvider` (`v1.48.0`)](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/sdk/trace/provider.go) does the exact same thing.

```python
import asyncio
from contextvars import ContextVar
from opentelemetry.sdk.resources import Resource, ResourceDetector, get_aggregated_resources
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter

request_tenant_var: ContextVar[str | None] = ContextVar("request_tenant", default=None)


class BrokenTenantResourceDetector(ResourceDetector):
    def detect(self) -> Resource:
        tenant = request_tenant_var.get()
        if not tenant:
            return Resource.get_empty()
        return Resource({"acme.tenant.id": tenant})


async def main() -> None:
    # Runs ONCE at startup while request_tenant_var is None
    detected = get_aggregated_resources(
        [BrokenTenantResourceDetector()],
        initial_resource=Resource.create({"service.name": "billing-api"}),
    )
    exporter = InMemorySpanExporter()
    provider = TracerProvider(resource=detected)
    provider.add_span_processor(SimpleSpanProcessor(exporter))
    tracer = provider.get_tracer("billing-api")

    async def handle_request(tenant_id: str) -> None:
        token = request_tenant_var.set(tenant_id)
        try:
            with tracer.start_as_current_span("charge_invoice"):
                await asyncio.sleep(0.01)
        finally:
            request_tenant_var.reset(token)

    await asyncio.gather(handle_request("tenant-acme"), handle_request("tenant-globex"))
    for span in exporter.get_finished_spans():
        print("acme.tenant.id" in span.resource.attributes, dict(span.resource.attributes))
    provider.shutdown()


asyncio.run(main())
```

Because `detect()` ran before any HTTP request arrived, `acme.tenant.id` is absent from every exported span. Worse, if you lazily initialize the provider inside the first request handler, every future tenant on that pod inherits the first tenant's ID until the pod restarts.

### Anti-Pattern 2: Mutating `resource.attributes` in Place Per Request

In `opentelemetry-python v1.46.1`, `Resource.__init__()` wraps attributes inside `BoundedAttributes(attributes=attributes, immutable=True)`. Attempting `resource.attributes["acme.tenant.id"] = "tenant-acme"` immediately raises:

```text
TypeError: Cannot mutate immutable BoundedAttributes
```

If someone bypasses that guard by reaching into private internals (such as `resource._attributes._dict`), the process shares one dictionary across every in-flight coroutine or thread. When Tenant A awaits a database query while Tenant B enters the same worker, Tenant B overwrites the shared map before Tenant A's span ends and exports:

```mermaid
sequenceDiagram
    autonumber
    participant TA as Request A (tenant-acme)
    participant TB as Request B (tenant-globex)
    participant RES as Shared Resource (Mutated)
    participant CTX as OTel Context + SpanProcessor

    Note over TA,RES: Broken Pattern - Mutating Shared Resource
    TA->>RES: Overwrite _dict[acme.tenant.id] = tenant-acme
    TA->>TA: Start Span A and await DB I/O
    TB->>RES: Overwrite _dict[acme.tenant.id] = tenant-globex
    TB->>TB: Start and finish Span B
    TA->>RES: Finish and serialize Span A
    RES-->>TA: Exports Span A with tenant-globex (Cross-tenant leak)

    Note over TA,CTX: Clean Pattern - Immutable Resource + Request Context
    TA->>CTX: Attach Context(tenant-acme) and start Span A
    CTX-->>TA: SpanProcessor.on_start stamps Span A = tenant-acme
    TB->>CTX: Attach Context(tenant-globex) and start Span B
    CTX-->>TB: SpanProcessor.on_start stamps Span B = tenant-globex
    TA->>TA: Finish Span A (isolated as tenant-acme)
```

In a live concurrency test with two overlapping coroutines (`tenant-acme` sleeping 30ms, `tenant-globex` sleeping 10ms), mutating the internal attribute dictionary leaked `('tenant-acme', 'tenant-globex')` on the very first run. That turns an observability shortcut into a customer data isolation bug.

### Anti-Pattern 3: Creating a `TracerProvider` or `MeterProvider` Per Tenant

To respect immutability while still stuffing `acme.tenant.id` into `Resource`, teams sometimes cache a map of `dict[tenant_id, TracerProvider]` and `dict[tenant_id, MeterProvider]`.

That breaks at three layers simultaneously:

- **Process exhaustion:** Each provider owns its own `BatchSpanProcessor` queue, background export worker thread or goroutine, periodic metric reader timer, and OTLP exporter client. Serving 2,000 active tenants in one pod creates thousands of threads, buffers, and idle sockets.
- **Shattered OTLP batching:** Instead of sending one compact `ResourceSpans` envelope holding 2,000 spans, the process sends 2,000 tiny single-tenant export requests with duplicated resource metadata.
- **Backend cardinality meltdowns:** Prometheus and Grafana Mimir emit a `target_info` series per unique Resource, and Loki creates streams from indexed Resource labels.

| Anti-Pattern | Why Developers Try It | Exact SDK / Runtime Failure Mode | Production Blast Radius |
| --- | --- | --- | --- |
| `ContextVar` / `AsyncLocalStorage` in `ResourceDetector` | Expect detector to run per request | Detectors execute once at provider creation; result is frozen on provider | Missing tenant IDs everywhere, or every customer attributed to first request's tenant |
| Mutating `resource._attributes` in place | Avoid creating multiple providers | Public API raises `TypeError`; private dict mutation races across requests | Silent cross-tenant data leakage in traces and logs during concurrent load |
| One `TracerProvider` / `MeterProvider` per tenant | Preserve Resource immutability with tenant key | Unbounded export workers, queues, timers, and fragmented OTLP payloads | Pod OOMKills, socket exhaustion, Prometheus `target_info` explosion, Loki stream spikes |

## How Downstream OTLP Backends Treat Resource vs Signal Attributes

Even if your SDK survived per-tenant Resources, downstream backends treat Resource attributes very differently from span, log, and metric attributes. The [OpenTelemetry Prometheus compatibility specification](https://opentelemetry.io/docs/specs/otel/compatibility/prometheus_and_openmetrics/) explicitly requires at most one `target_info` metric per unique `(job, instance)` pair. Breaking that invariant with per-tenant Resources either emits conflicting `target_info` series for the same pod or multiplies every metric series when resource attributes are promoted to labels.

| OTLP Consumer | How It Handles `Resource` Attributes | How It Handles `Span` / `Log` / `Metric` Attributes | Impact of Putting `tenant.id` in `Resource` |
| --- | --- | --- | --- |
| **OneUptime** (`https://oneuptime.com/otlp`) | Identifies services, hosts, and environments across signals | Indexes span and log attributes for direct filtering and correlation; routes isolated projects via Collector `x-oneuptime-token` | Fragments service instances unnecessarily; use span/log attributes for pooled tenants or Collector routing for dedicated projects |
| **Prometheus / Grafana Mimir** (`prometheus_remote_write` `v0.166.0`) | Generates `target_info` (enabled by default); [`resource_constant_labels`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/prometheusremotewriteexporter/README.md) (replacing deprecated `resource_to_telemetry_conversion`) copies matching resource keys onto every metric | Metric DataPoint attributes become time-series labels; filtered attributes remain on Exemplars | Violates 1 `target_info` per `(job, instance)` and multiplies every pod metric by N tenants if copied as constant labels |
| **Grafana Loki** (Native OTLP) | Keys in [`default_resource_attributes_as_index_labels`](https://grafana.com/docs/loki/latest/send-data/otel/) become indexed stream labels (`{...}`); others become structured metadata | Log attributes become structured metadata (searchable without creating streams) | Adding `tenant.id` to indexed resource labels causes stream explosion and ingester OOM |
| **Grafana Tempo** | Queried via `resource.*` in TraceQL; hard tenant isolation uses HTTP header `X-Scope-OrgID`, not Resource keys | Queried via `span.*` in TraceQL | Does not enforce multi-tenant isolation; still requires `X-Scope-OrgID` at ingestion |
| **ClickHouse** (`clickhouseexporter` `v0.166.0`) | Stored in `ResourceAttributes` (`Map(LowCardinality(String), String)`) with bloom-filter indexes ([`traces_table.sql`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/clickhouseexporter/internal/sqltemplates/traces_table.sql)) and optional text indexes on logs | Stored in `SpanAttributes` and `LogAttributes` maps with matching bloom-filter or text indexes | No query advantage over `SpanAttributes` / `LogAttributes`, while shattering upstream OTLP batching |
| **Legacy / Opinionated APM Backends** ([SO 79072721](https://stackoverflow.com/questions/79072721/do-the-opentelemetry-spec-docs-recommend-require-otlp-consumer-behavior-for-attr)) | Spec does not require ingesting unrecognized custom Resource keys; some backends silently discard them | Custom span, log, and metric attributes are ingested reliably | Tenant tags vanish silently from dashboards while appearing intact in Collector debug output |

If you are unsure whether a specific telemetry backend preserves custom Resource keys versus dropping them, run a typed canary test as shown in [Verify Backend Support for Custom OpenTelemetry Resource Attributes](https://oneuptime.com/blog/post/2026-11-24-how-to-verify-that-a-telemetry-backend-preserves-custom-opentelemetry-resource-attributes/view).

## Diagnostic Checklist: Detecting Tenant Leakage in Resources

Before refactoring instrumentation, verify whether tenant IDs are already leaking into `Resource` envelopes anywhere in your fleet.

### 1. Check for Multi-Series `target_info` Per Pod in Prometheus

If any service creates dynamic Resources per tenant (or a Collector runs `groupbyattrs` on metrics), a single `(job, instance)` emits more than one `target_info` series:

```promql
count by (job, instance) (target_info) > 1
```

Any non-empty result identifies a service instance violating the OpenTelemetry Prometheus `target_info` uniqueness rule.

### 2. Inspect Live OTLP Envelopes on a Staging Collector

Temporarily wire the `debug` exporter with `verbosity: detailed` on a staging Collector and inspect how many `ResourceSpans` envelopes arrive per batch:

```bash
grep -E "ResourceSpans #|acme\.tenant\.id|tenant\.id" /var/log/otel-collector.log | head -n 40
```

Healthy pooled multi-tenant telemetry shows one `ResourceSpans #0` envelope per service instance, with `acme.tenant.id` appearing strictly under `Span #N -> Attributes` and `LogRecord #N -> Attributes`, never under `Resource attributes`.

### 3. Audit Application Code for Provider Factories and Private Resource Access

Search your repositories for the three anti-patterns before deploying the fix:

```bash
rg -n "ResourceDetector|_attributes|TracerProvider\(|MeterProvider\(|LoggerProvider\(" src/
```

A multi-tenant application should construct one `TracerProvider`, one `MeterProvider`, and one `LoggerProvider` at process startup.

## The Clean Pattern: Immutable Resource + Context + Processors

The clean architecture separates static process identity from per-request tenant context across all three OpenTelemetry signals:

1. Build **one immutable `Resource`** at startup describing the process (`service.name`, `service.version`, `service.instance.id`, `deployment.environment.name`), keeping those attributes identical across traces, metrics, and logs (see [How to Use Resource Attributes Consistently Across Traces, Metrics, and Logs](https://oneuptime.com/blog/post/2026-02-06-otel-resource-attributes-signal-correlation/view)).
2. Resolve and verify the caller's tenant ID from your server-side authentication layer (JWT claim, session store, or mTLS certificate) - **never** from an untrusted client `baggage` header.
3. Store the verified `acme.tenant.id` and bounded `acme.tenant.tier` in OpenTelemetry `Context` (and W3C `Baggage` only for outbound calls inside your trusted service mesh).
4. Register a `SpanProcessor` and a `LogRecordProcessor` that copy tenant attributes automatically from `Context` onto every span and log record.
5. Protect metrics with a `View` that drops high-cardinality `acme.tenant.id` from time-series keys while preserving bounded `acme.tenant.tier` on the series and keeping `acme.tenant.id` on **Exemplars**.

### Step 1: Implement `TenantSpanProcessor` and `TenantLogRecordProcessor`

The following implementation is verified against `opentelemetry-api 1.46.1` and `opentelemetry-sdk 1.46.1`. Note two important `1.46.x` details from [`opentelemetry-python v1.46.1` (`sdk/logs/_internal/__init__.py`)](https://github.com/open-telemetry/opentelemetry-python/blob/v1.46.1/opentelemetry-sdk/src/opentelemetry/sdk/logs/_internal/__init__.py):

- Import from the stable **`opentelemetry.sdk.logs`** module (`opentelemetry.sdk._logs` is deprecated as of `1.46.0`).
- `LogRecordProcessor.shutdown()` receives `timeout_millis` during `atexit` cleanup, so accept `timeout_millis: float = 30000` in your signature to avoid shutdown `TypeError` exceptions.

```python
from typing import Any

from opentelemetry import baggage, context as otel_context
from opentelemetry.context import create_key
from opentelemetry.sdk.logs import LogRecordProcessor, ReadWriteLogRecord
from opentelemetry.sdk.trace import Span, SpanProcessor

TENANT_ID_ATTR = "acme.tenant.id"
TENANT_TIER_ATTR = "acme.tenant.tier"

TENANT_ID_CTX_KEY = create_key(TENANT_ID_ATTR)
TENANT_TIER_CTX_KEY = create_key(TENANT_TIER_ATTR)


class TenantSpanProcessor(SpanProcessor):
    """Automatically stamps every started span with verified tenant attributes."""

    def on_start(
        self,
        span: Span,
        parent_context: otel_context.Context | None = None,
    ) -> None:
        ctx = parent_context if parent_context is not None else otel_context.get_current()
        tenant_id = (
            otel_context.get_value(TENANT_ID_CTX_KEY, context=ctx)
            or baggage.get_baggage(TENANT_ID_ATTR, context=ctx)
        )
        tenant_tier = (
            otel_context.get_value(TENANT_TIER_CTX_KEY, context=ctx)
            or baggage.get_baggage(TENANT_TIER_ATTR, context=ctx)
        )
        if tenant_id:
            span.set_attribute(TENANT_ID_ATTR, str(tenant_id))
        if tenant_tier:
            span.set_attribute(TENANT_TIER_ATTR, str(tenant_tier))


class TenantLogRecordProcessor(LogRecordProcessor):
    """Automatically stamps every emitted log record with verified tenant attributes."""

    def on_emit(self, log_record: ReadWriteLogRecord) -> None:
        ctx = (
            log_record.log_record.context
            if log_record.log_record.context is not None
            else otel_context.get_current()
        )
        tenant_id = (
            otel_context.get_value(TENANT_ID_CTX_KEY, context=ctx)
            or baggage.get_baggage(TENANT_ID_ATTR, context=ctx)
        )
        tenant_tier = (
            otel_context.get_value(TENANT_TIER_CTX_KEY, context=ctx)
            or baggage.get_baggage(TENANT_TIER_ATTR, context=ctx)
        )
        attrs = log_record.log_record.attributes
        if attrs is not None:
            if tenant_id and TENANT_ID_ATTR not in attrs:
                attrs[TENANT_ID_ATTR] = str(tenant_id)
            if tenant_tier and TENANT_TIER_ATTR not in attrs:
                attrs[TENANT_TIER_ATTR] = str(tenant_tier)

    def shutdown(self, timeout_millis: float = 30000, **_kwargs: Any) -> None:
        return None

    def force_flush(self, timeout_millis: int = 30000) -> bool:
        return True
```

The exact same lifecycle hooks exist in other OpenTelemetry SDKs. In `opentelemetry-go v1.48.0`, implement `SpanProcessor.OnStart(parent context.Context, s sdktrace.ReadWriteSpan)` and `log.Processor.OnEmit(ctx context.Context, record *sdklog.Record) error` - Go's `OnEmit` documentation explicitly guarantees that synchronous modifications to `record` are visible to downstream batching and exporting processors.

### Step 2: Strip Untrusted Edge `baggage` Headers Before Attaching Context

The [OpenTelemetry Baggage API](https://opentelemetry.io/docs/specs/otel/baggage/api/) propagates user-defined key-value pairs across HTTP and gRPC hops via the W3C `baggage` header. That is convenient inside a trusted service mesh (see [How to Use Baggage to Pass Business Context Across Service Boundaries](https://oneuptime.com/blog/post/2026-02-06-baggage-pass-business-context-across-service-boundaries/view)), but dangerous at a public API gateway: an external client can send `baggage: acme.tenant.id=victim-tenant` to pollute another customer's telemetry or bypass dashboards.

Always strip incoming `baggage` headers at public edges before extracting trace context, then populate `Context` and outbound `Baggage` strictly from your server-authenticated tenant claims:

```python
from opentelemetry import baggage, context as otel_context, propagate


def attach_authenticated_tenant(
    incoming_headers: dict[str, str],
    verified_tenant_id: str,
    verified_tier: str,
    *,
    is_public_edge: bool = True,
) -> otel_context.Context:
    """
    Strip client-supplied W3C baggage at public boundaries so external callers
    cannot spoof tenant identity, then bind verified tenant attributes.
    """
    sanitized_headers = dict(incoming_headers)
    if is_public_edge:
        for header_name in list(sanitized_headers.keys()):
            if header_name.lower() == "baggage":
                del sanitized_headers[header_name]

    ctx = propagate.extract(sanitized_headers)
    ctx = otel_context.set_value(TENANT_ID_CTX_KEY, verified_tenant_id, context=ctx)
    ctx = otel_context.set_value(TENANT_TIER_CTX_KEY, verified_tier, context=ctx)

    # Safe to propagate internally over mTLS/private network hops
    ctx = baggage.set_baggage(TENANT_ID_ATTR, verified_tenant_id, context=ctx)
    ctx = baggage.set_baggage(TENANT_TIER_ATTR, verified_tier, context=ctx)
    return ctx
```

In your ASGI/FastAPI or WSGI middleware, attach the returned context with `token = otel_context.attach(ctx)` before invoking downstream handlers, and always call `otel_context.detach(token)` inside a `finally` block so context never bleeds across pooled worker tasks.

### Step 3: Bound Metric Cardinality With Views While Keeping Tenant Exemplars

Traces and logs handle tens of thousands of distinct `acme.tenant.id` values cleanly. Hot-path metrics do not: adding raw `acme.tenant.id` as a label on `http.server.request.duration` with 50 routes, 4 status classes, 12 histogram buckets, and 5,000 tenants produces 12 million active time series.

OpenTelemetry Metrics provides a built-in compromise documented in both the [Metrics SDK specification](https://opentelemetry.io/docs/specs/otel/metrics/sdk/) and [`opentelemetry-go v1.48.0` (`sdk/metric/view.go`)](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/sdk/metric/view.go): when a `View` filters an attribute out of a metric stream, the SDK keeps that dropped attribute on sampled **Exemplars** as `filtered_attributes` alongside `trace_id` and `span_id`.

```python
from opentelemetry.sdk.metrics import MeterProvider, TraceBasedExemplarFilter
from opentelemetry.sdk.metrics.export import MetricReader
from opentelemetry.sdk.metrics.view import View
from opentelemetry.sdk.resources import Resource


def build_meter_provider(
    process_resource: Resource,
    metric_reader: MetricReader,
) -> MeterProvider:
    # Keep active metric series bounded to route x tier (e.g., enterprise, pro, starter)
    # while still allowing acme.tenant.id to ride on sampled Exemplars.
    request_duration_view = View(
        instrument_name="http.server.request.duration",
        attribute_keys={"http.route", TENANT_TIER_ATTR},
        aggregation_cardinality_limit=2000,
    )

    return MeterProvider(
        resource=process_resource,
        metric_readers=[metric_reader],
        views=[request_duration_view],
        exemplar_filter=TraceBasedExemplarFilter(),
    )
```

When your handler records `request_duration.record(elapsed, attributes={"http.route": "/v1/invoices", "acme.tenant.tier": tier, "acme.tenant.id": tenant_id})` inside a sampled span:

- The aggregated histogram time series only stores `http.route` and `acme.tenant.tier` (bounded to route x tier combinations - two series across all customers in the example below - instead of thousands).
- Each sampled histogram bucket exemplar retains `filtered_attributes={"acme.tenant.id": "tenant-acme"}` plus `trace_id` and `span_id`, letting engineers click directly from a latency spike into the offending tenant's trace.

> Note: If an attribute contains sensitive PII rather than an opaque internal tenant ID, do not pass it to the metric instrument at all - or disable exemplars with `AlwaysOffExemplarFilter()` - because View filtering intentionally forwards dropped attributes onto exemplars.

## Routing and Promoting Tenant Attributes at the OpenTelemetry Collector Edge

Leaving `acme.tenant.id` off the application `Resource` does not stop you from isolating enterprise tenants into separate observability projects or multi-tenant storage partitions. Move that routing concern out of application SDKs and into the **OpenTelemetry Collector (`v0.166.0`)**.

```mermaid
flowchart LR
    APP["Shared Billing API Pods (1 Immutable Process Resource)"] -->|OTLP gRPC or HTTP| COL["OTel Collector Edge (v0.166.0)"]
    COL --> RT["routing Connector (Evaluates span and log acme.tenant.id)"]

    RT -->|tenant-acme| ACME["traces and logs/tenant_acme (Optional groupbyattrs) via otlp_http/oneuptime_acme"]
    RT -->|Default pooled tenants| POOL["traces and logs/shared (Resource untouched) via otlp_http/oneuptime_shared"]
    COL -->|Metrics bypass tenant split| MET["metrics pipeline via otlp_http/oneuptime_shared"]

    ACME --> OU1["Dedicated OneUptime Project or Tempo X-Scope-OrgID"]
    POOL --> OU2["Shared OneUptime Project (Filter by acme.tenant.id)"]
    MET --> OU2
```

### Configuration 1: Pooled Multi-Tenant Export to OneUptime (Simplest Default)

When all customers share one [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) project, you do not need `groupbyattrs` or `routing` at all. Export traces, logs, and metrics cleanly via `otlp_http` (note that in [`opentelemetry-collector v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md), `otlp_http` is the canonical exporter name and `otlphttp` is a deprecated alias):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128
  batch:
    send_batch_size: 2048
    timeout: 5s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
```

OneUptime preserves your immutable process `Resource` for service health and indexes `acme.tenant.id` on every span and log record so you can filter traces and logs by customer without exploding service entities.

### Configuration 2: Isolating Enterprise Tenants With `routing` Connector and Scoped `groupbyattrs`

Suppose enterprise contracts require `tenant-acme` to land in its own OneUptime project (with a dedicated `x-oneuptime-token`) or a dedicated Grafana Tempo/Loki org (`X-Scope-OrgID`), while all other customers stay in the pooled project.

Before wiring [`groupbyattrsprocessor` (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/groupbyattrsprocessor/README.md), check one critical detail in [`groupbyattrsprocessor/processor.go` (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/groupbyattrsprocessor/processor.go):

- When `groupbyattrs` promotes `acme.tenant.id` to the `Resource`, it **deletes** `acme.tenant.id` from each span's and log record's attributes (`deleteAttributes(requiredAttributes, span.Attributes())`).
- If you run `groupbyattrs` *before* routing across all incoming traffic, you shatter all pooled tenants into thousands of separate `ResourceSpans` envelopes and strip `acme.tenant.id` from their span attributes.

Instead, let [`routingconnector` (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) match directly on `span.attributes["acme.tenant.id"]` and `log.attributes["acme.tenant.id"]` using OTTL context inference. Keep pooled traffic completely untouched, and only promote `acme.tenant.id` with `groupbyattrs` on a dedicated branch if its destination explicitly requires a Resource-level tenant key. Never send `metrics` through `groupbyattrs/tenant_resource`:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128
  batch/post_route:
    send_batch_size: 2048
    timeout: 5s
  # Optional: promote acme.tenant.id to Resource ONLY on a dedicated branch
  # that explicitly expects a Resource attribute (removes key from span/log attrs).
  groupbyattrs/tenant_resource:
    keys:
      - acme.tenant.id
  # Optional: compact fragmented Resource envelopes on pooled traffic without
  # promoting any tenant key into Resource.
  groupbyattrs/compact_only:
    keys: []

connectors:
  routing/traces_by_tenant:
    default_pipelines: [traces/shared]
    table:
      - condition: span.attributes["acme.tenant.id"] == "tenant-acme"
        pipelines: [traces/tenant_acme]
  routing/logs_by_tenant:
    default_pipelines: [logs/shared]
    table:
      - condition: log.attributes["acme.tenant.id"] == "tenant-acme"
        pipelines: [logs/tenant_acme]

exporters:
  otlp_http/oneuptime_shared:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_SHARED_TOKEN}
  otlp_http/oneuptime_acme:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_ACME_TOKEN}
  # Example for dedicated Grafana Tempo/Loki org isolation:
  # otlp_http/tempo_acme:
  #   endpoint: https://tempo.internal:4318
  #   headers:
  #     X-Scope-OrgID: tenant-acme

service:
  pipelines:
    traces/in:
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [routing/traces_by_tenant]
    traces/tenant_acme:
      receivers: [routing/traces_by_tenant]
      processors: [batch/post_route, groupbyattrs/tenant_resource]
      exporters: [otlp_http/oneuptime_acme]
    traces/shared:
      receivers: [routing/traces_by_tenant]
      processors: [batch/post_route, groupbyattrs/compact_only]
      exporters: [otlp_http/oneuptime_shared]

    logs/in:
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [routing/logs_by_tenant]
    logs/tenant_acme:
      receivers: [routing/logs_by_tenant]
      processors: [batch/post_route, groupbyattrs/tenant_resource]
      exporters: [otlp_http/oneuptime_acme]
    logs/shared:
      receivers: [routing/logs_by_tenant]
      processors: [batch/post_route, groupbyattrs/compact_only]
      exporters: [otlp_http/oneuptime_shared]

    # Keep metrics out of tenant routing/groupbyattrs to protect target_info and cardinality
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch/post_route]
      exporters: [otlp_http/oneuptime_shared]
```

For deeper details on tuning `batch` and `groupbyattrs` compaction (`keys: []`) after fine-grained routing splits, see [Compact Resource Groups Split by Alpha OTel Routing Rules](https://oneuptime.com/blog/post/2026-12-01-how-to-compact-resource-groups-split-by-fine-grained-routes-in-the-alpha-opentelemetry-routing-connector/view).

### Configuration 3: When `headers_setter` Fits (and When It Does Not)

A common misconception is trying to use [`headers_setter` (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/README.md) to copy `resource.attributes["acme.tenant.id"]` into an outbound `X-Scope-OrgID` header. According to the extension's `v0.166.0` documentation, `headers_setter` does **not** read resource, span, metric, or log attributes:

- `from_context` reads incoming HTTP or gRPC transport metadata (requires `include_metadata: true` on the receiver and `metadata_keys` on the `batch` processor).
- `from_attribute` reads server-side authenticator attributes (`client.Info.Auth`), not telemetry payload attributes.

Use `headers_setter` when dedicated single-tenant pods or customer agents already send an authenticated OTLP transport header (for example `x-tenant-org`) to a shared gateway Collector:

```yaml
extensions:
  headers_setter/tenant_org:
    headers:
      - action: upsert
        key: X-Scope-OrgID
        from_context: x-tenant-org
        default_value: shared-pool

receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
        include_metadata: true

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128
  batch/by_org:
    metadata_keys:
      - x-tenant-org
    metadata_cardinality_limit: 200

exporters:
  otlp_http/tenant_gateway:
    endpoint: https://otlp-gateway.internal:4318
    auth:
      authenticator: headers_setter/tenant_org

service:
  extensions: [headers_setter/tenant_org]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch/by_org]
      exporters: [otlp_http/tenant_gateway]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch/by_org]
      exporters: [otlp_http/tenant_gateway]
```

## Decision Guide: Where Should Tenant Metadata Live?

Use this decision tree whenever a team asks where to attach tenant identifiers in a new service or Collector pipeline:

```mermaid
flowchart TD
    START["Need tenant visibility on telemetry"] --> Q1{"Does one process serve only 1 tenant for its entire lifetime?"}
    Q1 -->|Yes - Dedicated single-tenant pod| RESOK["Safe to set acme.tenant.id in startup Resource (OTEL_RESOURCE_ATTRIBUTES)"]
    Q1 -->|No - Shared multi-tenant process| SIG{"Which OpenTelemetry signal?"}

    SIG -->|Traces and Logs| Q2{"Need hard backend storage isolation per tenant?"}
    SIG -->|Metrics| MET["Do NOT put tenant.id in Resource or hot-path series; emit bounded acme.tenant.tier + View + Exemplars"]

    Q2 -->|No - Shared project or index| ATTR["Keep Resource process-wide; stamp acme.tenant.id via Context + SpanProcessor and LogRecordProcessor"]
    Q2 -->|"Yes - Dedicated OneUptime project or Tempo/Loki org"| EDGE["Keep SDK clean; route at OTel Collector via routing connector to dedicated exporters"]
    EDGE --> Q3{"Does that dedicated exporter require a Resource attribute?"}
    Q3 -->|Yes| GBA["Add groupbyattrs/tenant_resource ONLY on that dedicated branch (never on metrics)"]
    Q3 -->|No| DONE["Export directly with static x-oneuptime-token or X-Scope-OrgID header"]
```

## End-to-End Verification: Automated Concurrency and Leakage Test

Never rely on manual log inspection to prove multi-tenant telemetry isolation. Add an automated concurrency test to your CI suite that verifies four invariants simultaneously:

1. `acme.tenant.id` never appears in `Resource` on spans, logs, or metrics.
2. Spoofed client `baggage` headers are stripped at public edges.
3. Interleaved concurrent requests never leak one tenant's ID onto another tenant's spans or logs, including across internal service hops.
4. Metric data points stay bounded to `acme.tenant.tier` while exemplars preserve `acme.tenant.id` with trace correlation.

```python
import asyncio
from typing import Any

from opentelemetry import baggage, context as otel_context, propagate
from opentelemetry.baggage.propagation import W3CBaggagePropagator
from opentelemetry.context import create_key
from opentelemetry.propagators.composite import CompositePropagator
from opentelemetry.sdk.logs import LoggerProvider, LogRecordProcessor, ReadWriteLogRecord
from opentelemetry.sdk.logs.export import InMemoryLogRecordExporter, SimpleLogRecordProcessor
from opentelemetry.sdk.metrics import MeterProvider, TraceBasedExemplarFilter
from opentelemetry.sdk.metrics.export import InMemoryMetricReader
from opentelemetry.sdk.metrics.view import View
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import Span, SpanProcessor, TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator

TENANT_ID_ATTR = "acme.tenant.id"
TENANT_TIER_ATTR = "acme.tenant.tier"
TENANT_ID_CTX_KEY = create_key(TENANT_ID_ATTR)
TENANT_TIER_CTX_KEY = create_key(TENANT_TIER_ATTR)


class TenantSpanProcessor(SpanProcessor):
    def on_start(
        self,
        span: Span,
        parent_context: otel_context.Context | None = None,
    ) -> None:
        ctx = parent_context if parent_context is not None else otel_context.get_current()
        tenant_id = (
            otel_context.get_value(TENANT_ID_CTX_KEY, context=ctx)
            or baggage.get_baggage(TENANT_ID_ATTR, context=ctx)
        )
        tenant_tier = (
            otel_context.get_value(TENANT_TIER_CTX_KEY, context=ctx)
            or baggage.get_baggage(TENANT_TIER_ATTR, context=ctx)
        )
        if tenant_id:
            span.set_attribute(TENANT_ID_ATTR, str(tenant_id))
        if tenant_tier:
            span.set_attribute(TENANT_TIER_ATTR, str(tenant_tier))


class TenantLogRecordProcessor(LogRecordProcessor):
    def on_emit(self, log_record: ReadWriteLogRecord) -> None:
        ctx = (
            log_record.log_record.context
            if log_record.log_record.context is not None
            else otel_context.get_current()
        )
        tenant_id = (
            otel_context.get_value(TENANT_ID_CTX_KEY, context=ctx)
            or baggage.get_baggage(TENANT_ID_ATTR, context=ctx)
        )
        tenant_tier = (
            otel_context.get_value(TENANT_TIER_CTX_KEY, context=ctx)
            or baggage.get_baggage(TENANT_TIER_ATTR, context=ctx)
        )
        attrs = log_record.log_record.attributes
        if attrs is not None:
            if tenant_id and TENANT_ID_ATTR not in attrs:
                attrs[TENANT_ID_ATTR] = str(tenant_id)
            if tenant_tier and TENANT_TIER_ATTR not in attrs:
                attrs[TENANT_TIER_ATTR] = str(tenant_tier)

    def shutdown(self, timeout_millis: float = 30000, **_kwargs: Any) -> None:
        return None

    def force_flush(self, timeout_millis: int = 30000) -> bool:
        return True


def attach_authenticated_tenant(
    incoming_headers: dict[str, str],
    verified_tenant_id: str,
    verified_tier: str,
    *,
    is_public_edge: bool = True,
) -> otel_context.Context:
    sanitized_headers = dict(incoming_headers)
    if is_public_edge:
        for header_name in list(sanitized_headers.keys()):
            if header_name.lower() == "baggage":
                del sanitized_headers[header_name]

    ctx = propagate.extract(sanitized_headers)
    ctx = otel_context.set_value(TENANT_ID_CTX_KEY, verified_tenant_id, context=ctx)
    ctx = otel_context.set_value(TENANT_TIER_CTX_KEY, verified_tier, context=ctx)
    ctx = baggage.set_baggage(TENANT_ID_ATTR, verified_tenant_id, context=ctx)
    ctx = baggage.set_baggage(TENANT_TIER_ATTR, verified_tier, context=ctx)
    return ctx


async def verify_tenant_isolation() -> None:
    propagate.set_global_textmap(
        CompositePropagator([TraceContextTextMapPropagator(), W3CBaggagePropagator()])
    )

    process_resource = Resource.create(
        {
            "service.name": "billing-api",
            "service.version": "2.4.1",
            "service.instance.id": "billing-api-7d9c8f",
            "deployment.environment.name": "production",
        }
    )

    span_exporter = InMemorySpanExporter()
    tracer_provider = TracerProvider(resource=process_resource)
    tracer_provider.add_span_processor(TenantSpanProcessor())
    tracer_provider.add_span_processor(SimpleSpanProcessor(span_exporter))
    tracer = tracer_provider.get_tracer("billing-api")

    log_exporter = InMemoryLogRecordExporter()
    logger_provider = LoggerProvider(resource=process_resource)
    logger_provider.add_log_record_processor(TenantLogRecordProcessor())
    logger_provider.add_log_record_processor(SimpleLogRecordProcessor(log_exporter))
    logger = logger_provider.get_logger("billing-api")

    metric_reader = InMemoryMetricReader()
    duration_view = View(
        instrument_name="http.server.request.duration",
        attribute_keys={"http.route", TENANT_TIER_ATTR},
        aggregation_cardinality_limit=2000,
    )
    meter_provider = MeterProvider(
        resource=process_resource,
        metric_readers=[metric_reader],
        views=[duration_view],
        exemplar_filter=TraceBasedExemplarFilter(),
    )
    meter = meter_provider.get_meter("billing-api")
    request_duration = meter.create_histogram(
        name="http.server.request.duration",
        unit="s",
        description="Duration of HTTP server requests",
    )

    async def simulate_request(
        verified_tenant: str,
        verified_tier: str,
        delay: float,
    ) -> None:
        # Attacker attempts to spoof tenant identity via W3C baggage at the public edge
        spoofed_headers = {"baggage": f"{TENANT_ID_ATTR}=victim-999"}
        edge_ctx = attach_authenticated_tenant(
            spoofed_headers,
            verified_tenant,
            verified_tier,
            is_public_edge=True,
        )
        edge_token = otel_context.attach(edge_ctx)
        internal_headers: dict[str, str] = {}
        try:
            with tracer.start_as_current_span("POST /v1/invoices") as span:
                span.set_attribute("test.expected_tenant", verified_tenant)
                await asyncio.sleep(delay)
                logger.emit(
                    severity_text="INFO",
                    body="Invoice accepted",
                    attributes={"test.expected_tenant": verified_tenant},
                )
                request_duration.record(
                    delay,
                    attributes={
                        "http.route": "/v1/invoices",
                        TENANT_TIER_ATTR: verified_tier,
                        TENANT_ID_ATTR: verified_tenant,
                    },
                )
                propagate.inject(internal_headers)
        finally:
            otel_context.detach(edge_token)

        # Internal downstream service extracts verified baggage
        worker_ctx = propagate.extract(internal_headers)
        worker_token = otel_context.attach(worker_ctx)
        try:
            with tracer.start_as_current_span("ledger.commit") as worker_span:
                worker_span.set_attribute("test.expected_tenant", verified_tenant)
                logger.emit(
                    severity_text="INFO",
                    body="Ledger committed",
                    attributes={"test.expected_tenant": verified_tenant},
                )
        finally:
            otel_context.detach(worker_token)

    await asyncio.gather(
        *[simulate_request("tenant-acme", "enterprise", 0.015) for _ in range(10)],
        *[simulate_request("tenant-globex", "starter", 0.010) for _ in range(10)],
    )

    spans = span_exporter.get_finished_spans()
    logs = log_exporter.get_finished_logs()
    metrics_data = metric_reader.get_metrics_data()

    assert len(spans) == 40
    assert len(logs) == 40
    for s in spans:
        assert TENANT_ID_ATTR not in s.resource.attributes
        assert s.attributes[TENANT_ID_ATTR] == s.attributes["test.expected_tenant"]
        assert s.attributes[TENANT_ID_ATTR] != "victim-999"

    for record in logs:
        assert TENANT_ID_ATTR not in record.resource.attributes
        assert record.log_record.attributes[TENANT_ID_ATTR] == record.log_record.attributes["test.expected_tenant"]
        assert record.log_record.attributes[TENANT_ID_ATTR] != "victim-999"

    rm = metrics_data.resource_metrics[0]
    assert TENANT_ID_ATTR not in rm.resource.attributes
    data_points = [
        dp
        for sm in rm.scope_metrics
        for metric in sm.metrics
        for dp in metric.data.data_points
    ]
    assert len(data_points) == 2
    assert all(TENANT_ID_ATTR not in dp.attributes for dp in data_points)
    exemplars = [ex for dp in data_points for ex in dp.exemplars]
    assert len(exemplars) >= 2
    assert all(TENANT_ID_ATTR in ex.filtered_attributes for ex in exemplars)

    tracer_provider.shutdown()
    logger_provider.shutdown()
    meter_provider.shutdown()
    print(
        f"PASS: spans={len(spans)}, logs={len(logs)}, "
        f"metric_series={len(data_points)}, exemplars={len(exemplars)}"
    )


if __name__ == "__main__":
    asyncio.run(verify_tenant_isolation())
```

Run the test against `opentelemetry-api 1.46.1` and `opentelemetry-sdk 1.46.1`:

```bash
python3 verify_tenant_isolation.py
```

Expected output:

```text
PASS: spans=40, logs=40, metric_series=2, exemplars=2
```

Every span and log carries the exact authenticated tenant ID across concurrent tasks and internal service boundaries, the process-wide `Resource` remains strictly immutable and clean, spoofed edge headers are discarded, and metric cardinality stays flat at two tier series while exemplars preserve tenant-level drill-down.

## Summary

- **Keep `Resource` strictly process-wide and immutable.** Limit it to entity identity (`service.name`, `service.version`, `service.instance.id`, `deployment.environment.name`, `k8s.*`) unless one process is permanently dedicated to one tenant.
- **Namespace custom tenant attributes safely.** Avoid deprecated `enduser.id`, individual `user.id`, and the active `app.*` namespace; prefer an organization-scoped key such as `acme.tenant.id` and `acme.tenant.tier`.
- **Automate tagging with `Context` and processors, not per-tenant providers.** Strip untrusted `baggage` headers at public edges, attach server-authenticated tenant context per request, and let `SpanProcessor.on_start` and `LogRecordProcessor.on_emit` stamp every span and log record.
- **Protect metric cardinality with `View` and Exemplars.** Keep raw tenant IDs out of hot-path metric labels; aggregate by bounded `acme.tenant.tier` and use `TraceBasedExemplarFilter` so filtered tenant IDs remain attached to sampled exemplars.
- **Isolate enterprise tenants at the OpenTelemetry Collector edge.** Route directly on `span.attributes` and `log.attributes` with the `routing` connector to dedicated `otlp_http` exporters (such as separate OneUptime projects or `X-Scope-OrgID` gateways), and only promote tenant keys into `Resource` with `groupbyattrs` on a dedicated non-metric branch that explicitly needs it.
