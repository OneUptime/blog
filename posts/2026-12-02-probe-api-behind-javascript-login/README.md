# Probe an Authenticated API Behind a JavaScript Login

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Authentication, API Monitoring, Synthetic Monitoring

Description: Avoid a green Blackbox probe that only reaches a login page. Test a supported machine-authenticated API with explicit status, header, and body checks.

---

A browser can load a login page, execute JavaScript, complete authentication, and then fetch protected API data. Blackbox Exporter's HTTP prober does not execute that JavaScript. A successful request to the login page therefore does not establish that login or the protected API works.

For an API availability check, use an application-supported machine identity and a documented API endpoint. For the interactive login journey, use a browser synthetic test. These checks answer different questions.

The example below was tested with **Blackbox Exporter 0.29.1** against a local fake application. It does not implement or bypass a real identity provider.

## Decide what the monitor should prove

| Monitoring goal | Appropriate check | What a passing result leaves untested |
|---|---|---|
| Public login HTML is reachable | HTTP status/content probe | JavaScript execution and authentication |
| A service identity can read a protected API | Authenticated HTTP probe with response assertions | Human login, MFA, browser rendering |
| A user can sign in and use the application | Browser synthetic with an approved test account | Unvisited API routes and workflows |

Blackbox supports ordinary HTTP redirects and cookies, but its [HTTP prober implementation](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go) uses an HTTP client, not a browser engine. Following a redirect cannot run a login page's scripts.

```mermaid
sequenceDiagram
  participant B as Status-only probe
  participant A as Application
  B->>A: GET /app
  A-->>B: 302 Location /login
  B->>A: GET /login
  A-->>B: 200 HTML with JavaScript
  Note over B: JavaScript is not executed
  Note over B: Status-only probe reports success
```

Use a dedicated, minimally privileged identity through the API's supported authentication mechanism. Do not make the monitor depend on a token copied from your personal browser or on scraping an interactive login's session state. If the application provides only interactive authentication, use an authorized browser workflow rather than inventing an API login route.

## Define an authenticated API contract

For this lab, the approved endpoint is `/api/health`. It accepts a synthetic Bearer token and returns exactly this small health response, optionally followed by a newline:

```json
{"service":"orders-api","status":"ok"}
```

Save `blackbox.yml`:

```yaml
modules:
  status_only:
    prober: http
    timeout: 2s
    http:
      valid_status_codes: [200]
      follow_redirects: true
  machine_api:
    prober: http
    timeout: 2s
    http:
      method: GET
      valid_status_codes: [200]
      follow_redirects: false
      headers:
        Accept: application/json
      authorization:
        type: Bearer
        credentials_file: ./secrets/api-token
      fail_if_header_not_matches:
        - header: Content-Type
          regexp: '^application/json(;.*)?$'
          allow_missing: false
      fail_if_body_not_matches_regexp:
        - '^\{"service":"orders-api","status":"ok"\}\n?$'
```

The `Accept` header expresses a preference; the response-header assertion verifies what came back. Disabling redirects makes an unexpected login redirect fail. The body expression checks this **fixed serialized response**, not arbitrary JSON semantics: changing whitespace, field order, or additional fields will fail this deliberately narrow contract.

These settings are documented in the [0.29.1 configuration reference](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md). Choose an assertion suited to your real response contract rather than treating a regular expression as a general JSON schema validator.

The token file contains the token without the `Bearer ` prefix. In production, supply and renew it through the application's approved credential process; configuring a file does not perform an interactive login or acquire a replacement token. Use HTTPS for real Bearer credentials, as required by [Bearer token usage](https://www.rfc-editor.org/rfc/rfc6750#section-5.3). Restrict access to credentialed modules and their allowed destinations.

## Reproduce a login-page false green

Use a new disposable directory with Python 3 and the verified Blackbox binary on your PATH. This lab uses only dummy credentials over loopback HTTP:

```bash
umask 077
mkdir -p secrets
printf 'dummy-machine-token\n' > secrets/api-token
```

Save this fake application as `app.py`. Its login HTML contains a script that would request `/js-executed` in a JavaScript-capable browser. The server logs paths and authorization results without logging tokens:

