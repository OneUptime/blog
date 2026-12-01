# How to Avoid Expensive Field Construction for Log Entries That Zap Will Sample Out

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, Zap, Logging, Performance

Description: Use Zap Logger.Check and CheckedEntry.Write to avoid expensive field work for sampled-out entries, and test the difference from a level-only guard.

---

Sampling can reduce log volume without reducing the cost of preparing those logs. If a call builds a large diagnostic string before calling Zap, Go performs that work even when the sampler later rejects the entry.

For **Zap v1.27.0**, use `Logger.Check` to make the logging decision before constructing expensive fields, then write through the returned checked entry. Checking only whether the severity is enabled does not consult the sampling decision.

## Move work behind the decision

Consider this application fragment:

```go
logger.Debug("inventory snapshot", zap.String("snapshot", buildSnapshot()))
```

`buildSnapshot()` runs while Go evaluates arguments. Zap cannot undo that work after receiving the field. The [Go specification](https://go.dev/ref/spec#Order_of_evaluation) describes function-call argument evaluation.

The guarded version is:

```go
if entry := logger.Check(zap.DebugLevel, "inventory snapshot"); entry != nil {
    entry.Write(zap.String("snapshot", buildSnapshot()))
}
```

The [Logger.Check documentation](https://pkg.go.dev/go.uber.org/zap@v1.27.0#Logger.Check) presents this API for avoiding work when a log will not be written. With a sampled core, the check includes the sampler's decision as well as level filtering.

Keep the message cheap and stable. A call such as `logger.Check(level, expensiveMessage())` still evaluates `expensiveMessage()` before checking. Move variable detail into fields that you construct inside the accepted branch.

## Compare three patterns with a runnable fixture

Use a scratch module pinned to `go.uber.org/zap@v1.27.0`. This program counts field construction directly instead of relying on noisy microsecond timings:

```go
package main

import (
    "fmt"
    "time"

    "go.uber.org/zap"
    "go.uber.org/zap/zapcore"
    "go.uber.org/zap/zaptest/observer"
)

func run(mode string) {
    base, entries := observer.New(zap.DebugLevel)
    logger := zap.New(zapcore.NewSamplerWithOptions(base, time.Hour, 2, 3))
    builds := 0
    buildSnapshot := func() string {
        builds++
        return fmt.Sprintf("snapshot-%d", builds)
    }
    for i := 0; i < 8; i++ {
        switch mode {
        case "eager":
            logger.Debug("inventory snapshot", zap.String("snapshot", buildSnapshot()))
        case "level-only":
            if logger.Core().Enabled(zap.DebugLevel) {
                logger.Debug("inventory snapshot", zap.String("snapshot", buildSnapshot()))
            }
        case "checked":
            if entry := logger.Check(zap.DebugLevel, "inventory snapshot"); entry != nil {
                entry.Write(zap.String("snapshot", buildSnapshot()))
            }
        }
    }
    fmt.Printf("%s: builds=%d records=%d\n", mode, builds, entries.Len())
}

func main() {
    run("eager")
    run("level-only")
    run("checked")
}
```

Expected output:

```text
eager: builds=8 records=4
level-only: builds=8 records=4
checked: builds=4 records=4
```

Each mode receives a fresh sampler. The one-hour interval prevents a short test from crossing a reset, and the two-initial/every-third policy keeps four of eight entries. Those are test parameters, not recommended production settings.

The level-only guard can still be useful when the entire level is disabled. Here Debug is enabled, so it passes for all eight calls and saves none of the field construction. The [sampler source](https://github.com/uber-go/zap/blob/v1.27.0/zapcore/sampler.go) performs its retention decision in `Check`, not in the level-only `Enabled` method.

## Do not check the same entry twice

Inside the accepted branch, call `entry.Write(...)`. Calling `logger.Debug(...)` there would run a second check and advance the sampler again. That can change which records survive and invalidate your measurements.

A checked entry is also not a reusable reservation. The [CheckedEntry implementation](https://github.com/uber-go/zap/blob/v1.27.0/zapcore/entry.go) returns it to a pool after writing. Write it once and do not retain it for later use or share it across goroutines.

Keep expensive diagnostics free of business side effects. Moving a function into a sampled branch means it runs less often. That is correct for formatting a snapshot, but wrong for updating application state, incrementing a required business counter, or performing work the request depends on.

## Check logger construction costs too

Attaching an already computed value with `With` still computes it immediately. `WithLazy` can defer contextual field evaluation, but it does not make an ordinary Go function call in its arguments lazy. Its retained object references can also reflect later object state. See the [WithLazy contract](https://pkg.go.dev/go.uber.org/zap@v1.27.0#Logger.WithLazy).

After changing a real logging site, compare representative CPU profiles or benchmarks with sampling enabled and disabled. Keep an output-equivalence check for accepted records. The goal is to skip diagnostic construction for rejected entries while preserving the content and behavior of records that are actually emitted.
