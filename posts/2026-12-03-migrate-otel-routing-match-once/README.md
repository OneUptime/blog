# Migrate Removed match_once in OTel Routing Without Duplicating Defaults

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Routing, OTTL, Migration

Description: Migrate legacy match_once configs in the alpha OpenTelemetry routing connector v0.166.0 using layered routers, copy actions, and fallbacks without duplicating default_pipelines.

---

Upgrading an older OpenTelemetry Collector Contrib config that still sets `match_once` on the alpha routing connector fails immediately at validation:

```text
Error: failed to get config: cannot unmarshal the configuration: decoding failed due to the following error(s):

'connectors' error reading configuration for "routing": decoding failed due to the following error(s):

'routingconnector.Config' has invalid keys: match_once
```

Deleting `match_once: true` is straightforward. Rewriting `match_once: false` when `default_pipelines` is configured is where teams get burned. The two most common rewrites - setting `action: copy` on every rule while keeping `default_pipelines`, or splitting into parallel routers that both keep `default_pipelines` - pass validation and deliver primary matches, yet quietly flood `default_pipelines` with duplicate records.

This guide targets **otelcol-contrib v0.166.0**, where the [routing connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) remains **alpha** for logs, metrics, and traces. Every error message, config, and destination count below was verified against `otelcol-contrib v0.166.0`.

## Why match_once was removed and how default_pipelines changed

The `match_once` field went through a multi-release deprecation before per-rule `action` support arrived later. From the [v0.166.0 CHANGELOG](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md):

