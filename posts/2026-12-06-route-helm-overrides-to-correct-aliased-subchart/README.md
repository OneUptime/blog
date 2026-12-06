# How to Route Helm Overrides to the Correct Aliased Subchart

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, OpenTelemetry, DevOps, Configuration

Description: Learn how Helm aliases rewrite subchart metadata, why overrides under the original chart name fail silently, and how to route values safely.

You deploy an umbrella chart that runs two instances of `opentelemetry-collector`: a node-level DaemonSet (`otel-agent`) and a central Deployment (`otel-gateway`) forwarding telemetry to your observability backend. Before a traffic spike, you scale the collector:

```bash
helm upgrade --install obs ./observability-stack \
  --set opentelemetry-collector.replicaCount=5
```

Helm exits `0`, prints zero warnings, and rolls out the release. Yet `obs-otel-gateway` is still running 2 replicas. Nothing crashed, no lint warning fired, and `helm get values obs` proudly lists `opentelemetry-collector: { replicaCount: 5 }` as if it worked.

This happens because adding `alias:` to a Helm dependency does not create a secondary lookup key - it replaces the subchart's in-memory `Metadata.Name` before Helm merges values, evaluates conditions, validates schemas, or renders templates. Once a subchart is aliased, any value nested under its original chart name sits as an orphaned top-level key in the parent's values map and never reaches the subchart.

This guide walks through the exact Helm source code behind subchart aliasing, covers the six routing traps teams hit in production umbrella charts, and shows how to enforce fail-fast validation with `values.schema.json` and a zero-dependency CI check.

## Under the Hood: What `alias` Actually Mutates in Helm

To route overrides reliably, it helps to trace the exact order of operations inside Helm's install, upgrade, and template pipeline (verified against [Helm v3.22.2](https://github.com/helm/helm/blob/v3.22.2/pkg/chartutil/dependencies.go) and [Helm v4.3.3](https://github.com/helm/helm/blob/v4.3.3/pkg/chart/v2/util/dependencies.go)).

When Helm loads an umbrella chart, `ProcessDependenciesWithMerge` (consolidated into `ProcessDependencies` in Helm v4) calls `processDependencyEnabled` and then `processDependencyImportValues` before `ToRenderValuesWithSchemaValidation` merges final values and renders templates:

