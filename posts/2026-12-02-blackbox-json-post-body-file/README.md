# Send a JSON POST Body from a File with Blackbox Exporter

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, JSON, HTTP, API Monitoring

Description: Send literal JSON with Blackbox Exporter body_file, verify the received bytes and headers, and diagnose file-path, parsing, and request-framing failures.

---

Use `http.body_file` when a Blackbox POST probe needs a request payload stored separately from its YAML configuration. The exporter opens the file and sends its contents; it does not construct JSON, expand templates, or validate the request body for you.

The file must exist in the **exporter's filesystem**. Prometheus only asks the exporter to run the module; it does not upload the file with each scrape.

This guide uses **Blackbox Exporter 0.29.1** and a synthetic local health endpoint. Choose a real endpoint that is explicitly safe to call repeatedly; a monitoring POST should not create orders or enqueue business work.

## Create literal JSON, without YAML quoting

In a new disposable directory, create `request.json`:

```bash
cat > request.json <<'JSON'
{"check":"readiness","component":"orders","verbose":false}
JSON
python3 -m json.tool request.json > /dev/null
```

The quoted heredoc delimiter prevents shell expansion while creating the file. The outer single quotes used around an inline YAML string do not belong in this file. For example, YAML `body: '{"check":"readiness"}'` contains a string whose value starts with `{`; putting those outer single quotes into a JSON file would make it invalid JSON.

Keep JSON's own quoting rules: property names and string values use double quotes, while `false` is a boolean, not the string `"false"`. Valid syntax is only the first check; the endpoint must also accept the fields and their types.

Save this as `blackbox.yml`:

```yaml
modules:
  post_json:
    prober: http
    timeout: 3s
    http:
      method: POST
      valid_status_codes: [200]
      follow_redirects: false
      headers:
        Content-Type: application/json
        Accept: application/json
      body_file: ./request.json
      fail_if_body_json_not_matches_cel: 'body.ok == true'
```

