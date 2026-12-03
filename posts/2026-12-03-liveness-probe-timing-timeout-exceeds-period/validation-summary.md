# Validation Summary: How to Measure Liveness Probe Timing When timeoutSeconds Exceeds periodSeconds

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes (`v1.37.3`) Kubelet Prober (`pkg/kubelet/prober`, `pkg/probe/{http,tcp,grpc,exec}`) and API probe defaults/validation
- Go (`1.25.3` / `1.26.11`) `time.Ticker` (`runtime/time.go`) and `net/http` client/server instrumentation
- Prometheus / PromQL (`/metrics/probes`, `prober_probe_total`, `prober_probe_duration_seconds`, default histogram buckets)
- CRI `ExecSync` timeout handling (`k8s.io/cri-client`)
- `kubectl`, `jq`, and OneUptime OpenTelemetry/Prometheus telemetry ingestion

## Sources Consulted
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/.go-version - Verified Kubernetes `v1.37.3` Go toolchain version (`1.26.11`).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/core/validation/validation.go#L3399-L3416 - Verified `validateProbe` only checks non-negative integer fields and positive `terminationGracePeriodSeconds`, without requiring `timeoutSeconds < periodSeconds`.
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/apis/core/v1/defaults.go#L275-L288 - Verified `SetDefaults_Probe` defaults (`timeoutSeconds: 1`, `periodSeconds: 10`, `successThreshold: 1`, `failureThreshold: 3`) and `DefaultTerminationGracePeriodSeconds` (`30`).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober_manager.go#L230-L241 - Verified one goroutine per `(podUID, containerName, probeType)`, `ProberResults` (`BETA`) and `ProberDuration` (`ALPHA`) metric names/labels, and `probeType.String()` (`"Liveness"`) / result label values (`"successful"`, `"failed"`, `"unknown"`).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go#L158-L202 - Verified `worker.run()` ticker loop, `initialDelaySeconds` check (`#L331`), prober error discard (`#L350-L353`), metrics switch omitting `Failure` duration (`#L355-L364`), and `onHold` transition (`#L379-L391`).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/prober.go#L114-L204 - Verified `maxProbeRetries = 3` in `runProbeWithRetries` (`#L139-L150`), `klog` verbosity levels (`V(1)` fail at `#L123`, `V(3)` succeed at `#L114`, `V(4)` probe start messages at `#L157-L204`), and `ContainerUnhealthy` event recording (`#L124`).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go#L2809-L2812 - Verified `livenessManager.Updates()` sync loop trigger on `proberesults.Failure`.
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/http/http.go#L123-L126 - Verified HTTP probe `DisableKeepAlives: true`, `http.Client{Timeout: timeout}`, 10 KB response cap, timeout-to-`probe.Failure` conversion (`nil` error), and body-read error propagation.
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/tcp/tcp.go#L54-L57 - Verified TCP dial timeout conversion to `(probe.Failure, err.Error(), nil)`.
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/grpc/grpc.go#L88-L116 - Verified gRPC dial timeout (`#L88-L90`) and RPC `DeadlineExceeded` (`#L114-L116`) conversion to `(probe.Failure, ..., nil)`.
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/probe/exec/exec.go#L72-L74 - Verified `remote.ErrCommandTimedOut` conversion to `(probe.Failure, err.Error(), nil)` while transport/other errors return non-nil `error`.
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/cri-client/pkg/remote_runtime.go#L702-L705 - Verified CRI `ExecSync` uses `r.timeout + timeout` as gRPC context deadline (with kubelet `RuntimeRequestTimeout` default `2 * time.Minute` in `pkg/kubelet/apis/config/v1beta1/defaults.go`).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/server/server.go#L559-L568 - Verified `/metrics/probes` registration of `ProberResults` and `ProberDuration`.
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/vendor/github.com/prometheus/client_golang/prometheus/histogram.go#L271 - Verified default Prometheus histogram buckets `[0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]` used when `Buckets` is unset.
- https://raw.githubusercontent.com/golang/go/go1.26.11/src/runtime/time.go - Verified Go `time.Ticker` `maybeRunChan` and `unlockAndRun` overdue-tick delivery and `next = t.when + t.period*(1+delay/t.period)` grid advancement (also verified in local Go `1.25.3`).
- https://kubernetes.io/docs/concepts/workloads/pods/probes/#http-probes - Verified `#http-probes` anchor, `kube-probe/<major>.<minor>` default `User-Agent`, and probe-level `terminationGracePeriodSeconds`.
- https://oneuptime.com/docs - Verified OneUptime documentation landing page, OpenTelemetry Collector OTLP ingestion (`/docs/en/telemetry/open-telemetry`), Prometheus `remote_write` compatible endpoint (`/docs/en/telemetry/compatible-endpoints`), and Metrics Monitor alerting (`/docs/en/monitor/metrics-monitor`).
- https://oneuptime.com/blog/post/2026-12-01-how-to-correlate-liveness-probe-timeouts-with-container-cpu-throttling/view - Verified referenced OneUptime blog post exists and returns HTTP 200.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 25 unique URLs in `README.md` return HTTP 200, with zero relative internal blog links, zero em dashes, properly closed and language-tagged code blocks (18 total), valid heading hierarchy, valid YAML snippets (parsed via Ruby `YAML.safe_load`), and valid Mermaid diagrams (3 `flowchart` and 1 `sequenceDiagram`).
- Reproduced the extracted `probe_harness.go` and `healthzHandler` Go snippets locally on `go1.25.3` (`darwin/arm64`) against loopback HTTP servers (`127.0.0.1:0`): all 4 timing regimes (`F * T = 15s` consecutive timeouts, `~1.05s` 3-failure catch-up burst after a timeout + fast HTTP 500s, `0s`-gap back-to-back slow healthy probes snapping back to the grid, and `(F - 1) * P + T = 12s` baseline) and `max_concurrent_probes=1` matched the published results.
- Verified both `jq` queries locally with `jq-1.6` against sample Pod and PodStatus JSON (including default `periodSeconds`/`timeoutSeconds`/`failureThreshold`, restartable `initContainers`, and un-restarted containers with empty `lastState`).
- Live cluster kubelet `/metrics/probes` scraping, Kubernetes `EventRecorder` aggregation, CRI `ExecSync` cleanup overrun, and OneUptime alert evaluation were verified from pinned upstream source code and official documentation rather than against a live cluster.
