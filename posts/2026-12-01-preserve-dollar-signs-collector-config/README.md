# Preserve Dollar Signs in Collector Passwords and Relabel Rules

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Prometheus, Configuration, Authentication

Description: Preserve literal dollar signs through Collector configuration expansion, verify Prometheus capture groups, and test password-file authentication locally.

A password works in a direct request but fails from the Collector. A Prometheus replacement that worked in `prometheus.yml` becomes an invalid environment-variable reference when copied into a receiver configuration. Both problems start with the same character, but they involve different parsers.

The useful question is which parser sees the dollar sign next. This guide checks **Collector Contrib 0.166.0** with fake credentials and a local Prometheus target. It covers configuration resolution and actual authenticated scraping, without contacting an external backend.

## Follow the value through each parser

YAML quotes delimit a string; they do not disable the Collector's configuration resolver. A shell, Compose file, or Helm template can also transform text before the Collector starts.

```mermaid
flowchart LR
    S[Source text and supplied values] --> R[Optional shell or deployment rendering]
    R --> C[File and environment seen by Collector]
    C --> E[Collector reference expansion and dollar unescaping]
    E --> P[Prometheus replacement parser]
    E --> A[Authentication configuration]
```

[Issue 8215](https://github.com/open-telemetry/opentelemetry-collector/issues/8215) reported a password containing a dollar sign on Collector 0.81.0. It was closed by the [expandconverter deprecation change](https://github.com/open-telemetry/opentelemetry-collector/pull/10510) in August 2024. That historical report does not establish current behavior.

In 0.166.0, [reference expansion](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/expand.go) processes braced references such as `${env:LAB_PASSWORD}` recursively. The [resolver's final unescaping step](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/resolver.go) replaces each `$$` pair with `$`. Retrieved environment values pass through those steps too.

These fake-password cases were checked against the pinned executable. For the last two rows, `LAB_OTHER` contained `expanded`:

| Value supplied through an environment variable | Resolved password value |
| --- | --- |
| `p@s$w0rd` | `p@s$w0rd` |
| `p@$$word` | `p@$word` |
| `p@$$$$word` | `p@$$word` |
| `p@${env:LAB_OTHER}` | `p@expanded` |
| `p@$${env:LAB_OTHER}` | `p@${env:LAB_OTHER}` |

Environment injection therefore does not make a password opaque to configuration processing. Keep the actual credential separate from any representation prepared for this resolver; changing that representation should not change the credential expected by the server.

## Give Prometheus the replacement string it expects

The [Prometheus receiver documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/prometheusreceiver/README.md) recommends escaping dollar signs with `$$`. Prometheus then interprets the resolved replacement: capture groups use `$1` or `${1}`, while its [replacement expansion](https://github.com/prometheus/prometheus/blob/v0.316.0/model/relabel/relabel.go) uses Go-style rules, where [`$$` emits a literal dollar](https://pkg.go.dev/regexp#Regexp.Expand).

For a configuration file read directly by the Collector:

| YAML replacement | After Collector resolution | Prometheus result |
| --- | --- | --- |
| `'$$1'` | `$1` | Capture group 1 |
| `'$${1}'` | `${1}` | Capture group 1 |
| `'$$$$5'` | `$$5` | Literal `$5` |
| `'${1}'` | Resolution fails in this version | Invalid environment-variable name |

The pinned version also preserved an unbraced `$1` directly. The explicitly escaped forms above follow the receiver's guidance and make the intended boundary clear. Single YAML quotes around `${1}` do not prevent Collector expansion.

```mermaid
flowchart TD
    F[Collector configuration file] --> C[Collector resolves replacement strings]
    C --> G[Capture-group replacement]
    C --> L[Escaped literal-dollar replacement]
    G --> V[Copy the matched route value]
    L --> D[Write a label containing a dollar sign]
    V --> O[Inspect exported metric attributes]
    D --> O
```

## Keep password contents outside configuration expansion

For Prometheus scraping, `basic_auth.password_file` lets the HTTP client read the credential after configuration resolution. This differs from `password: ${file:...}`, which brings file contents into the Collector's configuration-expansion path.

The receiver's [pinned dependencies](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/prometheusreceiver/go.mod) use `prometheus/common` 0.74.0. Its [file-secret reader](https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go) preserves dollar sequences but trims leading and trailing whitespace, including a trailing newline. It is not an arbitrary byte-preserving reader. Configure only one password source; `password` and `password_file` are mutually exclusive.

Use this approach when the component supports it. Other receivers and exporters have their own credential options; `password_file` is not a universal Collector setting.

## Test authentication and relabeling together

Use Python 3 and the Contrib 0.166.0 executable, available as `otelcol-contrib` on your path. Create a fresh directory and use an unused loopback port:

```bash
probe_dir=$(mktemp -d /tmp/otel-dollar-probe.XXXXXX)
cd "$probe_dir"
otelcol-contrib --version
```

Save `target.py`. It creates a public dummy password containing all three troublesome patterns, checks the incoming Basic authentication value, and prints only whether it matched:

```python
import base64
import hmac
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path

password = 'p@$$word-${not_a_variable}-$1'
Path('password.txt').write_text(password)
expected = 'Basic ' + base64.b64encode(('lab:' + password).encode()).decode()

class Target(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def do_GET(self):
        matched = hmac.compare_digest(self.headers.get('Authorization', ''), expected)
        print('authentication matched:', matched, flush=True)
        body = (b'# TYPE dollar_probe gauge\n'
                b'dollar_probe{route="checkout"} 1\n') if matched else b''
        self.send_response(200 if matched else 401)
        self.send_header('Content-Type', 'text/plain; version=0.0.4')
        self.send_header('Content-Length', str(len(body)))
        self.end_headers()
        self.wfile.write(body)

HTTPServer(('127.0.0.1', 24567), Target).serve_forever()
```

Save `collector.yaml` exactly as shown. If generating it with a shell heredoc, use a quoted delimiter such as `<<'YAML'` so the shell leaves its dollar signs alone.

```yaml
receivers:
  prometheus:
    config:
      scrape_configs:
        - job_name: dollar-probe
          scrape_interval: 1s
          scrape_timeout: 500ms
          static_configs:
            - targets: ['127.0.0.1:24567']
          basic_auth:
            username: lab
            password_file: ./password.txt
          metric_relabel_configs:
            - source_labels: [route]
              regex: '(.+)'
              target_label: copied_route
              replacement: '$${1}'
            - target_label: literal_price
              replacement: '$$$$5'
exporters:
  file/probe:
    path: ./metrics.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    metrics:
      receivers: [prometheus]
      exporters: [file/probe]
```

Run `python3 target.py` in one terminal. In another terminal, change to the same directory and inspect the resolved replacement strings before starting the Collector:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib print-config --config=collector.yaml --format=json > effective.json
python3 - <<'PY'
import json
from pathlib import Path
config = json.loads(Path('effective.json').read_text())
job = config['receivers']['prometheus']['config']['scrape_configs'][0]
assert [rule['replacement'] for rule in job['metric_relabel_configs']] == ['${1}', '$$5']
print('Resolved replacement strings matched')
PY
otelcol-contrib --config=collector.yaml
```

Wait for `authentication matched: True` and a nonempty `metrics.jsonl`, allowing up to 30 seconds for this small test. Stop both processes with Ctrl-C. If no successful scrape appeared, inspect the local logs before continuing. Save and run this as `check.py` in the same directory:

```python
import json
from pathlib import Path

points = []
for line in Path('metrics.jsonl').read_text().splitlines():
    document = json.loads(line)
    for resource in document.get('resourceMetrics', []):
        for scope in resource.get('scopeMetrics', []):
            for metric in scope.get('metrics', []):
                if metric['name'] == 'dollar_probe':
                    points.extend(metric['gauge']['dataPoints'])
assert points, 'No successful dollar_probe scrape was captured'
for point in points:
    attrs = {item['key']: item['value'] for item in point['attributes']}
    assert attrs['copied_route'] == {'stringValue': 'checkout'}
    assert attrs['literal_price'] == {'stringValue': '$5'}
print('Authentication succeeded and both replacement values matched')
```

The local 0.166.0 test passed these assertions. Validation alone would not prove the password authenticated or the replacement produced the intended label. The test used synthetic data and loopback traffic; it did not exercise a deployment chart or a remote secret provider.

## Check deployment rendering separately

[Docker Compose interpolation](https://docs.docker.com/reference/compose-file/interpolation/) processes dollar syntax in Compose values and uses `$$` to preserve a dollar for a later consumer. Inline Collector configuration can therefore have another expansion stage. A separate bind-mounted configuration file does not acquire that stage merely because Compose mounts it.

Helm's [dollar variables](https://helm.sh/docs/chart_template_guide/variables/) belong to Go template actions. Their existence does not mean every dollar in plain YAML needs doubling. With fake values, inspect the configuration produced by [`helm template`](https://helm.sh/docs/chart_template_guide/debugging/) or `docker compose config`, then run the Collector's own checks on the actual configuration it will read.

Keep real credentials out of diagnostic output. Assert the non-secret replacement strings, test authentication with a disposable credential, and compare the final metric attributes. Those three checks locate the transformation without relying on one escaping rule for every deployment.
