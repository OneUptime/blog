# Distinguish Auth and Resource Attributes in Collector headers_setter

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Authentication, Troubleshooting

Description: Use a local Collector test to distinguish authentication attributes, request metadata, and resource attributes before configuring outbound headers.

You can see `tenant.id` in a debug export and still get an empty header from `headers_setter`. The option named `from_attribute` does not read that telemetry attribute. It reads attributes supplied by a server authenticator in the incoming request's context.

This distinction matters when several things have the same name. An authenticated username, an HTTP `Username` header, and a resource attribute named `username` are three independent values.

## Identify the source before choosing the option

The examples below use **Collector Contrib 0.166.0**. Its [headers setter documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/README.md) explicitly distinguishes authentication data from payload attributes.

| Where the value lives | Example | How headers_setter reads it |
| --- | --- | --- |
| `client.Info.Auth` | Username verified by the receiver's authenticator | `from_attribute: username` |
| `client.Info.Metadata` | Incoming HTTP `Username` header | `from_context: username` |
| Telemetry resource | `resource.attributes["username"]` | Neither option reads it |
| Extension configuration | Fixed environment or destination label | `value: example` |

The [Collector client contract](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/client/client.go) assigns authentication data to server authenticators. Attribute names and types depend on the authenticator; do not assume every one exposes arbitrary token claims under identical names.

```mermaid
flowchart LR
    C[Verified credential] --> A[Receiver authenticator]
    A --> U[Auth attribute: username]
    H[HTTP Username header] --> M[Client metadata: username]
    P[OTLP resource attribute] --> R[Payload username]
    U --> F[headers_setter from_attribute]
    M --> X[headers_setter from_context]
    R --> B[Resource remains in exported payload]
```

Forwarding an identity does not establish tenant authorization. Your receiving backend must trust the Collector's transport identity and enforce the relevant permissions. The client-supplied metadata value in this lab is deliberately diagnostic; it must not decide which customer's data a caller may access.

## Build a local test with conflicting values

You need the pinned Contrib binary, Python 3, and Apache's `htpasswd` utility. Create a fresh directory and two disposable users:

```bash
lab_dir=$(mktemp -d /tmp/otel-auth-attributes.XXXXXX)
cd "$lab_dir"
umask 077
htpasswd -nbB alice alice-lab-only > users.htpasswd
htpasswd -nbB bob bob-lab-only >> users.htpasswd
printf 'Lab directory: %s\n' "$lab_dir"
```

These are public demonstration passwords for loopback testing. Use protected credentials and TLS when applying Basic authentication to a real network. The [Basic Auth extension documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/basicauthextension/README.md) documents `username` as an authentication attribute. This release uses the component name `basic_auth`; `basicauth` remains a deprecated alias.

Save this as `collector.yaml` in that directory:

```yaml
extensions:
  basic_auth/incoming:
    htpasswd:
      file: users.htpasswd
  headers_setter/outgoing:
    headers:
      - action: upsert
        key: X-Authenticated-User
        from_attribute: username
      - action: upsert
        key: X-Received-Username
        from_context: username
        default_value: no-header

receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
        include_metadata: true
        auth:
          authenticator: basic_auth/incoming

exporters:
  otlp_http/capture:
    endpoint: http://127.0.0.1:24318
    encoding: json
    compression: none
    auth:
      authenticator: headers_setter/outgoing
    timeout: 2s
    retry_on_failure:
      enabled: false
    sending_queue:
      enabled: false

service:
  extensions: [basic_auth/incoming, headers_setter/outgoing]
  telemetry:
    metrics:
      level: none
  pipelines:
    logs:
      receivers: [otlp]
      exporters: [otlp_http/capture]
```

The receiver authenticates the caller. The exporter invokes `headers_setter` when constructing its outbound request. `include_metadata` makes the HTTP metadata available; it is not what creates the authenticated username.

Keep the two authentication directions separate. A `basic_auth` instance configured with `client_auth` supplies credentials to an outbound connection. That configuration does not verify the incoming caller or create the receiver's authentication attributes. Here, `htpasswd` and the receiver's `auth.authenticator` reference provide that server-side verification. Merely listing the extension in `service.extensions` would not attach it to the receiver.

There is intentionally no batch processor, and the exporter queue is disabled. This keeps the first experiment focused on the three sources, without a context-changing component between authentication and export.

## Inspect headers at the destination

A debug exporter shows telemetry, not another exporter's HTTP headers. Save this small capture endpoint as `capture.py`:

