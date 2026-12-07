# Generate Static Tenant Routing Tables for the Alpha OTel Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Telemetry Routing, Multi-Tenancy, Config Generation

Description: Generate deterministic OpenTelemetry routing connector tables from a tenant inventory, validate merged configs on v0.166.0, and roll out changes safely.

You run a shared OpenTelemetry Collector gateway (`otelcol-contrib v0.166.0`) that forwards traces, logs, and metrics for 25 enterprise tenants. Each customer needs its own [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) project ingestion key (`x-oneuptime-token`), some require an EU regional endpoint, and a few pay for different trace sampling rates. Every time a new tenant signs up or an old account churns, an engineer hand-edits a 700-line Collector YAML file - updating three `routing/<signal>` tables, adding an `otlp_http/<tenant>` exporter, and wiring three egress pipelines under `service.pipelines`.

One missed pipeline declaration breaks the Collector rollout immediately:

```text
failed to build pipelines: pipeline not found: missing consumer: "traces/tenant_globex_eu"
```

Worse, forgetting `default_pipelines` or pasting a duplicate condition does not even fail startup - it silently drops unmatched customer traffic or silently ignores the duplicate route with a single warning log line.

Naturally, teams ask why they cannot write a dynamic OTTL expression like `pipelines: [traces/${tenant_id}]` once and never touch the Collector config again. In `otelcol-contrib v0.166.0`, the alpha [`routing` connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) does not support dynamic pipeline lookup. Upstream [Issue #36809](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/36809) (dynamic pipeline IDs via OTTL) and [Issue #48895](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48895) (multitenant Kubernetes self-service) both remain open, and a contributor on `#36809` explicitly pointed to generating static routing rules via config management when consolidating tenants on a shared Collector. Meanwhile, community discussions like [r/OpenTelemetry's multitenancy tracing thread](https://www.reddit.com/r/OpenTelemetry/comments/1pk0il9/leveraging_multitenancy_for_tracing/) often blur two distinct patterns: dynamic header injection into a single shared backend vs hard pipeline isolation with separate credentials and endpoints.

This guide explains the exact `v0.166.0` architecture constraint behind static routing tables, shows when to generate static tables versus switching to `headers_setter` or dedicated Collectors, and gives you a complete, zero-drift Python generator plus CI validation workflow and safe two-phase tenant onboarding/offboarding rollout pattern.

> Note on verification: `generate_routing_config.py`, every adversarial input check, the multi-`--config` `confmap` merge, full `otelcol.Collector.DryRun` validation (the exact path run by `otelcol-contrib validate`), end-to-end runtime `ConsumeTraces`, `ConsumeLogs`, and `ConsumeMetrics` routing across `client_metadata`, `resource_attribute`, and `signal_attribute` modes, and live Prometheus `/metrics` exposition were executed locally against pinned `v0.166.0` Go modules (`otelcol`, `routingconnector`, `otlphttpexporter`, `probabilisticsamplerprocessor`, and `healthcheckextension`). Kubernetes rolling deployment and OpAMP rollout behaviors are verified against `otelcol v0.166.0` reload source code (`otelcol/collector.go`) and the `v0.166.0` `otelcol-contrib` `Dockerfile`.

## Why `routingconnector` Requires Static Pipelines Under the Hood (`v0.166.0`)

Four implementation details in `otelcol-contrib v0.166.0` dictate how any tenant-routing generator must behave.

### 1. All Target Pipelines Are Resolved Once at Startup

In [`connector/routingconnector/config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/config.go), every entry in `table` holds a static `Pipelines []pipeline.ID` slice alongside an optional `DefaultPipelines []pipeline.ID`. Each ID is unmarshaled through [`pipeline/pipeline.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pipeline/pipeline.go) (`<signal>/<name>`, max 1024 characters matching `^[^\pZ\pC\pS]+$`). There is no dynamic OTTL pipeline-lookup field.

When the Collector builds the connector graph, `newRouter` in [`connector/routingconnector/router.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/router.go) calls `registerDefaultConsumer` and `registerRouteConsumers` before a single span arrives:

- Every `pipeline.ID` in `default_pipelines` and `table[].pipelines` is passed to `consumerProvider(pipelineIDs...)`, which looks up a pre-built downstream consumer in the Collector's static DAG.
- If **any** referenced pipeline is missing from `service.pipelines` - or exists in `service.pipelines` without listing that exact `routing/<signal>` connector in its `receivers` - startup aborts with `errPipelineNotFound`.
- If `table` is empty (`len(c.Table) == 0`), `Config.Validate()` rejects the config with `errNoTableItems` (`invalid routing table: the routing table is empty`).
- Because each `routing` connector binds to a signal-scoped router, you **cannot** share one `routing` connector across `traces`, `logs`, and `metrics`; you must emit separate named connectors (`routing/traces`, `routing/logs`, `routing/metrics`), as detailed in [Share Alpha OTel Routing Across Signals Without Crossing Pipeline Types](https://oneuptime.com/blog/post/2026-12-03-share-otel-routing-connector-across-signals/view).

### 2. Duplicate Conditions Are Silently Ignored, and Missing `default_pipelines` Silently Drops Data

Two runtime behaviors in `v0.166.0` turn minor hand-editing mistakes into silent telemetry loss:

1. **Duplicate conditions**: In [`router.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/router.go), each parsed condition is keyed by `[resolvedContext] statementText`. If two table rows produce the same key, `registerRouteConsumers` logs a warning (`Statement ... already exists in the routing table, the route with target pipeline(s) ... will be ignored.`) and skips the second entry without failing validation.
2. **Unmatched payloads without `default_pipelines`**: In [`traces.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/traces.go) (and its `logs.go` / `metrics.go` counterparts), anything left unmatched after the table loop is passed to `groupAllTraces(groups, c.router.defaultConsumer, td)`. When `default_pipelines` is unset, `defaultConsumer` is `nil` and `groupAllTraces` returns immediately - dropping every record from newly onboarded, misspelled, or unknown tenants with zero error returned to the caller.

### 3. Linear `O(N)` Route Evaluation Favors Priority Ordering and `action: move`

Look at the hot loop inside `ConsumeTraces` in [`traces.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/traces.go):

```go
for i := 0; i < len(c.router.routeSlice) && td.ResourceSpans().Len() > 0; i++ {
    route := c.router.routeSlice[i]
    // Evaluates OTTL condition; moves or copies matched items into groups[route.consumer]
}
groupAllTraces(groups, c.router.defaultConsumer, td)
```

With the default `action: move`, matching items are moved out of `td` using zero-copy pointer swaps (`MoveTo`) rather than deep heap clones (`CopyTo`), and the loop exits early as soon as `td` is empty (see [Measure the Memory Cost of Copy Actions in the Alpha OTel Routing Connector](https://oneuptime.com/blog/post/2026-12-07-measure-memory-cost-copy-actions-otel-routing-connector/view) for benchmarks of `move` vs `copy`). Ordering high-volume tenants near the top of `table` short-circuits the linear scan for most batches, whereas unmatched traffic pays all `N` condition evaluations before hitting `default_pipelines`.

```mermaid
flowchart TD
    IN["Incoming Batch at routing/traces (otlp -> memory_limiter)"] --> R1{"Row 0 (Priority 10): tenant == acme?"}
    R1 -->|"Match (action: move)"| M1["Zero-copy MoveTo -> traces/tenant_acme"]
    M1 --> EMPTY1{"Batch now empty?"}
    EMPTY1 -->|"Yes (early exit)"| EXP1["Export to otlp_http/tenant_acme (OneUptime Project A)"]
    EMPTY1 -->|"No (mixed batch)"| R2
    R1 -->|"No match"| R2{"Row 1 (Priority 20): tenant == globex_eu?"}
    R2 -->|"Match (action: move)"| M2["Zero-copy MoveTo -> traces/tenant_globex_eu (25% sampler)"]
    R2 -->|"No match"| RN{"Remaining Active Tenant Rows (Linear O(N) Scan)"}
    RN -->|"Unmatched / Unknown / Draining Tenant"| DEF{"default_pipelines configured?"}
    DEF -->|"Yes (traces/quarantine)"| Q["Route to otlp_http/quarantine + Alert in OneUptime"]
    DEF -->|"No (defaultConsumer == nil)"| DROP["Silently Dropped (Zero Error Returned)"]
```

### 4. Where Tenant Identity Should Live on `v0.166.0`

In `v0.166.0`, the legacy `request` context is **deprecated** and emits startup warnings. Instead, choose one of three supported OTTL match modes depending on how your workloads run:

- **`client_metadata`** (`otelcol.client.metadata["x-tenant-id"][0] == "acme"`): Best when callers or an ingress gateway attach an HTTP header (`X-Tenant-Id`) or gRPC metadata (`x-tenant-id`) per OTLP export request. Note two verified `v0.166.0` details:
  1. In [`pkg/ottl/contexts/internal/ctxotelcol/client.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxotelcol/client.go), `otelcol.client.metadata["x-tenant-id"]` without `[0]` returns a `pcommon.Slice`, **not** a string. Always index `[0]` (which safely returns `nil` when the header is missing).
  2. In [`client/client.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/client/client.go), `client.Metadata` normalizes all keys with `strings.ToLower`, so `otelcol.client.metadata["x-tenant-id"][0]` matches both HTTP `X-Tenant-Id` and gRPC `x-tenant-id` when `include_metadata: true` is enabled on the `otlp` receiver.
- **`resource_attribute`** (`resource.attributes["acme.tenant.id"] == "acme"`): Use **only** for dedicated single-tenant pods or namespaces where one process serves one tenant.
- **`signal_attribute`** (`span.attributes["acme.tenant.id"]`, `log.attributes["acme.tenant.id"]`, `datapoint.attributes["acme.tenant.id"]`): Use when a shared multi-tenant application serves many customers from the same pod and keeps OpenTelemetry `Resource` strictly immutable (see [How to Keep Request Tenant IDs Out of Process-Wide OpenTelemetry Resources](https://oneuptime.com/blog/post/2026-12-06-keep-request-tenant-ids-out-of-opentelemetry-resources/view)).

## When to Generate Static Routing Tables vs Switch Architectures

Generating static routing tables is not the right answer at every scale. Before building a generator, verify which multi-tenant architecture matches your isolation requirements and tenant count.

```mermaid
flowchart TD
    START["Multi-Tenant Telemetry Routing Requirement"] --> Q1{"Need separate endpoints, per-tenant tokens (x-oneuptime-token), or per-tenant processors?"}
    Q1 -->|"No (single shared backend using X-Scope-OrgID)"| Q2{"Does tenant ID arrive in HTTP/gRPC metadata or auth extension?"}
    Q2 -->|"Yes"| HS["Use headers_setter Extension + Single Exporter (Scales to 1000s of Tenants, Zero Config Churn)"]
    Q2 -->|"No (only in span/log/resource attributes)"| Q3
    Q1 -->|"Yes"| Q3{"How many active tenants per Collector pool?"}
    Q3 -->|"~5 to ~100 tenants"| GEN["Generate Static routing Connector Tables from tenants.yaml (Multi-Config Merge + CI Validation)"]
    Q3 -->|"100 to 1,000+ tenants or strict blast-radius isolation"| SHARD["Shard Gateway Pools (<= 50-100 Tenants Each) or Dedicated Collector per Tenant"]
```

Notice the subtle limitation documented in [`extension/headerssetterextension/README.md`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/README.md) (`v0.166.0`): `headers_setter` can inject a dynamic header like `X-Scope-OrgID` via `from_context` (incoming HTTP/gRPC request metadata) or `from_attribute` (`client.Info.Auth` from a server-side auth extension), **not** from span, log, metric, or resource attributes. It also targets one single exporter URL and cannot hold distinct per-tenant `x-oneuptime-token` credentials, regional endpoints, or per-tenant sampling pipelines.

| Dimension | Generated Static `routing` Tables | `headers_setter` + Shared Backend | Sharded / Dedicated Collector per Tenant |
| --- | --- | --- | --- |
| **Sweet-spot tenant count** | ~5 to ~100 tenants per Collector pool | Hundreds to thousands of tenants | Hundreds to thousands (via Kubernetes Operator / sharding) |
| **Separate endpoints (US / EU residency)** | Yes - one `otlp_http/tenant_<id>` per tenant | No - single shared exporter endpoint | Yes - each Collector owns its own exporter config |
| **Separate auth keys (`x-oneuptime-token`)** | Yes - isolated `${env:TENANT_*_ONEUPTIME_TOKEN}` per exporter | No - single tenant ID header (`X-Scope-OrgID`) to one backend | Yes - isolated Kubernetes Secret per tenant pod |
| **Per-tenant processors (sampling, PII scrub)** | Yes - custom processor chain per `<signal>/tenant_<id>` | No - all tenants share one pipeline | Yes - full independent pipeline customization |
| **Config churn on onboarding** | Medium - automated PR/CI generation + rolling reload | Zero - new tenant works immediately via header | Medium - automated Operator CR / Helm release per tenant |
| **Memory and CPU scaling** | Linear `O(N)` route checks + `N` exporter `sending_queue` buffers | Constant `O(1)` pipelines and queues | Linear pod overhead, fully isolated per tenant |
| **Blast radius** | Shared pod memory; mitigated via per-tenant `queue_size` + `memory_limiter` | Shared pod memory and shared exporter queue | Complete CPU, memory, and restart isolation |

If you are onboarding 5 to 100 enterprise tenants into separate OneUptime projects or regional endpoints, a deterministic static generator gives you full isolation with minimal infrastructure sprawl. Once a single Collector pool approaches ~100 tenants (300 pipelines across three signals plus 100 independent `sending_queue` buffers), partition `tenants.yaml` by shard key (for example, `shard: pool-a`, `shard: pool-b`) and emit one `tenants-routing-<shard>.yaml` per Collector Deployment.

## Designing the Zero-Drift Config Generation Pipeline

The OpenTelemetry Collector natively supports merging multiple configuration files through repeated `--config` flags, as documented in the [OpenTelemetry Collector Configuration docs](https://opentelemetry.io/docs/collector/configuration/).

Inspecting [`confmap/internal/conf.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/internal/conf.go) and [`confmap/metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/metadata.yaml) at `v0.166.0` reveals a crucial merge rule: the `confmap.enableMergeAppendOption` feature gate is still `alpha` (disabled by default). Under default `koanf.Merge` behavior, **YAML maps merge recursively, whereas YAML lists overwrite**.

To guarantee clean, predictable merges with zero alpha feature gates, split ownership along disjoint map keys:

- **`base-collector.yaml` (hand-maintained by platform SREs)**: Owns `extensions`, `receivers`, shared `processors` (`memory_limiter`, `batch/default`), the fallback exporter (`otlp_http/quarantine`), and `service.extensions` / `service.telemetry`.
- **`tenants-routing.yaml` (100% generated, never hand-edited)**: Owns per-tenant `processors` (such as `probabilistic_sampler/tenant_<id>`), per-signal `connectors` (`routing/traces`, `routing/logs`, `routing/metrics`), per-tenant `exporters` (`otlp_http/tenant_<id>`), and all `service.pipelines`.

```mermaid
flowchart LR
    INV["tenants.yaml (Single Source of Truth)"] --> GEN["generate_routing_config.py (Regex Sanitization + Deterministic Sort + Graph Check)"]
    GEN --> FRAG["tenants-routing.yaml (Generated Fragment)"]
    BASE["base-collector.yaml (Static Base: Receivers, Quarantine, Telemetry)"] --> CI
    FRAG --> CI["CI Gate: Drift Check + Secret Key Audit + otelcol-contrib validate (--config x2)"]
    CI -->|"Pass"| ROLL["GitOps Immutable ConfigMap / OpAMP Staged Rollout"]
    ROLL --> COL["otelcol-contrib v0.166.0 Gateway"]
    COL -->|"acme"| OU1["OneUptime Project: acme (https://oneuptime.com/otlp)"]
    COL -->|"globex_eu (25% sampled)"| OU2["OneUptime Project: globex_eu (EU Endpoint)"]
    COL -->|"initech"| OU3["OneUptime Project: initech (https://oneuptime.com/otlp)"]
    COL -->|"unknown / draining"| OUQ["OneUptime Quarantine Project + Alert"]
```

### Inventory-to-Collector Component Mapping

Every field in `tenants.yaml` maps deterministically to Collector components and OTTL rules:

| `tenants.yaml` Field | Validation Rule | Generated Collector Artifact |
| --- | --- | --- |
| `routing.mode` + `routing.key` | `client_metadata`, `resource_attribute`, or `signal_attribute`; key matches `^[a-zA-Z0-9._-]{1,128}$` | OTTL condition format across every `routing/<signal>` table row |
| `tenants[].id` | `^[a-z0-9][a-z0-9_-]{1,47}$`, globally unique, cannot equal quarantine name | `otlp_http/tenant_<id>`, `<signal>/tenant_<id>`, and OTTL equality literal |
| `tenants[].status` | `active` or `draining` | `active` generates routes, exporters, and pipelines; `draining` removes routes so stray traffic lands in `quarantine` |
| `tenants[].priority` | Non-negative integer (lower = evaluated earlier) | Controls `table` row order inside `routing/<signal>` for early `action: move` exit |
| `tenants[].endpoint` | Strict `https://` URL with host and no whitespace | `exporters.otlp_http/tenant_<id>.endpoint` |
| `tenants[].token_env` | `^[A-Z][A-Z0-9_]{1,127}$` | `headers.x-oneuptime-token: ${env:<TOKEN_ENV>}` |
| `tenants[].signals` | Non-empty subset of `[traces, logs, metrics]` | Controls which `routing/<signal>` tables and `<signal>/tenant_<id>` pipelines include the tenant |
| `tenants[].queue_size` | Integer `10..50000` | `sending_queue.queue_size` (bounds per-tenant RAM footprint during backend slowdowns) |
| `tenants[].trace_sampling_percentage` | Optional float in `(0, 100]` | Adds `probabilistic_sampler/tenant_<id>` to `traces/tenant_<id>.processors` before `batch/default` |

### Step 1: Define `tenants.yaml`

Keep the inventory declarative, human-readable, and completely free of secrets (store only environment variable names, never raw OneUptime tokens):

```yaml
version: 1

routing:
  # Supported modes:
  # - client_metadata:    otelcol.client.metadata["<key>"][0] == "<id>"
  # - resource_attribute: resource.attributes["<key>"] == "<id>"
  # - signal_attribute:   span/log/datapoint.attributes["<key>"] == "<id>"
  mode: client_metadata
  key: x-tenant-id
  quarantine_pipeline_name: quarantine

tenants:
  - id: acme
    status: active
    priority: 10
    endpoint: https://oneuptime.com/otlp
    token_env: TENANT_ACME_ONEUPTIME_TOKEN
    signals: [traces, logs, metrics]
    queue_size: 2000

  - id: globex_eu
    status: active
    priority: 20
    endpoint: https://eu.oneuptime.example.com/otlp
    token_env: TENANT_GLOBEX_EU_ONEUPTIME_TOKEN
    signals: [traces, logs]
    trace_sampling_percentage: 25.0
    queue_size: 1000

  - id: initech
    status: active
    priority: 30
    endpoint: https://oneuptime.com/otlp
    token_env: TENANT_INITECH_ONEUPTIME_TOKEN
    signals: [traces, logs, metrics]
    queue_size: 500

  - id: soylent_legacy
    status: draining
    priority: 99
    endpoint: https://oneuptime.com/otlp
    token_env: TENANT_SOYLENT_LEGACY_ONEUPTIME_TOKEN
    signals: [traces, logs]
    queue_size: 500
```

Notice two intentional details in this inventory:

- `globex_eu` only subscribes to `traces` and `logs`, so it is omitted from `routing/metrics`. If an application accidentally emits metrics tagged `globex_eu`, they fall cleanly into `metrics/quarantine` rather than failing or leaking.
- `soylent_legacy` is in `status: draining` (Phase 1 offboarding). Its route and exporter are omitted from the generated config while its secret stays untouched until quarantine confirms zero lingering traffic.

### Step 2: Define the Static `base-collector.yaml`

Platform SREs maintain `base-collector.yaml`. Notice that `include_metadata: true` is set on both OTLP protocols for `client_metadata` mode, `batch/default` is placed **after** `routing/<signal>` (inside each per-tenant egress pipeline, never upstream of `routing`, so batches never mix tenants and request metadata is preserved intact), and `otlp_http/quarantine` uses the canonical `otlp_http` component type in `v0.166.0` (the legacy `otlphttp` alias is deprecated):

```yaml
extensions:
  health_check:
    endpoint: 0.0.0.0:13133

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        include_metadata: true
      http:
        endpoint: 0.0.0.0:4318
        include_metadata: true

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 75
    spike_limit_percentage: 20
  batch/default:
    send_batch_size: 512
    timeout: 5s

exporters:
  otlp_http/quarantine:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${env:QUARANTINE_ONEUPTIME_TOKEN}"
    sending_queue:
      enabled: true
      queue_size: 500

service:
  extensions: [health_check]
  telemetry:
    metrics:
      level: detailed
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
```

## Production-Ready Generator Script (`generate_routing_config.py`)

This script requires only Python 3.10+ and `PyYAML` (`pip install pyyaml`). It enforces five safety guarantees before emitting a single byte of YAML:

1. **OTTL injection and component ID sanitization**: `TENANT_ID_RE` (`^[a-z0-9][a-z0-9_-]{1,47}$`) rejects quotes, whitespace, slashes, and OTTL operators before string interpolation, while staying well within Collector [`component.ID`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/component/identifiable.go) and [`pipeline.ID`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pipeline/pipeline.go) constraints.
2. **Duplicate tenant detection**: Rejects duplicate IDs before `routingconnector` could silently drop a shadowed route.
3. **Zero-tenant safety**: Refuses an inventory with zero active tenants, and if a specific signal (say, `metrics`) has zero active subscribers, wires `metrics/quarantine` directly from `otlp` instead of emitting an invalid empty `routing/metrics` table (`errNoTableItems`).
4. **Deterministic diff-friendly output**: Sorts routing table rows by `(priority, id)` and component maps alphabetically by `id` so pull request diffs touch only the added or changed tenant.
5. **Internal graph self-check and `--check` CI mode**: Verifies every pipeline, receiver, processor, and exporter cross-reference before writing, and supports `--check` to fail CI if committed YAML drifts from `tenants.yaml`.

```python
#!/usr/bin/env python3
"""Generate a deterministic OpenTelemetry Collector routing fragment from tenants.yaml."""

from __future__ import annotations

import argparse
import difflib
import re
import sys
from pathlib import Path
from typing import Any
from urllib.parse import urlparse

import yaml

# Strict allowlists prevent OTTL quote/boolean injection, invalid Collector component IDs,
# and malformed environment variable placeholders.
TENANT_ID_RE = re.compile(r"^[a-z0-9][a-z0-9_-]{1,47}$")
KEY_RE = re.compile(r"^[a-zA-Z0-9._-]{1,128}$")
ENV_VAR_RE = re.compile(r"^[A-Z][A-Z0-9_]{1,127}$")
PIPELINE_NAME_RE = re.compile(r"^[a-z0-9][a-z0-9_-]{0,63}$")

VALID_SIGNALS = ("traces", "logs", "metrics")
VALID_MODES = ("client_metadata", "resource_attribute", "signal_attribute")
VALID_STATUSES = ("active", "draining")

SIGNAL_ATTR_PREFIX = {
    "traces": "span.attributes",
    "logs": "log.attributes",
    "metrics": "datapoint.attributes",
}

HEADER_COMMENT = (
    "# Code generated by generate_routing_config.py from tenants.yaml. DO NOT EDIT.\n"
    "# Merge with base-collector.yaml via:\n"
    "#   otelcol-contrib --config=file:base-collector.yaml --config=file:tenants-routing.yaml\n\n"
)


class InventoryError(ValueError):
    """Raised when tenants.yaml violates schema, security, or routing invariants."""


def validate_endpoint(endpoint: Any, tenant_id: str) -> str:
    if not isinstance(endpoint, str) or not endpoint.strip():
        raise InventoryError(f"tenant {tenant_id!r}: endpoint must be a non-empty URL string")
    if any(ch.isspace() for ch in endpoint):
        raise InventoryError(f"tenant {tenant_id!r}: endpoint contains whitespace")
    parsed = urlparse(endpoint)
    if parsed.scheme != "https" or not parsed.netloc:
        raise InventoryError(
            f"tenant {tenant_id!r}: endpoint {endpoint!r} must use https:// with a valid host"
        )
    return endpoint


def build_condition(mode: str, key: str, signal: str, tenant_id: str) -> str:
    # Both key and tenant_id are pre-validated against strict regexes with zero quotes/backslashes.
    if mode == "client_metadata":
        return f'otelcol.client.metadata["{key}"][0] == "{tenant_id}"'
    if mode == "resource_attribute":
        return f'resource.attributes["{key}"] == "{tenant_id}"'
    if mode == "signal_attribute":
        prefix = SIGNAL_ATTR_PREFIX[signal]
        return f'{prefix}["{key}"] == "{tenant_id}"'
    raise InventoryError(f"unsupported routing mode: {mode!r}")


def parse_and_validate_inventory(raw: Any) -> dict[str, Any]:
    if not isinstance(raw, dict):
        raise InventoryError("inventory root must be a YAML mapping")
    version = raw.get("version")
    if isinstance(version, bool) or version != 1:
        raise InventoryError(f"unsupported inventory version: {version!r} (expected 1)")

    routing = raw.get("routing")
    if not isinstance(routing, dict):
        raise InventoryError("missing or invalid 'routing' mapping")

    mode = routing.get("mode")
    if mode not in VALID_MODES:
        raise InventoryError(f"routing.mode must be one of {VALID_MODES}, got {mode!r}")

    key = routing.get("key")
    if not isinstance(key, str) or not KEY_RE.fullmatch(key):
        raise InventoryError(f"routing.key {key!r} must match {KEY_RE.pattern}")

    quarantine_name = routing.get("quarantine_pipeline_name", "quarantine")
    if not isinstance(quarantine_name, str) or not PIPELINE_NAME_RE.fullmatch(quarantine_name):
        raise InventoryError(
            f"routing.quarantine_pipeline_name {quarantine_name!r} must match {PIPELINE_NAME_RE.pattern}"
        )
    if quarantine_name == "in" or quarantine_name.startswith("tenant_"):
        raise InventoryError(
            f"routing.quarantine_pipeline_name {quarantine_name!r} collides with reserved pipeline prefix ('in' or 'tenant_*')"
        )

    raw_tenants = raw.get("tenants")
    if not isinstance(raw_tenants, list) or not raw_tenants:
        raise InventoryError("'tenants' must be a non-empty list")

    seen_ids: set[str] = set()
    validated_tenants: list[dict[str, Any]] = []

    for idx, entry in enumerate(raw_tenants):
        if not isinstance(entry, dict):
            raise InventoryError(f"tenants[{idx}] must be a mapping")

        tenant_id = entry.get("id")
        if not isinstance(tenant_id, str) or not TENANT_ID_RE.fullmatch(tenant_id):
            raise InventoryError(
                f"tenants[{idx}].id {tenant_id!r} rejected: must match {TENANT_ID_RE.pattern}"
            )
        if tenant_id == quarantine_name:
            raise InventoryError(f"tenant id {tenant_id!r} collides with quarantine pipeline name")

        normalized = tenant_id.lower()
        if normalized in seen_ids:
            raise InventoryError(f"duplicate tenant id detected: {tenant_id!r}")
        seen_ids.add(normalized)

        status = entry.get("status", "active")
        if status not in VALID_STATUSES:
            raise InventoryError(
                f"tenant {tenant_id!r}: status must be one of {VALID_STATUSES}, got {status!r}"
            )

        priority = entry.get("priority", 100)
        if isinstance(priority, bool) or not isinstance(priority, int) or priority < 0:
            raise InventoryError(f"tenant {tenant_id!r}: priority must be a non-negative integer")

        endpoint = validate_endpoint(entry.get("endpoint"), tenant_id)

        token_env = entry.get("token_env")
        if not isinstance(token_env, str) or not ENV_VAR_RE.fullmatch(token_env):
            raise InventoryError(
                f"tenant {tenant_id!r}: token_env {token_env!r} must match {ENV_VAR_RE.pattern}"
            )

        signals = entry.get("signals")
        if not isinstance(signals, list) or not signals:
            raise InventoryError(f"tenant {tenant_id!r}: signals must be a non-empty list")
        deduped_signals: list[str] = []
        for sig in signals:
            if sig not in VALID_SIGNALS:
                raise InventoryError(
                    f"tenant {tenant_id!r}: invalid signal {sig!r} (expected one of {VALID_SIGNALS})"
                )
            if sig not in deduped_signals:
                deduped_signals.append(sig)

        queue_size = entry.get("queue_size", 1000)
        if isinstance(queue_size, bool) or not isinstance(queue_size, int) or not (10 <= queue_size <= 50000):
            raise InventoryError(f"tenant {tenant_id!r}: queue_size must be an integer between 10 and 50000")

        trace_sampling = entry.get("trace_sampling_percentage")
        if trace_sampling is not None:
            if isinstance(trace_sampling, bool) or not isinstance(trace_sampling, (int, float)):
                raise InventoryError(f"tenant {tenant_id!r}: trace_sampling_percentage must be numeric")
            if not (0.0 < float(trace_sampling) <= 100.0):
                raise InventoryError(
                    f"tenant {tenant_id!r}: trace_sampling_percentage must be in (0, 100]"
                )
            trace_sampling = float(trace_sampling)

        validated_tenants.append(
            {
                "id": tenant_id,
                "status": status,
                "priority": priority,
                "endpoint": endpoint,
                "token_env": token_env,
                "signals": deduped_signals,
                "queue_size": queue_size,
                "trace_sampling_percentage": trace_sampling,
            }
        )

    active_tenants = [t for t in validated_tenants if t["status"] == "active"]
    if not active_tenants:
        raise InventoryError("inventory contains zero active tenants; refusing to generate empty routing config")

    return {
        "mode": mode,
        "key": key,
        "quarantine_pipeline_name": quarantine_name,
        "active_tenants": active_tenants,
    }


def generate_collector_fragment(inv: dict[str, Any]) -> dict[str, Any]:
    mode: str = inv["mode"]
    key: str = inv["key"]
    quarantine_name: str = inv["quarantine_pipeline_name"]
    active_tenants: list[dict[str, Any]] = inv["active_tenants"]

    # Deterministic table ordering: highest-priority (lowest number) first, then tenant id.
    ordered_tenants = sorted(active_tenants, key=lambda t: (t["priority"], t["id"]))
    # Alphabetical ordering for component maps minimizes git diff noise.
    alpha_tenants = sorted(active_tenants, key=lambda t: t["id"])

    processors: dict[str, Any] = {}
    connectors: dict[str, Any] = {}
    exporters: dict[str, Any] = {}
    pipelines: dict[str, Any] = {}

    for tenant in alpha_tenants:
        tid = tenant["id"]
        exporter_id = f"otlp_http/tenant_{tid}"
        exporters[exporter_id] = {
            "endpoint": tenant["endpoint"],
            "headers": {
                "x-oneuptime-token": f"${{env:{tenant['token_env']}}}",
            },
            "sending_queue": {
                "enabled": True,
                "queue_size": tenant["queue_size"],
            },
        }
        if tenant["trace_sampling_percentage"] is not None and "traces" in tenant["signals"]:
            proc_id = f"probabilistic_sampler/tenant_{tid}"
            processors[proc_id] = {
                "sampling_percentage": tenant["trace_sampling_percentage"],
            }

    for signal in VALID_SIGNALS:
        signal_tenants = [t for t in ordered_tenants if signal in t["signals"]]
        quarantine_pipeline = f"{signal}/{quarantine_name}"

        if not signal_tenants:
            # Avoid routingconnector errNoTableItems when zero active tenants subscribe to a signal.
            pipelines[quarantine_pipeline] = {
                "receivers": ["otlp"],
                "processors": ["memory_limiter", "batch/default"],
                "exporters": ["otlp_http/quarantine"],
            }
            continue

        router_id = f"routing/{signal}"
        table: list[dict[str, Any]] = []
        for tenant in signal_tenants:
            tid = tenant["id"]
            table.append(
                {
                    "condition": build_condition(mode, key, signal, tid),
                    "action": "move",
                    "pipelines": [f"{signal}/tenant_{tid}"],
                }
            )

        connectors[router_id] = {
            "error_mode": "ignore",
            "default_pipelines": [quarantine_pipeline],
            "table": table,
        }

        # Ingress pipeline: memory_limiter -> routing/<signal> (batch stays downstream so tenants never mix).
        pipelines[f"{signal}/in"] = {
            "receivers": ["otlp"],
            "processors": ["memory_limiter"],
            "exporters": [router_id],
        }

        # Catch-all quarantine pipeline for unknown, un-onboarded, or draining tenants.
        pipelines[quarantine_pipeline] = {
            "receivers": [router_id],
            "processors": ["batch/default"],
            "exporters": ["otlp_http/quarantine"],
        }

        for tenant in sorted(signal_tenants, key=lambda t: t["id"]):
            tid = tenant["id"]
            pipeline_procs: list[str] = []
            if signal == "traces" and tenant["trace_sampling_percentage"] is not None:
                pipeline_procs.append(f"probabilistic_sampler/tenant_{tid}")
            pipeline_procs.append("batch/default")

            pipelines[f"{signal}/tenant_{tid}"] = {
                "receivers": [router_id],
                "processors": pipeline_procs,
                "exporters": [f"otlp_http/tenant_{tid}"],
            }

    fragment: dict[str, Any] = {}
    if processors:
        fragment["processors"] = processors
    if connectors:
        fragment["connectors"] = connectors
    fragment["exporters"] = exporters
    fragment["service"] = {"pipelines": pipelines}

    verify_fragment_invariants(fragment)
    return fragment


def verify_fragment_invariants(fragment: dict[str, Any]) -> None:
    """Verify internal graph consistency before emitting YAML."""
    pipelines = fragment["service"]["pipelines"]
    exporters = set(fragment["exporters"].keys()) | {"otlp_http/quarantine"}
    processors = set(fragment.get("processors", {}).keys()) | {"memory_limiter", "batch/default"}
    connectors = fragment.get("connectors", {})

    for router_id, cfg in connectors.items():
        if not cfg.get("table"):
            raise InventoryError(f"connector {router_id!r} has an empty routing table")
        seen_conditions: set[str] = set()
        for row in cfg["table"]:
            cond = row["condition"]
            if cond in seen_conditions:
                raise InventoryError(f"connector {router_id!r} has duplicate condition {cond!r}")
            seen_conditions.add(cond)
            for target in row["pipelines"]:
                if target not in pipelines:
                    raise InventoryError(f"connector {router_id!r} references missing pipeline {target!r}")
                if router_id not in pipelines[target]["receivers"]:
                    raise InventoryError(f"pipeline {target!r} does not receive from {router_id!r}")
        for target in cfg.get("default_pipelines", []):
            if target not in pipelines:
                raise InventoryError(f"connector {router_id!r} default_pipelines missing {target!r}")
            if router_id not in pipelines[target]["receivers"]:
                raise InventoryError(f"default pipeline {target!r} does not receive from {router_id!r}")

    for pipe_id, pipe_cfg in pipelines.items():
        for proc in pipe_cfg.get("processors", []):
            if proc not in processors:
                raise InventoryError(f"pipeline {pipe_id!r} references undeclared processor {proc!r}")
        for exp in pipe_cfg.get("exporters", []):
            if exp not in exporters and exp not in connectors:
                raise InventoryError(f"pipeline {pipe_id!r} references undeclared exporter {exp!r}")


def render_yaml(fragment: dict[str, Any]) -> str:
    body = yaml.safe_dump(fragment, sort_keys=False, default_flow_style=False, width=120)
    return HEADER_COMMENT + body


def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--inventory", type=Path, required=True, help="Path to tenants.yaml")
    parser.add_argument("--output", type=Path, required=True, help="Path to generated tenants-routing.yaml")
    parser.add_argument(
        "--check",
        action="store_true",
        help="Fail with exit code 1 if --output differs from freshly generated YAML (for CI drift checks)",
    )
    args = parser.parse_args()

    try:
        raw = yaml.safe_load(args.inventory.read_text(encoding="utf-8"))
        inv = parse_and_validate_inventory(raw)
        fragment = generate_collector_fragment(inv)
        rendered = render_yaml(fragment)
    except (OSError, yaml.YAMLError, InventoryError) as exc:
        print(f"ERROR: {exc}", file=sys.stderr)
        return 1

    if args.check:
        if not args.output.exists():
            print(f"DRIFT: {args.output} does not exist. Run generator without --check.", file=sys.stderr)
            return 1
        existing = args.output.read_text(encoding="utf-8")
        if existing != rendered:
            diff = difflib.unified_diff(
                existing.splitlines(keepends=True),
                rendered.splitlines(keepends=True),
                fromfile=str(args.output),
                tofile="generated",
            )
            sys.stderr.writelines(diff)
            print("DRIFT: generated config does not match committed file.", file=sys.stderr)
            return 1
        print(f"OK: {args.output} is up to date ({len(inv['active_tenants'])} active tenants).")
        return 0

    args.output.write_text(rendered, encoding="utf-8")
    print(f"Generated {args.output} for {len(inv['active_tenants'])} active tenants.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Generated Output (`tenants-routing.yaml`)

Running `python3 generate_routing_config.py --inventory tenants.yaml --output tenants-routing.yaml` produces this exact deterministic Collector fragment:

```yaml
# Code generated by generate_routing_config.py from tenants.yaml. DO NOT EDIT.
# Merge with base-collector.yaml via:
#   otelcol-contrib --config=file:base-collector.yaml --config=file:tenants-routing.yaml

processors:
  probabilistic_sampler/tenant_globex_eu:
    sampling_percentage: 25.0
connectors:
  routing/traces:
    error_mode: ignore
    default_pipelines:
    - traces/quarantine
    table:
    - condition: otelcol.client.metadata["x-tenant-id"][0] == "acme"
      action: move
      pipelines:
      - traces/tenant_acme
    - condition: otelcol.client.metadata["x-tenant-id"][0] == "globex_eu"
      action: move
      pipelines:
      - traces/tenant_globex_eu
    - condition: otelcol.client.metadata["x-tenant-id"][0] == "initech"
      action: move
      pipelines:
      - traces/tenant_initech
  routing/logs:
    error_mode: ignore
    default_pipelines:
    - logs/quarantine
    table:
    - condition: otelcol.client.metadata["x-tenant-id"][0] == "acme"
      action: move
      pipelines:
      - logs/tenant_acme
    - condition: otelcol.client.metadata["x-tenant-id"][0] == "globex_eu"
      action: move
      pipelines:
      - logs/tenant_globex_eu
    - condition: otelcol.client.metadata["x-tenant-id"][0] == "initech"
      action: move
      pipelines:
      - logs/tenant_initech
  routing/metrics:
    error_mode: ignore
    default_pipelines:
    - metrics/quarantine
    table:
    - condition: otelcol.client.metadata["x-tenant-id"][0] == "acme"
      action: move
      pipelines:
      - metrics/tenant_acme
    - condition: otelcol.client.metadata["x-tenant-id"][0] == "initech"
      action: move
      pipelines:
      - metrics/tenant_initech
exporters:
  otlp_http/tenant_acme:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:TENANT_ACME_ONEUPTIME_TOKEN}
    sending_queue:
      enabled: true
      queue_size: 2000
  otlp_http/tenant_globex_eu:
    endpoint: https://eu.oneuptime.example.com/otlp
    headers:
      x-oneuptime-token: ${env:TENANT_GLOBEX_EU_ONEUPTIME_TOKEN}
    sending_queue:
      enabled: true
      queue_size: 1000
  otlp_http/tenant_initech:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:TENANT_INITECH_ONEUPTIME_TOKEN}
    sending_queue:
      enabled: true
      queue_size: 500
service:
  pipelines:
    traces/in:
      receivers:
      - otlp
      processors:
      - memory_limiter
      exporters:
      - routing/traces
    traces/quarantine:
      receivers:
      - routing/traces
      processors:
      - batch/default
      exporters:
      - otlp_http/quarantine
    traces/tenant_acme:
      receivers:
      - routing/traces
      processors:
      - batch/default
      exporters:
      - otlp_http/tenant_acme
    traces/tenant_globex_eu:
      receivers:
      - routing/traces
      processors:
      - probabilistic_sampler/tenant_globex_eu
      - batch/default
      exporters:
      - otlp_http/tenant_globex_eu
    traces/tenant_initech:
      receivers:
      - routing/traces
      processors:
      - batch/default
      exporters:
      - otlp_http/tenant_initech
    logs/in:
      receivers:
      - otlp
      processors:
      - memory_limiter
      exporters:
      - routing/logs
    logs/quarantine:
      receivers:
      - routing/logs
      processors:
      - batch/default
      exporters:
      - otlp_http/quarantine
    logs/tenant_acme:
      receivers:
      - routing/logs
      processors:
      - batch/default
      exporters:
      - otlp_http/tenant_acme
    logs/tenant_globex_eu:
      receivers:
      - routing/logs
      processors:
      - batch/default
      exporters:
      - otlp_http/tenant_globex_eu
    logs/tenant_initech:
      receivers:
      - routing/logs
      processors:
      - batch/default
      exporters:
      - otlp_http/tenant_initech
    metrics/in:
      receivers:
      - otlp
      processors:
      - memory_limiter
      exporters:
      - routing/metrics
    metrics/quarantine:
      receivers:
      - routing/metrics
      processors:
      - batch/default
      exporters:
      - otlp_http/quarantine
    metrics/tenant_acme:
      receivers:
      - routing/metrics
      processors:
      - batch/default
      exporters:
      - otlp_http/tenant_acme
    metrics/tenant_initech:
      receivers:
      - routing/metrics
      processors:
      - batch/default
      exporters:
      - otlp_http/tenant_initech
```

## Pre-Rollout Validation and Adversarial Testing on `v0.166.0`

Never trust a template or generator alone - validate **both** the inventory invariants and the merged Collector graph before any change reaches a cluster.

### Adversarial Inputs Caught Before YAML Generation

Running `generate_routing_config.py` against malformed or adversarial inventory entries stops every failure mode before a Collector YAML file is even written:

```text
[injection]   -> ERROR: tenants[0].id 'acme" or true' rejected: must match ^[a-z0-9][a-z0-9_-]{1,47}$
[duplicate]   -> ERROR: duplicate tenant id detected: 'acme'
[bad_url]     -> ERROR: tenant 'acme': endpoint 'http://oneuptime.com/otlp' must use https:// with a valid host
[bad_env]     -> ERROR: tenant 'acme': token_env 'bad-env-name' must match ^[A-Z][A-Z0-9_]{1,127}$
[zero_active] -> ERROR: inventory contains zero active tenants; refusing to generate empty routing config
```

That first test (`acme" or true`) is not theoretical: if an unvalidated CRM or self-service portal feeds tenant slugs into string-interpolated OTTL without allowlist validation, a crafted string breaks out of the quotes and turns the first routing rule into an always-true catch-all that siphons **every other customer's telemetry** into the attacker's project.

### Watch Out for Silent Empty Env Vars in `otelcol-contrib validate`

Testing `otelcol v0.166.0` `Collector.DryRun` locally reveals an important operational gotcha: when an environment variable like `${env:TENANT_ACME_ONEUPTIME_TOKEN}` is **unset**, `confmap`'s `env` provider expands it to an empty string `""` and `otelcol-contrib validate` still exits `0`. In production, that means a pod can pass config validation and start cleanly while shipping `x-oneuptime-token: ""` and receiving HTTP 401 errors on export.

To close that gap, add a secret-key audit step directly inside your CI gate alongside drift checking and `otelcol-contrib validate`:

```bash
#!/usr/bin/env bash
set -euo pipefail

INVENTORY="${1:-tenants.yaml}"
BASE_CONFIG="${2:-base-collector.yaml}"
GENERATED_CONFIG="${3:-tenants-routing.yaml}"
OTELCOL_IMAGE="${OTELCOL_IMAGE:-otel/opentelemetry-collector-contrib:0.166.0}"

echo "[1/3] Checking deterministic generation and zero drift..."
python3 generate_routing_config.py \
  --inventory "$INVENTORY" \
  --output "$GENERATED_CONFIG" \
  --check

echo "[2/3] Auditing required environment variable placeholders..."
required_vars=()
while IFS= read -r var; do
  [[ -n "$var" ]] && required_vars+=("$var")
done < <(
  grep -hoE '\$\{env:[A-Z][A-Z0-9_]+\}' "$BASE_CONFIG" "$GENERATED_CONFIG" \
    | sed -E 's/^\$\{env:([A-Z][A-Z0-9_]+)\}$/\1/' \
    | sort -u
)

if [[ "${#required_vars[@]}" -eq 0 ]]; then
  echo "ERROR: no secret env var placeholders found in $BASE_CONFIG or $GENERATED_CONFIG" >&2
  exit 1
fi

printf '  Required secret env vars (%d):\n' "${#required_vars[@]}"
printf '    - %s\n' "${required_vars[@]}"

if [[ -n "${SECRET_KEYS_FILE:-}" ]]; then
  missing=0
  for var in "${required_vars[@]}"; do
    if ! grep -qxF "$var" "$SECRET_KEYS_FILE"; then
      echo "ERROR: $var is referenced by Collector config but missing from $SECRET_KEYS_FILE" >&2
      missing=1
    fi
  done
  if [[ "$missing" -ne 0 ]]; then
    exit 1
  fi
fi

echo "[3/3] Validating merged Collector config on v0.166.0..."
if command -v otelcol-contrib >/dev/null 2>&1; then
  otelcol-contrib validate \
    --config="file:${BASE_CONFIG}" \
    --config="file:${GENERATED_CONFIG}"
else
  base_abs="$(cd "$(dirname "$BASE_CONFIG")" && pwd)/$(basename "$BASE_CONFIG")"
  gen_abs="$(cd "$(dirname "$GENERATED_CONFIG")" && pwd)/$(basename "$GENERATED_CONFIG")"
  docker run --rm \
    -v "${base_abs}:/etc/otel/base-collector.yaml:ro" \
    -v "${gen_abs}:/etc/otel/tenants-routing.yaml:ro" \
    "$OTELCOL_IMAGE" \
    validate \
    --config=file:/etc/otel/base-collector.yaml \
    --config=file:/etc/otel/tenants-routing.yaml
fi

echo "PASS: routing config is drift-free, secret-checked, and valid on v0.166.0."
```

Each validation layer closes a distinct failure class:

| Validation Layer | Failure Classes Caught | What It Still Misses Without the Other Layers |
| --- | --- | --- |
| **`generate_routing_config.py`** | OTTL injection, invalid component/pipeline chars, duplicate tenant IDs, non-HTTPS URLs, empty active tables, missing internal pipeline links | Upstream Collector schema breaking changes across `otelcol-contrib` upgrades; missing Kubernetes Secret keys |
| **`--check` + Secret Key Audit** | Manual edits to `tenants-routing.yaml` (drift), undeclared `${env:...}` secret keys that would silently expand to `""` | Subtle OTTL parser errors or Collector component type renames (e.g., `otlphttp` vs `otlp_http`) |
| **`otelcol-contrib validate` (`--config` x2)** | Real `confmap` merge conflicts, OTTL syntax validation in `routingconnector`, full DAG wiring (`service.Validate`), exporter/processor field checks | Empty/unset secret env vars; semantic mistakes like routing to the wrong tenant's OneUptime token |

### Verified `v0.166.0` DryRun and Runtime Routing Results

Running the exact `base-collector.yaml` + `tenants-routing.yaml` pair above through `otelcol v0.166.0` `Collector.DryRun` and `routingconnector@v0.166.0` `ConsumeTraces`, `ConsumeLogs`, and `ConsumeMetrics` confirms:

1. **Multi-config merge + `DryRun`**: Passed cleanly across all three match modes (`client_metadata`, `resource_attribute`, and `signal_attribute`, including `datapoint.attributes` inference for metrics), plus the zero-metrics-tenants edge case where `routing/metrics` is omitted and `metrics/quarantine` connects directly to `otlp`.
2. **Runtime routing behavior**: Sending four test batches into `routing/traces`, `routing/logs`, and `routing/metrics` produced exact isolation:
   - `x-tenant-id: acme` -> `traces/tenant_acme`, `logs/tenant_acme`, `metrics/tenant_acme` (`1` item each)
   - `X-Tenant-Id: globex_eu` (mixed-case HTTP header) -> `traces/tenant_globex_eu` and `logs/tenant_globex_eu` (`1` item each), while `globex_eu` metrics fell cleanly into `metrics/quarantine` because `globex_eu` only subscribes to traces and logs
   - `x-tenant-id: soylent_legacy` (draining tenant) -> `quarantine`
   - Missing header -> `quarantine`

```text
DRYRUN PASS [client_metadata_post]
DRYRUN PASS [resource_attribute]
DRYRUN PASS [signal_attribute]
DRYRUN PASS [zero_metrics_tenants]
RUNTIME TRACES [client_metadata]: acme=1 globex_eu=1 initech=0 quarantine=2
RUNTIME LOGS   [client_metadata]: acme=1 globex_eu=1 initech=0 quarantine=2
RUNTIME METRICS[client_metadata]: acme=1 initech=1 quarantine=2
RUNTIME TRACES [signal_attribute]: acme=1 globex_eu=1 initech=0 quarantine=2
RUNTIME LOGS   [signal_attribute]: acme=1 globex_eu=1 initech=0 quarantine=2
RUNTIME METRICS[signal_attribute]: acme=1 initech=1 quarantine=2
```

## Safe Rollout and Two-Phase Tenant Lifecycle Without Dropping Telemetry

Validating the file is only half the operational problem. Applying a new routing table to a live gateway without dropping telemetry requires understanding how `otelcol v0.166.0` actually reloads configuration.

### Why Blind `SIGHUP` Reloads Are Risky for Routing Changes

Inspecting [`otelcol/collector.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/collector.go) at `v0.166.0` shows that while the Collector listens for `SIGHUP`, `reloadConfiguration` only performs a non-disruptive partial reload when **receivers alone** change. Modifying `routing/*`, `exporters`, or `service.pipelines` falls through to a full in-process service restart:

1. `col.service.Shutdown(ctx)` runs **first**, closing the OTLP listeners and shutting down the active pipelines.
2. `col.setupConfigurationComponents(ctx)` parses and validates the new config **afterward**.
3. If anything fails during reload, `reloadConfiguration` returns the error and terminates the Collector process - leaving no running pipelines behind.

For zero-drop rollouts in production, use one of two patterns instead of sending `SIGHUP` to live gateway pods:

1. **Kubernetes Immutable ConfigMap + Rolling Deployment**: Render `base-collector.yaml` and `tenants-routing.yaml` into a ConfigMap with a content hash suffix (for example via Kustomize `configMapGenerator` or Helm checksum annotation), launch `otelcol-contrib` with `--config=file:/etc/otel/base-collector.yaml --config=file:/etc/otel/tenants-routing.yaml`, and roll the Deployment with `maxUnavailable: 0`, `maxSurge: 1`, a readiness probe hitting `health_check` (`:13133`), Kubernetes' native 10-second `preStop.sleep` hook (GA since Kubernetes 1.30 - avoid `exec: ["sh", "-c", "sleep 10"]`, because the official `otel/opentelemetry-collector-contrib:0.166.0` image is `FROM scratch` with no shell binary), and `terminationGracePeriodSeconds: 60` so every per-tenant `sending_queue` flushes cleanly.
2. **OpAMP Supervisor Staged Remote Config**: If you manage remote Collector fleets through an OpAMP control plane, push the rendered merged config through the OpAMP Supervisor so a bad config triggers automatic rollback rather than a downed gateway (see [How to Validate OpAMP Remote Configs Without a Stale effective.yaml](https://oneuptime.com/blog/post/2026-12-03-opamp-validate-remote-config-stale-effective/view) for verifying applied state cleanly).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: otel-gateway
spec:
  replicas: 3
  selector:
    matchLabels:
      app: otel-gateway
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: otel-gateway
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: otelcol
          image: otel/opentelemetry-collector-contrib:0.166.0
          args:
            - --config=file:/etc/otel/base-collector.yaml
            - --config=file:/etc/otel/tenants-routing.yaml
          envFrom:
            - secretRef:
                name: otel-tenant-oneuptime-tokens
          readinessProbe:
            httpGet:
              path: /
              port: 13133
            initialDelaySeconds: 5
            periodSeconds: 5
          lifecycle:
            preStop:
              sleep:
                seconds: 10
          volumeMounts:
            - name: otel-config
              mountPath: /etc/otel
              readOnly: true
      volumes:
        - name: otel-config
          configMap:
            name: otel-gateway-config-a1b2c3d4
```

### Safe Two-Phase Onboarding and Offboarding

Deleting a tenant's Secret or OneUptime ingestion key at the same moment you edit `tenants.yaml` is the fastest way to cause 401 floods or unrecoverable exporter queue retries. Separate credential lifecycle from routing-table lifecycle across two phases:

```mermaid
sequenceDiagram
    participant Ops as Platform / GitOps
    participant Sec as Secrets & OneUptime
    participant CI as CI Validation Gate
    participant GW as OTel Gateway Fleet
    participant Client as Tenant Workloads

    Note over Ops,Client: Safe Onboarding (Secrets First, Route Second, Traffic Third)
    Ops->>Sec: 1. Create OneUptime project + ingestion key and sync to K8s Secret
    Ops->>CI: 2. Add tenant (status: active) to tenants.yaml + regenerate YAML
    CI->>CI: 3. Drift check + Secret key audit + otelcol-contrib validate
    CI->>GW: 4. Rolling Deployment (maxUnavailable: 0, health_check ready)
    Client->>GW: 5. Enable x-tenant-id traffic -> lands cleanly in tenant OneUptime project

    Note over Ops,Client: Safe Two-Phase Offboarding (Drain Route First, Delete Secret Second)
    Ops->>CI: 6. Phase 1: Set status: draining in tenants.yaml + regenerate YAML
    CI->>GW: 7. Rolling Deployment removes tenant route (secret stays intact for instant rollback)
    Client-->>GW: 8. Any lingering traffic routes to quarantine + fires OneUptime alert
    Ops->>Ops: 9. Wait 24-72h until quarantine hits == 0 for draining tenant
    Ops->>CI: 10. Phase 2: Delete tenant from tenants.yaml, then delete K8s Secret & OneUptime key
```

| Lifecycle Stage | Exact Action | Verification Signal | Failure Mode Prevented |
| --- | --- | --- | --- |
| **Onboard Step 1** | Provision OneUptime project, create ingestion key, sync `TENANT_<ID>_ONEUPTIME_TOKEN` into K8s Secret | Secret key exists in cluster and `SECRET_KEYS_FILE` | Collector starts with empty `""` token and gets HTTP 401 storms |
| **Onboard Step 2** | Add tenant to `tenants.yaml` (`status: active`), run `generate_routing_config.py`, open PR | `validate-routing.sh` passes (drift + secret audit + `v0.166.0` `validate`) | Typo in pipeline ID, OTTL injection, or missing exporter breaks rollout |
| **Onboard Step 3** | Roll out immutable ConfigMap with `maxUnavailable: 0` and readiness probe | New pods ready; old pods drain gracefully via `preStop.sleep` + `SIGTERM` | Connection resets and dropped `sending_queue` batches during reload |
| **Offboard Phase 1** | Change tenant to `status: draining`, regenerate, and roll out (keep Secret intact) | Residual traffic from stale SDKs appears in `quarantine` instead of failing | Hard-cutting a live workload before owners finish migrating |
| **Offboard Phase 2** | After 24-72h of zero quarantine hits for that tenant, remove entry from `tenants.yaml`, then revoke OneUptime key and delete K8s Secret | `otelcol_exporter_send_failed_spans` remains flat (`rate == 0`) across fleet | Orphaned credentials left in Secrets or premature 401 retry loops |

## Operational Guardrails and Monitoring in OneUptime

Once static tenant tables are generated automatically, three operational metrics tell you when a gateway pool needs tuning or sharding. Note that `otelcol v0.166.0`'s Prometheus telemetry reader defaults `without_type_suffix: true` and `without_units: true`, so counters omit the `_total` suffix and Collector RSS is exposed as `otelcol_process_memory_rss`:

1. **Quarantine traffic spike (missing or misconfigured tenant ID)**: Any non-zero rate on `otlp_http/quarantine` means a client is sending an un-onboarded, misspelled, or draining tenant ID. Alert on it immediately in [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) using the Collector's Prometheus telemetry endpoint (`:8888`) - and add parallel alerts for `otelcol_exporter_sent_log_records` and `otelcol_exporter_sent_metric_points`:

```promql
sum(rate(otelcol_exporter_sent_spans{exporter="otlp_http/quarantine"}[5m])) > 0
```

2. **Per-tenant `sending_queue` saturation (noisy-neighbor isolation)**: Because each tenant has an isolated exporter (`otlp_http/tenant_<id>`), you can pinpoint exactly which customer's backend or ingestion key is backing up without affecting others:

```promql
otelcol_exporter_queue_size{exporter=~"otlp_http/tenant_.*"}
  / otelcol_exporter_queue_capacity{exporter=~"otlp_http/tenant_.*"} > 0.8
```

3. **Memory pressure and scaling ceiling**: Each active tenant adds up to three pipelines (`traces`, `logs`, `metrics`), one `otlp_http` client connection pool, and its configured `sending_queue` capacity. Watch `otelcol_processor_memory_limiter_refused_spans` from `memory_limiter` and Collector RSS (`otelcol_process_memory_rss`). As a practical rule of thumb, keep each gateway pool at **50 to 100 active tenants**; beyond that, add a `shard` field to `tenants.yaml` and a `--shard <name>` filter flag to `generate_routing_config.py`, then emit one routing fragment per Collector pool behind an L7 ingress or Envoy header route.

## Summary

Until upstream issues `#36809` and `#48895` introduce dynamic pipeline resolution into the OpenTelemetry Collector, teams running multi-tenant gateways with per-tenant OneUptime credentials, regional endpoints, or per-tenant processors should treat static `routing` connector YAML as a compiled build artifact - never a hand-edited config file:

- Choose **`headers_setter`** when all tenants hit one shared backend via a single `X-Scope-OrgID` header, **generated static `routing` tables** for 5 to 100 tenants needing hard credential/endpoint/processor isolation, and **sharded or dedicated Collectors** beyond ~100 tenants.
- Keep platform infrastructure in `base-collector.yaml` and generate a disjoint `tenants-routing.yaml` fragment merged via `--config=file:base-collector.yaml --config=file:tenants-routing.yaml`.
- Sanitize tenant IDs with strict allowlist regexes to block OTTL injection, emit separate per-signal routers (`routing/traces`, `routing/logs`, `routing/metrics`) with `action: move` and mandatory `default_pipelines` quarantine, and run drift checks, secret-key audits, and `otelcol-contrib validate` in CI.
- Roll out via immutable Kubernetes ConfigMaps (`maxUnavailable: 0`) or OpAMP rather than blind `SIGHUP`, and offboard tenants in two phases (`draining` -> quarantine zero-traffic verification -> secret removal) so telemetry is never silently lost.
