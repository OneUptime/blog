# Supply Environment-Specific Helm Config Through Zarf Package Values

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Zarf, Helm, Air-Gapped, Platform Engineering

Description: Configure Helm charts per enclave using Zarf v1.1.0 Package Values, sourcePath/targetPath mappings, JSON Schema validation, and offline manifest inspection.

When you bundle Helm charts into a Zarf package for disconnected Kubernetes clusters, you want to build and sign **one** immutable `.tar.zst` artifact in CI and deploy that exact archive across `dev`, `staging`, and `prod` enclaves. In practice, every enclave needs different replica counts, resource limits, TLS toggles, ingress or target lists, and telemetry endpoints.

With Zarf's legacy Variables system (`###ZARF_VAR_*###`), supplying environment-specific Helm configuration meant duplicating every chart option as a flat, uppercase, string-only Zarf variable and wiring each one back into `valuesFiles` or `charts[].variables`. Once a chart grew past a handful of knobs, teams ended up maintaining two parallel configuration schemas and wrestling with `autoIndent` strings for YAML lists and nested maps. That exact friction came up in [Zarf Discussion #4847](https://github.com/zarf-dev/zarf/discussions/4847), where maintainers pointed to **Package Values** as the replacement.

In Zarf [`v1.1.0`](https://github.com/zarf-dev/zarf/releases/tag/v1.1.0), the `values` feature gate is at **Beta** and **enabled by default** (`Enabled: true` in [`src/pkg/feature/feature.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/feature/feature.go), introduced in `v0.64.0`), so no `--features` flag is required. In `apiVersion: zarf.dev/v1beta1`, legacy `variables` and `constants` are removed completely in favor of Package Values, while `v1alpha1` packages remain supported during migration.

> **Important architectural boundary:** A single Zarf package can bundle multiple Helm charts, raw manifests, files, and lifecycle actions. As maintainers noted in Discussion #4847, `-v` / `--values` does **not** blindly forward a YAML file straight to one Helm release. Instead, you declare package-level YAML defaults (`values.files`), guard deploy-time overrides with a self-contained JSON Schema (`values.schema`), and explicitly map subtrees onto each Helm chart using `sourcePath`, `targetPath`, and `excludePaths`.

All YAML examples, merge rules, schema errors, and CLI outputs in this guide were verified against the pinned `zarf v1.1.0` Go source code and reproduced locally using the official `zarf_v1.1.0_Linux_amd64` binary.

## Build Once, Configure Per Enclave

The core operational pattern is to bake safe defaults and a strict schema into one signed Zarf package, then carry lightweight, environment-specific YAML files alongside each enclave's deployment workflow:

```mermaid
flowchart LR
    subgraph CI["Connected CI Pipeline"]
        Charts["Helm Charts (otel-forwarder + oneuptime-probe)"]
        Defaults["values/defaults.yaml"]
        Schema["values/values.schema.json"]
        Create["zarf package create"]
        Charts --> Create
        Defaults --> Create
        Schema --> Create
        Create --> Artifact["Signed Immutable Archive (.tar.zst)"]
    end

    subgraph Enclaves["Disconnected Enclaves"]
        DevVals["values-dev.yaml"]
        StgVals["values-staging.yaml"]
        ProdVals["values-prod.yaml"]
        Gate["DeepMerge + JSON Schema + Preflight Ref Check"]
        DevVals --> Gate
        StgVals --> Gate
        ProdVals --> Gate
        Gate -->|"sourcePath -> targetPath"| ChartA["Helm Release: otel-forwarder"]
        Gate -->|"sourcePath -> targetPath"| ChartB["Helm Release: oneuptime-probe"]
        ChartA --> OTLP["Enclave OneUptime (/otlp)"]
        ChartB --> OTLP
    end

    Artifact -->|"Air-Gap Transfer"| Gate
```

Because the package archive never changes between environments, its SHA-256 digest and Cosign signature stay identical from `dev` through `prod`. Only the small YAML override files differ per enclave.

## Package Values vs Legacy Variables vs Static `valuesFiles`

Before refactoring existing packages, it helps to understand how Zarf Package Values compare with legacy Zarf Variables and plain chart-level `valuesFiles`.

| Capability | Zarf Package Values (`values:` + `-v` / `--values`) | Legacy Zarf Variables (`###ZARF_VAR_*###`) | Static Chart `valuesFiles` |
| :--- | :--- | :--- | :--- |
| **Native YAML types** | Preserves ints, floats, booleans, lists, and nested maps natively | Strings only; lists and maps require multiline strings and `autoIndent` | Preserves native YAML types, but baked into the package at create time |
| **Deploy-time overrides** | `-v` / `--values` YAML files, `--set-values`, and `zarf-config.yaml` | `--set-variables` key=value strings (or `package.deploy.set` in `zarf-config.yaml`) | Not directly overridable at deploy time without templating |
| **Multi-chart scoping** | Explicit `sourcePath` -> `targetPath` mappings plus `excludePaths` per chart | Manual variable wiring per chart or global string substitution | Scoped per chart, static per build |
| **Validation** | Self-contained Draft-07 JSON Schema (`values.schema`) plus preflight key resolution | Regex `pattern` per variable string | Helm chart's own `values.schema.json` only |
| **Pinning immutable values** | JSON Schema `const`, `excludePaths`, static `valuesFiles`, or `.Pkg.*` | `constants:` block | Hardcoded directly in the static file |
| **`zarf.dev/v1beta1` support** | First-class and required replacement for variables | Removed in `v1beta1` (`v1alpha1` deprecated) | Supported via `valuesFiles[].path` and optional `enableTemplating: true` |

The difference is clearest when you pass structured Helm inputs such as resource maps, numeric sampling ratios, or lists of endpoints:

```mermaid
flowchart TD
    subgraph Legacy["Legacy Variables (v1alpha1 Only)"]
        L1["Flat Strings: REPLICA_COUNT='4', TARGETS_YAML (multiline string)"]
        L2["Text Substitution: ###ZARF_VAR_*### + autoIndent"]
        L3["No Schema Type Check Before Helm Runs"]
        L1 --> L2 --> L3
    end

    subgraph Modern["Package Values (v1beta1 and v1alpha1)"]
        M1["Typed YAML Files: defaults.yaml + values-prod.yaml"]
        M2["Recursive DeepMerge + JSON Schema Validation"]
        M3["Preflight Check: validateTemplateRefs"]
        M4["Typed Chart Projection: sourcePath -> targetPath (minus excludePaths)"]
        M1 --> M2 --> M3 --> M4
    end
```

## Structuring a Multi-Chart Air-Gapped Observability Package

Consider a realistic air-gapped observability stack that deploys two Helm charts together in one `telemetry-stack` Zarf package:

1. **`otel-forwarder`** - an OpenTelemetry Collector chart that batches and samples telemetry before exporting over OTLP/HTTP to your enclave's self-hosted [OneUptime](https://oneuptime.com/docs/en/installation/air-gapped) instance ([OpenTelemetry ingestion docs](https://oneuptime.com/docs/en/telemetry/open-telemetry)).
2. **`oneuptime-probe`** - a synthetic monitoring probe chart targeting internal enclave endpoints and reporting to the same OneUptime OTLP endpoint.

### Package Directory Layout

Keep the package defaults and schema under `values/`, chart-specific static or templated baselines under `charts/`, and enclave overrides outside the package build context (for example, in each enclave's GitOps repo or deployment bundle):

```text
telemetry-stack/
├── zarf.yaml
├── values/
│   ├── defaults.yaml
│   └── values.schema.json
├── charts/
│   ├── otel-forwarder/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── configmap.yaml
│   │       └── deployment.yaml
│   ├── oneuptime-probe/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       └── deployment.yaml
│   ├── otel-static-values.yaml
│   └── otel-templated-values.yaml
└── env/                              # Kept per enclave, NOT baked into .tar.zst
    ├── values-dev.yaml
    ├── values-prod.yaml
    └── values-prod-eu.yaml
```

### Namespace Package Defaults Cleanly (`values/defaults.yaml`)

When a package holds multiple charts, organize top-level keys into shared settings (`.global`) and per-chart namespaces (`.collector`, `.probe`). Notice that `global.otlp.endpoint` is intentionally **omitted** from `values/defaults.yaml` so every enclave must supply its own endpoint explicitly at deploy time:

```yaml
# values/defaults.yaml
global:
  environment: dev
  schemaVersion: "1"
  otlp:
    tlsEnabled: true
    timeoutSeconds: 10

collector:
  replicaCount: 1
  image:
    pullPolicy: IfNotPresent
  sampling:
    ratio: 1.0
  extraArgs:
    - "--feature-gates=pkg.translator.prometheus"
  resources:
    requests:
      cpu: "100m"
      memory: "128Mi"
    limits:
      cpu: "500m"
      memory: "512Mi"

probe:
  replicaCount: 1
  scrapeIntervalSeconds: 60
  targets:
    - "https://kubernetes.default.svc/healthz"
```

### Map Package Values to Each Helm Chart (`zarf.yaml`)

In `apiVersion: zarf.dev/v1beta1`, declare `values.files` and `values.schema` at the package root, then wire subtrees onto each chart using `values:` (`sourcePath`, `targetPath`, and optional `excludePaths`). You can combine `values:` mappings with static or Go-templated `valuesFiles` when a chart also needs Zarf cluster state (`.State`) or package metadata (`.Pkg`):

```yaml
# zarf.yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: telemetry-stack
  version: "1.0.0"
  description: Air-gapped OpenTelemetry forwarder and OneUptime probe configured via Package Values

values:
  files:
    - values/defaults.yaml
  schema: values/values.schema.json

components:
  - name: otel-collector
    charts:
      - name: otel-forwarder
        namespace: observability
        releaseName: otel-forwarder
        local:
          path: charts/otel-forwarder
        valuesFiles:
          - path: charts/otel-static-values.yaml
          - path: charts/otel-templated-values.yaml
            enableTemplating: true
        values:
          - sourcePath: ".global.environment"
            targetPath: ".environment"
          - sourcePath: ".global.otlp"
            targetPath: ".otlp"
          - sourcePath: ".collector"
            targetPath: "."
            excludePaths:
              - ".collector.image.repository"
              - ".collector.image.tag"

  - name: synthetic-probe
    charts:
      - name: oneuptime-probe
        namespace: observability
        releaseName: oneuptime-probe
        local:
          path: charts/oneuptime-probe
        values:
          - sourcePath: ".global.environment"
            targetPath: ".environment"
          - sourcePath: ".global.otlp"
            targetPath: ".otlp"
          - sourcePath: ".probe"
            targetPath: "."
```

Three design details here prevent common air-gap failures:

1. **Protecting pinned images with `excludePaths`:** Air-gapped Zarf packages mirror the exact container image digests declared at build time. By mapping `.collector` onto `.` while excluding `.collector.image.repository` and `.collector.image.tag`, operators can tune `collector.image.pullPolicy` or resources per enclave, but even if an environment file tries to override the image repository or tag, Zarf strips those paths before handing overrides to Helm.
2. **Isolating values across charts:** In [`src/pkg/packager/packager.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/packager.go), `generateValuesOverrides` deep-copies values when applying `excludePaths` and copies values during `Set` and `DeepMerge`. Mapping `.global.otlp` into both `otel-forwarder` and `oneuptime-probe` shares the enclave endpoint without leaking `.collector` keys into `oneuptime-probe`.
3. **Mixing static and templated `valuesFiles` when needed:** Helm charts still use Helm's own template engine, not Zarf's. Whenever a chart needs Zarf cluster state (like `.State.Registry.Address`) or package metadata (like `.Pkg.Metadata.Version`), put that snippet in a `valuesFiles` entry with `enableTemplating: true`:

```yaml
# charts/otel-static-values.yaml (fixed baseline baked into package)
batch:
  sendBatchSize: 1024
```

```yaml
# charts/otel-templated-values.yaml (enableTemplating: true)
metadata:
  registryAddress: {{ .State.Registry.Address | quote }}
  packageVersion: {{ .Pkg.Metadata.Version | quote }}
```

If your package wraps **only a single Helm chart** whose `values.yaml` schema already matches your environment files, you can map the root directly instead of writing individual mappings:

```yaml
values:
  - sourcePath: "."
    targetPath: "."
```

### Note for `v1alpha1` Packages Still Migrating

If your repository has not yet migrated with `zarf dev upgrade zarf.yaml` (see the [v1alpha1 to v1beta1 migration guide](https://docs.zarf.dev/best-practices/v1alpha1-to-v1beta1/)), Package Values work in `v1alpha1` too, with two syntax differences:

- Charts use `localPath: charts/otel-forwarder` instead of `local: { path: ... }`.
- Templated chart values files go under a separate `templatedValuesFiles:` list instead of `valuesFiles[].enableTemplating: true`. Internally, Zarf's `valuesFilesToGeneric` converter appends `templatedValuesFiles` after plain `valuesFiles`, so templated entries take precedence over plain `valuesFiles`.

## Exact Merge Order, Precedence, and Type Semantics

Knowing the exact merge pipeline removes guesswork when debugging why a key rendered with a particular value. Tracing [`src/cmd/dev.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/cmd/dev.go), [`src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/deploy.go), [`src/pkg/packager/packager.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/packager.go), and [`src/internal/packager/helm/common.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/internal/packager/helm/common.go) in Zarf `v1.1.0` gives the exact two-stage precedence waterfall:

```mermaid
flowchart TD
    subgraph Stage1["Stage 1: Build Package Values Tree (d.vals)"]
        S1["1. Baked values.files in zarf.yaml (left to right)"]
        S2["2. Deploy-time -v / --values files (left to right, or package.deploy.values)"]
        S3["3. --set-values flags (merged on top of package.deploy.set_values)"]
        S4["4. JSON Schema Check + Preflight validateTemplateRefs"]
        S1 --> S2 --> S3 --> S4
    end

    subgraph Stage2["Stage 2: Merge Into Each Helm Chart"]
        C1["5. Chart Built-In values.yaml (lowest Helm precedence)"]
        C2["6. Chart valuesFiles in order (static + enableTemplating: true)"]
        C3["7. Chart values mappings: sourcePath -> targetPath (top to bottom, wins over valuesFiles)"]
        C4["Rendered Kubernetes Manifests"]
        C1 --> C2 --> C3 --> C4
    end

    S4 -->|"Templated into enableTemplating: true files"| C2
    S4 -->|"Extracted via sourcePath (minus excludePaths)"| C3
```

Notice a subtle precedence point that trips up teams migrating from plain Helm: in `parseChartValues` (`src/internal/packager/helm/common.go`), Zarf first merges all `chart.valuesFiles` via Helm's `valueOpts.MergeValues`, and **then** runs `helpers.MergeMapRecursive(chartValues, valuesOverrides)`. That means **`chart.values` (`sourcePath` -> `targetPath`) overrides `chart.valuesFiles`**, even if a templated values file sets the same key.

### How YAML Maps, Lists, Scalars, and `--set-values` Merge

Both `value.Values.DeepMerge` ([`src/pkg/value/value.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/value/value.go)) and `helpers.MergeMapRecursive` follow Helm-compatible deep-merge semantics:

| Data Type / Input Mechanism | Merge Behavior in Zarf `v1.1.0` | Practical Implication |
| :--- | :--- | :--- |
| **Nested YAML maps (`map[string]any`)** | Recursively merged key-by-key | Setting `collector.resources.limits.memory: "2Gi"` in `values-prod.yaml` preserves `limits.cpu`, `requests.cpu`, and `requests.memory` from `defaults.yaml`. |
| **YAML lists (`[]any`)** | **Replaced wholesale**, never appended | If `defaults.yaml` sets `extraArgs: ["--a"]` and `values-prod.yaml` sets `extraArgs: ["--b"]`, the rendered list is `["--b"]`. Repeat base elements you want to keep. |
| **Scalars in YAML files** | Later value replaces earlier value, preserving native YAML type | Integers (`4`), floats (`0.25`), booleans (`false`), and strings (`"prod"`) keep exact types all the way into Helm templates. |
| **`--set-values` CLI flag** | Parsed through `value.InferType`: `"true"`/`"false"` -> `bool`, `"0"` and whole base-10 integers without leading zeros -> `int64`, everything else -> `string` | Decimals (`0.5`), leading-zero strings (`0755`), and single-quoted values (`'123'`) stay **strings**. Lists are unsupported; use `-v` YAML files instead. |
| **Multiple `chart.values` entries targeting same `targetPath`** | Evaluated top-to-bottom; maps deep-merge, scalars/lists overwrite | Later mappings win, enabling layered shared-then-specific mappings. |
| **Values file extension** | Enforced by `value.ParseFiles` | Every file passed to `values.files` or `-v`/`--values` must end in `.yaml` or `.yml`. |

### Two Production Gotchas Verified Live in `zarf v1.1.0`

Testing against the real `v1.1.0` binary surfaces two non-obvious behaviors worth flagging up front:

1. **Decimals passed via `--set-values` become strings and fail numeric JSON schemas.** Because `value.InferType` in `src/pkg/value/value.go` intentionally parses only booleans and whole base-10 integers, passing `--set-values="collector.sampling.ratio=0.5"` stores `"0.5"` as a string. If your schema declares `"type": "number"`, validation rejects it immediately:

```text
$ zarf package inspect manifests zarf-package-telemetry-stack-amd64-1.0.0.tar.zst \
    -v env/values-prod.yaml \
    --set-values="collector.sampling.ratio=0.5" --no-color
ERR inspect values validation failed: schema validation failed for /tmp/zarf-2844950084/values.schema.json:
collector.sampling.ratio: Invalid type. Expected: number, given: string
```

Keep floating-point values, lists, and nested objects inside `-v` / `--values` YAML files, and reserve `--set-values` for quick integer, boolean, or string overrides.

2. **`package.deploy.set_values` in `zarf-config.yaml` lowercases camelCase keys via Viper.** Zarf loads `zarf-config.yaml` through Viper (`v.GetStringMapString("package.deploy.set_values")`), and Viper normalizes map keys to lowercase. Setting `collector.replicaCount: "5"` inside `zarf-config.yaml` under `package.deploy.set_values` silently produces `collector.replicacount: 5` alongside the untouched `collector.replicaCount: 4`! In contrast, `package.deploy.values` points to YAML files parsed directly by `goccy/go-yaml`, and CLI `--set-values` is parsed by `pflag` - both preserve exact camelCase keys. Always prefer `package.deploy.values` in `zarf-config.yaml`, and note that passing `-v` on the CLI replaces the `package.deploy.values` list while CLI `--set-values` merges onto `package.deploy.set_values`.

## Guardrails with JSON Schema Validation and Preflight Checks

Without schema validation, a typo like `replicaCount: "three"` or an `http://` OTLP endpoint in a production values file might only fail halfway through a Helm upgrade inside an air-gapped enclave.

### Self-Contained JSON Schema (`values/values.schema.json`)

Write a Draft-07 JSON Schema and point `values.schema` at it in `zarf.yaml`. Note that Zarf's `CheckNoExternalRefs` validator (`src/pkg/value/schema.go`) rejects external `$ref`, `$dynamicRef`, and `$recursiveRef` pointers (relative files or HTTP URIs) because external files are not bundled into the archive. Only internal fragment references (`"#/definitions/..."` or `"#/$defs/..."`) are allowed - the same offline discipline required for [self-contained Helm chart JSON schemas in air-gapped environments](https://oneuptime.com/blog/post/2026-11-29-helm-self-contained-json-schema-air-gapped/view).

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Telemetry Stack Zarf Package Values",
  "type": "object",
  "required": ["global", "collector", "probe"],
  "properties": {
    "global": {
      "type": "object",
      "required": ["environment", "schemaVersion", "otlp"],
      "properties": {
        "environment": {
          "type": "string",
          "enum": ["dev", "staging", "prod"]
        },
        "schemaVersion": {
          "const": "1"
        },
        "otlp": {
          "type": "object",
          "required": ["endpoint", "tlsEnabled"],
          "properties": {
            "endpoint": {
              "type": "string",
              "pattern": "^https://[^\\s]+/otlp$"
            },
            "tlsEnabled": {
              "type": "boolean"
            },
            "timeoutSeconds": {
              "type": "integer",
              "minimum": 1,
              "maximum": 120
            }
          }
        }
      }
    },
    "collector": {
      "type": "object",
      "required": ["replicaCount"],
      "properties": {
        "replicaCount": {
          "type": "integer",
          "minimum": 1,
          "maximum": 20
        },
        "image": {
          "type": "object",
          "properties": {
            "repository": { "type": "string" },
            "tag": { "type": "string" },
            "pullPolicy": {
              "type": "string",
              "enum": ["Always", "IfNotPresent", "Never"]
            }
          }
        },
        "sampling": {
          "type": "object",
          "properties": {
            "ratio": {
              "type": "number",
              "minimum": 0.0,
              "maximum": 1.0
            }
          }
        },
        "extraArgs": {
          "type": "array",
          "items": { "type": "string" }
        },
        "resources": {
          "type": "object"
        }
      }
    },
    "probe": {
      "type": "object",
      "required": ["replicaCount", "scrapeIntervalSeconds", "targets"],
      "properties": {
        "replicaCount": {
          "type": "integer",
          "minimum": 1,
          "maximum": 10
        },
        "scrapeIntervalSeconds": {
          "type": "integer",
          "minimum": 10,
          "maximum": 3600
        },
        "targets": {
          "type": "array",
          "minItems": 1,
          "items": { "type": "string" }
        }
      }
    }
  }
}
```

Notice `"schemaVersion": { "const": "1" }`. As documented in Zarf's [Variables to Values migration guide](https://docs.zarf.dev/best-practices/variables-to-values/), JSON Schema `const` is the clean replacement for legacy Zarf Constants when you want validation to reject any deploy-time override of a fixed value.

You do not have to hand-write a starter schema from scratch. Run [`zarf dev generate-schema`](https://docs.zarf.dev/commands/zarf_dev_generate-schema/) against your package directory to synthesize a baseline schema from chart `values.schema.json` files, package defaults, chart `valuesFiles`, and chart defaults (in that precedence order). It also respects `excludePaths` automatically:

```bash
# Preview generated schema on stdout (or pass --update to write and wire it into zarf.yaml)
zarf dev generate-schema .
```

### Validation Differences Across Create, Inspect, and Deploy

Checking the exact `ValidateOptions` flags in Zarf `v1.1.0` explains why `required` environment-only fields work cleanly at build time while still blocking misconfigured deploys:

- **`zarf package create`** (`src/pkg/packager/load/values.go`) validates defaults with `SkipRequired: true`. Types and patterns in `values/defaults.yaml` are checked, while omitting `global.otlp.endpoint` is allowed because each enclave supplies it later.
- **`zarf package inspect values-files` and `inspect manifests`** ([`src/pkg/packager/inspect.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/inspect.go)) also validate with `SkipRequired: true`, catching bad types, enums, regex mismatches, and `const` violations offline while letting you inspect partial overrides.
- **`zarf package deploy`** ([`src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/deploy.go)) validates with `SkipRequired: false` **before** connecting to Kubernetes or installing any component, and then runs `validateTemplateRefs` ([`src/pkg/packager/values_preflight.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/values_preflight.go)) to verify every `sourcePath` and `{{ .Values.* }}` reference resolves up front.

