# How to Encode Bearer Tokens in OTLP Header Environment Variables Without Double Encoding

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Python, Authentication

Description: Encode OTLP environment header values once, preserve their separators, and distinguish environment serialization from ordinary exporter header maps.

A valid bearer token can fail before an OTLP request reaches the backend. An environment variable containing `authorization%3DBearer%2520demo-token` has lost its key/value separator and encoded its space twice. Depending on the exporter, the result can be a header parsing warning, a missing authorization header, or an authentication rejection.

The rule is to percent-encode each header **value once**, then assemble the environment string with literal `=` and `,` separators. Keep the original token as the source of truth.

## Understand the two representations

The [OTLP exporter specification](https://opentelemetry.io/docs/specs/otel/protocol/exporter/#specifying-headers-via-environment-variables) defines these variables as comma-separated `key=value` pairs using W3C Baggage formatting, without semicolon metadata:

```text
OTEL_EXPORTER_OTLP_HEADERS
OTEL_EXPORTER_OTLP_TRACES_HEADERS
OTEL_EXPORTER_OTLP_METRICS_HEADERS
OTEL_EXPORTER_OTLP_LOGS_HEADERS
```

The [W3C value grammar](https://www.w3.org/TR/baggage/#value) requires percent encoding for spaces and certain other characters. The encoded environment representation and the resulting request header therefore differ:

```text
Environment: authorization=Bearer%20demo-token
HTTP header: Authorization: Bearer demo-token
```

Use the same environment serialization for exporters supporting these variables over OTLP/HTTP or OTLP/gRPC. A gRPC exporter turns the decoded pair into request metadata.

Shell quotes only preserve the environment value as one shell argument. They do not percent-encode a space. Likewise, YAML quotes preserve a string; they do not perform the OTLP encoding step.

## Encode from the raw token

For a disposable example, the complete shell assignment is:

```bash
export OTEL_EXPORTER_OTLP_HEADERS='authorization=Bearer%20demo-token'
```

For dynamically supplied credentials, generate the value from the raw token. This Python startup fragment assumes a secret delivery mechanism has populated `OTLP_TOKEN`, containing only the token, without the `Bearer` prefix. Run it before constructing the exporter or starting SDK configuration:

```python
import os
from urllib.parse import quote

token = os.environ["OTLP_TOKEN"]
if not token or any(character.isspace() for character in token):
    raise ValueError("OTLP_TOKEN must be nonempty and contain no whitespace")

authorization = "Bearer " + token
os.environ["OTEL_EXPORTER_OTLP_HEADERS"] = (
    "authorization=" + quote(authorization, safe="")
)
```

This changes the current process environment. It does not update a parent shell or an exporter that already loaded its settings. For deployment-time generation, apply the same transformation in the component that supplies the application's environment.

Python's [`quote`](https://docs.python.org/3/library/urllib.parse.html#urllib.parse.quote) uses percent escapes; `safe=""` also encodes punctuation such as `/`. Encoding additional value characters is permitted. For example, the fake raw token `demo+/==` produces `authorization=Bearer%20demo%2B%2F%3D%3D` and decodes back to the original credential.

For multiple headers, encode the values separately before joining them:

```python
headers = {
    "authorization": authorization,
    "x-tenant-id": "demo-tenant",
}
os.environ["OTEL_EXPORTER_OTLP_HEADERS"] = ",".join(
    name + "=" + quote(value, safe="")
    for name, value in headers.items()
)
```

The tenant header is illustrative; use only headers your backend documents. Keep the names and structural separators outside the encoding call.

## Recognize the failure patterns

Using `demo-token` as the original token, these inputs have different meanings:

| Environment string | What went wrong |
| --- | --- |
| `authorization=Bearer%20demo-token` | Correct: one decoding step restores the space. |
| `authorization=Bearer%2520demo-token` | The value was encoded twice; one decoding step leaves literal `%20`. |
| `authorization%3DBearer%2520demo-token` | The assembled pair was encoded again, including its separator. |
| `authorization=Bearer+demo-token` | Form-style encoding replaced the space with `+`. |

Avoid `quote_plus` and default `urlencode` for this serialization. They use HTML form conventions. The [Python header parser](https://github.com/open-telemetry/opentelemetry-python/blob/main/opentelemetry-api/src/opentelemetry/util/re.py) uses `unquote`, which does not turn a plus sign into a space.

That parser also has a liberal mode for accepting some unencoded values. Acceptance differs across SDKs and versions, so a raw space working in one application is not a reason to depend on it elsewhere. The same source shows that malformed input may appear in warning messages; reproduce parsing problems with dummy credentials instead of copying production headers into logs or tickets.

## Keep explicit header maps unencoded

When passing a dictionary directly to the Python HTTP exporter, supply the ordinary header value:

```python
import os
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

exporter = OTLPSpanExporter(
    endpoint="https://telemetry.example.com/v1/traces",
    headers={"authorization": "Bearer " + os.environ["OTLP_TOKEN"]},
)
```

Replace the example URL with the backend's documented trace endpoint. The [Python HTTP header resolver](https://github.com/open-telemetry/opentelemetry-python/blob/main/exporter/opentelemetry-exporter-otlp-proto-http/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py) parses environment strings but copies explicit mapping values without percent-decoding them. Passing `Bearer%20...` in that dictionary sends the wrong authorization value.

## Verify the boundary and the export

First check round-tripping with disposable data:

```python
from urllib.parse import quote
from opentelemetry.util.re import parse_env_headers

expected = "Bearer demo+/=="
encoded = "authorization=" + quote(expected, safe="")
assert parse_env_headers(encoded) == {"authorization": expected}

double_encoded = "authorization=" + quote(quote(expected, safe=""), safe="")
assert parse_env_headers(double_encoded)["authorization"] != expected
print("Single encoding round-trips; double encoding changes the credential")
```

Run this in the application's Python environment to exercise its installed parser. It tests serialization, not backend authentication.

Before restarting the application, inspect which header configuration source it uses. A signal-specific setting can override the generic environment setting; an explicit constructor value can also take precedence. Check presence and configuration provenance without printing credentials. Then send one identifiable test span and find it in the expected backend tenant. If parsing succeeds but authentication still fails, check token expiry, permissions, destination, and the backend's required authentication scheme.

## References

- [OTLP exporter configuration](https://opentelemetry.io/docs/specs/otel/protocol/exporter/)
- [W3C Baggage value encoding](https://www.w3.org/TR/baggage/#value)
- [Python URL quoting functions](https://docs.python.org/3/library/urllib.parse.html#url-quoting)
- [OpenTelemetry Python environment header parser](https://github.com/open-telemetry/opentelemetry-python/blob/main/opentelemetry-api/src/opentelemetry/util/re.py)
- [OpenTelemetry Python HTTP header resolution](https://github.com/open-telemetry/opentelemetry-python/blob/main/exporter/opentelemetry-exporter-otlp-proto-http/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py)
