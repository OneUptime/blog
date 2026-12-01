# How to Detect OTLP Batches Lost Behind HTTP Redirects in Python Exporters

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Python, Troubleshooting

Description: Detect Python OTLP exports that appear successful behind redirects, inspect POST preservation, and verify delivery after correcting the endpoint.

A Python application can report a successful export while its telemetry stops at an HTTP redirect. This often appears after an ingress starts enforcing HTTPS, a hostname changes, or a routing rule adds a trailing slash. A browser reaching the destination does not establish that an OTLP exporter delivered its batch.

Investigate three separate facts: the response to the original POST, whether another request followed it, and whether the receiver accepted the telemetry.

## Establish which exporter behavior you have

Record packages from the application's interpreter:

```bash
python -m pip show opentelemetry-exporter-otlp-proto-http \
  opentelemetry-exporter-otlp-common opentelemetry-exporter-http-transport requests
```

Some older installations do not contain the separate common or transport packages. Inspect the installed implementation before assuming all Python releases behave identically.

There are two relevant paths:

- In the [1.45.1 Requests transport](https://raw.githubusercontent.com/open-telemetry/opentelemetry-python/v1.45.1/exporter/opentelemetry-exporter-http-transport/src/opentelemetry/exporter/http/transport/_requests.py), requests explicitly use `allow_redirects=False`. However, the [1.45.1 shared HTTP client](https://raw.githubusercontent.com/open-telemetry/opentelemetry-python/v1.45.1/exporter/opentelemetry-exporter-otlp-common/src/opentelemetry/exporter/otlp/common/http.py) treats statuses from 200 through 399 as success. A 308 can therefore terminate export successfully without contacting its destination. This independently confirms the mechanism reported in [issue 5865](https://github.com/open-telemetry/opentelemetry-python/issues/5865).
- The [1.41.1 trace exporter](https://raw.githubusercontent.com/open-telemetry/opentelemetry-python/v1.41.1/exporter/opentelemetry-exporter-otlp-proto-http/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py) calls `Session.post()` without disabling redirects and checks `resp.ok`. Following a redirect creates a different failure opportunity: the eventual response can look successful even though the POST payload never reached the ingestion handler.

These are version-specific observations, not a claim that every later release remains affected. The 1.45.1 behavior was verified in tagged source; the loopback probe below was run with exporter 1.41.1 and Requests 2.32.5, not 1.45.1. Check release changes and repeat the probe below when upgrading.

## Understand what happens to the POST

For a POST followed by Requests, its [redirect implementation](https://requests.readthedocs.io/en/latest/_modules/requests/sessions/) behaves as follows:

| Redirect | Subsequent method | Request body |
|---|---|---|
| 301 or 302 | GET | Removed |
| 303 | GET | Removed |
| 307 or 308 | POST | Preserved for a bytes payload |

[HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html#name-redirection-3xx) permit the historical POST-to-GET change for 301/302 and define 307/308 as method-preserving alternatives. That does not require an exporter to follow them. Changing an ingress from 301 to 308 cannot repair a client that stops at the first redirect.

OTLP/HTTP sends a POST containing a serialized export request. Successful acceptance uses HTTP 200 with the corresponding OTLP response; a login page or generic HTML 200 is not that acknowledgement. See the [OTLP request and response requirements](https://opentelemetry.io/docs/specs/otlp/#otlphttp-request).

## Inspect the first hop

From the application's network environment, probe its exact trace URL without enabling curl redirect following:

```bash
curl --silent --show-error --max-time 10 \
  --dump-header - --output /dev/null \
  --header 'Content-Type: application/x-protobuf' \
  --data-binary '' \
  'https://telemetry.example.com/v1/traces'
```

Replace the URL and supply the endpoint's normal authentication through your approved mechanism. This sends an empty protobuf request to inspect routing; it does not prove delivery of a real span. Look for a 3xx status and `Location`, then compare the scheme, host, port, and path with the intended ingestion URL.

Check proxy access logs for that POST and the destination's request method. A GET arriving at the destination after an original POST is direct evidence of method rewriting. Avoid printing authorization headers or telemetry bodies while diagnosing the route.

## Exercise the installed exporter locally

Save this as `redirect_probe.py` and run it with the application's Python environment, with `requests` available. It exercises the Requests transport; check custom transports separately. It exports one synthetic span per case to a loopback fixture. The fixture deliberately returns an empty 200 for the destination, including GET, so the output reveals false success. It is not an OTLP ingestion service.

```python
import threading
from http.server import BaseHTTPRequestHandler, HTTPServer

import requests
from opentelemetry.exporter.otlp.proto.http import Compression
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.sdk.trace.sampling import ALWAYS_ON

events = []
redirect_code = 308


class Probe(BaseHTTPRequestHandler):
    def record(self):
        body = self.rfile.read(int(self.headers.get("Content-Length", "0")))
        events.append((self.command, self.path, len(body)))
        redirect = self.path == "/redirect/v1/traces"
        self.send_response(redirect_code if redirect else 200)
        if redirect:
            self.send_header("Location", "/sink/v1/traces")
        else:
            self.send_header("Content-Type", "application/x-protobuf")
        self.send_header("Content-Length", "0")
        self.end_headers()

    do_POST = record
    do_GET = record

    def log_message(self, *args):
        pass


memory = InMemorySpanExporter()
provider = TracerProvider(sampler=ALWAYS_ON)
provider.add_span_processor(SimpleSpanProcessor(memory))
with provider.get_tracer("redirect-probe").start_as_current_span("synthetic"):
    pass
spans = memory.get_finished_spans()
server = HTTPServer(("127.0.0.1", 0), Probe)
worker = threading.Thread(target=server.serve_forever, daemon=True)
worker.start()

try:
    for redirect_code in (301, 302, 303, 307, 308):
        events.clear()
        session = requests.Session()
        session.trust_env = False  # Keep this loopback test away from proxies.
        exporter = OTLPSpanExporter(
            endpoint=f"http://127.0.0.1:{server.server_port}/redirect/v1/traces",
            session=session,
            headers={"X-Redirect-Probe": "synthetic"},
            compression=Compression.NoCompression,
            timeout=2,
        )
        try:
            print(redirect_code, exporter.export(spans), list(events))
        finally:
            exporter.shutdown()
finally:
    server.shutdown()
    worker.join()
    server.server_close()
    provider.shutdown()
```

Interpret the tuples as method, path, and body bytes:

- `SUCCESS` with only `/redirect/v1/traces`: export was acknowledged locally without a destination request.
- `SUCCESS` followed by `GET /sink/v1/traces` with zero bytes: the body disappeared during redirection.
- A destination POST with the original byte count: the fixture received the payload. Real receiver acceptance still needs verification.
- `FAILURE` with only the first POST: the exporter surfaced an unsuccessful redirect rather than masking it.

## Remove the redirect and verify actual delivery

Configure the final HTTPS ingestion URL directly. For traces, for example:

```bash
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT='https://ingest.example.com/v1/traces'
```

Signal-specific endpoints use the full URL as supplied. The generic `OTEL_EXPORTER_OTLP_ENDPOINT` instead supplies a base URL to which signal paths are appended. Check explicit constructor arguments too; the Python exporter accepts a full signal endpoint there. The [endpoint configuration specification](https://opentelemetry.io/docs/specs/otel/protocol/exporter/#endpoint-urls-for-otlphttp) explains this distinction.

Have the proxy forward the ingestion route internally instead of sending a client redirect. Preserve normal TLS and authentication checks. Increasing retries or merely enabling redirects does not establish correct delivery.

Send a fresh, identifiable synthetic span through the repaired application pipeline. Confirm a POST reaches the receiver, inspect the OTLP acknowledgement for rejection information, and locate that span in the backend. Repeat for metrics and logs if those routes share the same redirect rule. Keep an alert on unexpected 3xx responses for ingestion paths so a later routing change cannot silently recreate the problem.

## References

- [OTLP HTTP protocol](https://opentelemetry.io/docs/specs/otlp/)
- [Python exporter redirect report](https://github.com/open-telemetry/opentelemetry-python/issues/5865)
- [Requests redirect implementation](https://requests.readthedocs.io/en/latest/_modules/requests/sessions/)
- [HTTP redirection semantics](https://www.rfc-editor.org/rfc/rfc9110.html#name-redirection-3xx)
- [OTLP endpoint configuration](https://opentelemetry.io/docs/specs/otel/protocol/exporter/#endpoint-urls-for-otlphttp)
