# Diagnose Collector Authentication Failures After Queue Replay

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Authentication, Persistent Queue, Troubleshooting

Description: Diagnose missing authentication context in persistent Collector queues, preserve queued records, and verify replay with current credentials and correct tenant routing.

A Collector exports successfully with an in-memory queue, then fails after you enable `file_storage`. Restarting it does not help. The problem may be how the exporter obtains its credentials, rather than corrupted queue data.

In **Collector Contrib 0.166.0**, persistent queues preserve client metadata but do not preserve authentication-extension context. This can affect the first dequeue in the same process, not just replay after a restart. The distinction is documented in [exporterhelper](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md).

## Identify which information the exporter needs

| Information | What persistence means in this release |
| --- | --- |
| `client.Info.Auth` from a receiver authenticator | Not serialized; unavailable after decoding |
| Client metadata captured from request headers | Serialized and restored |
| Telemetry resource attributes | Remain payload data; not authentication context |
| Exporter credentials supplied by current configuration | Available independently of the original request's Auth object |

The [context serializer](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/xpdata/request/context.go) encodes span context, client metadata, and address information. Decoding constructs client information without `Auth`. The [persistent queue](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/persistent_queue.go) marshals on admission and unmarshals when reading an item, even without a process restart.

```mermaid
flowchart LR
    R[Authenticated receiver request] --> Q[Persistent queue encoding]
    Q --> D[Stored payload and supported context]
    D --> U[Queue decodes request]
    U --> M[Client metadata restored]
    U --> A[Receiver Auth object absent]
    M --> E[Exporter builds outbound request]
    C[Current exporter credentials] --> E
```

**Omitting Auth is not credential redaction.** If `Authorization` or another secret-bearing header was captured as client metadata, that header can be serialized. Our disposable Basic-auth test found its fake incoming credential in the stopped database. Authenticate at trusted ingress, strip caller credential headers there, and pass only required canonical routing metadata over a protected hop. `include_metadata` is not an allowlist; disable it when metadata capture is unnecessary. `batch.metadata_keys` does not scrub credentials from earlier processing or storage. Protect queue files as sensitive data.

## Distinguish missing context from a missing attribute

`headers_setter.from_attribute` reads the request's authentication data. It does not read a resource attribute with the same name. [Issue 34257](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/34257) discusses that distinction; it is not proof that every replay failure has the same cause.

The pinned [attribute-source implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/internal/source/attribute.go) directly calls `cl.Auth.GetAttribute`. An absent attribute within valid Auth data returns an empty value. An absent Auth object can instead cause a nil-pointer panic.

In a bounded local control, `from_attribute: username` worked through a memory queue. With file storage, the Collector exited with a panic in `AttributeSource.Get` before any backend request, without first restarting. This is a version-specific observation, not a crash experiment to run against a production queue.

Before changing anything, distinguish that stack from an actual backend 401/403, an expired exporter token, or a missing tenant header. Check the binary version, active exporter ID, header source, and destination evidence. Configuration validation alone cannot prove that runtime authentication context will exist.

## Preserve the original before testing a correction

Stop the queue writer and preserve a consistent copy. Replay a separate working copy against an isolated destination, with new input prevented. Starting a Collector against queue files can change them, even when `recreate` is false.

Keep the original exporter type, full component ID, signal, and storage identity. Renaming an exporter can select another database and make an empty queue look like successful recovery. Do not delete queue files to fix authentication.

```mermaid
flowchart TD
    S[Stopped original queue] --> P[Preserved evidence]
    P --> W[Separate writable copy]
    W --> R[Same queue identity and corrected exporter authentication]
    R --> T[Isolated destination checks tenant and credential]
    T --> V[Verify expected record IDs and duplicates]
```

Use credentials managed by the exporter, or a client authenticator that obtains current credentials independently. Resolve tenant authorization before queuing. A stored tenant header can preserve routing, but storage does not make an untrusted header authoritative. If batching is added, verify tenant partitioning through every batching stage.

If the required tenant identity was never stored, changing `from_attribute` to `from_context` cannot invent it. Do not assign a shared default tenant to make replay succeed. Recover the mapping from verified evidence, or keep the original queue for investigation instead of sending ambiguous records to a customer.

## Verify a replay-safe configuration locally

The following fixture demonstrates the corrected design without executing the crashing configuration. It accepts two manually supplied tenant IDs on loopback; production requires a trusted gateway that establishes those IDs and prevents bypass.

Create a fresh directory, then save the configuration below there as `collector.yaml`:

```bash
lab_dir=$(mktemp -d /tmp/otel-auth-replay.XXXXXX)
cd "$lab_dir"
export OTEL_QUEUE_DIR="$lab_dir/queue-original"
export OTEL_BACKEND_TOKEN=lab-backend-v1
printf 'Lab directory: %s\n' "$lab_dir"
```