```python
import hmac
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
from urllib.parse import urlsplit

expected = 'Bearer ' + Path('secrets/api-token').read_text().strip()
login = b'<h1>Sign in</h1><script>fetch("/js-executed")</script>'

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        path = urlsplit(self.path).path
        authorized = hmac.compare_digest(
            self.headers.get('Authorization', ''), expected)
        print(json.dumps({'path': path, 'authorized': authorized}), flush=True)
        if path == '/app':
            self.send_response(302)
            self.send_header('Location', '/login')
            self.end_headers()
            return
        if path == '/login':
            status, content_type, body = 200, 'text/html', login
        elif path == '/js-executed':
            status, content_type, body = 204, 'text/plain', b''
        elif path in ['/api/health', '/api/degraded', '/api/html']:
            if not authorized:
                status, content_type, body = 401, 'application/json', b'{"error":"unauthorized"}'
            elif path == '/api/degraded':
                status, content_type, body = 200, 'application/json', b'{"service":"orders-api","status":"degraded"}\n'
            elif path == '/api/html':
                status, content_type, body = 200, 'application/json', login
            else:
                status, content_type, body = 200, 'application/json', b'{"service":"orders-api","status":"ok"}\n'
        else:
            status, content_type, body = 404, 'text/plain', b'not found\n'
        self.send_response(status)
        self.send_header('Content-Type', content_type)
        self.send_header('Content-Length', str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *_):
        pass

ThreadingHTTPServer(('127.0.0.1', 18080), Handler).serve_forever()
```

Start it in terminal one:

```bash
python3 app.py
```

In terminal two, from the same directory:

```bash
blackbox_exporter --config.file=blackbox.yml --config.check
blackbox_exporter --config.file=blackbox.yml \
  --web.listen-address=127.0.0.1:19115
```

Save this as `check.py` and run it from another terminal. It checks probe metrics, not merely the HTTP status of the exporter's `/probe` response:

```python
from urllib.parse import urlencode
from urllib.request import build_opener, ProxyHandler

opener = build_opener(ProxyHandler({}))
cases = [
    ('status_only', '/app', 200, 1),
    ('machine_api', '/app', 302, 0),
    ('machine_api', '/login', 200, 0),
    ('status_only', '/api/health', 401, 0),
    ('machine_api', '/api/health', 200, 1),
    ('machine_api', '/api/degraded', 200, 0),
    ('machine_api', '/api/html', 200, 0),
]
for module, path, status, success in cases:
    query = urlencode({'module': module,
                       'target': 'http://127.0.0.1:18080' + path})
    with opener.open('http://127.0.0.1:19115/probe?' + query, timeout=5) as response:
        assert response.status == 200
        text = response.read().decode()
    metrics = {line.split()[0]: float(line.split()[1])
               for line in text.splitlines()
               if line.startswith(('probe_success ', 'probe_http_status_code '))}
    assert metrics == {'probe_success': success,
                       'probe_http_status_code': status}, (module, path, metrics)
    print(module, path, metrics)
```

```bash
python3 check.py
```

The first case is the false green: the status-only probe reaches login HTML and reports success. The API module rejects that HTML, rejects the redirect, and rejects both degraded JSON and HTML incorrectly labeled as JSON. Only the authenticated healthy API response satisfies its contract. The unauthenticated API control returns 401.

The application log records no `/js-executed` request during these probes. An additional direct request to that path verified the logging control; no real browser was run. A separate wrong-token control also returned 401. Stop both foreground processes with Ctrl-C when finished.

## Keep the API check and browser journey distinct

```mermaid
flowchart LR
  I[Approved machine identity] --> H[Blackbox API request]
  H --> A[Status and response contract]
  A --> P[API probe result]
  U[Dedicated browser test account] --> J[JavaScript login journey]
  J --> D[Authenticated page assertion]
  D --> B[Browser journey result]
```

Once the API probe passes its positive and negative controls, configure Prometheus to select `machine_api` and the approved API URL. Target credentials belong in the exporter module, as explained in [the two-connection authentication guide](https://oneuptime.com/blog/post/2026-12-02-fix-blackbox-target-authentication/view).

Keep a separate fresh-login browser synthetic if login availability matters. Restoring an old authenticated browser session can skip the very login flow you intend to test; [Playwright's authentication documentation](https://playwright.dev/docs/auth) explains that state reuse. See the [OneUptime browser-journey guide](https://oneuptime.com/blog/post/2025-10-01-synthetic-monitoring-in-oneuptime-simulating-real-user-journeys-with-playwright/view) for that distinct monitoring layer.

This lab proves the configured HTTP behavior of a synthetic application. It does not validate an external token issuer, refresh workflow, MFA policy, or real browser journey, and a healthy API probe does not establish that those paths work.
