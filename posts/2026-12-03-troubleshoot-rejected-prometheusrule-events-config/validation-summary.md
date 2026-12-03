# Validation Summary: Troubleshoot a Rejected PrometheusRule with Kubernetes Events and ConfigMaps

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0) and `promtool`
- Prometheus Operator (v0.95.2) and `admission-webhook` / `prometheus-config-reloader`
- Kubernetes (`PrometheusRule` CRD, Validating/Mutating Admission Webhooks, `events.k8s.io/v1` Events, ConfigMaps, RBAC, `kubectl`)
- Thanos Reloader (`github.com/thanos-io/thanos/pkg/reloader` v0.42.5)
- Prometheus Alertmanager and OneUptime Incoming Request Monitor

## Sources Consulted
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/example/prometheus-operator-crd/monitoring.coreos.com_prometheusrules.yaml - Verified `PrometheusRule` OpenAPI v3 schema checks (duration regexes, `expr` `IntOrString`, `x-kubernetes-list-map-keys: [name]`, and `status.bindings` schema).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/admission/admission.go - Verified `/admission-prometheusrules/validate` and `/admission-prometheusrules/mutate` routes, `ValidateRule` call, HTTP 422 (`StatusReasonInvalid`) `"Rules are not valid"` response with `status.details.causes`, and `prometheus-operator-validated: "true"` annotation patch.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/admission/admissiontypes.go - Verified mutating webhook `Rule` struct covers both `labels` and `annotations` maps.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/Documentation/platform/webhook.md - Verified standalone `quay.io/prometheus-operator/admission-webhook:v0.95.2` deployment args (`--web.enable-tls=true`, `--web.cert-file`, `--web.key-file`) and webhook names (`prometheusrulevalidate.monitoring.coreos.com`, `prometheusrulemutate.monitoring.coreos.com`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/admission-webhook/main.go - Verified `--name-validation-scheme` default (`legacy`) and `--promql-options` default (`""`) plus supported values (`experimental-functions`, `duration-expression-parsing`, `extended-range-selectors`, `binop-fill-modifiers`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/operator/main.go - Verified embedded admission handler hardcodes `model.LegacyValidation` and `parser.Options{}`, startup `SelfSubjectAccessReview` checking `create` and `patch` on `events.k8s.io/events` (`missing permission to emit events`), and startup `update` checks on status subresources when `StatusForConfigurationResources` is enabled (exit code `1`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/validations.go - Verified `ValidationSchemeForPrometheus` switches to `model.UTF8Validation` at `>= 3.0.0`.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go - Verified `MaxConfigMapDataSize` (`0.5 * corev1.MaxSecretSize` = 524288 bytes), `<namespace>-<name>-<uid>.yaml` keys, `EnforceNamespaceLabel` silent `continue`, `generateRulesConfiguration` `INFO`-level `"invalid rule"` logging and generic `errors.New("invalid rule")` return, `WARN` `"skipping prometheusrule"`, `InvalidConfiguration` / `SelectingPrometheusRuleResources` Event format, `sanitizePrometheusRulesSpec` version thresholds and exact `WARN` quoting, and `PrometheusRuleSyncer.Sync` ConfigMap sharding (`<prefix>-rulefiles-<n>`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/namespacelabeler/labeler.go - Verified `EnforceNamespaceLabel` parses PromQL with empty `parser.Options{}`.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/defaults.go - Verified `DefaultPrometheusVersion` is `v3.14.0` and `DefaultThanosVersion` is `v0.42.5`.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/feature_gates.go and https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config.go - Verified `StatusForConfigurationResources` feature gate name, default `false`, `--feature-gates` flag, and `prometheus_operator_feature_gate{name="StatusForConfigurationResources"}` metric.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config_resource.go - Verified `status.bindings` structure (`Accepted`, `InvalidConfiguration`, `observedGeneration`) and `UpdateStatus` / `Patch` runtime status calls.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/rules.go, https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/operator.go, and https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/operator.go - Verified `controller="prometheus"` metric wrapper, `prometheus_operator_managed_resources{controller="prometheus",resource="PrometheusRule",state="selected"|"rejected"}` calculation, `NoSelectedResources` condition logic, `prometheus-controller` Event component, and `prometheus-name` ConfigMap label.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/common.go, https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/statefulset.go, and https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/prometheus-config-reloader/main.go - Verified `/etc/prometheus/rules/prometheus-<name>-rulefiles-<n>` mount paths, `prometheus` and `config-reloader` container names, and reloader interval defaults (`watch-interval` `3m`, `delay-interval` `1s`, `retry-interval` `5s`, `reload-timeout` `30s`).
- https://github.com/thanos-io/thanos/blob/v0.42.5/pkg/reloader/reloader.go - Verified `reloader_last_reload_successful`, `reloader_reloads_total`, and `reloader_reloads_failed_total` metrics (confirmed Thanos `v0.42.5` in Prometheus Operator `v0.95.2` `go.mod`).
- https://github.com/prometheus/prometheus/blob/v3.16.0/rules/manager.go, https://github.com/prometheus/prometheus/blob/v3.16.0/model/rulefmt/rulefmt.go, https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/prometheus/main.go, and https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/main.go - Verified exact reload failure logs and line numbers (`manager.go:286`, `main.go:1772`, `main.go:1442`), `"error loading rules, previous rule set restored"`, `prometheus_config_last_reload_successful`, `prometheus_rule_group_rules` `GroupKey` format, `rulefmt` error formats, `promtool check rules` stdin support, `--enable-feature=promql-experimental-functions`, and `--lint-fatal` exit code `3` with default `--lint="duplicate-rules"`.
- https://oneuptime.com/docs/en/integrations/prometheus-alertmanager - Verified Alertmanager `webhook_configs` snippet (`https://oneuptime.com/heartbeat/<secret-key>`, `send_resolved: true`) and `requestBody.alerts[*].fingerprint` incident grouping guidance.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 27 Markdown links: every GitHub source link and external documentation URL returned HTTP 200, and all 3 internal OneUptime blog links use absolute `https://oneuptime.com/blog/post/<slug>/view` URLs matching existing sibling post slugs and titles.
- Verified formatting compliance: zero em dashes, every fenced code block has a language tag and closes cleanly, valid heading hierarchy, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and valid Mermaid syntax across all three diagrams.
- Validated all embedded YAML and JSON snippets with Ruby's YAML/JSON parsers and locally tested the Python 3 `.spec` extractor script and `jq` filter pipelines (`KUBECONFIG=/dev/null`). Docker daemon was not running during this review pass, so live container execution of `prom/prometheus:v3.16.0` was verified against pinned Prometheus `v3.16.0` source code rather than re-run in Docker; no live Kubernetes cluster was touched.