```yaml
extensions:
  file_storage/queue:
    directory: ${env:OTEL_QUEUE_DIR}
    create_directory: true
    fsync: true
    recreate: false
    compaction:
      on_start: false
      on_rebound: false
  headers_setter/tenant:
    headers:
      - action: upsert
        key: X-Tenant-ID
        from_context: x-tenant-id

receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
        include_metadata: true

exporters:
  otlp_http/probe:
    endpoint: http://127.0.0.1:24318
    encoding: json
    compression: none
    headers:
      Authorization: "Bearer ${env:OTEL_BACKEND_TOKEN}"
    auth:
      authenticator: headers_setter/tenant
    timeout: 2s
    retry_on_failure:
      initial_interval: 1s
      max_interval: 2s
      max_elapsed_time: 0s
    sending_queue:
      storage: file_storage/queue
      sizer: items
      queue_size: 20
      num_consumers: 1

service:
  extensions: [file_storage/queue, headers_setter/tenant]
  telemetry:
    metrics:
      level: none
  pipelines:
    logs:
      receivers: [otlp]
      exporters: [otlp_http/probe]
```

The public lab token is intentionally separate from incoming metadata. Unlimited retry duration keeps the tiny test backlog available while you perform the manual steps; production needs an explicit outage and storage budget. File storage options are documented in the [pinned extension reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md).

Save this as `capture.py`. Run it in a second terminal from the lab directory. It initially returns 503, and never prints credential values.

```python
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

class Capture(BaseHTTPRequestHandler):
    accepting = False

    def log_message(self, *args):
        pass

    def do_GET(self):
        if self.path != "/accept":
            self.send_error(404)
            return
        Capture.accepting = True
        self.send_response(200)
        self.end_headers()

    def do_POST(self):
        data = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        ids = [r["body"]["stringValue"] for resource in data["resourceLogs"]
               for scope in resource["scopeLogs"] for r in scope["logRecords"]]
        tenant = self.headers.get("X-Tenant-ID")
        credential_ok = self.headers.get("Authorization") == "Bearer lab-backend-v2"
        valid = credential_ok and tenant in ("acme", "beta")
        status = 503 if not Capture.accepting else (200 if valid else 401)
        print(json.dumps({"status": status, "tenant": tenant, "ids": ids,
                          "credential_ok": credential_ok}), flush=True)
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", "2")
        self.end_headers()
        self.wfile.write(b"{}")

HTTPServer(("127.0.0.1", 24318), Capture).serve_forever()
```

In the original terminal, validate and start Contrib 0.166.0:

```bash
otelcol-contrib --version
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

Run this sender from a third terminal. It ignores inherited proxy settings for its loopback requests.

```python
import json
from urllib.request import ProxyHandler, Request, build_opener

opener = build_opener(ProxyHandler({}))
for tenant in ("acme", "beta"):
    data = {"resourceLogs": [{"scopeLogs": [{"logRecords": [
        {"body": {"stringValue": f"replay-{tenant}"}}
    ]}]}]}
    request = Request("http://127.0.0.1:14318/v1/logs",
                      data=json.dumps(data).encode(),
                      headers={"Content-Type": "application/json",
                               "X-Tenant-ID": tenant})
    with opener.open(request, timeout=3) as response:
        print(tenant, response.status)
```

Both receiver responses should be 200, while the backend reports 503. Stop the Collector with Ctrl-C and wait for shutdown to complete. Do not resend the records.

In that same original terminal, copy the stopped test queue and change the exporter credential:

```bash
python3 - <<'PY'
import os
import shutil
from pathlib import Path

source = Path(os.environ["OTEL_QUEUE_DIR"])
shutil.copytree(source, source.with_name("queue-working"))
PY
export OTEL_QUEUE_DIR="$lab_dir/queue-working"
export OTEL_BACKEND_TOKEN=lab-backend-v2
otelcol-contrib --config collector.yaml
```

From another terminal, let the backend accept requests:

```bash
curl --noproxy '*' --fail --silent --show-error --max-time 3 \
  http://127.0.0.1:24318/accept
```

Verify successful captures contain `replay-acme` under Acme and `replay-beta` under Beta, both with `credential_ok: true`. This proves those queued records retained their routing metadata and used the corrected exporter credential without being submitted again. An old token producing 401 can cause terminal failure and remove records from the working queue, which is why the original remains preserved.

The local controls also replayed a stopped copy from the failed `from_attribute` case after removing that dependency; the original database hash stayed unchanged. These tests cover process failure and replay of known log records, not power-loss durability or an exactly-once guarantee. Check missing IDs, duplicates, and tenant placement before declaring recovery complete.