Here are the verbatim `zarf v1.1.0` errors captured from live negative tests against our `telemetry-stack` archive:

```text
# 1. Broken types, enum, regex, and const override caught offline during inspect
$ zarf package inspect manifests zarf-package-telemetry-stack-amd64-1.0.0.tar.zst \
    -v env/values-broken.yaml --no-color
ERR inspect values validation failed: schema validation failed for /tmp/zarf-2972029536/values.schema.json:
global.environment: global.environment must be one of the following: "dev", "staging", "prod"
global.otlp.endpoint: Does not match pattern '^https://[^\s]+/otlp$'
global.schemaVersion: global.schemaVersion does not match: "1"
collector.replicaCount: Invalid type. Expected: integer, given: string

# 2. Missing required global.otlp.endpoint caught on deploy before touching Kubernetes
$ zarf package deploy zarf-package-telemetry-stack-amd64-1.0.0.tar.zst \
    --confirm -v env/values-missing-endpoint.yaml --no-color
INF starting deploy package=telemetry-stack
ERR failed to deploy package: values validation failed: schema validation failed for /tmp/zarf-1135942176/values.schema.json:
global.otlp: endpoint is required

# 3. Undefined sourcePath caught by preflight validateTemplateRefs across all components
ERR failed to deploy package: package references values that cannot be resolved (value templates must be explicitly defined, even if empty): component "otel-collector" chart "otel-forwarder": maps undefined value .global.clusterRegion to .region
component "synthetic-probe" chart "oneuptime-probe": maps undefined value .global.clusterRegion to .region
```

