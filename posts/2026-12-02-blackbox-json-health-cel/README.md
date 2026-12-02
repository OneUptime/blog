# Validate JSON Health Responses with Blackbox Exporter CEL

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, CEL, JSON, API Monitoring

Description: Validate parsed JSON health fields with Blackbox Exporter CEL checks, test both failure polarities, and distinguish configuration errors from probe failures.

---

A health endpoint can return HTTP 200 while its JSON says the application is not ready. Blackbox Exporter's CEL checks let you evaluate the parsed response instead of matching its serialized text with a regular expression.

CEL body checks were introduced in [Blackbox 0.27.0](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CHANGELOG.md). The examples here were executed with **0.29.1** against a local HTTP fixture. They check a specific health contract, not an arbitrary JSON schema.

## Choose the failure polarity

Blackbox exposes the decoded JSON as **`body`**, not `response` or `request`. Objects become maps, arrays become lists, and nested values retain their JSON-derived types. The [configuration reference](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md#http_probe) defines two scalar expression settings:

| Setting | Expression is `true` | Expression is `false` |
|---|---|---|
| `fail_if_body_json_matches_cel` | Fail | Continue |
| `fail_if_body_json_not_matches_cel` | Continue | Fail |

Malformed JSON, evaluation errors, and nonboolean results fail either check. When both settings are present, the forbidden condition must be false **and** the required condition must be true. Passing CEL still does not override another failed probe check.

```mermaid
flowchart TD
  B[Response body] --> J{Valid JSON?}
  J -->|No| F[Fail the probe]
  J -->|Yes| D{Forbidden condition is false?}
  D -->|No or evaluation error| F
  D -->|Yes| R{Required condition is true?}
  R -->|No or evaluation error| F
  R -->|Yes| C[CEL checks pass]
```

## Express a small health contract

Suppose the application reports readiness, maintenance mode, and queue backlog:

```json
{"status":"ok","ready":true,"backlog":2,"maintenance":false}
```

For this example, healthy means `status` is `"ok"`, `ready` is boolean true, `backlog` is a number between 0 and 100 inclusive, and `maintenance` is boolean false. All four fields are required; additional fields are allowed.

Save this as `blackbox.yml`:

```yaml
modules:
  json_health:
    prober: http
    timeout: 3s
    http:
      valid_status_codes: [200]
      follow_redirects: false
      headers:
        Accept: application/json
      fail_if_header_not_matches:
        - header: Content-Type
          regexp: '^application/json(;.*)?$'
          allow_missing: false
      fail_if_body_json_matches_cel: >-
        type(body) == map && has(body.maintenance) &&
        body.maintenance == true
      fail_if_body_json_not_matches_cel: >-
        type(body) == map &&
        has(body.status) && body.status == "ok" &&
        has(body.ready) && type(body.ready) == bool && body.ready &&
        has(body.backlog) && type(body.backlog) == double &&
        body.backlog >= 0.0 && body.backlog <= 100.0 &&
        has(body.maintenance) && type(body.maintenance) == bool
```

The first expression vetoes maintenance mode. The second requires the healthy fields and types. `has(...)` checks presence; it does not prove that a present value is non-null or has the expected type. The explicit type checks make those requirements visible. These operators are part of the [CEL language definition](https://github.com/cel-expr/cel-spec/blob/master/doc/langdef.md).

In this release, Blackbox decodes JSON through Go's `json.Unmarshal` into `any`. JSON numbers therefore become `float64`, exposed to CEL as `double`, including a literal such as `2`. The example uses `0.0` and `100.0` accordingly. This is suitable for the small backlog range; do not use it to compare large numeric identifiers exactly. See [Go's decoding rules](https://pkg.go.dev/encoding/json#Unmarshal).

The response-header assertion is independent of JSON parsing. `Accept: application/json` requests a representation; it does not verify what the server returned.

## Run positive and negative responses

Use a disposable directory, Python 3, and the Blackbox 0.29.1 binary on your PATH. Save this as `app.py`:

```python
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

healthy = {'status': 'ok', 'ready': True, 'backlog': 2, 'maintenance': False}
cases = {
    '/ok': healthy,
    '/reordered': b'{ "maintenance":false, "backlog":2.0, "ready":true, "status":"ok", "extra":"allowed" }',
    '/not-ready': {**healthy, 'ready': False},
    '/missing': {'status': 'ok', 'backlog': 2, 'maintenance': False},
    '/wrong-type': {**healthy, 'ready': 'true'},
    '/null-ready': {**healthy, 'ready': None},
    '/busy': {**healthy, 'backlog': 101},
    '/backlog-string': {**healthy, 'backlog': '2'},
    '/maintenance': {**healthy, 'maintenance': True},
    '/malformed': b'{"status":',
    '/html': b'<h1>OK</h1>',
    '/array': [],
    '/null': None,
    '/wrong-header': healthy,
    '/http503': healthy,
}

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path not in cases:
            self.send_error(404)
            return
        payload = cases[self.path]
        body = payload if isinstance(payload, bytes) else json.dumps(payload).encode()
        self.send_response(503 if self.path == '/http503' else 200)
        self.send_header('Content-Type', 'text/plain' if self.path == '/wrong-header' else 'application/json')
        self.send_header('Content-Length', str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *_):
        pass

ThreadingHTTPServer(('127.0.0.1', 18080), Handler).serve_forever()
```

Start the application in one terminal:

```bash
python3 app.py
```

Validate and start the exporter in another terminal from the same directory:

```bash
blackbox_exporter --config.file=blackbox.yml --config.check
blackbox_exporter --config.file=blackbox.yml \
  --web.listen-address=127.0.0.1:19115
```

Once both processes are listening, save the following as `check.py` and run `python3 check.py`:

```python
from urllib.parse import urlencode
from urllib.request import build_opener, ProxyHandler

opener = build_opener(ProxyHandler({}))
cases = [('/ok', 200, 1, 0), ('/reordered', 200, 1, 0)]
cases += [(path, 200, 0, 1) for path in [
    '/not-ready', '/missing', '/wrong-type', '/null-ready', '/busy',
    '/backlog-string', '/maintenance', '/malformed', '/html', '/array', '/null',
]]
cases += [('/wrong-header', 200, 0, 0), ('/http503', 503, 0, 0)]
for path, status, success, cel_failed in cases:
    query = urlencode({'module': 'json_health',
                       'target': 'http://127.0.0.1:18080' + path})
    with opener.open('http://127.0.0.1:19115/probe?' + query, timeout=5) as response:
        assert response.status == 200
        text = response.read().decode()
    metrics = {line.split()[0]: float(line.split()[1])
               for line in text.splitlines()
               if line.startswith(('probe_http_status_code ', 'probe_success ',
                                   'probe_failed_due_to_cel '))}
    expected = {'probe_http_status_code': status, 'probe_success': success,
                'probe_failed_due_to_cel': cel_failed}
    assert metrics == expected, (path, metrics)
    print(path, metrics)
```

The reordered JSON passes despite whitespace, field-order, numeric-spelling, and extra-field changes. Boolean `"true"` and numeric `"2"` strings fail. Valid JSON arrays and null also fail because this contract requires an object.

Every `/probe` request in this fixture returns HTTP 200. That only means the exporter returned a metrics response. The assertions check `probe_success`, the target's HTTP status, and the CEL failure gauge.

## Separate expression errors from unhealthy responses

The [configuration loader](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go) compiles expressions with `body` declared as a dynamic type. Compilation cannot verify the fields and types of every future response.

These additional controls were tested against the healthy response above:

| Expression | Configuration check | Probe result |
|---|---|---|
| `body.ready &&` | Rejected: syntax error | Cannot run |
| `response.ready` | Rejected: undeclared variable | Cannot run |
| `body.status` | Accepted | Fails: result is a string, not boolean |
| `body.required.value == "ok"` | Accepted | Fails: missing key |
| `body.backlog.startsWith("x")` | Accepted | Fails: string operation on a number |

Nonboolean results and runtime errors failed with both CEL settings. They do not become a passing negative check merely because the expression did not produce `true`.

```mermaid
flowchart LR
  Y[Load configuration] --> C{CEL compiles?}
  C -->|No| L[Fix expression before rollout]
  C -->|Yes| P[Probe actual response fixtures]
  P --> D{JSON and evaluation succeed?}
  D -->|No| E[Inspect parsing or evaluation error]
  D -->|Yes| V[Apply expression polarity]
```

Inspect a specific failed response with a bounded request:

```bash
curl --noproxy '*' --fail --silent --show-error --max-time 6 --get \
  http://127.0.0.1:19115/probe \
  --data-urlencode 'module=json_health' \
  --data-urlencode 'target=http://127.0.0.1:18080/malformed' \
  --data-urlencode 'debug=true'
```

`probe_failed_due_to_cel=1` covers JSON decoding failures, evaluation errors, nonboolean results, and failed conditions. It does not identify which occurred; the probe log distinguishes them. Conversely, zero does **not** prove CEL passed: the wrong-header and HTTP 503 controls fail earlier, so CEL is skipped. Use `probe_success` for the overall result and the debug output for diagnosis.

## Replace body regex checks when migrating

In **0.29.1**, do not combine body-regex checks and CEL checks in the same module. The [HTTP prober](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go) reads the shared response stream for regex matching before CEL reads it. A local control with a passing body regex and otherwise healthy JSON failed CEL with `unexpected end of JSON input`.

Move the body conditions into CEL and remove the body-regex options. Header regex checks are separate and worked alongside CEL in the published fixture. Keep a status-only control if useful, but do not weaken the JSON contract just to make a failing probe green.

Stop both local processes with Ctrl-C when finished. These tests establish the configured parsing and assertion behavior on synthetic responses; they do not verify a real application's health reporting, authentication, or production scrape path. Keep those checks separate, and retain the positive and negative response fixtures when changing the health contract.
