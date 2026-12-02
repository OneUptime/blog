# Monitor gRPC Health with Blackbox and Google Managed Prometheus

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: gRPC, Prometheus, Blackbox Exporter, Google Cloud, Managed Prometheus

Description: Check named gRPC health services with Blackbox Exporter, distinguish RPC success from SERVING, and configure Google Managed Prometheus PodMonitoring.

---

Google Managed Service for Prometheus collects HTTP metrics. It does not call a gRPC health service directly. Put Blackbox Exporter between the managed collector and your application: the collector scrapes `/probe`, and Blackbox calls `grpc.health.v1.Health/Check`.

The application must implement that health service and maintain its statuses. An open port, a successful business RPC, and a `SERVING` health response are different checks. The [gRPC health-checking guide](https://grpc.io/docs/guides/health-checking/) explains the application's responsibility for updating health status.

```mermaid
sequenceDiagram
  participant C as Managed collector
  participant B as Blackbox Exporter
  participant A as Application health service
  participant G as Google managed storage
  C->>B: HTTP GET /probe with module and target
  B->>A: gRPC Health.Check with service name
  A-->>B: RPC result and serving status
  B-->>C: Prometheus probe metrics
  C->>G: Collected samples
```

This walkthrough tests **Blackbox Exporter 0.29.1** locally and checks the Kubernetes example against the **prometheus-engine v0.19.4 PodMonitoring schema**. Cloud ingestion is a separate deployment step.

## Choose the health service deliberately

The `target` is a network address such as `orders.default.svc.cluster.local:50051`. The module's `grpc.service` is the exact string sent inside the health request, such as `orders.v1.Orders`. It is not the Kubernetes Service name.

An empty service string requests overall server health. It does not mean “check every registered service.” Unknown service names return `NOT_FOUND` from the unary `Check` RPC. `SERVICE_UNKNOWN` is associated with the streaming `Watch` contract; do not expect it as the normal response to an unknown `Check` service. See the [health protocol](https://github.com/grpc/grpc-proto/blob/master/grpc/health/v1/health.proto).

| Result from the target | `probe_grpc_status_code` | `probe_success` |
|---|---:|---:|
| `SERVING` response | 0, RPC OK | 1 |
| `NOT_SERVING` response | 0, RPC OK | 0 |
| Unknown service | 5, NOT_FOUND | 0 |
| Health RPC not implemented | 12, UNIMPLEMENTED | 0 |

Blackbox requires `SERVING` for success. RPC code zero alone is insufficient. Its [pinned gRPC prober](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/grpc.go) also exports `probe_grpc_healthcheck_response` with a `serving_status` label.

## Prove the contract locally

Use a disposable directory, Python 3.9 or newer, and the Blackbox 0.29.1 binary on your PATH. Install the pinned test dependencies:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install grpcio==1.76.0 grpcio-health-checking==1.76.0
```

Save this as `server.py`. It exposes a healthy named service, an unhealthy named service, and an unhealthy overall status. A second gRPC server deliberately omits the health implementation.

```python
from concurrent import futures
import grpc
from grpc_health.v1 import health, health_pb2, health_pb2_grpc

server = grpc.server(futures.ThreadPoolExecutor(max_workers=4))
health_service = health.HealthServicer()
health_service.set('', health_pb2.HealthCheckResponse.NOT_SERVING)
health_service.set('orders.v1.Orders', health_pb2.HealthCheckResponse.SERVING)
health_service.set('orders.v1.Maintenance', health_pb2.HealthCheckResponse.NOT_SERVING)
health_pb2_grpc.add_HealthServicer_to_server(health_service, server)
assert server.add_insecure_port('127.0.0.1:50051')

unimplemented = grpc.server(futures.ThreadPoolExecutor(max_workers=2))
assert unimplemented.add_insecure_port('127.0.0.1:50052')
server.start()
unimplemented.start()
try:
    server.wait_for_termination()
except KeyboardInterrupt:
    pass
finally:
    server.stop(0)
    unimplemented.stop(0)
```

This fixture implements health checking, not an Orders business API. The API calls follow the [official Python health implementation](https://github.com/grpc/grpc/blob/v1.76.0/src/python/grpcio_health_checking/grpc_health/v1/health.py).

Save `blackbox.yml`:

```yaml
modules:
  grpc_orders:
    prober: grpc
    timeout: 3s
    grpc: {tls: false, service: orders.v1.Orders}
  grpc_not_serving:
    prober: grpc
    timeout: 3s
    grpc: {tls: false, service: orders.v1.Maintenance}
  grpc_missing:
    prober: grpc
    timeout: 3s
    grpc: {tls: false, service: orders.v1.Unknown}
  grpc_whole_server:
    prober: grpc
    timeout: 3s
    grpc: {tls: false, service: ""}
```

Validate the configuration, then run the two foreground commands in separate terminals from the same directory:

```bash
blackbox_exporter --config.file=blackbox.yml --config.check
.venv/bin/python server.py
```

```bash
blackbox_exporter --config.file=blackbox.yml \
  --web.listen-address=127.0.0.1:19115
```

Once both servers are listening, save and run `check.py` with `python3 check.py`:

```python
from urllib.parse import urlencode
from urllib.request import build_opener, ProxyHandler

opener = build_opener(ProxyHandler({}))
cases = [
    ('grpc_orders', 50051, 1, 0, 'SERVING'),
    ('grpc_not_serving', 50051, 0, 0, 'NOT_SERVING'),
    ('grpc_missing', 50051, 0, 5, None),
    ('grpc_whole_server', 50051, 0, 0, 'NOT_SERVING'),
    ('grpc_orders', 50052, 0, 12, None),
]
for module, port, success, rpc_code, serving in cases:
    query = urlencode({'module': module, 'target': f'127.0.0.1:{port}'})
    with opener.open('http://127.0.0.1:19115/probe?' + query, timeout=5) as response:
        assert response.status == 200
        text = response.read().decode()
    values = {line.split()[0]: float(line.split()[1])
              for line in text.splitlines()
              if line.startswith(('probe_success ', 'probe_grpc_status_code ',
                                  'probe_grpc_healthcheck_response{'))}
    expected = {'probe_success': success, 'probe_grpc_status_code': rpc_code}
    for status in ['UNKNOWN', 'SERVING', 'NOT_SERVING', 'SERVICE_UNKNOWN']:
        key = f'probe_grpc_healthcheck_response{{serving_status="{status}"}}'
        expected[key] = int(status == serving)
    assert values == expected, (module, port, values)
    print(module, port, 'success=', success, 'rpc_code=', rpc_code, 'health=', serving)
```

All five HTTP requests return 200, including failed health probes. The assertions check the probe result, RPC code, and all four health-status gauges instead of treating HTTP success as application health. Stop both foreground processes with Ctrl-C afterward.

```mermaid
flowchart TD
  H[Call Health.Check] --> R{RPC succeeded?}
  R -->|No| E[Inspect RPC code and probe logs]
  E --> F[probe_success is 0]
  R -->|Yes| S{Status is SERVING?}
  S -->|Yes| P[probe_success is 1]
  S -->|No| F
```

## Connect the exporter to managed collection

First enable managed collection and its ingestion permissions using [Google's setup guide](https://docs.cloud.google.com/stackdriver/docs/managed-prometheus/setup-managed). The following assumes an existing `monitoring` namespace and an application reachable at `orders.default.svc.cluster.local:50051` that registers `orders.v1.Orders` in its health service.

For this plaintext example, reuse `blackbox.yml`. Create its ConfigMap:

```bash
kubectl -n monitoring create configmap blackbox-grpc --from-file=blackbox.yml
```

Save `exporter.yaml` and deploy it with `kubectl apply -f exporter.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blackbox-grpc
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels: {app: blackbox-grpc}
  template:
    metadata:
      labels: {app: blackbox-grpc}
    spec:
      containers:
        - name: blackbox
          image: quay.io/prometheus/blackbox-exporter:v0.29.1
          args: ["--config.file=/config/blackbox.yml"]
          ports:
            - name: http-metrics
              containerPort: 9115
          volumeMounts:
            - name: config
              mountPath: /config
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: blackbox-grpc
```

Save `podmonitoring.yaml` and apply it with `kubectl apply -f podmonitoring.yaml`:

```yaml
apiVersion: monitoring.googleapis.com/v1
kind: PodMonitoring
metadata:
  name: grpc-health-orders
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: blackbox-grpc
  endpoints:
    - port: http-metrics
      scheme: http
      path: /probe
      interval: 30s
      timeout: 5s
      params:
        module: [grpc_orders]
        target: ["orders.default.svc.cluster.local:50051"]
      metricRelabeling:
        - action: replace
          targetLabel: probe_target
          replacement: orders.default.svc.cluster.local:50051
```

`PodMonitoring` selects exporter Pods in its namespace; it does not need an exporter Service. Its [endpoint API](https://github.com/GoogleCloudPlatform/prometheus-engine/blob/v0.19.4/doc/api.md#scrapeendpoint) supports `params` as lists of strings. Keep query parameters out of `path`, and use `timeout`, not ServiceMonitor's `scrapeTimeout` field.

The target is fixed for this endpoint. Additional exporter replicas each probe that same address; they do not enumerate the application's backend Pods. Network policies must allow the collector to reach exporter port 9115 and the exporter to reach application port 50051.

The managed collector's `instance` identifies the exporter, so `probe_target` separately identifies the remote endpoint. Query both layers:

```promql
up{namespace="monitoring", job="grpc-health-orders"}
```

```promql
probe_success{namespace="monitoring", job="grpc-health-orders",
  probe_target="orders.default.svc.cluster.local:50051"}
```

`up=1` means the exporter scrape succeeded; `probe_success=0` means the target check failed. With `up=0`, the scrape failed and cannot supply a fresh probe result. Metric relabeling adds `probe_target` to scraped metrics, **not** automatically generated `up`, as documented by [Prometheus](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#metric_relabel_configs). Do not require that label in the `up` selector.

## Enable TLS on the correct connection

For a TLS target, replace the module's `grpc` block and mount the appropriate CA file into the exporter:

```yaml
grpc:
  service: orders.v1.Orders
  tls: true
  tls_config:
    ca_file: /etc/blackbox/certs/ca.crt
    server_name: orders.default.svc.cluster.local
    insecure_skip_verify: false
```

The target remains `host:port`. `grpc.tls` controls the exporter-to-application connection; PodMonitoring's `scheme: http` controls the collector-to-exporter connection. Configure them independently. The certificate must match the expected server name and chain to the configured trust roots. These fields are defined in the [Blackbox configuration reference](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md#grpc_probe).

The local tests also checked a TLS health server with a disposable CA: the correct name succeeded, and a mismatched name failed with verification enabled. The Kubernetes resource passed structural/type checks against the pinned CRD; a scalar `params.target` negative control was rejected. These checks did not exercise Kubernetes admission/CEL, operator reconciliation, or live Google Cloud ingestion. Verify those deployment steps in your environment, then monitor both scrape availability and the application's reported health.
