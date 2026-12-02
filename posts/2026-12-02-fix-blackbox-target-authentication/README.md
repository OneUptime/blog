# Fix Blackbox Target 401s Caused by Misplaced Credentials

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Authentication, Monitoring, Observability

Description: Separate exporter authentication from target authentication, place credentials in the correct Blackbox module, and verify both HTTP connections locally.

---

Adding `basic_auth` to a Prometheus scrape job authenticates Prometheus to the address it scrapes. In a Blackbox job, that address is usually **Blackbox Exporter**, not the application named by the `target` parameter.

The exporter makes a separate HTTP request to the application. Configure that request's credentials under `modules.<module>.http` in `blackbox.yml`. Scrape credentials are not automatically forwarded.

This guide uses **Blackbox Exporter 0.29.1** and **Prometheus 3.16.0**, with disposable credentials and loopback endpoints.

## Identify which request returned 401

```mermaid
sequenceDiagram
  participant P as Prometheus
  participant B as Blackbox Exporter
  participant T as Protected target
  P->>B: GET /probe with scrape credentials
  Note over B: Construct a separate HTTP client from module settings
  B->>T: GET /health with module credentials
  T-->>B: Target HTTP status
  B-->>P: Probe metrics
```

For the simple modules and complete responses used in this lab, distinguish these outcomes:

| Result | `up` | `probe_http_status_code` | `probe_success` |
|---|---:|---:|---:|
| Exporter's `/probe` request rejected with 401 | 0 | No fresh probe result | No fresh probe result |
| Exporter answered, but target returned 401 | 1 | 401 | 0 |
| Exporter answered and authenticated target returned 200 | 1 | 200 | 1 |

Check the Prometheus target's last scrape error when `up=0`. With `up=1`, inspect the probe metrics for that job and instance. A 401 in `probe_http_status_code` describes the probed HTTP response, not the status of Prometheus's scrape request.

