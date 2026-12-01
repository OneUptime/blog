# How to Temporarily Disable Zerolog Sampling During an Incident and Restore It Afterwards

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, Zerolog, Logging, Incident Management

Description: Use Zerolog's process-wide sampling override during a bounded investigation, restore the intended baseline, and verify what the override does and does not change.

---

An incident produces repetitive logs, and the normal sampling policy is hiding details you need. Zerolog offers a runtime escape hatch: `zerolog.DisableSampling(true)`. The important operational work is controlling its scope, duration, and restoration.

This guide uses **Zerolog v1.34.0**. The [DisableSampling API](https://pkg.go.dev/github.com/rs/zerolog@v1.34.0#DisableSampling) applies to all Zerolog loggers in the process. It does not affect only the logger from which you started debugging, and it does not automatically expire.

## Establish the baseline before toggling

Record whether sampling is normally enabled, which replica is being changed, the incident owner, and the expiry time. Use one application-owned configuration path to apply the override. Avoid letting unrelated request handlers, libraries, or overlapping timers toggle the global flag independently.

For an application whose managed baseline is sampling enabled, the transition is:

```go
zerolog.DisableSampling(true)  // Begin the bounded diagnostic window.
// Later, through the same configuration owner:
zerolog.DisableSampling(false) // Restore configured samplers.
```

`false` does not attach a sampler to a logger that never had one. It restores normal consultation of each logger's existing sampler. The [global implementation](https://github.com/rs/zerolog/blob/v1.34.0/globals.go) stores the override atomically, but atomic updates do not resolve competing owners or decide which incident session should win.

The public API does not expose a matching getter for this flag. Keep the intended previous state in your own configuration model. Do not assume that restoring `false` is correct if another managed policy had already disabled sampling.

## Verify an entire override cycle

Create a scratch module pinned to `github.com/rs/zerolog@v1.34.0`. This standalone program owns its global setting and demonstrates the baseline, temporary override, and restoration:

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io"

    "github.com/rs/zerolog"
)

func main() {
    zerolog.DisableSampling(false)
    defer zerolog.DisableSampling(false)
    var output bytes.Buffer
    logger := zerolog.New(&output).Sample(&zerolog.BasicSampler{N: 3})
    emit := func(phase string) {
        for i := 0; i < 6; i++ {
            logger.Info().Str("phase", phase).Int("sequence", i).Msg("diagnostic event")
        }
    }
    emit("before")
    zerolog.DisableSampling(true)
    emit("incident")
    zerolog.DisableSampling(false)
    emit("after")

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
        counts[event["phase"].(string)]++
    }
    fmt.Printf("before=%d incident=%d after=%d\n",
        counts["before"], counts["incident"], counts["after"])
}
```

Expected output:

```text
before=2 incident=6 after=2
```

The [logger decision path](https://github.com/rs/zerolog/blob/v1.34.0/log.go) bypasses the sampler while the override is active. For `BasicSampler`, those bypassed calls do not advance its counter. Re-enabling sampling resumes the existing sampler state; it does not replace the sampler with a fresh one. Time-based samplers can observe elapsed time when consulted again, so do not promise a particular burst after restoration without testing that policy.

The deferred restoration is useful in this single-owner program, including ordinary panic unwinding. It is not an expiry mechanism for a long-running service and does not execute after every possible process termination. In a service, the configuration controller should enforce the recorded deadline and publish the effective state.

## Keep sampling separate from level filtering

Disabling sampling does not lower the global or per-logger level threshold. If Debug is filtered at Info, it remains filtered. Change severity separately only when the investigation requires it, and record its previous value for restoration.

The override also cannot recover entries already dropped. Start a new, identifiable diagnostic window and correlate it with request IDs, timestamps, and the specific replica. A process-local toggle on one Pod does not change the rest of a deployment.

If you only need an unsampled logger for a narrow operation, consider a separately derived logger with `Sample(nil)` instead of a process-wide override. Pass that logger explicitly; existing children and context-held logger values do not all change merely because you assigned a new local variable. The [Logger.Sample API](https://pkg.go.dev/github.com/rs/zerolog@v1.34.0#Logger.Sample) defines this value-returning behavior.

Before ending the incident, confirm the effective override has returned to baseline, check emitted volume, and close any separate severity change. A complete runbook verifies restoration, rather than relying on someone remembering the final toggle.
