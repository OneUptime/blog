# How to Distinguish Zerolog Sampler Drops from a Full Nonblocking Writer Buffer

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, Zerolog, Logging, Troubleshooting

Description: Measure intentional Zerolog sampling separately from diode writer overwrites and downstream write errors, using counters at the stage where each loss occurs.

---

A service emits fewer logs during a traffic spike. The application uses a sampler and a nonblocking diode writer. Either can discard data, and changing the sampling ratio without identifying the bottleneck can make writer loss worse.

For **Zerolog v1.34.0**, instrument the sampler decision and the writer's missed-event callback separately. They describe different stages and require different remedies.

```mermaid
flowchart LR
    A[Enabled log attempt] --> B[Sampler]
    B -->|accepted| C[Diode buffer]
    B -->|rejected| D[Sampling counter]
    C -->|consumed| E[Output writer]
    C -->|overwritten| F[Missed-event counter]
    E --> G[Agent and backend]
```

The [Zerolog README](https://github.com/rs/zerolog/blob/v1.34.0/README.md#thread-safe-lock-free-non-blocking-writer) describes the diode as a way to keep producers from waiting for a slow writer. The tradeoff is that the writer can lose queued events when it cannot keep up.

## Count sampler decisions at their source

Wrap your existing sampler rather than guessing drops from backend counts. These declarations require `sync/atomic` and `github.com/rs/zerolog`:

```go
type countedSampler struct {
    next    zerolog.Sampler
    kept    atomic.Uint64
    dropped atomic.Uint64
}

func (s *countedSampler) Sample(level zerolog.Level) bool {
    keep := s.next.Sample(level)
    if keep {
        s.kept.Add(1)
    } else {
        s.dropped.Add(1)
    }
    return keep
}
```

Initialize `next` once with the policy you actually want. Keep the wrapper behind a pointer because its atomics must not be copied after use. The [Sampler interface](https://github.com/rs/zerolog/blob/v1.34.0/sampler.go) returns an acceptance decision for the level passed to it.

These counters cover calls reaching this sampler. They exclude earlier level filtering. They also stop advancing if the process-wide `DisableSampling(true)` override bypasses the sampler. An accepted event that your application never completes with `Msg` or `Send` is another reason acceptance is not identical to a writer call.

## Count buffer loss separately

The following setup fragment assumes `output` is your application's underlying `io.Writer`. It requires `time` and `github.com/rs/zerolog/diode` in addition to the imports above:

```go
policy := &countedSampler{next: &zerolog.BasicSampler{N: 10}}
var bufferMissed atomic.Uint64
writer := diode.NewWriter(output, 1024, 10*time.Millisecond, func(missed int) {
    bufferMissed.Add(uint64(missed))
})
logger := zerolog.New(writer).Sample(policy)
```

Export `policy.dropped.Load()` and `bufferMissed.Load()` as separate monotonic metrics. The callback receives the number missed, so add `missed`, not merely one callback occurrence. Keep the callback nonblocking and avoid reporting each loss through the same congested logger.

The [diode implementation](https://github.com/rs/zerolog/blob/v1.34.0/diode/diode.go) copies each submitted buffer and returns success to the producer. The [ring-buffer reader](https://github.com/rs/zerolog/blob/v1.34.0/diode/internal/diodes/many_to_one.go) reports overwrites when it detects missed entries. Their timing need not match the original log attempt, and a shutdown snapshot is not a complete reconciliation guarantee.

## Test one failure mechanism at a time

Use an isolated fixture with known sequence IDs:

| Experiment | Expected evidence |
| --- | --- |
| Basic sampler with a fast synchronous output | Sampling drops rise; no diode is involved |
| No sampler, small diode, deliberately blocked test writer | Missed-event callback rises after the consumer resumes |
| Both enabled | Both counters can rise; compare each with its own stage |
| Writer deliberately returns an error | Investigate writer failures separately from either drop counter |

For the overflow test, block the test writer's first write using a channel, wait until it is blocked, emit more records than the ring can hold, then release it. This makes the cause explicit without depending on arbitrary sleeps or production load. Allow the consumer to observe the overwritten range before evaluating the callback. Do not run this experiment against a live service's writer.

## Do not mistake acceptance for delivery

There is a further limitation in v1.34.0: the diode consumer calls the underlying writer without propagating that writer's return error back to Zerolog. Consequently, Zerolog's normal `ErrorHandler` does not account for those asynchronous sink failures. Instrument errors at the underlying writer or use a delivery mechanism that exposes them. The [event write path](https://github.com/rs/zerolog/blob/v1.34.0/event.go) can only react to the error its immediate writer returns.

Stop producers before closing the diode. `Close` cancels its reader, waits for that goroutine, and may close the wrapped writer; it is not a durable flush promise. A blocked underlying write can also delay closure.

If intentional sampling dominates, revisit the information policy. If buffer overwrites dominate, investigate output throughput, stalls, event size, and buffer sizing. Disabling sampling increases offered load and can worsen that second failure. Keep these measurements separate so a retention change addresses the stage that is actually losing records.