1. **Cloning and renaming the subchart (`getAliasDependency`)**: For each dependency in `Chart.yaml`, Helm locates the matching subchart archive in `charts/`, copies the chart struct and its `Metadata`, and overwrites `Metadata.Name = dep.Alias`. In `processDependencyEnabled`, Helm also overwrites `req.Name = req.Alias` on the dependency metadata entry itself.
   - Note for Helm v4 users: in [Helm v4.3.3 `pkg/chart/v2/util/dependencies.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/chart/v2/util/dependencies.go), `getAliasDependency` also copies nested `Metadata.Dependencies` and shallow-copies child dependencies so aliasing the same chart twice when it contains sub-dependencies does not corrupt parent pointers.
2. **Dropping the unaliased name from `c.Dependencies()`**: If every `Chart.yaml` entry for `opentelemetry-collector` defines an `alias:`, Helm does not keep an unaliased `opentelemetry-collector` entry in `c.Dependencies()`. Only `otel-agent` and `otel-gateway` remain.
3. **Coalescing values by `subchart.Name()`**: Inside [`coalesceDeps`](https://github.com/helm/helm/blob/v3.22.2/pkg/chartutil/coalesce.go) (and [`pkg/chart/common/util/coalesce.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/chart/common/util/coalesce.go) in Helm v4), Helm loops over `chrt.Dependencies()` and looks up `dest[subchart.Name()]` - which returns `subchart.Metadata.Name`, now equal to the alias.
4. **Validating schemas and binding template scope**: [`ValidateAgainstSchema`](https://github.com/helm/helm/blob/v3.22.2/pkg/chartutil/jsonschema.go) validates each subchart's `values.schema.json` against `values[subchart.Name()]`, and [`recAllTpls`](https://github.com/helm/helm/blob/v3.22.2/pkg/engine/engine.go) binds each subchart's `.Values` from `vals.Table("Values." + c.Name())`, passes the mutated `.Chart.Name`, and registers every template under `c.ChartFullPath()` (`<parent>/charts/<alias>/templates/...`).

```mermaid
flowchart TD
    A["Chart.yaml dependencies + charts/opentelemetry-collector"] --> B["ProcessDependenciesWithMerge"]
    B --> C["getAliasDependency clones subchart"]
    C --> D["Clone 1: Metadata.Name = otel-agent"]
    C --> E["Clone 2: Metadata.Name = otel-gateway"]
    F["User Overrides (-f / --set)"] --> G["CoalesceValues and coalesceDeps"]
    D --> G
    E --> G
    G --> H["dest['otel-agent'] routed to otel-agent .Values"]
    G --> I["dest['otel-gateway'] routed to otel-gateway .Values"]
    G --> J["dest['opentelemetry-collector'] left orphaned in parent map"]
    G --> K["dest['global'] fanned out to BOTH otel-agent and otel-gateway"]
```

Because `Metadata.Name` is overwritten so early in the lifecycle, almost every Helm feature switches from the original chart name to the alias - with one critical exception (`condition:`).

| Helm Mechanism | Key / Path Used When Subchart Is Aliased | Rewritten Automatically by `alias:`? | Notes |
| --- | --- | --- | --- |
| `Chart.yaml` `dependencies[].name` | Original chart name (`opentelemetry-collector`) | No | Must still match the dependency's own `Chart.yaml` `name` |
| Parent `values.yaml` section | Alias (`otel-gateway:`) | Yes (`coalesceDeps` matches `subchart.Name()`) | Original name key is silently ignored unless an unaliased copy also exists |
| CLI `--set` / `-f` override | Alias (`--set otel-gateway.replicaCount=5`) | Yes | No warning is emitted when targeting the original name |
| `Chart.yaml` `condition:` | Literal YAML path (`otel-gateway.enabled`) | **No** | Evaluated verbatim via `cvals.PathValue(cpath + c)` |
| `Chart.yaml` `tags:` | Top-level `tags.<tag>` (`tags.collectors`) | N/A | Shared across all dependencies carrying that tag; overridden by `condition:` |
| `Chart.yaml` `import-values:` | Lookup under alias (`otel-gateway.<child>`) | Yes (`r.Name` is overwritten to `r.Alias`) | Reads chart defaults and parent `values.yaml`, not CLI `--set` flags |
| `global:` values | Top-level `global:` | Fans out to every alias | Shared across parent and all aliased subcharts |
| Template `.Chart.Name` | Alias (`otel-gateway`) | Yes | Changes helper names built from `.Chart.Name` |
| `helm template --show-only` (`-s`) | `charts/<alias>/templates/...` | Yes (`ChartFullPath()` uses `c.Name()`) | Passing `charts/<original-name>/...` fails with template not found |
| Subchart `values.schema.json` | Validated against `values[<alias>]` | Yes | Errors are reported under `<alias>:` |

## Working Example: Two Aliased OpenTelemetry Collectors Shipping to OneUptime

Consider a real observability umbrella chart (`observability-stack`) that deploys the same `opentelemetry-collector` subchart twice:

- `otel-agent` runs as a `DaemonSet` collecting node logs, host metrics, and local pod traces.
- `otel-gateway` runs as a horizontally scaled `Deployment` handling tail sampling, batching, and forwarding OTLP/HTTP telemetry to [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) at `https://oneuptime.com/otlp`.

Here is the umbrella `Chart.yaml` declaring both aliases, per-alias `condition:` paths, a shared `collectors` tag, and `import-values:` on the gateway instance:

```yaml
# observability-stack/Chart.yaml
apiVersion: v2
name: observability-stack
description: Umbrella chart running two aliased OpenTelemetry Collector instances
type: application
version: 1.0.0
dependencies:
  - name: opentelemetry-collector
    version: 0.1.0
    alias: otel-agent
    condition: otel-agent.enabled
    tags:
      - collectors
  - name: opentelemetry-collector
    version: 0.1.0
    alias: otel-gateway
    condition: otel-gateway.enabled
    tags:
      - collectors
    import-values:
      - child: service
        parent: gatewayService
      - telemetry
```

In the parent `values.yaml`, shared settings live under `global:`, while instance-specific settings live strictly under each alias key (`otel-agent:` and `otel-gateway:`):

```yaml
# observability-stack/values.yaml
global:
  oneuptime:
    endpoint: "https://oneuptime.com/otlp"

otel-agent:
  enabled: true
  mode: daemonset

otel-gateway:
  enabled: true
  mode: deployment
  replicaCount: 2
  config:
    exporters:
      otlphttp:
        endpoint: "https://oneuptime.com/otlp"
        headers:
          x-oneuptime-token: "${ONEUPTIME_INGESTION_TOKEN}"
```

Rendering the chart confirms that Helm spawns two distinct subchart scopes under `charts/otel-agent/` and `charts/otel-gateway/`, populates `.Chart.Name` with each alias, and routes each override to the right workload:

```bash
helm template obs ./observability-stack --set otel-gateway.replicaCount=5
```

```yaml
---
# Source: observability-stack/charts/otel-agent/templates/workload.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: obs-otel-agent
  labels:
    app.kubernetes.io/instance: obs
    helm.sh/chart-name: otel-agent
---
# Source: observability-stack/charts/otel-gateway/templates/workload.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: obs-otel-gateway
  labels:
    app.kubernetes.io/instance: obs
    helm.sh/chart-name: otel-gateway
spec:
  replicas: 5
```

Both collectors inherit the OneUptime endpoint from `global.oneuptime.endpoint` without duplicating cluster-wide endpoints, while only `obs-otel-gateway` scales to 5 replicas.

## Six Real-World Alias Routing Traps (and How to Fix Them)

Even after you learn to key top-level values by the alias, umbrella charts hide five other alias-related edge cases. Every behavior below was verified directly against Helm's source code and reproduced locally with `helm template` and `helm lint`.

### Trap 1: Overriding Under the Original `name` Instead of `alias`

Run the broken command against the umbrella chart above:

```bash
helm template obs ./observability-stack \
  --set opentelemetry-collector.replicaCount=5 \
  | grep -E "^# Source:|kind:|  name:|replicas:"
```

```text
# Source: observability-stack/templates/parent-info.yaml
kind: ConfigMap
  name: obs-routing-summary
# Source: observability-stack/charts/otel-agent/templates/workload.yaml
kind: DaemonSet
  name: obs-otel-agent
# Source: observability-stack/charts/otel-gateway/templates/workload.yaml
kind: Deployment
  name: obs-otel-gateway
  replicas: 2
```

Notice two subtle cases:

- **All instances are aliased** (`otel-agent` and `otel-gateway`): `opentelemetry-collector:` matches zero subcharts and does nothing.
- **One instance is unaliased and another is aliased** (a pattern shown in the [official Helm Charts guide](https://helm.sh/docs/topics/charts/)): `opentelemetry-collector:` routes **only** to the unaliased instance, never to the aliased sibling.

**Fix**: Always prefix both `values.yaml` sections and `--set` paths with the exact `alias:` string (`otel-gateway.replicaCount=5`).

### Trap 2: Unrewritten `condition:` Paths and `tags:` Precedence

Look closely at [`processDependencyEnabled`](https://github.com/helm/helm/blob/v3.22.2/pkg/chartutil/dependencies.go) lines 174-176:

```go
// flag dependencies as enabled/disabled
processDependencyTags(c.Metadata.Dependencies, cvals)
processDependencyConditions(c.Metadata.Dependencies, cvals, path)
```

Two pitfalls fall directly out of those three lines:

1. **Helm never rewrites `condition:` when you add `alias:`**. If you copy a dependency entry, add `alias: otel-gateway`, and leave `condition: opentelemetry-collector.enabled`, then `--set otel-gateway.enabled=false` does not disable `otel-gateway` - only `--set opentelemetry-collector.enabled=false` does! Your toggle key and your configuration key silently diverge.
2. **`condition:` always overrides `tags:` - including defaults inside the subchart's own `values.yaml`**. Because `CoalesceValues(c, v)` runs before `processDependencyTags` and `processDependencyConditions`, if `charts/opentelemetry-collector/values.yaml` contains `enabled: true` and `Chart.yaml` sets `condition: otel-agent.enabled`, passing `--set tags.collectors=false` will **not** disable `otel-agent`. The coalesced `otel-agent.enabled: true` boolean causes `processDependencyConditions` to flip `r.Enabled` right back to `true`.

**Fix**:
- Always align `condition:` with the alias (`condition: otel-gateway.enabled`).
- If you want `tags.collectors: false` to disable a group of aliased subcharts while still allowing per-alias re-enabling via `condition:`, omit `enabled: true` from both the subchart and parent `values.yaml` defaults (or set `enabled: null` under each alias in the parent `values.yaml` to clear a third-party subchart's default `enabled: true` during `CoalesceValues`). Then `--set tags.collectors=false` disables both collectors, and `--set tags.collectors=false --set otel-gateway.enabled=true` cleanly enables only `otel-gateway`.
- Keep in mind that disabling a dependency with `condition:` or `tags:` only prevents rendering; Helm still downloads disabled chart archives during `helm dependency update` (see our guide on [preparing disabled Helm dependencies that still need downloading](https://oneuptime.com/blog/post/2026-11-29-helm-disabled-dependencies-still-download/view)).

### Trap 3: `import-values` Reads the Alias Key - Not CLI `--set` Overrides

In [`processImportValues`](https://github.com/helm/helm/blob/v3.22.2/pkg/chartutil/dependencies.go) lines 244-295, Helm resolves `import-values` using `r.Name + "." + child` (and `r.Name + ".exports." + iv` for shorthand strings). Because `r.Name` was already rewritten to `r.Alias` during `processDependencyEnabled`, `import-values` works seamlessly on aliased subcharts:

```yaml
dependencies:
  - name: opentelemetry-collector
    version: 0.1.0
    alias: otel-gateway
    import-values:
      - child: service        # reads otel-gateway.service
        parent: gatewayService
      - telemetry             # reads otel-gateway.exports.telemetry -> parent root
```

However, look at line 245 of `dependencies.go`:

```go
cvals, err = MergeValues(c, nil)
```

Notice the `nil` second argument! `processImportValues` coalesces only the chart's own `values.yaml` files (subchart defaults plus the parent chart's built-in `values.yaml`) - it does **not** receive user-supplied `-f` files or `--set` flags. In our live verification:

- Adding `otel-gateway.service.otlpHttpPort: 5318` inside `observability-stack/values.yaml` changed the imported parent value `gatewayService.otlpHttpPort` to `"5318"`.
- Passing `--set otel-gateway.service.otlpHttpPort=5318` on the CLI left `gatewayService.otlpHttpPort` at `"4318"`.

**Fix**: Use `import-values` only to promote static chart defaults from an aliased subchart up to the parent. If a value must be dynamically overridden at deploy time with `-f` or `--set`, read it directly from `.Values.otel-gateway` or share it downward via `.Values.global`.

### Trap 4: `global:` Fan-Out and Multi-Level Nested Aliases

When a subchart is nested inside another subchart and **both** layers use aliases, Helm recursively chains `subpath := path + t.Metadata.Name + "."` (`processDependencyEnabled`) and walks `dest[subchart.Name()]` (`coalesceDeps`). Meanwhile, `coalesceGlobals` copies top-level `global:` into every aliased node in the tree.

```mermaid
flowchart LR
    P["platform-umbrella (root)"] -->|"telemetry-tier:"| M["collector-bundle aliased as telemetry-tier"]
    M -->|"edge-collector:"| L["opentelemetry-collector aliased as edge-collector"]
    P -.->|"global: (fanned out to all levels)"| M
    P -.->|"global: (fanned out to all levels)"| L
    X["Wrong: collector-bundle.opentelemetry-collector.*"] -.->|"Silently ignored"| DROP["Orphan key in root values"]
    Y["Wrong: telemetry-tier.opentelemetry-collector.*"] -.->|"Silently ignored"| DROP2["Orphan key in telemetry-tier values"]
```

For a 3-level hierarchy (`platform-umbrella` -> `alias: telemetry-tier` -> `alias: edge-collector`):

- `--set collector-bundle.opentelemetry-collector.replicaCount=5` is silently ignored (`replicas: 1`).
- `--set telemetry-tier.opentelemetry-collector.replicaCount=5` is silently ignored (`replicas: 1`).
- `--set telemetry-tier.edge-collector.replicaCount=5` routes cleanly (`replicas: 5`), and `--set telemetry-tier.edge-collector.enabled=false` disables the inner aliased chart.

Watch out for the flip side of `global:` fan-out: any key placed under `global:` reaches **every** aliased copy (for details on auditing which subcharts actually honor `global:` image settings, see [how to find subchart images that ignore a Helm global registry override](https://oneuptime.com/blog/post/2026-11-29-helm-find-images-ignoring-global-registry/view)). Putting an instance-specific value like `global.fullnameOverride` or `global.mode` in `global:` will bleed across both `otel-agent` and `otel-gateway`. Keep `global:` strictly for cluster-wide settings like `global.oneuptime.endpoint` or `global.imageRegistry`.

### Trap 5: `.Chart.Name` Changes, `--show-only` Paths, and Duplicate Resource Collisions

Because `getAliasDependency` overwrites `c.Metadata.Name = dep.Alias`, three template-time behaviors change immediately:

1. **`--show-only` (`-s`) requires the alias path**:
   ```bash
   # FAILS:
   helm template obs ./observability-stack \
     -s charts/opentelemetry-collector/templates/workload.yaml
   # Error: could not find template charts/opentelemetry-collector/templates/workload.yaml in chart

   # SUCCEEDS:
   helm template obs ./observability-stack \
     -s charts/otel-gateway/templates/workload.yaml
   ```
2. **Standard `_helpers.tpl` helpers stay collision-free automatically**: Helm's standard `fullname` helper uses `default .Chart.Name .Values.nameOverride`. Because `.Chart.Name` becomes `otel-agent` in one clone and `otel-gateway` in the other, `obs-otel-agent` and `obs-otel-gateway` never collide.
3. **Hardcoded names or identical `fullnameOverride` values collide immediately**: If a third-party subchart hardcodes a `ConfigMap`, `ClusterRole`, or `ServiceAccount` name without incorporating `.Chart.Name`, or if you accidentally set the same `fullnameOverride` on both aliases, `helm template` emits two resources with the exact same `kind` and `metadata.name` (e.g., two `Deployment/shared-otel` objects), causing `helm install` / `helm upgrade` to fail on the cluster with a duplicate resource error.

**Fix**: Never share `fullnameOverride` across aliased subcharts. When aliasing an upstream chart that creates cluster-scoped objects (`ClusterRole`, `ClusterRoleBinding`, `IngressClass`), verify with `helm template` that every resource name incorporates `.Chart.Name` or is overridden per alias (`otel-agent.fullnameOverride` vs `otel-gateway.fullnameOverride`).

### Trap 6: Disallowed Alias Characters and `--set` Escaping

In [`pkg/chart/chart.go`](https://github.com/helm/helm/blob/v3.22.2/pkg/chart/chart.go) line 31, Helm enforces a strict regex for alias names:

```go
var aliasNameFormat = regexp.MustCompile("^[a-zA-Z0-9_-]+$")
```

Dots (`.`) are forbidden in `alias:` because Helm uses dots as YAML path separators across `PathValue`, `Table`, and `--set`. Setting `alias: otel.gateway` fails immediately at chart load time:

```text
Error: validation: dependency "opentelemetry-collector" has disallowed characters in the alias
```

Hyphens (`-`) and underscores (`_`) are legal and work directly in `--set` without escaping. However, if you set nested keys **inside** an aliased subchart that contain literal dots - such as Kubernetes annotations - you still need to escape those inner dots with `\.`, single-quote the argument in your shell, and use `--set-string` for boolean-like annotation values so Kubernetes receives `"true"` instead of a YAML boolean:

```bash
helm template obs ./observability-stack \
  --set-string 'otel-gateway.podAnnotations.prometheus\.io/scrape=true' \
  -s charts/otel-gateway/templates/workload.yaml
```

Prefer `-f overrides.yaml` over long `--set` flags whenever overrides contain dots, slashes, commas, or complex maps.

## Fail Fast with `values.schema.json` (No More Silent Ignored Keys)

Helm intentionally allows arbitrary extra keys in `values.yaml` and `--set` by default. The cleanest way to turn a silent typo (`opentelemetry-collector:` or `otel-gatewy:`) into an immediate build and deploy error is adding a strict root `values.schema.json` with `"additionalProperties": false`.

```mermaid
sequenceDiagram
    participant Dev as Developer / CI
    participant Helm as Helm CLI
    participant Deps as ProcessDependenciesWithMerge
    participant Schema as ValidateAgainstSchema

    Note over Dev,Schema: Without values.schema.json
    Dev->>Helm: helm upgrade --set opentelemetry-collector.replicaCount=5
    Helm->>Deps: Rewrite subcharts to otel-agent and otel-gateway
    Deps-->>Helm: Coalesce leaves opentelemetry-collector orphaned
    Helm-->>Dev: Exit 0 (silent bug - gateway stays at replicas=2)

    Note over Dev,Schema: With strict root values.schema.json
    Dev->>Helm: helm upgrade --set opentelemetry-collector.replicaCount=5
    Helm->>Deps: Rewrite subcharts and run import-values
    Deps-->>Helm: Return aliased chart tree and imported values
    Helm->>Schema: ToRenderValuesWithSchemaValidation validates coalesced values
    Schema-->>Helm: Rejected - additional property opentelemetry-collector not allowed
    Helm-->>Dev: Exit 1 (fails fast before touching cluster)
```

Add `observability-stack/values.schema.json` listing **only** the parent chart's allowed top-level keys, including every declared `alias:`:

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "global": {
      "type": "object"
    },
    "tags": {
      "type": "object"
    },
    "gatewayService": {
      "type": "object"
    },
    "otlpPath": {
      "type": "string"
    },
    "otel-agent": {
      "type": "object"
    },
    "otel-gateway": {
      "type": "object"
    }
  }
}
```

> **Important `import-values` catch**: Notice `gatewayService` and `otlpPath` in the schema above. Because `ProcessDependenciesWithMerge` injects `import-values` targets into the parent chart's `Values` **before** `ValidateAgainstSchema` runs, any root `values.schema.json` with `"additionalProperties": false` must also declare every parent key created by `import-values`. Otherwise Helm rejects its own imported values.

Now test the exact same mistake against `helm template` or `helm lint`:

```bash
helm template obs ./observability-stack \
  --set opentelemetry-collector.replicaCount=4
```

```text
Error: values don't meet the specifications of the schema(s) in the following chart(s):
observability-stack:
- (root): Additional property opentelemetry-collector is not allowed
```

Even better, Helm automatically validates each subchart's own `values.schema.json` against `values[<alias>]`. If `opentelemetry-collector/values.schema.json` enforces `"minimum": 1` on `replicaCount` and someone passes `--set otel-gateway.replicaCount=0`, Helm pinpoints the exact alias:

```text
Error: values don't meet the specifications of the schema(s) in the following chart(s):
otel-gateway:
- replicaCount: Must be greater than or equal to 1
```

(Exact schema error phrasing varies slightly by Helm version: Helm 3.12 prints `- (root): Additional property ... is not allowed` and `- replicaCount: Must be greater than or equal to 1`, while Helm 3.15+ / 3.22+ and Helm v4 use `santhosh-tekuri/jsonschema` and print `- at '': additional properties '...' not allowed` and `- at '/replicaCount': minimum: got 0, want 1`.)

Keep schemas self-contained without external HTTP or file `$ref` links - both for air-gapped environments and because modern Helm releases (`v3.22+` and `v4`) block external `$ref` resolution by default (see our guide on [making Helm chart JSON schemas self-contained for air-gapped validation](https://oneuptime.com/blog/post/2026-11-29-helm-self-contained-json-schema-air-gapped/view)).

## Diagnostic Workflow: Proving Which Key Won

When an override does not show up in rendered manifests, walk through this decision tree before editing templates:

```mermaid
flowchart TD
    S["Override missing in rendered manifest"] --> Q1["List rendered templates: helm template ... | grep '^# Source:'"]
    Q1 --> Q2{"Does the subchart appear in Source output at all?"}
    Q2 -->|"No"| F1["Subchart disabled: check condition: (exact YAML path) and tags: precedence"]
    Q2 -->|"Yes"| Q3{"Does your key match charts/ALIAS/ (or outer-alias.inner-alias)?"}
    Q3 -->|"No"| F2["Key mismatch: rename override to match the active alias path"]
    Q3 -->|"Yes"| Q4{"Is the parent reading the value via import-values?"}
    Q4 -->|"Yes"| F3["import-values ignores CLI --set / -f; move override to values.yaml or global:"]
    Q4 -->|"No"| Q5{"Did global: or a later -f file overwrite it?"}
    Q5 -->|"Yes"| F4["Inspect computed values with helm upgrade --dry-run --debug or helm get values -a"]
    Q5 -->|"No"| F5["Inspect subchart template with helm template -s charts/ALIAS/templates/FILE.yaml"]
```

Use the right diagnostic command depending on whether you are working offline in CI or against a live cluster:

| Scenario | Command | What It Proves |
| --- | --- | --- |
| Discover exact active alias names offline | `helm template obs ./chart \| grep '^# Source:'` | Lists every rendered template path as `<parent>/charts/<alias>/templates/...` |
| Inspect one aliased subchart's output offline | `helm template obs ./chart -s charts/otel-gateway/templates/workload.yaml` | Proves overrides reached the exact aliased template without noise from sibling charts |
| Validate top-level keys against `values.schema.json` | `helm lint ./chart -f prod-values.yaml` | Catches unaliased keys, typos, and subchart schema violations before cluster deployment |
| Inspect both `USER-SUPPLIED VALUES` and `COMPUTED VALUES` against a cluster | `helm upgrade --install obs ./chart --dry-run --debug -f prod-values.yaml` | Shows orphaned user-supplied keys alongside the actual coalesced alias tables |
| Compare live release overrides vs computed values | `helm get values obs` vs `helm get values obs -a` | Reveals when a user-supplied key under the original name was never merged into the alias table |

One practical caveat: `helm template --debug` prints debug log lines and rendered manifests, **not** the `COMPUTED VALUES:` block that `helm install --dry-run --debug` prints against a cluster. Offline, combine `helm lint` (backed by `values.schema.json`) with `helm template -s charts/<alias>/templates/...` to verify exact rendered fields.

## End-to-End CI Verification Script

To prevent alias regressions, key typos, and duplicate-resource collisions from reaching staging or production, drop this zero-dependency script into CI. It runs `helm lint`, scans the full rendered manifest stream for duplicate `Kind/Namespace/Name` objects across aliased subcharts, and asserts that each alias received its intended overrides:

```bash
#!/usr/bin/env bash
set -euo pipefail

CHART_DIR="${1:?usage: verify-alias-overrides.sh <chart-dir> [helm-args...]}"
shift

# 1. Fail fast if parent or subchart values.schema.json rejects unaliased or typo keys
helm lint "${CHART_DIR}" "$@"

# 2. Render full manifest stream
RENDERED="$(helm template ci-verify "${CHART_DIR}" "$@")"

# 3. Verify no duplicate Kind/Namespace/Name resources across aliased subcharts
DUPES="$(printf '%s\n' "${RENDERED}" | awk '
  /^---$/ {
    if (kind != "" && name != "") {
      key = kind "/" (ns == "" ? "release-ns" : ns) "/" name
      count[key]++
    }
    kind=""; name=""; ns=""; in_meta=0; next
  }
  /^kind:[[:space:]]+/ { kind=$2; gsub(/"/, "", kind); next }
  /^metadata:[[:space:]]*$/ { in_meta=1; next }
  /^[^[:space:]]/ { in_meta=0 }
  in_meta && /^  name:[[:space:]]+/ { name=$2; gsub(/"/, "", name); next }
  in_meta && /^  namespace:[[:space:]]+/ { ns=$2; gsub(/"/, "", ns); next }
  END {
    if (kind != "" && name != "") {
      key = kind "/" (ns == "" ? "release-ns" : ns) "/" name
      count[key]++
    }
    for (k in count) {
      if (count[k] > 1) print k " (rendered " count[k] " times)"
    }
  }
')"

if [[ -n "${DUPES}" ]]; then
  echo "ERROR: duplicate Kubernetes resources across aliased subcharts:" >&2
  printf '%s\n' "${DUPES}" >&2
  exit 1
fi

# 4. Assert specific alias overrides landed in the intended subchart templates
GW_MANIFEST="$(helm template ci-verify "${CHART_DIR}" "$@" -s charts/otel-gateway/templates/workload.yaml)"
AGENT_MANIFEST="$(helm template ci-verify "${CHART_DIR}" "$@" -s charts/otel-agent/templates/workload.yaml)"

printf '%s\n' "${GW_MANIFEST}" | grep -qE '^[[:space:]]*replicas:[[:space:]]*4[[:space:]]*$' || {
  echo "ERROR: otel-gateway did not receive replicas: 4" >&2
  exit 1
}
printf '%s\n' "${AGENT_MANIFEST}" | grep -qE '^kind:[[:space:]]*DaemonSet[[:space:]]*$' || {
  echo "ERROR: otel-agent did not render as DaemonSet" >&2
  exit 1
}

echo "OK: schema valid, zero duplicate resources, and alias overrides verified."
```

Run it against your umbrella chart in CI:

```bash
./verify-alias-overrides.sh ./observability-stack --set otel-gateway.replicaCount=4
```

- Passing a valid alias override prints `OK: schema valid, zero duplicate resources, and alias overrides verified.` and exits `0`.
- Passing `--set opentelemetry-collector.replicaCount=4` fails immediately at step 1 via `values.schema.json`.
- Accidentally giving two aliased subcharts of the same kind (such as two `Deployment` workloads or shared `ServiceAccount`/`ConfigMap` templates) the same `fullnameOverride` fails immediately at step 3 with `Deployment/release-ns/shared-otel (rendered 2 times)`.

## Summary

Routing overrides cleanly to aliased Helm subcharts comes down to five rules:

1. **Key every override by `alias:`, never `name:`**: `getAliasDependency` overwrites `Metadata.Name = dep.Alias` before values coalesce, so keys under the original chart name are silently orphaned.
2. **Chain nested aliases at every level**: A subchart aliased inside an aliased subchart requires `<outer-alias>.<inner-alias>.<key>`.
3. **Update `condition:` paths manually and watch `tags:` precedence**: Helm evaluates `condition:` verbatim after `tags:`, so an unrewritten `condition:` or a subchart's default `enabled: true` will override your tag toggle.
4. **Reserve `global:` for truly shared configuration**: `global:` fans out to every aliased instance - great for shared endpoints like `https://oneuptime.com/otlp`, dangerous for per-instance fields like `fullnameOverride`.
5. **Enforce `"additionalProperties": false` in the root `values.schema.json`**: Turn silent ignored overrides into immediate `helm lint` and `helm template` failures, remembering to include any parent keys populated by `import-values`.

## References

- [Helm Official Documentation - Charts (Alias, Tags, Condition, Import-Values)](https://helm.sh/docs/topics/charts/) (and [Helm v3 Charts Reference](https://helm.sh/docs/v3/topics/charts/))
- [Helm Official Documentation - Subcharts and Global Values](https://helm.sh/docs/chart_template_guide/subcharts_and_globals/)
- [Helm Official Documentation - Values Files](https://helm.sh/docs/chart_template_guide/values_files/)
- [Helm v3.22.2 Source - `pkg/chartutil/dependencies.go`](https://github.com/helm/helm/blob/v3.22.2/pkg/chartutil/dependencies.go) and [`pkg/chartutil/coalesce.go`](https://github.com/helm/helm/blob/v3.22.2/pkg/chartutil/coalesce.go)
- [Helm v4.3.3 Source - `pkg/chart/v2/util/dependencies.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/chart/v2/util/dependencies.go) and [`pkg/chart/common/util/coalesce.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/chart/common/util/coalesce.go)
- [OneUptime OpenTelemetry Documentation](https://oneuptime.com/docs/en/telemetry/open-telemetry)
