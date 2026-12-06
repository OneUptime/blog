# How to Exercise CRD-Dependent Helm Template Branches Without a Live Cluster

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, CRD, CI/CD, Testing, DevOps

Description: Test CRD-guarded Helm templates offline using --api-versions capability profiles, helm-unittest, and kubeconform before a live cluster upgrade blows up.

Your CI pipeline runs `helm lint --strict` and `helm template` on every pull request. Every check passes. You tag the chart, run `helm upgrade` against a staging cluster that has Prometheus Operator and cert-manager installed, and the deployment immediately aborts:

```text
Error: template: observability-app/templates/certificate.yaml:11:20: executing "observability-app/templates/certificate.yaml" at <.Values.certificate.issuer.name>: nil pointer evaluating interface {}.name
```

That bug passed CI because the template was wrapped in `{{- if .Capabilities.APIVersions.Has "cert-manager.io/v1/Certificate" }}`. During offline `helm lint` and plain `helm template`, Helm never talks to a cluster, so `.Capabilities.APIVersions` contains zero third-party CRDs. Every CRD-guarded branch evaluates to `false`, Go's `text/template` skips the entire block without executing it, and broken expressions or invalid CRD specs stay invisible until a real cluster finally answers `true`.

```mermaid
flowchart TD
    PR["Pull Request"] --> Lint["helm lint --strict"]
    PR --> Plain["helm template ./chart"]
    Lint --> DefaultCaps["DefaultVersionSet only (0 third-party CRDs)"]
    Plain --> DefaultCaps
    DefaultCaps --> Skipped["CRD branches evaluate to false and are skipped"]
    Skipped --> GreenCI["CI passes with untested CRD templates"]
    GreenCI --> Prod["Live helm upgrade on cluster with CRDs"]
    Prod --> Crash["Runtime nil-pointer error or API server rejection"]

    PR --> Matrix["Offline CI: helm template --kube-version -a profile"]
    Matrix --> Exercised["Every CRD branch executes across capability profiles"]
    Exercised --> Schema["kubeconform + helm-unittest validate rendered CRs"]
    Schema --> SafeRelease["Bugs caught before merge (no cluster required)"]
```

This guide walks through how Helm builds `.Capabilities.APIVersions` under the hood, six traps that silently skip CRD branches during local testing, and a complete offline testing workflow using capability profiles, `helm template -a`, `helm-unittest`, and `kubeconform`.

## Under the Hood: Why Offline Helm Skips CRD Branches

To understand why CRD-guarded templates behave differently in CI than on a live cluster, compare how Helm populates `.Capabilities.APIVersions` in connected mode versus offline mode.

### Live Cluster Discovery vs. Offline Defaults

