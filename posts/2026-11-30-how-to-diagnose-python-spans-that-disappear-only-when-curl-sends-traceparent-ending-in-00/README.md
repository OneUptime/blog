# How to Diagnose Python Spans That Disappear Only When curl Sends traceparent Ending in 00

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Python, Sampling, Distributed Tracing

Description: Reproduce missing Python spans with three curl requests, inspect the incoming sampled flag, and separate parent-based sampling from export failures.

A Python service exports a span for a plain curl request, but exports nothing when the request includes `traceparent`. If that header ends in `00`, inspect the sampling decision before changing your exporter. You may have supplied a valid parent that explicitly carries an unset sampled bit.

This exact symptom appears in [OpenTelemetry Python issue 4430](https://github.com/open-telemetry/opentelemetry-python/issues/4430). The following reproduction uses Python 3.13 and released OpenTelemetry Python **1.45.2**. It creates one server span per request so framework-generated child spans cannot obscure the result.

## Decode the last field correctly

Consider this header:

```text
00-94df63b03874c83da3cc8e207789df94-17fb4659f79f7ca2-00
```

The first field is the version. The last field contains trace flags; bit zero is the sampled flag. `00` leaves it unset, while `01` sets it. Both are valid values. The flags communicate tracing information from the caller; they are not proof that any backend has stored a span. Applications should inspect the bit rather than compare the entire flags field with `01`. [W3C Trace Context](https://www.w3.org/TR/trace-context/#sampled-flag)

In this Python release, the default sampler is parent based with an always-on root. A request without a valid parent is sampled. A valid remote parent with its sampled bit unset selects the default remote-unsampled delegate, which drops the local span. [Pinned Python sampling implementation](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/sampling.py)

## Reproduce the decision with curl

Use an isolated directory and environment:

```bash
python3.13 -m venv .venv
.venv/bin/pip install opentelemetry-api==1.45.2 opentelemetry-sdk==1.45.2
```

Save this as `app.py`:

```python
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

from opentelemetry import trace
from opentelemetry.context import Context
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import ConsoleSpanExporter, SimpleSpanProcessor
from opentelemetry.trace import SpanKind
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator

provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))
tracer = provider.get_tracer("curl-sampling-probe")
propagator = TraceContextTextMapPropagator()
print(provider.sampler.get_description(), flush=True)


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        carrier = {key.lower(): value for key, value in self.headers.items()}
        parent = propagator.extract(carrier, context=Context())
        parent_sc = trace.get_current_span(parent).get_span_context()
        with tracer.start_as_current_span(
            "probe", context=parent, kind=SpanKind.SERVER
        ) as span:
            result = {
                "parent_valid": parent_sc.is_valid,
                "parent_remote": parent_sc.is_remote,
                "parent_sampled": parent_sc.trace_flags.sampled,
                "recording": span.is_recording(),
                "sampled": span.get_span_context().trace_flags.sampled,
                "trace_id": f"{span.get_span_context().trace_id:032x}",
            }
        body = json.dumps(result).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)


server = HTTPServer(("127.0.0.1", 8000), Handler)
try:
    server.serve_forever()
finally:
    server.server_close()
    provider.shutdown()
```

Start it with an explicit sampler to make the test independent of an inherited environment variable:

```bash
OTEL_TRACES_SAMPLER=parentbased_always_on .venv/bin/python app.py
```

In another terminal, send three requests:

```bash
curl -sS http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/   -H 'traceparent: 00-94df63b03874c83da3cc8e207789df94-17fb4659f79f7ca2-00'
curl -sS http://127.0.0.1:8000/   -H 'traceparent: 00-94df63b03874c83da3cc8e207789df94-17fb4659f79f7ca2-01'
```

The expected results are:

| Request | Valid parent | Local recording | Local sampled | Console span |
| --- | --- | --- | --- | --- |
| No header | false | true | true | Yes |
| Header ending `00` | true | false | false | No |
| Header ending `01` | true | true | true | Yes |

Both header-bearing requests retain the supplied trace ID. Reusing it here holds parentage constant for a controlled comparison; it is not an example of generating production request identifiers. The test was run locally against the pinned SDK, and exactly two console spans were produced.

## Apply the diagnosis to your application

Capture these values at the boundary where your framework creates its server span. Inspect recording state while the span is open: an ended span no longer records. The object returned by propagation is a context carrier, so its own recording state is not the local server span's recording state. Python extraction marks a valid incoming context remote and wraps it in a non-recording span. [Pinned propagation implementation](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-api/src/opentelemetry/trace/propagation/tracecontext.py)

If `parent_valid` is false, investigate malformed identifiers, a stripped header, or a different configured propagator. In this example extraction starts from an empty `Context()`, so an invalid header falls back to the root branch. In application code, extraction into an existing context may preserve that context instead.

If the local span is recording and sampled but absent from your backend, the diagnosis moves downstream: confirm that the span ends, that its provider has a processor, and that exporter requests succeed. For batch processing, flush before a short-lived process exits and inspect queue pressure. A sampled flag does not establish successful export or ingestion.

## Choose the intended policy

For a debugging request that should participate in a sampled trace, send a valid sampled parent or omit the synthetic parent and let the root sampler decide. In production, correct the caller's propagation policy rather than mechanically rewriting every `00` to `01`.

Setting `OTEL_TRACES_SAMPLER=always_on` is a useful isolated comparison: it makes this SDK sample despite an unsampled parent. It also changes service-wide behavior and can create sampled fragments of traces whose upstream spans were never recorded. Keep parent-based sampling when honoring upstream decisions is your intended policy. Once the three-request experiment behaves as expected, restore the production configuration and investigate only the remaining discrepancies.
