# Restore Blackbox Target Parameters in a ServiceMonitor

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, Prometheus Operator, Blackbox Exporter, ServiceMonitor, Kubernetes

Description: Repair missing or overwritten Blackbox target parameters in a ServiceMonitor, inspect the actual scrape URL, and reproduce the failure locally.

---

A ServiceMonitor can discover Blackbox Exporter successfully while asking it to probe the wrong address - or no address at all. A `target` label on the discovered endpoint is not automatically a `target` query parameter. Conversely, the absence of `__param_target` from the final target labels is normal.

Start with the actual request URL. Blackbox needs a request resembling `/probe?module=http_2xx&target=https://api.example.test/health`. The address receiving that request is the exporter; the URL inside `target` is the system being tested.

The configuration below follows **Prometheus Operator 0.95.2**. The local tests use **Prometheus 3.16.0** and **Blackbox Exporter 0.29.1**.

## Put the remote URL in endpoint parameters

For a fixed remote URL, save this as `servicemonitor.yaml` and adapt the selectors to your installation:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: blackbox-remote
  namespace: monitoring
  labels:
    monitoring: platform
spec:
  namespaceSelector:
    matchNames: [monitoring]
  selector:
    matchLabels:
      app: blackbox-exporter
  endpoints:
    - port: http
      path: /probe
      interval: 30s
      scrapeTimeout: 10s
      params:
        module: [http_2xx]
        target: ["https://api.example.test/health"]
      relabelings:
        - sourceLabels: [__param_target]
          targetLabel: instance
```

The Prometheus resource must select this ServiceMonitor and its namespace. The selected **Service** must have `app: blackbox-exporter`, a port named `http`, and usable exporter endpoints. The exporter must define the `http_2xx` module. The endpoint `port` is the Service port's name, not a numeric port or a guessed container-port name. These fields are defined by the [Operator Endpoint API](https://prometheus-operator.dev/docs/api-reference/api/#monitoring.coreos.com/v1.Endpoint).

There is no `__address__` rewrite here: Kubernetes discovery already supplies the exporter endpoint. Operator copies `params` into the scrape job and adds endpoint `relabelings` to target relabeling. See the pinned [ServiceMonitor configuration generator](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go).

```mermaid
flowchart LR
  M[ServiceMonitor selector] --> E[Exporter Service endpoints]
  E --> A[Scrape destination is exporter address]
  P[params.target contains remote URL] --> Q[Probe request query]
  A --> R[GET exporter /probe]
  Q --> R
  R --> B[Blackbox probes remote URL]
  B --> O[Probe metrics returned to Prometheus]
```

| Field | What it controls |
|---|---|
| `spec.selector` | Which Services supply discovered endpoints |
| `params.target` | Configured query parameter passed to Blackbox |
| `__param_target` | Internal label that can override the parameter during relabeling |
| `__address__` | Address Prometheus contacts for the scrape |
| `instance` | Public label identifying the resulting series |
| Ordinary label named `target` | A label only; it does not create a query parameter |

## Remove the relabeling rule that overwrites the URL

This rule is useful in some static configurations whose discovered addresses are the *remote targets*. It is wrong for the fixed-URL ServiceMonitor above:

```yaml
relabelings:
  - sourceLabels: [__address__]
    targetLabel: __param_target
```

Here, `__address__` already contains an exporter endpoint. Copying it replaces the configured remote URL. In Prometheus 3.16.0, target labels beginning with `__param_` override the first corresponding configured parameter value when [the scrape URL is constructed](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/target.go).

```mermaid
flowchart TD
  U[Configured remote health URL] --> P[Initial target parameter]
  E[Discovered exporter address] --> W[Copied into __param_target]
  P --> W
  W --> S[Blackbox probes exporter itself]
  S --> G[Self-probe may report success]
  G --> C[Check scrape URL to detect wrong destination]
```

That last step matters: the local test produced `probe_success=1` for the overwritten target because the exporter's own HTTP root responded successfully. A green probe cannot establish that you tested the intended system.

## Inspect the request Prometheus actually sends

Use an accessible Prometheus API endpoint, such as an existing local port-forward. The [Targets API](https://prometheus.io/docs/prometheus/latest/querying/api/#targets) includes `scrapeUrl`, `scrapePool`, health, and the last scrape error:

```bash
curl --noproxy '*' --fail --silent --show-error --max-time 5 \
  'http://127.0.0.1:19090/api/v1/targets?state=active' \
  --output targets.json