`Content-Type` describes the request body. `Accept` expresses a preference for the response representation. Neither header converts bytes into JSON. These meanings come from [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html#name-content-type).

The response must return HTTP 200 and JSON with `ok` equal to boolean true. The CEL option checks the **response**, not `request.json`; see the [JSON response validation guide](https://oneuptime.com/blog/post/2026-12-02-blackbox-json-health-cel/view) for its error behavior.

Choose either `body` or `body_file`. The [configuration reference](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md#http_probe) declares them mutually exclusive, and the tested release rejects a configuration containing nonempty values for both.

```mermaid
sequenceDiagram
  participant P as Prometheus
  participant B as Blackbox Exporter
  participant F as Exporter filesystem
  participant A as Health endpoint
  P->>B: GET /probe with module and target
  B->>F: Open request.json for this probe
  F-->>B: Literal file contents
  B->>A: POST with JSON headers and file bytes
  A-->>B: HTTP status and health response
  B-->>P: Probe metrics
```

## Resolve the path from the exporter process

`./request.json` is relative to the exporter's **working directory**, not the directory containing `blackbox.yml`. Starting the exporter with an absolute `--config.file` path does not change that working directory.

For a container or service, an explicit path such as `body_file: /etc/blackbox/payloads/request.json` is usually easier to verify. Mount the payload at that path inside the exporter container and make it readable by the exporter user. A file on your workstation or in a different container is not sufficient.

The [HTTP prober source](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go) calls `os.Open` during each probe. A configuration check therefore does not establish that the file exists, is readable, or contains valid JSON. Updating the file can affect subsequent probes without reloading the YAML; publish complete content rather than editing a payload while a probe reads it.

## Verify the request at a local endpoint

Use Node.js for the test endpoint and Python 3 for the checker. The server below uses Node's HTTP request stream, which handles request framing, including chunked transfer encoding. It records only this lab's synthetic payload.

Save `app.mjs`:

```javascript
import http from 'node:http';
import { appendFileSync, writeFileSync } from 'node:fs';

writeFileSync('requests.jsonl', '');
const server = http.createServer(async (req, res) => {
  if (req.method !== 'POST' || !['/health', '/not-ready'].includes(req.url)) {
    res.writeHead(404).end();
    return;
  }
  const chunks = [];
  let length = 0;
  for await (const chunk of req) {
    length += chunk.length;
    if (length > 4096) {
      res.writeHead(413).end();
      return;
    }
    chunks.push(chunk);
  }
  const raw = Buffer.concat(chunks);
  let data;
  let status = 200;
  if (req.headers['content-type'] !== 'application/json') {
    status = 415;
  } else {
    try { data = JSON.parse(raw.toString('utf8')); }
    catch { status = 400; }
    if (status === 200 && !(data?.check === 'readiness' &&
        data?.component === 'orders' && data?.verbose === false)) {
      status = 422;
    }
  }
  const ok = status === 200 && req.url === '/health';
  appendFileSync('requests.jsonl', JSON.stringify({
    path: req.url, method: req.method,
    contentType: req.headers['content-type'] ?? null,
    accept: req.headers.accept ?? null,
    contentLength: req.headers['content-length'] ?? null,
    transferEncoding: req.headers['transfer-encoding'] ?? null,
    rawHex: raw.toString('hex'), status, ok,
  }) + '\n');
  const body = JSON.stringify({ ok });
  res.writeHead(status, {'Content-Type': 'application/json',
                         'Content-Length': Buffer.byteLength(body)});
  res.end(body);
});
server.requestTimeout = 5000;
server.listen(18080, '127.0.0.1');
```

Start the endpoint in one terminal:

```bash
node app.mjs
```

From the same directory in a second terminal, validate and run the exporter:

```bash
blackbox_exporter --config.file=blackbox.yml --config.check
blackbox_exporter --config.file=blackbox.yml \
  --web.listen-address=127.0.0.1:19115
```

Once both processes are listening, save this as `check.py` and run `python3 check.py`:

```python
import json
from pathlib import Path
from urllib.parse import urlencode
from urllib.request import build_opener, ProxyHandler

opener = build_opener(ProxyHandler({}))
expected_body = Path('request.json').read_bytes()
expected_json = {'check': 'readiness', 'component': 'orders', 'verbose': False}
assert json.loads(expected_body) == expected_json
for path, success in [('/health', 1), ('/not-ready', 0)]:
    query = urlencode({'module': 'post_json',
                       'target': 'http://127.0.0.1:18080' + path})
    with opener.open('http://127.0.0.1:19115/probe?' + query, timeout=5) as response:
        assert response.status == 200
        text = response.read().decode()
    metrics = {line.split()[0]: float(line.split()[1])
               for line in text.splitlines()
               if line.startswith(('probe_http_status_code ', 'probe_success '))}
    assert metrics == {'probe_http_status_code': 200, 'probe_success': success}
    record = json.loads(Path('requests.jsonl').read_text().splitlines()[-1])
    assert record['path'] == path and record['method'] == 'POST'
    assert record['contentType'] == 'application/json'
    assert record['accept'] == 'application/json'
    assert bytes.fromhex(record['rawHex']) == expected_body
    assert record['status'] == 200 and record['ok'] is bool(success)
    print(path, metrics, 'framing=', record['transferEncoding'])
```

The checker verifies the method, both headers, and exact body bytes, including the trailing newline. Both target responses are HTTP 200, but `/not-ready` returns `{"ok":false}`, so only `/health` passes the probe. Stop both foreground processes with Ctrl-C afterward.

## Diagnose failures at the correct stage

These additional controls were tested against the same local endpoint:

| Change | Configuration check | Observed probe outcome |
|---|---|---|
| File contains `{"check":` | Passes | Target returns 400; probe fails |
| File does not exist | Passes | No target request; status gauge 0, probe fails |
| Exporter cannot read file | Passes | No target request; status gauge 0, probe fails |
| Request `Content-Type` is `text/plain` | Passes | Target returns 415; probe fails |
| Valid JSON sets `verbose` to `true` | Passes | Target returns 422; probe fails |
| Nonempty `body` and `body_file` together | Rejected | Module cannot load |

The target's 400, 415, and 422 responses are this fixture's contract, not universal Blackbox mappings. A real application can report these failures differently. For a missing or unreadable file, inspect the exporter probe log's request-creation error; status zero alone does not uniquely identify a file problem.

```mermaid
flowchart TD
  C{Configuration valid?} -->|No| Y[Fix YAML or conflicting body options]
  C -->|Yes| F{File opens during probe?}
  F -->|No| P[Check exporter path and permissions]
  F -->|Yes| J{Endpoint accepts request?}
  J -->|No| B[Check bytes, media type, and field contract]
  J -->|Yes| H{Response reports healthy?}
  H -->|No| D[Probe fails despite accepted POST]
  H -->|Yes| S[Probe passes]
```

One interoperability detail matters when comparing this with curl: the local HTTP/1.1 file-backed request used **chunked transfer encoding**, without a `Content-Length` header. The inline-body control had a known content length. Go's [HTTP request API](https://pkg.go.dev/net/http#NewRequestWithContext) treats known-length string readers differently from a generic file reader. Use a server/framework that decodes request framing; a test handler that reads only `Content-Length` can incorrectly report an empty body. This observation does not imply HTTP/2 uses chunked encoding.

The local tests also confirmed that changing the payload file affected the next probe without reloading configuration. Starting from another working directory broke the relative path, while an absolute payload path still worked. The examples were executed with Node.js 24.22.3; container mounts, production applications, and Prometheus scrape scheduling were not exercised.
