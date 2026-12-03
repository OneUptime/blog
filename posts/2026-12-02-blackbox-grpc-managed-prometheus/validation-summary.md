# Validation Summary: Monitor gRPC Health with Blackbox and Google Managed Prometheus

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- gRPC Health Checking Protocol (`grpc.health.v1.Health/Check`)
- Python gRPC (`grpcio==1.76.0`, `grpcio-health-checking==1.76.0`)
- Prometheus Blackbox Exporter (`v0.29.1`)
- Google Managed Service for Prometheus (`prometheus-engine` `v0.19.4`, `PodMonitoring` `monitoring.googleapis.com/v1`)
- Kubernetes (`Deployment`, `ConfigMap`)
- PromQL & Prometheus Metric Relabeling

## Sources Consulted
- https://grpc.io/docs/guides/health-checking/ - Verified server responsibility for updating service health statuses and `Check` vs `Watch` semantics.
- https://github.com/grpc/grpc-proto/blob/master/grpc/health/v1/health.proto - Verified `HealthCheckRequest`/`HealthCheckResponse`, `ServingStatus` enum (`UNKNOWN`, `SERVING`, `NOT_SERVING`, `SERVICE_UNKNOWN`), empty string for overall server health, `NOT_FOUND` on unknown service for `Check`, and `SERVICE_UNKNOWN` being for `Watch`.
- https://github.com/grpc/grpc/blob/v1.76.0/src/python/grpcio_health_checking/grpc_health/v1/health.py - Verified `HealthServicer`, `.set(service, status)`, default `""` entry, and `Check` returning `grpc.StatusCode.NOT_FOUND` for unknown services.
- https://pypi.org/pypi/grpcio/1.76.0/json and https://pypi.org/pypi/grpcio-health-checking/1.76.0/json - Verified both pinned versions exist on PyPI with `requires_python: >=3.9`.
- https://github.com/grpc/grpc-go/blob/master/codes/codes.go - Verified gRPC numeric status codes (`OK = 0`, `NotFound = 5`, `Unimplemented = 12`).
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/grpc.go - Verified `ProbeGRPC` requires `SERVING` for `probe_success=1`, emits `probe_grpc_status_code`, and initializes/sets all four `probe_grpc_healthcheck_response{serving_status="..."}` gauges; verified TLS (`tls_config`, `server_name`, `ca_file`, `insecure_skip_verify`) handling.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go - Verified `/probe` returns HTTP 200 with Prometheus metrics (`probe_success` 0 or 1) even when probes fail.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go and https://github.com/prometheus/exporter-toolkit/blob/master/web/kingpinflag/flag.go - Verified `--config.file`, `--config.check`, `--web.listen-address`, and default `:9115` port.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go and https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md#grpc_probe - Verified `grpc` probe module fields (`service`, `tls`, `tls_config`) and valid `#grpc_probe` anchor.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/Dockerfile and https://quay.io/api/v1/repository/prometheus/blackbox-exporter/tag/?specificTag=v0.29.1 - Verified `quay.io/prometheus/blackbox-exporter:v0.29.1` image tag exists and uses `ENTRYPOINT ["/bin/blackbox_exporter"]` accepting `args: ["--config.file=/config/blackbox.yml"]`.
- https://docs.cloud.google.com/stackdriver/docs/managed-prometheus/setup-managed - Verified official Google Managed Service for Prometheus managed collection setup guide link.
- https://github.com/GoogleCloudPlatform/prometheus-engine/blob/v0.19.4/doc/api.md#scrapeendpoint - Verified `ScrapeEndpoint` API documentation, `params: map[string][]string`, `timeout`, and `#scrapeendpoint` anchor.
- https://github.com/GoogleCloudPlatform/prometheus-engine/blob/v0.19.4/charts/operator/crds/monitoring.googleapis.com_podmonitorings.yaml - Verified `PodMonitoring` `monitoring.googleapis.com/v1` OpenAPI v3 schema and CEL `x-kubernetes-validations` rules against the example manifest (`port`, `scheme`, `path`, `interval`, `timeout`, `params`, `metricRelabeling`).
- https://github.com/GoogleCloudPlatform/prometheus-engine/blob/v0.19.4/pkg/operator/apis/monitoring/v1/pod_config.go - Verified `PodMonitoring` is namespace-scoped, selects Pods directly without requiring a Service, sets `namespace` to PodMonitoring namespace, `job` to `PodMonitoring.metadata.name`, `instance` to `<pod_name>:<port_name>`, and permits `metricRelabeling` with `action: replace` onto non-protected `probe_target`.
- https://prometheus.io/docs/prometheus/latest/configuration/configuration/#metric_relabel_configs and https://github.com/prometheus/prometheus/blob/main/model/relabel/relabel.go - Verified metric relabeling does not apply to automatically generated `up` series and that `action: replace` without `sourceLabels` uses the fast path to attach a constant label value.

## Issues Found
No technical issues found.

## Review Notes
- All 9 links in the post (including author profile and all 3 fragment anchors `#scrapeendpoint`, `#metric_relabel_configs`, `#grpc_probe`) resolved with HTTP 200 and matched the documented sections.
- All 4 YAML blocks parsed cleanly; `podmonitoring.yaml` satisfied all OpenAPI schema constraints and CEL validation rules in `prometheus-engine` `v0.19.4` `PodMonitoring` CRD.
- Both Python scripts (`server.py` and `check.py`) parsed cleanly and align accurately with `grpcio-health-checking==1.76.0` and Blackbox Exporter `v0.29.1` metric output across all five probe test cases.
- Both Mermaid diagrams (`sequenceDiagram` and `flowchart TD`), PromQL selectors, code fence language tags, heading hierarchy, and formatting checks passed with no issues; no edits to `README.md` were needed.