Prometheus documents scrape authentication in its [HTTP configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#http_config). Blackbox's [HTTP prober](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go) builds its client from the module configuration and creates a new outgoing request.

## Put target credentials in the module

The relevant path for Basic authentication is `modules.http_target_auth.http.basic_auth`. Use a readable secret file rather than embedding a production password in YAML. For the lab, save this as `blackbox.yml`:

```yaml
modules:
  http_without_auth:
    prober: http
    timeout: 2s
    http:
      valid_status_codes: [200]
      follow_redirects: false
  http_target_auth:
    prober: http
    timeout: 2s
    http:
      valid_status_codes: [200]
      follow_redirects: false
      basic_auth:
        username: monitoring
        password_file: ./secrets/target-password
```

The first module is the failing control. The second authenticates the target. Both require 200 and disable redirects so a redirect to a login page cannot obscure this experiment.

For a Bearer-protected target, replace the `basic_auth` block under `http` with:

```yaml
authorization:
  type: Bearer
  credentials_file: /etc/blackbox/secrets/target-token
```

The token file contains the token, without the `Bearer ` prefix. Do not configure `basic_auth` and `authorization` together. The [Blackbox configuration reference](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md) defines these fields; its pinned [Prometheus common HTTP client](https://github.com/prometheus/common/blob/v0.72.1/config/http_config.go) enforces mutually exclusive authentication settings.

Mount the target secret into the **exporter** process or container. A secret mounted only into Prometheus cannot satisfy the exporter's file path. Use HTTPS for real credential-bearing connections and restrict who can invoke credentialed modules or choose their target URLs.

## Reproduce the misplaced-credential failure

Run the lab in a new disposable directory, with `python3`, `blackbox_exporter`, `prometheus`, and `promtool` on your PATH. All credentials below are deliberately fake; do not substitute real ones into this HTTP-only lab.

```bash
umask 077
mkdir -p secrets
printf 'dummy-target-password\n' > secrets/target-password
```

Save this as `target.py`. It logs whether authentication was present and accepted, without printing its value:

```python
import base64
import hmac
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
from urllib.parse import parse_qs, urlsplit

password = Path('secrets/target-password').read_text().strip()
expected = 'Basic ' + base64.b64encode(
    ('monitoring:' + password).encode()).decode()

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        url = urlsplit(self.path)
        if url.path != '/health':
            self.send_error(404)
            return
        supplied = self.headers.get('Authorization', '')
        accepted = hmac.compare_digest(supplied, expected)
        print(json.dumps({
            'case': parse_qs(url.query).get('case', ['manual'])[0],
            'auth_present': bool(supplied),
            'authorized': accepted,
        }), flush=True)
        self.send_response(200 if accepted else 401)
        if not accepted:
            self.send_header('WWW-Authenticate', 'Basic realm="lab"')
        self.end_headers()
        self.wfile.write(b'ok\n' if accepted else b'unauthorized\n')

    def log_message(self, *_):
        pass

ThreadingHTTPServer(('127.0.0.1', 18080), Handler).serve_forever()
```

Start it in terminal one:

```bash
python3 target.py
```

From the same directory in terminal two, check and start the exporter:

```bash
blackbox_exporter --config.file=blackbox.yml --config.check
blackbox_exporter --config.file=blackbox.yml \
  --web.listen-address=127.0.0.1:19115
```

Save this as `prometheus.yml`. The `case` query parameter only labels the target server's diagnostic log:

```yaml
global:
  scrape_interval: 5s
  scrape_timeout: 3s
scrape_configs:
  - job_name: auth_misplaced
    metrics_path: /probe
    params:
      module: [http_without_auth]
      target: ["http://127.0.0.1:18080/health?case=misplaced"]
    basic_auth:
      username: monitoring
      password_file: ./secrets/target-password
    static_configs:
      - targets: ["127.0.0.1:19115"]
    relabel_configs:
      - source_labels: [__param_target]
        target_label: instance
  - job_name: auth_correct
    metrics_path: /probe
    params:
      module: [http_target_auth]
      target: ["http://127.0.0.1:18080/health?case=correct"]
    static_configs:
      - targets: ["127.0.0.1:19115"]
    relabel_configs:
      - source_labels: [__param_target]
        target_label: instance
```

The exporter is intentionally open on loopback. `auth_misplaced` sends the target password to that exporter but selects a module with no target authentication. `auth_correct` selects the authenticated module and needs no scrape credentials in this lab.

In terminal three:

```bash
promtool check config prometheus.yml
prometheus --config.file=prometheus.yml \
  --storage.tsdb.path=./lab-data \
  --web.listen-address=127.0.0.1:19090
```

After both jobs complete a scrape, save and run this as `check.py` in another terminal:

```python
import json
from urllib.parse import urlencode
from urllib.request import build_opener, ProxyHandler

expected = {
    'up': {'auth_misplaced': 1, 'auth_correct': 1},
    'probe_success': {'auth_misplaced': 0, 'auth_correct': 1},
    'probe_http_status_code': {'auth_misplaced': 401, 'auth_correct': 200},
}
opener = build_opener(ProxyHandler({}))
for metric, wanted in expected.items():
    query = metric + '{job=~"auth_.*"}'
    url = 'http://127.0.0.1:19090/api/v1/query?' + urlencode({'query': query})
    with opener.open(url, timeout=5) as response:
        result = json.load(response)
    assert result['status'] == 'success'
    actual = {row['metric']['job']: float(row['value'][1])
              for row in result['data']['result']}
    assert actual == wanted, (metric, actual)
    print(metric, actual)
```

```bash
python3 check.py
```

In the target log, `misplaced` has `auth_present: false`; `correct` has both booleans true. This establishes the missing target header directly, rather than assuming a 401 proves why authentication failed. Stop all three foreground processes with Ctrl-C afterward.

## Keep exporter authentication separate

If Blackbox itself requires authentication through `--web.config.file` or a reverse proxy, retain the necessary Prometheus scrape credentials. Add the target credentials to the module independently. Blackbox's web authentication protects `/probe`, `/metrics`, and the UI; see the [exporter authentication documentation](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/README.md#tls-and-basic-authentication).

```mermaid
flowchart TD
  S[Check the failing job] --> U{Scrape up equals one?}
  U -->|No and last error is 401| E[Fix Prometheus to exporter authentication]
  U -->|Yes and probe status is 401| T[Check target credentials in the selected module]
  E --> R[Repeat the scrape]
  T --> R
  R --> C[Require the intended successful target response]
```

Additional local controls confirmed that an incorrect module password still produces target 401, while missing exporter credentials produces `up=0` and no request to the target. Configuring both layers correctly succeeds. The Basic-auth flow was exercised end to end; the Bearer alternative was configuration-checked. No production endpoint, external identity provider, TLS deployment, or Kubernetes secret mount was tested.

If the corrected module still returns 401, verify the selected module, loaded configuration, secret-file access, username or token requirements, and actual target URL. Do not add 401 to `valid_status_codes` to repair an authenticated availability check: that would declare the rejected request successful.