| Release | Routing connector change | Reference |
| --- | --- | --- |
| `v0.92.0` | Added `match_once` (default `false`: evaluate all resource routes, track unmatched records) | `#26353` |
| `v0.116.0` | Deprecated `match_once` | `#29882` |
| `v0.117.0` - `v0.118.0` | Changed default to `true`, then disconnected `match_once` (ignored with a deprecation log) | `#29882` |
| `v0.120.0` | Removed `match_once` from `routingconnector.Config` | `#36824` |
| `v0.145.0` | Added `table[].action` with `move` (default) and `copy` | [Issue #45061](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/45061) / [PR #45278](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/45278) |
| `v0.156.0` | Added OTTL context inference, fixed duplicate-route handling, deprecated `request` context | `#38080`, `#44762` |
| `v0.157.0` / `v0.165.0` | Changed default `error_mode` from `propagate` to `ignore` (beta in `v0.157.0`, stabilized in `v0.165.0`) | `#48418`, `#52352` |

Why is `action: copy` not a drop-in replacement for `match_once: false`? Compare the routing loops in Go:

- In legacy [v0.115.0 `logs.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.115.0/connector/routingconnector/logs.go), `match_once: false` (`matchAllLogs`) kept a `noRoutesMatch := true` flag per resource group. Any matching rule set `noRoutesMatch = false`, and `default_pipelines` only received records where `noRoutesMatch` stayed `true`.
- In [v0.166.0 `logs.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/logs.go) (and identically in `traces.go` and `metrics.go`), there is no `noRoutesMatch` flag. The connector mutates the incoming batch `ld` in place: `action: move` (default) extracts matched data out of `ld`, while `action: copy` clones matched data and leaves the original in `ld`. After the loop ends, `groupAllLogs(groups, c.router.defaultConsumer, ld)` forwards **everything still left inside `ld`** to `default_pipelines`.

```mermaid
flowchart TD
    subgraph Legacy["Legacy match_once: false (v0.115.0)"]
        L1["Record: env=prod, region=east"] --> L2["Rule 1 (env==prod): copy to logs/prod, noRoutesMatch=false"]
        L2 --> L3["Rule 2 (region==east): copy to logs/east, noRoutesMatch=false"]
        L3 --> L4{"noRoutesMatch == true?"}
        L4 -- No --> L5["logs/default receives nothing"]
    end
    subgraph Modern["Naive action: copy + default_pipelines (v0.166.0)"]
        M1["Record in ld: env=prod, region=east"] --> M2["Rule 1 (copy): clone to logs/prod; original stays in ld"]
        M2 --> M3["Rule 2 (copy): clone to logs/east; original stays in ld"]
        M3 --> M4["Loop ends: remaining ld goes to default_pipelines"]
        M4 --> M5["logs/default receives duplicate copy!"]
    end
```

That behavior is by design. [Issue #45061](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/45061) requested `action: copy` specifically so teams could copy a subset to a secondary pipeline while letting 100% of telemetry fall through into `default_pipelines` without running two parallel connectors. If you *want* every record in the default or archive stream plus a copied subset, `action: copy` with `default_pipelines` is exact (see [archiving all logs and routing errors with copy and move actions](https://oneuptime.com/blog/post/2026-12-01-how-to-archive-all-logs-and-route-errors-with-copy-and-move-actions-in-the-alpha-opentelemetry-routing-connector/view)).

If you want legacy `match_once: false` semantics - deliver every matching route, and send to `default_pipelines` **only when zero routes match** - `action: copy` plus `default_pipelines` duplicates every matched record into the default stream.

## Migrating legacy match_once: true configs

For configs that used `match_once: true`, migration takes three checks:

1. Delete `match_once: true`. Every rule now uses `action: move` by default, removing matched data from subsequent evaluation and `default_pipelines`.
2. Pin `error_mode` explicitly. Pre-`v0.157.0` releases defaulted to `propagate`; in `v0.166.0` (see [`metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/metadata.yaml)), `connector.routing.defaultErrorModeIgnore` is stable and `error_mode` defaults to `ignore`. Set `error_mode: propagate` if OTTL runtime errors should fail the batch instead of routing to `default_pipelines` (see [distinguishing OTTL errors from unmatched records](https://oneuptime.com/blog/post/2026-12-01-how-to-separate-ottl-evaluation-errors-from-unmatched-records-in-the-alpha-opentelemetry-routing-connector/view)).
3. Prefer context-qualified paths (`resource.attributes["env"]`). Unqualified paths like `attributes["env"]` still fall back to the `resource` context in [v0.166.0 `router.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/router.go), but explicit prefixes align with `v0.156.0+` context inference.

## Four migration traps with match_once: false and default_pipelines

Start from a legacy config that fans logs across two independent dimensions (`env` and `region`) with an unmatched fallback:

```yaml
# Legacy pre-v0.120.0 config (fails validation on v0.166.0)
connectors:
  routing:
    match_once: false
    default_pipelines: [logs/default]
    table:
      - condition: resource.attributes["env"] == "prod"
        pipelines: [logs/prod]
      - condition: resource.attributes["env"] == "dev"
        pipelines: [logs/dev]
      - condition: resource.attributes["region"] == "east"
        pipelines: [logs/east]
      - condition: resource.attributes["region"] == "west"
        pipelines: [logs/west]
```

Test every edge case using one OTLP batch of five resource groups:

1. `prod-east` (`env=prod`, `region=east`) - matches both dimensions.
2. `prod-eu` (`env=prod`, `region=eu`) - matches `env` only.
3. `staging-east` (`env=staging`, `region=east`) - matches `region` only.
4. `staging-eu` (`env=staging`, `region=eu`) - matches neither.
5. `no-attrs` (no resource attributes) - tests `nil` attribute behavior.

Reproducing the four common migration mistakes on `otelcol-contrib v0.166.0` gives these exact destination counts:

| Attempted migration on v0.166.0 | `logs/prod` | `logs/east` | `logs/default` | Failure mode |
| --- | --- | --- | --- | --- |
| **Target (`match_once: false`)** | `prod-east`, `prod-eu` (2) | `prod-east`, `staging-east` (2) | `staging-eu`, `no-attrs` (2) | Exact expected parity |
| **Trap 1: `action: copy` on all rules + `default_pipelines`** | `prod-east`, `prod-eu` (2) | `prod-east`, `staging-east` (2) | `prod-east`, `prod-eu`, `staging-east`, `staging-eu`, `no-attrs` (**5**) | All 3 matched records stay in `ld` and duplicate into default |
| **Trap 2: Parallel routers both keeping `default_pipelines`** | `prod-east`, `prod-eu` (2) | `prod-east`, `staging-east` (2) | `prod-eu`, `staging-eu`, `no-attrs`, `staging-east`, `staging-eu`, `no-attrs` (**6**) | Partial matches leak to default; unmatched records duplicate **2x** |
| **Trap 3: Delete `match_once: false` (default `move`)** | `prod-east`, `prod-eu` (2) | `staging-east` (**1**) | `staging-eu`, `no-attrs` (2) | `prod-east` is moved by `logs/prod` and lost from `logs/east` |
| **Trap 4: Pairwise `and` matrix without single-dimension fallbacks** | `prod-east` (**1**) | `prod-east` (**1**) | `prod-eu`, `staging-east`, `staging-eu`, `no-attrs` (**4**) | Partial matches (`prod-eu`, `staging-east`) drop into default |

Watch out for **Trap 4**: the abbreviated combination snippet in the upstream [routing connector README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md#example-with-default_pipelines) lists only the four `env and region` rules. If a record matches only one dimension (`prod-eu`), it misses every `and` row and falls into `logs/default`. If you hit Trap 3 while ordering overlapping rules, see [debugging copy and move route ordering](https://oneuptime.com/blog/post/2026-12-01-how-to-debug-route-ordering-with-copy-and-move-actions-in-the-alpha-opentelemetry-routing-connector/view).

## Three safe migration patterns without default duplicates

If your legacy `match_once: false` connector had **no** `default_pipelines`, simply split independent dimensions into parallel connectors (`exporters: [routing/env, routing/region]`). When you **do** need unmatched fallback routing, choose among these three patterns:

```mermaid
flowchart TD
    S["Legacy config sets match_once"] --> Q1{"Was match_once true?"}
    Q1 -- Yes --> A1["Delete match_once; pin error_mode explicitly"]
    Q1 -- No --> Q2{"Uses default_pipelines?"}
    Q2 -- No --> A2["Split into parallel routing connectors"]
    Q2 -- Yes --> Q3{"Want ALL records in default_pipelines too?"}
    Q3 -- Yes --> A3["Use action: copy + default_pipelines (Issue #45061)"]
    Q3 -- No --> Q4{"Small 2D table (2x2)?"}
    Q4 -- Yes --> A4["Option 3: Full AND matrix + single-dimension fallbacks"]
    Q4 -- No --> Q5{"Need default fallback on OTTL runtime errors?"}
    Q5 -- Yes --> A5["Option 1: Two-layer gatekeeper + parallel routers"]
    Q5 -- No --> A6["Option 2: Single router with copy + negated default rule"]
```

| Pattern | Connectors | Extra pipelines | Default duplicates | Preserves `error_mode: ignore` error fallback? | Rule growth (N x M) |
| --- | --- | --- | --- | --- | --- |
| **Option 1: Two-layer gatekeeper + parallel routers** | 3 | 1 (`logs/matched`) | None | Yes | `N + M` (+ 1 gate rule) |
| **Option 2: Single router `copy` + negated default** | 1 | 0 | None | **No** (errored record drops if negated rule errors) | `N + M + 1` |
| **Option 3: Full combination matrix + fallbacks** | 1 | 0 | None | Yes | `N * M + N + M` |

### Option 1: Two-layer gatekeeper plus parallel routers (recommended general fix)

Layer 1 (`routing/gate`) owns `default_pipelines: [logs/default]` and moves any record matching at least one condition into an intermediate `logs/matched` pipeline. Layer 2 (`routing/env` and `routing/region`) fans out from `logs/matched` with **no `default_pipelines`**.

```mermaid
flowchart LR
    IN["logs/in (OTLP)"] --> GATE["routing/gate (default_pipelines: logs/default)"]
    GATE -- "Matches any rule (move)" --> MATCHED["logs/matched (fan-out)"]
    GATE -- "Matches no rule" --> DEF["logs/default (1x only)"]
    MATCHED --> RENV["routing/env (no default)"]
    MATCHED --> RREG["routing/region (no default)"]
    RENV --> PROD["logs/prod"]
    RENV --> DEV["logs/dev"]
    RREG --> EAST["logs/east"]
    RREG --> WEST["logs/west"]
```

Because `routingconnector` advertises `Capabilities{MutatesData: true}`, the Collector's fanout consumer clones data when exporting to multiple mutating routers. Placing `routing/gate` first ensures unmatched traffic goes straight to `logs/default` with zero cloning; only matched records fan out across Layer 2.

Save this runnable `collector.yaml` (unlike the upstream README's shorthand layered example, which omits the intermediate and default pipeline definitions from `service.pipelines`, this config wires `logs/matched` and `logs/default` in full):

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318

connectors:
  routing/gate:
    error_mode: ignore
    default_pipelines: [logs/default]
    table:
      - condition: >-
          resource.attributes["env"] == "prod" or
          resource.attributes["env"] == "dev" or
          resource.attributes["region"] == "east" or
          resource.attributes["region"] == "west"
        action: move
        pipelines: [logs/matched]

  routing/env:
    error_mode: ignore
    table:
      - condition: resource.attributes["env"] == "prod"
        pipelines: [logs/prod]
      - condition: resource.attributes["env"] == "dev"
        pipelines: [logs/dev]

  routing/region:
    error_mode: ignore
    table:
      - condition: resource.attributes["region"] == "east"
        pipelines: [logs/east]
      - condition: resource.attributes["region"] == "west"
        pipelines: [logs/west]

exporters:
  file/prod:
    path: ./out/prod.jsonl
  file/dev:
    path: ./out/dev.jsonl
  file/east:
    path: ./out/east.jsonl
  file/west:
    path: ./out/west.jsonl
  file/default:
    path: ./out/default.jsonl

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing/gate]
    logs/matched:
      receivers: [routing/gate]
      exporters: [routing/env, routing/region]
    logs/prod:
      receivers: [routing/env]
      exporters: [file/prod]
    logs/dev:
      receivers: [routing/env]
      exporters: [file/dev]
    logs/east:
      receivers: [routing/region]
      exporters: [file/east]
    logs/west:
      receivers: [routing/region]
      exporters: [file/west]
    logs/default:
      receivers: [routing/gate]
      exporters: [file/default]
```

If your rules mix contexts (such as `resource.` and `log.`), split `routing/gate`'s condition into separate `action: move` table entries all targeting `[logs/matched]`. Because `move` consumes matched records on the first match, each record still enters `logs/matched` once. Keep `routing/gate` in sync whenever Layer 2 routes change.

### Option 2: Single router with action: copy and an explicit negated default rule

To keep a single connector with zero extra pipelines, combine `action: copy`, `action: move`, and a final negated catch-all rule - and **omit `default_pipelines`**:

```yaml
connectors:
  routing:
    error_mode: propagate
    # Omit default_pipelines; logs/default is routed explicitly below.
    table:
      - condition: resource.attributes["env"] == "prod"
        action: copy
        pipelines: [logs/prod]
      - condition: resource.attributes["env"] == "dev"
        action: copy
        pipelines: [logs/dev]
      - condition: resource.attributes["region"] == "east"
        action: move
        pipelines: [logs/east]
      - condition: resource.attributes["region"] == "west"
        action: move
        pipelines: [logs/west]
      - condition: >-
          not (resource.attributes["env"] == "prod" or
          resource.attributes["env"] == "dev")
        action: move
        pipelines: [logs/default]
```

Here `env` rules copy matched records (leaving them in `ld`), mutually exclusive `region` rules move `east`/`west` records out of `ld`, and the final rule moves any remaining non-`prod`/non-`dev` record (`staging-eu`, `no-attrs`) to `logs/default` (if rules in the last dimension can overlap, use `action: copy` for all match rules and negate every condition in the final `logs/default` rule). Records like `prod-eu` stay behind and are cleanly discarded because `default_pipelines` is unset. Per the [v0.166.0 OTTL comparison rules](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/LANGUAGE.md#comparison-rules), missing keys return `nil` and `nil == "prod"` is `false`, so `no-attrs` matches the negated rule safely.

**Important caveat:** Option 2 pins `error_mode: propagate` above so OTTL runtime errors fail the batch visibly rather than dropping data. Under `error_mode: ignore` (the `v0.166.0` default if you omit `error_mode`), an OTTL runtime error (such as `ParseJSON(log.body)` on `{broken`) causes a condition to evaluate as `false`. Without `default_pipelines`, if both the match rule and the negated default rule throw that error, the record is silently dropped (`default.jsonl` receives `0` instead of `1`). Pick Option 1 or Option 3 if your conditions call fallible OTTL converters and you rely on `error_mode: ignore` fallback routing.

### Option 3: Complete combination matrix with single-dimension fallbacks

For small 2D tables, stay on one connector with `default_pipelines` and default `action: move` by putting multi-pipeline `and` rules first (see [sending one matching batch to multiple pipelines](https://oneuptime.com/blog/post/2026-12-01-how-to-send-one-matching-batch-to-multiple-pipelines-in-the-alpha-opentelemetry-routing-connector/view)), followed by single-dimension fallback rules:

```yaml
connectors:
  routing:
    error_mode: ignore
    default_pipelines: [logs/default]
    table:
      # Specific combinations first
      - condition: resource.attributes["env"] == "prod" and resource.attributes["region"] == "east"
        pipelines: [logs/prod, logs/east]
      - condition: resource.attributes["env"] == "prod" and resource.attributes["region"] == "west"
        pipelines: [logs/prod, logs/west]
      - condition: resource.attributes["env"] == "dev" and resource.attributes["region"] == "east"
        pipelines: [logs/dev, logs/east]
      - condition: resource.attributes["env"] == "dev" and resource.attributes["region"] == "west"
        pipelines: [logs/dev, logs/west]
      # Single-dimension fallbacks catch partial matches (prod-eu, staging-east)
      - condition: resource.attributes["env"] == "prod"
        pipelines: [logs/prod]
      - condition: resource.attributes["env"] == "dev"
        pipelines: [logs/dev]
      - condition: resource.attributes["region"] == "east"
        pipelines: [logs/east]
      - condition: resource.attributes["region"] == "west"
        pipelines: [logs/west]
```

Every rule uses `action: move`, so `prod-east` leaves at rule 1, `prod-eu` at rule 5, `staging-east` at rule 7, and only `staging-eu` and `no-attrs` reach `logs/default`. Switch to Option 1 once combinations grow beyond a small table.

## Verify your migration locally before rollout

Check destination record identities and multiplicities, not just aggregate totals (see [verifying destination counts before changing routing rules](https://oneuptime.com/blog/post/2026-12-01-how-to-verify-destination-counts-before-changing-alpha-opentelemetry-routing-connector-rules/view)). Create `./out` and generate `fixture.json`:

```bash
mkdir -p ./out
python3 - <<'PY' > fixture.json
import json

samples = [
    ("prod-east",    {"env": "prod",    "region": "east"}),
    ("prod-eu",      {"env": "prod",    "region": "eu"}),
    ("staging-east", {"env": "staging", "region": "east"}),
    ("staging-eu",   {"env": "staging", "region": "eu"}),
    ("no-attrs",     {}),
]
rlogs = [{
    "resource": {"attributes": [{"key": k, "value": {"stringValue": v}} for k, v in a.items()]},
    "scopeLogs": [{"logRecords": [{"body": {"stringValue": b}, "severityNumber": 9}]}],
} for b, a in samples]
print(json.dumps({"resourceLogs": rlogs}))
PY
```

Validate and start the pinned Collector (`service.telemetry.metrics.level: none` is for this local test only; keep Collector metrics enabled in production):

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

From another terminal, send `fixture.json`, stop the Collector with `Ctrl+C` to flush the file exporters, and assert exact membership:

```bash
curl --fail-with-body --silent --show-error \
  -H "Content-Type: application/json" \
  --data-binary @fixture.json \
  http://127.0.0.1:4318/v1/logs
```

```bash
python3 - <<'PY'
import json
from pathlib import Path

expected = {
    "prod.jsonl":    ["prod-east", "prod-eu"],
    "dev.jsonl":     [],
    "east.jsonl":    ["prod-east", "staging-east"],
    "west.jsonl":    [],
    "default.jsonl": ["staging-eu", "no-attrs"],
}
for fn, want in expected.items():
    p = Path("out") / fn
    got = [
        lr["body"]["stringValue"]
        for line in (p.read_text().splitlines() if p.exists() else []) if line.strip()
        for rl in json.loads(line).get("resourceLogs", [])
        for sl in rl.get("scopeLogs", [])
        for lr in sl.get("logRecords", [])
    ]
    print(f"{fn:14s} ({len(got)}): {got}")
    assert sorted(got) == sorted(want), f"{fn}: got {got}, want {want}"
print("PASS: zero default duplicates")
PY
```

With Option 1 on `otelcol-contrib v0.166.0`, the check outputs (wiring Option 2 or Option 3 as a single `routing` connector without `logs/matched` passes the same assertion, though record order in Option 3 can vary across multi-pipeline groups):

```text
prod.jsonl     (2): ['prod-east', 'prod-eu']
dev.jsonl      (0): []
east.jsonl     (2): ['prod-east', 'staging-east']
west.jsonl     (0): []
default.jsonl  (2): ['staging-eu', 'no-attrs']
PASS: zero default duplicates
```

## Forwarding clean routed streams to OneUptime

Once your local fixture proves zero default duplication, replace the temporary `file/*` exporters with your production OTLP exporters and batch processors. If you send routed telemetry to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry), each destination pipeline can target its own OneUptime project or ingestion key via `otlp_http` (the non-deprecated component name for `otlphttp` in `v0.166.0`):

```yaml
exporters:
  otlp_http/oneuptime_prod:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${ONEUPTIME_PROD_TOKEN}"
  otlp_http/oneuptime_default:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${ONEUPTIME_DEFAULT_TOKEN}"
```

Keeping unmatched fallback streams free of copied matches ensures OneUptime log counts, dashboards, and alert rules stay accurate without double-ingesting routed production records.