When you run `helm install` or `helm upgrade` against a live Kubernetes cluster, Helm calls `GetVersionSet` in [`pkg/action/action.go`](https://github.com/helm/helm/blob/v3.22.2/pkg/action/action.go). That function calls `client.ServerGroupsAndResources()` on the cluster discovery client and inserts **two** formats for every registered API and CRD into `.Capabilities.APIVersions`:

1. Every API group/version string (for example, `monitoring.coreos.com/v1` and `cert-manager.io/v1`).
2. Every `GroupVersion/Kind` string joined with `path.Join(r.GroupVersion, rl.Kind)` (for example, `monitoring.coreos.com/v1/ServiceMonitor`, `monitoring.coreos.com/v1/PrometheusRule`, and `cert-manager.io/v1/Certificate`).

When you run `helm template` offline (default `ClientOnly = true` in [Helm v3 `pkg/action/install.go`](https://github.com/helm/helm/blob/v3.22.2/pkg/action/install.go), or client dry-run in [Helm v4 `pkg/action/install.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/action/install.go)), Helm skips cluster discovery and copies `DefaultCapabilities`, whose `APIVersions` come from `allKnownVersions()` in [`pkg/chartutil/capabilities.go`](https://github.com/helm/helm/blob/v3.22.2/pkg/chartutil/capabilities.go) (and [`pkg/chart/common/capabilities.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/chart/common/capabilities.go) in Helm v4):

```go
// helm/helm v3.22.2 pkg/chartutil/capabilities.go
type VersionSet []string

func (v VersionSet) Has(apiVersion string) bool {
	for _, x := range v {
		if x == apiVersion {
			return true
		}
	}
	return false
}

func allKnownVersions() VersionSet {
	apiextensionsv1beta1.AddToScheme(scheme.Scheme)
	apiextensionsv1.AddToScheme(scheme.Scheme)

	groups := scheme.Scheme.PrioritizedVersionsAllGroups()
	vs := make(VersionSet, 0, len(groups))
	for _, gv := range groups {
		vs = append(vs, gv.String())
	}
	return vs
}
```

In Helm v4.3.3, `VersionSet.Has` uses `slices.Contains(v, apiVersion)` - the exact same string equality check.

Look closely at two consequences of that code:

- **Zero third-party CRDs exist in `DefaultVersionSet`.** Only built-in Kubernetes groups registered in `client-go`'s `scheme.Scheme` plus `apiextensions.k8s.io/v1` and `apiextensions.k8s.io/v1beta1` are present.
- **Zero `Group/Version/Kind` strings exist in `DefaultVersionSet` - not even for core Kubernetes resources.** Running a diagnostic template offline against `helm template` confirms that `.Capabilities.APIVersions.Has "apps/v1"` returns `true`, while `.Capabilities.APIVersions.Has "apps/v1/Deployment"` returns `false`!

```mermaid
flowchart LR
    Flag["helm template -a flag values"] --> Append["Appended to DefaultVersionSet slice"]
    Append --> Set["Capabilities.APIVersions (flat string list)"]
    Query1["Has monitoring.coreos.com/v1"] --> Exact1{"Exact string match?"}
    Query2["Has monitoring.coreos.com/v1/ServiceMonitor"] --> Exact2{"Exact string match?"}
    Set --> Exact1
    Set --> Exact2
    Exact1 -->|"Only GV passed: true / Only GVK passed: false"| R1["PrometheusRule branch"]
    Exact2 -->|"Only GV passed: false / Only GVK passed: true"| R2["ServiceMonitor branch"]
```

### Exact Match Behavior of `VersionSet.Has`

Because `VersionSet.Has` does no prefix matching and never splits a `Group/Version/Kind` string into a `Group/Version`, passing only one format leaves templates checking the other format dead.

| `helm template` Flag Passed | `.Has "monitoring.coreos.com/v1"` | `.Has "monitoring.coreos.com/v1/ServiceMonitor"` | `.Has "apps/v1"` | `.Has "apps/v1/Deployment"` |
| --- | --- | --- | --- | --- |
| None (default offline) | `false` | `false` | `true` | `false` |
| `-a monitoring.coreos.com/v1` | `true` | `false` | `true` | `false` |
| `-a monitoring.coreos.com/v1/ServiceMonitor` | `false` | `true` | `true` | `false` |
| `-a monitoring.coreos.com/v1,monitoring.coreos.com/v1/ServiceMonitor` | `true` | `true` | `true` | `false` |

To simulate what a live cluster actually exposes via `GetVersionSet`, your offline capability profile must include **both** the `Group/Version` and every `Group/Version/Kind` your chart or its subcharts test.

## Six Subtle Traps That Hide CRD Template Bugs Offline

Even teams that already know about `--api-versions` regularly get caught by one of these six behaviors.

### Trap 1: Passing Only Group/Version When a Template Checks Group/Version/Kind

Many guides show `-a monitoring.coreos.com/v1`. That unlocks a `PrometheusRule` template guarded by `.Capabilities.APIVersions.Has "monitoring.coreos.com/v1"`, while silently skipping a `ServiceMonitor` template in the exact same chart guarded by `.Capabilities.APIVersions.Has "monitoring.coreos.com/v1/ServiceMonitor"`. The reverse is also true: passing only `monitoring.coreos.com/v1/ServiceMonitor` silently skips the `monitoring.coreos.com/v1` guard.

### Trap 2: `helm lint` Has No `--api-versions` Flag

Inspecting [`cmd/helm/lint.go`](https://github.com/helm/helm/blob/v3.22.2/cmd/helm/lint.go) in Helm v3.22.2 and [`pkg/cmd/lint.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/cmd/lint.go) in Helm v4.3.3 shows that `helm lint` supports `--kube-version`, but **neither Helm v3 nor Helm v4 provides an `--api-versions` flag on `helm lint`**. Inside [`pkg/lint/rules/template.go`](https://github.com/helm/helm/blob/v3.22.2/pkg/lint/rules/template.go) (and [`pkg/chart/v2/lint/rules/template.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/chart/v2/lint/rules/template.go) in Helm v4), the linter always copies `DefaultCapabilities` and never extends `APIVersions`.

That means `helm lint --strict` can report `0 chart(s) failed` even when a CRD-guarded template contains a guaranteed runtime crash. Never treat `helm lint` as coverage for CRD branches.

### Trap 3: Files in `crds/` and `--include-crds` Do Not Populate `.Capabilities.APIVersions`

During a real `helm install`, Helm installs manifests in the chart's `crds/` folder first, waits for them, and invalidates the discovery cache before rendering templates. During offline `helm template --include-crds`, however, Helm simply prints the raw YAML from `crds/` alongside rendered templates. It never parses those CRDs into `.Capabilities.APIVersions`, so any template checking `.Capabilities.APIVersions.Has` for a CRD bundled inside the same chart's `crds/` folder still evaluates to `false` offline unless you also pass `-a`.

### Trap 4: `--validate` (v3) and `--dry-run=server` (v4) Ignore `--api-versions`

In [`pkg/action/install.go`](https://github.com/helm/helm/blob/v3.22.2/pkg/action/install.go), Helm appends `--api-versions` **only** when running in client-only mode (`i.ClientOnly == true`). When you pass `--validate` in Helm v3 (or `--dry-run=server` in Helm v4, where `--validate` is deprecated per [`pkg/cmd/template.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/cmd/template.go)), Helm connects to the active kubeconfig context, queries real cluster discovery, and logs (visible with `--debug`):

```text
API Version list given outside of client only mode, this list will be ignored
```

On the bright side, `--api-versions` / `-a` is registered with Cobra's `StringSliceVarP` in both [Helm v3 `cmd/helm/template.go`](https://github.com/helm/helm/blob/v3.22.2/cmd/helm/template.go) and [Helm v4 `pkg/cmd/template.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/cmd/template.go), so you can repeat `-a` multiple times or pass a comma-separated list - and Helm **appends** your entries onto `DefaultVersionSet` rather than wiping built-in Kubernetes groups.

### Trap 5: `helm-unittest` Replaces `APIVersions` Instead of Appending

Be careful when writing unit tests with [`helm-unittest`](https://github.com/helm-unittest/helm-unittest/blob/v1.3.0/DOCUMENT.md). In [`helm-unittest` v1.3.0 `pkg/unittest/test_job.go`](https://github.com/helm-unittest/helm-unittest/blob/v1.3.0/pkg/unittest/test_job.go), `capabilitiesV4()` overwrites `capabilities.APIVersions` directly with `t.Capabilities.APIVersions`:

```go
// helm-unittest v1.3.0 pkg/unittest/test_job.go
capabilities := chartcommon.DefaultCapabilities.Copy()
...
capabilities.APIVersions = chartcommon.VersionSet(t.Capabilities.APIVersions)
```

Unlike `helm template -a`, which appends to `DefaultVersionSet`, `helm-unittest` replaces the slice completely. If your chart renders both a `ServiceMonitor` and a `PodDisruptionBudget` gated by `.Capabilities.APIVersions.Has "policy/v1"`, include `policy/v1` in your `helm-unittest` `capabilities.apiVersions` list as well, or that built-in check will flip to `false` inside the test.

### Trap 6: `--kube-version` Alone Does Not Synthesize CRDs or GVK Entries

Passing `--kube-version 1.31.0` sets `.Capabilities.KubeVersion` (which fixes `semverCompare` checks and `Chart.yaml` `kubeVersion` constraints, covered in detail in [How to Set the Intended Kubernetes Version for Offline Helm Template Checks](https://oneuptime.com/blog/post/2026-11-29-helm-set-kubernetes-version-offline-template/view)). It does **not** alter `DefaultVersionSet`, add third-party CRDs, or add `Group/Version/Kind` strings. Always pair `--kube-version` with `-a` profiles when validating a target cluster configuration.

| Trap | Silent Symptom in CI | Actual Cause | Fix |
| --- | --- | --- | --- |
| GV vs. GVK mismatch | `PrometheusRule` renders, `ServiceMonitor` disappears | `VersionSet.Has` uses exact string equality | Include both `group/version` and `group/version/Kind` in capability profiles |
| Relying on `helm lint` | `0 chart(s) failed` despite nil-pointer bug in CRD template | `helm lint` has no `--api-versions` flag in Helm v3 or v4 | Run `helm template -a` matrix alongside `helm lint` |
| Bundled `crds/` + `--include-crds` | CRD YAML prints, CR template still skipped | `--include-crds` only emits raw files, never updates `APIVersions` | Pass `-a` for bundled CRDs during offline templating |
| Combining `--validate` with `-a` | Cluster errors or unexpected live API list | Non-client-only mode ignores `-a` and hits kubeconfig | Keep `helm template -a` offline; validate schemas with `kubeconform` |
| `helm-unittest` `apiVersions` | Built-in `policy/v1` check fails when CRD API added | `helm-unittest` replaces `APIVersions` instead of appending | List required built-in groups alongside CRD APIs in test suites |
| Setting only `--kube-version` | Version guards pass, all CRD templates stay empty | `--kube-version` only mutates `.Capabilities.KubeVersion` | Combine `--kube-version` with checked-in capability profile files |

## Diagnostic Workflow: Find and Reproduce Skipped CRD Branches

Before writing test fixtures, map out every capability check hiding inside your chart and its dependencies.

```mermaid
flowchart TD
    Start["CRD manifest missing in helm template output"] --> Q1{"Is the feature value flag enabled?"}
    Q1 -->|No| F1["Enable .Values flag via -f or --set"]
    Q1 -->|Yes| Q2{"Does template check .Capabilities.APIVersions.Has?"}
    Q2 -->|No| F2["Check lookup() calls or Chart.yaml condition flags"]
    Q2 -->|Yes| Q3{"Did you pass -a with the exact GV or GVK string?"}
    Q3 -->|No| F3["Add exact string (both GV and GV/Kind) via -a"]
    Q3 -->|Yes| Q4{"Did you also pass --validate or --dry-run=server?"}
    Q4 -->|Yes| F4["Remove --validate / --dry-run=server so -a is not ignored"]
    Q4 -->|No| F5["Check for helper wrappers, whitespace, or typo in API string"]
```

Note that if a template also calls `lookup` (which always returns an empty map in offline `helm template`), combine capability testing with the offline-safe patterns in [How to Make Helm Charts Render Offline When lookup Finds No Cluster Resources](https://oneuptime.com/blog/post/2026-12-04-make-helm-charts-render-offline-when-lookup-returns-empty/view).

### Step 1: Audit Every `.Capabilities.APIVersions.Has` Call in Your Chart

Run this Python one-liner against your chart (and unpacked `charts/` dependencies) to list every hardcoded capability string referenced anywhere in your templates:

```bash
python3 - <<'PY' ./my-chart
import pathlib, re, sys

root = pathlib.Path(sys.argv[1])
pattern = re.compile(r'\.Capabilities\.APIVersions\.Has\s+"([^"]+)"')
found = {}

for path in sorted(root.rglob("*")):
    if path.is_file() and path.suffix in {".yaml", ".yml", ".tpl", ".txt"}:
        text = path.read_text(errors="ignore")
        for match in pattern.finditer(text):
            found.setdefault(match.group(1), []).append(str(path.relative_to(root)))

for api, files in sorted(found.items()):
    print(f"{api}  <- {', '.join(sorted(set(files)))}")
PY
```

If any template calls `.Capabilities.APIVersions.Has $var` through a helper or variable, also grep for `Capabilities.APIVersions` so no dynamic check slips past your inventory.

### Step 2: Reproduce the Bug Locally Without a Cluster

Consider a chart with three CRD-guarded templates:

- `templates/servicemonitor.yaml` guarded by `.Capabilities.APIVersions.Has "monitoring.coreos.com/v1/ServiceMonitor"`
- `templates/prometheusrule.yaml` guarded by `.Capabilities.APIVersions.Has "monitoring.coreos.com/v1"`
- `templates/certificate.yaml` guarded by `.Capabilities.APIVersions.Has "cert-manager.io/v1/Certificate"` with a typo on line 11 (`.Values.certificate.issuer.name` instead of `.Values.certificate.issuerRef.name`)

Watch what happens when you test this chart with standard Helm commands:

```bash
# 1. Passes with 0 failures despite the nil-pointer bug in certificate.yaml
helm lint --strict ./observability-app
# ==> Linting ./observability-app
# 1 chart(s) linted, 0 chart(s) failed

# 2. Renders only core v1/Service (even with --include-crds!)
helm template demo ./observability-app --include-crds | grep -E "^(apiVersion|kind|  name):"
# apiVersion: apiextensions.k8s.io/v1
# kind: CustomResourceDefinition
#   name: servicemonitors.monitoring.coreos.com
# apiVersion: v1
# kind: Service
#   name: demo-api

# 3. Group/Version alone renders PrometheusRule, still skips ServiceMonitor
helm template demo ./observability-app -a monitoring.coreos.com/v1 | grep -E "^(apiVersion|kind|  name):"
# apiVersion: v1
# kind: Service
#   name: demo-api
# apiVersion: monitoring.coreos.com/v1
# kind: PrometheusRule
#   name: demo-alerts

# 4. Passing both GV and GVK renders both monitoring CRs
helm template demo ./observability-app \
  -a monitoring.coreos.com/v1,monitoring.coreos.com/v1/ServiceMonitor \
  | grep -E "^(apiVersion|kind|  name):"
# apiVersion: v1
# kind: Service
#   name: demo-api
# apiVersion: monitoring.coreos.com/v1
# kind: PrometheusRule
#   name: demo-alerts
# apiVersion: monitoring.coreos.com/v1
# kind: ServiceMonitor
#   name: demo-api

# 5. Passing cert-manager GVK immediately exposes the hidden bug offline!
helm template demo ./observability-app -a cert-manager.io/v1/Certificate
# Error: template: observability-app/templates/certificate.yaml:11:20: executing "observability-app/templates/certificate.yaml" at <.Values.certificate.issuer.name>: nil pointer evaluating interface {}.name
```

No cluster, no kubeconfig, no network access - and the exact production crash is reproduced in milliseconds.

### Step 3: Snapshot Real Cluster Capabilities Once for CI and Air-Gapped Repos

If your organization operates standardized target clusters (or air-gapped environments where CI cannot reach the cluster), capture a clean capability snapshot once from a reference cluster and commit it to Git:

```bash
{
  # 1. All Group/Version strings (matches Helm GetVersionSet group loop)
  kubectl api-versions
  # 2. All Group/Version/Kind strings (matches Helm GetVersionSet resource loop)
  #    Handles resources both with SHORTNAMES (5 fields) and without (4 fields)
  kubectl api-resources --no-headers \
    | awk '{ if (NF == 5) print $3 "/" $5; else print $2 "/" $4 }'
} | sort -u > ci/capabilities/prod-cluster-snapshot.txt
```

Even better for PR speed and clarity: keep small, purpose-built operator capability profiles in `ci/capabilities/` so tests stay readable and explicitly verify both the **presence** and **absence** of optional CRDs.

## Concrete Solutions: Build an Offline CRD Verification Pipeline

A production-grade offline pipeline combines four layers so every CRD branch is rendered, asserted, and schema-checked before merge.

```mermaid
flowchart LR
    Profiles["Checked-in Capability Profiles (bare, prom-op, cert-mgr, full)"] --> Render["helm template --kube-version -a ..."]
    Render --> Assert["Branch Presence and Absence Assertions"]
    Assert --> Conform["kubeconform -strict (core K8s + CRD JSON schemas)"]
    Profiles --> Unit["helm-unittest Suite (per-branch value and field assertions)"]
    Conform --> Release["Safe Chart Package / Air-Gapped Bundle"]
    Unit --> Release
```

### Fix 1: Checked-In Capability Profiles + Matrix Runner Script

Store one profile file per cluster topology under `ci/capabilities/`:

```text
# ci/capabilities/bare.txt
# Bare Kubernetes cluster: built-in APIs from Helm DefaultVersionSet only
```

```text
# ci/capabilities/prometheus-operator.txt
monitoring.coreos.com/v1
monitoring.coreos.com/v1/ServiceMonitor
monitoring.coreos.com/v1/PrometheusRule
monitoring.coreos.com/v1/PodMonitor
```

```text
# ci/capabilities/cert-manager.txt
cert-manager.io/v1
cert-manager.io/v1/Certificate
cert-manager.io/v1/Issuer
cert-manager.io/v1/ClusterIssuer
```

```text
# ci/capabilities/full-observability.txt
monitoring.coreos.com/v1
monitoring.coreos.com/v1/ServiceMonitor
monitoring.coreos.com/v1/PrometheusRule
cert-manager.io/v1
cert-manager.io/v1/Certificate
```

Next, run a zero-external-dependency matrix script (`ci/test-crd-matrix.sh`) that works identically on macOS Bash 3.2 and Linux CI runners. Notice how it verifies **both** that expected CRs appear when a capability exists and that forbidden CRs do **not** leak into a bare cluster render:

```bash
#!/usr/bin/env bash
set -euo pipefail

CHART_DIR="${1:-.}"
KUBE_VERSION="${KUBE_VERSION:-1.31.0}"
HELM_BIN="${HELM_BIN:-helm}"
PROFILE_DIR="${CHART_DIR}/ci/capabilities"
TMP_OUT="$(mktemp -d)"
trap 'rm -rf "$TMP_OUT"' EXIT

# Extract unique top-level "apiVersion/kind" pairs without requiring yq
extract_gvk() {
  awk '
    function emit() {
      if (api != "" && kind != "") {
        print api "/" kind
        api=""; kind=""
      }
    }
    /^---/ { emit(); api=""; kind="" }
    /^apiVersion:[[:space:]]+/ { api=$2; gsub(/["'\''\r]/, "", api); emit() }
    /^kind:[[:space:]]+/ { kind=$2; gsub(/["'\''\r]/, "", kind); emit() }
    END { emit() }
  ' "$1" | sort -u
}

run_profile() {
  local profile="$1"
  local expected_csv="$2"
  local forbidden_csv="$3"
  local profile_file="${PROFILE_DIR}/${profile}.txt"
  local out_file="${TMP_OUT}/${profile}.yaml"

  if [[ ! -f "$profile_file" ]]; then
    echo "FAIL [${profile}]: profile file not found: ${profile_file}" >&2
    exit 1
  fi

  local api_args=()
  local api_count=0
  while IFS= read -r line || [[ -n "$line" ]]; do
    line="${line%%#*}"
    line="$(printf '%s' "$line" | xargs)"
    if [[ -n "$line" ]]; then
      api_args+=(-a "$line")
      api_count=$((api_count + 1))
    fi
  done < "$profile_file"

  echo "==> Testing profile: ${profile} (kube-version=${KUBE_VERSION}, extra-apis=${api_count})"
  "$HELM_BIN" template test-release "$CHART_DIR" \
    --kube-version "$KUBE_VERSION" \
    ${api_args[@]+"${api_args[@]}"} > "$out_file"

  local rendered
  rendered="$(extract_gvk "$out_file")"
  printf '%s\n' "$rendered" | sed 's/^/    rendered: /'

  local item
  IFS=',' read -ra expected_list <<< "$expected_csv"
  for item in ${expected_list[@]+"${expected_list[@]}"}; do
    [[ -z "$item" ]] && continue
    if ! printf '%s\n' "$rendered" | grep -Fxq "$item"; then
      echo "FAIL [${profile}]: expected resource '${item}' was NOT rendered" >&2
      exit 1
    fi
  done

  IFS=',' read -ra forbidden_list <<< "$forbidden_csv"
  for item in ${forbidden_list[@]+"${forbidden_list[@]}"}; do
    [[ -z "$item" ]] && continue
    if printf '%s\n' "$rendered" | grep -Fxq "$item"; then
      echo "FAIL [${profile}]: unexpected resource '${item}' WAS rendered" >&2
      exit 1
    fi
  done

  echo "PASS [${profile}]"
}

run_profile "bare" \
  "v1/Service" \
  "monitoring.coreos.com/v1/ServiceMonitor,monitoring.coreos.com/v1/PrometheusRule,cert-manager.io/v1/Certificate"

run_profile "prometheus-operator" \
  "v1/Service,monitoring.coreos.com/v1/ServiceMonitor,monitoring.coreos.com/v1/PrometheusRule" \
  "cert-manager.io/v1/Certificate"

run_profile "cert-manager" \
  "v1/Service,cert-manager.io/v1/Certificate" \
  "monitoring.coreos.com/v1/ServiceMonitor,monitoring.coreos.com/v1/PrometheusRule"

run_profile "full-observability" \
  "v1/Service,monitoring.coreos.com/v1/ServiceMonitor,monitoring.coreos.com/v1/PrometheusRule,cert-manager.io/v1/Certificate" \
  ""
```

Running this locally after fixing `issuerRef.name` produces clean, verifiable output across all four topologies:

```text
==> Testing profile: bare (kube-version=1.31.0, extra-apis=0)
    rendered: v1/Service
PASS [bare]
==> Testing profile: prometheus-operator (kube-version=1.31.0, extra-apis=4)
    rendered: monitoring.coreos.com/v1/PrometheusRule
    rendered: monitoring.coreos.com/v1/ServiceMonitor
    rendered: v1/Service
PASS [prometheus-operator]
==> Testing profile: cert-manager (kube-version=1.31.0, extra-apis=4)
    rendered: cert-manager.io/v1/Certificate
    rendered: v1/Service
PASS [cert-manager]
==> Testing profile: full-observability (kube-version=1.31.0, extra-apis=5)
    rendered: cert-manager.io/v1/Certificate
    rendered: monitoring.coreos.com/v1/PrometheusRule
    rendered: monitoring.coreos.com/v1/ServiceMonitor
    rendered: v1/Service
PASS [full-observability]
```

### Fix 2: Fine-Grained Branch Assertions with `helm-unittest`

When you want field-level assertions (checking `spec.issuerRef.name`, `spec.endpoints[0].interval`, or label selectors inside CRD templates), add a [`helm-unittest`](https://github.com/helm-unittest/helm-unittest/blob/v1.3.0/DOCUMENT.md) suite under `tests/crd_capabilities_test.yaml`:

```yaml
suite: CRD capability-guarded manifests
templates:
  - templates/servicemonitor.yaml
  - templates/prometheusrule.yaml
  - templates/certificate.yaml
capabilities:
  majorVersion: 1
  minorVersion: 31
tests:
  - it: skips all CRD manifests on a bare cluster
    capabilities:
      apiVersions:
        - v1
        - apps/v1
    asserts:
      - hasDocuments:
          count: 0

  - it: renders ServiceMonitor and PrometheusRule when Prometheus Operator CRDs exist
    capabilities:
      apiVersions:
        - v1
        - apps/v1
        - monitoring.coreos.com/v1
        - monitoring.coreos.com/v1/ServiceMonitor
        - monitoring.coreos.com/v1/PrometheusRule
    asserts:
      - template: templates/servicemonitor.yaml
        isKind:
          of: ServiceMonitor
      - template: templates/servicemonitor.yaml
        equal:
          path: spec.endpoints[0].port
          value: metrics
      - template: templates/prometheusrule.yaml
        isKind:
          of: PrometheusRule
      - template: templates/certificate.yaml
        hasDocuments:
          count: 0

  - it: renders Certificate with valid issuerRef when cert-manager CRDs exist
    capabilities:
      apiVersions:
        - v1
        - apps/v1
        - cert-manager.io/v1
        - cert-manager.io/v1/Certificate
    asserts:
      - template: templates/certificate.yaml
        isKind:
          of: Certificate
      - template: templates/certificate.yaml
        equal:
          path: spec.issuerRef.name
          value: letsencrypt-prod
      - template: templates/certificate.yaml
        equal:
          path: spec.issuerRef.kind
          value: ClusterIssuer
```

Run it locally or in CI with:

```bash
helm unittest ./observability-app
```

Remember Trap 5: because `helm-unittest` replaces `APIVersions` per test job, explicitly include any built-in APIs (`v1`, `apps/v1`, `policy/v1`, `networking.k8s.io/v1`) that other templates in the same suite test.

### Fix 3: Offline Schema Validation of Rendered CRDs with `kubeconform`

`helm template -a` verifies Go template execution and YAML syntax, but it will happily render a `ServiceMonitor` with a typo like `scrapeInterval: 30s` (the valid Prometheus Operator field is `interval`) or an integer where a string is required. That mistake would still fail when applied to the Kubernetes API server.

Pipe your capability-rendered manifests straight into [`kubeconform`](https://github.com/yannh/kubeconform/blob/v0.8.0/Readme.md) using [Datree's `CRDs-catalog`](https://github.com/datreeio/CRDs-catalog) for connected CI:

```bash
helm template test-release ./observability-app \
  --kube-version 1.31.0 \
  -a monitoring.coreos.com/v1 \
  -a monitoring.coreos.com/v1/ServiceMonitor \
  -a monitoring.coreos.com/v1/PrometheusRule \
  -a cert-manager.io/v1 \
  -a cert-manager.io/v1/Certificate \
| kubeconform \
    -strict \
    -summary \
    -kubernetes-version 1.31.0 \
    -schema-location default \
    -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json'
```

For **air-gapped CI** or **custom in-house CRDs** not present in `CRDs-catalog`, extract JSON schemas directly from your pinned operator CRD YAMLs using [`openapi2jsonschema.py`](https://github.com/yannh/kubeconform/blob/v0.8.0/scripts/openapi2jsonschema.py) from `kubeconform` (alongside a mirrored subset of core Kubernetes schemas from [`yannh/kubernetes-json-schema`](https://github.com/yannh/kubernetes-json-schema) under `./ci/schemas/k8s/`) and validate against local disk with zero internet access:

```bash
# 1. Convert pinned CRD YAML(s) into JSON schemas once (commit or cache in CI)
mkdir -p ci/schemas/crds
FILENAME_FORMAT='{kind}_{version}' \
  python3 openapi2jsonschema.py \
    ./crds/servicemonitor-crd.yaml \
    ./crds/prometheusrule-crd.yaml
mv servicemonitor_v1.json prometheusrule_v1.json ci/schemas/crds/

# 2. Validate rendered manifests completely offline against local schemas
helm template test-release ./observability-app \
  --kube-version 1.31.0 \
  -a monitoring.coreos.com/v1 \
  -a monitoring.coreos.com/v1/ServiceMonitor \
| kubeconform \
    -strict \
    -summary \
    -kubernetes-version 1.31.0 \
    -schema-location './ci/schemas/k8s/{{.NormalizedKubernetesVersion}}-standalone{{.StrictSuffix}}/{{.ResourceKind}}{{.KindSuffix}}.json' \
    -schema-location './ci/schemas/crds/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json'
```

Keep in mind one documented limitation of `kubeconform`: it validates against OpenAPI v3 structural schemas, not server-side validating admission webhooks (such as cert-manager's issuer reference checks or Prometheus Operator's PromQL parser). Pair offline schema validation with a final staging deployment or ephemeral cluster check when admission webhooks enforce business rules.

### Fix 4: Design Testable Charts (Capability Helper + Explicit Override Pattern)

If you author the chart yourself, avoid scattering raw `.Capabilities.APIVersions.Has` calls across dozens of templates. Centralize the logic in `templates/_helpers.tpl` and pair capability detection with an explicit `forceEnable` override:

```yaml
{{/*
templates/_helpers.tpl
Return "true" when a CRD feature is enabled AND either forceEnable is true
or the target cluster advertises the exact API capability.
*/}}
{{- define "observability-app.apiEnabled" -}}
{{- if .enabled -}}
  {{- if .forceEnable -}}
    true
  {{- else if .kind -}}
    {{- $gvk := printf "%s/%s" .apiVersion .kind -}}
    {{- if .root.Capabilities.APIVersions.Has $gvk -}}
      true
    {{- end -}}
  {{- else if .root.Capabilities.APIVersions.Has .apiVersion -}}
    true
  {{- end -}}
{{- end -}}
{{- end -}}
```

Then guard each CRD template cleanly:

```yaml
{{- if include "observability-app.apiEnabled" (dict
    "root" .
    "enabled" .Values.certificate.enabled
    "forceEnable" .Values.certificate.forceEnable
    "apiVersion" "cert-manager.io/v1"
    "kind" "Certificate") }}
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: {{ .Release.Name }}-tls
spec:
  secretName: {{ .Values.certificate.secretName }}
  dnsNames:
    {{- toYaml .Values.certificate.dnsNames | nindent 4 }}
  issuerRef:
    name: {{ .Values.certificate.issuerRef.name }}
    kind: {{ .Values.certificate.issuerRef.kind }}
{{- end }}
```

Why is `forceEnable` (or explicit boolean toggles) so valuable in real-world operations?

- **GitOps and air-gapped render pipelines** (Argo CD `helm template`, Zarf offline bundles, and static image scanners like the workflow in [How to Inventory Helm Hook and Init-Container Images Before an Offline Upgrade](https://oneuptime.com/blog/post/2026-12-06-inventory-helm-hook-init-container-images-offline-upgrade/view)) can opt into rendering CRD manifests deterministically through `values.yaml` without depending on discovery flags.
- **Live cluster installs** remain safe by default (`forceEnable: false`), so installing the chart on a cluster without cert-manager still skips `Certificate` cleanly.

In fact, this exact trade-off is why **OneUptime's own production Helm chart** ([`OneUptime/oneuptime` v18.3.0](https://github.com/OneUptime/oneuptime/blob/18.3.0/HelmChart/Public/oneuptime/templates/keda-scaledobjects.yaml)) gates optional CRD resources - such as KEDA `ScaledObject` (`keda.enabled` and `keda.install`) and CloudNativePG `Cluster` ([`postgresql-cnpg-cluster.yaml`](https://github.com/OneUptime/oneuptime/blob/18.3.0/HelmChart/Public/oneuptime/templates/postgresql-cnpg-cluster.yaml)) - behind explicit values flags rather than implicit `.Capabilities.APIVersions.Has` auto-detection. As documented in [OneUptime's KEDA Helm operations guide](https://github.com/OneUptime/oneuptime/blob/18.3.0/HelmChart/Docs/Keda.md), explicit flags make offline `helm template` output identical to live cluster installs, prevent silently orphaned `ScaledObject` resources during upgrades, and make two-step CRD bootstrap passes deterministic when an operator subchart ships its CRDs inside `templates/`.

### Fix 5: Automate the Matrix in GitHub Actions

Wire the lint check, capability matrix, `helm-unittest`, and `kubeconform` together into a single CI workflow that needs zero cluster credentials:

```yaml
name: Helm Offline CRD Matrix

on:
  pull_request:
    paths:
      - "charts/observability-app/**"

jobs:
  verify-crd-branches:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        kube-version: ["1.29.0", "1.30.0", "1.31.0"]
    steps:
      - uses: actions/checkout@v4

      - name: Install Helm
        uses: azure/setup-helm@v4
        with:
          version: v3.22.2

      - name: Install helm-unittest plugin
        run: helm plugin install https://github.com/helm-unittest/helm-unittest.git --version v1.3.0

      - name: Install kubeconform
        run: |
          curl -fsSL https://github.com/yannh/kubeconform/releases/download/v0.8.0/kubeconform-linux-amd64.tar.gz \
            | sudo tar -xz -C /usr/local/bin kubeconform

      - name: Lint base chart
        run: helm lint --strict --kube-version "${{ matrix.kube-version }}" ./charts/observability-app

      - name: Exercise all CRD capability profiles
        env:
          KUBE_VERSION: ${{ matrix.kube-version }}
        run: ./charts/observability-app/ci/test-crd-matrix.sh ./charts/observability-app

      - name: Run helm-unittest suites
        run: helm unittest --strict ./charts/observability-app

      - name: Validate full-observability rendered CRDs with kubeconform
        run: |
          helm template ci-release ./charts/observability-app \
            --kube-version "${{ matrix.kube-version }}" \
            -a monitoring.coreos.com/v1 \
            -a monitoring.coreos.com/v1/ServiceMonitor \
            -a monitoring.coreos.com/v1/PrometheusRule \
            -a cert-manager.io/v1 \
            -a cert-manager.io/v1/Certificate \
          | kubeconform \
              -strict \
              -summary \
              -kubernetes-version "${{ matrix.kube-version }}" \
              -schema-location default \
              -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json'
```

## Comparing Offline Helm CRD Testing Tools

Each tool covers a different layer of confidence. Use this matrix to see why combining them eliminates blind spots:

| Tool / Command | Live Cluster Required? | Exercises CRD Branches? | Catches Go Template Runtime Bugs? | Validates CRD OpenAPI Fields? | Best Role in Pipeline |
| --- | --- | --- | --- | --- | --- |
| `helm lint --strict` | No | **No** (no `-a` flag) | Only non-CRD branches | No | Fast `Chart.yaml` and default template sanity check |
| `helm template --kube-version -a` | No | **Yes** (appends to defaults) | **Yes** | No (YAML parse only) | Full-chart capability matrix and branch assertions |
| `helm-unittest` | No | **Yes** (replaces `APIVersions`) | **Yes** | No | Fine-grained unit assertions on specific CR fields |
| `kubeconform` + CRD schemas | No | N/A (consumes rendered YAML) | No | **Yes** (OpenAPI v3) | Catching misspelled CRD fields and type errors offline |
| `helm upgrade --dry-run=server` | **Yes** | Uses live cluster CRDs only | **Yes** | **Yes** + webhooks | Final pre-production gate against real admission webhooks |

## End-to-End Verification Checklist

Before merging changes to a chart with optional CRDs, confirm all five checks pass:

1. **Audit coverage:** Every `.Capabilities.APIVersions.Has` string in `templates/` and `charts/` appears in at least one `ci/capabilities/*.txt` profile (with both `Group/Version` and `Group/Version/Kind` entries where applicable).
2. **Negative rendering:** The `bare` profile renders zero CRD resources and fails CI if an unguarded CR leaks into output.
3. **Positive rendering:** Each operator profile (`prometheus-operator`, `cert-manager`, `full-observability`) executes its target templates without nil-pointer or YAML syntax errors.
4. **Schema compliance:** `kubeconform -strict` reports `Invalid: 0, Errors: 0` across both core Kubernetes resources and rendered custom resources.
5. **Runtime observability:** Once deployed to a real cluster, verify that rendered `ServiceMonitor`, `PrometheusRule`, or OpenTelemetry collectors are actively exporting metrics and alerts - for example, shipping Prometheus/OpenTelemetry signals and Kubernetes workload health into [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) so missing scrape targets or broken alert rules trigger an incident immediately instead of failing silently.

## Summary

Offline `helm lint` and plain `helm template` give false confidence on CRD-heavy charts because `DefaultVersionSet` contains zero third-party CRDs and zero `Group/Version/Kind` entries, while `VersionSet.Has` performs exact string matching. By auditing your chart's capability strings, checking in explicit capability profiles that list both `Group/Version` and `Group/Version/Kind`, running `helm template --kube-version -a` alongside `helm-unittest`, and validating the rendered custom resources through `kubeconform`, you can exercise every CRD-dependent branch in milliseconds on every pull request - with no live cluster required.

## Official References

- [Helm `helm template` Command Reference](https://helm.sh/docs/helm/helm_template/)
- [Helm `helm lint` Command Reference](https://helm.sh/docs/helm/helm_lint/)
- [Helm Built-in Objects (`.Capabilities`)](https://helm.sh/docs/chart_template_guide/builtin_objects/)
- [Helm Custom Resource Definitions Best Practices](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/)
- [Helm v3.22.2 `VersionSet.Has` Source (`pkg/chartutil/capabilities.go`)](https://github.com/helm/helm/blob/v3.22.2/pkg/chartutil/capabilities.go)
- [Helm v3.22.2 `GetVersionSet` Source (`pkg/action/action.go`)](https://github.com/helm/helm/blob/v3.22.2/pkg/action/action.go)
- [Helm v4.3.3 `Capabilities` Source (`pkg/chart/common/capabilities.go`)](https://github.com/helm/helm/blob/v4.3.3/pkg/chart/common/capabilities.go)
- [`helm-unittest` v1.3.0 Documentation](https://github.com/helm-unittest/helm-unittest/blob/v1.3.0/DOCUMENT.md)
- [`kubeconform` v0.8.0 Documentation and CRD Validation](https://github.com/yannh/kubeconform/blob/v0.8.0/Readme.md)
- [Datree `CRDs-catalog` Schema Repository](https://github.com/datreeio/CRDs-catalog)
- [OneUptime v18.3.0 Helm Chart KEDA Operations Guide](https://github.com/OneUptime/oneuptime/blob/18.3.0/HelmChart/Docs/Keda.md)
