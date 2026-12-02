# Separate Redirect Availability from Final-Page Latency in Blackbox

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, HTTP, Monitoring, Latency

Description: Use separate Blackbox probes for redirect availability, the followed HTTP journey, and direct destination latency, with a reproducible local test.

---

A redirect can be healthy while its destination is down. A slow probe can also spend time at the redirect endpoint before reaching the destination. One probe cannot distinguish those questions just by changing its dashboard title.

Use three explicit checks. This guide tests them with **Blackbox Exporter 0.29.1**. “Page latency” here means an HTTP exchange; it does not include browser rendering or JavaScript execution.

| Check | Target | Required result | What it does not establish |
|---|---|---|---|
| Redirect availability | Starting URL | Expected 302 and Location | Destination availability |
| Followed journey | Starting URL | Follow redirects, then receive the expected final response | Final endpoint's isolated latency |
| Direct destination | Final URL | Expected response without another redirect | Behavior of the starting URL or its redirect chain |

```mermaid
flowchart LR
  A[Redirect-only probe] --> B[Starting URL]
  B --> C[Check 302 and Location]
  D[Journey probe] --> E[Starting URL]
  E --> F[Follow redirect]
  F --> G[Check destination response]
  H[Destination probe] --> I[Final URL directly]
  I --> J[Check response and duration]
```

## Configure three separate contracts

Create `blackbox.yml` in a disposable directory:

```yaml
modules:
  redirect_only:
    prober: http
    timeout: 8s
    http:
      follow_redirects: false
      valid_status_codes: [302]
      fail_if_header_not_matches:
        - header: Location
          regexp: '^/final([?]fail=1)?$'
          allow_missing: false
  journey:
    prober: http
    timeout: 8s
    http:
      follow_redirects: true
      valid_status_codes: [200]
      fail_if_body_not_matches_regexp: ['^ready$']
  destination:
    prober: http
    timeout: 8s
    http:
      follow_redirects: false
      valid_status_codes: [200]
      fail_if_body_not_matches_regexp: ['^ready$']
```

The redirect module validates the **Location header itself**. The optional `?fail=1` is part of this lab's contract so we can demonstrate a correct redirect to an unhealthy destination. For a real endpoint, use its expected status and allowed Location values, including whether it sends an absolute or relative URL. Avoid accepting every 3xx response with any destination. The available settings are documented in the [HTTP probe configuration reference](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md#http_probe).

