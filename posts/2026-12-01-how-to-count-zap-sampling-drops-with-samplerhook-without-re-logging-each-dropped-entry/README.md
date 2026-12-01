# How to Count Zap Sampling Drops with SamplerHook Without Re-Logging Each Dropped Entry

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, Zap, Logging, Observability

Description: Instrument Zap sampling decisions with inexpensive concurrency-safe counters, interpret them correctly, and keep the sampling hook out of the logging path.

---

Sampling protects a busy service from repetitive logging, but silent drops make incident investigation harder. A useful compromise is to count the sampler's decisions while retaining the normal sampled output. A metric can show that a burst suppressed thousands of entries without writing thousands of replacement messages.

Zap provides `zapcore.SamplerHook` for this purpose. The examples below target **Zap v1.27.0** and use Go's typed atomic counters, available in Go 1.19 and later. They report decisions at one sampler, not end-to-end delivery to a log backend.

## Keep the hook small

The [SamplerHook API](https://pkg.go.dev/go.uber.org/zap@v1.27.0/zapcore#SamplerHook) receives an entry and a decision bit field. Check the relevant bits rather than treating the decision as an ordinary enumeration. Use thread-safe counters because many goroutines may log concurrently.

Here is a complete local fixture. Add `go.uber.org/zap@v1.27.0` to a scratch module before running it:

```go
package main

import (
    "fmt"
    "sync/atomic"
    "time"

    "go.uber.org/zap"
    "go.uber.org/zap/zapcore"
    "go.uber.org/zap/zaptest/observer"
)

func main() {
    var kept atomic.Uint64
    var dropped atomic.Uint64
    observedCore, entries := observer.New(zap.InfoLevel)
    core := zapcore.NewSamplerWithOptions(
        observedCore, time.Hour, 2, 3,
        zapcore.SamplerHook(func(_ zapcore.Entry, decision zapcore.SamplingDecision) {
            if decision&zapcore.LogSampled != 0 {
                kept.Add(1)
            }
            if decision&zapcore.LogDropped != 0 {
                dropped.Add(1)
            }
        }),
    )
    logger := zap.New(core)
    for i := 1; i <= 8; i++ {
        logger.Info("poll completed", zap.Int("attempt", i))
    }
    logger.Debug("disabled debug event")
    fmt.Printf("kept=%d dropped=%d observed=%d\n",
        kept.Load(), dropped.Load(), entries.Len())
}
```

Expected output:

```text
kept=4 dropped=4 observed=4
```

The sampler keeps attempts 1, 2, 5, and 8. The long interval makes the fixture independent of one-second boundaries; it is not a production recommendation. Debug is disabled at the underlying core, so that extra call does not increment either counter.

The [sampler implementation](https://github.com/uber-go/zap/blob/v1.27.0/zapcore/sampler.go) invokes the hook during the decision path. A slow callback therefore makes logging slower. Avoid network calls, expensive label construction, locks shared with request processing, or emitting another log through the same logger. Re-logging a drop can recurse into the hook and undo the volume reduction you wanted.

## Attach it to the sampler you already have

If your application builds a production logger from a `zap.Config`, assign its sampling hook before `Build` instead of wrapping it in a second sampler:

```go
cfg := zap.NewProductionConfig()
cfg.Sampling.Hook = func(_ zapcore.Entry, decision zapcore.SamplingDecision) {
    if decision&zapcore.LogDropped != 0 {
        dropped.Add(1)
    }
}
logger, err := cfg.Build()
```

This fragment assumes `dropped` is an existing `atomic.Uint64`; handle `err` using your application's startup policy. It also assumes the production preset's non-nil sampling configuration. For a custom configuration, first decide whether sampling is enabled and initialize `Sampling` accordingly. The [SamplingConfig definition](https://github.com/uber-go/zap/blob/v1.27.0/config.go) exposes `Hook` directly.

With two nested samplers, the inner hook only sees entries accepted by the outer sampler. Adding their counters together would not produce a meaningful count of application log calls.

## Export decisions as metrics

Expose monotonically increasing counters through your existing metrics endpoint or telemetry SDK. Names such as `app_log_sampling_kept_total` and `app_log_sampling_dropped_total` make their scope clear. A short-window drop fraction is:

```text
increase(dropped) / (increase(kept) + increase(dropped))
```

Handle an empty denominator and process restarts using your metrics system's counter functions. Avoid request IDs, trace IDs, user IDs, or raw messages as metric labels. If you need breakdowns, use a small, predefined set such as severity and component.

A kept decision means this sampler allowed the entry onward. It does not prove that a writer succeeded, an agent read the bytes, or a backend indexed the record. Track those later stages independently. The observer fixture has a simple single core, which is why its accepted count matches its stored entries exactly.

Finally, use the counters to annotate investigations. A sudden rise in sampling drops explains why log frequency no longer tracks event frequency. It can justify a bounded diagnostic policy change while preserving an accurate record of how much evidence was suppressed.
