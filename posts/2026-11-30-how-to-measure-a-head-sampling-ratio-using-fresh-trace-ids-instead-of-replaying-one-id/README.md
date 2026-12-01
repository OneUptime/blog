# How to Measure a Head-Sampling Ratio Using Fresh Trace IDs Instead of Replaying One ID

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Go, Sampling, Testing

Description: Measure a trace sampling ratio over independent root trace IDs, compare it with repeated-ID results, and separate parent decisions from exporter delivery.

You configure a 10% sampler, replay a request 1,000 times, and see either every request or none of them sampled. That result may be correct. If each request reuses the same trace ID, a deterministic ratio sampler repeats the same decision. You have measured one trace many times, not a population of independent traces.

There is another trap: an incoming sampled parent can bypass the root ratio entirely when you use parent-based sampling. A useful measurement must therefore control both identifier generation and parent context.

## Define the experiment

Measure this quantity at the sampling boundary:

```text
sampled root decisions / eligible root decisions
```

Use one fresh, random, valid trace ID for each eligible root. Do not use total exported spans as the numerator: traces can contain different numbers of spans, and downstream losses can change the observed count.

The example targets released OpenTelemetry Go **v1.47.0** and was run with Go **1.26.0**. Its `TraceIDRatioBased` implementation makes a deterministic comparison using bits from the supplied trace ID. Reusing that ID at a fixed ratio repeats the result. The parent-based wrapper selects the ratio delegate only when there is no valid parent. [Pinned Go sampling implementation](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/trace/sampling.go)

As of this article's publication, the specification deprecates `TraceIdRatioBased` in favor of `ProbabilitySampler` and preserves the original behavior until at least January 1, 2027. This example diagnoses the released Go API shown here; it does not assume a replacement API is available in every SDK. Keep the sampler name and version alongside your measurement. [Sampler compatibility policy](https://opentelemetry.io/docs/specs/otel/trace/sdk/#traceidratiobased)

## Compare replayed and fresh IDs

Create a disposable module with Go 1.26 or later, matching the SDK's minimum requirement:

```bash
mkdir sampling-check
cd sampling-check
go mod init example.com/sampling-check
go get go.opentelemetry.io/otel/sdk/trace@v1.47.0
```

Save this as `main.go`:

```go
package main

import (
    "context"
    "crypto/rand"
    "fmt"

    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    "go.opentelemetry.io/otel/trace"
)

func keep(s sdktrace.Sampler, ctx context.Context, id trace.TraceID) bool {
    return s.ShouldSample(sdktrace.SamplingParameters{
        ParentContext: ctx, TraceID: id, Name: "probe", Kind: trace.SpanKindServer,
    }).Decision == sdktrace.RecordAndSample
}

func main() {
    const n = 10000
    root := context.Background()
    sampler := sdktrace.ParentBased(sdktrace.TraceIDRatioBased(0.10))
    ids := make([]trace.TraceID, 0, n)
    seen := make(map[trace.TraceID]bool, n)
    for len(ids) < n {
        var id trace.TraceID
        if _, err := rand.Read(id[:]); err != nil { panic(err) }
        if id.IsValid() && !seen[id] {
            seen[id] = true
            ids = append(ids, id)
        }
    }

    replayed, fresh := 0, 0
    first := keep(sampler, root, ids[0])
    for _, id := range ids {
        repeated := keep(sampler, root, ids[0])
        if repeated != first { panic("replayed ID changed decision") }
        if repeated { replayed++ }
        if keep(sampler, root, id) { fresh++ }
    }
    fmt.Printf("replayed: %d/%d; fresh: %d/%d (%.2f%%)\n",
        replayed, n, fresh, n, 100*float64(fresh)/n)

    for _, ratio := range []float64{0, 1} {
        control := sdktrace.ParentBased(sdktrace.TraceIDRatioBased(ratio))
        for _, id := range ids {
            if keep(control, root, id) != (ratio == 1) {
                panic("endpoint ratio control failed")
            }
        }
    }
    for _, sampled := range []bool{false, true} {
        flags := trace.TraceFlags(0)
        if sampled { flags = trace.FlagsSampled }
        accepted := 0
        for _, id := range ids {
            parent := trace.NewSpanContext(trace.SpanContextConfig{
                TraceID: id, SpanID: trace.SpanID{1},
                TraceFlags: flags, Remote: true,
            })
            ctx := trace.ContextWithRemoteSpanContext(root, parent)
            decision := keep(sampler, ctx, id)
            if decision != sampled { panic("parent control failed") }
            if decision { accepted++ }
        }
        fmt.Printf("remote sampled=%t: %d/%d\n", sampled, accepted, n)
    }
}
```

Run `go run .`. The repeated-ID count must be either zero or 10,000. The fresh-ID count should fluctuate around 1,000. The parent controls must report zero for unsampled parents and 10,000 for sampled parents, even though the configured root ratio remains 10%.

The program uses `crypto/rand` to generate random bytes and checks both identifier validity and uniqueness. Changing only the parent span ID, the request URL, or a timestamp does not generate a new trace ID. [Go random-byte API](https://pkg.go.dev/crypto/rand#Read), [SDK Go version requirement](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/go.mod)

## Allow normal statistical variation

For independent trials at probability `p`, the sampled count has mean `N × p` and standard deviation `sqrt(N × p × (1 - p))`. At `N = 10,000` and `p = 0.10`, those values are 1,000 and 30. A rough two-standard-deviation range is therefore 940–1,060 sampled traces, or 9.4%–10.6%. [NIST binomial distribution reference](https://www.itl.nist.gov/div898/handbook/eda/section3/eda366i.htm)

That range describes ordinary variation; it is not a deterministic correctness assertion. Even a correct implementation occasionally falls outside it. The example deliberately asserts deterministic invariants and prints the probabilistic result rather than making a narrow statistical interval a flaky test gate.

For repeatable regression testing, save a sufficiently large random ID corpus and compare decisions against that same corpus for a fixed implementation. For a distribution check, generate new independent IDs and record the sample size. Avoid sequential handcrafted IDs whose relevant bits occupy only a small part of the ID space.

## Separate sampler behavior from delivery

The code invokes the actual sampler but does not create spans or install an exporter. That isolates root selection and parent overrides. A native run checked all 10,000 IDs, both endpoint-ratio controls, and both parent controls; no backend delivery claim follows from those checks.

For an application-level measurement, send requests without a parent to an entry point whose SDK generates fresh root IDs, then confirm those IDs are distinct. Count sampled decisions before the exporter, and compare that count separately with successful delivery. Queue drops, retries, Collector policies, and backend retention belong to the delivery investigation.

Finally, report the denominator explicitly. A 10% root policy can coexist with a much higher percentage of sampled incoming requests when many callers already send sampled parents. Mixing those populations hides the behavior you are trying to measure.
