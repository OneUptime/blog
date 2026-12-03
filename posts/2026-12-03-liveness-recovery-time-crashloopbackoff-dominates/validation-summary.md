# Validation Summary: How to Measure Liveness Recovery Time When CrashLoopBackOff Dominates

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Kubernetes v1.37.3 (kubelet prober, SyncPod, doBackOff, podWorkers, KubeletConfiguration, Probe API, Events)
- kube-state-metrics v2.20.0
- Prometheus (PromQL, Prometheus Operator `PrometheusRule` `monitoring.coreos.com/v1`)
- Python 3 (stdlib) and `jq`
- Mermaid (`flowchart`, `stateDiagram-v2`, `sequenceDiagram`)
- OneUptime (Kubernetes Agent, Prometheus Alertmanager integration)

## Sources Consulted
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/prober/worker.go - Verified `initialDelaySeconds` check (L331), `startupProbe` gating (L335-L346), `failureThreshold` handling, and `w.onHold = true` (L379-L391).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet.go - Verified `MaxCrashLoopBackOff`, `initialCrashLoopBackOff`, `reducedInitialCrashLoopBackOff`, `reducedMaxCrashLoopBackOff` (L165-L178), `housekeepingPeriod` (2s), `genericPlegRelistPeriod` (1s), `newCrashLoopBackOff` (L353-L369), `HasExpiredFunc` 600s reset override (L1087-L1090), and `handleProbeSync` (L2809-L2812, L2868-L2879).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_manager.go - Verified `minimumGracePeriodInSeconds = 2` (L84), `computePodActions` liveness kill/restart logic (L1447-L1477), `SyncPod` Step 3 kill and Step 9 `startWithInitState` using pre-kill `podStatus` (L1583-L1629, L1620-L1962), and `doBackOff` message formatting and `NewBackoffError` (L2077-L2109).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_container.go - Verified `killContainer` minimum grace period clamping (L864-L929, L908-L910) and `setTerminationGracePeriod` probe-level override precedence (L1423-L1453).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/client-go/util/flowcontrol/backoff.go - Verified `NewBackOff` (`maxJitterFactor = 0.0`, L55-L57), `Next` deterministic doubling up to `maxDuration` (L96-L109), `IsInBackOffSince`, `GC`, and `hasExpired` (L96-L187).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/apis/config/v1beta1/defaults.go - Verified `MaxContainerBackOff = 300 * time.Second` (L45) and default `SyncFrequency = 1 * time.Minute` (L77).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kubelet_pods.go - Verified `kl.crashLoopBackOff.GC()` invocation during housekeeping (L1497).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/helpers.go - Verified `GetBackoffKey` hashed fields (`pod.Name`, `pod.Namespace`, `pod.UID`, `container.Name`, `container.Image`, `container.Resources`, L193-L207).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/features/kube_features.go - Verified `KubeletCrashLoopBackOffMax` (Beta, default `true` since v1.35, L1754-L1757) and `ReduceDefaultCrashLoopBackOffDecay` (Alpha, default `false` since v1.33, L2044-L2046).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/kubelet/config/v1beta1/types.go - Verified `CrashLoopBackOffConfig.MaxContainerRestartPeriod` (`1s` to `300s`, L1078-L1085).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/pod_workers.go - Verified `podWorkers.completeWork` `resyncInterval` cap and `wait.Jitter(backoff, workerBackOffPeriodJitterFactor)` with `0.5` factor (L330, L1538-L1547).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/apimachinery/pkg/util/wait/wait.go - Verified `wait.Jitter` implementation (L92-L98).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/api/core/v1/types.go - Verified `Probe` schema including `terminationGracePeriodSeconds`.
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/events/event.go and https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/util/format/pod.go - Verified event reasons (`Killing`, `BackOff`, `Unhealthy`) and `format.Pod` (`<name>_<namespace>(<uid>)`).
- https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/registry/core/event/strategy.go - Verified `involvedObject.name` selectable field for `kubectl get events --field-selector`.
- https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy - Verified `#restart-policy` anchor, 10-minute backoff reset window, and `KubeletCrashLoopBackOffMax` / `ReduceDefaultCrashLoopBackOffDecay` documentation.
- https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/docs/metrics/workload/pod-metrics.md and https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/internal/store/pod.go - Verified metric names, types, stability levels, labels, and sparse waiting-reason emission (L566-L587).
- https://prometheus.io/docs/prometheus/latest/querying/operators/ and https://prometheus-operator.dev/docs/api-reference/api/ - Verified PromQL `/ ignoring(reason)`, `and on (...)`, range functions, and `monitoring.coreos.com/v1` `PrometheusRule` structure.
- https://github.com/mermaid-js/mermaid/blob/develop/packages/mermaid/src/diagrams/sequence/parser/sequenceDiagram.jison and https://github.com/mermaid-js/mermaid/blob/develop/packages/mermaid/src/docs/syntax/sequenceDiagram.md - Verified Mermaid `sequenceDiagram` lexer handling of `#` in `TXT` and `Note` text.
- https://oneuptime.com/docs/en/monitor/kubernetes-agent and https://oneuptime.com/docs/en/integrations/prometheus-alertmanager - Verified OneUptime Kubernetes Agent (Helm chart, cluster collector Deployment, node collector DaemonSet, OTLP) and Prometheus Alertmanager webhook integration details.

## Issues Found
- **Mermaid `sequenceDiagram` note truncation on unescaped `#`**: In lines 114 and 120 of `README.md`, the `sequenceDiagram` notes `Note over P,C: Kill #1 - Backoff is 0s (Config A: 65s total)` and `Note over P,C: Kill #8 - Backoff capped at 300s (Config A: 365s total)` used bare `#1` and `#8`. In Mermaid's `sequenceDiagram.jison` lexer, `TXT` stops at `#` (`[^#\n;]*`) and `<INITIAL,ID,ALIAS,LINE>\#[^\n]*` discards everything from `#` to end-of-line as a comment, truncating both notes to `"Kill"`. Fixed in `README.md` by changing `Kill #1` and `Kill #8` to `Kill 1` and `Kill 8`.

## Review Notes
- Verified all 42 Markdown links (20 unique base URLs, including both sibling OneUptime blog posts and all 36 pinned Kubernetes v1.37.3 / kube-state-metrics v2.20.0 GitHub source references) return HTTP 200 and point to exact, in-bounds source lines.
- Independently reproduced the v1.37.3 `SyncPod`/`doBackOff` state-machine simulation for Config A, Config B, Config C, and the extreme Config B case; every restart count, duration, wall-clock cap timestamp (`696s`, `560s`, `536s`), and percentage in the comparison table and prose matched exactly.
- Executed the published `jq` filter and `measure_liveness_recovery.py` script locally against synthetic recovered, active-waiting, and edge-case JSON fixtures (null grace periods, `timeoutSeconds >= periodSeconds`, missing backoff messages, and `events.k8s.io/v1` `eventTime`/`series` events), confirming exact matches with both published outputs.
- Validated both YAML manifests (`PrometheusRule` and `Deployment`) with Ruby's `YAML.safe_load`, verified PromQL semantics against Prometheus docs, and verified formatting rules (zero em dashes, language tags on all 17 code fences, clean heading hierarchy, valid Mermaid diagrams).
- Live Kubernetes cluster execution and local `promtool` binary execution (Docker daemon unavailable) were not run during this review.
