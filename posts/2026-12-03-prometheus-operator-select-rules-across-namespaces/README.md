# How to Make Prometheus Operator Select PrometheusRule Across Namespaces

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Prometheus Operator, PrometheusRule, Kubernetes, Helm, Alerting

Description: Configure ruleNamespaceSelector, ruleSelector, Helm values, RBAC, and enforcedNamespaceLabel so Prometheus Operator discovers PrometheusRule resources across Kubernetes namespaces.

You create a `PrometheusRule` in an application namespace such as `payments`, `kubectl get prometheusrule -n payments` confirms the object exists, and `promtool check rules` reports zero syntax errors. Yet when you open the Prometheus `/rules` page, none of those alerts or recording rules appear.

This happens because cross-namespace rule discovery in Prometheus Operator passes through four independent gates: operator watch flags and RBAC, `spec.ruleNamespaceSelector`, `spec.ruleSelector` (which `kube-prometheus-stack` silently rewrites by default), and post-selection enforcement and validation. If any single gate filters out your namespace or rule, Prometheus runs cleanly without loading it.

This guide walks through how each gate works in **Prometheus Operator `v0.95.2`** and **`kube-prometheus-stack` chart `94.4.1`**, how to configure safe multi-namespace selection, and how to verify the live pipeline. All Helm outputs in this guide were verified locally with `helm template` using `KUBECONFIG=/dev/null`, and operator behavior was verified directly against the pinned `v0.95.2` source rather than applied to a live cluster.

## How Prometheus Operator Discovers Cross-Namespace Rules

When the Prometheus controller reconciles a `Prometheus` custom resource, it does not ask Prometheus itself to watch Kubernetes. Instead, the operator selects matching `PrometheusRule` objects in memory, serializes them into ConfigMaps inside the `Prometheus` instance's own namespace, and mounts those ConfigMaps into the Prometheus Pods.

In Prometheus Operator `v0.95.2` ([`pkg/prometheus/server/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/rules.go), [`pkg/operator/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/operator.go), and [`pkg/operator/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go)), reconciliation follows this pipeline:

```mermaid
flowchart TD
    A["Operator Informers (--namespaces, --deny-namespaces, RBAC)"] --> B["SelectNamespacesFromCache(p, ruleNamespaceSelector)"]
    B -->|"Namespaces matched"| C["ruleInformer.ListAllByNamespace(ns, ruleSelector)"]
    B -->|"0 namespaces"| Z["No rules synced"]
    C -->|"PrometheusRule matched"| D["EnforceNamespaceLabel (if enforcedNamespaceLabel set)"]
    D -->|"PromQL parse error"| E["Rule skipped silently"]
    D -->|"OK"| F["ValidateRule (rulefmt.Parse and 512 KiB size check)"]
    F -->|"Invalid"| G["Warning event InvalidConfiguration and rejected metric incremented"]
    F -->|"Valid"| H["PrometheusRuleSyncer writes prometheus-NAME-rulefiles-N ConfigMaps"]
    H --> I["Mounted under /etc/prometheus/rules/ and reloaded by config-reloader"]
```

Two implementation details in `pkg/operator/rules.go` are worth knowing when multiple namespaces share one Prometheus instance:

1. **Collision-safe filenames.** Each selected rule is keyed in the generated ConfigMap as `<namespace>-<name>-<uid>.yaml`. Two teams can safely create a `PrometheusRule` named `slo-alerts` in `payments` and `checkout` without overwriting each other.
2. **Sharded rule ConfigMaps.** The operator packs serialized rules into ConfigMaps named `prometheus-<prometheus-name>-rulefiles-0`, `-1`, and so on, capping each rule file at `MaxConfigMapDataSize` (half of Kubernetes `MaxSecretSize`, or 512 KiB). It mounts at least three optional ConfigMap volumes under `/etc/prometheus/rules/prometheus-<name>-rulefiles-<N>/` and adds matching `rule_files` globs to `prometheus.yaml` ([`pkg/prometheus/promcfg.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go), [`pkg/prometheus/common.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/common.go), and [`pkg/prometheus/server/statefulset.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/statefulset.go)).

## Selector Semantics: null vs Empty Object vs matchLabels

