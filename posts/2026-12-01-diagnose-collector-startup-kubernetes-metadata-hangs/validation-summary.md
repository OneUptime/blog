# Validation Summary: Diagnose Collector Startup Hangs After Kubernetes Metadata Fails

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- OpenTelemetry Collector core (`otelcol`, `service`, `service/internal/graph`, `service/internal/status`)
- `k8s_attributes` processor (`processor/k8sattributesprocessor`)
- `health_check` extension (`extension/healthcheckextension`)
- `pprof` extension (`extension/pprofextension`)
- `otlp` receiver and `file` exporter
- Kubernetes RBAC, `kubectl` CLI, kubeconfig, and startup/liveness/readiness probes
- Python 3 standard library (`http.server`, `subprocess`, `urllib.request`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector/issues/16309 - Verified open issue filed against v0.164.0 describing the `k8s_attributes` `wait_for_metadata` startup deadlock on `AsyncErrorChannel`.
- https://github.com/open-telemetry/opentelemetry-collector/pull/16335 - Verified open, unmerged fix PR referencing `#16309` to buffer `asyncErrorChannel` and make fatal status sends non-blocking.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/README.md - Verified `wait_for_metadata` (`false` default), `wait_for_metadata_timeout` (`10s` default), configuration schema, and the `#cluster-scoped-rbac` anchor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/processor.go - Verified `(*kubernetesprocessor).Start()` calls `componentstatus.ReportStatus(host, componentstatus.NewFatalErrorEvent(err))` before returning `err` when `kp.kc.Start()` fails.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/factory.go - Verified default config values (`WaitForMetadata: false`, `WaitForMetadataTimeout: 10s`) and canonical component type `k8s_attributes` (`generated_status.go`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/config.go - Verified `extract.metadata`, `filter.namespace`, `pod_association`, and `wait_for_metadata*` fields and validation rules.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/internal/kube/client.go - Verified `WatchClient.Start()` waits up to `waitForMetadataTimeout` via `cache.WaitForCacheSync` when `waitForMetadata` is enabled and skips waiting when disabled.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/k8sconfig/config.go - Verified `auth_type: kubeConfig` and `context` override using `clientcmd.NewDefaultClientConfigLoadingRules()` (honoring `KUBECONFIG`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/internal/graph/host.go - Verified `(*Host).NotifyComponentStatusChange()` synchronously sends `event.Err()` to `host.AsyncErrorChannel` on `StatusFatalError`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/internal/status/status.go - Verified `(*reporter).ReportStatus()` transitions `StatusStarting` to `StatusFatalError` and invokes `onStatusChange` synchronously.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/collector.go - Verified `asyncErrorChannel` is created unbuffered (`make(chan error)`) in `NewCollector()` and only read in `Run()` after `setupConfigurationComponents()` returns.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/service.go - Verified `(*Service).Start()` starts extensions before pipelines and calls `NotifyPipelineReady()` only after `Pipelines.StartAll()` completes.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/internal/graph/graph.go - Verified `(*Graph).StartAll()` starts components in reverse topological order with receivers last, so the OTLP receiver does not start listening while `k8s_attributes` is blocked.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified `otelcol-contrib --version`, `--config`, and `validate` subcommand (`command_validate.go`, `flags.go`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` disables internal metrics without requiring readers.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/README.md - Verified `health_check` legacy default behavior (503 until `Ready()`), `endpoint` configuration, and alpha feature gate `extension.healthcheck.useComponentStatus` disabled by default (`metadata.yaml`, `factory.go`, `healthcheckextension.go`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/pprofextension/README.md - Verified `pprof` extension `endpoint` configuration (`config.go`, `pprofextension.go`) and Go `net/http/pprof` `/debug/pprof/goroutine?debug=2` endpoint.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `file/probe` exporter `path` configuration and default JSON output format.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md - Verified `otlp` receiver `protocols.http.endpoint` configuration (`confighttp/generated_config.go`).
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/ - Verified `kubectl auth can-i` syntax, `--as=system:serviceaccount:<namespace>:<name>`, and impersonation requirement (plus local `kubectl --help` verification with `KUBECONFIG=/dev/null`).
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/ - Verified Kubernetes startup probe budget, container stop/restartPolicy behavior on failure, and delayed liveness/readiness probing until startup succeeds.

## Issues Found
No technical issues found.

## Review Notes
- Every external link and anchor in `README.md` returned HTTP 200 and matched the pinned `v0.166.0` OpenTelemetry Collector / Contrib source files, upstream issue `#16309`, PR `#16335`, and Kubernetes documentation.
- All configuration keys in `kubeconfig.yaml` and `collector.yaml` (`otlp`, `k8s_attributes`, `file/probe`, `health_check`, `pprof`, `service.telemetry.metrics.level: none`) validated cleanly against the `v0.166.0` Go structs and parsed as valid YAML.
- All `kubectl` commands and flags (`--context`, `--request-timeout`, `-n`, `logs -c --timestamps --tail --previous`, `get pod -o jsonpath`, `auth can-i --as`) passed verification against `kubectl` help and Bash syntax checks (`bash -n`).
- The `probe.py` fixture passed Python AST validation and a local loopback test of `DeniedAPI` and `fetch()`; `otelcol-contrib` is not installed in the validation environment, so the end-to-end Collector execution was verified via the pinned `v0.166.0` source code rather than live binary execution.
- Formatting checks confirmed no em dashes, no relative links, valid heading hierarchy, language tags on all 8 fenced code blocks, no unclosed code fences, and valid Mermaid syntax on both diagrams.