Keep the redirect-only check focused on status and headers. Go's HTTP client can return a closed response body when its redirect callback rejects following a redirect. A successful redirect-only probe therefore does not certify that its HTML body was fully read or validated. See [Go's Client behavior](https://pkg.go.dev/net/http#Client.Do).

## Understand what the timing metrics measure

`probe_duration_seconds` measures the overall prober execution, including the followed journey when enabled. It is not a browser load time or the complete Prometheus scrape duration. The [probe handler](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go) records this elapsed time around the prober call.

`probe_http_duration_seconds{phase="processing"}` can include waiting for responses at multiple redirect hops. The HTTP prober adds observed roundtrip timings into shared phase gauges. Missing timing events are skipped; notably, a transfer interval requires a recorded end event. Do not assume the phase values form a complete per-hop breakdown or sum exactly to `probe_duration_seconds`. Subtracting phases from the total does not isolate the final page. These details are visible in the [pinned HTTP prober source](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go).

Use the direct destination probe to measure a separate exchange with that endpoint. Its connection, cookies, authentication path, and routing can differ from those of the followed journey, so it is a comparison rather than an exact decomposition.

```mermaid
sequenceDiagram
  participant B as Blackbox Exporter
  participant R as Redirect endpoint
  participant F as Final endpoint
  B->>R: Journey probe
  Note over R: Wait one second
  R-->>B: 302 with Location
  B->>F: Follow Location
  Note over F: Wait one second
  F-->>B: 200 ready
  Note over B: Processing gauge includes both observed waits
```

## Reproduce the distinction locally

The following Python 3 server binds only to loopback. It records requested paths so the test can verify whether a destination was contacted, independently of timing. Save it as `app.py`:

```python
import json
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
from urllib.parse import urlsplit

Path('requests.jsonl').write_text('')

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        with open('requests.jsonl', 'a') as log:
            log.write(json.dumps({'path': self.path}) + '\n')
        path = urlsplit(self.path).path
        location = None
        if path in ['/start', '/start-body', '/delayed-start']:
            if path == '/delayed-start':
                time.sleep(1)
            status, location = 302, '/final'
            body = b'<a href="/final">Continue</a>' if path == '/start-body' else b''
        elif path == '/broken-start':
            status, body, location = 302, b'', '/final?fail=1'
        elif path == '/wrong':
            status, body, location = 302, b'', '/unexpected'
        elif path == '/no-location':
            status, body = 302, b''
        elif path == '/final':
            time.sleep(1)
            failed = urlsplit(self.path).query == 'fail=1'
            status, body = (503, b'unavailable') if failed else (200, b'ready')
        else:
            status, body = 404, b'not found'
        try:
            self.send_response(status)
            if location is not None:
                self.send_header('Location', location)
            self.send_header('Content-Length', str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        except (BrokenPipeError, ConnectionResetError):
            pass

    def log_message(self, *_):
        pass

ThreadingHTTPServer(('127.0.0.1', 18080), Handler).serve_forever()
```

In one terminal, from that directory, start the fixture:

```bash
python3 app.py
```

In another terminal in the same directory, substitute your exporter binary's absolute path. Check the configuration and start the exporter:

```bash
BLACKBOX_EXPORTER=/absolute/path/to/blackbox_exporter
"$BLACKBOX_EXPORTER" --config.file=blackbox.yml --config.check
"$BLACKBOX_EXPORTER" --config.file=blackbox.yml \
  --web.listen-address=127.0.0.1:19115 --log.prober=debug
```

Once both processes are listening, save `check.py` and run it from a third terminal in the same directory. The checks use broad lower bounds for the deliberate delays, not exact performance expectations.

```python
import json
from pathlib import Path
from urllib.parse import urlencode
from urllib.request import build_opener, ProxyHandler

opener = build_opener(ProxyHandler({}))
cases = [
    ('redirect_only', '/start', 302, 1, 1, ['/start'], 0),
    ('redirect_only', '/start-body', 302, 1, 1, ['/start-body'], 0),
    ('journey', '/start', 200, 1, 1, ['/start', '/final'], 0.8),
    ('destination', '/final', 200, 1, 0, ['/final'], 0.8),
    ('redirect_only', '/broken-start', 302, 1, 1, ['/broken-start'], 0),
    ('journey', '/broken-start', 503, 0, 1, ['/broken-start', '/final?fail=1'], 0.8),
    ('destination', '/final?fail=1', 503, 0, 0, ['/final?fail=1'], 0.8),
    ('redirect_only', '/wrong', 302, 0, 1, ['/wrong'], 0),
    ('redirect_only', '/no-location', 302, 0, 0, ['/no-location'], 0),
    ('destination', '/start', 302, 0, 1, ['/start'], 0),
    ('journey', '/delayed-start', 200, 1, 1, ['/delayed-start', '/final'], 1.6),
]
for module, path, status, success, redirects, expected_paths, minimum in cases:
    before = len(Path('requests.jsonl').read_text().splitlines())
    query = urlencode({'module': module,
                       'target': 'http://127.0.0.1:18080' + path})
    with opener.open('http://127.0.0.1:19115/probe?' + query, timeout=10) as response:
        assert response.status == 200
        text = response.read().decode()
    metrics = {line.split()[0]: float(line.split()[1])
               for line in text.splitlines() if line.startswith('probe_')}
    assert metrics['probe_http_status_code'] == status
    assert metrics['probe_success'] == success
    assert metrics['probe_http_redirects'] == redirects
    observed = [json.loads(line)['path'] for line in
                Path('requests.jsonl').read_text().splitlines()[before:]]
    assert observed == expected_paths, (module, path, observed)
    processing = metrics['probe_http_duration_seconds{phase="processing"}']
    assert processing >= minimum, (module, path, processing)
    print(json.dumps({'module': module, 'path': path, 'success': success,
                      'status': status, 'redirects': redirects,
                      'duration': metrics['probe_duration_seconds'],
                      'processing': processing, 'visited': observed}))
```

```bash
python3 check.py
```

The test confirms that the redirect-only module passes for a 302 with a small HTML body, visits only the starting endpoint, and fails on a wrong or missing Location. A redirect to `/final?fail=1` still passes its own contract, while the journey and direct destination checks fail on HTTP 503.

For the successful journey, `probe_http_status_code` is 200; for the stopped redirect it is 302. The no-follow test reports `probe_http_redirects=1` despite never visiting `/final`: in this release the redirect callback records the redirect before declining to follow it. That gauge alone is not evidence of a destination request.

In the local run, one delayed destination contributed approximately one second of processing time. `/delayed-start` followed by `/final` contributed approximately two seconds. These are observations from controlled delays, not latency benchmarks.

## Inspect the journey before choosing an alert

With the exporter still running, inspect its two roundtrip timing records:

```bash
curl --noproxy '*' --fail --silent --show-error --max-time 10 --get \
  'http://127.0.0.1:19115/probe' \
  --data-urlencode 'module=journey' \
  --data-urlencode 'target=http://127.0.0.1:18080/delayed-start' \
  --data-urlencode 'debug=true'
```

The startup command enables debug-level prober logging. `debug=true` exposes the captured logs alongside metrics; it should not be treated as enabling every debug message by itself.

Alert on each contract separately, and inspect `probe_success` alongside duration: a fast failed request is not a fast healthy page. Keep the three checks distinguishable in your target labels. When a journey is slow, use its debug records and the direct destination check to investigate rather than relabeling its total as destination-only latency.

Stop both foreground processes with Ctrl-C after the experiment. This test exercises local HTTP redirects and controlled server delays; it does not validate production DNS, TLS, authentication, browser behavior, or a deployed Prometheus scrape configuration.