On the `Prometheus` CRD ([`pkg/apis/monitoring/v1/prometheus_types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/prometheus_types.go)), `ruleNamespaceSelector` and `ruleSelector` are both `*metav1.LabelSelector` fields, but `null` (omitted) has completely different meaning on each one:

- **`ruleNamespaceSelector: null` (omitted):** In `SelectNamespacesFromCache`, a `nil` selector returns `[]string{p.GetNamespace()}` immediately without querying the namespace cache. Only rules in the Prometheus instance's own namespace are searched.
- **`ruleNamespaceSelector: {}`:** Matches **all** namespaces present in the operator's namespace informer cache.
- **`ruleSelector: null` (omitted):** `metav1.LabelSelectorAsSelector(nil)` returns `labels.Nothing()`, matching **zero** `PrometheusRule` objects. In `pkg/prometheus/promcfg.go`, `appendRuleFiles` also omits `rule_files` from `prometheus.yaml` entirely when `ruleSelector` is `nil`.
- **`ruleSelector: {}`:** `metav1.LabelSelectorAsSelector(&metav1.LabelSelector{})` returns `labels.Everything()`, matching **every** `PrometheusRule` in the selected namespaces.

The table below shows how the two selectors combine at the Kubernetes API level (before Helm templating):

| `spec.ruleNamespaceSelector` | `spec.ruleSelector` | Resulting `PrometheusRule` Discovery |
| --- | --- | --- |
| `null` (omitted) | `null` (omitted) | **None.** Zero rules loaded (`rule_files` omitted). |
| `null` (omitted) | `{}` | All `PrometheusRule` objects in the Prometheus namespace only. |
| `null` (omitted) | `matchLabels: {role: alert-rules}` | Matching `PrometheusRule` objects in the Prometheus namespace only. |
| `{}` | `null` (omitted) | **None.** All namespaces queried, zero rules matched. |
| `{}` | `{}` | **All** `PrometheusRule` objects across **all** watched namespaces. |
| `{}` | `matchLabels: {prometheus-rule: "enabled"}` | Matching `PrometheusRule` objects across all watched namespaces. |
| `matchLabels: {monitoring.example.com/rules: "enabled"}` | `{}` | All `PrometheusRule` objects inside labeled namespaces. |
| `matchLabels: {monitoring.example.com/rules: "enabled"}` | `matchLabels: {prometheus-rule: "enabled"}` | Only labeled `PrometheusRule` objects inside labeled namespaces. |

Use this decision flow to pick the right combination for your cluster:

```mermaid
flowchart LR
    Q1{"Single team or shared multi-team cluster?"}
    Q1 -->|"Single team / trusted cluster"| A1["ruleNamespaceSelector: {} and ruleSelector: {}"]
    Q1 -->|"Shared multi-team cluster"| Q2{"Should every namespace opt in?"}
    Q2 -->|"Yes (recommended)"| A2["Label namespaces plus matchLabels on ruleNamespaceSelector and ruleSelector"]
    Q2 -->|"Only platform namespace"| A3["Omit ruleNamespaceSelector (or match kubernetes.io/metadata.name)"]
    A2 --> A4["Add enforcedNamespaceLabel: namespace"]
```

### Example: Standalone Prometheus CRD Manifests

If you manage the `Prometheus` custom resource directly (without `kube-prometheus-stack`), set both fields explicitly. To select every `PrometheusRule` across all watched namespaces:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: main
  namespace: monitoring
spec:
  serviceAccountName: prometheus
  ruleNamespaceSelector: {}
  ruleSelector: {}
```

For multi-team clusters, an explicit opt-in label on both namespaces and rules prevents stray test manifests from paging production on-call:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: main
  namespace: monitoring
spec:
  serviceAccountName: prometheus
  ruleNamespaceSelector:
    matchLabels:
      monitoring.example.com/rules: "enabled"
  ruleSelector:
    matchLabels:
      prometheus-rule: "enabled"
```

Label the application namespace and create a matching `PrometheusRule` inside it:

```bash
kubectl label namespace payments monitoring.example.com/rules=enabled
```

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: payments-api-alerts
  namespace: payments
  labels:
    prometheus-rule: "enabled"
spec:
  groups:
    - name: payments.rules
      interval: 30s
      rules:
        - alert: PaymentsHighErrorRate
          expr: |
            sum(rate(http_requests_total{app="payments",status=~"5.."}[5m]))
            /
            sum(rate(http_requests_total{app="payments"}[5m])) > 0.05
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Payments API 5xx error rate exceeds 5%"
```

If you run `Prometheus` in Agent mode (`kind: PrometheusAgent` or `prometheus.agentMode: true` in Helm), rule evaluation is not supported at all; Prometheus Agent only scrapes and remote-writes samples.

## The kube-prometheus-stack Helm Trap: ruleSelectorNilUsesHelmValues

Most cross-namespace `PrometheusRule` failures happen when teams deploy Prometheus Operator via the `prometheus-community/kube-prometheus-stack` Helm chart. Even though `values.yaml` in chart `94.4.1` ships with `ruleNamespaceSelector: {}` and `ruleSelector: {}`, it also sets `ruleSelectorNilUsesHelmValues: true` by default.

Look at lines 288-303 of [`templates/prometheus/prometheus.yaml`](https://github.com/prometheus-community/helm-charts/blob/kube-prometheus-stack-94.4.1/charts/kube-prometheus-stack/templates/prometheus/prometheus.yaml) in chart `94.4.1`:

```yaml
{{- if .Values.prometheus.prometheusSpec.ruleNamespaceSelector }}
  ruleNamespaceSelector:
{{ tpl (toYaml .Values.prometheus.prometheusSpec.ruleNamespaceSelector | indent 4) . }}
{{ else }}
  ruleNamespaceSelector: {}
{{- end }}
{{- if .Values.prometheus.prometheusSpec.ruleSelector }}
  ruleSelector:
{{ tpl (toYaml .Values.prometheus.prometheusSpec.ruleSelector | indent 4) . }}
{{- else if .Values.prometheus.prometheusSpec.ruleSelectorNilUsesHelmValues }}
  ruleSelector:
    matchLabels:
      release: {{ $.Release.Name | quote }}
{{ else if not (kindIs "invalid" .Values.prometheus.prometheusSpec.ruleSelector) }}
  ruleSelector: {}
{{- end }}
```

In Go templates, an empty map `{}` evaluates as falsy. So when you leave `ruleSelector: {}` and `ruleSelectorNilUsesHelmValues: true`, the `if` branch is skipped and the chart falls into `else if .Values.prometheus.prometheusSpec.ruleSelectorNilUsesHelmValues`. Every `PrometheusRule` without `release: <helm-release-name>` is silently ignored, no matter which namespace it lives in. (This is the same chart pattern covered for ServiceMonitors in [Nil vs Empty ServiceMonitor Selectors in kube-prometheus-stack](https://oneuptime.com/blog/post/2026-08-27-nil-empty-servicemonitor-selectors-kube-prometheus-stack/view).)

You can verify what the chart actually renders offline before touching a cluster. Using `KUBECONFIG=/dev/null` with `kube-prometheus-stack` `94.4.1`:

```bash
KUBECONFIG=/dev/null helm template monitoring prometheus-community/kube-prometheus-stack \
  --version 94.4.1 \
  --namespace monitoring \
  --show-only templates/prometheus/prometheus.yaml \
  | grep -A 3 'ruleNamespaceSelector'
```

Default rendered output:

```text
  ruleNamespaceSelector: {}
  ruleSelector:
    matchLabels:
      release: "monitoring"
```

Notice that `ruleNamespaceSelector` was already `{}` (all namespaces), while `ruleSelector` was silently narrowed to `release: "monitoring"`.

### Selecting All Rules Across All Namespaces in Helm

Set `ruleSelectorNilUsesHelmValues: false` while keeping `ruleSelector: {}`:

```yaml
# values-all-rules.yaml
prometheus:
  prometheusSpec:
    ruleNamespaceSelector: {}
    ruleSelectorNilUsesHelmValues: false
    ruleSelector: {}
```

Rendered output verified with `KUBECONFIG=/dev/null helm template ... -f values-all-rules.yaml`:

```text
  ruleNamespaceSelector: {}
  ruleSelector: {}
```

Watch out for two subtle chart behaviors verified in `94.4.1`:

1. **`ruleSelector: null` with `ruleSelectorNilUsesHelmValues: false` omits `ruleSelector` completely.** In Helm/Sprig, `kindIs "invalid"` is true for `null`, so the template emits no `ruleSelector` key at all. Prometheus Operator treats that omitted field as `nil` and loads **zero** rules.
2. **`ruleNamespaceSelector: null` still renders `ruleNamespaceSelector: {}`.** Because the template's `else` branch unconditionally writes `ruleNamespaceSelector: {}`, you cannot get same-namespace-only discovery by setting `ruleNamespaceSelector: null` in `values.yaml`. To restrict discovery to the `monitoring` namespace in `kube-prometheus-stack`, match Kubernetes's built-in namespace label explicitly:

```yaml
prometheus:
  prometheusSpec:
    ruleNamespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: monitoring
```

### Selecting Opt-In Namespaces and Labeled Rules in Helm

For production clusters, define explicit labels on both selectors:

```yaml
# values-scoped.yaml
prometheus:
  prometheusSpec:
    ruleNamespaceSelector:
      matchLabels:
        monitoring.example.com/rules: "enabled"
    ruleSelectorNilUsesHelmValues: false
    ruleSelector:
      matchLabels:
        prometheus-rule: "enabled"
```

Rendered output verified with `helm template`:

```text
  ruleNamespaceSelector:
    matchLabels:
      monitoring.example.com/rules: enabled
  ruleSelector:
    matchLabels:
      prometheus-rule: enabled
```

If you keep `kube-prometheus-stack`'s bundled cluster rules enabled, remember to add `prometheus-rule: "enabled"` under `defaultRules.labels` (which attaches metadata labels to the chart's `PrometheusRule` resources, as distinct from `defaultRules.additionalRuleLabels` which labels alerts inside rules) and label the `monitoring` namespace with `monitoring.example.com/rules=enabled`, or your built-in cluster alerts will stop matching.

## Multi-Tenant Safety: enforcedNamespaceLabel and excludedFromEnforcement

Allowing application namespaces to author `PrometheusRule` objects creates a subtle isolation risk: by default, a rule in namespace `payments` can query metrics from `auth` or `kube-system`, or attach `labels: { namespace: "kube-system" }` to spoof another team's alerts.

Prometheus Operator addresses this with `spec.enforcedNamespaceLabel` (typically set to `"namespace"`). In [`pkg/namespacelabeler/labeler.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/namespacelabeler/labeler.go), `EnforceNamespaceLabel` performs two mutations on every non-excluded `PrometheusRule`:

1. **Forces the output label.** It sets `rule.Labels[enforcedNamespaceLabel] = promRule.Namespace` on every recording and alerting rule.
2. **Rewrites every PromQL vector selector.** Using `prom-label-proxy`'s `injectproxy.NewPromQLEnforcer`, it injects `namespace="<promRule.Namespace>"` into every metric selector inside `expr`. For example, `rate(http_requests_total{app="payments"}[5m])` in namespace `payments` is rewritten to `rate(http_requests_total{app="payments",namespace="payments"}[5m])`.

Cluster-wide platform rules (such as node exporter, etcd, or cross-namespace SLO alerts) will break if restricted to a single namespace. Exempt them using `spec.excludedFromEnforcement`, which replaces the deprecated `spec.prometheusRulesExcludedFromEnforce` field ([`pkg/apis/monitoring/v1/prometheus_types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/prometheus_types.go) and [`pkg/apis/monitoring/v1/types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/types.go)):

```yaml
prometheus:
  prometheusSpec:
    ruleNamespaceSelector:
      matchLabels:
        monitoring.example.com/rules: "enabled"
    ruleSelectorNilUsesHelmValues: false
    ruleSelector:
      matchLabels:
        prometheus-rule: "enabled"
    enforcedNamespaceLabel: "namespace"
    excludedFromEnforcement:
      - group: monitoring.coreos.com
        resource: prometheusrules
        namespace: platform-alerts
        name: cluster-slo-rules
```

Omit `name` in an `excludedFromEnforcement` entry if you want to exempt every `PrometheusRule` inside a trusted platform namespace. When `enforcedNamespaceLabel` is set in `kube-prometheus-stack` `94.4.1`, the chart automatically populates `excludedFromEnforcement` with all of its built-in default rules and appends your custom entries at the end (verified via `helm template`).

One sharp edge in `v0.95.2`: in `pkg/operator/rules.go`, `EnforceNamespaceLabel` runs before `ValidateRule` and returns an error if `parser.NewParser(parser.Options{}).ParseExpr(expr)` fails (for example, on invalid syntax or experimental PromQL syntax not enabled in the labeler's default parser options). On error, `Select` hits `continue` without logging a warning, emitting an `InvalidConfiguration` event, or counting the rule under `rejected`. Always validate tenant rules with `promtool check rules` in CI when `enforcedNamespaceLabel` is active.

## RBAC and Operator Namespace Flags (ClusterRole vs Role)

Selectors on the `Prometheus` CRD only filter resources that the Prometheus Operator's informers can actually see. Two operator-level controls sit upstream of `ruleNamespaceSelector`:

1. **Operator CLI namespace flags** ([`cmd/operator/main.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/operator/main.go)):
   - `--namespaces=monitoring,payments,checkout` (in Helm: `prometheusOperator.namespaces.releaseNamespace: true` plus `additional: [...]`) restricts the operator's `PrometheusRule` and namespace informers to that allow list. A `PrometheusRule` in `billing` will never be discovered even with `ruleNamespaceSelector: {}`.
   - `--deny-namespaces=kube-system` excludes listed namespaces (mutually exclusive with `--namespaces`).
   - `--prometheus-instance-namespaces=monitoring` scopes where `Prometheus` CRs live without restricting where `PrometheusRule` CRs are watched.
2. **Operator ServiceAccount RBAC** ([`Documentation/platform/rbac.md`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/Documentation/platform/rbac.md) and [`pkg/listwatch/listwatch.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/listwatch/listwatch.go)):
   - **Cluster-wide discovery (default, no `--namespaces`):** The operator runs a `SelfSubjectAccessReview` on startup checking cluster-scoped `list` and `watch` on `namespaces`. If missing, startup aborts with `missing list/watch permissions on the 'namespaces' resource`. It also needs cluster-wide `get`, `list`, `watch` on `monitoring.coreos.com/prometheusrules`.
   - **Allow-listed namespaces (`--namespaces=...`):** If the operator lacks cluster-scoped `list`/`watch` on `namespaces`, it checks `get` on each named namespace (`resourceNames`) and falls back to a 15-second `pollBasedListerWatcher`. Without `get` on those namespaces, the operator logs a degraded-functionality warning and cannot read namespace labels for `ruleNamespaceSelector`. For `prometheusrules`, you can use per-namespace `Role` and `RoleBinding` objects in each allowed namespace instead of a `ClusterRole`.

| Resource | API Group | Verbs | Cluster-Wide Mode | Scoped `--namespaces` Mode | Purpose |
| --- | --- | --- | --- | --- | --- |
| `namespaces` | `""` (core) | `get`, `list`, `watch` | `ClusterRole` (required) | `ClusterRole` with `get` on `resourceNames` (or `list`/`watch`) | Reads namespace names and labels for `ruleNamespaceSelector` |
| `prometheusrules` | `monitoring.coreos.com` | `get`, `list`, `watch` | `ClusterRole` | Per-namespace `Role` + `RoleBinding` | Watches `PrometheusRule` objects in target namespaces |
| `prometheusrules/status` | `monitoring.coreos.com` | `create`, `update`, `patch`, `delete` | `ClusterRole` (when status gate enabled) | Per-namespace `Role` (when status gate enabled) | Writes `status.bindings` when `--feature-gates=StatusForConfigurationResources=true` |
| `configmaps` | `""` (core) | `get`, `list`, `watch`, `create`, `update`, `delete` | `ClusterRole` (or Prometheus-ns `Role` when `--prometheus-instance-namespaces` is set) | `Role` in each `--namespaces` entry, or only in `--prometheus-instance-namespaces` (unless `--watch-referenced-objects-in-all-namespaces=true`) | Creates and syncs `prometheus-<name>-rulefiles-*` ConfigMaps |
| `events` | `events.k8s.io` | `create`, `patch` | `ClusterRole` (optional; startup checks cluster-wide access) | `ClusterRole` (optional; without cluster-wide access, Event emission is disabled) | Emits `InvalidConfiguration` warnings on rejected rules |

Below is the minimal cluster-scoped RBAC subset required for cross-namespace `PrometheusRule` discovery, in addition to the operator's `configmaps` and workload permissions (the `kube-prometheus-stack` chart creates a full `ClusterRole` automatically when `global.rbac.create: true`):

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus-operator-rules-reader
rules:
  - apiGroups: [""]
    resources: ["namespaces"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["monitoring.coreos.com"]
    resources: ["prometheusrules"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["monitoring.coreos.com"]
    resources: ["prometheusrules/status"]
    verbs: ["create", "update", "patch", "delete"]
  - apiGroups: ["events.k8s.io"]
    resources: ["events"]
    verbs: ["create", "patch"]
```

For locked-down clusters where cluster-wide `list` on `namespaces` is forbidden, pass `--namespaces=monitoring,payments,checkout` along with `--prometheus-instance-namespaces=monitoring` to the operator (otherwise `Prometheus`, `StatefulSet`, `Secret`, and `ConfigMap` informers and RBAC checks default to every namespace in `--namespaces`), bind a per-namespace `Role` granting `prometheusrules` read access in each of those namespaces, and grant a minimal `ClusterRole` with `verbs: ["get"]` on `namespaces` restricted to `resourceNames: ["monitoring", "payments", "checkout"]`. Note that `cmd/operator/main.go` checks `events.k8s.io/events` (`create`, `patch`) cluster-wide at startup; if you omit that from the `ClusterRole`, the operator still runs and logs rejected rules, but skips writing Kubernetes Event objects.

## Troubleshooting Missing Cross-Namespace Rules

When a `PrometheusRule` exists in another namespace but never shows up in Prometheus, trace it in order from the live `Prometheus` spec down to the loaded rule file:

```mermaid
flowchart TD
    S1["1. Inspect live Prometheus spec selectors"] --> S2{"Selectors match namespace and rule labels?"}
    S2 -->|"No"| F1["Fix ruleNamespaceSelector, ruleSelector, or ruleSelectorNilUsesHelmValues"]
    S2 -->|"Yes"| S3["2. Check operator flags (--namespaces / --deny-namespaces) and RBAC"]
    S3 -->|"Blocked"| F2["Add namespace to allow list and grant ClusterRole or Role"]
    S3 -->|"Allowed"| S4["3. Check Prometheus status.conditions, events, and operator logs"]
    S4 -->|"InvalidConfiguration or parse error"| F3["Fix PromQL or excludedFromEnforcement"]
    S4 -->|"Clean"| S5["4. Check prometheus-NAME-rulefiles-0 ConfigMap and /api/v1/rules"]
```

Run these diagnostic checks against your cluster (these commands inspect live state and were not executed against a live cluster while authoring this guide):

### 1. Inspect the Live Prometheus CRD Spec and Status

Always check the live `Prometheus` object rather than your Helm values file:

```bash
kubectl -n monitoring get prometheus monitoring-kube-prometheus-prometheus -o jsonpath='
ruleNamespaceSelector: {.spec.ruleNamespaceSelector}
ruleSelector: {.spec.ruleSelector}
enforcedNamespaceLabel: {.spec.enforcedNamespaceLabel}
conditions: {.status.conditions}
'
```

In `status.conditions`, check `type: Reconciled` and `type: Available`:

- If `Reconciled` is `False`, read `reason` and `message` to see the exact reconciliation error.
- If `Reconciled` is `True` with `reason: NoSelectedResources`, Prometheus selected **zero** configuration resources across all five CRDs (`ServiceMonitor`, `PodMonitor`, `Probe`, `ScrapeConfig`, and `PrometheusRule`). Note that if at least one `ServiceMonitor` is selected, `NoSelectedResources` will **not** appear even when zero `PrometheusRule` objects matched ([`pkg/prometheus/server/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/operator.go)).

### 2. Check Operator Metrics, Events, and Logs

Prometheus Operator exposes two direct gauges for rule selection ([`pkg/operator/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/operator.go) and [`pkg/prometheus/server/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/operator.go)):

```text
prometheus_operator_managed_resources{controller="prometheus",resource="PrometheusRule",state="selected"}
prometheus_operator_managed_resources{controller="prometheus",resource="PrometheusRule",state="rejected"}
```

If `selected` does not increase when you create a rule, the rule never passed namespace/label filtering or operator `--namespaces` scope. If `rejected` increases, inspect Kubernetes events on the rule and the operator logs:

```bash
kubectl -n payments describe prometheusrule payments-api-alerts
kubectl -n monitoring logs deploy/monitoring-kube-prometheus-operator | grep -iE 'skipping prometheusrule|invalid rule|missing .*permission'
```

On Prometheus Operator `v0.95.2`, you can also opt into the `--feature-gates=StatusForConfigurationResources=true` flag (disabled by default in [`pkg/operator/config.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config.go) and [`pkg/operator/feature_gates.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/feature_gates.go); requires `prometheusrules/status` RBAC). When enabled, the operator writes `status.bindings` directly onto each selected `PrometheusRule` showing which `Prometheus` resource bound it and whether its `Accepted` condition is `True` or `False`.

### 3. Verify Operator Watch Flags, RBAC, and Generated ConfigMaps

Confirm the operator is not restricted by `--namespaces` or `--deny-namespaces`, and check ServiceAccount permissions with `kubectl auth can-i`:

```bash
kubectl -n monitoring get deploy monitoring-kube-prometheus-operator -o jsonpath='{.spec.template.spec.containers[0].args}{"\n"}'

kubectl auth can-i list namespaces \
  --as=system:serviceaccount:monitoring:monitoring-kube-prometheus-operator

kubectl auth can-i list prometheusrules.monitoring.coreos.com -n payments \
  --as=system:serviceaccount:monitoring:monitoring-kube-prometheus-operator
```

Finally, verify that the operator serialized your rule into the rule ConfigMap inside the `monitoring` namespace, and confirm Prometheus loaded it:

```bash
kubectl -n monitoring get configmap -l prometheus-name=monitoring-kube-prometheus-prometheus -o name
kubectl -n monitoring get configmap prometheus-monitoring-kube-prometheus-prometheus-rulefiles-0 \
  -o jsonpath='{range $k, $v := .data}{$k}{"\n"}{end}' | grep '^payments-'
```

If the `payments-<rule-name>-<uid>.yaml` key appears in the ConfigMap, check the `config-reloader` sidecar logs (`kubectl -n monitoring logs prometheus-...-0 -c config-reloader`) and query `GET /api/v1/rules` on Prometheus to confirm reload succeeded.

## Routing Cross-Namespace Alerts to OneUptime

Once Prometheus Operator discovers `PrometheusRule` resources across application namespaces and evaluates them (with `enforcedNamespaceLabel: "namespace"` keeping tenant alerts cleanly tagged with their owning namespace), firing alerts flow to Alertmanager.

To turn those cross-namespace alerts into actionable incidents and on-call pages, point Alertmanager's `webhook_configs` receiver at a **OneUptime Incoming Request** monitor ([OneUptime Prometheus Alertmanager integration docs](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager)):

```yaml
route:
  receiver: oneuptime
  group_by: ["alertname", "namespace", "instance"]

receivers:
  - name: oneuptime
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/<secret-key>"
        send_resolved: true
```

In the OneUptime Incoming Request monitor criteria, group incidents by `requestBody.alerts[*].fingerprint` with recovery signaled when `requestBody.alerts[*].status` equals `resolved`. Leaving `send_resolved: true` ensures OneUptime opens one incident per firing alert across every namespace, includes `{{requestBody.commonLabels.namespace}}` in incident details, pages the right on-call policy, and resolves the incident automatically when the alert clears.

## Summary

To make Prometheus Operator select `PrometheusRule` resources across namespaces reliably:

1. Check the live `Prometheus` CRD for both `spec.ruleNamespaceSelector` (must be `{}` or a namespace label selector, never `null`) and `spec.ruleSelector` (must be `{}` or a matching label selector, never `null`).
2. In `kube-prometheus-stack` (`94.4.1`), explicitly set `ruleSelectorNilUsesHelmValues: false` (or label rules with `release: <release-name>`) and verify the rendered manifest with `helm template`.
3. Enable `enforcedNamespaceLabel: "namespace"` on shared clusters and list cluster-wide platform rules under `excludedFromEnforcement`.
4. Confirm the operator's `--namespaces`/`--deny-namespaces` flags and `ClusterRole`/`Role` permissions cover `namespaces` and `prometheusrules`.

*Verification note: Selector templating, default Helm behavior, `enforcedNamespaceLabel` exclusions, and operator namespace flags were verified locally via `helm template` against `kube-prometheus-stack` `94.4.1` with `KUBECONFIG=/dev/null`. Controller reconciliation, `SelectNamespacesFromCache`, `EnforceNamespaceLabel`, RBAC checks, and status conditions were verified directly against Prometheus Operator `v0.95.2` source code; `kubectl` cluster commands were not applied to a live Kubernetes cluster.*