```python
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

class Capture(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def do_POST(self):
        data = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        for resource in data["resourceLogs"]:
            attrs = {
                item["key"]: item["value"].get("stringValue")
                for item in resource.get("resource", {}).get("attributes", [])
            }
            for scope in resource["scopeLogs"]:
                for record in scope["logRecords"]:
                    print(json.dumps({
                        "id": record["body"]["stringValue"],
                        "auth_user": self.headers.get("X-Authenticated-User"),
                        "metadata_user": self.headers.get("X-Received-Username"),
                        "resource_user": attrs.get("username"),
                    }), flush=True)
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", "2")
        self.end_headers()
        self.wfile.write(b"{}")

HTTPServer(("127.0.0.1", 24318), Capture).serve_forever()
```

Run `python3 capture.py` in one terminal. In another terminal, enter the same lab directory, validate the configuration, and start the Collector:

```bash
otelcol-contrib --version
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

Save the following as `send.py` and run `python3 send.py` from a third terminal. It uses only loopback endpoints and prints each response status.

```python
import base64
import json
from urllib.error import HTTPError
from urllib.request import ProxyHandler, Request, build_opener

opener = build_opener(ProxyHandler({}))

cases = [
    ("alice-with-header", "alice", True),
    ("bob-with-header", "bob", True),
    ("alice-without-header", "alice", False),
    ("no-credential", None, True),
]
for label, user, metadata in cases:
    payload = {"resourceLogs": [{
        "resource": {"attributes": [
            {"key": "username", "value": {"stringValue": "resource-user"}},
            {"key": "tenant.id", "value": {"stringValue": "resource-tenant"}},
        ]},
        "scopeLogs": [{"logRecords": [{"body": {"stringValue": label}}]}],
    }]}
    headers = {"Content-Type": "application/json"}
    if user:
        token = base64.b64encode(f"{user}:{user}-lab-only".encode()).decode()
        headers["Authorization"] = f"Basic {token}"
    if metadata:
        headers["Username"] = "metadata-user"
    request = Request("http://127.0.0.1:14318/v1/logs",
                      data=json.dumps(payload).encode(), headers=headers)
    try:
        with opener.open(request, timeout=3) as response:
            print(label, response.status)
    except HTTPError as error:
        print(label, error.code)
```

The first three requests should return 200; the final request should return 401 and create no capture record. The observed values should be:

| Record | `auth_user` | `metadata_user` | `resource_user` |
| --- | --- | --- | --- |
| `alice-with-header` | `alice` | `metadata-user` | `resource-user` |
| `bob-with-header` | `bob` | `metadata-user` | `resource-user` |
| `alice-without-header` | `alice` | `no-header` | `resource-user` |

These results were verified against Contrib 0.166.0. Supplying an incorrect password also returned 401 without reaching the capture endpoint.

For a negative control, stop the Collector, change only `from_attribute: username` to `from_attribute: tenant.id`, restart, and repeat. The authenticated requests still succeeded in this lab, but `auth_user` became an empty string. The resource value `resource-tenant` was not consulted. Restore the original setting afterward.

The [pinned attribute-source implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/internal/source/attribute.go) returns an empty string for an absent attribute in existing authentication data. Missing header content therefore needs explicit validation by the system that relies on it; `headers_setter` is not an authorization policy engine.

## Preserve the boundary when adding batching or persistence

Do not assume `batch.metadata_keys: [username]` preserves the authenticated username. It selects **client metadata**, so this lab's selected value would be `metadata-user`.

```mermaid
flowchart TD
    I[Incoming context] --> A[Auth username: alice]
    I --> M[Metadata username: metadata-user]
    M --> K[batch.metadata_keys selects username]
    K --> N[New batch context contains selected metadata]
    A --> L[Auth data is not copied into batch context]
    N --> C[from_context can read metadata-user]
```

In 0.166.0, the [batch processor creates a new context](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/batch_processor.go) containing selected metadata, without copying `Auth`. Adding metadata keys does not turn payload or authentication attributes into metadata. The `from_attribute` implementation expects authentication data to exist, so losing the whole authentication context is different from requesting an absent attribute within valid authentication data.

Persistent queues introduce another boundary: the [exporterhelper documentation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md) says client metadata is preserved, but authentication-extension context is not persisted. Do not expect this direct-context example to retain its identity after adding persistent storage.

If batching or replay is required, resolve an authorized tenant before those boundaries and route into explicitly separated pipelines with fixed backend identities, or use a reviewed trusted-metadata design with matching batch partitioning. A single outgoing request has one tenant header even when its payload contains several resources. Copying an arbitrary resource value into that header cannot safely resolve mixed-tenant data.

Repeat the conflicting-value and missing-credential tests whenever the pipeline changes. Check the destination's actual headers and record identities, not just configuration validation or successful receiver responses.
