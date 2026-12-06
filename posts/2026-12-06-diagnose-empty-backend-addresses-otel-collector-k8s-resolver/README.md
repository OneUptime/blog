# Diagnose Empty Backend Addresses in OTel Collector Kubernetes Resolver

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Kubernetes, Load Balancing, Troubleshooting

Description: Fix empty backend rings and missing endpoint exporter errors in the OpenTelemetry Collector load_balancing exporter k8s resolver across RBAC, FQDNs, and EndpointSlices.

Your gateway OpenTelemetry Collector pods are healthy, their `otlp` receivers are accepting spans at full throughput, and your tail-sampling backend Collector pods are running in Kubernetes - yet every single batch is rejected with an unsettling error pointing at an empty string:

```json
{
  "level": "error",
  "caller": "internal/base_exporter.go:114",
  "msg": "Exporting failed. Rejecting data.",
  "otelcol.component.id": "loadbalancing",
  "otelcol.component.kind": "exporter",
  "otelcol.signal": "traces",
  "error": "couldn't find the exporter for the endpoint \"\"",
  "rejected_items": 4
}
```

Even worse, if you switch the exact same service hostname from `resolver.k8s` to `resolver.dns`, traffic starts flowing immediately.

That exact symptom - reported in [opentelemetry-collector-contrib#44472](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/44472) - is the hallmark of an **empty backend ring** inside the `load_balancing` exporter (formerly `loadbalancing`, preserved as a deprecated alias since `v0.153.0`). Because `resolver.k8s` relies on a Kubernetes `EndpointSlice` informer, service name parsing, RBAC permissions, endpoint readiness conditions, optional hostname extraction, and child OTLP sub-exporter startup, there are seven distinct failure modes that silently leave the consistent hash ring empty.

This guide walks through how `resolver.k8s` builds the backend ring under the hood in `opentelemetry-collector-contrib` (verified against pinned release `v0.166.0` source code and local reproduction tests), how to pinpoint the exact choke point in minutes using `kubectl` and internal metrics, and how to harden your manifests and alerts so an empty ring never silently drops telemetry again.

## How `resolver.k8s` Builds (or Empties) the Backend Ring

To understand why the error names an empty endpoint (`""`), trace the data path through four files in [`exporter/loadbalancingexporter`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/README.md): [`resolver_k8s.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/resolver_k8s.go), [`resolver_k8s_handler.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/resolver_k8s_handler.go), [`loadbalancer.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/loadbalancer.go), and [`consistent_hashing.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/consistent_hashing.go).

```mermaid
flowchart TD
    K8sAPI["Kubernetes API Server (discovery.k8s.io/v1 EndpointSlices)"]
    LW["k8sResolver ListWatch (LabelSelector: kubernetes.io/service-name)"]
    Handler["handler OnAdd/OnUpdate/OnDelete (convertToEndpoints)"]
    Store["endpointsStore sync.Map"]
    Resolve["k8sResolver.resolve (builds host:port list, records num_backends)"]
    LB["loadBalancer.onBackendChanges (startMissingExporters, 5s timeout)"]
    Ring["hashRing (consistent hash ring)"]
    SubExp["Child OTLP Sub-Exporters (gRPC)"]
    Backends["Tail-Sampling Backend Collectors (StatefulSet)"]
    OneUptime["OneUptime OTLP Endpoint (https://oneuptime.com/otlp)"]

    K8sAPI -->|"1. RBAC 403 or wrong namespace -> 0 objects"| LW
    LW -->|"2. EndpointSlice events"| Handler
    Handler -->|"3. Filters conditions.ready=false or missing hostname"| Store
    Store -->|"4. Empty store -> resolve never updates ring"| Resolve
    Resolve -->|"5. onChange callback"| LB
    LB -->|"6. Sub-exporter Start errors exclude failed endpoints"| Ring
    Ring --> SubExp
    SubExp --> Backends
    Backends -->|"Export sampled telemetry via otlp_http"| OneUptime
```

When a span, log, or metric batch hits `ConsumeTraces`, `ConsumeLogs`, or `ConsumeMetrics`, the exporter hashes the routing key (such as `traceID` or `service.name`) and calls `exporterAndEndpoint` in `loadbalancer.go`:

```go
// From exporter/loadbalancingexporter/loadbalancer.go (v0.166.0)
func (lb *loadBalancer) exporterAndEndpoint(identifier []byte) (*wrappedExporter, string, error) {
	lb.updateLock.RLock()
	defer lb.updateLock.RUnlock()
	endpoint := lb.ring.endpointFor(identifier)
	exp, found := lb.exporters[endpointWithPort(endpoint)]
	if !found {
		return nil, "", fmt.Errorf("couldn't find the exporter for the endpoint %q", endpoint)
	}

	return exp, endpoint, nil
}
```

Now look at `consistent_hashing.go`:

```go
// From exporter/loadbalancingexporter/consistent_hashing.go (v0.166.0)
func (h *hashRing) endpointFor(identifier []byte) string {
	if h == nil {
		return ""
	}
	hasher := crc32.NewIEEE()
	hasher.Write(identifier)
	hash := hasher.Sum32()
	pos := hash % maxPositions

	return h.findEndpoint(position(pos))
}

func (h *hashRing) findEndpoint(pos position) string {
	ringSize := len(h.items)
	if ringSize == 0 {
		return ""
	}
	left, right := h.items[:ringSize/2], h.items[ringSize/2:]
	found := bsearch(pos, left, right)
	return found.endpoint
}
```

That explains the cryptic error string:

1. If `lb.ring` is `nil` (no backend update ever happened) or `len(lb.ring.items) == 0` (zero endpoints survived filtering and child exporter startup), `endpointFor` returns `""`.
2. `endpointWithPort("")` sees no colon and appends the default port, looking up `lb.exporters[":4317"]`.
3. That key does not exist in `lb.exporters`, so the exporter returns `couldn't find the exporter for the endpoint ""`.

### What Happens to In-Flight Telemetry When the Ring Is Empty

In [`factory.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/factory.go), the top-level `load_balancing` exporter enables `sending_queue` by default starting in `v0.163.0` (`configoptional.Some(exporterhelper.NewDefaultQueueConfig())`), while leaving `retry_on_failure` **disabled** by default (`BackOffConfig.Enabled == false`). Because `couldn't find the exporter for the endpoint ""` is returned as a standard (non-permanent) error, your top-level resilience settings determine whether telemetry is immediately lost or buffered across transient outages:

- **Default config (`retry_on_failure` disabled):** On Collector `< v0.163.0` (or when `sending_queue` is disabled), `internal/base_exporter.go` rejects the batch synchronously back to the upstream pipeline with `Exporting failed. Rejecting data.` (`rejected_items`). On Collector `>= v0.163.0` with default `sending_queue` enabled (`wait_for_result: false`), the batch is accepted into the queue and then dropped asynchronously by `internal/queue_sender.go` with `Exporting failed. Dropping data.` (`dropped_items`).
- **Hardened config (top-level `retry_on_failure` enabled):** The batch stays in the queue and retries with exponential backoff until the `EndpointSlice` informer populates the hash ring.

```mermaid
sequenceDiagram
    participant App as App or Agent Collector
    participant GW as Gateway load_balancing Exporter
    participant Ring as hashRing (0 backends)
    participant Queue as Top-Level sending_queue + retry_on_failure

    App->>GW: Export OTLP batch (traces, logs, or metrics)
    GW->>Ring: endpointFor(routingKey)
    Ring-->>GW: Empty endpoint string
    GW-->>GW: Lookup exporters[:4317] fails

    alt Default config (retry_on_failure disabled)
        GW-->>App: Rejects synchronously (< v0.163.0) or drops in queue worker (>= v0.163.0)
        Note over GW: Logs Exporting failed (Rejecting/Dropping data) and loses batch
    else Hardened config (top-level retry_on_failure enabled)
        GW->>Queue: Re-enqueue batch with exponential backoff
        Note over Queue: Retries until EndpointSlice informer populates ring
        Queue->>GW: Retry batch once backend pods are Ready
        GW-->>App: Export succeeds (routed to backend pod)
    end
```

## The 7 Root Causes of Empty Backend Addresses

Every root cause below maps to a concrete check inside `resolver_k8s.go`, `resolver_k8s_handler.go`, or `loadbalancer.go`. Several of them changed behavior across specific Collector versions, which is why upgrades frequently surface them unexpectedly.

| # | Root Cause | Affected Collector Versions | Exact Log / Metric Symptom | Fix |
| - | - | - | - | - |
| 1 | Service FQDN parsed as namespace ([issue #44472](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/44472)) | `< v0.143.0` | `otelcol_loadbalancer_num_backends` absent; zero API errors if using a ClusterRole | Upgrade to `>= v0.143.0`, or shorten `service` to `<name>.<namespace>` |
| 2 | Stale RBAC for `v1/endpoints` instead of `discovery.k8s.io/v1` `endpointslices` ([PR #44079](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/44079)) | `>= v0.140.0` | `endpointslices.discovery.k8s.io is forbidden` in stderr, informer sync stalls, or empty cache | Grant `get`, `list`, `watch` on `discovery.k8s.io/endpointslices` in the target namespace |
| 3 | `return_hostnames: true` on non-headless Service or Deployment | All versions (`< v0.158.0` drops entire slice on one missing hostname) | Warn `EndpointSlice object missing hostnames`; `otelcol_loadbalancer_num_resolutions{resolver="k8s",success="false"}` rises | Use headless `Service` (`clusterIP: None`) + `StatefulSet` with matching `spec.serviceName`, or set `return_hostnames: false` |
| 4 | All backend pods have `conditions.ready: false` ([PR #50444](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50444)) | `>= v0.161.0` | `EndpointSlice` exists with IPs, but `num_backends` is absent or `0` | Fix backend `readinessProbe`, or set `publishNotReadyAddresses: true` on the Service |
| 5 | Implicit namespace fallback or missing `kubernetes.io/service-name` label | All versions | Debug log shows wrong `namespace` (e.g., `default` or gateway namespace); 0 EndpointSlices matched | Set explicit `service: <name>.<namespace>` and verify `EndpointSlice` carries `kubernetes.io/service-name=<name>` |
| 6 | Child OTLP sub-exporters fail creation or `Start()` ([PR #50076](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50076), [issue #43950](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/43950)) | All versions (empty `""` ring since `v0.166.0`; component ID bug in `v0.139.0`) | `otelcol_loadbalancer_num_backends > 0`, yet `couldn't find the exporter for the endpoint ""` (`>= v0.166.0`) or `"<host>:<port>"` (`<= v0.165.0`), plus `failed to create/start new exporter for endpoint` | Fix `protocol.otlp` TLS/auth config, or upgrade to `>= v0.140.0` if on `v0.139.0` |
| 7 | Aggressive `1s` ListWatch timeout causing API throttling ([PR #46206](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/46206)) | `< v0.147.0` | Repeated reflector watch reconnects, `429` throttling, or `context deadline exceeded` during initial sync | Set `timeout: 1m` explicitly or upgrade to `>= v0.147.0` |

Let's unpack the mechanics of the trickiest causes in detail.

### 1. Service FQDN Parsing Bug (`< v0.143.0`, Issue #44472)

Before [PR #44519](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/44519) shipped in `v0.143.0`, `newK8sResolver` parsed the `service` string using `strings.SplitN`:

```go
// Pre-v0.143.0 bug in exporter/loadbalancingexporter/resolver_k8s.go
nAddr := strings.SplitN(service, ".", 2)
name, namespace := nAddr[0], "default"
if len(nAddr) > 1 {
	namespace = nAddr[1]
}
```

If you copied a standard Kubernetes FQDN like `otelsampler.test.svc.cluster.local` from a `resolver.dns` configuration:

- `name` became `"otelsampler"`.
- `namespace` became `"test.svc.cluster.local"`.

The informer then queried `GET /apis/discovery.k8s.io/v1/namespaces/test.svc.cluster.local/endpointslices?labelSelector=kubernetes.io/service-name=otelsampler`. If your Collector ran with a cluster-wide `ClusterRole`, Kubernetes returned **HTTP 200 OK with an empty `EndpointSliceList`** for the nonexistent namespace. The informer synced cleanly with zero errors, leaving `lb.ring == nil`.

In `v0.143.0` and later, `newK8sResolver` splits on every dot (`strings.Split(service, ".")`), extracts `parts[0]` as service name and `parts[1]` as namespace, and validates that any third segment is `svc` followed by a cluster domain. Malformed values like `otelsampler.test.svc` or `otelsampler.test.foo.bar` now fail fast at startup with `invalid Kubernetes service FQDN`.

### 2. RBAC Breakage After the `v0.140.0` Migration to `EndpointSlices`

Through `v0.139.0`, `resolver.k8s` watched `core/v1` `Endpoints` using `FieldSelector: metadata.name=<service>`. In `v0.140.0`, [PR #44079](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/44079) migrated the resolver to `discovery.k8s.io/v1` [`EndpointSlice`](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) objects using `LabelSelector: kubernetes.io/service-name=<service>`.

| Collector Version | Kubernetes API Group & Resource | Selector Used by `resolver.k8s` | Required RBAC Verbs | Failure Mode When Missing |
| - | - | - | - | - |
| `<= v0.139.0` | `""` (`core/v1`) / `endpoints` | `fieldSelector=metadata.name=<svc>` | `get`, `list`, `watch` | Reflector `403 Forbidden`; cache never syncs |
| `>= v0.140.0` | `discovery.k8s.io` / `endpointslices` | `labelSelector=kubernetes.io/service-name=<svc>` | `get`, `list`, `watch` | Reflector `403 Forbidden` or empty cache; `couldn't find the exporter for the endpoint ""` |

Two subtle pitfalls appear here in practice:

- **Upgrading past `v0.140.0` with old Helm/Kustomize RBAC:** Your `Role` still grants `endpoints` in `apiGroups: [""]`, so `endpointslices` calls return `403 Forbidden`.
- **Custom or selectorless Services:** If you manage custom `EndpointSlice` objects manually without a Service selector, `resolver.k8s` only finds slices carrying the label `kubernetes.io/service-name: <service>`.

### 3. `return_hostnames: true` Missing Pod Hostnames

When `return_hostnames: true` is enabled (common with Istio sidecars or TLS hostname verification), `convertToEndpoints` in `resolver_k8s_handler.go` reads `endpoint.Hostname` instead of `endpoint.Addresses`:

```go
// From exporter/loadbalancingexporter/resolver_k8s_handler.go (v0.166.0)
for _, addr := range endpoint.Addresses {
	if retNames {
		if endpoint.Hostname == nil || *endpoint.Hostname == "" {
			ok = false
			continue
		}
		res[*endpoint.Hostname] = true
	} else {
		res[addr] = true
	}
}
```

Kubernetes populates `endpoint.Hostname` only when the target is a [headless Service](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services) (`clusterIP: None`) backing pods that set a hostname (automatically true for a `StatefulSet` whose `spec.serviceName` matches the Service name, or pods with explicit `spec.hostname` and `spec.subdomain`). Pointing `return_hostnames: true` at a regular `ClusterIP` Service or a `Deployment` leaves `endpoint.Hostname` nil for every pod, logs `EndpointSlice object missing hostnames`, increments `otelcol_loadbalancer_num_resolutions{resolver="k8s",success="false"}`, and leaves `endpointsStore` empty.

> **Version note (`< v0.158.0`):** Prior to [PR #49730](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49730) in `v0.158.0`, if even *one* newly starting pod in an `EndpointSlice` had not received its `Hostname` yet, `convertToEndpoints` discarded the **entire** slice (`return false, nil`). On startup that emptied the whole backend ring; during rolling updates it skipped deletions and leaked dead pod hostnames. Starting in `v0.158.0`, valid endpoints in the slice are kept while only the unpopulated endpoint is skipped until its next update event.

Also notice the exact DNS format built in `resolver_k8s.go`: `<hostname>.<svcName>.<svcNs>:<port>` (for example, `otelsampler-0.otelsampler.observability:4317`). Your gateway pod's `/etc/resolv.conf` search domains must resolve `<pod>.<svc>.<ns>`, and if TLS is enabled under `protocol.otlp.tls`, the backend certificate must cover that name (or match `server_name_override`).

### 4. Unready Endpoints Filtered Out (`>= v0.161.0`, PR #50444)

Before `v0.161.0`, `resolver.k8s` ignored `endpoint.Conditions.Ready`, which meant terminating or unready pods remained in the consistent hash ring. [PR #50444](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50444) fixed that in `v0.161.0`:

```go
// From exporter/loadbalancingexporter/resolver_k8s_handler.go (v0.166.0)
if endpoint.Conditions.Ready != nil && !*endpoint.Conditions.Ready {
	continue
}
```

If all backend pods are failing their `readinessProbe` (or are still booting while gateway pods receive traffic), `convertToEndpoints` skips every address and the hash ring goes to zero. If you upgraded from `< v0.161.0` to `>= v0.161.0` and backend pods already had a misconfigured readiness probe that you hadn't noticed, the upgrade will abruptly empty your backend list.

### 5. Sub-Exporter Creation or Startup Failures Leaving `num_backends > 0` While the Ring Is Empty

In `v0.166.0` ([PR #50076](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50076)), `loadBalancer.onBackendChanges` creates and starts each child `otlp` sub-exporter outside the routing lock (with a 5-second `backendStartTimeout`), then builds the hash ring **only** from endpoints whose child exporter started cleanly:

```go
// From exporter/loadbalancingexporter/loadbalancer.go (v0.166.0)
available := make([]string, 0, len(resolved))
for _, endpoint := range resolved {
	if _, ok := running[endpointWithPort(endpoint)]; ok {
		available = append(available, endpoint)
	}
}
// Committed atomically under lb.updateLock:
lb.ring = newHashRing(available)
```

Notice the diagnostic catch: `otelcol_loadbalancer_num_backends{resolver="k8s"}` is recorded inside `resolver_k8s.go` **before** `loadBalancer.onBackendChanges` runs! If `resolver.k8s` finds 3 pods (`otelcol_loadbalancer_num_backends == 3`), but every child `otlp` sub-exporter fails creation or `Start()` (for example, missing `tls.ca_file`, invalid auth extension, or `Start()` timeout), `available` is empty, `lb.ring` has 0 items, and data-path calls still fail with `couldn't find the exporter for the endpoint ""`. Look immediately above that error in the Collector logs for `"failed to start new exporter for endpoint"` (which wraps both `"creating exporter: ..."` and `"starting exporter: ..."` in `v0.166.0`).

> **Version note (`<= v0.165.0`):** Prior to `v0.166.0`, `onBackendChanges` published `lb.ring = newHashRing(resolved)` *before* creating child exporters, so a failed sub-exporter remained in the ring and produced `couldn't find the exporter for the endpoint "<host>:<port>"` alongside `"failed to create new exporter for endpoint"` (such as the `v0.139.0` component ID regression in [issue #43950](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/43950), fixed in `v0.140.0` by [PR #43960](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/43960)) or `"failed to start new exporter for endpoint"`.

## Why `otelcol_loadbalancer_num_backends` Can Be Missing Instead of `0`

There is a subtle observability trap inside `resolver_k8s.go` that catches many SRE teams off guard when writing Prometheus alerts:

```go
// From exporter/loadbalancingexporter/resolver_k8s.go (v0.166.0)
sort.Strings(backends)

if slices.Equal(r.Endpoints(), backends) {
	return r.Endpoints(), nil
}

r.updateLock.Lock()
r.endpoints = backends
r.updateLock.Unlock()
r.telemetry.LoadbalancerNumBackends.Record(ctx, int64(len(backends)), metric.WithAttributeSet(k8sResolverAttrSet))
```

And in `resolver_k8s_handler.go`, `OnAdd` only invokes `h.callback` (`r.resolve`) when `changed == true` (at least one endpoint was inserted into `endpointsStore`).

```mermaid
stateDiagram-v2
    [*] --> StartupEmpty: Informer synced with 0 valid endpoints
    StartupEmpty --> StartupEmpty: No EndpointSlice or all skipped (num_backends absent)
    StartupEmpty --> ActiveBackends: OnAdd or OnUpdate adds >= 1 endpoint (records num_backends = N)
    ActiveBackends --> ActiveBackends: Scale up or down with M > 0 (records num_backends = M)
    ActiveBackends --> DrainedEmpty: All pods deleted or NotReady (records num_backends = 0)
    DrainedEmpty --> ActiveBackends: Pods become Ready again (records num_backends = N)
```

The consequence is critical:

- If a Gateway Collector **starts up with zero resolved backends** (FQDN bug, wrong namespace, missing `hostname`, all pods NotReady at boot), `otelcol_loadbalancer_num_backends{resolver="k8s"}` is **completely absent** from `/metrics` - it does **not** report `0`.
- It reports `0` **only** when the resolver first reached `N >= 1` backends and later drained to `0`.

## Step-by-Step Diagnostic Workflow

Follow this decision tree to isolate the exact root cause in under five minutes.

```mermaid
flowchart TD
    Start["Error: couldn't find the exporter for the endpoint empty string"]
    M1["Check /metrics for otelcol_loadbalancer_num_backends resolver=k8s"]
    SubExpCheck["Check logs for failed to create or start new exporter"]
    FixSubExp["Fix protocol.otlp TLS, auth, or timeout config"]
    RBACCheck["Run kubectl auth can-i list/watch endpointslices.discovery.k8s.io in target namespace"]
    FixRBAC["Grant Role/ClusterRole for discovery.k8s.io endpointslices"]
    VerCheck["Collector version < v0.143.0 and service contains .svc.cluster.local?"]
    FixFQDN["Upgrade to >= v0.143.0 or set service: name.namespace"]
    SliceCheck["Do EndpointSlices exist for label kubernetes.io/service-name=SERVICE_NAME in target namespace?"]
    FixSvc["Fix service.namespace, Service selector, or custom EndpointSlice label"]
    ReadyCheck["Are any endpoints conditions.ready true (or null)?"]
    FixReady["Fix backend readinessProbe or set publishNotReadyAddresses: true"]
    HostCheck["Is return_hostnames: true enabled and endpoint.hostname populated?"]
    FixHost["Use headless Service + StatefulSet spec.serviceName, or set return_hostnames: false"]

    Start --> M1
    M1 -->|"Value > 0"| SubExpCheck
    SubExpCheck --> FixSubExp
    M1 -->|"Value == 0 or series absent"| RBACCheck
    RBACCheck -->|"no (403)"| FixRBAC
    RBACCheck -->|"yes"| VerCheck
    VerCheck -->|"Yes"| FixFQDN
    VerCheck -->|"No"| SliceCheck
    SliceCheck -->|"0 slices or 0 addresses"| FixSvc
    SliceCheck -->|"Has addresses"| ReadyCheck
    ReadyCheck -->|"All false (v0.161.0+)"| FixReady
    ReadyCheck -->|"At least one ready"| HostCheck
    HostCheck -->|"return_hostnames=true and hostname empty"| FixHost
```

### Run the Diagnostic Runbook with `kubectl`

Set the four variables at the top to match your Gateway Collector pod, its ServiceAccount, and the target backend Service, then run each check:

```bash
#!/usr/bin/env bash
set -euo pipefail

GATEWAY_NS="otel-gateway"
GATEWAY_POD="otel-gateway-7c9f4b6d8-abcde"
GATEWAY_SA="otel-gateway-sa"
TARGET_NS="otel-backend"
TARGET_SVC="otel-sampler-headless"

echo "=== 1. Check Collector version and debug logs ==="
kubectl -n "${GATEWAY_NS}" logs "${GATEWAY_POD}" --tail=200 \
  | grep -E 'K8s service resolver|EndpointSlice|couldn'\''t find the exporter|failed to (create|start) new exporter|forbidden|namespace' || true

echo "=== 2. Verify EndpointSlice RBAC for the gateway ServiceAccount ==="
for verb in get list watch; do
  printf "can-i %-5s endpointslices.discovery.k8s.io in %s: " "${verb}" "${TARGET_NS}"
  kubectl auth can-i "${verb}" endpointslices.discovery.k8s.io \
    --namespace "${TARGET_NS}" \
    --as "system:serviceaccount:${GATEWAY_NS}:${GATEWAY_SA}" || true
done

echo "=== 3. Inspect EndpointSlices matched by kubernetes.io/service-name ==="
kubectl -n "${TARGET_NS}" get endpointslices \
  -l "kubernetes.io/service-name=${TARGET_SVC}" \
  -o custom-columns='NAME:.metadata.name,ADDR_TYPE:.addressType,ADDRESSES:.endpoints[*].addresses,READY:.endpoints[*].conditions.ready,HOSTNAME:.endpoints[*].hostname'

echo "=== 4. Verify headless Service + StatefulSet spec.serviceName (for return_hostnames: true) ==="
kubectl -n "${TARGET_NS}" get svc "${TARGET_SVC}" \
  -o jsonpath='Service clusterIP={.spec.clusterIP} publishNotReadyAddresses={.spec.publishNotReadyAddresses}{"\n"}'
kubectl -n "${TARGET_NS}" get statefulsets \
  -o custom-columns='STATEFULSET:.metadata.name,SERVICENAME:.spec.serviceName,READY:.status.readyReplicas'

echo "=== 5. Scrape load_balancing internal metrics (otelcol-contrib is FROM scratch, so use port-forward) ==="
kubectl -n "${GATEWAY_NS}" port-forward "pod/${GATEWAY_POD}" 18888:8888 >/dev/null 2>&1 &
PF_PID=$!
trap 'kill "${PF_PID}" 2>/dev/null || true' EXIT
sleep 1
curl -s http://127.0.0.1:18888/metrics \
  | grep -E '^otelcol_(loadbalancer_|exporter_send_failed_)' || true
```

To confirm what `svcName` and `svcNs` the Collector actually parsed at startup, temporarily set `service.telemetry.logs.level: debug`. Once the informer finishes syncing, `resolver_k8s.go` emits (with Zap's production JSON encoder rendering `timeout` in seconds):

```json
{
  "level": "debug",
  "msg": "K8s service resolver started",
  "resolver": "k8s service",
  "service": "otel-sampler-headless",
  "namespace": "otel-backend",
  "ports": [4317],
  "timeout": 60
}
```

If `"namespace"` prints `"otel-backend.svc.cluster.local"` (on `< v0.143.0`) or `"default"` (when you omitted the namespace and `getInClusterNamespace` failed), you have found the bug immediately.

## Complete Configuration Reference and Resolver Comparison

Before editing your manifests, review how every `resolver.k8s` field behaves in `v0.166.0` and whether `resolver.k8s` or `resolver.dns` fits your cluster better.

### `resolver.k8s` Configuration Reference

| Field | Type | Default (`v0.166.0`) | Behavior and Pitfalls |
| - | - | - | - |
| `service` | `string` | Required (`errNoSvc` if empty) | Accepts `<svc>`, `<svc>.<ns>`, or `<svc>.<ns>.svc.<cluster-domain>` (FQDN supported in `>= v0.143.0`). Omitting `<ns>` reads `/var/run/secrets/kubernetes.io/serviceaccount/namespace` and falls back to `default`. |
| `ports` | `[]int32` | `[]` (`4317` via `endpointWithPort`) | Numeric ports only (not Kubernetes named ports). Always set `[4317]` explicitly on IPv6 clusters (so `net.JoinHostPort` brackets addresses properly). Listing multiple ports adds multiple ring entries per pod as if they were separate backends. |
| `timeout` | `duration` | `1m` (`1s` before `v0.147.0`) | Passed as `timeoutSeconds` to Kubernetes `EndpointSlices` List/Watch calls. Always set `1m` explicitly on Collector `< v0.147.0` to avoid API server watch churn. |
| `return_hostnames` | `bool` | `false` | Emits `<hostname>.<svc>.<ns>:<port>` instead of pod IPs. Requires headless `Service` (`clusterIP: None`) + `StatefulSet` matching `spec.serviceName`. |

### `resolver.k8s` vs `resolver.dns` vs `resolver.static`

| Criterion | `resolver.k8s` | `resolver.dns` | `resolver.static` |
| - | - | - | - |
| Discovery mechanism | Kubernetes API `EndpointSlice` informer (push-based Watch) | Periodic DNS A/AAAA lookup (`interval`, default `5s`) | Fixed list in YAML |
| Topology convergence speed | Near-instant (sub-second on Watch events) | Delayed by `interval` + CoreDNS / node-local DNS TTL | Requires Collector restart |
| Kubernetes RBAC required | `get`, `list`, `watch` on `discovery.k8s.io/endpointslices` | None | None |
| Requires headless Service? | Only when `return_hostnames: true` | **Yes** (a ClusterIP Service returns only 1 virtual IP, defeating consistent hashing) | No |
| Filters unready pods? | Yes in `>= v0.161.0` unless `publishNotReadyAddresses: true` | Yes (CoreDNS only returns ready A/AAAA records unless `publishNotReadyAddresses: true`) | N/A |
| Best fit | Production Kubernetes tail-sampling tiers needing fast rebalance on pod churn | Restricted clusters where Collector pods cannot query kube-apiserver | Local testing or static VM pools |

If you are evaluating DNS-based headless discovery instead, see our guide on [why a Kubernetes headless Service returns no pod IPs](https://oneuptime.com/blog/post/2026-08-15-headless-service-no-pod-ips/view) and our primer on [configuring load balancing in OpenTelemetry](https://oneuptime.com/blog/post/2026-01-25-load-balancing-opentelemetry/view).

## Production-Ready Fixes

### 1. Least-Privilege RBAC for `discovery.k8s.io/v1` `EndpointSlices`

Bind this `Role` and `RoleBinding` in the **target backend Service's namespace** (`otel-backend`), referencing the Gateway Collector's `ServiceAccount` in `otel-gateway`. (If a single Gateway Collector watches Services across multiple namespaces, use a `ClusterRole` and `ClusterRoleBinding` with the same `rules` block.)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: otel-gateway-endpointslice-reader
  namespace: otel-backend
rules:
  - apiGroups: ["discovery.k8s.io"]
    resources: ["endpointslices"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: otel-gateway-endpointslice-reader
  namespace: otel-backend
subjects:
  - kind: ServiceAccount
    name: otel-gateway-sa
    namespace: otel-gateway
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: otel-gateway-endpointslice-reader
```

### 2. Headless Service and StatefulSet for `return_hostnames: true`

When `return_hostnames: true` is required (for example, in Istio sidecar meshes or mTLS setups with pod-DNS certificates), make sure `clusterIP: None` is set on the `Service`, `spec.serviceName` on the `StatefulSet` matches the `Service` name verbatim, and the `readinessProbe` targets the Collector's `health_check` extension so `conditions.ready` turns `true` promptly.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: otel-sampler-headless
  namespace: otel-backend
  labels:
    app.kubernetes.io/name: otel-sampler
spec:
  clusterIP: None
  # Set to true only if you explicitly want unready/starting pods included in the hash ring.
  publishNotReadyAddresses: false
  selector:
    app.kubernetes.io/name: otel-sampler
  ports:
    - name: otlp-grpc
      port: 4317
      targetPort: 4317
      protocol: TCP
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: otel-sampler
  namespace: otel-backend
spec:
  serviceName: otel-sampler-headless
  replicas: 3
  podManagementPolicy: Parallel
  selector:
    matchLabels:
      app.kubernetes.io/name: otel-sampler
  template:
    metadata:
      labels:
        app.kubernetes.io/name: otel-sampler
    spec:
      containers:
        - name: otelcol
          image: otel/opentelemetry-collector-contrib:0.166.0
          args: ["--config=/etc/otel/config.yaml"]
          ports:
            - name: otlp-grpc
              containerPort: 4317
            - name: health
              containerPort: 13133
            - name: metrics
              containerPort: 8888
          readinessProbe:
            httpGet:
              path: /
              port: health
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 3
          volumeMounts:
            - name: config
              mountPath: /etc/otel
      volumes:
        - name: config
          configMap:
            name: otel-sampler-config
```

### 3. Hardened Gateway Collector Configuration (`load_balancing` Exporter)

This Gateway Collector configuration uses the `load_balancing` component name (use `loadbalancing` if you are on Collector `< v0.153.0`), specifies `service` in `<service>.<namespace>` form so it works identically across both `< v0.143.0` and `>= v0.143.0`, sets `timeout: 1m` explicitly, and enables top-level `sending_queue` and `retry_on_failure` so transient empty-ring windows during cluster rollouts buffer instead of dropping spans.

```yaml
extensions:
  health_check:
    endpoint: 0.0.0.0:13133

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 80
    spike_limit_percentage: 20

exporters:
  # Use "loadbalancing" instead of "load_balancing" on Collector < v0.153.0.
  load_balancing:
    routing_key: traceID
    # Top-level resilience buffers batches across transient empty-ring rollouts.
    timeout: 10s
    sending_queue:
      enabled: true
      num_consumers: 10
      queue_size: 2000
    retry_on_failure:
      enabled: true
      initial_interval: 2s
      max_interval: 30s
      max_elapsed_time: 120s
    protocol:
      otlp:
        timeout: 5s
        tls:
          # Replace with ca_file + insecure: false when mTLS is configured.
          insecure: true
    resolver:
      k8s:
        # <service>.<namespace> works cleanly on every Collector version.
        service: otel-sampler-headless.otel-backend
        ports:
          - 4317
        timeout: 1m
        # Enable only when backing service is headless + StatefulSet.
        return_hostnames: true

service:
  extensions: [health_check]
  telemetry:
    logs:
      encoding: json
      level: info
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [load_balancing]
```

> **Note on duplicate retries:** When enabling top-level `retry_on_failure` alongside sub-exporter retries for log pipelines, watch out for partial-batch redelivery behavior - see our deep dive on [detecting duplicate logs during load-balancing exporter retries](https://oneuptime.com/blog/post/2026-12-03-detect-duplicate-logs-load-balancing-exporter/view) and [diagnosing missing `service.name` retry loops in metric routing](https://oneuptime.com/blog/post/2026-12-04-diagnose-missing-service-name-otel-metric-routing-retry-loops/view).

### 4. Backend Tail-Sampling Collector Forwarding to OneUptime

Once the gateway `load_balancing` exporter routes every span of a trace consistently to the same backend `StatefulSet` pod, that backend Collector performs `tail_sampling` and forwards kept traces directly to [OneUptime's native OTLP endpoint](https://oneuptime.com/docs/en/telemetry/open-telemetry) (`https://oneuptime.com/otlp`, or `<your-oneuptime-domain>/otlp` for self-hosted deployments):

```yaml
extensions:
  health_check:
    endpoint: 0.0.0.0:13133

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1024
    spike_limit_mib: 256
  tail_sampling:
    decision_wait: 10s
    num_traces: 50000
    policies:
      - name: errors-policy
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow-traces-policy
        type: latency
        latency: { threshold_ms: 1000 }
      - name: baseline-sample
        type: probabilistic
        probabilistic: { sampling_percentage: 10 }
  batch:
    send_batch_size: 1024
    timeout: 5s

exporters:
  # Use "otlphttp/oneuptime" on Collector < v0.144.0 (otlphttp remains a deprecated alias).
  otlp_http/oneuptime:
    endpoint: "https://oneuptime.com/otlp"
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_INGESTION_KEY}"

service:
  extensions: [health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, tail_sampling, batch]
      exporters: [otlp_http/oneuptime]
```

## Alerting Without Falling Into the Absent-Series Blind Spot

Because `resolver_k8s.go` never records `otelcol_loadbalancer_num_backends{resolver="k8s"}` if the informer starts up with zero valid endpoints, a single `== 0` alert misses broken initial deployments. Pair three Prometheus alerting rules so both zero-backend drain events **and** startup-empty rings fire immediately (and you can route these alerts into OneUptime via Alertmanager webhook or monitor Collector metrics directly in OneUptime):

```yaml
groups:
  - name: otel-collector-k8s-resolver
    rules:
      - alert: OTelLoadBalancerBackendsDrainedToZero
        expr: otelcol_loadbalancer_num_backends{resolver="k8s"} == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "OTel gateway {{ $labels.pod }} has 0 k8s resolver backends"
          description: "The load_balancing exporter drained to 0 backends. Check EndpointSlice readiness and backend pods."

      - alert: OTelLoadBalancerBackendsNeverResolved
        expr: |
          (
            up{job="otel-gateway"} == 1
          )
          unless on (namespace, pod)
          (
            otelcol_loadbalancer_num_backends{resolver="k8s"} > 0
          )
        for: 3m
        labels:
          severity: critical
        annotations:
          summary: "OTel gateway {{ $labels.pod }} never resolved any k8s backends"
          description: "The gateway Collector is running but otelcol_loadbalancer_num_backends{resolver=\"k8s\"} is absent or 0. Check EndpointSlices RBAC, service FQDN parsing, and return_hostnames."

      - alert: OTelLoadBalancerK8sResolutionFailures
        # Collector defaults to without_type_suffix: true (including custom readers since v0.152.0),
        # so counters omit "_total". Append "_total" if you explicitly set without_type_suffix: false.
        expr: |
          increase(otelcol_loadbalancer_num_resolutions{resolver="k8s",success="false"}[5m]) > 0
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "OTel k8s resolver skipping endpoints on {{ $labels.pod }}"
          description: "EndpointSlice objects are missing hostnames (when return_hostnames: true) or returned unexpected object types."
```

> **Prometheus counter suffix note:** OpenTelemetry Collector configures its internal Prometheus reader with `without_type_suffix: true` and `without_units: true` by default (and re-applies those defaults to custom `service.telemetry.metrics.readers` Prometheus blocks since `v0.152.0`). As a result, monotonic counters such as `otelcol_loadbalancer_num_resolutions`, `otelcol_loadbalancer_num_backend_updates`, and `otelcol_loadbalancer_backend_outcome` are exposed **without** a `_total` suffix unless you explicitly set `without_type_suffix: false` or run a `< v0.152.0` custom `readers` block.

## End-to-End Verification Checklist

After applying your RBAC, Service, and Collector updates (which bind Prometheus internal telemetry to `0.0.0.0:8888`), verify all four signals end to end. Because the official `otel/opentelemetry-collector-contrib` image is built `FROM scratch` without a shell, scrape `/metrics` through the Kubernetes API pod proxy (or use `kubectl port-forward` if your metrics endpoint is bound to `localhost:8888`):

1. **Confirm the resolved backend count matches your ready `StatefulSet` replicas:**
   ```bash
   kubectl get --raw "/api/v1/namespaces/otel-gateway/pods/${GATEWAY_POD}:8888/proxy/metrics" \
     | grep -E 'otelcol_loadbalancer_(num_backends|num_backend_updates|num_resolutions)'
   ```
   You should see `otelcol_loadbalancer_num_backends{resolver="k8s"} 3` (matching 3 ready backend pods), `otelcol_loadbalancer_num_backend_updates{resolver="k8s"} >= 1`, and `otelcol_loadbalancer_num_resolutions{resolver="k8s",success="false"}` absent or stationary (with `_total` appended if `without_type_suffix: false`).

2. **Verify zero empty-endpoint errors and active per-backend outcomes:**
   ```bash
   kubectl get --raw "/api/v1/namespaces/otel-gateway/pods/${GATEWAY_POD}:8888/proxy/metrics" \
     | grep 'otelcol_loadbalancer_backend_outcome'
   ```
   Confirm `otelcol_loadbalancer_backend_outcome{endpoint="otel-sampler-0.otel-sampler-headless.otel-backend:4317",success="true"}` (or pod IP endpoints when `return_hostnames: false`) increments across every backend pod.

3. **Test a rolling update of one backend pod:**
   Run `kubectl -n otel-backend delete pod otel-sampler-0` and watch `otelcol_loadbalancer_num_backends{resolver="k8s"}` drop from `3` to `2` as `conditions.ready` flips to `false` (on `>= v0.161.0`), then climb back to `3` once `otel-sampler-0` passes its `readinessProbe`, with zero `couldn't find the exporter for the endpoint ""` errors in the gateway logs.

4. **Check downstream telemetry ingestion:**
   Verify sampled traces arrive in your OneUptime project under Traces with intact multi-service span trees (confirming consistent `traceID` routing across your backend tier).

*(Verification note: All upstream Go behaviors, version boundaries, and error paths in this guide were verified directly against pinned `opentelemetry-collector-contrib` source code at `v0.166.0` and historical release tags `v0.139.0` through `v0.165.0`; the FQDN parsing regression from issue `#44472`, empty hash ring lookup, and `slices.Equal` metric suppression were reproduced locally via Go unit tests, and all YAML manifests and shell scripts were syntax-validated locally rather than executed on a live Kubernetes cluster.)*

## Summary

Seeing `couldn't find the exporter for the endpoint ""` from the OpenTelemetry Collector `load_balancing` exporter almost always means the consistent hash ring has zero active backends. When using `resolver.k8s`, check the pipeline in order: verify `discovery.k8s.io/v1` `EndpointSlice` RBAC in the target namespace (mandatory since `v0.140.0`), make sure you are not hitting the pre-`v0.143.0` FQDN parsing bug from issue `#44472`, confirm at least one endpoint has `conditions.ready != false` (enforced since `v0.161.0`), verify headless `Service` + `StatefulSet` hostnames if `return_hostnames: true` is enabled, and check for child OTLP sub-exporter startup errors if `otelcol_loadbalancer_num_backends` is non-zero. Finally, enable top-level `retry_on_failure` and alert on both `== 0` and absent `otelcol_loadbalancer_num_backends` series so empty backend rings are caught before they drop production traces.
