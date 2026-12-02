# Align Blackbox Probe Deadlines with Prometheus Scrape Timeouts

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Monitoring, Observability

Description: Calculate Blackbox Exporter's effective probe budget, reproduce scrape-timeout headers locally, and distinguish a failed probe from a failed scrape.

---

A Blackbox probe can succeed when called with curl and time out when Prometheus calls the same module. Prometheus supplies its scrape timeout in an HTTP header. The exporter subtracts an offset and applies the module's timeout cap before starting the probe.

Increasing the module timeout alone cannot extend a smaller scrape-derived budget. Check the returned `probe_timeout_seconds` before changing settings.

The examples below were validated with **Blackbox Exporter 0.29.1** and **Prometheus 3.16.0**, using only loopback targets.

## Calculate the budget the exporter actually uses

| Setting | Where it belongs | Role |
|---|---|---|
| `scrape_timeout` | Prometheus scrape job | Deadline for obtaining the scrape response |
| `--timeout-offset` | Exporter startup flag | Seconds subtracted from the advertised scrape timeout; default `0.5` |
| `timeout` | Blackbox module | Optional cap on the probe's budget |

Prometheus sends `X-Prometheus-Scrape-Timeout-Seconds` with the configured timeout in seconds. This is a header on the request **to the exporter**, not a module header sent to the target. The [Prometheus scraper source](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go) sets it automatically.

For ordinary positive settings, with header value `H` greater than a nonnegative offset `O` and a positive module cap `M`:

```text
probe budget = min(H - O, M)
```

With no module cap, the budget is `H - O`. The [0.29.1 handler](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go) computes this value and exposes it as `probe_timeout_seconds`; the [startup defaults](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go) define the offset.

```mermaid
flowchart LR
    H[Scrape timeout 10 seconds] --> S[Subtract offset 0.5 seconds]
    S --> R[Remaining budget 9.5 seconds]
    M[Module cap 8 seconds] --> C[Choose the smaller budget]
    R --> C
    C --> P[Probe budget 8 seconds]
    P --> O[Return metrics before the caller gives up]
```

The offset leaves room for work around the probe, but is not a delivery guarantee. The header carries a configured duration, not a continuously updated remaining deadline. Transport delays, response handling, or an earlier cancellation of the incoming request can still prevent Prometheus from receiving metrics.

Direct curl normally sends no timeout header. In this release, an absent or zero header starts from `120` seconds: an uncapped module therefore reports `119.5` with the default offset. A module capped at eight seconds still reports eight. Curl's own `--max-time` limits the caller; it does not populate the Prometheus header.

Do not extrapolate the formula to malformed or undersized headers. In 0.29.1, a header such as `bad` returns HTTP 500, while `H - O < 0` falls back to the module's configured timeout. Keep real scrape budgets comfortably above the offset rather than relying on those branches.

## Reproduce the difference with a delayed local target

