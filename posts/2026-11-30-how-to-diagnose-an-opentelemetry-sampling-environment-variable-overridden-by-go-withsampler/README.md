# How to Diagnose an OpenTelemetry Sampling Environment Variable Overridden by Go WithSampler

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Go, Sampling

Description: Reproduce why Go WithSampler takes precedence over OTEL_TRACES_SAMPLER, distinguish startup configuration from live updates, and verify the effective root-span decision locally.

You set `OTEL_TRACES_SAMPLER=always_off`, restart the service, and still see newly sampled spans. Before investigating the exporter, inspect how the application constructs its tracer provider. In OpenTelemetry Go SDK v1.47.0, an explicit non-nil `sdktrace.WithSampler(...)` overrides the sampler chosen from the environment. The [provider source and WithSampler documentation](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/trace/provider.go) state that precedence.

This often happens in a shared initialization helper that always adds `WithSampler(AlwaysSample())`, including when operators expect deployment variables to control sampling. Reading the environment correctly does not help if a later provider option replaces that selection.

## Reproduce the precedence with a root span

Use Go 1.26.0 and the pinned SDK in an empty directory:

```sh
go mod init example.com/sampler-precedence
go get go.opentelemetry.io/otel/sdk@v1.47.0
```

Save this as `main.go`:

```go
package main

import (
	"context"
	"fmt"
	"os"

	sdktrace "go.opentelemetry.io/otel/sdk/trace"
)

func probe(label string, provider *sdktrace.TracerProvider) {
	_, span := provider.Tracer("precedence-check").Start(context.Background(), label)
	fmt.Printf("%s: recording=%t sampled=%t\n",
		label, span.IsRecording(), span.SpanContext().IsSampled())
	span.End()
}

func main() {
	fmt.Printf("sampler=%q arg=%q\n",
		os.Getenv("OTEL_TRACES_SAMPLER"), os.Getenv("OTEL_TRACES_SAMPLER_ARG"))
	envProvider := sdktrace.NewTracerProvider()
	codeProvider := sdktrace.NewTracerProvider(
		sdktrace.WithSampler(sdktrace.AlwaysSample()),
	)
	probe("environment", envProvider)
	probe("WithSampler", codeProvider)

	// Demonstrate that changing the process environment is not a live reload.
	if err := os.Setenv("OTEL_TRACES_SAMPLER", "always_on"); err != nil {
		panic(err)
	}
	probe("existing after env change", envProvider)
	newProvider := sdktrace.NewTracerProvider()
	probe("new after env change", newProvider)
	for _, provider := range []*sdktrace.TracerProvider{envProvider, codeProvider, newProvider} {
		if err := provider.Shutdown(context.Background()); err != nil {
			panic(err)
		}
	}
}
```

Run it with an explicitly empty argument so a value inherited from your shell cannot complicate the experiment:

```sh
OTEL_TRACES_SAMPLER=always_off OTEL_TRACES_SAMPLER_ARG= go run .
```

The expected output is:

```text
sampler="always_off" arg=""
environment: recording=false sampled=false
WithSampler: recording=true sampled=true
existing after env change: recording=false sampled=false
new after env change: recording=true sampled=true
```

The first two probes use the same process environment. Their only relevant difference is the explicit sampler option. The later probes show that `os.Setenv` changes what a newly constructed provider reads, while the existing provider keeps its sampler. This is a local diagnostic program, not a suggestion to construct providers repeatedly in a running service.

The program creates roots using `context.Background()` and obtains tracers directly from each provider. That removes an upstream parent's decision and global provider registration from the experiment. There is no exporter: the sampled flag is inspected before any network path can affect the result. The [Go tracer implementation](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/trace/tracer.go) shows that sampling happens as the span is created.

## Decide which configuration source owns sampling

If deployment variables should control the policy, remove the unconditional `WithSampler` option from the actual provider initialization. Keep the application's resource, processors, and exporters configured as required. A minimal provider then reads the supported sampler environment settings itself:

```go
provider := sdktrace.NewTracerProvider()
```

If application code should own sampling, keep the explicit option and make that choice visible in startup diagnostics. For example, record the configured sampler's `Description()` alongside a message identifying code as the source. Logging the environment values alone can mislead operators when they are overridden. Never dump the complete process environment just to inspect these two settings.

Search application and shared initialization code for both the constructor and the option:

```sh
rg -n 'NewTracerProvider|WithSampler' .
```

Follow any option slices passed into the constructor. In this version, provider options are applied in order, so a later non-nil sampler option can also replace an earlier one. Fix the configuration path that supplies the option instead of repeatedly changing deployment values that cannot win.

## Check the sampler name and argument together

`OTEL_TRACES_SAMPLER_ARG` is an argument to a selected sampler; it does not select a ratio sampler by itself. For a root ratio of zero that still respects sampled upstream parents, use:

```sh
OTEL_TRACES_SAMPLER=parentbased_traceidratio OTEL_TRACES_SAMPLER_ARG=0 go run .
```

The environment provider's root probes remain unsampled, while the explicit `AlwaysSample` provider still samples. A separate run with `OTEL_TRACES_SAMPLER` empty and only `OTEL_TRACES_SAMPLER_ARG=0` leaves the default root decision sampled. All three startup configurations were executed locally for this guide.

The [versioned environment parser](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/trace/sampler_env.go) lists the supported names and parses ratio arguments. The [environment-variable specification](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/#general-sdk-configuration) explains their relationship. Inspect SDK diagnostics for invalid names or arguments; an invalid setting is not a reliable way to disable tracing.

## Separate a configuration issue from expected inheritance

With a parent-based policy, an incoming sampled parent can produce sampled children even when the root ratio is zero. Test a true root and a request with an upstream parent separately. Also distinguish newly created spans from spans that were already queued before a configuration rollout.

If the local root probe behaves correctly but the application does not, confirm that the running process received the intended variables before provider construction and that its instrumentation uses that configured provider. Sampling environment variables are startup inputs for this SDK path. A deployment change needs the normal process rollout, or a deliberately implemented runtime sampler mechanism, to affect an existing provider.
