# How to Keep Error Logs Unsampled While Applying Zerolog Burst Sampling to Debug Output

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, Zerolog, Logging, Observability

Description: Apply a Zerolog burst sampler only to Debug events, preserve Error events at the sampling stage, and verify the policy with an executable mixed-severity fixture.

---

A noisy Debug stream can overwhelm useful error diagnostics. Applying a basic sampler to the entire logger reduces volume, but it also samples errors. Zerolog's `LevelSampler` lets you assign sampling policy by severity while keeping a single contextual logger.

The examples use **Zerolog v1.34.0**. “Unsampled errors” means the sampler accepts them; it does not guarantee that a full writer buffer, collector, or storage backend will retain them.

## Put the burst sampler inside the Debug slot

For an application that already owns its logger setup, the essential configuration is:

```go
logger := zerolog.New(output).Level(zerolog.DebugLevel).Sample(zerolog.LevelSampler{
    DebugSampler: &zerolog.BurstSampler{
        Burst:       5,
        Period:      time.Second,
        NextSampler: &zerolog.BasicSampler{N: 100},
    },
})
```

Here `output` is your existing `io.Writer`. The [Zerolog README](https://github.com/rs/zerolog/blob/v1.34.0/README.md#log-sampling) documents this composition. The Debug sampler admits an initial burst, then delegates additional Debug events to a basic sampler. Error has no configured sampler, so `LevelSampler` allows it through.

The same applies to Info and Warn in this configuration. An unset per-level sampler means accept, not drop. Trace would also be accepted by `LevelSampler`, but this logger's Debug threshold filters Trace earlier.

A burst allowance is not a hard maximum when `NextSampler` is present. If you need to reject all further Debug entries until the period resets, omit `NextSampler`. Be aware that this can remove the very Debug event you need during a long incident.

## Verify mixed traffic

Create a scratch module with `github.com/rs/zerolog@v1.34.0`. This complete program uses a long test interval so the short loop does not cross a reset:

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io"
    "time"

    "github.com/rs/zerolog"
)

func main() {
    var output bytes.Buffer
    zerolog.SetGlobalLevel(zerolog.DebugLevel)
    logger := zerolog.New(&output).Level(zerolog.DebugLevel).Sample(zerolog.LevelSampler{
        DebugSampler: &zerolog.BurstSampler{
            Burst:       3,
            Period:      time.Hour,
            NextSampler: &zerolog.BasicSampler{N: 3},
        },
    })
    for i := 1; i <= 8; i++ {
        logger.Debug().Int("attempt", i).Msg("retry detail")
        logger.Error().Int("attempt", i).Msg("operation failed")
    }
    counts := map[string]int{}
    decoder := json.NewDecoder(&output)
    for {
        var event map[string]any
        err := decoder.Decode(&event)
        if err == io.EOF {
            break
        }
        if err != nil {
            panic(err)
        }
        counts[event["level"].(string)]++
    }
    fmt.Printf("debug=%d error=%d\n", counts["debug"], counts["error"])
}
```

Expected output:

```text
debug=5 error=8
```

For this serial fixture, Debug attempts 1, 2, and 3 consume the burst. The basic sampler then accepts its first call and every third call thereafter, which retains Debug attempts 4 and 7. All eight Error calls pass the level sampler. The [pinned sampler implementation](https://github.com/rs/zerolog/blob/v1.34.0/sampler.go) defines this initial phase; do not assume the fallback first accepts attempt 6.

The buffer is only used from one goroutine in this test. Choose an output writer with the concurrency properties your production logger requires.

## Check the filters before and after sampling

The logger's threshold and the process-global threshold can still suppress events. A logger configured at Debug will not emit Debug if `zerolog.SetGlobalLevel` has raised the global minimum to Info. Conversely, disabling sampling does not enable a filtered level. The [logger decision path](https://github.com/rs/zerolog/blob/v1.34.0/log.go) applies these checks before calling the sampler.

Make sure you retain the logger returned by `Sample`; it returns a logger value with the policy attached. Also inspect wrappers and child construction. Applying another `Sample` replaces that logger value's sampler rather than automatically composing two independent policies.

Finally, this is a severity budget, not a per-request or per-message budget. Debug events sharing the same sampler instance compete for its burst and fallback allowance, even when their messages or request fields differ. Allocate sampler instances at the intended component lifetime and avoid rebuilding them for every log call, which would repeatedly replenish the burst.

During rollout, send a bounded mix of Debug and Error events with known IDs. Verify the sampler's intended counts locally, then check the downstream pipeline separately. That gives you evidence that errors survived both the application policy and the delivery path.
