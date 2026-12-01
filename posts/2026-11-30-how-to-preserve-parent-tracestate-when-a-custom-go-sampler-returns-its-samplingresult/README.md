# How to Preserve Parent TraceState When a Custom Go Sampler Returns Its SamplingResult

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Go, Sampling

Description: Preserve incoming TraceState in every custom Go sampling result and verify that the child span and outbound propagation retain it for all three decisions.

A trace can keep the same trace ID while silently losing vendor state at one service boundary. In a custom Go sampler, a common cause is returning only `Decision` from `SamplingResult`. The omitted `Tracestate` field becomes an empty value. In OpenTelemetry Go SDK v1.47.0, the tracer builds the new span context from that returned field; it does not automatically substitute the parent's state. The assignment is explicit in the [Go tracer implementation](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/trace/tracer.go).

Copy the parent's state into every result unless the sampler intentionally changes it. This is independent of whether the decision is `Drop`, `RecordOnly`, or `RecordAndSample`. The built-in Go samplers follow this pattern in their [sampling implementation](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/trace/sampling.go).

## Preserve state where the result is constructed

The essential code is:

```go
parent := trace.SpanContextFromContext(p.ParentContext)
return sdktrace.SamplingResult{
    Decision:   decision,
    Tracestate: parent.TraceState(),
}
```

`Tracestate` is the field name in the SDK result; `TraceState()` is the API method. Preserve the value on early returns too. A sampler that handles a special operation in one branch and a fallback in another can accidentally copy state in only one of them.

If your sampler wraps another sampler, retain the delegate's complete result when adding attributes or changing the decision. Reconstructing a new result with just `Decision` can erase both its state and its returned attributes. If the delegate intentionally modifies state, replacing that state unconditionally with the parent also loses useful information.

## Verify extraction, span creation, and injection

This standalone check uses Go 1.26.0 and OpenTelemetry v1.47.0. Create an empty directory and initialize the module:

```sh
go mod init example.com/state-check
go get go.opentelemetry.io/otel@v1.47.0 go.opentelemetry.io/otel/sdk@v1.47.0
```

Save the following as `main.go` and run `go run .`:

```go
package main

import (
	"context"
	"fmt"

	"go.opentelemetry.io/otel/propagation"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	"go.opentelemetry.io/otel/trace"
)

type policySampler struct{ decision sdktrace.SamplingDecision }

func (s policySampler) ShouldSample(p sdktrace.SamplingParameters) sdktrace.SamplingResult {
	parent := trace.SpanContextFromContext(p.ParentContext)
	return sdktrace.SamplingResult{
		Decision:   s.decision,
		Tracestate: parent.TraceState(),
	}
}
func (s policySampler) Description() string { return "StatePreservingPolicy" }

func main() {
	propagator := propagation.TraceContext{}
	incoming := propagation.MapCarrier{
		"traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
		"tracestate":  "vendor=opaque,other=kept",
	}
	parentCtx := propagator.Extract(context.Background(), incoming)
	parent := trace.SpanContextFromContext(parentCtx)
	if !parent.IsValid() || !parent.IsRemote() {
		panic("fixture did not extract a valid remote parent")
	}
	cases := []struct {
		name     string
		decision sdktrace.SamplingDecision
	}{
		{"drop", sdktrace.Drop},
		{"record", sdktrace.RecordOnly},
		{"sample", sdktrace.RecordAndSample},
	}
	for _, tc := range cases {
		provider := sdktrace.NewTracerProvider(
			sdktrace.WithSampler(policySampler{decision: tc.decision}),
		)
		ctx, span := provider.Tracer("state-check").Start(parentCtx, "operation")
		sc := span.SpanContext()
		if sc.TraceID() != parent.TraceID() || sc.TraceState().String() != incoming["tracestate"] {
			panic("child lost trace identity or tracestate")
		}
		outgoing := propagation.MapCarrier{}
		propagator.Inject(ctx, outgoing)
		if outgoing["tracestate"] != incoming["tracestate"] {
			panic("outbound tracestate did not survive")
		}
		fmt.Printf("%s: recording=%t sampled=%t state=%s\n",
			tc.name, span.IsRecording(), sc.IsSampled(), outgoing["tracestate"])
		span.End()
		if err := provider.Shutdown(context.Background()); err != nil {
			panic(err)
		}
	}
}
```

The expected output is:

```text
drop: recording=false sampled=false state=vendor=opaque,other=kept
record: recording=true sampled=false state=vendor=opaque,other=kept
sample: recording=true sampled=true state=vendor=opaque,other=kept
```

The test deliberately installs each decision directly to exercise all result paths. It is a preservation test, not a recommended production sampling policy. In an application that should follow upstream decisions, compose the intended root policy with `sdktrace.ParentBased` and check any customized parent branches too.

The complete example ran locally. A second run that omitted the result's `Tracestate` assignment failed the child-state assertion, demonstrating the regression the check catches. No collector or exporter is involved. Preserving state is a context-propagation property; a dropped span still has a valid context that can travel to another service.

## Find the boundary that loses the state

Compare three points: the extracted parent context, the newly created span context, and the outbound carrier. If the parent is already empty, investigate input headers and extraction. If it disappears during `Start`, review the sampler result. If the new span retains it but the outbound request does not, check which context the client instrumentation injects and whether the propagation format is configured correctly.

The Go [TraceContext propagator](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/propagation/trace_context.go) extracts a remote parent and injects the state from the span context it is given. It can reject invalid state while still accepting a valid `traceparent`. The fixture therefore verifies a valid remote parent and compares the full expected state rather than treating the presence of a trace ID as proof that every field survived.

Use a fresh carrier for each outbound request, as the example does. Also confirm you inject the context returned by `Start`; injecting the original parent context would bypass the child and could hide this bug.

## Change only the state you own

When your sampler needs to update its own entry, derive the new value from the parent using `TraceState.Insert`, handle its error, and return the resulting state. The [Go TraceState API](https://pkg.go.dev/go.opentelemetry.io/otel/trace@v1.47.0#TraceState.Insert) returns a new value and validates keys and values. Inserting an entry can evict the rightmost member when the list is full, so intentional modification needs a more specific assertion than exact equality.

Keep this regression test focused on the expected behavior: exact preservation when no change is intended, and preservation of unrelated entries when your sampler updates its own entry. A backend view of trace IDs alone cannot establish either property.
