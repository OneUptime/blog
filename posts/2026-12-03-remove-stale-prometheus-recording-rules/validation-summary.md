# Validation Summary: How to Remove Stale Recording Rules After Deleting a PrometheusRule

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus `v3.16.0` (Rule Manager, staleness markers, HTTP Query API, TSDB Admin API)
- Prometheus Operator `v0.95.2` (`Prometheus` and `PrometheusRule` CRDs, `PrometheusRuleSyncer`, `prometheus-config-reloader`)
- Thanos `v0.42.5` (`pkg/reloader` metrics used by `prometheus-config-reloader`)
- Kubernetes (ConfigMap projected volumes, `KubeletConfiguration`, `kubectl`)
- OneUptime (Prometheus Alertmanager webhook integration)

## Sources Consulted
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/rules.go - Verified `selectPrometheusRules`, `createOrUpdateRuleConfigMaps`, `AppendConfigMapNames(..., 3)`, `prometheus-name` label, and `PrometheusRuleKind` metrics registration.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go - Verified `MaxConfigMapDataSize` (`0.5 * corev1.MaxSecretSize` = 512 KiB), `ValidateRule` (`rulefmt.Parse`), `<namespace>-<name>-<uid>.yaml` key naming, and `PrometheusRuleSyncer.Sync` create/update-before-delete sharding and empty `-rulefiles-0` retention.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/statefulset.go - Verified optional rule ConfigMap volume mounts under `/etc/prometheus/rules/`, `spec.enableAdminAPI` -> `--web.enable-admin-api`, `spec.query.lookbackDelta` -> `--query.lookback-delta`, and retention argument/config handling.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/operator.go and https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/operator.go - Verified `Operator.sync()` ordering (`spec.paused`, `CheckStorageClass`, `getSelectedConfigResources`, `createOrUpdateRuleConfigMaps`) and operator metrics (`prometheus_operator_syncs{controller="prometheus",status="failed"}`, `prometheus_operator_managed_resources{controller="prometheus",resource="PrometheusRule"}`).
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/common.go, https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go, https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config_reloader.go, and https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/prober.go - Verified `DefaultRetention` (`24h` when `retention`, `retentionSize`, and `retentionPercentage` are unset), `RulesDir` (`/etc/prometheus/rules`), `config-reloader` container name and metrics port `8080`, `ProcessSignal` reload strategy, and `busybox` `wget` support.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/prometheus-config-reloader/main.go and https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/prometheus-config-reloader/Dockerfile - Verified `--watched-dir`, `--delay-interval` (`1s`), `--retry-interval` (`5s`), `--watch-interval` (`3m`), default `--reload-url` (`http://127.0.0.1:9090/-/reload`), and busybox base image.
- https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/prometheus_types.go and https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/prometheusrule_types.go - Verified CRD printcolumns (`Reconciled`, `Paused` with `priority=1`), `EnableAdminAPI` warning comment, `QuerySpec.LookbackDelta`, `ReloadStrategy`, retention fields, and `PrometheusRule` schema.
- https://github.com/thanos-io/thanos/blob/v0.42.5/pkg/reloader/reloader.go - Verified `reloader_last_reload_successful` and `reloader_reloads_failed_total` metric names (pinned by Prometheus Operator `v0.95.2` `go.mod`).
- https://github.com/prometheus/prometheus/blob/v3.16.0/rules/manager.go and https://github.com/prometheus/prometheus/blob/v3.16.0/rules/group.go - Verified `Manager.Update()` rollback on load errors (`manager.go:286`), `markStale = true` and `2 * g.interval` goroutine before `cleanupStaleSeries(ctx, now)`, `Group.CopyState()` moving deleted rules to `g.staleSeries` for next-tick (`1 * g.interval`) cleanup, and `Manager.Stop()` cancelling pending staleness goroutines without marking stale.
- https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/prometheus/main.go, https://github.com/prometheus/prometheus/blob/v3.16.0/web/web.go, and https://github.com/prometheus/prometheus/blob/v3.16.0/web/api/v1/api.go - Verified reload error messages/line numbers (`main.go:1442`, `main.go:1772`, `web.go:970`), defaults (`--query.lookback-delta` `5m`, `defaultRetentionString` `15d`, `storage.tsdb.min-block-duration` `2h`), `prometheus_config_last_reload_successful`, `/api/v1/rules?type=record` JSON shape, `POST /api/v1/query`, `"admin APIs disabled"` (`errorUnavailable`), and HTTP `204 No Content` responses for `delete_series` and `clean_tombstones`.
- https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/, https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness, and https://prometheus.io/docs/prometheus/latest/querying/api/#tsdb-admin-apis (including `#delete-series`) - Verified anchors, well-formatted reload requirement, staleness/lookback-delta behavior, and TSDB admin API metadata caveat.
- https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically and https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/ - Verified anchor, automatic ConfigMap projection delay, `subPath` caveat, and `KubeletConfiguration.syncFrequency` default (`1m`).
- https://oneuptime.com/docs/en/integrations/prometheus-alertmanager - Verified Prometheus Alertmanager webhook setup (`send_resolved: true`, Incoming Request Monitor, Auto Resolve Incident).

## Issues Found
No technical issues found.

## Review Notes
- All 15 unique external and internal URLs (including fragment anchors and both sibling OneUptime blog post links) returned HTTP 200 and point to valid destinations; all internal blog links already use absolute `https://oneuptime.com/blog/post/<slug>/view` URLs.
- Formatting checks passed with zero issues: no em dashes, all 17 fenced code blocks have valid language tags and are properly closed, heading hierarchy (`#` through `####`) is valid, no disallowed generic tags (`<S>`/`<B>`/`<I>`/`<U>`), all 3 Mermaid diagrams use valid syntax with properly quoted labels, and both Kubernetes YAML manifests parse cleanly against their CRD schemas.
- `README.md` required no edits.
