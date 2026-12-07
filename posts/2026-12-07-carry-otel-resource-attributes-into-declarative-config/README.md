# Carry OTEL_RESOURCE_ATTRIBUTES Into OTel Declarative Config Explicitly

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Resource Attributes, Configuration, Kubernetes, Go, Observability

Description: Preserve Kubernetes and CI resource attributes when switching to OpenTelemetry declarative YAML using resource.attributes_list, precedence rules, and Go otelconf checks.

You move a Kubernetes service off twenty `OTEL_*` environment variables onto a clean OpenTelemetry declarative configuration file (`OTEL_CONFIG_FILE=/etc/otel/config.yaml`). Traces, metrics, and logs still arrive in your backend, so the rollout looks healthy at first glance - until on-call opens a service dashboard and sees every `k8s.pod.name`, `k8s.namespace.name`, `k8s.node.name`, `deployment.environment.name`, and `service.version` filter come back empty.

Running `kubectl exec` confirms `OTEL_RESOURCE_ATTRIBUTES` is still set inside the container. Even more confusing, if you piloted declarative YAML on a Go service first using `go.opentelemetry.io/contrib/otelconf`, those attributes may have continued showing up in Go while vanishing the instant you reused the exact same ConfigMap on Python, Java, JavaScript, or C++ services.

This guide explains why declarative configuration drops `OTEL_RESOURCE_ATTRIBUTES` by design, why Go's `WithResource` implementation ([open-telemetry/opentelemetry-go#9430](https://github.com/open-telemetry/opentelemetry-go/issues/9430)) masks the bug during a Go-only pilot, how precedence actually works across `detection/development`, `attributes_list`, and `attributes`, and how to wire declarative YAML cleanly for Kubernetes and OneUptime OTLP ingestion.

## Why Declarative Config Drops OTEL_RESOURCE_ATTRIBUTES

