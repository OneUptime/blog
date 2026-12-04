# How to Make Helm Charts Render Offline When lookup Finds No Cluster Resources

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, Air-Gapped, GitOps, DevOps

Description: Handle empty Helm lookup maps safely so charts render deterministically offline in helm template, CI, Argo CD, and air-gapped Zarf pipelines.

A Helm chart that deploys cleanly with `helm upgrade --install` against a live cluster can blow up the moment you run `helm template` in CI, sync it through Argo CD, or bundle it for an air-gapped environment with Zarf. Sometimes the template crashes immediately with `nil pointer evaluating interface {}.password` or `error calling index: index of untyped nil`. Worse, sometimes rendering succeeds without a single warning while silently dropping `NetworkPolicy` manifests or regenerating a brand-new random Secret on every sync loop.

Every one of those bugs traces back to the same design rule in Helm: when Helm renders templates without an active cluster connection (or when a resource does not exist yet on a clean cluster), [`lookup`](https://helm.sh/docs/chart_template_guide/functions_and_pipelines/) returns an empty map (`map[string]interface{}{}` in Helm 3, `map[string]any{}` in Helm 4) instead of failing.

This guide traces Helm's exact `lookup` code path in both Helm `v3.22.1` and Helm `v4.3.2`, reproduces the four production failure modes, and walks through five live-tested template patterns that keep charts safe both offline and against live clusters.

> **Verification scope:** All chart templates, failure reproductions, `helm lint --strict`, `helm template`, and SHA-256 determinism checks below were executed locally with Helm `v3.22.1`. Server-connected behavior (`--dry-run=server`, `--validate`, Helm 4 debug logging, Argo CD, Flux, and Zarf `v1.0.1`) is verified directly against pinned upstream source code and official documentation.

## Why Helm lookup returns an empty map offline

In Helm's template engine, `lookup` is registered in two stages. First, `funcMap()` registers a no-op placeholder that always returns an empty map ([Helm v3.22.1 `pkg/engine/funcs.go`](https://github.com/helm/helm/blob/v3.22.1/pkg/engine/funcs.go)):

```go
// pkg/engine/funcs.go (Helm v3.22.1)
"lookup": func(string, string, string, string) (map[string]interface{}, error) {
    return map[string]interface{}{}, nil
},
```

Helm only replaces that placeholder with the real Kubernetes dynamic client inside `Engine.initFunMap` when **both** conditions hold ([Helm v3.22.1 `pkg/engine/engine.go`](https://github.com/helm/helm/blob/v3.22.1/pkg/engine/engine.go)):

```go
// pkg/engine/engine.go (Helm v3.22.1)
if !e.LintMode && e.clientProvider != nil {
    funcMap["lookup"] = newLookupFunction(*e.clientProvider)
}
```

Even when the real Kubernetes-backed function runs, a `404 NotFound` from the API server still returns an empty map with a `nil` error ([Helm v3.22.1 `pkg/engine/lookup_func.go`](https://github.com/helm/helm/blob/v3.22.1/pkg/engine/lookup_func.go) and [Helm v4.3.2 `pkg/engine/lookup_func.go`](https://github.com/helm/helm/blob/v4.3.2/pkg/engine/lookup_func.go)). Non-404 API errors (such as RBAC `403 Forbidden` or an unreachable API server) return an error and abort template rendering. In Helm `v4.3.2`, a `NotFound` lookup also emits structured debug logs (`"lookup: resource not found"` and `"lookup: resource list not found"`) when `--debug` is enabled.

Here is the full decision path that determines whether `lookup` queries the API server or returns `{}`:

```mermaid
flowchart TD
    A["Template calls lookup(apiVersion, kind, namespace, name)"] --> B{"Running helm lint?"}
    B -->|"Yes (LintMode = true)"| Z["Stub returns an empty map"]
    B -->|"No"| C{"interactWithRemote enabled?"}
    C -->|"No (helm template, --dry-run=client, Argo CD, Zarf find-images)"| Z
    C -->|"Yes (live install/upgrade, --dry-run=server, Flux)"| D["Kubernetes dynamic client GET or LIST"]
    D --> E{"API server response"}
    E -->|"200 OK"| F["Returns Unstructured map (or .items list)"]
    E -->|"404 NotFound (clean cluster or missing object)"| Z
    E -->|"403 Forbidden / network / discovery error"| G["Template rendering fails with error"]
```

### Exact lookup behavior across Helm commands and GitOps tools

The `--dry-run=server` option was introduced in [Helm v3.13.0](https://github.com/helm/helm/releases/tag/v3.13.0) specifically so engineers can opt in to live `lookup` evaluation during dry-runs without mutating cluster state. Pay close attention to the subtle difference between `--validate` and `--dry-run=server` across Helm 3 and Helm 4:

| Command or tool | Contacts API server? | `lookup` result | Notes |
| --- | --- | --- | --- |
| `helm lint` / `helm lint --strict` | No | Always `{}` | `LintMode = true` disables `lookup` AND turns `fail`/`required` into non-fatal log lines (`[INFO]` in Helm 3; `slog` in Helm 4) |
| `helm template` (default) | No | Always `{}` | Sets `DryRun = true` and `ClientOnly = true` (Helm 3) / `DryRunClient` (Helm 4) |
| `helm template --validate` (Helm 3) | Yes (schema/caps) | Still `{}` | Sets `ClientOnly = false`, but `DryRunOption` stays `"true"` so `interactWithRemote` stays `false` |
| `helm template --validate` (Helm 4) | Yes | Live query | Deprecated flag mapped to `DryRunServer` in [`pkg/cmd/template.go`](https://github.com/helm/helm/blob/v4.3.2/pkg/cmd/template.go) (mutually exclusive with `--dry-run`) |
| `helm template --dry-run=server` | Yes (for `lookup`) | Live query | Queries cluster for `lookup`; in Helm 3, `Capabilities` stay mocked unless `--validate` is also set |
| `helm install --dry-run` / `--dry-run=client` | No | Always `{}` | Default `--dry-run` mode since Helm 3.13+ is `client` |
| `helm install --dry-run=server` | Yes | Live query | Evaluates `lookup` against the cluster without installing resources |
| `helm upgrade --dry-run=server` | Yes | Live query | Evaluates `lookup` against the cluster without creating a new release revision |
| `helm install` / `helm upgrade` (live) | Yes | Live query | Still returns `{}` on first install if the looked-up resource does not exist yet |
| Argo CD (`argocd-repo-server`) | No (during render) | Always `{}` | Argo CD inflates charts via `helm template` ([Argo CD Helm docs](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)) |
| Flux `helm-controller` (`HelmRelease`) | Yes | Live query | Calls Helm Go SDK install/upgrade against the target cluster (subject to controller RBAC) |
| Zarf `v1.0.1` build (`find-images` / `TemplateChart`) | No | Always `{}` | [`src/internal/packager/helm/template.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/internal/packager/helm/template.go) sets `DryRunStrategy = action.DryRunClient` |
| Zarf `v1.0.1` deploy (`zarf package deploy`) | Yes | Live query | Runs Helm SDK install/upgrade in-cluster; still `{}` on initial install if object is absent |

Two critical takeaways follow from that matrix:

1. **You cannot assume `lookup` only returns `{}` offline.** Even in live `helm install` or Flux reconciliations, `lookup` returns `{}` on a fresh cluster before the target Secret, ConfigMap, or CRD object exists.
2. **Offline rendering is unavoidable in modern delivery pipelines.** Even if your production deploy uses `helm upgrade --install`, CI validation, policy scanners (Conftest, Kyverno CLI, Checkov), Argo CD, and Zarf build-time image discovery all run client-side templating where `lookup` always yields `{}`.

## Four real failure modes when lookup returns empty

Before fixing a chart, it helps to recognize all four ways an unguarded `lookup` breaks offline rendering:

| Failure mode | Offline symptom | Why `helm lint` often hides it | Root cause |
| --- | --- | --- | --- |
| 1. Chained nested field or `index` access | `nil pointer evaluating interface {}.password` or `index of untyped nil` | Caught only if default values execute that branch | `$secret` is `{}` (non-nil), so `$secret.data` is `nil`, and dereferencing `.password` or `index $secret.data "ca.crt"` crashes |
| 2. Unconditional random fallback (`randAlphaNum`, `genSelfSignedCert`) | Every `helm template` run emits different credentials; Argo CD stuck in perpetual `OutOfSync` | Lint passes because output is valid YAML | Empty `lookup` falls through to non-deterministic generator on every render |
| 3. Empty `range .items` discovery loops | Silently renders 0 bytes for `NetworkPolicy`, `ServiceMonitor`, or `ConfigMap` | Lint passes with exit code `0` | `(lookup ...).items` is `nil`, so `range` iterates zero times with no error |
| 4. Unconditional `fail` on empty `lookup` | `helm template`, Argo CD, and Zarf builds abort immediately | `helm lint --strict` STILL exits `0` because `LintMode` turns `fail` into a log line | `engine.go` swallows `fail` inside `LintMode` while `helm template` enforces it |

Let's reproduce each failure locally with Helm `v3.22.1` so you can recognize the exact error strings.

### Failure Mode 1: Nil-pointer and untyped-nil crashes

Suppose a template reads an existing Secret's `data` field directly:

```gotemplate
{{- $secret := lookup "v1" "Secret" .Release.Namespace .Values.secretName }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: test-dot
data:
  token: {{ $secret.data.password | b64dec | quote }}
```

Running `helm template` offline fails immediately:

```text
Error: template: broken-lookup/templates/test-dot.yaml:7:19: executing "broken-lookup/templates/test-dot.yaml" at <$secret.data.password>: nil pointer evaluating interface {}.password
```

Notice which key caused the panic: `$secret` itself is an empty map (`map[string]interface{}{}`), not `nil`. Accessing `$secret.data` succeeds and yields `nil` (an empty `interface{}`). Accessing `.password` on that `nil` interface is what triggers the nil-pointer error. The same thing happens if you read a dotted key like `"ca.crt"` or `"tls.crt"` with `index`:

```gotemplate
ca.crt: {{ index $secret.data "ca.crt" | b64dec | quote }}
```

```text
Error: template: broken-lookup/templates/test-index.yaml:7:13: executing "broken-lookup/templates/test-index.yaml" at <index $secret.data "ca.crt">: error calling index: index of untyped nil
```

(This is the same Go template evaluation trap we cover for nested `.Values` in [How to Guard Optional Nested Helm Values Before Applying Template Defaults](https://oneuptime.com/blog/post/2026-11-29-helm-guard-optional-nested-values-before-defaults/view).)

### Failure Mode 2: Secret rotation and perpetual Argo CD OutOfSync drift

To avoid overwriting credentials on `helm upgrade`, many charts guard `lookup` properly but fall back to `randAlphaNum` or `genSelfSignedCert`:

```gotemplate
{{- $existing := lookup "v1" "Secret" .Release.Namespace .Values.secretName }}
{{- $token := randAlphaNum 32 | b64enc }}
{{- if and $existing $existing.data (hasKey $existing.data "token") }}
  {{- $token = index $existing.data "token" }}
{{- end }}
apiVersion: v1
kind: Secret
metadata:
  name: {{ .Values.secretName }}
type: Opaque
data:
  token: {{ $token | quote }}
```

That template works during `helm upgrade` against a live cluster, so it looks safe in manual testing. Run `helm template` twice in a row and diff the output:

```bash
helm template demo ./broken-chart > run1.yaml
helm template demo ./broken-chart > run2.yaml
diff -u run1.yaml run2.yaml
```

```diff
--- run1.yaml
+++ run2.yaml
@@ -6,4 +6,4 @@
   name: oneuptime-ingestion
 type: Opaque
 data:
-  token: "VWt5aW5WV1ZUclFOWldDR1Z5b1lMY2I5WXdMSkFMMno="
+  token: "UDhEUHN2S1pnVXdUU1dkTHdUWFQ2bHJIZ25OTzVPNnQ="
```

Because `lookup` always returns `{}` inside `helm template`, every render generates a brand-new token. In a `helm template | kubectl apply -f -` pipeline, every deployment silently rotates your production Secret and breaks active connections. In Argo CD, `argocd-repo-server` periodically runs `helm template` to compare desired state against the cluster, leaving the application permanently `OutOfSync` and rotating the Secret on every auto-sync:

```mermaid
sequenceDiagram
    participant Repo as Argo CD Repo Server
    participant Ctrl as Argo CD Controller
    participant K8s as Kubernetes API

    Note over Repo,K8s: Anti-pattern: lookup() + randAlphaNum in chart
    Ctrl->>Repo: Render chart via helm template
    Repo->>Repo: lookup("v1","Secret",...) returns {}
    Repo-->>Ctrl: Secret token = "NEW_RANDOM_A"
    Ctrl->>K8s: Diff against live Secret ("ORIGINAL_TOKEN")
    K8s-->>Ctrl: OutOfSync!
    Ctrl->>K8s: Auto-sync overwrites Secret with "NEW_RANDOM_A"
    Note over Ctrl,K8s: Next poll generates "NEW_RANDOM_B" -> endless rotation

    Note over Repo,K8s: Clean GitOps pattern: existingSecret
    Ctrl->>Repo: Render chart with auth.existingSecret="oneuptime-ingestion"
    Repo-->>Ctrl: Deployment secretKeyRef only (no Secret rendered)
    Ctrl->>K8s: Diff against live Deployment
    K8s-->>Ctrl: Synced (out-of-band Secret untouched)
```

### Failure Mode 3: Silent omission in range .items loops

Charts that discover cluster objects with a list lookup (empty `name` argument) often iterate over `.items`:

```gotemplate
{{- $namespaces := lookup "v1" "Namespace" "" "" }}
{{- range $ns := $namespaces.items }}
{{- if eq (index ($ns.metadata.labels | default dict) "observability") "enabled" }}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-{{ $ns.metadata.name }}
spec:
  podSelector: {}
{{- end }}
{{- end }}
```

In `helm template`, `$namespaces` is `{}` and `$namespaces.items` is `nil`. Go's `range` over `nil` does not error; it simply exits with `0` and produces **0 bytes** of YAML. Offline security scanners (Checkov, Kyverno CLI, Conftest) never inspect a single `NetworkPolicy`, and if a workload template or sidecar is wrapped in a similar loop, `zarf dev find-images` misses its container images completely.

### Failure Mode 4: Unconditional fail guards that pass helm lint --strict

A common attempt to enforce prerequisites is:

```gotemplate
{{- $secret := lookup "v1" "Secret" .Release.Namespace .Values.secretName }}
{{- if not $secret }}
  {{- fail (printf "Secret %s not found in namespace %s" .Values.secretName .Release.Namespace) }}
{{- end }}
```

Watch what happens when you run `helm lint --strict` versus `helm template` on that exact chart in Helm `v3.22.1`:

```bash
helm lint --strict ./broken-chart
```

```text
engine.go:227: [INFO] Fail: Secret oneuptime-ingestion not found in namespace default
==> Linting ./broken-chart
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

`helm lint --strict` exits `0`! Why? Because `pkg/engine/engine.go` overrides `fail` when `LintMode` is true, logging to Go's standard logger (`log.Printf("[INFO] Fail: ...")`) and returning `"", nil` rather than reporting a linter warning or error. Then `helm template` (where `LintMode` is false) immediately fails with exit code `1`:

```text
Error: execution error at (broken-lookup/templates/test-fail.yaml:3:6): Secret oneuptime-ingestion not found in namespace default
```

If your CI only runs `helm lint --strict`, broken `lookup` + `fail` guards slip straight into release tags and break downstream `helm template`, Argo CD, and Zarf builds.

## Five battle-tested patterns for offline-safe lookup charts

To make these patterns concrete, we will build a small `telemetry-agent` chart that deploys an OpenTelemetry Collector targeting a self-hosted OneUptime OTLP endpoint. The chart needs three things that teams commonly reach for `lookup` to fetch:

1. An ingestion token `Secret` (`oneuptime-ingestion`, key `token`)
2. An internal CA certificate `ConfigMap` (`oneuptime-ca`, dotted key `ca.crt`)
3. Per-namespace `NetworkPolicy` manifests for namespaces labeled `observability=enabled`

Start with a `values.yaml` that makes offline behavior explicit and separates live discovery from deterministic fallbacks:

```yaml
# telemetry-agent/values.yaml
image:
  repository: otel/opentelemetry-collector-k8s
  tag: "0.166.0"

otlp:
  endpoint: https://oneuptime.internal.example/otlp

lookup:
  # Set to false in Argo CD, CI, or air-gapped template pipelines for pure offline rendering.
  enabled: true
  # Set to true only in live helm install/upgrade or --dry-run=server preflight checks
  # when missing cluster objects should abort rendering.
  strict: false

auth:
  # Preferred for GitOps and air-gapped clusters: reference an out-of-band Secret.
  existingSecret: ""
  secretName: oneuptime-ingestion
  secretKey: token
  # Tier 1: explicit plaintext override (highest precedence).
  ingestionToken: ""
  # Tier 3: deterministic offline placeholder for CI and schema checks (never random).
  offlineFallbackToken: ""

tls:
  caConfigMapName: oneuptime-ca
  caCertKey: ca.crt
  # Tier 1: explicit PEM override.
  caCert: ""
  # Tier 3: deterministic PEM placeholder for offline rendering.
  offlineFallbackCaCert: ""

networkPolicy:
  enabled: true
  namespaceLabelKey: observability
  namespaceLabelValue: enabled
  # Explicit namespace list used offline or when lookup.enabled is false.
  namespaces: []
```

### Pattern 1: Defensive lookup helpers with default dict and Sprig dig

Never index directly into a `lookup` result inside a resource template. Wrap the lookup in `templates/_helpers.tpl`, coerce the result with `| default dict`, and read nested keys with Sprig's `dig`:

```gotemplate
{{- $existing := dict -}}
{{- if $root.Values.lookup.enabled -}}
  {{- $existing = (lookup "v1" "ConfigMap" $root.Release.Namespace $cmName) | default dict -}}
{{- end -}}
{{- $found := dig "data" $dataKey "" $existing -}}
```

Why `dig` works cleanly here:

- When `lookup` returns `{}` offline or on a 404, `dig "data" "ca.crt" "" $existing` returns `""` without throwing a nil-pointer error.
- When `lookup` returns a real Kubernetes object that omits the `data` field, `dig` returns `""`.
- Dotted keys like `"ca.crt"` or `"tls.crt"` work as literal map keys (Sprig `dig` does not split arguments on `.`).

One subtle edge case verified locally in Helm `v3.22.1`: if a map explicitly sets an intermediate key to `null` (for example, `dict "data" nil` in a hand-crafted YAML test fixture), Sprig `dig` throws `interface conversion: interface {} is nil, not map[string]interface {}`. Real Kubernetes Unstructured objects omit empty `data` rather than emitting `data: null`, so `lookup` results do not hit this, but if you read user-supplied nested maps that could contain explicit `null` values, guard the intermediate map with `kindIs "map"` before calling `get`:

```gotemplate
{{- $found := "" -}}
{{- if and (kindIs "map" $existing) (kindIs "map" (get $existing "data")) -}}
  {{- $found = get (get $existing "data") $dataKey | default "" -}}
{{- end -}}
```

### Pattern 2: Three-tier resolution order plus existingSecret for GitOps

Instead of falling back from an empty `lookup` to `randAlphaNum`, resolve every looked-up value through a strict, deterministic three-tier order:

```mermaid
flowchart LR
    T1{"Tier 1: Explicit value in .Values?"} -->|"Yes"| R1["Use explicit value (deterministic)"]
    T1 -->|"No"| T2{"Tier 2: lookup.enabled and live lookup found key?"}
    T2 -->|"Yes"| R2["Reuse live cluster value"]
    T2 -->|"No"| S{"lookup.strict = true?"}
    S -->|"Yes"| ERR["fail() with actionable error"]
    S -->|"No"| T3{"Tier 3: Offline fallback set?"}
    T3 -->|"Yes"| R3["Use deterministic offline placeholder"]
    T3 -->|"No"| R4["Omit optional resource cleanly"]
```

Implement both helpers in `templates/_helpers.tpl`:

```gotemplate
{{/* telemetry-agent/templates/_helpers.tpl */}}
{{- define "telemetry-agent.fullname" -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" -}}
{{- end -}}

{{- define "telemetry-agent.resolveSecretDataKey" -}}
{{- $root := .root -}}
{{- $explicit := .explicit | default "" -}}
{{- $secretName := .secretName -}}
{{- $dataKey := .dataKey -}}
{{- $fallback := .fallback | default "" -}}
{{- if $explicit -}}
{{- $explicit | b64enc -}}
{{- else -}}
  {{- $existing := dict -}}
  {{- if $root.Values.lookup.enabled -}}
    {{- $existing = (lookup "v1" "Secret" $root.Release.Namespace $secretName) | default dict -}}
  {{- end -}}
  {{- $found := dig "data" $dataKey "" $existing -}}
  {{- if $found -}}
{{- $found -}}
  {{- else if $root.Values.lookup.strict -}}
    {{- fail (printf "Secret %s/%s key %q not found in cluster (set auth.existingSecret, auth.ingestionToken, or disable lookup.strict for offline rendering)" $root.Release.Namespace $secretName $dataKey) -}}
  {{- else if $fallback -}}
{{- $fallback | b64enc -}}
  {{- else -}}
{{- "" -}}
  {{- end -}}
{{- end -}}
{{- end -}}

{{- define "telemetry-agent.resolveConfigMapKey" -}}
{{- $root := .root -}}
{{- $explicit := .explicit | default "" -}}
{{- $cmName := .cmName -}}
{{- $dataKey := .dataKey -}}
{{- $fallback := .fallback | default "" -}}
{{- if $explicit -}}
{{- $explicit -}}
{{- else -}}
  {{- $existing := dict -}}
  {{- if $root.Values.lookup.enabled -}}
    {{- $existing = (lookup "v1" "ConfigMap" $root.Release.Namespace $cmName) | default dict -}}
  {{- end -}}
  {{- $found := dig "data" $dataKey "" $existing -}}
  {{- if $found -}}
{{- $found -}}
  {{- else if $root.Values.lookup.strict -}}
    {{- fail (printf "ConfigMap %s/%s key %q not found in cluster (set tls.caCert or disable lookup.strict for offline rendering)" $root.Release.Namespace $cmName $dataKey) -}}
  {{- else -}}
{{- $fallback -}}
  {{- end -}}
{{- end -}}
{{- end -}}
```

Notice two subtle details in `resolveSecretDataKey` vs `resolveConfigMapKey`:

- A Kubernetes `Secret` returned by `lookup` already has base64-encoded values under `.data`, so Tier 2 returns `$found` as-is while Tier 1 (`$explicit`) and Tier 3 (`$fallback`) pipe through `| b64enc`.
- A Kubernetes `ConfigMap` returned by `lookup` stores raw strings under `.data`, so no base64 conversion is performed.

Now wire `templates/secret.yaml`, `templates/ca-configmap.yaml`, and `templates/deployment.yaml` so GitOps teams can bypass chart-managed Secrets entirely with `auth.existingSecret`:

```gotemplate
{{/* telemetry-agent/templates/secret.yaml */}}
{{- if not .Values.auth.existingSecret }}
{{- $encodedToken := include "telemetry-agent.resolveSecretDataKey" (dict
  "root" .
  "explicit" .Values.auth.ingestionToken
  "secretName" .Values.auth.secretName
  "dataKey" .Values.auth.secretKey
  "fallback" .Values.auth.offlineFallbackToken
) }}
{{- if $encodedToken }}
apiVersion: v1
kind: Secret
metadata:
  name: {{ .Values.auth.secretName }}
  annotations:
    "helm.sh/resource-policy": keep
type: Opaque
data:
  {{ .Values.auth.secretKey }}: {{ $encodedToken | quote }}
{{- end }}
{{- end }}
```

```gotemplate
{{/* telemetry-agent/templates/ca-configmap.yaml */}}
{{- $caCert := include "telemetry-agent.resolveConfigMapKey" (dict
  "root" .
  "explicit" .Values.tls.caCert
  "cmName" .Values.tls.caConfigMapName
  "dataKey" .Values.tls.caCertKey
  "fallback" .Values.tls.offlineFallbackCaCert
) | trim }}
{{- if $caCert }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "telemetry-agent.fullname" . }}-ca
data:
  {{ .Values.tls.caCertKey }}: |
{{ $caCert | indent 4 }}
{{- end }}
```

```gotemplate
{{/* telemetry-agent/templates/deployment.yaml */}}
{{- $secretRef := .Values.auth.existingSecret | default .Values.auth.secretName }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "telemetry-agent.fullname" . }}
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: {{ .Chart.Name }}
      app.kubernetes.io/instance: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app.kubernetes.io/name: {{ .Chart.Name }}
        app.kubernetes.io/instance: {{ .Release.Name }}
    spec:
      containers:
        - name: collector
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          env:
            - name: OTLP_ENDPOINT
              value: {{ .Values.otlp.endpoint | quote }}
            - name: ONEUPTIME_INGESTION_TOKEN
              valueFrom:
                secretKeyRef:
                  name: {{ $secretRef }}
                  key: {{ .Values.auth.secretKey }}
```

Choosing the right secret-preservation approach depends on how your chart is deployed:

| Pattern | Works with `helm template` / Argo CD? | Works with Flux / `helm upgrade`? | Works air-gapped (Zarf)? | Trade-off |
| --- | --- | --- | --- | --- |
| `auth.existingSecret` + External Secrets / Sealed Secrets / cert-manager | Yes (100% deterministic) | Yes | Yes (recommended) | Requires provisioning the Secret out of band before or alongside deployment |
| `lookup` + `helm.sh/resource-policy: keep` + explicit fallback | Yes (when `existingSecret` or explicit value is set) | Yes | Yes | Do not pair with `randAlphaNum` if Argo CD or `helm template \| kubectl apply` is supported |
| Pre-install Hook `Job` generating Secret once (idempotent `kubectl create ... --dry-run=client`) | Yes (Job runs in-cluster, not during `helm template`) | Yes | Yes (bundle hook image in Zarf) | Adds a hook Job image and RBAC ServiceAccount to maintain |
| `lookup` + unconditional `randAlphaNum` / `genSelfSignedCert` | No (rotates every render / perpetual `OutOfSync`) | Only if `lookup` succeeds and RBAC allows `get` | Breaks build-side diffing and Argo CD | Avoid for production charts |

### Pattern 3: Safe range over lookup lists with an explicit offline list

For cluster-wide discovery like `lookup "v1" "Namespace" "" ""`, accept an explicit list in `.Values.networkPolicy.namespaces` that takes precedence offline and use `dig "items" (list) $nsList` when live discovery runs:

```gotemplate
{{/* telemetry-agent/templates/networkpolicy.yaml */}}
{{- if .Values.networkPolicy.enabled }}
{{- $targetNamespaces := list }}
{{- if .Values.networkPolicy.namespaces }}
  {{- $targetNamespaces = .Values.networkPolicy.namespaces }}
{{- else if .Values.lookup.enabled }}
  {{- $nsList := (lookup "v1" "Namespace" "" "") | default dict }}
  {{- range $ns := (dig "items" (list) $nsList) }}
    {{- $labels := dig "metadata" "labels" (dict) $ns }}
    {{- if eq (get $labels $.Values.networkPolicy.namespaceLabelKey | default "") $.Values.networkPolicy.namespaceLabelValue }}
      {{- $targetNamespaces = append $targetNamespaces (dig "metadata" "name" "" $ns) }}
    {{- end }}
  {{- end }}
{{- end }}
{{- range $nsName := $targetNamespaces }}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ include "telemetry-agent.fullname" $ }}-allow-{{ $nsName }}
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: {{ $.Chart.Name }}
      app.kubernetes.io/instance: {{ $.Release.Name }}
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ $nsName }}
{{- end }}
{{- end }}
```

In live clusters with `networkPolicy.namespaces: []`, Helm discovers labeled namespaces automatically. In offline CI or Argo CD, supplying `networkPolicy.namespaces: [payments, checkout]` renders realistic, inspectable `NetworkPolicy` manifests without contacting any API server.

### Pattern 4: Guard fail validations behind an explicit strict flag

Notice how our `_helpers.tpl` gated `fail` behind `.Values.lookup.strict` (which defaults to `false`). That solves both halves of the problem:

- Offline `helm template`, Argo CD rendering, and Zarf build-time image discovery succeed cleanly without hitting `fail`.
- Live deployment pipelines (or connected `--dry-run=server` preflight checks) can pass `--set lookup.strict=true` to guarantee that a missing prerequisite Secret or CA ConfigMap aborts the rollout before any Pod enters `CreateContainerConfigError`.

Test `lookup.strict=true` locally against our chart:

```bash
helm template oneuptime-agent ./telemetry-agent \
  --namespace monitoring \
  --set lookup.strict=true
```

```text
Error: execution error at (telemetry-agent/templates/secret.yaml:3:21): Secret monitoring/oneuptime-ingestion key "token" not found in cluster (set auth.existingSecret, auth.ingestionToken, or disable lookup.strict for offline rendering)
```

Meanwhile, when you validate pure `.Values` contracts (such as ensuring `otlp.endpoint` is non-empty), use `values.schema.json` instead of `lookup` + `fail`. Keep any JSON Schema references self-contained so schema checks also stay offline (see [How to Make Helm Chart JSON Schemas Self-Contained for Air-Gapped Validation](https://oneuptime.com/blog/post/2026-11-29-helm-self-contained-json-schema-air-gapped/view)).

### Pattern 5: Offline CI fixture and determinism verification workflow

Create a dedicated offline fixture file (for example, `values-offline-ci.yaml`) that sets `lookup.enabled: false` and supplies deterministic placeholders for every optional cluster-discovered input:

```yaml
# values-offline-ci.yaml
lookup:
  enabled: false
  strict: false

auth:
  existingSecret: ""
  offlineFallbackToken: "ci-placeholder-token-not-for-prod"

tls:
  offlineFallbackCaCert: |
    -----BEGIN CERTIFICATE-----
    MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA0OFFLINEPLACEHOLDER
    -----END CERTIFICATE-----

networkPolicy:
  namespaces:
    - payments
    - checkout
```

Now run a four-step offline verification gate in CI (combine with `--kube-version` as shown in [How to Set the Intended Kubernetes Version for Offline Helm Template Checks](https://oneuptime.com/blog/post/2026-11-29-helm-set-kubernetes-version-offline-template/view)):

```bash
# 1. Lint both default values and offline fixture values
helm lint --strict ./telemetry-agent
helm lint --strict ./telemetry-agent -f values-offline-ci.yaml

# 2. Render with default values (verifies empty lookup does not crash)
helm template oneuptime-agent ./telemetry-agent --namespace monitoring > /dev/null

# 3. Render with GitOps existingSecret mode (verifies no Secret manifest is emitted)
helm template oneuptime-agent ./telemetry-agent \
  --namespace monitoring \
  --set auth.existingSecret=oneuptime-ingestion-sealed

# 4. Render twice with offline CI fixture and prove byte-for-byte determinism
helm template oneuptime-agent ./telemetry-agent \
  --namespace monitoring \
  -f values-offline-ci.yaml > render-1.yaml
helm template oneuptime-agent ./telemetry-agent \
  --namespace monitoring \
  -f values-offline-ci.yaml > render-2.yaml
sha256sum render-1.yaml render-2.yaml
diff -u render-1.yaml render-2.yaml
```

Running that exact script locally with Helm `v3.22.1` produces two byte-identical renders (`NetworkPolicy` x2, `Secret`, `ConfigMap`, and `Deployment`) with matching SHA-256 checksums:

```text
1649b3cf19c9089e1bbeb756a7e3bb7fd44f6a2c1f49ce1764401b85d9b0812a  render-1.yaml
1649b3cf19c9089e1bbeb756a7e3bb7fd44f6a2c1f49ce1764401b85d9b0812a  render-2.yaml
```

## Choosing the right CLI validation command: offline vs --dry-run=server

When you DO have access to a staging or target cluster and want to verify live `lookup` queries before applying changes, use `--dry-run=server` (documented in [Debugging Templates](https://helm.sh/docs/chart_template_guide/debugging/)):

| Goal | Recommended command | Exercises live `lookup`? | Safe offline? |
| --- | --- | --- | --- |
| Fast syntax and chart structure check | `helm lint --strict ./telemetry-agent` | No (`fail` also silenced) | Yes |
| Offline render + schema/policy scan | `helm template oneuptime-agent ./telemetry-agent -f values-offline-ci.yaml --kube-version 1.37.3` | No | Yes |
| Catch hidden `randAlphaNum` / nondeterminism | Render twice with `helm template` and compare `sha256sum` / `diff` | No | Yes |
| Test live `lookup` without installing | `helm install oneuptime-agent ./telemetry-agent -n monitoring --dry-run=server --debug --hide-secret` | Yes | No (needs cluster) |
| Test live `lookup` before upgrading an existing release | `helm upgrade oneuptime-agent ./telemetry-agent -n monitoring --dry-run=server --debug --hide-secret --set lookup.strict=true` | Yes | No (needs cluster) |
| Test `helm template` against a live cluster | `helm template oneuptime-agent ./telemetry-agent -n monitoring --dry-run=server` (add `--validate` on Helm 3 only for live `Capabilities`; mutually exclusive with `--dry-run` in Helm 4) | Yes | No (fails if cluster unreachable) |

Notice `--hide-secret` on the `helm install` and `helm upgrade` `--dry-run=server` commands: because `--dry-run=server` evaluates real `lookup` calls against live cluster Secrets and prints rendered manifests to stdout, adding `--hide-secret` suppresses `v1` `Secret` manifests (`# HIDDEN: The Secret output has been suppressed`) so CI logs or terminal scrollback do not expose cluster Secrets (`--hide-secret` is supported on `helm install` and `helm upgrade`, not `helm template`).

Also watch what happens if you accidentally pass `--dry-run=server` without a reachable cluster (verified locally with Helm `v3.22.1`):

```bash
KUBECONFIG=/dev/null helm template oneuptime-agent ./telemetry-agent --dry-run=server
```

```text
lookup_func.go:130: [ERROR] unable to retrieve resource list for: v1 , error: Get "http://localhost:8080/api/v1?timeout=32s": dial tcp 127.0.0.1:8080: connect: connection refused
lookup_func.go:104: [ERROR] unable to get apiresource from unstructured: /v1, Kind=Secret , error Get "http://localhost:8080/api/v1?timeout=32s": dial tcp 127.0.0.1:8080: connect: connection refused
Error: template: telemetry-agent/templates/secret.yaml:3:21: executing "telemetry-agent/templates/secret.yaml" at <include "telemetry-agent.resolveSecretDataKey" ...>: error calling include: template: telemetry-agent/templates/_helpers.tpl:17:21: executing "telemetry-agent.resolveSecretDataKey" at <lookup "v1" "Secret" $root.Release.Namespace $secretName>: error calling lookup: unable to get apiresource from unstructured: /v1, Kind=Secret: Get "http://localhost:8080/api/v1?timeout=32s": dial tcp 127.0.0.1:8080: connect: connection refused
```

In Helm `v4.3.2`, `--dry-run=server` fails even earlier during the upfront `KubeClient.IsReachable()` check. That is why offline pipelines should never depend on `--dry-run=server`: make the chart itself handle empty `lookup` maps cleanly.

## Why this matters for air-gapped observability and OneUptime

Air-gapped monitoring deployments hit `lookup` bugs twice as hard as internet-connected clusters:

1. **Build-time packaging runs completely offline.** When packaging a monitoring stack (such as OpenTelemetry Collector and `kube-state-metrics` exporting to a self-hosted OneUptime instance) with Zarf `v1.0.1`, `zarf dev find-images` invokes Helm's Go SDK inside [`TemplateChart`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/internal/packager/helm/template.go) with `client.DryRunStrategy = action.DryRunClient`. If a chart crashes on empty `lookup` or uses an empty `range .items` block that wraps a collector `Deployment` or `DaemonSet`, image discovery either aborts packaging or omits container images, leaving disconnected pods stuck in `ImagePullBackOff` on site. See [Package a Monitoring Helm Release with Zarf for Disconnected Kubernetes](https://oneuptime.com/blog/post/2026-12-03-package-monitoring-helm-release-with-zarf/view) for a full walkthrough.
2. **Site-specific credentials and internal CAs belong outside the chart bundle.** In disconnected OneUptime deployments (see the [OneUptime Air-Gapped Installation Guide](https://oneuptime.com/docs/en/installation/air-gapped)), each site provisions its own ingestion token Secret and internal PKI CA ConfigMap. Exposing `auth.existingSecret` and `tls.caCert` / `lookup.enabled` lets a single immutable chart archive pass offline CI, package cleanly into a Zarf bundle, sync deterministically under Argo CD, and bind cleanly to each air-gapped cluster's pre-provisioned Secrets at deploy time.

## Checklist before shipping any chart that calls lookup

- Wrap every `lookup` call with `| default dict` and extract nested keys with `dig` (or `kindIs "map"` guards if inputs may contain explicit `null` maps).
- Never pair an empty `lookup` fallback with `randAlphaNum`, `randAscii`, or `genSelfSignedCert` in a chart expected to work with `helm template` or Argo CD; expose `existingSecret` instead.
- Give list lookups (`(lookup ...).items`) an explicit values override list so offline renders and policy scanners still exercise those manifests.
- Gate `fail` assertions on cluster lookups behind an explicit `lookup.strict` flag (default `false`), and never rely on `helm lint --strict` alone to catch `fail` breakage.
- Add a two-run `helm template` SHA-256 determinism test with an offline fixture values file to CI, and reserve `--dry-run=server --hide-secret` for connected pre-deploy checks.
