# How to Diagnose Cross-Request Log Loss When Zap Samples Identical Messages

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, Zap, Logging, Troubleshooting

Description: Explain why request-scoped Zap loggers share sampling counters, reproduce one request consuming another request's allowance, and choose a policy that preserves the required evidence.

---

Your HTTP middleware attaches a different `request_id` to each child logger. Yet during a burst, one request has all its progress logs while the next has none. If both use a shared sampled Zap core, request context does not create a separate sampling allowance.

This behavior is especially confusing when a trace shows that the missing request executed successfully. The trace and the logger are making different retention decisions. This walkthrough pins **Zap v1.27.0** and focuses on the lifetime and identity of the sampler, rather than the transport to your log backend.

## Follow the shared core

Zap samples using an entry's level and message. Request fields, trace IDs, logger names, and caller locations are not part of that key. In the [v1.27.0 sampler source](https://github.com/uber-go/zap/blob/v1.27.0/zapcore/sampler.go), `With` creates a new wrapper while retaining the same counter storage.

Consequently, this normal middleware pattern adds context without resetting sampling:

```go
requestLogger := base.With(zap.String("request_id", requestID))
requestLogger.Info("database lookup completed")
```

`Named("checkout")` also does not create a separate sampler. The [logger implementation](https://github.com/uber-go/zap/blob/v1.27.0/logger.go) keeps the underlying core while changing the logger name. This is useful contextual logging, but it is not request-level retention.

## Reproduce the interference in memory

Create a scratch Go module with `go.uber.org/zap@v1.27.0`. The following complete program uses Zap's [observer core](https://github.com/uber-go/zap/tree/v1.27.0/zaptest/observer) to inspect accepted entries without a writer or collector:

```go
package main

import (
    "fmt"
    "time"

    "go.uber.org/zap"
    "go.uber.org/zap/zapcore"
    "go.uber.org/zap/zaptest/observer"
)

func run(sample bool) (int, int) {
    observedCore, entries := observer.New(zap.InfoLevel)
    var core zapcore.Core = observedCore
    if sample {
        // Long interval makes this short fixture independent of second boundaries.
        core = zapcore.NewSamplerWithOptions(core, time.Hour, 2, 0)
    }
    base := zap.New(core)
    for _, requestID := range []string{"A", "B"} {
        child := base.Named(requestID).With(zap.String("request_id", requestID))
        for step := 0; step < 2; step++ {
            child.Info("database lookup completed", zap.Int("step", step))
        }
    }
    counts := map[string]int{}
    for _, entry := range entries.All() {
        id := entry.ContextMap()["request_id"].(string)
        counts[id]++
    }
    return counts["A"], counts["B"]
}

func main() {
    a, b := run(true)
    fmt.Printf("sampled: A=%d B=%d\n", a, b)
    a, b = run(false)
    fmt.Printf("unsampled: A=%d B=%d\n", a, b)
}
```

Expected output:

```text
sampled: A=2 B=0
unsampled: A=2 B=2
```

The one-hour interval and two-entry allowance are fixture settings, not recommended production values. `thereafter=0` drops all further matching entries until the interval resets. Request A consumes the shared allowance; creating request B's child logger does not replenish it.

Reverse the request order and the first request gets the allowance. Under concurrency, arrival order can interleave the retained entries across requests. Neither result means the sampler selected a coherent transaction for investigation.

## Decide what a missing request means

A search for `request_id=B` only finds records that survived all earlier stages. It cannot prove that request B did not execute. For request counts, durations, and error rates, use instrumentation intended to count those events; sampled log searches are not a complete denominator.

If you need all logs for selected requests, choose the request or trace once and propagate that decision through the operation. A message-frequency sampler cannot provide that guarantee. If you need a particular completion or audit record for every request, route it through an appropriately designed unsampled path with explicit delivery expectations.

Building a brand-new production logger for each request technically creates fresh sampler state, but it also changes the effective budget and logger lifecycle. It is a poor substitute for deciding the intended policy. A fleet of replicas likewise has separate process-local sampling state; adding replicas can change total retained volume.

The [Zap FAQ](https://github.com/uber-go/zap/blob/v1.27.0/FAQ.md) explains the choice to identify repetition by message. Keep request IDs as fields instead of formatting them into messages to evade that policy. Preserve predictable messages, measure sampling decisions separately, and test the behavior using the same parent/child logger construction your middleware actually uses.