In classic environment-variable mode, every OpenTelemetry SDK reads `OTEL_RESOURCE_ATTRIBUTES` and `OTEL_SERVICE_NAME` automatically during startup. When you switch to [OpenTelemetry declarative configuration](https://opentelemetry.io/docs/languages/sdk-configuration/declarative-configuration/) by setting `OTEL_CONFIG_FILE` (which replaces the deprecated `OTEL_EXPERIMENTAL_CONFIG_FILE`), the contract flips completely.

Per the [OpenTelemetry SDK Environment Variables specification](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/), when `OTEL_CONFIG_FILE` is set, **all other `OTEL_*` environment variables MUST be ignored unless explicitly referenced via `${ENV_VAR}` or `${ENV_VAR:-default}` substitution in the YAML file**. The spec enforces this strict isolation because merging a flat list of `OTEL_*` variables into a hierarchical multi-exporter YAML tree produces ambiguous overrides.

In Kubernetes, this breaks resource attribution immediately. Helm charts, Downward API blocks, and the [OpenTelemetry Operator](https://github.com/open-telemetry/opentelemetry-operator/blob/v0.165.0/internal/instrumentation/sdk.go) (`v0.165.0`) inject pod and deployment metadata (`k8s.pod.name`, `k8s.node.name`, `k8s.pod.uid`, `service.version`, and cluster labels) by building an `OTEL_RESOURCE_ATTRIBUTES` environment variable on each application container. If your YAML file does not reference `${OTEL_RESOURCE_ATTRIBUTES}`, a spec-compliant SDK discards every single one of those attributes silently.

### The Go Pilot Trap: Why Go Appears to Work When Other SDKs Drop Attributes

If your first declarative configuration rollout is a Go service, you can easily miss a missing `attributes_list` line until the same ConfigMap hits a Python or Java workload. Two implementation details in Go's SDK explain why:

1. **Provider `WithResource` always merges `resource.Environment()`**: As tracked in [open-telemetry/opentelemetry-go#9430](https://github.com/open-telemetry/opentelemetry-go/issues/9430), [`sdk/trace/provider.go`](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/sdk/trace/provider.go), [`sdk/metric/config.go`](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/sdk/metric/config.go), and [`sdk/log/provider.go`](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/sdk/log/provider.go) (`v1.48.0`) all call `resource.Merge(resource.Environment(), suppliedResource)`. Environment attributes from `OTEL_RESOURCE_ATTRIBUTES` and `OTEL_SERVICE_NAME` are merged first, and the supplied resource wins on duplicate keys.
2. **`otelconf` v0.28.0 parses `AttributesList` but does not apply it yet**: Inspecting [`otelconf/resource.go`](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.28.0/otelconf/resource.go) and [`otelconf/x/resource.go`](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.28.0/otelconf/x/resource.go) (`v0.28.0`) reveals that while `ParseYAML` populates `cfg.Resource.AttributesList`, `newResourceWithBuilder` only iterates over `r.Attributes` and seeds defaults via `resource.DefaultWithContext(ctx)` (which caches `fromEnv{}` once in a `sync.Once` singleton). `otelconf` then passes that resource to `sdktrace.WithResource`, `sdkmetric.WithResource`, and `sdklog.WithResource`, leaking `OTEL_RESOURCE_ATTRIBUTES` through the provider option rather than through `attributes_list`.

The OpenTelemetry [Language Support Status matrix (`v1.2.0`)](https://github.com/open-telemetry/opentelemetry-configuration/blob/v1.2.0/language-support-status.md) reflects this gap directly: Java, Python, JavaScript, C++, and PHP mark `Resource.attributes_list` as `supported`, whereas Go marks `Resource` as `unknown`.

```mermaid
flowchart TD
    ENV["Container Env: OTEL_RESOURCE_ATTRIBUTES and OTEL_SERVICE_NAME"]

    ENV --> LEGACY["Legacy Env-Var Mode (no OTEL_CONFIG_FILE)"]
    LEGACY --> LEGACY_OK["SDK reads OTEL_RESOURCE_ATTRIBUTES automatically"]

    ENV --> DECL_MISSING["Declarative YAML WITHOUT attributes_list"]
    DECL_MISSING --> SPEC_SDK["Java / Python / JS / C++ SDK (Spec-Compliant)"]
    SPEC_SDK --> DROPPED["OTEL_RESOURCE_ATTRIBUTES silently ignored (k8s.* lost)"]

    DECL_MISSING --> GO_SDK["Go otelconf v0.28.0 + WithResource (#9430)"]
    GO_SDK --> LEAK["Leaks OTEL_RESOURCE_ATTRIBUTES via DefaultWithContext + resource.Environment()"]

    ENV --> DECL_EXPLICIT["Declarative YAML WITH resource.attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}"]
    DECL_EXPLICIT --> PORTABLE["Portable across Java, Python, JS, C++, and future Go otelconf"]
```

| Behavior | Legacy Env-Var Mode | Spec Declarative Config (Java, Python, JS, C++) | Go `otelconf` v0.28.0 (`otel` v1.48.0) |
| --- | --- | --- | --- |
| Reads `OTEL_RESOURCE_ATTRIBUTES` implicitly | Yes | **No** (strictly ignored) | **Yes (accidental leak)** via `resource.DefaultWithContext` and `WithResource` |
| Reads `OTEL_SERVICE_NAME` implicitly | Yes (beats `OTEL_RESOURCE_ATTRIBUTES`) | **No** (unless `service` detector or `${OTEL_SERVICE_NAME}` is configured) | **Yes (accidental leak)** via `resource.Environment()` |
| Evaluates `resource.attributes_list` | N/A | **Yes** (parses W3C `k=v` list and percent-decodes values) | Parsed into struct field, **ignored by `newResourceWithBuilder`** until bridged or updated |
| Evaluates `resource.attributes` | N/A | **Yes** (highest priority, typed values) | **Yes** (highest priority; overrides env keys via `WithResource` merge order) |
| Safe to share one YAML across languages | N/A | Requires explicit `attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}` | Must still declare `attributes_list` plus optional Go bridge for custom env vars |

Relying on Go's implicit leak is a ticking time bomb: the moment another language consumes the shared ConfigMap, or a future `otelconf` release enforces spec-compliant environment isolation, Kubernetes metadata vanishes overnight. Carrying `OTEL_RESOURCE_ATTRIBUTES` explicitly in YAML is the only portable contract.

## Exact Resource Schema and Precedence Rules

In the stable [OpenTelemetry Configuration `v1.2.0` schema (`schema/resource.yaml`)](https://github.com/open-telemetry/opentelemetry-configuration/blob/v1.2.0/schema/resource.yaml), the top-level `resource` object exposes four properties:

- **`attributes_list`**: A comma-separated `key1=value1,key2=value2` string matching the exact format of `OTEL_RESOURCE_ATTRIBUTES` (all values are strings; commas, equals signs, and non-ASCII bytes are percent-decoded per RFC 3986). Entries have **lower priority** than `resource.attributes`.
- **`attributes`**: An array of typed `{name, value, type}` entries (`string`, `bool`, `int`, `double`, `string_array`, `bool_array`, `int_array`, `double_array`). Entries have **highest priority** over everything else in `resource`.
- **`detection/development`**: Experimental opt-in resource detection (`detectors` such as `service`, `host`, `process`, and `container`, plus optional `attributes.included` and `attributes.excluded` glob filters).
- **`schema_url`**: Optional OpenTelemetry semantic convention schema URL for the resulting resource.

Both Java's [`ResourceFactory.java` (`v1.68.0`)](https://github.com/open-telemetry/opentelemetry-java/blob/v1.68.0/sdk-extensions/declarative-config/src/main/java/io/opentelemetry/sdk/autoconfigure/declarativeconfig/ResourceFactory.java) and Python's [`_resource.py` (`v1.46.1`)](https://github.com/open-telemetry/opentelemetry-python/blob/v1.46.1/opentelemetry-configuration/src/opentelemetry/configuration/_resource.py) build the resource in the exact same layered merge order, where later layers overwrite earlier keys:

```mermaid
flowchart LR
    D["1. SDK Defaults (telemetry.sdk.*, unknown_service)"] --> DET["2. resource.detection/development.detectors (filtered by included/excluded)"]
    DET --> LIST["3. resource.attributes_list (W3C key=value string, percent-decoded)"]
    LIST --> ATTRS["4. resource.attributes (typed name/value entries - HIGHEST priority)"]
    ATTRS --> FINAL["Final Immutable SDK Resource"]
```

| Layer | Priority | Value Types | Example Source | Overwritten By |
| --- | --- | --- | --- | --- |
| SDK Defaults | Lowest (1) | Strings | `telemetry.sdk.*`, default `service.name` | Detectors, `attributes_list`, `attributes` |
| `resource.detection/development` | Low (2) | Detector-typed | `host.*`, `process.*`, `container.*`, `service.instance.id`, `OTEL_SERVICE_NAME` (via `service` detector) | `attributes_list`, `attributes` |
| `resource.attributes_list` | Medium (3) | Always `string` (percent-decoded) | `${OTEL_RESOURCE_ATTRIBUTES}` from Kubernetes Downward API or OTel Operator | `attributes` |
| `resource.attributes` | **Highest (4)** | Explicit (`string`, `int`, `double`, `bool`, arrays) | Hardcoded YAML metadata or `${OTEL_SERVICE_NAME:-fallback}` | Nothing (wins on duplicate keys) |

### Watch Out for the OTEL_SERVICE_NAME Precedence Reversal

There is a subtle trap when migrating from environment variables to declarative YAML if your pods set **both** `OTEL_SERVICE_NAME` and a `service.name=...` entry inside `OTEL_RESOURCE_ATTRIBUTES`:

- In **legacy env-var mode**, `OTEL_SERVICE_NAME` always beats `service.name` inside `OTEL_RESOURCE_ATTRIBUTES`.
- In **declarative config**, if you rely on `detection/development.detectors: [service]` to read `OTEL_SERVICE_NAME` while also setting `attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}`, **layer 3 (`attributes_list`) merges after layer 2 (`detection/development`)**. That means `service.name` inside `OTEL_RESOURCE_ATTRIBUTES` silently beats `OTEL_SERVICE_NAME`.

We verified this live against Python's `opentelemetry-configuration 0.67b1` (`opentelemetry-sdk 1.46.1`): with `OTEL_SERVICE_NAME=svc-from-detector` and `OTEL_RESOURCE_ATTRIBUTES=service.name=svc-from-attrs-list,k8s.pod.name=checkout-7f9`, enabling the `service` detector plus `attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}` resolved `service.name` to `svc-from-attrs-list`, not `svc-from-detector`.

To preserve the classic rule where `OTEL_SERVICE_NAME` wins over `OTEL_RESOURCE_ATTRIBUTES`, map `service.name` explicitly under `resource.attributes` (layer 4) as shown in the [official `otel-sdk-migration-config.yaml` (`v1.2.0`)](https://github.com/open-telemetry/opentelemetry-configuration/blob/v1.2.0/examples/otel-sdk-migration-config.yaml):

```yaml
file_format: "1.2"
resource:
  attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}
  attributes:
    - name: service.name
      value: "${OTEL_SERVICE_NAME:-checkout-api}"
      type: string
```

## Diagnostic Workflow for Missing Resource Attributes

When Kubernetes or CI attributes disappear after enabling `OTEL_CONFIG_FILE`, walk through this decision tree before touching application code.

```mermaid
flowchart TD
    START["Missing k8s.* or service.* attributes after enabling declarative config"] --> Q1{"Is OTEL_CONFIG_FILE set in the container?"}
    Q1 -- "No (using OTEL_EXPERIMENTAL_CONFIG_FILE)" --> FIX1["Migrate to OTEL_CONFIG_FILE (deprecated var fails in otelconf v0.28.0)"]
    Q1 -- "Yes" --> Q2{"Does YAML contain resource.attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}?"}
    Q2 -- "No" --> FIX2["Add attributes_list: ${OTEL_RESOURCE_ATTRIBUTES} under resource:"]
    Q2 -- "Yes" --> Q3{"Is OTEL_RESOURCE_ATTRIBUTES defined AFTER referenced Downward API vars in Pod env?"}
    Q3 -- "No" --> FIX3["Move OTEL_RESOURCE_ATTRIBUTES to the bottom of container.env so $(VAR) expands"]
    Q3 -- "Yes" --> Q4{"Are values corrupted (numeric coercion, empty string, literal nil, or parse error)?"}
    Q4 -- "Yes" --> FIX4["Quote string substitutions, set type: string, provide defaults, and percent-encode special chars"]
    Q4 -- "No" --> Q5{"Is this a Go otelconf v0.28.0 service reading a non-OTEL_RESOURCE_ATTRIBUTES env var?"}
    Q5 -- "Yes" --> FIX5["Bridge cfg.Resource.AttributesList into cfg.Resource.Attributes before NewSDK"]
    Q5 -- "No" --> FIX6["Inspect emitted OTLP payload with console exporter or collector debug exporter"]
```

Run these quick checks inside a live pod to isolate which layer dropped the attributes:

```bash
# 1. Confirm OTEL_CONFIG_FILE is set (not deprecated OTEL_EXPERIMENTAL_CONFIG_FILE)
#    and verify Kubernetes Downward API $(VAR) references actually expanded.
kubectl exec -n prod deploy/checkout-api -- env | grep -E '^OTEL_|^ONEUPTIME_' | sort

# 2. Confirm the mounted YAML contains attributes_list and valid substitution syntax.
kubectl exec -n prod deploy/checkout-api -- cat /etc/otel/config.yaml

# 3. Check for raw unexpanded $(VAR) placeholders or unescaped commas/spaces.
kubectl exec -n prod deploy/checkout-api -- printenv OTEL_RESOURCE_ATTRIBUTES
```

If step 3 prints literal `$(OTEL_K8S_POD_NAME)` instead of a real pod name, the bug is Pod `env` ordering in Kubernetes, not OpenTelemetry: Kubernetes only expands `$(VAR_NAME)` references that appear **earlier** in the same `container.env` array. (This is why the [OpenTelemetry Operator's `sdk.go`](https://github.com/open-telemetry/opentelemetry-operator/blob/v0.165.0/internal/instrumentation/sdk.go) explicitly calls `moveEnvToListEnd` on `OTEL_RESOURCE_ATTRIBUTES`.)

## Environment Substitution Pitfalls (Verified Live)

The [OpenTelemetry Configuration Data Model specification](https://opentelemetry.io/docs/specs/otel/configuration/data-model/) defines strict YAML 1.2 environment variable substitution rules, and real SDK parsers enforce subtle edge cases that silently corrupt attributes if you are not careful. Every row below was tested live against both Python `opentelemetry-configuration 0.67b1` and Go `otelconf v0.28.0`.

| YAML Pattern | Env State | Actual Parsed Result | Verdict and Safe Pattern |
| --- | --- | --- | --- |
| `attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}` | Unset | YAML `null` -> ignored cleanly (no crash, no literal `${...}`) | **Safe** for `attributes_list` across all SDKs |
| `attributes_list: "${OTEL_RESOURCE_ATTRIBUTES:-}"` | Unset | Empty string `""` -> ignored cleanly | **Safe** alternative for `attributes_list` |
| `value: "${OTEL_SERVICE_NAME}"` under `resource.attributes` | Unset | Empty string `""` -> **overwrites** `service.name` from `attributes_list`! | **Trap!** Never quote an optional attribute without `:-default` |
| `value: ${OTEL_SERVICE_NAME}` under `resource.attributes` | Unset | Python/Java: `null` (entry ignored). Go `otelconf` v0.28.0: **`"<nil>"` string**! | **Trap in Go!** Use `"${OTEL_SERVICE_NAME:-my-service}"` or drop `nil` entries in code |
| `value: ${APP_VERSION}` (unquoted) | `APP_VERSION=1.0` | Parsed as **`1.0` (`float`)** when `type` is omitted in Python, rejected by Java with `DeclarativeConfigException`, and emitted as **`1` (`float64`)** even with `type: string` in Go `otelconf` v0.28.0 | **Trap!** Always write `value: "${APP_VERSION:-unknown}"` + `type: string` |
| `value: ${BUILD_NUM}` (unquoted) | `BUILD_NUM=001234` | Both Go YAML v3 and Python PyYAML parse leading-zero octal as **`668` (`int`)**! | **Trap!** Always double-quote string IDs, versions, and commit SHAs |
| `attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}` | Value contains `": "` (`cluster=prod: east`) | Go `otelconf` v0.28.0 [`envprovider.go`](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.28.0/otelconf/internal/provider/envprovider.go) fails with `unsupported type=map[string]interface {}` (even when quoted in YAML) | **Trap!** Percent-encode special characters (`%3A%20`, `%2C`, `%3D`) in `OTEL_RESOURCE_ATTRIBUTES` |
| `value: "$${LITERAL_VAR}"` | `LITERAL_VAR=expanded` | Literal string `"${LITERAL_VAR}"` (`$$` escapes `$`) | **Safe** way to emit a literal `${...}` |

For comma and equals escaping rules inside `OTEL_RESOURCE_ATTRIBUTES`, see our dedicated guide on [how to percent-encode commas and equals signs in OTEL_RESOURCE_ATTRIBUTES](https://oneuptime.com/blog/post/2026-11-24-how-to-percent-encode-commas-and-equals-signs-in-otel-resource-attributes/view).

## Production Fixes and Complete Configurations

### Fix 1: Kubernetes Deployment + Declarative ConfigMap Exporting to OneUptime

This configuration works cleanly across Java, Python, Node.js, C++, and Go services while exporting traces, metrics, and logs over OTLP/HTTP to [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry). Notice three deliberate choices:

1. `file_format: "1.2"` targets the latest stable schema (`v1.2.0`; change to `"1.0"` if a service still runs an SDK capped at `1.0.0`).
2. `attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}` carries every Kubernetes Downward API, CI, and OpenTelemetry Operator attribute explicitly.
3. `resource.attributes` uses double-quoted `"${ENV:-fallback}"` strings with explicit `type: string` so numeric versions never coerce to floats/octals and unset variables never emit `""` or `"<nil>"`.

```yaml
# otel-config.yaml (mounted into pods via ConfigMap at /etc/otel/config.yaml)
file_format: "1.2"
disabled: ${OTEL_SDK_DISABLED:-false}
log_level: info

resource:
  # Explicitly bridge OTEL_RESOURCE_ATTRIBUTES (Kubernetes Downward API,
  # Helm charts, OpenTelemetry Operator) into declarative config.
  # Lower priority than resource.attributes below.
  attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}

  # Highest priority: typed attributes override matching keys in attributes_list.
  # Double-quote env substitutions + set type: string to block float/octal coercion.
  attributes:
    - name: service.name
      value: "${OTEL_SERVICE_NAME:-checkout-api}"
      type: string
    - name: deployment.environment.name
      value: "${DEPLOY_ENV:-production}"
      type: string

propagator:
  composite:
    - tracecontext:
    - baggage:

tracer_provider:
  sampler:
    parent_based:
      root:
        always_on:
  processors:
    - batch:
        schedule_delay: 5000
        export_timeout: 30000
        max_queue_size: 2048
        max_export_batch_size: 512
        exporter:
          otlp_http:
            endpoint: ${ONEUPTIME_OTLP_ENDPOINT:-https://oneuptime.com/otlp}/v1/traces
            compression: gzip
            timeout: 10000
            headers:
              - name: x-oneuptime-token
                value: ${ONEUPTIME_INGESTION_KEY}

meter_provider:
  readers:
    - periodic:
        interval: 60000
        timeout: 30000
        exporter:
          otlp_http:
            endpoint: ${ONEUPTIME_OTLP_ENDPOINT:-https://oneuptime.com/otlp}/v1/metrics
            compression: gzip
            timeout: 10000
            temporality_preference: cumulative
            headers:
              - name: x-oneuptime-token
                value: ${ONEUPTIME_INGESTION_KEY}

logger_provider:
  processors:
    - batch:
        schedule_delay: 1000
        export_timeout: 30000
        max_queue_size: 2048
        max_export_batch_size: 512
        exporter:
          otlp_http:
            endpoint: ${ONEUPTIME_OTLP_ENDPOINT:-https://oneuptime.com/otlp}/v1/logs
            compression: gzip
            timeout: 10000
            headers:
              - name: x-oneuptime-token
                value: ${ONEUPTIME_INGESTION_KEY}
```

Pair that ConfigMap with a Kubernetes Deployment where Downward API variables appear **before** `OTEL_RESOURCE_ATTRIBUTES` in `container.env`, and `OTEL_CONFIG_FILE` points to the mounted file:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-api
  namespace: prod
spec:
  replicas: 2
  selector:
    matchLabels:
      app: checkout-api
  template:
    metadata:
      labels:
        app: checkout-api
    spec:
      containers:
        - name: checkout-api
          image: ghcr.io/acme/checkout-api:2.4.0
          env:
            # 1. Downward API vars MUST come before OTEL_RESOURCE_ATTRIBUTES
            - name: OTEL_K8S_POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: OTEL_K8S_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
            - name: OTEL_K8S_NODE_NAME
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
            # 2. Activate declarative configuration
            - name: OTEL_CONFIG_FILE
              value: /etc/otel/config.yaml
            - name: OTEL_SERVICE_NAME
              value: checkout-api
            - name: DEPLOY_ENV
              value: production
            # 3. OneUptime ingestion key from a Kubernetes Secret
            - name: ONEUPTIME_INGESTION_KEY
              valueFrom:
                secretKeyRef:
                  name: oneuptime-telemetry
                  key: ingestion-key
            # 4. Aggregate resource attributes LAST so $(VAR) references expand
            #    Use double-quoted \ line continuation (avoids spaces after commas)
            #    and percent-encode commas (%2C) inside attribute values
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "k8s.pod.name=$(OTEL_K8S_POD_NAME),\
                k8s.namespace.name=$(OTEL_K8S_NAMESPACE),\
                k8s.node.name=$(OTEL_K8S_NODE_NAME),\
                k8s.deployment.name=checkout-api,\
                service.version=2.4.0,\
                team.owner=core%2Cpayments"
          volumeMounts:
            - name: otel-config
              mountPath: /etc/otel
              readOnly: true
      volumes:
        - name: otel-config
          configMap:
            name: otel-sdk-config
```

Note that if you use the OpenTelemetry Operator for auto-instrumentation alongside custom pod labels, make sure you follow [opt-in Kubernetes label resource attributes with the OpenTelemetry Operator](https://oneuptime.com/blog/post/2026-12-04-opt-in-k8s-label-resource-attributes-opentelemetry-operator/view) and keep high-cardinality per-request values such as tenant IDs out of process-wide resources (see [how to keep request tenant IDs out of OpenTelemetry resources](https://oneuptime.com/blog/post/2026-12-06-keep-request-tenant-ids-out-of-opentelemetry-resources/view)).

Here is how the complete runtime flow ties Kubernetes env injection, YAML substitution, resource merge precedence, and OTLP export to OneUptime together:

```mermaid
sequenceDiagram
    participant K8s as Kubernetes / OTel Operator
    participant Env as Container Environment
    participant Parser as Declarative YAML Parser
    participant SDK as SDK Resource & OTLP Exporters
    participant OneUptime as OneUptime OTLP Ingest (/otlp/v1/*)

    K8s->>Env: Inject Downward API vars, OTEL_RESOURCE_ATTRIBUTES, OTEL_SERVICE_NAME, OTEL_CONFIG_FILE
    Env->>Parser: Read /etc/otel/config.yaml
    Parser->>Parser: Substitute ${OTEL_RESOURCE_ATTRIBUTES}, ${OTEL_SERVICE_NAME:-...}, ${ONEUPTIME_INGESTION_KEY}
    Parser->>SDK: Pass Resource model (attributes_list and typed attributes)
    SDK->>SDK: Merge SDK defaults, then detectors, then attributes_list, then attributes
    SDK->>OneUptime: POST OTLP/HTTP (traces, metrics, logs) + x-oneuptime-token + full k8s.* & service.* resource
    OneUptime-->>SDK: 200 OK
```

### Fix 2: Go `otelconf` v0.28.0 Bridge for `attributes_list` and Null-Safe Attributes

Until `go.opentelemetry.io/contrib/otelconf` wires `Resource.AttributesList` directly inside `newResourceWithBuilder` and skips `nil` attribute values per the spec's `nullBehavior: the entry is ignored`, add a small normalization helper in Go before calling `otelconf.NewSDK`. This gives Go services identical behavior to Java and Python - even if `attributes_list` references a custom environment variable or if an optional attribute expands to YAML `null`:

```go
package telemetry

import (
	"context"
	"fmt"
	"net/url"
	"os"
	"strings"

	"go.opentelemetry.io/contrib/otelconf"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/log/global"
)

// normalizeResourceAttributes aligns otelconf v0.28.0 with the v1.2 schema:
// 1. Parses resource.attributes_list (W3C key=value + RFC 3986 percent-decoding).
// 2. Drops entries whose Value resolved to nil (spec nullBehavior: ignore).
// 3. Prepends attributes_list entries before explicit attributes so resource.attributes wins.
func normalizeResourceAttributes(r *otelconf.Resource) {
	if r == nil {
		return
	}

	var fromList []otelconf.AttributeNameValue
	if r.AttributesList != nil && strings.TrimSpace(*r.AttributesList) != "" {
		for _, pair := range strings.Split(*r.AttributesList, ",") {
			pair = strings.TrimSpace(pair)
			if pair == "" {
				continue
			}
			k, v, ok := strings.Cut(pair, "=")
			if !ok {
				continue
			}
			key := strings.TrimSpace(k)
			if key == "" {
				continue
			}
			rawVal := strings.TrimSpace(v)
			decoded, err := url.PathUnescape(rawVal)
			if err != nil {
				decoded = rawVal
			}
			strType := otelconf.AttributeTypeString
			fromList = append(fromList, otelconf.AttributeNameValue{
				Name:  key,
				Value: decoded,
				Type:  &strType,
			})
		}
	}

	explicit := make([]otelconf.AttributeNameValue, 0, len(r.Attributes))
	for _, attr := range r.Attributes {
		if attr.Value == nil {
			continue // prevent kv.FromNameValue from stringifying nil into "<nil>"
		}
		explicit = append(explicit, attr)
	}

	r.Attributes = append(fromList, explicit...)
}

func InitTelemetry(ctx context.Context) (func(context.Context) error, error) {
	cfgPath := os.Getenv("OTEL_CONFIG_FILE")
	if cfgPath == "" {
		return nil, fmt.Errorf("OTEL_CONFIG_FILE must be set")
	}

	raw, err := os.ReadFile(cfgPath)
	if err != nil {
		return nil, fmt.Errorf("read %s: %w", cfgPath, err)
	}

	cfg, err := otelconf.ParseYAML(raw)
	if err != nil {
		return nil, fmt.Errorf("parse declarative config: %w", err)
	}

	normalizeResourceAttributes(cfg.Resource)

	// Clear OTEL_CONFIG_FILE only if you want WithOpenTelemetryConfiguration
	// to be the sole source, because otelconf.NewSDK re-reads OTEL_CONFIG_FILE
	// and supersedes programmatic options when the env var is still set.
	if err := os.Unsetenv("OTEL_CONFIG_FILE"); err != nil {
		return nil, err
	}

	sdk, err := otelconf.NewSDK(
		otelconf.WithContext(ctx),
		otelconf.WithOpenTelemetryConfiguration(*cfg),
	)
	if err != nil {
		return nil, fmt.Errorf("initialize declarative sdk: %w", err)
	}

	otel.SetTracerProvider(sdk.TracerProvider())
	otel.SetMeterProvider(sdk.MeterProvider())
	otel.SetTextMapPropagator(sdk.Propagator())
	global.SetLoggerProvider(sdk.LoggerProvider())

	return sdk.Shutdown, nil
}
```

Notice the `os.Unsetenv("OTEL_CONFIG_FILE")` comment above: in [`otelconf/config.go`](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.28.0/otelconf/config.go), `otelconf.NewSDK` checks `os.LookupEnv("OTEL_CONFIG_FILE")` and appends the freshly parsed file **after** any `WithOpenTelemetryConfiguration` option you passed, which would otherwise overwrite your normalized `cfg.Resource`. Unsetting the env var (or loading from a custom path variable like `APP_OTEL_CONFIG_FILE`) ensures your normalized `OpenTelemetryConfiguration` actually takes effect.

## End-to-End Verification

Never trust declarative YAML by eye alone. Verify both strict spec isolation and live OTLP wire payloads before rolling a ConfigMap to production.

### 1. Verify Strict Drop-vs-Carry and Precedence in Python (`opentelemetry-configuration 0.67b1`)

Run this self-contained check locally to observe the exact before/after behavior in a spec-compliant SDK:

```python
import os
import tempfile
from opentelemetry.configuration import load_config_file
from opentelemetry.configuration._resource import create_resource


def check(label: str, env: dict[str, str], yaml_body: str) -> None:
    saved = {k: os.environ.get(k) for k in ("OTEL_RESOURCE_ATTRIBUTES", "OTEL_SERVICE_NAME")}
    for k in saved:
        os.environ.pop(k, None)
    os.environ.update(env)
    path = ""
    try:
        with tempfile.NamedTemporaryFile("w", suffix=".yaml", delete=False) as f:
            f.write(yaml_body)
            path = f.name
        model = load_config_file(path)
        res = create_resource(model.resource)
        print(f"=== {label} ===")
        for key, val in sorted(res.attributes.items()):
            print(f"  {key} = {val!r} ({type(val).__name__})")
    finally:
        if path and os.path.exists(path):
            os.unlink(path)
        for k, v in saved.items():
            if v is None:
                os.environ.pop(k, None)
            else:
                os.environ[k] = v


env_k8s = {
    "OTEL_RESOURCE_ATTRIBUTES": "k8s.pod.name=checkout-7f9,service.version=1.0.0,team.owner=core%2Cpayments",
    "OTEL_SERVICE_NAME": "checkout-api",
}

check(
    "WITHOUT attributes_list (k8s.* dropped)",
    env_k8s,
    """file_format: "1.2"
resource:
  attributes:
    - name: service.name
      value: checkout-api
""",
)

check(
    "WITH attributes_list + explicit override",
    env_k8s,
    """file_format: "1.2"
resource:
  attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}
  attributes:
    - name: service.name
      value: "${OTEL_SERVICE_NAME:-checkout-api}"
      type: string
    - name: service.version
      value: "2.4.0"
      type: string
""",
)
```

Real observed output on `opentelemetry-configuration 0.67b1` and `opentelemetry-sdk 1.46.1`:

```text
=== WITHOUT attributes_list (k8s.* dropped) ===
  service.name = 'checkout-api' (str)
  telemetry.sdk.language = 'python' (str)
  telemetry.sdk.name = 'opentelemetry' (str)
  telemetry.sdk.version = '1.46.1' (str)
=== WITH attributes_list + explicit override ===
  k8s.pod.name = 'checkout-7f9' (str)
  service.name = 'checkout-api' (str)
  service.version = '2.4.0' (str)
  team.owner = 'core,payments' (str)
  telemetry.sdk.language = 'python' (str)
  telemetry.sdk.name = 'opentelemetry' (str)
  telemetry.sdk.version = '1.46.1' (str)
```

Notice three verified guarantees in the output: `k8s.pod.name` survives, `team.owner=core%2Cpayments` percent-decodes to `'core,payments'`, and `resource.attributes` (`service.version: "2.4.0"`) cleanly overrides `service.version=1.0.0` from `OTEL_RESOURCE_ATTRIBUTES`.

### 2. Verify Full Multi-Signal OTLP/HTTP Export in Go (`otelconf v0.28.0`)

In CI, add a fast Go integration test that parses your real `otel-config.yaml`, points `ONEUPTIME_OTLP_ENDPOINT` at a local `httptest.NewServer`, emits one span, one metric, and one log record, and asserts the actual protobuf `ResourceSpans` attributes and `x-oneuptime-token` header on the wire:

```go
package telemetry_test

import (
	"context"
	"io"
	"net/http"
	"net/http/httptest"
	"sync"
	"testing"

	"go.opentelemetry.io/contrib/otelconf"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/log"
	coltracepb "go.opentelemetry.io/proto/otlp/collector/trace/v1"
	"google.golang.org/protobuf/proto"
)

func TestDeclarativeConfigExportsResourceAndHeaders(t *testing.T) {
	var mu sync.Mutex
	tokensByPath := map[string]string{}
	wireResource := map[string]string{}

	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		body, _ := io.ReadAll(r.Body)
		mu.Lock()
		tokensByPath[r.URL.Path] = r.Header.Get("x-oneuptime-token")
		if r.URL.Path == "/otlp/v1/traces" {
			var req coltracepb.ExportTraceServiceRequest
			if err := proto.Unmarshal(body, &req); err == nil {
				for _, rs := range req.ResourceSpans {
					for _, kv := range rs.Resource.Attributes {
						wireResource[kv.Key] = kv.Value.GetStringValue()
					}
				}
			}
		}
		mu.Unlock()
		w.WriteHeader(http.StatusOK)
	}))
	defer srv.Close()

	t.Setenv("OTEL_RESOURCE_ATTRIBUTES", "k8s.pod.name=checkout-7f9,k8s.namespace.name=prod,service.version=2.4.0")
	t.Setenv("OTEL_SERVICE_NAME", "checkout-api")
	t.Setenv("ONEUPTIME_OTLP_ENDPOINT", srv.URL+"/otlp")
	t.Setenv("ONEUPTIME_INGESTION_KEY", "test-oneuptime-key")

	yamlCfg := []byte(`
file_format: "1.2"
resource:
  attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}
  attributes:
    - name: service.name
      value: "${OTEL_SERVICE_NAME:-checkout-api}"
      type: string
    - name: deployment.environment.name
      value: production
      type: string
tracer_provider:
  processors:
    - simple:
        exporter:
          otlp_http:
            endpoint: ${ONEUPTIME_OTLP_ENDPOINT}/v1/traces
            compression: none
            headers:
              - name: x-oneuptime-token
                value: ${ONEUPTIME_INGESTION_KEY}
meter_provider:
  readers:
    - periodic:
        interval: 60000
        exporter:
          otlp_http:
            endpoint: ${ONEUPTIME_OTLP_ENDPOINT}/v1/metrics
            compression: none
            headers:
              - name: x-oneuptime-token
                value: ${ONEUPTIME_INGESTION_KEY}
logger_provider:
  processors:
    - simple:
        exporter:
          otlp_http:
            endpoint: ${ONEUPTIME_OTLP_ENDPOINT}/v1/logs
            compression: none
            headers:
              - name: x-oneuptime-token
                value: ${ONEUPTIME_INGESTION_KEY}
`)

	cfg, err := otelconf.ParseYAML(yamlCfg)
	if err != nil {
		t.Fatalf("ParseYAML failed: %v", err)
	}
	// Guard against Go's WithResource env leak masking a deleted attributes_list line.
	if cfg.Resource == nil || cfg.Resource.AttributesList == nil || *cfg.Resource.AttributesList == "" {
		t.Fatal("expected resource.attributes_list to be populated from OTEL_RESOURCE_ATTRIBUTES")
	}
	sdk, err := otelconf.NewSDK(otelconf.WithOpenTelemetryConfiguration(*cfg))
	if err != nil {
		t.Fatalf("NewSDK failed: %v", err)
	}

	ctx := context.Background()
	_, span := sdk.TracerProvider().Tracer("checkout").Start(ctx, "charge-card")
	span.End()

	counter, _ := sdk.MeterProvider().Meter("checkout").Int64Counter("orders.total")
	counter.Add(ctx, 1)

	var rec log.Record
	rec.SetBody(attribute.StringValue("order processed"))
	sdk.LoggerProvider().Logger("checkout").Emit(ctx, rec)

	if err := sdk.Shutdown(ctx); err != nil {
		t.Fatalf("Shutdown failed: %v", err)
	}

	mu.Lock()
	defer mu.Unlock()
	for _, p := range []string{"/otlp/v1/traces", "/otlp/v1/metrics", "/otlp/v1/logs"} {
		if tokensByPath[p] != "test-oneuptime-key" {
			t.Errorf("path %s token = %q, want test-oneuptime-key", p, tokensByPath[p])
		}
	}
	for k, want := range map[string]string{
		"k8s.pod.name":                "checkout-7f9",
		"k8s.namespace.name":          "prod",
		"service.name":                "checkout-api",
		"service.version":             "2.4.0",
		"deployment.environment.name": "production",
	} {
		if got := wireResource[k]; got != want {
			t.Errorf("wire resource[%q] = %q, want %q", k, got, want)
		}
	}
}
```

Note that in Go unit tests that run multiple `otelconf` test cases in a single process, isolate `resource.Default()` tests or run with `-run` per case because `resource.DefaultWithContext(ctx)` caches its first `fromEnv{}` snapshot in a package-level `sync.Once`. If you are validating Node.js services moving to YAML at the same time, pair this check with [validating Node.js OTLP signals after moving SDK settings to YAML](https://oneuptime.com/blog/post/2026-12-01-validate-nodejs-otlp-yaml-configuration/view).

Once deployed to staging or production against [OneUptime's OTLP endpoint](https://oneuptime.com/docs/en/telemetry/open-telemetry), open a recent trace in OneUptime Traces and inspect the **Resource Attributes** panel: you should see `k8s.pod.name`, `k8s.namespace.name`, `k8s.node.name`, `service.name`, `service.version`, `deployment.environment.name`, and `telemetry.sdk.*` all populated with exact string types.

## Summary Checklist

- **Always bridge `OTEL_RESOURCE_ATTRIBUTES` explicitly**: Add `attributes_list: ${OTEL_RESOURCE_ATTRIBUTES}` under `resource:` in every declarative YAML file so Kubernetes Downward API, Helm, and OpenTelemetry Operator metadata never vanishes on spec-compliant SDKs.
- **Do not rely on Go's `WithResource` leak**: Go's `WithResource` options merge `resource.Environment()` implicitly ([opentelemetry-go#9430](https://github.com/open-telemetry/opentelemetry-go/issues/9430)), hiding missing `attributes_list` entries during Go-only pilots while failing on Java, Python, JavaScript, and C++.
- **Map `OTEL_SERVICE_NAME` in `resource.attributes` with a quoted fallback**: `resource.attributes` has higher priority than `resource.attributes_list` and `detection/development`, preserving the rule that `OTEL_SERVICE_NAME` wins over `service.name` inside `OTEL_RESOURCE_ATTRIBUTES`.
- **Quote string substitutions and declare `type: string`**: Unquoted `${APP_VERSION}` (`1.0`) or `${BUILD_NUM}` (`001234`) can silently turn into floats or YAML octal integers; quoted optional substitutions without defaults (`"${UNSET}"`) overwrite lower-priority attributes with `""`.
- **Order Kubernetes `container.env` carefully**: Place every Downward API variable referenced via `$(VAR)` above `OTEL_RESOURCE_ATTRIBUTES`, and percent-encode commas, equals signs, and colon-space sequences inside values.
- **Verify on the wire**: Run an automated test asserting protobuf `ResourceSpans` attributes and `x-oneuptime-token` delivery across `/v1/traces`, `/v1/metrics`, and `/v1/logs` before rolling the ConfigMap cluster-wide.