Use the appropriate binary from the [0.29.1 release](https://github.com/prometheus/blackbox_exporter/releases/tag/v0.29.1), checking its archive against the published SHA-256 checksum. Run this lab in a disposable directory with ports `18080` and `19115` available.

Save this as `blackbox.yml`:

```yaml
modules:
  http_budget:
    prober: http
    timeout: 8s
  http_short:
    prober: http
    timeout: 1s
  http_uncapped:
    prober: http
```

Save this target as `target.py`. `/slow` waits three seconds before sending headers, while `/fast` responds immediately:

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import time

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/slow":
            time.sleep(3)
        elif self.path != "/fast":
            self.send_error(404)
            return
        try:
            self.send_response(200)
            self.send_header("Content-Length", "2")
            self.end_headers()
            self.wfile.write(b"ok")
        except (BrokenPipeError, ConnectionResetError):
            pass  # Expected when a timed-out probe closes its connection.

    def log_message(self, *args):
        pass

server = ThreadingHTTPServer(("127.0.0.1", 18080), Handler)
try:
    server.serve_forever()
finally:
    server.server_close()
```

Validate the module file, then start the target and exporter in separate terminals:

```bash
blackbox_exporter --config.file=blackbox.yml --config.check
python3 target.py
```

```bash
blackbox_exporter --config.file=blackbox.yml \
  --web.listen-address=127.0.0.1:19115 \
  --log.prober=debug
```

`--log.prober=debug` enables the detailed probe log, including its calculated timeout. Adding `debug=true` to a request exposes that log and the metrics; it does not independently raise the logging level. This distinction is documented in the [exporter's logging guide](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/README.md#controlling-log-level-for-probe-logs).

In another terminal, compare the same slow endpoint under three budgets:

```bash
curl --noproxy '*' --fail --silent --show-error --get --max-time 10 \
  'http://127.0.0.1:19115/probe' \
  --data-urlencode 'module=http_budget' \
  --data-urlencode 'target=http://127.0.0.1:18080/slow' \
  --data-urlencode 'debug=true' --output slow-direct.txt

curl --noproxy '*' --fail --silent --show-error --get --max-time 10 \
  'http://127.0.0.1:19115/probe' \
  --header 'X-Prometheus-Scrape-Timeout-Seconds: 2' \
  --data-urlencode 'module=http_budget' \
  --data-urlencode 'target=http://127.0.0.1:18080/slow' \
  --data-urlencode 'debug=true' --output slow-header.txt

curl --noproxy '*' --fail --silent --show-error --get --max-time 10 \
  'http://127.0.0.1:19115/probe' \
  --header 'X-Prometheus-Scrape-Timeout-Seconds: 10' \
  --data-urlencode 'module=http_short' \
  --data-urlencode 'target=http://127.0.0.1:18080/slow' \
  --data-urlencode 'debug=true' --output short-module.txt
```

| Request | Effective budget | `probe_success` | Target HTTP status |
|---|---:|---:|---:|
| Direct request, eight-second module | 8 | 1 | 200 |
| Two-second header, eight-second module | 1.5 | 0 | 0 |
| Ten-second header, one-second module | 1 | 0 | 0 |

The failed probes still return a successful HTTP response **from the exporter**. Status zero in these target-probe metrics reflects timeout before target headers arrived. Check the recorded values instead of treating curl's exit status as probe success.

Save this as `verify.py`, then run `python3 verify.py`:

```python
from pathlib import Path
import re

expected = {
    "slow-direct.txt": (8, 1, 200),
    "slow-header.txt": (1.5, 0, 0),
    "short-module.txt": (1, 0, 0),
}
names = ("probe_timeout_seconds", "probe_success", "probe_http_status_code")
for filename, values in expected.items():
    text = Path(filename).read_text()
    actual = tuple(float(re.search(r"^" + name + r" ([^\s]+)$",
                                   text, re.MULTILINE).group(1))
                   for name in names)
    assert actual == values, (filename, actual)
    if values[1] == 0:
        assert "context deadline exceeded" in text
print("Probe budgets and outcomes match")
```

These assertions check configured budgets and outcomes, not exact elapsed times that can vary with scheduling.

## Check the actual Prometheus scrape

This lab configuration deliberately gives the slow target too little time. Save it as `prometheus.yml`:

```yaml
global:
  scrape_interval: 10s
scrape_configs:
  - job_name: blackbox-lab
    scrape_timeout: 2s
    metrics_path: /probe
    params:
      module: [http_budget]
    static_configs:
      - targets:
          - http://127.0.0.1:18080/fast
          - http://127.0.0.1:18080/slow
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:19115
```

```bash
promtool check config prometheus.yml
```

Prometheus requires `scrape_timeout <= scrape_interval`; equal values are permitted. In the local test, changing the timeout to eleven seconds while retaining this ten-second interval failed configuration validation. See the [scrape configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config).

Start Prometheus 3.16.0 in a third terminal, using a fresh data directory inside the disposable lab directory:

```bash
prometheus --config.file=prometheus.yml \
  --storage.tsdb.path=./lab-data \
  --web.listen-address=127.0.0.1:19090
```

Once Prometheus reports that it is ready, allow two scrape intervals and query the three metrics together. Keep the target and exporter running:

```bash
sleep 20
curl --noproxy '*' --fail --silent --show-error --get --max-time 5 \
  'http://127.0.0.1:19090/api/v1/query' \
  --data-urlencode 'query={job="blackbox-lab",__name__=~"up|probe_success|probe_timeout_seconds"}' \
  --output scrape-results.json
python3 -m json.tool scrape-results.json
```

Inspect each result's `metric.__name__`, `metric.instance`, and `value[1]`; the second element of `value` is the sample value encoded as a string. Empty results mean the observations are not available yet, not that their values are zero.

Actual Prometheus 3.16.0 scrapes of this setup produced `up=1` for both targets, `probe_success=1` for `/fast`, `probe_success=0` for `/slow`, and `probe_timeout_seconds=1.5` for both.

```mermaid
sequenceDiagram
    participant P as Prometheus
    participant E as Blackbox Exporter
    participant T as Slow local target
    P->>E: Scrape with timeout header 2 seconds
    E->>T: Probe with budget 1.5 seconds
    Note over T: Waits 3 seconds before headers
    E-->>P: Metrics report probe_success 0
    P->>P: Successful scrape records up 1
```

If the scrape itself fails, `up=0` describes that separate failure, and a fresh set of probe metrics may be unavailable. Inspect the scrape error instead of assuming every failure should arrive as `probe_success=0`.

Stop all three lab processes with Ctrl-C when finished. The validation used controlled local HTTP responses; it did not test production DNS, TLS, proxies, or network latency.

For deployment, choose the acceptable target-probe deadline first, allow additional scrape budget for the surrounding work, and keep the scrape timeout within the interval. Verify the loaded module and the reported budget using the same header as the real scrape. If an eight-second module still reports `1.5`, extending the module again will not resolve the smaller scrape budget.
