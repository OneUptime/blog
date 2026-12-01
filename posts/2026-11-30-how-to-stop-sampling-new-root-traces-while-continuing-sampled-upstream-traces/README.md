# How to Stop Sampling New Root Traces While Continuing Sampled Upstream Traces

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Sampling, Python, Distributed Tracing

Description: Configure parentbased_always_off and verify that new roots are dropped while sampled upstream traces and their local children continue recording.

A service sometimes needs to stop initiating sampled traces while remaining visible inside traces selected by an upstream service. Examples include an internal worker whose callers own the tracing budget, or a staged rollout where only designated entry points decide which requests to retain.

The configuration for that policy is **parent based with an always-off root**. Plain always-off suppresses every sampling decision, including decisions for children of sampled parents. Keeping those two policies distinct prevents a seemingly harmless volume reduction from creating gaps in upstream traces.

## Configure the root branch

For SDK configuration that supports the standard environment variables, set:

```bash
export OTEL_TRACES_SAMPLER=parentbased_always_off
```

There is no ratio argument to supply for this sampler. `OTEL_TRACES_SAMPLER_ARG` is not what switches the root behavior here. The standard explicitly maps `parentbased_always_off` to a parent-based sampler whose root delegate is always-off. [SDK environment variables](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/)

For manual initialization in Python, the equivalent is:

```python
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.sampling import ALWAYS_OFF, ParentBased

provider = TracerProvider(sampler=ParentBased(root=ALWAYS_OFF))
```

This article tests Python 3.13 with OpenTelemetry API and SDK **1.45.2**. In that release, `TracerProvider()` consults the environment when no sampler is supplied. Passing a sampler explicitly selects that object instead. Configure the provider used by your instrumentation before it creates application spans; changing an environment variable in a running process does not reconfigure the existing provider. [Pinned provider initialization](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/__init__.py)

The resulting policy is:

| Parent at span creation | Expected decision |
| --- | --- |
| No valid parent | Drop |
| Sampled remote parent | Record and sample |
| Unsampled remote parent | Drop |
| Sampled local parent | Record and sample |
| Unsampled local parent | Drop |

Only the first row uses your root delegate. The other four rows use the default parent delegates. These defaults are specified by OpenTelemetry and implemented in the pinned Python sampler. [ParentBased definition](https://opentelemetry.io/docs/specs/otel/trace/sdk/#parentbased), [Python implementation](https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/sampling.py)

## Run an acceptance test before rollout

Create a disposable environment:

```bash
python3.13 -m venv .venv
.venv/bin/pip install opentelemetry-api==1.45.2 opentelemetry-sdk==1.45.2
```

Save the following as `verify_policy.py`. It checks a local child as well as the boundary span, and observes finished spans through an in-memory exporter.

```python
from opentelemetry.context import Context
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator

provider = TracerProvider()  # Read OTEL_TRACES_SAMPLER at construction.
exporter = InMemorySpanExporter()
provider.add_span_processor(SimpleSpanProcessor(exporter))
tracer = provider.get_tracer("root-off-acceptance")
propagator = TraceContextTextMapPropagator()
prefix = "00-94df63b03874c83da3cc8e207789df94-17fb4659f79f7ca2-"
cases = [
    ("new-root", {}, False),
    ("upstream-00", {"traceparent": prefix + "00"}, False),
    ("upstream-01", {"traceparent": prefix + "01"}, True),
    ("invalid-parent", {"traceparent": "broken"}, False),
]

try:
    print(provider.sampler.get_description())
    for name, carrier, expected in cases:
        parent = propagator.extract(carrier, context=Context())
        with tracer.start_as_current_span(name, context=parent) as span:
            with tracer.start_as_current_span("local-" + name) as child:
                for current in (span, child):
                    assert current.is_recording() == expected, name
                    assert current.get_span_context().trace_flags.sampled == expected, name
                print(name, "recording=", span.is_recording())
    names = sorted(span.name for span in exporter.get_finished_spans())
    assert names == ["local-upstream-01", "upstream-01"], names
    print("exported:", names)
finally:
    provider.shutdown()
```

Run it with the desired configuration:

```bash
OTEL_TRACES_SAMPLER=parentbased_always_off .venv/bin/python verify_policy.py
```

Only `upstream-01` and `local-upstream-01` should appear in the exported list. The new root and invalid-header case produce non-recording contexts whose local children remain unsampled. The test uses fresh empty contexts for extraction so another test's active span cannot accidentally become the parent.

The script was executed against the pinned release. As a negative control, running it with `OTEL_TRACES_SAMPLER=always_off` fails the `upstream-01` assertion. That failure proves the acceptance test distinguishes the two policies, rather than merely checking that overall export volume decreased.

## Interpret production results carefully

A continuing sampled trace does not require an upstream span to already exist in your backend. The SDK uses the propagated sampled bit when creating the child. It does not query the backend for the parent, and an upstream exporter failure can still leave the trace incomplete.

Likewise, a broken propagation path becomes much more visible under this policy. When a sampled request loses its parent context, the downstream operation becomes a new root and is dropped. If an expected continuation disappears, inspect the trace ID, parent validity, and sampled bit at the actual span-creation boundary before raising export queue limits.

Use a small deployment first and send both a request with a valid sampled parent and a request without a parent. Confirm that the former retains its trace ID and produces backend data, while the latter does not produce sampled spans. The in-memory test establishes SDK behavior; that deployment check adds your instrumentation, transport, and backend to the evidence.

## Keep the policy's limits explicit

This setting is not a hard cap on trace volume: sampled upstream traffic continues to generate spans. It also does not remove instrumentation overhead or prevent context propagation. Unsampled spans can still carry identifiers used for downstream continuity and log correlation.

Keep request and error metrics available independently of sampled traces. A new root that encounters an error after creation remains subject to the original head-sampling decision. If every service uses this policy and no caller supplies sampled context, your system will initiate no sampled traces at all. Assign the root decision to a deliberate entry point and verify that its context reaches the services expected to continue it.
