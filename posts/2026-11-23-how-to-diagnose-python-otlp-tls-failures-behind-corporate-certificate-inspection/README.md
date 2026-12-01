# How to Diagnose Python OTLP TLS Failures Behind Corporate Certificate Inspection

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Python, TLS, Troubleshooting

Description: Diagnose Python OTLP certificate failures on inspected corporate networks and restore verified HTTPS export with an explicit CA bundle.

A browser can reach your telemetry endpoint while a Python exporter fails with `CERTIFICATE_VERIFY_FAILED` or `unable to get local issuer certificate`. Behind corporate TLS inspection, the connection may present a certificate issued by your organization's inspection CA. The browser and Python process may trust different authorities.

This guide focuses on the Requests-based OTLP/HTTP exporter. Confirm the transport before changing certificates: importing `opentelemetry.exporter.otlp.proto.http.trace_exporter` selects HTTP, while the corresponding `proto.grpc` import selects gRPC. Their TLS configuration APIs differ. See the [Python OTLP exporter documentation](https://opentelemetry-python.readthedocs.io/en/latest/exporter/otlp/otlp.html).

## Identify the environment that actually fails

Run diagnostics with the application's Python executable, inside its virtual environment or container. A successful request from your laptop says little about a container's trust configuration.

```bash
python -m pip show opentelemetry-exporter-otlp-proto-http requests certifi
python -m certifi
```

Record the exporter import, endpoint hostname, package versions, and whether the failure depends on the office network or VPN. Inspect these settings in the failing process without printing authentication headers or proxy credentials:

```python
import os

for name in (
    "OTEL_EXPORTER_OTLP_CERTIFICATE",
    "OTEL_EXPORTER_OTLP_TRACES_CERTIFICATE",
    "REQUESTS_CA_BUNDLE",
    "CURL_CA_BUNDLE",
):
    print(name, repr(os.environ.get(name)))

for name in ("HTTPS_PROXY", "https_proxy", "NO_PROXY", "no_proxy"):
    print(name, "set" if name in os.environ else "unset")
```

Requests normally obtains its root certificates from certifi. Certifi distributes Mozilla's CA collection; installing a private corporate root in an operating-system trust store does not necessarily add it to that collection. Certifi documents `python -m certifi` for locating its bundle and does not support modifying its installed trust-store contents. [Requests CA documentation](https://requests.readthedocs.io/en/latest/user/advanced/#ca-certificates), [certifi documentation](https://github.com/certifi/python-certifi).

## Verify the certificate on the same network path

Ask your IT or security team for the approved inspection CA certificates in PEM format and their independently confirmed fingerprints. Save the supplied file as `corporate-ca.pem`. Do not make an arbitrary certificate copied from a failed handshake into a trusted root.

For an endpoint reached directly or through transparent inspection, use OpenSSL 3.x, replacing the example hostname and port:

```bash
openssl s_client \
  -connect telemetry.example.com:443 \
  -servername telemetry.example.com \
  -verify_hostname telemetry.example.com \
  -verify_return_error \
  -showcerts </dev/null
```

Inspect the issuer, validity dates, and verification result. An organizational issuer supports the inspection hypothesis; an expired certificate or hostname mismatch needs its own correction. If Python uses an explicit HTTP CONNECT proxy, add `-proxy proxy.example.com:8080` using the actual proxy address. A direct OpenSSL connection can otherwise examine a different certificate. The [`s_client` manual](https://docs.openssl.org/3.5/man1/openssl-s_client/) documents these options; `-showcerts` displays certificates sent by the peer, not a verified chain.

Repeat with `-CAfile corporate-ca.pem`. A successful verification now is evidence that the supplied CA repairs trust for that path. It does not test OTLP authentication or ingestion.

## Build a separate bundle and configure the exporter

If the process must trust both ordinary public endpoints and inspected connections, create an application-owned bundle containing the public roots and approved corporate roots:

```python
from pathlib import Path
import certifi

public_roots = Path(certifi.where()).read_bytes()
corporate_roots = Path("corporate-ca.pem").read_bytes()
bundle = Path("telemetry-ca.pem").resolve()
bundle.write_bytes(public_roots.rstrip() + b"\n" + corporate_roots)
print(bundle)
```

Rebuild this file when either source changes. Distribute it through your normal configuration mechanism and ensure the application user can read it.

The following Bash/Zsh settings target traces; replace the endpoint with your actual OTLP/HTTP URL:

```bash
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="https://telemetry.example.com/v1/traces"
export OTEL_EXPORTER_OTLP_TRACES_CERTIFICATE="$PWD/telemetry-ca.pem"
```

The signal-specific endpoint is used as supplied, so include `/v1/traces`. The generic `OTEL_EXPORTER_OTLP_ENDPOINT` instead supplies a base URL. `OTEL_EXPORTER_OTLP_CERTIFICATE` applies across signals unless overridden by the appropriate traces, metrics, or logs setting. These are server-trust settings; client certificate and key settings serve a separate mTLS purpose. [OTLP exporter configuration](https://opentelemetry.io/docs/specs/otel/protocol/exporter/).

Check version-specific precedence. In Python exporter 1.45.2, the HTTP builder selects the constructor's `certificate_file`, then the signal certificate variable, then the generic certificate variable. Its Requests transport assigns that result to `Session.verify`. Requests environment merging can then override that session setting through `REQUESTS_CA_BUNDLE` or its `CURL_CA_BUNDLE` fallback. Align those values or remove stale CA overrides for the diagnostic process. Preserve any required proxy settings. [Exporter builder](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/exporter/opentelemetry-exporter-otlp-proto-http/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py), [Requests transport](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/exporter/opentelemetry-exporter-http-transport/src/opentelemetry/exporter/http/transport/_requests.py), [Requests environment merging](https://requests.readthedocs.io/en/latest/_modules/requests/sessions/).

## Confirm an actual export

Save this as `otlp_tls_probe.py` and run it in the failing environment after configuring the bundle. Keep the backend's required OTLP authentication headers in its existing configuration.

```python
import logging

from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.sampling import ALWAYS_ON

logging.basicConfig(level=logging.INFO)
provider = TracerProvider(
    resource=Resource.create({"service.name": "corporate-tls-probe"}),
    sampler=ALWAYS_ON,
)
provider.add_span_processor(SimpleSpanProcessor(OTLPSpanExporter(timeout=10)))
tracer = provider.get_tracer("corporate-tls-probe")
with tracer.start_as_current_span("verified-otlp-export") as span:
    print(f"trace_id={span.get_span_context().trace_id:032x}")
provider.shutdown()
```

`SimpleSpanProcessor` exports when the span ends. Search the receiver or backend for the printed trace ID; a clean process exit alone does not prove delivery. A subsequent HTTP authentication or routing error means diagnosis has advanced beyond certificate verification, but the export still needs fixing. [Python span processor implementation](https://opentelemetry-python.readthedocs.io/en/latest/_modules/opentelemetry/sdk/trace/export.html).

Keep certificate verification enabled. If native OS trust is your organization's preferred approach, evaluate an explicit integration separately: [truststore](https://truststore.readthedocs.io/en/latest/) supports native stores, but its global SSL injection affects other libraries and is intended for application entry points, not library imports. An explicit exporter bundle provides a smaller change to verify first.

## References

- [Python OTLP exporters](https://opentelemetry-python.readthedocs.io/en/latest/exporter/otlp/otlp.html)
- [Requests certificate verification](https://requests.readthedocs.io/en/latest/user/advanced/#ssl-cert-verification)
- [Certifi trust bundle](https://github.com/certifi/python-certifi)
- [OTLP exporter environment variables](https://opentelemetry.io/docs/specs/otel/protocol/exporter/)
- [OpenSSL connection diagnostics](https://docs.openssl.org/3.5/man1/openssl-s_client/)
