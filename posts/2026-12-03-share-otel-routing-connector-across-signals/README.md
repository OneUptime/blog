# Share Alpha OTel Routing Across Signals Without Crossing Pipeline Types

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Routing Connector, OTTL, Observability

Description: Why one alpha OpenTelemetry routing connector fails across traces, metrics, and logs in v0.166.0, when sharing works, and how to split named routers cleanly.

An OpenTelemetry Collector gateway lets you share a single `otlp` receiver, a single `otlp_http` exporter, and even a single `forward` connector across `traces`, `metrics`, and `logs` pipelines. Naturally, teams try the same pattern with the alpha routing connector when routing all three signals by the same environment or tenant attribute (as asked in [opentelemetry-collector-contrib#43897](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/43897)).

Running `otelcol-contrib validate` immediately rejects the shared router:

```text
Error: failed to build pipelines: pipeline not found: missing consumer: "traces/non-prod"; missing consumer: "metrics/non-prod"
```

And if a config accidentally wires `routing` across mismatched pipeline types (for example, exporting from a `logs` pipeline into a `traces` pipeline, as in [opentelemetry-collector-contrib#35762](https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/35762)), validation fails even earlier:

```text
Error: failed to build pipelines: connector "routing" used as exporter in [logs/in] pipeline but not used in any supported receiver pipeline
```

The short answer for **otelcol-contrib v0.166.0**, where the [routing connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) remains **alpha** for traces, metrics, and logs, is strict: **you cannot share one `routing` connector instance across different telemetry signals**, even when your OTTL conditions only inspect `resource.attributes`. You *can* share one named `routing/<signal>` instance across multiple pipelines of the **same** signal, and you can share the OTTL condition expression across separate named routers (`routing/traces`, `routing/metrics`, `routing/logs`) using YAML anchors so you only maintain the rule in one place.

Every validation error, silent runtime edge case, and multi-signal routing output below was reproduced locally against `otelcol-contrib v0.166.0`.

## Why one routing connector cannot span signals in v0.166.0

Two separate layers in the Collector explain why `routing` fails across signals while other connectors like `forward` or `count` succeed.

### Layer 1: Same-signal factory pairs and graph splitting

Every OpenTelemetry connector declares which `(exporter pipeline type -> receiver pipeline type)` pairs it supports (see the core [Connectors README](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/connector/README.md#supported-data-types)). In [connector/routingconnector/factory.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/factory.go#L134-L140), `routingconnector` registers only three same-signal pairs:

- `traces -> traces` (`alpha`)
- `metrics -> metrics` (`alpha`)
- `logs -> logs` (`alpha`)

None of the six cross-signal pairs (`logs -> traces`, `traces -> metrics`, and so on) are registered; their stability level is `StabilityLevelUndefined`.

During config validation and startup, `service/internal/graph/graph.go` runs `createNodes` ([graph.go lines 176-233](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/internal/graph/graph.go#L176-L233)):

1. It collects every signal where the connector appears as an `exporter` and every signal where it appears as a `receiver`.
2. If any exporter signal has no matching supported receiver signal (like `logs/in -> routing -> traces/out`), `createNodes` aborts immediately with `used as exporter in [...] pipeline but not used in any supported receiver pipeline`. An unmatched receiver signal produces the mirror error (`used as receiver in [...] pipeline but not used in any supported exporter pipeline`).
3. If all three signals have matching exporter and receiver pipelines wired to `routing`, `createNodes` **succeeds** and creates **three independent same-signal connector nodes** keyed by `(exprSignal, rcvrSignal, connID)` in [service/internal/graph/connector.go](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/internal/graph/connector.go#L40-L47). Pipeline types are never crossed.

### Layer 2: Single-signal consumer lookup inside routingconnector

The failure happens one step later in `buildComponents`, when the Collector instantiates each of those three connector nodes against the same `connectors.routing` config block:

```mermaid
flowchart LR
    CFG["Single connectors.routing block (mixed traces, metrics, logs targets)"]

    CFG --> TN["connectorNode (traces -> traces): TracesRouter holds only traces/*"]
    CFG --> MN["connectorNode (metrics -> metrics): MetricsRouter holds only metrics/*"]
    CFG --> LN["connectorNode (logs -> logs): LogsRouter holds only logs/*"]

    TN -.->|"missing metrics/* and logs/*"| FAIL1["FAIL: pipeline not found"]
    MN -.->|"missing traces/* and logs/*"| FAIL2["FAIL: pipeline not found"]
    LN -.->|"missing traces/* and metrics/*"| FAIL3["FAIL: pipeline not found"]
```

Each connector node receives a signal-scoped router (`connector.NewTracesRouter`, `NewMetricsRouter`, or `NewLogsRouter`) whose `Consumers` map holds **only** downstream pipelines of that one signal. Inside [connector/routingconnector/router.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/router.go#L191-L312):

1. `registerDefaultConsumer` passes **every** ID in `default_pipelines` to `BaseRouter.Consumer`.
2. `registerRouteConsumers` loops through **every** row in `table` and passes **every** ID in `table[].pipelines` to `BaseRouter.Consumer`.
3. In core [connector/internal/router.go](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/connector/internal/router.go#L35-L55), `BaseRouter.Consumer` checks each requested `pipeline.ID` against its single-signal map and returns `missing consumer: "<pipelineID>"` if any ID is absent.

Because [connector/routingconnector/config.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/config.go#L90-L105) requires at least one `table` row with at least one `pipeline.ID`, and every OpenTelemetry `pipeline.ID` encodes exactly one signal (`traces/...`, `metrics/...`, or `logs/...`), **no non-empty `routing` configuration can ever satisfy two different signals' consumer maps at once**.

That also explains why a single `forward` connector validates cleanly across all three signals while `routing` does not: `forward` has no `pipeline.ID` routing table, so each same-signal `connectorNode` simply passes batches to its own signal consumer. Similarly, `count` emits only to `metrics` pipelines and separates its config under distinct `spans:`, `metrics:`, and `logs:` blocks.

## Every failure mode reproduced on otelcol-contrib v0.166.0

Testing the common multi-signal attempts against `otelcol-contrib v0.166.0 validate` shows exactly which layer rejects each config and why:

| Misconfiguration | Config pattern tried | `otelcol-contrib validate` result (`v0.166.0`) | Failing layer |
| --- | --- | --- | --- |
| **Cross-signal bridge** (`#35762`) | `logs/in` exports to `routing`; `traces/out` receives from `routing` | `connector "routing" used as exporter in [logs/in] pipeline but not used in any supported receiver pipeline` | `graph.createNodes` |
| **Orphan exporter signal** | `routing/logs` exported by both `logs/in` and `traces/in`, received only by `logs/prod` | `connector "routing/logs" used as exporter in [traces/in] pipeline but not used in any supported receiver pipeline` | `graph.createNodes` |
| **Orphan receiver signal** | `routing/logs` received by both `logs/prod` and `traces/prod`, exported only by `logs/in` | `connector "routing/logs" used as receiver in [traces/prod] pipeline but not used in any supported exporter pipeline` | `graph.createNodes` |
| **Combined router with mixed `default_pipelines`** (`#43897`) | One `routing` across all 3 signals with `default_pipelines: [traces/non-prod, metrics/non-prod, logs/non-prod]` | `pipeline not found: missing consumer: "traces/non-prod"; missing consumer: "metrics/non-prod"` (whichever signal builds first fails on the other two) | `router.registerDefaultConsumer` |
| **Combined router without `default_pipelines`, mixed row** | No `default_pipelines`; `condition: resource.attributes["env"] == "prod"` -> `pipelines: [traces/prod, metrics/prod, logs/prod]` | `pipeline not found: missing consumer: "metrics/prod"; missing consumer: "logs/prod"` (missing pair depends on which signal builds first) | `router.registerRouteConsumers` |
| **Combined router without `default_pipelines`, separate rows per signal** | No `default_pipelines`; 3 rows with `span.*` -> `[traces/prod]`, `metric.*` -> `[metrics/prod]`, `log.*` -> `[logs/prod]` | `pipeline not found: missing consumer: "traces/prod"` (or `"metrics/prod"` if `traces` builds first) | `router.registerRouteConsumers` |
| **Unwired target pipeline** | `routing/traces` is received by `traces/non-prod` and targets `[traces/prod]`, but `traces/prod.receivers` omits `routing/traces` | `pipeline not found: missing consumer: "traces/prod"` | `router.registerRouteConsumers` |
| **Wrong OTTL signal context in single-signal router** | `routing/traces` uses `condition: log.severity_text == "ERROR"` targeting `[traces/errors]` | **PASSES `validate` (exit 0)** - then silently never matches at runtime! | Silent no-op in `traces.go` |

Look closely at that last row. It is the easiest trap to trigger right after you split a router per signal.

## Watch out for the silent wrong-context trap

When splitting rules into `routing/traces`, `routing/metrics`, and `routing/logs`, it is easy to copy a rule from one router to another and leave a signal-specific OTTL path behind, such as `log.severity_text == "ERROR"` inside `routing/traces` or `span.name == "checkout"` inside `routing/logs`.

You might expect `otelcol-contrib validate` or `error_mode: propagate` to catch that mismatch. In **v0.166.0**, neither does:

1. In [config.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/config.go#L129-L143) and [router.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/router.go#L95-L179), `newParserCollection` registers all six OTTL contexts (`otelcol`, `resource`, `span`, `metric`, `datapoint`, `log`) for every router without checking whether the resolved context matches the connector's signal type.
2. At runtime, [traces.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/traces.go#L69-L156), [metrics.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/metrics.go#L66-L184), and [logs.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/logs.go#L65-L152) each switch only on the contexts valid for that signal and have **no `default:` branch**.

Reproducing this locally on `otelcol-contrib v0.166.0` with `routing/traces`, `error_mode: propagate`, `condition: log.severity_text == "ERROR"`, and `default_pipelines: [traces/default]` produced:

```text
POST /v1/traces -> 200 {"partialSuccess":{}}
traces_errors.jsonl    (0): []
traces_default.jsonl   (1): ['error-span']
```

Zero validation errors, zero startup warnings, HTTP 200 to the client, and every span silently bypassed the mismatched rule straight into `traces/default` (or would be dropped silently if `default_pipelines` were omitted).

Keep this compatibility matrix handy whenever you copy conditions between signal routers:

| OTTL context | Path prefix | Evaluated by `routing/traces` | Evaluated by `routing/metrics` | Evaluated by `routing/logs` |
| --- | --- | --- | --- | --- |
| `resource` | `resource.*` | Yes | Yes | Yes |
| `otelcol` | `otelcol.*` | Yes | Yes | Yes |
| `span` | `span.*` | Yes | Silently skipped | Silently skipped |
| `metric` | `metric.*` | Silently skipped | Yes | Silently skipped |
| `datapoint` | `datapoint.*` | Silently skipped | Yes | Silently skipped |
| `log` | `log.*` | Silently skipped | Silently skipped | Yes |

Only `resource.*` and `otelcol.*` (such as `otelcol.client.metadata` or `otelcol.grpc.metadata`) are safe to share across all three signal routers. For log-body and per-record log conditions specifically, see [Migrate Log-Body Routing from Legacy OTel Processor to Alpha Routing Connector](https://oneuptime.com/blog/post/2026-12-03-migrate-otel-log-body-routing-connector/view).

## When sharing works vs when you must split instances

Use this decision flow to choose the right connector wiring without fighting the pipeline graph:

```mermaid
flowchart TD
    Q1{"Crossing input and output signals (e.g. logs -> traces)?"}
    Q1 -- Yes --> A1["Not supported by routingconnector; use a cross-signal connector (count, span_metrics)"]
    Q1 -- No --> Q2{"Routing multiple signals (traces, metrics, logs)?"}
    Q2 -- Yes --> A2["Split into routing/traces, routing/metrics, routing/logs; share resource/otelcol OTTL via YAML anchors"]
    Q2 -- No --> Q3{"Multiple ingress pipelines of the SAME signal with identical rules?"}
    Q3 -- Yes --> A3["Share one named instance (e.g. traces/in_primary + traces/in_partner -> routing/traces)"]
    Q3 -- No --> A4["Use a single named instance (e.g. routing/logs)"]
```

| Scenario | Share one `routing` instance? | Why |
| --- | --- | --- |
| One ingress pipeline per signal (`traces/in`, `metrics/in`, `logs/in`) | **No** - use `routing/traces`, `routing/metrics`, `routing/logs` | Each signal builds an isolated `BaseRouter[C]`; mixed `pipeline.ID` lists fail `missing consumer`. |
| Multiple ingress pipelines of the **same** signal (`traces/in_primary`, `traces/in_partner`) with the same routes | **Yes** - share `routing/traces` | `graph.createConnector` deduplicates by `(traces, traces, routing/traces)` so both ingress pipelines feed one router cleanly. |
| Same `resource.*` or `otelcol.*` rule reused across all 3 signals | **Split instances, share the condition string** | Define a YAML anchor (`&prod_tier`) once and reference `*prod_tier` in `routing/traces`, `routing/metrics`, and `routing/logs`. |
| Passing all 3 signals straight through without conditional splitting | Use `forward` instead of `routing` | One `forward` connector can be shared across traces, metrics, and logs with zero table lookups. |

Sharing one `routing/traces` instance across two same-signal ingress pipelines (`traces/in_primary` on one OTLP listener and `traces/in_partner` on another) validated and routed spans from both listeners into `traces/prod` and `traces/non-prod` cleanly on `v0.166.0`:

```yaml
service:
  pipelines:
    traces/in_primary:
      receivers: [otlp/primary]
      exporters: [routing/traces]
    traces/in_partner:
      receivers: [otlp/partner]
      exporters: [routing/traces]
    traces/prod:
      receivers: [routing/traces]
      exporters: [file/prod]
    traces/non-prod:
      receivers: [routing/traces]
      exporters: [file/nonprod]
```

## Working multi-signal architecture with named routers and YAML anchors

When routing traces, metrics, and logs along the same production/enterprise tier boundary while keeping signal-specific alerts (error spans, SLO metrics, error logs), isolate three parallel same-signal lanes:

```mermaid
flowchart LR
    OTLP["otlp receiver (HTTP/gRPC)"]

    OTLP --> TI["traces/in"] --> RT["routing/traces"]
    RT -- "span error (copy)" --> TE["traces/errors"]
    RT -- "prod/enterprise (move)" --> TP["traces/prod"]
    RT -- "default" --> TNP["traces/non-prod"]

    OTLP --> MI["metrics/in"] --> RM["routing/metrics"]
    RM -- "slo.* (copy)" --> MS["metrics/slo"]
    RM -- "prod/enterprise (move)" --> MP["metrics/prod"]
    RM -- "default" --> MNP["metrics/non-prod"]

    OTLP --> LI["logs/in"] --> RL["routing/logs"]
    RL -- "ERROR+ (copy)" --> LE["logs/errors"]
    RL -- "prod/enterprise (move)" --> LP["logs/prod"]
    RL -- "default" --> LNP["logs/non-prod"]
```

Notice the rule order inside each router: the signal-specific `action: copy` rule runs **first**, and the shared `*prod_tier` rule (which uses the default `action: move`) runs **second**. That ordering lets an error span from production reach both `traces/errors` and `traces/prod` without leaking a duplicate into `traces/non-prod`, while a staging error span reaches both `traces/errors` and `traces/non-prod`. If you are migrating legacy `match_once: false` configs with `default_pipelines`, see [Migrate Removed match_once in OTel Routing Without Duplicating Defaults](https://oneuptime.com/blog/post/2026-12-03-migrate-otel-routing-match-once/view) for deeper `copy`/`move` patterns.

Save this runnable `collector.yaml` (`service.telemetry.metrics.level: none` is only for local file testing; keep Collector internal metrics enabled in production):

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318

exporters:
  file/traces_prod:
    path: ./out/traces_prod.jsonl
  file/traces_errors:
    path: ./out/traces_errors.jsonl
  file/traces_nonprod:
    path: ./out/traces_nonprod.jsonl
  file/metrics_prod:
    path: ./out/metrics_prod.jsonl
  file/metrics_slo:
    path: ./out/metrics_slo.jsonl
  file/metrics_nonprod:
    path: ./out/metrics_nonprod.jsonl
  file/logs_prod:
    path: ./out/logs_prod.jsonl
  file/logs_errors:
    path: ./out/logs_errors.jsonl
  file/logs_nonprod:
    path: ./out/logs_nonprod.jsonl

connectors:
  routing/traces:
    error_mode: ignore
    default_pipelines: [traces/non-prod]
    table:
      - condition: span.status.code == STATUS_CODE_ERROR
        action: copy
        pipelines: [traces/errors]
      - condition: &prod_tier >-
          resource.attributes["deployment.environment.name"] == "production"
          or resource.attributes["tenant.tier"] == "enterprise"
        pipelines: [traces/prod]

  routing/metrics:
    error_mode: ignore
    default_pipelines: [metrics/non-prod]
    table:
      - condition: IsMatch(metric.name, "^slo\\.")
        action: copy
        pipelines: [metrics/slo]
      - condition: *prod_tier
        pipelines: [metrics/prod]

  routing/logs:
    error_mode: ignore
    default_pipelines: [logs/non-prod]
    table:
      - condition: log.severity_number >= SEVERITY_NUMBER_ERROR
        action: copy
        pipelines: [logs/errors]
      - condition: *prod_tier
        pipelines: [logs/prod]

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces/in:
      receivers: [otlp]
      exporters: [routing/traces]
    metrics/in:
      receivers: [otlp]
      exporters: [routing/metrics]
    logs/in:
      receivers: [otlp]
      exporters: [routing/logs]

    traces/prod:
      receivers: [routing/traces]
      exporters: [file/traces_prod]
    traces/errors:
      receivers: [routing/traces]
      exporters: [file/traces_errors]
    traces/non-prod:
      receivers: [routing/traces]
      exporters: [file/traces_nonprod]

    metrics/prod:
      receivers: [routing/metrics]
      exporters: [file/metrics_prod]
    metrics/slo:
      receivers: [routing/metrics]
      exporters: [file/metrics_slo]
    metrics/non-prod:
      receivers: [routing/metrics]
      exporters: [file/metrics_nonprod]

    logs/prod:
      receivers: [routing/logs]
      exporters: [file/logs_prod]
    logs/errors:
      receivers: [routing/logs]
      exporters: [file/logs_errors]
    logs/non-prod:
      receivers: [routing/logs]
      exporters: [file/logs_nonprod]
```

The YAML anchor `&prod_tier` expands natively in `otelcol-contrib v0.166.0` before OTTL parsing, so all three routers evaluate the identical resource predicate without duplicating the expression.

## Verify all three signals locally with OTLP fixtures

Create the output directory, validate the configuration, and start `otelcol-contrib v0.166.0`:

```bash
mkdir -p out
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

From another terminal, send real OTLP HTTP JSON payloads to `/v1/traces`, `/v1/metrics`, and `/v1/logs`:

```bash
python3 - <<'PY'
import json, urllib.request

def post(path, payload):
    req = urllib.request.Request(
        f"http://127.0.0.1:4318{path}",
        data=json.dumps(payload).encode(),
        headers={"Content-Type": "application/json"},
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=5) as r:
        print(f"POST {path} -> {r.status} {r.read().decode()}")

def res(**attrs):
    return {"attributes": [{"key": k, "value": {"stringValue": v}} for k, v in attrs.items()]}

def span(idx, name, code):
    return {
        "traceId": f"0102030405060708090a0b0c0d0e0f1{idx}",
        "spanId": f"010203040506070{idx}",
        "name": name, "kind": 2,
        "startTimeUnixNano": "1733230000000000000",
        "endTimeUnixNano": "1733230000100000000",
        "status": {"code": code},
    }

prod = res(**{"service.name": "checkout", "deployment.environment.name": "production"})
ent  = res(**{"service.name": "billing", "deployment.environment.name": "staging", "tenant.tier": "enterprise"})
stg  = res(**{"service.name": "sandbox-api", "deployment.environment.name": "staging"})

post("/v1/traces", {"resourceSpans": [
    {"resource": prod, "scopeSpans": [{"spans": [span(1, "prod-ok", 1), span(2, "prod-err", 2)]}]},
    {"resource": ent,  "scopeSpans": [{"spans": [span(3, "enterprise-ok", 1)]}]},
    {"resource": stg,  "scopeSpans": [{"spans": [span(4, "staging-err", 2), span(5, "staging-ok", 1)]}]},
]})

def gauge(name, val):
    return {"name": name, "gauge": {"dataPoints": [{"timeUnixNano": "1733230000000000000", "asDouble": val}]}}

post("/v1/metrics", {"resourceMetrics": [
    {"resource": prod, "scopeMetrics": [{"metrics": [gauge("slo.checkout.availability", 0.999), gauge("prod.http.requests", 42.0)]}]},
    {"resource": stg,  "scopeMetrics": [{"metrics": [gauge("slo.sandbox.availability", 0.95), gauge("staging.http.requests", 7.0)]}]},
]})

def log(body, sev_num, sev_txt):
    return {"body": {"stringValue": body}, "severityNumber": sev_num, "severityText": sev_txt}

post("/v1/logs", {"resourceLogs": [
    {"resource": prod, "scopeLogs": [{"logRecords": [log("prod-info", 9, "INFO"), log("prod-error", 17, "ERROR")]}]},
    {"resource": stg,  "scopeLogs": [{"logRecords": [log("staging-info", 9, "INFO"), log("staging-error", 17, "ERROR")]}]},
]})
PY
```

Stop the Collector with `Ctrl+C` to flush the file exporters, then verify exact destination membership across all nine output streams:

```bash
python3 - <<'PY'
import json
from pathlib import Path

out = Path("out")
def items(fn, root, scope, leaf, field):
    p = out / fn
    if not p.exists():
        return []
    return [
        (x[field]["stringValue"] if field == "body" else x[field])
        for line in p.read_text().splitlines() if line.strip()
        for r in json.loads(line).get(root, [])
        for s in r.get(scope, [])
        for x in s.get(leaf, [])
    ]

checks = [
    ("traces_prod.jsonl",     "resourceSpans",   "scopeSpans",   "spans",      "name", ["prod-ok", "prod-err", "enterprise-ok"]),
    ("traces_errors.jsonl",   "resourceSpans",   "scopeSpans",   "spans",      "name", ["prod-err", "staging-err"]),
    ("traces_nonprod.jsonl",  "resourceSpans",   "scopeSpans",   "spans",      "name", ["staging-err", "staging-ok"]),
    ("metrics_prod.jsonl",    "resourceMetrics", "scopeMetrics", "metrics",    "name", ["slo.checkout.availability", "prod.http.requests"]),
    ("metrics_slo.jsonl",     "resourceMetrics", "scopeMetrics", "metrics",    "name", ["slo.checkout.availability", "slo.sandbox.availability"]),
    ("metrics_nonprod.jsonl", "resourceMetrics", "scopeMetrics", "metrics",    "name", ["slo.sandbox.availability", "staging.http.requests"]),
    ("logs_prod.jsonl",       "resourceLogs",    "scopeLogs",    "logRecords", "body", ["prod-info", "prod-error"]),
    ("logs_errors.jsonl",     "resourceLogs",    "scopeLogs",    "logRecords", "body", ["prod-error", "staging-error"]),
    ("logs_nonprod.jsonl",    "resourceLogs",    "scopeLogs",    "logRecords", "body", ["staging-info", "staging-error"]),
]
for fn, r, s, l, f, want in checks:
    got = items(fn, r, s, l, f)
    print(f"{fn:22s} ({len(got)}): {got}")
    assert sorted(got) == sorted(want), f"{fn}: got {got}, want {want}"
print("PASS: All 3 signals routed cleanly with zero cross-signal errors!")
PY
```

Running this on `otelcol-contrib v0.166.0` outputs:

```text
POST /v1/traces -> 200 {"partialSuccess":{}}
POST /v1/metrics -> 200 {"partialSuccess":{}}
POST /v1/logs -> 200 {"partialSuccess":{}}

traces_prod.jsonl      (3): ['prod-ok', 'prod-err', 'enterprise-ok']
traces_errors.jsonl    (2): ['prod-err', 'staging-err']
traces_nonprod.jsonl   (2): ['staging-err', 'staging-ok']
metrics_prod.jsonl     (2): ['slo.checkout.availability', 'prod.http.requests']
metrics_slo.jsonl      (2): ['slo.checkout.availability', 'slo.sandbox.availability']
metrics_nonprod.jsonl  (2): ['slo.sandbox.availability', 'staging.http.requests']
logs_prod.jsonl        (2): ['prod-info', 'prod-error']
logs_errors.jsonl      (2): ['prod-error', 'staging-error']
logs_nonprod.jsonl     (2): ['staging-info', 'staging-error']
PASS: All 3 signals routed cleanly with zero cross-signal errors!
```

## Exporting isolated multi-signal pipelines to OneUptime

Once your local fixture confirms every signal lands in its intended lane, swap the temporary `file/*` exporters for production OTLP exporters. While `routing/*` must stay split one per signal, both the `otlp` ingress receiver and the [OTLP HTTP exporter (`otlp_http`)](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md) *can* be shared across `traces`, `metrics`, and `logs` because they automatically append `/v1/traces`, `/v1/metrics`, and `/v1/logs` to the base endpoint (note that in `v0.166.0`, `otlp_http` is the canonical exporter type, superseding the deprecated `otlphttp` alias).

When forwarding production and non-production streams to separate [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) projects or ingestion keys, you only need two shared `otlp_http` exporters behind your three signal routers (save as `collector-oneuptime.yaml`):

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

exporters:
  otlp_http/oneuptime_prod:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_PROD_TOKEN}"
  otlp_http/oneuptime_nonprod:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_NONPROD_TOKEN}"

connectors:
  routing/traces:
    error_mode: ignore
    default_pipelines: [traces/non-prod]
    table:
      - condition: &prod_tier >-
          resource.attributes["deployment.environment.name"] == "production"
          or resource.attributes["tenant.tier"] == "enterprise"
        pipelines: [traces/prod]

  routing/metrics:
    error_mode: ignore
    default_pipelines: [metrics/non-prod]
    table:
      - condition: *prod_tier
        pipelines: [metrics/prod]

  routing/logs:
    error_mode: ignore
    default_pipelines: [logs/non-prod]
    table:
      - condition: *prod_tier
        pipelines: [logs/prod]

service:
  pipelines:
    traces/in:
      receivers: [otlp]
      exporters: [routing/traces]
    metrics/in:
      receivers: [otlp]
      exporters: [routing/metrics]
    logs/in:
      receivers: [otlp]
      exporters: [routing/logs]

    traces/prod:
      receivers: [routing/traces]
      processors: [batch]
      exporters: [otlp_http/oneuptime_prod]
    traces/non-prod:
      receivers: [routing/traces]
      processors: [batch]
      exporters: [otlp_http/oneuptime_nonprod]

    metrics/prod:
      receivers: [routing/metrics]
      processors: [batch]
      exporters: [otlp_http/oneuptime_prod]
    metrics/non-prod:
      receivers: [routing/metrics]
      processors: [batch]
      exporters: [otlp_http/oneuptime_nonprod]

    logs/prod:
      receivers: [routing/logs]
      processors: [batch]
      exporters: [otlp_http/oneuptime_prod]
    logs/non-prod:
      receivers: [routing/logs]
      processors: [batch]
      exporters: [otlp_http/oneuptime_nonprod]
```

Validate this production config before rollout with placeholder environment variables:

```bash
ONEUPTIME_PROD_TOKEN=placeholder ONEUPTIME_NONPROD_TOKEN=placeholder \
  otelcol-contrib validate --config collector-oneuptime.yaml
```

On `otelcol-contrib v0.166.0`, the config passes `validate` and starts cleanly with zero deprecation or pipeline-graph warnings, keeping production and non-production traces, metrics, and logs strictly isolated across OneUptime projects while sharing a single source of truth for your routing condition.
