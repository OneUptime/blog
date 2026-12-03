# Validation Summary: How to Make Prometheus Operator Select PrometheusRule Across Namespaces

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus Operator (`v0.95.2`)
- `kube-prometheus-stack` Helm Chart (`94.4.1`)
- Kubernetes (`Prometheus`, `PrometheusRule`, `ConfigMap`, RBAC `ClusterRole`/`Role`, `SelfSubjectAccessReview`)
- PromQL & `prom-label-proxy` (`injectproxy.NewPromQLEnforcer`)
- Prometheus Alertmanager & OneUptime Incoming Request Monitor

## Sources Consulted
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/rules.go - Verified `selectPrometheusRules`, `SelectNamespacesFromCache`, `PrometheusRuleSyncer`, and `AppendConfigMapNames(configMapNames, 3)`.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go - Verified `<namespace>-<name>-<uid>.yaml` keys, `MaxConfigMapDataSize` (0.5 * `corev1.MaxSecretSize` = 512 KiB), `ValidateRule`, `InvalidConfiguration` events, `skipping prometheusrule` / `invalid rule` logs, and silent `continue` when `EnforceNamespaceLabel` returns an error.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/operator.go - Verified `SelectNamespacesFromCache` `nil` handling and `prometheus_operator_managed_resources` metric definition (`resource`, `state`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/operator.go - Verified `controller="prometheus"` metric label wrapping, `selectedConfigResources.Len()`, `NoSelectedResources` condition behavior, `StatusForConfigurationResources` binding sync, and informer namespace allow lists (`promInfs`, `ruleInfs`, `cmapInfs`, `secrInfs`, `ssetInfs`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/status.go - Verified `NoSelectedResourcesReason = "NoSelectedResources"`.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go - Verified `appendRuleFiles` omits `rule_files` when `ruleSelector == nil` and writes `/etc/prometheus/rules/<cm>/*.yaml` globs otherwise.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/common.go - Verified `RulesDir = "/etc/prometheus/rules"`, `LabelPrometheusName = "prometheus-name"`, and `config-reloader` sidecar container name.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/statefulset.go - Verified optional (`Optional: true`) rule ConfigMap volume mounts under `/etc/prometheus/rules/<name>`.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/prometheus_types.go - Verified `ruleNamespaceSelector`, `ruleSelector`, `enforcedNamespaceLabel`, `excludedFromEnforcement`, and deprecated `prometheusRulesExcludedFromEnforce` field definitions.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/types.go - Verified `ObjectReference` (including optional `name`), `PrometheusRuleExcludeConfig`, and `ConfigResourceStatus` (`bindings` and `Accepted` condition).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/namespacelabeler/labeler.go - Verified `EnforceNamespaceLabel`, `parser.NewParser(parser.Options{}).ParseExpr(expr)`, `injectproxy.NewPromQLEnforcer`, and `IsExcluded`.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/operator/main.go - Verified CLI namespace flags (`--namespaces`, `--deny-namespaces`, `--prometheus-instance-namespaces`, `--watch-referenced-objects-in-all-namespaces`), startup `SelfSubjectAccessReview` checks (`events.k8s.io/events`, `prometheuses`, status subresources), and log patterns.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config.go - Verified `Namespaces.Finalize` defaults `PrometheusAllowList` to `AllowList` when `--prometheus-instance-namespaces` is omitted, mutual exclusivity of allow/deny lists, and default `StatusForConfigurationResources` gate (`false`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/feature_gates.go - Verified `StatusForConfigurationResources` feature gate name.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/listwatch/listwatch.go - Verified cluster-scoped `namespaces` `list`/`watch` check, error text `missing list/watch permissions on the 'namespaces' resource`, per-namespace `get` check, and 15-second `pollBasedListerWatcher` fallback.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/Documentation/platform/rbac.md - Verified upstream operator `ClusterRole` rules for `namespaces`, `prometheusrules`, `prometheusrules/status`, `configmaps`, and `events`.
- https://github.com/prometheus-community/helm-charts/blob/kube-prometheus-stack-94.4.1/charts/kube-prometheus-stack/templates/prometheus/prometheus.yaml - Verified lines 288-303 selector templating, `agentMode` guards, and automatic `excludedFromEnforcement` population.
- https://github.com/prometheus-community/helm-charts/blob/kube-prometheus-stack-94.4.1/charts/kube-prometheus-stack/values.yaml - Verified chart `94.4.1` defaults (`appVersion: v0.95.2`, `ruleSelectorNilUsesHelmValues: true`, `defaultRules.labels`, `defaultRules.additionalRuleLabels`, `prometheusOperator.namespaces`, `global.rbac.create`).
- https://oneuptime.com/docs/en/integrations/prometheus-alertmanager - Verified Alertmanager `webhook_configs` URL format (`https://oneuptime.com/heartbeat/<secret-key>`), `send_resolved: true`, `requestBody.alerts[*].fingerprint`, `requestBody.alerts[*].status` (`resolved`), and `{{requestBody.commonLabels.namespace}}`.
- https://oneuptime.com/blog/post/2026-08-27-nil-empty-servicemonitor-selectors-kube-prometheus-stack/view - Verified HTTP 200 and matching article title.

## Issues Found
- **Incomplete source citation for `excludedFromEnforcement` / `prometheusRulesExcludedFromEnforce` (README.md line 260):** The post linked only `pkg/apis/monitoring/v1/types.go`, which defines the `ObjectReference` and `PrometheusRuleExcludeConfig` structs, while the `spec.excludedFromEnforcement` and deprecated `spec.prometheusRulesExcludedFromEnforce` fields themselves are defined in `pkg/apis/monitoring/v1/prometheus_types.go`. Fixed by citing both `pkg/apis/monitoring/v1/prometheus_types.go` and `pkg/apis/monitoring/v1/types.go`.
- **Imprecise `--namespaces` scoping for `configmaps` and workload RBAC in locked-down mode (README.md lines 301 and 326):** In `pkg/operator/config.go` (`Namespaces.Finalize`), `PrometheusAllowList` defaults to `AllowList` (`--namespaces`) when `--prometheus-instance-namespaces` is omitted, causing `cmd/operator/main.go` (`checkPrerequisites` for `prometheuses`) and `pkg/prometheus/server/operator.go` (`promInfs`, `cmapInfs`, `secrInfs`, `ssetInfs`) to require RBAC in every namespace listed in `--namespaces`, not just the Prometheus namespace. Updated the `configmaps` table row and the locked-down cluster guidance to note that `--prometheus-instance-namespaces=monitoring` should be passed alongside `--namespaces=monitoring,payments,checkout` to confine Prometheus workload, Secret, and ConfigMap informers and RBAC checks to `monitoring`.

## Review Notes
- Reproduced all Helm template renders offline with `KUBECONFIG=/dev/null` against `kube-prometheus-stack` `94.4.1` (`Chart.yaml` confirms `appVersion: v0.95.2`): default `ruleSelector` rewrite, `ruleSelectorNilUsesHelmValues: false`, `ruleSelector: null` omission, `ruleNamespaceSelector: null` fallback to `{}`, `kubernetes.io/metadata.name` own-namespace selector, scoped label selectors, `enforcedNamespaceLabel` + `excludedFromEnforcement`, `defaultRules.labels`, `prometheusOperator.namespaces`, and rendered resource names (`monitoring-kube-prometheus-prometheus`, `monitoring-kube-prometheus-operator`).
- Verified all 20 unique URLs return HTTP 200, all standalone YAML manifests parse cleanly, all three Mermaid diagrams use valid syntax with quoted special-character labels, and formatting meets repository rules (no em dashes, no relative `/blog/post/...` links, all code fences tagged and closed, valid heading hierarchy, front matter unchanged).
- Live `kubectl` commands and Alertmanager webhook delivery were not run against a live Kubernetes cluster (explicitly noted in the article).
