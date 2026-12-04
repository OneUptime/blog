# Restore HTTPS_PROXY Support in Python OTLP HTTP Exporter 1.45.0+

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Python, OTLP, Proxy, Observability

Description: Fix Python OTLP HTTP exporter 1.45.0 bypassing HTTPS_PROXY by upgrading to 1.45.1+, applying safe session workarounds, and verifying proxy routing.

After a routine dependency bump to `opentelemetry-exporter-otlp-proto-http==1.45.0`, Python services running inside private VPCs or egress-restricted Kubernetes clusters suddenly stop delivering traces, metrics, and logs. Your application pods still have `HTTPS_PROXY=http://egress-proxy.corp.internal:3128` configured, `curl` still reaches your telemetry backend through the proxy, and your proxy access logs show zero `CONNECT` requests from the Python process. Meanwhile, the exporter logs direct DNS or TCP failures against the destination host (for example `oneuptime.com:443`) as if `HTTPS_PROXY` were never set.

This regression was tracked in [opentelemetry-python issue #5710](https://github.com/open-telemetry/opentelemetry-python/issues/5710), introduced by [PR #5389](https://github.com/open-telemetry/opentelemetry-python/pull/5389) in release `1.45.0` (2026-09-25), and fixed in [PR #5714](https://github.com/open-telemetry/opentelemetry-python/pull/5714), which shipped in `1.45.1` (2026-10-06) and remains the default in `1.46.0` (2026-12-04).

This guide explains the exact code path that caused `1.45.0` to ignore proxy environment variables across all three OTLP signals, shows how to reproduce and verify the fix against a real HTTP `CONNECT` proxy, covers the temporary `session=requests.Session()` workaround (including a subtle `session.verify` pitfall), and provides a startup preflight script to prevent proxy regressions before they reach production.

## Why 1.45.0 Bypasses HTTPS_PROXY Across All Three Signals

In `opentelemetry-exporter-otlp-proto-http==1.44.0`, each signal exporter (`OTLPSpanExporter`, `OTLPMetricExporter`, and `OTLPLogExporter`) constructed a `requests.Session` directly. On every outgoing POST, `requests` automatically called `Session.merge_environment_settings()`, reading `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY`, `NO_PROXY`, and `REQUESTS_CA_BUNDLE`.

In `1.45.0` ([PR #5389](https://github.com/open-telemetry/opentelemetry-python/pull/5389)), the OTLP/HTTP protobuf exporter was refactored to share a common HTTP client (`opentelemetry-exporter-otlp-common==0.66b0`) and pluggable transport package (`opentelemetry-exporter-http-transport==0.66b0`). Two breaking transport changes landed together:

1. `requests` was removed from the default package dependencies and moved behind an optional `[requests]` extra (`opentelemetry-exporter-otlp-proto-http[requests]`), so a default `pip install` on `1.45.0` installed `urllib3` without `requests` or `certifi`.
2. In [`_common/__init__.py` at tag `v1.45.0`](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.0/exporter/opentelemetry-exporter-otlp-proto-http/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py), the shared `_build_transport()` helper defaulted to `Urllib3HTTPTransport` whenever no explicit `session` was supplied:

```python
# exporter/opentelemetry-exporter-otlp-proto-http/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py (v1.45.0, lines 215-219)
return (
    RequestsHTTPTransport(verify=verify, cert=cert, session=session)
    if session
    else Urllib3HTTPTransport(verify=verify, cert=cert)
)
```

Because `trace_exporter.OTLPSpanExporter`, `metric_exporter.OTLPMetricExporter`, and `_log_exporter.OTLPLogExporter` all delegate transport creation to `_build_transport()`, **traces, metrics, and logs were all affected equally**.

Inside [`_urllib3.py` at tag `v1.45.0`](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.0/exporter/opentelemetry-exporter-http-transport/src/opentelemetry/exporter/http/transport/_urllib3.py), `Urllib3HTTPTransport.__init__` created a bare `urllib3.PoolManager(**pool_kwargs)`:

```python
# exporter/opentelemetry-exporter-http-transport/src/opentelemetry/exporter/http/transport/_urllib3.py (v1.45.0)
self._pool = urllib3.PoolManager(**pool_kwargs)
```

Unlike `requests.Session`, `urllib3.PoolManager` deliberately does **not** inspect proxy environment variables (see the [urllib3 proxy documentation](https://urllib3.readthedocs.io/en/stable/advanced-usage.html#http-and-https-proxies)). Routing through a forward proxy in `urllib3` requires constructing a `urllib3.ProxyManager` (via `urllib3.proxy_from_url()`) or `SOCKSProxyManager`. Because `Urllib3HTTPTransport` in `0.66b0` never called `getproxies()` or `proxy_from_url()`, every OTLP request ignored `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY`, and `NO_PROXY`, attempting to resolve and dial the destination host directly.

```mermaid
flowchart LR
    subgraph V144["1.44.0 (Working)"]
        A1["OTLP Exporters (Traces, Metrics, Logs)"] --> A2["requests.Session"]
        A2 --> A3["Reads HTTPS_PROXY and NO_PROXY"]
        A3 --> A4["HTTP CONNECT via Corporate Proxy"]
        A4 --> A5["OneUptime OTLP Endpoint (200 OK)"]
    end

    subgraph V1450["1.45.0 Default (Broken)"]
        B1["OTLP Exporters (Traces, Metrics, Logs)"] --> B2["Urllib3HTTPTransport (0.66b0)"]
        B2 --> B3["Bare urllib3.PoolManager (Ignores Proxy Env)"]
        B3 --> B4["Direct DNS / TCP to Destination:443"]
        B4 --> B5["VPC Firewall Drop or NameResolutionError"]
    end

    subgraph V1451["1.45.1+ and 1.46.0 (Fixed)"]
        C1["OTLP Exporters (Traces, Metrics, Logs)"] --> C2["RequestsHTTPTransport (PR #5714)"]
        C2 --> C3["Reads HTTPS_PROXY and NO_PROXY"]
        C3 --> C4["HTTP CONNECT via Corporate Proxy"]
        C4 --> C5["OneUptime OTLP Endpoint (200 OK)"]
    end
```

### What Changed in 1.45.1 and 1.46.0

Two separate pull requests addressed both the immediate production regression and the underlying `urllib3` transport gap:

- **`v1.45.1` (2026-10-06, [PR #5714](https://github.com/open-telemetry/opentelemetry-python/pull/5714)):** Restored `requests ~= 2.7` and `opentelemetry-exporter-http-transport[requests]` as default dependencies of `opentelemetry-exporter-otlp-proto-http`, and updated [`_build_transport()` in `v1.45.1`](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.1/exporter/opentelemetry-exporter-otlp-proto-http/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py) to unconditionally return `RequestsHTTPTransport(verify=verify, cert=cert, session=session)`. This remains the default in `1.45.2`, `1.45.3`, and `1.46.0`.
- **`v1.46.0` / `0.67b0` (2026-12-04, [PR #5715](https://github.com/open-telemetry/opentelemetry-python/pull/5715)):** Added environment proxy resolution (`_proxy.py`), `urllib3.proxy_from_url()`, `SOCKSProxyManager` support, `maxsize=10`, and `certifi` fallback directly into `Urllib3HTTPTransport` inside `opentelemetry-exporter-http-transport==0.67b0`. This also resolves proxy support for the beta `opentelemetry-exporter-otlp-json-http` package (which uses `Urllib3HTTPTransport` by default) and prepares the `urllib3` backend for future releases.

### Version Behavior Matrix

| Package & Version | Default HTTP Transport | `requests` Installed by Default | `HTTPS_PROXY` / `HTTP_PROXY` / `NO_PROXY` | Signals Affected by Bypass | Default TLS Trust Store |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `proto-http == 1.44.0` | Direct `requests.Session` | Yes | Supported | None | `certifi` (overridable via `OTEL_EXPORTER_OTLP_CERTIFICATE` or `REQUESTS_CA_BUNDLE`) |
| `proto-http == 1.45.0` (default) | `Urllib3HTTPTransport` (`0.66b0`) | No | **Ignored (direct egress)** | Traces, Metrics, Logs | Python OS SSL context (overridable via `OTEL_EXPORTER_OTLP_CERTIFICATE` or `SSL_CERT_FILE`; ignores `REQUESTS_CA_BUNDLE`) |
| `proto-http[requests] == 1.45.0` + `session=requests.Session()` | `RequestsHTTPTransport` (`0.66b0`) | Via `[requests]` extra | Supported | None | `certifi` (overridable via `OTEL_EXPORTER_OTLP_CERTIFICATE` or `REQUESTS_CA_BUNDLE`; `REQUESTS_CA_BUNDLE` wins if both are set) |
| `proto-http == 1.45.1` to `1.45.3` | `RequestsHTTPTransport` (`0.66b1`-`0.66b3`) | Yes | Supported | None | `certifi` (overridable via `OTEL_EXPORTER_OTLP_CERTIFICATE` or `REQUESTS_CA_BUNDLE`; `REQUESTS_CA_BUNDLE` wins if both are set) |
| `proto-http == 1.46.0` (default) | `RequestsHTTPTransport` (`0.67b0`) | Yes | Supported | None | `certifi` (overridable via `OTEL_EXPORTER_OTLP_CERTIFICATE` or `REQUESTS_CA_BUNDLE`; `REQUESTS_CA_BUNDLE` wins if both are set) |
| `otlp-json-http == 0.66b0`-`0.66b3` | `Urllib3HTTPTransport` (`0.66b0`-`0.66b3`) | No | **Ignored (direct egress)** | Traces, Metrics, Logs | Python OS SSL context (overridable via `OTEL_EXPORTER_OTLP_CERTIFICATE` or `SSL_CERT_FILE`) |
| `otlp-json-http == 0.67b0` (`v1.46.0`) | `Urllib3HTTPTransport` (`0.67b0`) | No | Supported ([PR #5715](https://github.com/open-telemetry/opentelemetry-python/pull/5715)) | None | `certifi` if installed, else OS SSL context (overridable via `OTEL_EXPORTER_OTLP_CERTIFICATE`; ignores `REQUESTS_CA_BUNDLE`) |

Note also that `1.46.0` promoted the log exporter module from the private `opentelemetry.exporter.otlp.proto.http._log_exporter` path to the stable `opentelemetry.exporter.otlp.proto.http.log_exporter` module (see the [opentelemetry-python CHANGELOG](https://github.com/open-telemetry/opentelemetry-python/blob/main/CHANGELOG.md)).

## Confirming the Regression on a Live Service

Before changing application code or network rules, inspect the installed packages inside the failing container or virtual environment:

```bash
python -m pip list | grep -iE "opentelemetry|urllib3|requests|certifi"
```

On an affected `1.45.0` installation, notice that `requests` and `certifi` are absent from the dependency tree, and `opentelemetry-exporter-http-transport` is pinned at `0.66b0`:

```text
opentelemetry-api                        1.45.3
opentelemetry-exporter-http-transport    0.66b0
opentelemetry-exporter-otlp-common       0.66b0
opentelemetry-exporter-otlp-proto-common 1.45.0
opentelemetry-exporter-otlp-proto-http   1.45.0
opentelemetry-proto                      1.45.0
opentelemetry-sdk                        1.45.3
opentelemetry-semantic-conventions       0.66b3
urllib3                                  2.8.0
```

Next, look closely at the exporter warning line in your application logs. We verified the exact log output live in `python:3.13-slim` (Python `3.13.18`) against an unreachable internal hostname behind a local HTTP `CONNECT` proxy:

```text
WARNING:opentelemetry.exporter.otlp.proto.http.trace_exporter:Transient error HTTPSConnectionPool(host='otlp-sink.internal', port=35729): Max retries exceeded with url: /otlp/v1/traces (Caused by NameResolutionError("HTTPSConnection(host='otlp-sink.internal', port=35729): Failed to resolve 'otlp-sink.internal' ([Errno -2] Name or service not known)")) encountered while exporting spans batch, retrying in 1.15s.
ERROR:opentelemetry.exporter.otlp.proto.http.trace_exporter:Failed to export spans batch due to timeout, max retries or shutdown.
```

The diagnostic fingerprint is the **absence of `ProxyError`**. When `RequestsHTTPTransport` actually routes through a configured proxy and the proxy fails, the exception wraps inside `ProxyError('Unable to connect to proxy', ...)` and references the proxy host/port (or `Tunnel connection failed: 407 Proxy Authentication Required`). When `1.45.0` bypasses the proxy, `NameResolutionError`, `ConnectTimeoutError`, or `NewConnectionError` points directly at the OTLP destination host (`oneuptime.com:443`) instead of the proxy.

## How HTTPS_PROXY Tunneling Works for OTLP/HTTP

When exporting over HTTPS through an HTTP corporate egress proxy (such as `HTTPS_PROXY=http://otelproxy:password@egress-proxy.corp.internal:3128`) to a hosted backend like [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) (`https://oneuptime.com/otlp`), the proxy does not terminate TLS by default. Instead, `RequestsHTTPTransport` opens a TCP connection to the proxy, sends an HTTP `CONNECT` request (carrying `Proxy-Authorization` if configured), and then runs an end-to-end TLS handshake with the OTLP backend inside the tunnel:

```mermaid
sequenceDiagram
    participant App as Python Service (RequestsHTTPTransport)
    participant Proxy as Corporate Egress Proxy (:3128)
    participant OTLP as OneUptime OTLP Endpoint (:443)

    App->>App: Check NO_PROXY / no_proxy for oneuptime.com
    App->>App: Match https_proxy / HTTPS_PROXY
    App->>Proxy: TCP connect to egress-proxy.corp.internal:3128
    App->>Proxy: CONNECT oneuptime.com:443 HTTP/1.1 + Proxy-Authorization
    Proxy->>OTLP: Resolve DNS and open TCP to oneuptime.com:443
    Proxy-->>App: HTTP/1.1 200 Connection Established
    App->>OTLP: TLS Handshake inside tunnel (SNI: oneuptime.com)
    App->>App: Verify server cert against OTEL_EXPORTER_OTLP_CERTIFICATE or REQUESTS_CA_BUNDLE
    App->>OTLP: POST /otlp/v1/traces (x-oneuptime-token + protobuf body)
    OTLP-->>App: HTTP/1.1 200 OK
```

Two important TLS distinctions apply here:

- **HTTP proxy with TLS inspection:** If your proxy decrypts and re-signs outbound HTTPS traffic using a corporate root CA, the inner TLS handshake presents a certificate signed by your internal CA. Pass that CA bundle via `OTEL_EXPORTER_OTLP_CERTIFICATE` (or `REQUESTS_CA_BUNDLE`). For a deep dive into corporate TLS inspection failures, see [How to Diagnose Python OTLP TLS Failures Behind Corporate Certificate Inspection](https://oneuptime.com/blog/post/2026-11-23-how-to-diagnose-python-otlp-tls-failures-behind-corporate-certificate-inspection/view).
- **HTTPS proxy (`HTTPS_PROXY=https://proxy.corp.internal:3129`):** When the proxy URL itself uses `https://`, `urllib3.ProxyManager` (invoked by `requests`'s `HTTPAdapter.proxy_manager_for()`) performs **two** TLS handshakes: an outer handshake to the proxy and an inner handshake to the OTLP destination. Because `requests` does not configure a separate `proxy_ssl_context`, `urllib3`'s `HTTPSConnection._connect_tls_proxy()` inherits the pool's `ca_certs` (`OTEL_EXPORTER_OTLP_CERTIFICATE`, `REQUESTS_CA_BUNDLE`, or `certifi`) for **both** handshakes and ignores `SSL_CERT_FILE`. If your `https://` proxy presents a certificate signed by an internal CA, include both the proxy CA and any private destination CA in the same PEM bundle passed via `OTEL_EXPORTER_OTLP_CERTIFICATE` (or `REQUESTS_CA_BUNDLE`).

## Choosing the Right Fix

Use this decision path to pick the cleanest remediation for your deployment constraints:

```mermaid
flowchart TD
    S["Python OTLP/HTTP 1.45.0 Bypasses HTTPS_PROXY"] --> Q1{"Can you upgrade packages right now?"}
    Q1 -->|Yes| F1["Upgrade opentelemetry-exporter-otlp-proto-http to >=1.45.1 (or 1.46.0)"]
    Q1 -->|No, temporarily pinned to 1.45.0| Q2{"Are exporters constructed in Python code?"}
    Q2 -->|Yes| F2["Install proto-http[requests]==1.45.0 and pass session=requests.Session()"]
    Q2 -->|No, using opentelemetry-instrument| Q3{"Can you run a local Collector sidecar?"}
    Q3 -->|Yes| F3["Export to http://127.0.0.1:4318 with NO_PROXY=127.0.0.1,localhost; Collector handles proxy_url"]
    Q3 -->|No| F4["Pin 1.44.0 or register an OTEL_PYTHON_EXPORTER_OTLP_HTTP_CREDENTIAL_PROVIDER session"]
```

### Option 1: Upgrade to 1.45.1 or 1.46.0 (Recommended)

Upgrading `opentelemetry-exporter-otlp-proto-http` to `1.45.1` (or the latest `1.45.3` / `1.46.0`) restores `RequestsHTTPTransport` as the default transport with zero code changes and brings `requests` and `certifi` back into your dependency set:

```bash
# Minimal patch upgrade within the 1.45.x line (keeps existing log exporter paths intact)
pip install "opentelemetry-exporter-otlp-proto-http>=1.45.1,<1.46.0"

# Or upgrade to 1.46.0 (also adds urllib3 proxy support in opentelemetry-exporter-http-transport==0.67b0)
pip install "opentelemetry-exporter-otlp-proto-http>=1.46.0"
```

If you lock dependencies in `requirements.txt` or `pyproject.toml`, explicitly exclude the broken release so lockfile refreshes cannot reintroduce it:

```text
opentelemetry-exporter-otlp-proto-http>=1.45.1,!=1.45.0
```

Configure OneUptime OTLP/HTTP export through your corporate proxy using standard environment variables (see the [OneUptime OpenTelemetry docs](https://oneuptime.com/docs/telemetry/open-telemetry)):

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_ENDPOINT="https://oneuptime.com/otlp"
export OTEL_EXPORTER_OTLP_HEADERS="x-oneuptime-token=YOUR_ONEUPTIME_INGESTION_KEY"
export OTEL_SERVICE_NAME="checkout-api"

export HTTPS_PROXY="http://otelproxy:s3cr3t%21@egress-proxy.corp.internal:3128"
export NO_PROXY="127.0.0.1,localhost,.svc.cluster.local"
# Set when a TLS-inspecting corporate proxy re-signs outbound HTTPS:
export OTEL_EXPORTER_OTLP_CERTIFICATE="/etc/ssl/certs/corp-root-ca.pem"
```

Notice that special characters in proxy credentials (such as `!` in `s3cr3t!`) must be percent-encoded (`%21`) in `HTTPS_PROXY`. Both `requests` and `opentelemetry-exporter-http-transport==0.67b0` decode percent-encoded credentials before sending the `Proxy-Authorization: Basic ...` header.

### Option 2: Immediate Workaround If Pinned to 1.45.0

If a freeze window prevents upgrading from `1.45.0` immediately and your service constructs exporters in Python code, install the `[requests]` extra and pass an explicit `requests.Session()` to each exporter. In `1.45.0`, passing a truthy `session` triggers the `RequestsHTTPTransport` branch in `_build_transport()`:

```bash
pip install "opentelemetry-exporter-otlp-proto-http[requests]==1.45.0"
```

```python
import os
import requests

from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.exporter.otlp.proto.http.metric_exporter import OTLPMetricExporter
# On 1.45.0 the log exporter lives under _log_exporter (promoted to .log_exporter in 1.46.0)
from opentelemetry.exporter.otlp.proto.http._log_exporter import OTLPLogExporter

# Use separate Session instances per signal exporter because each exporter closes
# its transport session independently during shutdown().
ca_bundle = os.environ.get("OTEL_EXPORTER_OTLP_CERTIFICATE")

span_exporter = OTLPSpanExporter(
    session=requests.Session(),
    certificate_file=ca_bundle,
)
metric_exporter = OTLPMetricExporter(
    session=requests.Session(),
    certificate_file=ca_bundle,
)
log_exporter = OTLPLogExporter(
    session=requests.Session(),
    certificate_file=ca_bundle,
)
```

Do **not** share a single `requests.Session()` instance across all three exporters: `RequestsHTTPTransport.close()` calls `self._session.close()`, so shutting down one provider during teardown would close pooled sockets underneath the remaining exporters.

#### Watch Out for the session.verify Overwrite Pitfall

When passing a custom `session` on `1.45.0`, `1.45.1`, or `1.46.0`, do **not** rely solely on setting `session.verify = "/path/to/corp-ca.pem"` without also passing `certificate_file` or setting `OTEL_EXPORTER_OTLP_CERTIFICATE`. Look at [`RequestsHTTPTransport.__init__`](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.1/exporter/opentelemetry-exporter-http-transport/src/opentelemetry/exporter/http/transport/_requests.py):

```python
# exporter/opentelemetry-exporter-http-transport/src/opentelemetry/exporter/http/transport/_requests.py
self._session = session if session is not None else requests.Session()
self._session.verify = verify
if cert is not None:
    self._session.cert = cert
```

When neither `certificate_file` nor `OTEL_EXPORTER_OTLP_CERTIFICATE` is set, `_build_transport()` computes `verify = True` and unconditionally overwrites `session.verify` with `True`! We verified this live against `1.45.0[requests]`:

```text
Before OTLPSpanExporter: s.verify='/work/certs/ca.pem'
After  OTLPSpanExporter: s.verify=True
WARNING:opentelemetry.exporter.otlp.proto.http.trace_exporter:Transient error HTTPSConnectionPool(host='otlp-sink.internal', port=35781): Max retries exceeded with url: /otlp/v1/traces (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1035)')))
```

Always supply custom CA bundles via `certificate_file=` or `OTEL_EXPORTER_OTLP_CERTIFICATE` (or `REQUESTS_CA_BUNDLE`, which `requests` still reads when `session.verify` is `True`).

#### Note for Zero-Code Auto-Instrumentation (opentelemetry-instrument)

If your service launches via `opentelemetry-instrument` with `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`, you do not call `OTLPSpanExporter(...)` directly in application code. You have three options:

1. Upgrade to `opentelemetry-exporter-otlp-proto-http>=1.45.1` (cleanest).
2. Temporarily pin `opentelemetry-exporter-otlp-proto-http==1.44.0` (alongside matching `1.44.0` SDK packages).
3. If you already ship a custom credential provider package registered under the `opentelemetry_otlp_credential_provider` entry-point group, setting `OTEL_PYTHON_EXPORTER_OTLP_HTTP_CREDENTIAL_PROVIDER` loads a `requests.Session` in `_load_session_from_envvar()` and also switches `1.45.0` onto `RequestsHTTPTransport` (provided `requests` is installed).

### Option 3: Decouple Proxy Egress with a Local OpenTelemetry Collector

In locked-down Kubernetes clusters or polyglot fleets (Python, Node.js, Go, .NET), exporting from every application pod directly through a corporate proxy multiplies proxy credentials, CA bundle mounts, and SDK upgrade risk (similar to the custom proxy agent boilerplate described in [How to Configure a Node.js OTLP HTTP Exporter with a Custom Proxy Agent](https://oneuptime.com/blog/post/2026-11-23-how-to-configure-a-node-js-otlp-http-exporter-with-a-custom-proxy-agent/view)).

Running an OpenTelemetry Collector as a sidecar or cluster gateway moves corporate proxy egress into one managed hop. Point Python pods to the local Collector and ensure `127.0.0.1` / `localhost` (or the cluster Collector service domain) is listed in `NO_PROXY`:

```bash
# Python application pod environment
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:4318"
export NO_PROXY="127.0.0.1,localhost,.svc.cluster.local"
```

Then configure the Collector's `otlp_http` exporter (aliased as `otlphttp` on older Collector releases) using its built-in [`confighttp` `proxy_url`](https://github.com/open-telemetry/opentelemetry-collector/blob/main/config/confighttp/README.md) and `tls.ca_file` settings to forward telemetry to OneUptime:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 256
  batch:
    send_batch_size: 1024
    timeout: 5s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    proxy_url: http://otelproxy:${env:PROXY_PASSWORD}@egress-proxy.corp.internal:3128
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_INGESTION_KEY}
    tls:
      ca_file: /etc/ssl/certs/corp-root-ca.pem
    retry_on_failure:
      enabled: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
```

### Remediation Trade-Off Comparison

| Approach | Code Changes | Works with `opentelemetry-instrument` | Centralizes Proxy Auth & Corp CA | Best Used When |
| :--- | :--- | :--- | :--- | :--- |
| Upgrade to `1.45.1+` / `1.46.0` | None | Yes | No (per-pod env vars) | Default fix for almost every Python service |
| Pin `1.44.0` | None | Yes | No | Emergency rollback during an incident |
| `1.45.0[requests]` + `session=requests.Session()` | Yes (manual exporter init) | Only with credential provider entry point | No | Change freeze blocks upgrading off `1.45.0` |
| Local OTel Collector sidecar + `NO_PROXY` | Env vars only | Yes | Yes (Collector `otlp_http.proxy_url`) | Multi-language Kubernetes clusters behind strict egress proxies |

## Proxy and TLS Environment Variable Precedence

Even after upgrading to `1.45.1+`, subtle mismatches between uppercase/lowercase proxy variables, `NO_PROXY` syntax, and TLS bundle variables frequently break exports in enterprise networks. The flow below reflects the exact resolution order we verified live in Python `3.13.18` with `requests 2.34.2` and `opentelemetry-exporter-http-transport 0.67b0` ([`_proxy.py`](https://github.com/open-telemetry/opentelemetry-python/blob/v1.46.0/exporter/opentelemetry-exporter-http-transport/src/opentelemetry/exporter/http/transport/_proxy.py)):

```mermaid
flowchart TD
    U["OTLP Export URL (e.g. https://oneuptime.com/otlp/v1/traces)"] --> N1{"Matches no_proxy (lowercase) or NO_PROXY (uppercase)?"}
    N1 -->|Yes| D1["Bypass Proxy (Direct Connection)"]
    N1 -->|No| P1{"Lowercase scheme var set (https_proxy or http_proxy)?"}
    P1 -->|Yes| USE["Use Matched Proxy URL"]
    P1 -->|No| P2{"Uppercase scheme var set (HTTPS_PROXY or HTTP_PROXY)?"}
    P2 -->|Yes| USE
    P2 -->|No| P3{"all_proxy or ALL_PROXY set?"}
    P3 -->|Yes| USE
    P3 -->|No| D2["Direct Connection (or OS proxy on macOS/Windows)"]
```

| Environment Variable | Precedence & Parsing Rules | `RequestsHTTPTransport` (`1.45.1+`, `1.46.0` default) | `Urllib3HTTPTransport` (`0.67b0` in `1.46.0`) |
| :--- | :--- | :--- | :--- |
| `no_proxy` / `NO_PROXY` | Non-empty lowercase `no_proxy` wins over `NO_PROXY`. Comma-separated hosts, leading-dot or bare domain suffixes (`.corp.internal`, `corp.internal`), IPv4 CIDRs (`10.0.0.0/8`), `hostname:port`, and `*` wildcard. | Checked per request via `requests.utils.should_bypass_proxies()` | Checked via `_should_bypass_proxies()` inside `self._get_proxy` (cached with `lru_cache(maxsize=32)`) |
| `https_proxy` / `HTTPS_PROXY` | Lowercase `https_proxy` wins over `HTTPS_PROXY` (verified in `urllib.request.getproxies()`; an empty `https_proxy=""` disables `HTTPS_PROXY`). Applies to `https://` OTLP endpoints. | Honored per request | Honored (cached per URL) |
| `http_proxy` / `HTTP_PROXY` | Lowercase `http_proxy` wins over `HTTP_PROXY` (an empty `http_proxy=""` disables `HTTP_PROXY`). Applies to `http://` OTLP endpoints (for example an unencrypted in-cluster Collector unless listed in `NO_PROXY`). | Honored per request | Honored (cached per URL) |
| `all_proxy` / `ALL_PROXY` | Lowercase wins; fallback when scheme-specific proxy var is unset. Supports `socks5://` / `socks5h://` when `PySocks` is installed. | Honored | Honored (`pip install urllib3[socks]` required for SOCKS) |
| `OTEL_EXPORTER_OTLP_CERTIFICATE` (and per-signal `_TRACES_` / `_METRICS_` / `_LOGS_`) | Constructor `certificate_file` > per-signal env var > base env var. Sets `session.verify` (`RequestsHTTPTransport`) or `ca_certs` (`Urllib3HTTPTransport`). | Honored when `REQUESTS_CA_BUNDLE` / `CURL_CA_BUNDLE` are unset (overrides `certifi`) | Honored (overrides `certifi` and OS store) |
| `REQUESTS_CA_BUNDLE` / `CURL_CA_BUNDLE` | Read per request by `requests.Session.merge_environment_settings()` whenever a request does not pass an explicit `verify=` kwarg. | **Overrides** `OTEL_EXPORTER_OTLP_CERTIFICATE` and `certificate_file=` in `0.66b0`-`0.67b0` | **Ignored** by `Urllib3HTTPTransport` |
| `SSL_CERT_FILE` | Python `ssl.create_default_context()` CA file. | **Ignored** for both the OTLP endpoint and `https://` proxies (which inherit `ca_certs` from `certifi` / `verify`) | Used only when `certifi` is not installed and `OTEL_EXPORTER_OTLP_CERTIFICATE` is unset |
| `OTEL_PYTHON_EXPORTER_OTLP_HTTP_CREDENTIAL_PROVIDER` | Loads a `requests.Session` from an entry point in `opentelemetry_otlp_credential_provider`. | Honored | Not applicable (`proto-http` switches to `RequestsHTTPTransport`) |

Notice an important `1.45.0+` TLS precedence subtlety in `RequestsHTTPTransport` (`0.66b0`-`0.67b0`): because `RequestsHTTPTransport.__init__` assigns `self._session.verify = verify` and `RequestsHTTPTransport.request()` calls `self._session.request(...)` without a per-request `verify=` argument, `requests`'s `Session.merge_environment_settings()` lets `REQUESTS_CA_BUNDLE` (or `CURL_CA_BUNDLE`), if present in the container environment, override `OTEL_EXPORTER_OTLP_CERTIFICATE` and `certificate_file=`. If your base image already sets `REQUESTS_CA_BUNDLE`, either point it at the same combined CA bundle or unset it so `OTEL_EXPORTER_OTLP_CERTIFICATE` takes effect.

One extra subtlety from [`RequestsHTTPTransport.request()`](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.1/exporter/opentelemetry-exporter-http-transport/src/opentelemetry/exporter/http/transport/_requests.py): starting in `1.45.0`, both transports disable automatic redirect following (`allow_redirects=False` / `redirect=False`). If your proxy or reverse proxy returns a `301`/`302`/`308` redirect on your OTLP endpoint URL, check [How to Detect OTLP Batches Lost Behind HTTP Redirects in Python Exporters](https://oneuptime.com/blog/post/2026-11-23-how-to-detect-otlp-batches-lost-behind-http-redirects-in-python-exporters/view) to make sure batches are not silently dropped behind a redirect.

## Verifying the Fix Locally and in CI

Do not assume a version upgrade fixed proxy routing without testing against your actual environment variables. Below is a lightweight startup or CI preflight script (`verify_otlp_proxy.py`) that instantiates all three OTLP/HTTP signal exporters (`OTLPSpanExporter`, `OTLPMetricExporter`, and `OTLPLogExporter`), inspects the active transport class built by the installed package, resolves the effective proxy and `NO_PROXY` match for each signal endpoint (including CIDR, `hostname:port`, IPv6, and per-signal endpoint overrides), redacts proxy credentials safely (even for scheme-less or IPv6 proxy URLs), warns if an empty lowercase proxy var shadows an uppercase one, and exits non-zero if any signal expects a proxy while an incompatible transport is active:

```python
#!/usr/bin/env python3
"""Startup / CI preflight check for Python OTLP/HTTP proxy compatibility."""

from __future__ import annotations

import importlib.metadata
import ipaddress
import os
import socket
import sys
import urllib.parse
import urllib.request


def _load_exporters() -> list[tuple[str, type]]:
    from opentelemetry.exporter.otlp.proto.http.metric_exporter import OTLPMetricExporter
    from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

    try:
        from opentelemetry.exporter.otlp.proto.http.log_exporter import OTLPLogExporter
    except ImportError:
        from opentelemetry.exporter.otlp.proto.http._log_exporter import OTLPLogExporter

    return [
        ("traces", OTLPSpanExporter),
        ("metrics", OTLPMetricExporter),
        ("logs", OTLPLogExporter),
    ]


def _redact_proxy_url(proxy_url: str | None) -> str | None:
    if not proxy_url:
        return None
    has_scheme = "://" in proxy_url
    parsed = urllib.parse.urlsplit(proxy_url if has_scheme else f"http://{proxy_url}")
    if parsed.username is not None or parsed.password is not None:
        host = parsed.hostname or ""
        if ":" in host:
            host = f"[{host}]"
        if parsed.port:
            host = f"{host}:{parsed.port}"
        scheme = parsed.scheme if has_scheme else "http"
        return urllib.parse.urlunsplit(
            (scheme, f"***:***@{host}", parsed.path, parsed.query, parsed.fragment)
        )
    return proxy_url


def _should_bypass_no_proxy_fallback(endpoint: str) -> bool:
    """Match requests / opentelemetry-exporter-http-transport NO_PROXY rules without requests."""
    parsed = urllib.parse.urlparse(endpoint)
    hostname = parsed.hostname
    if not hostname:
        return True
    host_lower = hostname.lower()

    no_proxy = os.environ.get("no_proxy") or os.environ.get("NO_PROXY")
    if no_proxy:
        entries = [e.strip().lower() for e in no_proxy.split(",") if e.strip()]
        if "*" in entries:
            return True

        try:
            ip_obj = ipaddress.ip_address(host_lower)
        except ValueError:
            ip_obj = None

        if ip_obj is not None:
            for entry in entries:
                cleaned = entry.strip("[]")
                if "/" in cleaned:
                    try:
                        if ip_obj in ipaddress.ip_network(cleaned, strict=False):
                            return True
                    except ValueError:
                        continue
                elif cleaned == host_lower:
                    return True
        else:
            host_with_port = f"{host_lower}:{parsed.port}" if parsed.port else host_lower
            for entry in entries:
                suffix = entry.lstrip(".")
                if not suffix:
                    continue
                for candidate in (host_lower, host_with_port):
                    if candidate == suffix or candidate.endswith(f".{suffix}"):
                        return True

    try:
        return bool(urllib.request.proxy_bypass(hostname))
    except (TypeError, socket.gaierror):
        return False


def _resolve_expected_proxy(endpoint: str) -> tuple[str | None, str]:
    """Return (proxy_url_or_None, reason) using requests' rules when available."""
    try:
        import requests.utils

        if requests.utils.should_bypass_proxies(endpoint, no_proxy=None):
            return None, "bypassed by NO_PROXY"
        proxies = requests.utils.get_environ_proxies(endpoint, no_proxy=None)
        scheme = urllib.parse.urlparse(endpoint).scheme.lower()
        proxy = proxies.get(scheme) or proxies.get("all")
        return proxy, "matched via requests environment rules" if proxy else "no proxy configured for scheme"
    except ImportError:
        if _should_bypass_no_proxy_fallback(endpoint):
            return None, "bypassed by NO_PROXY (urllib fallback)"
        proxies = urllib.request.getproxies()
        scheme = urllib.parse.urlparse(endpoint).scheme.lower()
        proxy = proxies.get(scheme) or proxies.get("all")
        return proxy, "matched via urllib.request.getproxies()" if proxy else "no proxy configured for scheme"


def _inspect_transport(exporter: object) -> tuple[str, bool]:
    """Return (transport_label, supports_env_proxies)."""
    client = getattr(exporter, "_client", None)
    transport = getattr(client, "_transport", None)
    if transport is not None:
        cls_name = type(transport).__name__
        if cls_name == "RequestsHTTPTransport":
            return cls_name, True
        if cls_name == "Urllib3HTTPTransport":
            # opentelemetry-exporter-http-transport >= 0.67b0 (PR #5715) adds _get_proxy
            return cls_name, hasattr(transport, "_get_proxy")
        return cls_name, False
    if hasattr(exporter, "_session"):
        return f"legacy-{type(getattr(exporter, '_session')).__name__}", True
    return "unknown", False


def _warn_shadowed_proxy_vars() -> None:
    for scheme in ("https_proxy", "http_proxy", "all_proxy"):
        upper = scheme.upper()
        if scheme in os.environ and os.environ[scheme] == "" and os.environ.get(upper):
            print(
                f"WARN: Empty lowercase {scheme}='' shadows non-empty {upper} in Python's proxy resolution.",
                file=sys.stderr,
            )


def main() -> int:
    try:
        pkg_version = importlib.metadata.version("opentelemetry-exporter-otlp-proto-http")
    except importlib.metadata.PackageNotFoundError:
        print("FAIL: opentelemetry-exporter-otlp-proto-http is not installed.", file=sys.stderr)
        return 2

    try:
        transport_pkg_version = importlib.metadata.version("opentelemetry-exporter-http-transport")
    except importlib.metadata.PackageNotFoundError:
        transport_pkg_version = "n/a (<1.45.0)"

    _warn_shadowed_proxy_vars()
    print(f"opentelemetry-exporter-otlp-proto-http : {pkg_version}")
    print(f"opentelemetry-exporter-http-transport  : {transport_pkg_version}")
    print(f"NO_PROXY / no_proxy                    : {os.environ.get('no_proxy') or os.environ.get('NO_PROXY') or '<unset>'}")

    failures: list[str] = []
    for signal_name, exporter_cls in _load_exporters():
        exporter = exporter_cls()
        try:
            endpoint = exporter._endpoint
            transport_name, supports_env_proxies = _inspect_transport(exporter)
        finally:
            exporter.shutdown()

        expected_proxy, proxy_reason = _resolve_expected_proxy(endpoint)
        print(
            f"[{signal_name:7s}] endpoint={endpoint} | transport={transport_name} "
            f"(env_proxy={supports_env_proxies}) | proxy={_redact_proxy_url(expected_proxy) or 'DIRECT'} ({proxy_reason})"
        )
        if expected_proxy and not supports_env_proxies:
            failures.append(f"{signal_name} ({transport_name} -> {endpoint})")

    sys.stdout.flush()

    if failures:
        print(
            "\nFAIL: A proxy is configured for OTLP export, but the active transport in "
            f"{pkg_version} ignores HTTPS_PROXY/HTTP_PROXY for: {', '.join(failures)}. "
            "Upgrade opentelemetry-exporter-otlp-proto-http to >=1.45.1 (or pass session=requests.Session()).",
            file=sys.stderr,
        )
        return 1

    print("\nOK: Active OTLP/HTTP transport matches proxy configuration for all signals.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Here is the real output from running `verify_otlp_proxy.py` inside `python:3.13-slim` against both `1.45.0` and `1.45.1` with `OTEL_EXPORTER_OTLP_ENDPOINT=https://oneuptime.com/otlp` and an authenticated `HTTPS_PROXY`:

```text
# On opentelemetry-exporter-otlp-proto-http==1.45.0 (exits with status 1)
opentelemetry-exporter-otlp-proto-http : 1.45.0
opentelemetry-exporter-http-transport  : 0.66b0
NO_PROXY / no_proxy                    : 127.0.0.1,localhost,.svc.cluster.local
[traces ] endpoint=https://oneuptime.com/otlp/v1/traces | transport=Urllib3HTTPTransport (env_proxy=False) | proxy=http://***:***@egress-proxy.corp.internal:3128 (matched via urllib.request.getproxies())
[metrics] endpoint=https://oneuptime.com/otlp/v1/metrics | transport=Urllib3HTTPTransport (env_proxy=False) | proxy=http://***:***@egress-proxy.corp.internal:3128 (matched via urllib.request.getproxies())
[logs   ] endpoint=https://oneuptime.com/otlp/v1/logs | transport=Urllib3HTTPTransport (env_proxy=False) | proxy=http://***:***@egress-proxy.corp.internal:3128 (matched via urllib.request.getproxies())

FAIL: A proxy is configured for OTLP export, but the active transport in 1.45.0 ignores HTTPS_PROXY/HTTP_PROXY for: traces (Urllib3HTTPTransport -> https://oneuptime.com/otlp/v1/traces), metrics (Urllib3HTTPTransport -> https://oneuptime.com/otlp/v1/metrics), logs (Urllib3HTTPTransport -> https://oneuptime.com/otlp/v1/logs). Upgrade opentelemetry-exporter-otlp-proto-http to >=1.45.1 (or pass session=requests.Session()).
```

```text
# On opentelemetry-exporter-otlp-proto-http==1.45.1 (exits with status 0)
opentelemetry-exporter-otlp-proto-http : 1.45.1
opentelemetry-exporter-http-transport  : 0.66b1
NO_PROXY / no_proxy                    : 127.0.0.1,localhost,.svc.cluster.local
[traces ] endpoint=https://oneuptime.com/otlp/v1/traces | transport=RequestsHTTPTransport (env_proxy=True) | proxy=http://***:***@egress-proxy.corp.internal:3128 (matched via requests environment rules)
[metrics] endpoint=https://oneuptime.com/otlp/v1/metrics | transport=RequestsHTTPTransport (env_proxy=True) | proxy=http://***:***@egress-proxy.corp.internal:3128 (matched via requests environment rules)
[logs   ] endpoint=https://oneuptime.com/otlp/v1/logs | transport=RequestsHTTPTransport (env_proxy=True) | proxy=http://***:***@egress-proxy.corp.internal:3128 (matched via requests environment rules)

OK: Active OTLP/HTTP transport matches proxy configuration for all signals.
```

In our end-to-end live reproduction (tested in `python:3.13-slim` with a local HTTP `CONNECT` proxy forwarding to an HTTPS OTLP receiver presenting a private CA certificate and validating `x-oneuptime-token`):

- **`1.45.0` default:** 0 `CONNECT` requests reached the proxy and 0 payloads reached the receiver across traces, metrics, and logs (`NameResolutionError` directly against the endpoint host).
- **`1.45.0[requests]` + `session=requests.Session()`:** All 3 signals switched to `RequestsHTTPTransport`, tunneled via `CONNECT`, and returned `200 OK` with `x-oneuptime-token` intact.
- **`1.45.1` and `1.46.0` default:** All 3 signals tunneled cleanly through both unauthenticated and Basic-authenticated proxies (`Proxy-Authorization: Basic ...`), respected `NO_PROXY=127.0.0.1,localhost,.svc.cluster.local` for local sidecar exports, and delivered traces, metrics, and logs with `200 OK`.

## Troubleshooting Proxy Errors After Upgrading

If exports still fail after upgrading to `1.45.1+`, match the exact warning message from the exporter logger against this table:

| Observed Exporter Warning / Error Signature | Actual Root Cause | Fix |
| :--- | :--- | :--- |
| `HTTPSConnectionPool(host='oneuptime.com', port=443): ... Caused by NameResolutionError` or `ConnectTimeoutError` (no `ProxyError`) | Exporter bypassed the proxy entirely: still running `1.45.0` default `Urllib3HTTPTransport`, or `NO_PROXY` / `no_proxy` matched the destination (such as `NO_PROXY=*`), or a conflicting lowercase `https_proxy=""` shadowed `HTTPS_PROXY`. | Run `verify_otlp_proxy.py`, upgrade to `>=1.45.1`, and audit both uppercase and lowercase proxy/no-proxy vars. |
| `Caused by ProxyError('Unable to connect to proxy', OSError('Tunnel connection failed: 407 Proxy Authentication Required'))` | Proxy was reached, but credentials are missing, expired, or contain unencoded special characters (`@`, `:`, `!`, `#`). | Percent-encode credentials in `HTTPS_PROXY` (`urllib.parse.quote(password, safe="")`) or move proxy auth to a local Collector sidecar. |
| `Caused by ProxyError('Unable to connect to proxy', NewConnectionError("HTTPSConnection(host='egress-proxy...', port=3128): ... Connection refused"))` | Exporter honored `HTTPS_PROXY`, but the proxy hostname/port is wrong or blocked by a Kubernetes `NetworkPolicy`. | Verify DNS and TCP connectivity from the pod to the proxy address/port (`egress-proxy.corp.internal:3128`). |
| `Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate'))` | Proxy tunnel succeeded, but the endpoint (or TLS-inspecting proxy) cert is not trusted by `certifi`, `RequestsHTTPTransport` overwrote a custom `session.verify`, or an existing `REQUESTS_CA_BUNDLE` overrode `OTEL_EXPORTER_OTLP_CERTIFICATE`. | Set `OTEL_EXPORTER_OTLP_CERTIFICATE=/path/to/ca-bundle.pem` (or pass `certificate_file=`), unset or align `REQUESTS_CA_BUNDLE`, and do not rely on `session.verify` or `SSL_CERT_FILE`. |
| `ImportError: The 'requests' package is required to load a credential provider session` or `ModuleNotFoundError: No module named 'requests'` | Container still has bare `opentelemetry-exporter-otlp-proto-http==1.45.0` installed without the `[requests]` extra. | Upgrade to `opentelemetry-exporter-otlp-proto-http>=1.45.1` (which restores `requests` as a standard dependency). |

## References

- [opentelemetry-python Issue #5710: `opentelemetry-exporter-otlp-proto-http`: 1.45.0 ignores `HTTPS_PROXY`](https://github.com/open-telemetry/opentelemetry-python/issues/5710)
- [opentelemetry-python PR #5714: Restore `requests` as the default HTTP transport](https://github.com/open-telemetry/opentelemetry-python/pull/5714)
- [opentelemetry-python PR #5389: Switch default HTTP backend to urllib3](https://github.com/open-telemetry/opentelemetry-python/pull/5389)
- [opentelemetry-python PR #5715: Add environment proxy support to `Urllib3HTTPTransport` (`v1.46.0` / `0.67b0`)](https://github.com/open-telemetry/opentelemetry-python/pull/5715)
- [OpenTelemetry Python OTLP Exporter Documentation](https://opentelemetry-python.readthedocs.io/en/latest/exporter/otlp/otlp.html)
- [OpenTelemetry Python CHANGELOG](https://github.com/open-telemetry/opentelemetry-python/blob/main/CHANGELOG.md)
- [Requests Advanced Usage: Proxies](https://requests.readthedocs.io/en/latest/user/advanced/#proxies)
- [OneUptime OpenTelemetry Documentation](https://oneuptime.com/docs/telemetry/open-telemetry)