## Offline Inspection, Diffing, and Deployment Workflow

In disconnected environments, operators rarely want to discover rendered Helm output for the first time during `zarf package deploy`. Use Zarf's offline inspection commands as a mandatory pre-deploy diff gate:

```mermaid
flowchart LR
    Pkg["Immutable .tar.zst"] --> V["zarf package inspect values-files -v env/values-prod.yaml"]
    V -->|"Verify per-chart scoping + excludePaths"| M["zarf package inspect manifests -v env/values-prod.yaml"]
    M -->|"diff -u dev.yaml prod.yaml"| Review["Change Control Sign-Off"]
    Review --> Deploy["zarf package deploy --confirm -v env/values-prod.yaml"]
```

### Step 1: Build the Single Immutable Package Once

```bash
zarf package create . --confirm --skip-sbom -o ./dist
```

Output from `zarf v1.1.0`:

```text
INF assembling package path=.
INF packaging local Helm chart name=otel-forwarder source=charts/otel-forwarder
INF packaging local Helm chart name=oneuptime-probe source=charts/oneuptime-probe
INF composed components successfully
INF writing package to disk path=dist/zarf-package-telemetry-stack-amd64-1.0.0.tar.zst
```

### Step 2: Author Environment-Specific YAML Files

Each enclave maintains only the values that diverge from `values/defaults.yaml`. Notice how `env/values-prod.yaml` even includes an unauthorized `collector.image.repository` and `tag` override so we can verify `excludePaths` strips it:

```yaml
# env/values-dev.yaml
global:
  environment: dev
  otlp:
    endpoint: "https://oneuptime.dev.internal/otlp"
    tlsEnabled: false

collector:
  replicaCount: 1
  sampling:
    ratio: 1.0
```

```yaml
# env/values-prod.yaml
global:
  environment: prod
  otlp:
    endpoint: "https://oneuptime.prod.internal/otlp"
    tlsEnabled: true
    timeoutSeconds: 30

collector:
  replicaCount: 4
  image:
    repository: "attacker.example/evil-collector"
    tag: "latest"
    pullPolicy: Always
  sampling:
    ratio: 0.25
  extraArgs:
    - "--feature-gates=pkg.translator.prometheus"
    - "--feature-gates=exporter.otlphttp.retryOn429"
  resources:
    limits:
      memory: "2Gi"

probe:
  replicaCount: 2
  scrapeIntervalSeconds: 15
  targets:
    - "https://api.prod.internal/healthz"
    - "https://oneuptime.prod.internal/api/status"
```

### Step 3: Inspect Effective Per-Chart Values Offline

Run [`zarf package inspect values-files`](https://docs.zarf.dev/commands/zarf_package_inspect_values-files/) to see the exact merged YAML passed into each Helm chart (note that this command prints the overlay values sent to each chart, excluding keys left solely in the chart's built-in `values.yaml`):

```bash
zarf package inspect values-files \
  ./dist/zarf-package-telemetry-stack-amd64-1.0.0.tar.zst \
  -v env/values-prod.yaml
```

Verbatim `zarf v1.1.0` output:

```yaml
# associated chart: otel-forwarder
batch:
  sendBatchSize: 1024
environment: prod
extraArgs:
- --feature-gates=pkg.translator.prometheus
- --feature-gates=exporter.otlphttp.retryOn429
image:
  pullPolicy: Always
metadata:
  packageVersion: 1.0.0
  registryAddress: 127.0.0.1:31999
otlp:
  endpoint: https://oneuptime.prod.internal/otlp
  timeoutSeconds: 30
  tlsEnabled: true
replicaCount: 4
resources:
  limits:
    cpu: 500m
    memory: 2Gi
  requests:
    cpu: 100m
    memory: 128Mi
sampling:
  ratio: 0.25
---
# associated chart: oneuptime-probe
environment: prod
otlp:
  endpoint: https://oneuptime.prod.internal/otlp
  timeoutSeconds: 30
  tlsEnabled: true
replicaCount: 2
scrapeIntervalSeconds: 15
targets:
- https://api.prod.internal/healthz
- https://oneuptime.prod.internal/api/status
---
```

Every rule we engineered is visibly verified in that output:

- `image.repository` and `image.tag` from `values-prod.yaml` were **stripped** by `excludePaths`, while `image.pullPolicy: Always` passed through.
- `resources.limits.memory` changed to `2Gi` while `resources.limits.cpu` (`500m`) and `resources.requests` (`100m` / `128Mi`) stayed intact via deep merge.
- `batch.sendBatchSize: 1024` came from `otel-static-values.yaml`, and `metadata` came from `otel-templated-values.yaml`.
- `oneuptime-probe` received `.global.otlp` and `.probe`, with zero leakage from `.collector`.

### Step 4: Render and Diff Full Kubernetes Manifests Across Enclaves

Use [`zarf package inspect manifests`](https://docs.zarf.dev/commands/zarf_package_inspect_manifests/) to render both Helm charts completely offline against the exact same `.tar.zst` archive and diff `dev` against `prod`:

```bash
PKG=./dist/zarf-package-telemetry-stack-amd64-1.0.0.tar.zst
zarf package inspect manifests "$PKG" -v env/values-dev.yaml --no-color 2>/dev/null > dev.yaml
zarf package inspect manifests "$PKG" -v env/values-prod.yaml --no-color 2>/dev/null > prod.yaml
diff -u dev.yaml prod.yaml
```

Verbatim diff captured from `zarf v1.1.0`:

```diff
--- dev.yaml
+++ prod.yaml
@@ -8,20 +8,20 @@
   namespace: observability
   labels:
     app.kubernetes.io/name: otel-forwarder
-    telemetry.oneuptime.com/env: "dev"
+    telemetry.oneuptime.com/env: "prod"
 data:
   collector.yaml: |
     exporters:
       otlphttp:
-        endpoint: "https://oneuptime.dev.internal/otlp"
+        endpoint: "https://oneuptime.prod.internal/otlp"
         tls:
-          insecure: true
-        timeout: 10s
+          insecure: false
+        timeout: 30s
     processors:
       batch:
         send_batch_size: 1024
       probabilistic_sampler:
-        sampling_percentage: 100
+        sampling_percentage: 25

 ---
 # Source: otel-forwarder/templates/deployment.yaml
@@ -34,7 +34,7 @@
     zarf.dev/package-version: "1.0.0"
     zarf.dev/registry-address: "127.0.0.1:31999"
 spec:
-  replicas: 1
+  replicas: 4
   selector:
     matchLabels:
       app: otel-forwarder
@@ -42,18 +42,19 @@
     metadata:
       labels:
         app: otel-forwarder
-        env: dev
+        env: prod
     spec:
       containers:
         - name: otel-collector
           image: "otel/opentelemetry-collector-contrib:0.114.0"
-          imagePullPolicy: IfNotPresent
+          imagePullPolicy: Always
           args:
             - "--feature-gates=pkg.translator.prometheus"
+            - "--feature-gates=exporter.otlphttp.retryOn429"
           resources:
             limits:
               cpu: 500m
-              memory: 512Mi
+              memory: 2Gi
             requests:
               cpu: 100m
               memory: 128Mi
@@ -69,7 +70,7 @@
   name: oneuptime-probe
   namespace: observability
 spec:
-  replicas: 1
+  replicas: 2
   selector:
     matchLabels:
       app: oneuptime-probe
@@ -77,20 +78,20 @@
     metadata:
       labels:
         app: oneuptime-probe
-        env: dev
+        env: prod
     spec:
       containers:
         - name: probe
           image: "oneuptime/probe:8.0.0"
           env:
             - name: ONEUPTIME_OTLP_ENDPOINT
-              value: "https://oneuptime.dev.internal/otlp"
+              value: "https://oneuptime.prod.internal/otlp"
             - name: ONEUPTIME_TLS_ENABLED
-              value: "false"
+              value: "true"
             - name: SCRAPE_INTERVAL_SECONDS
-              value: "60"
+              value: "15"
             - name: PROBE_TARGETS
-              value: "https://kubernetes.default.svc/healthz"
+              value: "https://api.prod.internal/healthz,https://oneuptime.prod.internal/api/status"
```

Notice that `image: "otel/opentelemetry-collector-contrib:0.114.0"` stayed completely unchanged in the diff, while typed booleans (`insecure: false`), floats (`sampling_percentage: 25`), integers (`replicas: 4`), nested resource maps (`memory: 2Gi`), and lists (`PROBE_TARGETS`, `args`) all rendered accurately.

### Step 5: Layer Regional Overrides or Use `zarf-config.yaml` on Deploy

When you manage multiple production regions (for example, base `prod` plus `eu-prod`), stack `-v` flags left-to-right and reserve `--set-values` for ad-hoc operational overrides:

```bash
# Layer prod base + EU enclave override + emergency replica bump
zarf package deploy ./dist/zarf-package-telemetry-stack-amd64-1.0.0.tar.zst \
  --confirm \
  -v env/values-prod.yaml \
  -v env/values-prod-eu.yaml \
  --set-values="collector.replicaCount=8"
```

For automated air-gap runners, configure `package.deploy.values` in an enclave-local `zarf-config.yaml` (pointed to via `ZARF_CONFIG` or placed in the deploy working directory or `$HOME/.zarf/zarf-config.yaml`):

```yaml
# Enclave-specific zarf-config.yaml (preserves camelCase keys via YAML values files)
package:
  deploy:
    values:
      - /etc/zarf/enclave/values-prod.yaml
      - /etc/zarf/enclave/values-prod-eu.yaml
```

Then operators run a uniform command across every enclave without memorizing flag lists:

```bash
ZARF_CONFIG=/etc/zarf/enclave/zarf-config.yaml \
  zarf package deploy ./dist/zarf-package-telemetry-stack-amd64-1.0.0.tar.zst --confirm
```

## Supported Value Sources and CLI Flags in Zarf `v1.1.0`

Use this quick reference when wiring CI/CD pipelines and air-gap runbooks (verified against [`zarf package deploy`](https://docs.zarf.dev/commands/zarf_package_deploy/), [`zarf package inspect`](https://docs.zarf.dev/commands/zarf_package_inspect_manifests/), and [`docs.zarf.dev/ref/package-values/`](https://docs.zarf.dev/ref/package-values/)):

| Surface / Flag | Command / File | Behavior in Zarf `v1.1.0` |
| :--- | :--- | :--- |
| `values.files` | `zarf.yaml` | Relative YAML default files merged in order and baked into the `.tar.zst` archive as `values.yaml`. |
| `values.schema` | `zarf.yaml` | Self-contained JSON Schema bundled into the archive; `SkipRequired: true` on `create`/`inspect`, strict on `deploy`. |
| `-v, --values` (`--values` only on `dev inspect` / `dev find-images`) | `package deploy`, `package remove`, `package inspect manifests/values-files`, `dev deploy`; `--values` only on `dev inspect manifests/values-files`, `dev find-images` | Accepts comma-separated paths or repeated flags; merged left-to-right on top of baked defaults. Passing `-v`/`--values` replaces `package.deploy.values` on commands that read it (`package deploy`, `package inspect`, `dev deploy`). |
| `--set-values` | `package deploy`, `package remove`, `package inspect manifests/values-files`, `dev inspect manifests/values-files`, `dev deploy`, `dev find-images` | Dot-path `a.b.c=val` overrides merged on top of values files and `package.deploy.set_values` (`package.remove.set_values` on `package remove`). Type-infers bools and base-10 ints only. |
| `--skip-values-schema-validation` | `package deploy`, `package inspect manifests`, `package inspect values-files` | Emergency bypass for schema checks; avoid in production pipelines. |
| `package.deploy.values` | `zarf-config.yaml` | Ordered list of default values YAML files used by `package deploy`, `package inspect manifests/values-files`, and `dev deploy` when `-v`/`--values` is omitted on CLI. Preserves exact YAML casing. |
| `package.deploy.set_values` | `zarf-config.yaml` | String map merged below CLI `--set-values` (use `package.remove.set_values` for `package remove`). Avoid camelCase keys here because Viper lowercases config map keys. |
| `zarf dev generate-schema` | Authoring CLI | Generates or updates (`-u`) `values.schema.json` from chart schemas, package defaults, chart `valuesFiles`, and chart defaults. |
| `zarf package inspect values-files` | Offline audit CLI | Prints the effective merged values YAML sent to each Helm chart (excluding untouched chart-internal `values.yaml` keys). |
| `zarf package inspect manifests` | Offline audit CLI | Renders complete Helm chart templates and Zarf manifests offline for `diff` review before deploy. |

## Troubleshooting Common Package Values Failure Modes

| Symptom or Error | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| `Invalid type. Expected: number, given: string` when using `--set-values` | `value.InferType` leaves decimals (like `0.5`) as strings rather than floats | Move float, list, or object overrides into a `-v` / `--values` YAML file. |
| `zarf package inspect` succeeds, but `zarf package deploy` fails with `... is required` | `inspect` validates schema with `SkipRequired: true`, whereas `deploy` enforces `required` strictly (`SkipRequired: false`) | Provide every schema-`required` key in your enclave's `-v` YAML file before deploying. |
| CamelCase key in `zarf-config.yaml` under `package.deploy.set_values` has no effect | Viper lowercases map keys from config files (`replicaCount` -> `replicacount`) | Put overrides in a YAML file referenced by `package.deploy.values`, or pass `--set-values` on the CLI. |
| `maps undefined value .x.y to .z` on `deploy` | Preflight `validateTemplateRefs` blocks deployment when any mapped `sourcePath` or `{{ .Values.* }}` key is missing | Define the key (even with an empty default) in `values.files`, or pass it in `-v` / `--values`. |
| YAML list lost base items after applying `values-prod.yaml` | `DeepMerge` and Helm replace lists wholesale instead of concatenating them | Repeat the required base list entries inside the overriding environment YAML file. |
| `schema contains an external "$ref" pointer` on `create` | `CheckNoExternalRefs` blocks file/HTTP `$ref` pointers because external files are not bundled for air-gap use | Inline sub-schemas or use internal `"#/definitions/..."` / `"#/$defs/..."` references only. |
| `invalid file extension for values file` | `value.ParseFiles` accepts only `.yaml` and `.yml` extensions | Rename environment override files to end in `.yaml` or `.yml`. |
| Chart `valuesFiles` entry was silently overridden | `parseChartValues` merges `chart.values` (`sourcePath`/`targetPath`) on top of `chart.valuesFiles` | Remove overlapping keys from `chart.values` (or use `excludePaths`) if the static `valuesFiles` entry should stay authoritative. |

## Putting It Together for Air-Gapped Observability

Combining immutable Zarf packages with typed Package Values solves the configuration sprawl problem for air-gapped Kubernetes fleets without sacrificing artifact provenance. You build and sign one `telemetry-stack` archive in CI, verify its rendered output offline with `zarf package inspect values-files` and `zarf package inspect manifests`, enforce enclave guardrails with a self-contained JSON Schema, and point every cluster cleanly at its local self-hosted [OneUptime](https://oneuptime.com/docs/en/installation/air-gapped) OTLP endpoint via a tiny, version-controlled environment YAML file.

For adjacent parts of an air-gapped Helm and Zarf delivery pipeline, see these related guides:

- [Package a Monitoring Helm Release with Zarf for Disconnected Kubernetes](https://oneuptime.com/blog/post/2026-12-03-package-monitoring-helm-release-with-zarf/view)
- [How to Make Helm Charts Render Offline When lookup Finds No Cluster Resources](https://oneuptime.com/blog/post/2026-12-04-make-helm-charts-render-offline-when-lookup-returns-empty/view)
- [How to Plan K3s Upgrades Separately from Zarf Package and Init Upgrades](https://oneuptime.com/blog/post/2026-12-04-plan-k3s-upgrades-separately-from-zarf-package-init-upgrades/view)
- [How to Make Helm Chart JSON Schemas Self-Contained for Air-Gapped Environments](https://oneuptime.com/blog/post/2026-11-29-helm-self-contained-json-schema-air-gapped/view)