```

Save this as `inspect_targets.py`. Adjust `pool` to the actual ServiceMonitor namespace, name, and endpoint index:

```python
import json
from urllib.parse import parse_qs, urlsplit

with open("targets.json") as stream:
    response = json.load(stream)
assert response["status"] == "success"
pool = "serviceMonitor/monitoring/blackbox-remote/0"
targets = [t for t in response["data"]["activeTargets"]
           if t["scrapePool"] == pool]
assert targets, "No active target for the selected ServiceMonitor endpoint"
for target in targets:
    url = urlsplit(target["scrapeUrl"])
    print({
        "exporter": url.netloc,
        "path": url.path,
        "remote_targets": parse_qs(url.query).get("target", []),
        "instance": target["labels"].get("instance"),
        "health": target["health"],
        "last_error": target["lastError"],
    })
```

```bash
python3 inspect_targets.py
```

Internal labels beginning with `__` are removed from the public target label set. Looking for `labels.__param_target` therefore gives the wrong diagnostic. Inspect `scrapeUrl` instead. This is documented in [Prometheus target relabeling](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#relabel_config).

| Observation | Investigate next |
|---|---|
| No active target in this scrape pool | ServiceMonitor selection, Service selection, endpoint availability, or dropped targets |
| Query has no `target` or an empty value | Missing `params.target`, a clearing relabeling rule, or configuration not loaded |
| Query target is the exporter address | An inappropriate `__address__` to `__param_target` copy |
| Correct target, but `probe_success=0` | Module settings and the remote probe's network/application failure |

Blackbox 0.29.1 returns HTTP 400 when the target parameter is empty; an ordinary `target` label does not satisfy [the handler's parameter check](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go). This prevents a successful scrape rather than producing an ordinary failed-probe result.

## Reproduce the request locally

In a disposable directory, use the verified versions above with `python3`, `blackbox_exporter`, `prometheus`, and `promtool` on your PATH. Start a local target in terminal one:

```bash
mkdir -p lab-target
printf 'ok\n' > lab-target/fast
python3 -m http.server 18080 --bind 127.0.0.1 --directory ./lab-target
```

Save `blackbox.yml`:

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 2s
```

In terminal two, from the same directory:

```bash
blackbox_exporter --config.file=blackbox.yml --config.check
blackbox_exporter --config.file=blackbox.yml \
  --web.listen-address=127.0.0.1:19115
```

Save `lab-prometheus.yml`. This is a hand-written local equivalent of the relevant scrape settings; static discovery stands in for the exporter endpoint discovered by Kubernetes:

```yaml
global:
  scrape_interval: 5s
  scrape_timeout: 3s
scrape_configs:
  - job_name: serviceMonitor/monitoring/blackbox-remote/0
    metrics_path: /probe
    params:
      module: [http_2xx]
      target: ["http://127.0.0.1:18080/fast"]
    static_configs:
      - targets: ["127.0.0.1:19115"]
    relabel_configs:
      - source_labels: [__param_target]
        target_label: instance
```

In terminal three:

```bash
promtool check config lab-prometheus.yml
prometheus --config.file=lab-prometheus.yml \
  --storage.tsdb.path=./lab-data \
  --web.listen-address=127.0.0.1:19090
```

After a completed scrape, run the Targets API command and inspector above. Expect exporter `127.0.0.1:19115`, path `/probe`, remote target `http://127.0.0.1:18080/fast`, matching `instance`, and health `up`. Stop all three foreground processes with Ctrl-C when finished.

The local controls also confirmed that removing `params.target` causes HTTP 400, while inserting the bad relabel rule makes the target the exporter itself. The ServiceMonitor passed structural/type checks against the pinned Operator CRD; a scalar `params.target` was rejected because the field requires an array. These checks did not run Kubernetes admission or Operator reconciliation.

An array does **not** mean multiple probes: Blackbox reads the first `target` parameter, and a list does not create extra discovered targets. Multiple exporter endpoints can also repeat the same configured remote probe. For an independently managed list of remote URLs, use the [Probe CRD approach](https://oneuptime.com/blog/post/2026-08-27-servicemonitor-cannot-probe-arbitrary-urls-use-probe-crd/view). For this fixed-target repair, keep one target value and verify both addresses in the actual scrape URL.
