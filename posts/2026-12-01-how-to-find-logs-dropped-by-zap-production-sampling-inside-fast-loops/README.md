# How to Find Logs Dropped by Zap Production Sampling Inside Fast Loops

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, Zap, Logging, Troubleshooting

Description: Reproduce missing fast-loop logs in Zap, distinguish production sampling from downstream loss, and verify the effect of changing Sampling in the logger configuration.

---

A worker processes 1,000 items, increments its success counter 1,000 times, and calls `logger.Info` after every item. The local log contains roughly a hundred lines. Before debugging the collector, inspect the logger configuration: Zap's production preset samples repeated messages.

This guide uses **Zap v1.27.0**. The [Zap FAQ](https://github.com/uber-go/zap/blob/v1.27.0/FAQ.md) identifies production sampling as an intentional cause of missing logs. The important distinction is that an application can execute a log statement without emitting a record.

## Reproduce the loss before the collector

Create a temporary Go module and pin the dependency:

```bash
go mod init example.invalid/zap-loop
go get go.uber.org/zap@v1.27.0
```

Save this as `main.go`. It sends application logs to stdout and leaves internal logger diagnostics on stderr:

```go
package main

import (
    "os"
    "go.uber.org/zap"
)

func main() {
    cfg := zap.NewProductionConfig()
    cfg.OutputPaths = []string{"stdout"}
    if os.Getenv("DISABLE_SAMPLING") == "1" {
        cfg.Sampling = nil
    }
    logger, err := cfg.Build()
    if err != nil {
        panic(err)
    }
    defer func() { _ = logger.Sync() }()

    for i := 1; i <= 1000; i++ {
        logger.Info("item processed", zap.Int("item_number", i))
    }
}
```

Build once, then capture both variants:

```bash
go build -o zap-loop .
./zap-loop > sampled.jsonl
DISABLE_SAMPLING=1 ./zap-loop > unsampled.jsonl
jq -s '[.[] | select(.msg == "item processed")] | length' sampled.jsonl
jq -s '[.[] | select(.msg == "item processed")] | length' unsampled.jsonl
```

With the loop inside one sampling interval, the expected counts are **109** and **1,000**. If the first count differs, inspect elapsed time and emitted item numbers before concluding that sampling is broken. A slow output destination can stretch the loop across multiple intervals.

This direct-file comparison removes the collector, transport, and query UI from the experiment. It does not claim those later stages are always lossless; it establishes whether the application emitted all records in this controlled run.

## Understand the count

The [production configuration](https://github.com/uber-go/zap/blob/v1.27.0/config.go) uses an initial allowance of 100, followed by every 100th matching entry, with a one-second interval. Matching uses the entry's level and message. Changing `item_number` does not make each record a separate sampling stream.

For the serial example, the retained item numbers are 1 through 100, then 200, 300, and so on through 1,000. The first allowance is not an overall maximum of 100 records per second. Other message/level combinations have their own sampling behavior.

The [sampler implementation](https://github.com/uber-go/zap/blob/v1.27.0/zapcore/sampler.go) uses bounded hash counters and prioritizes speed over perfect precision. Treat the simple count as a controlled fixture expectation, not an exact production accounting guarantee under concurrency. Its intervals also should not be interpreted as wall-clock buckets beginning at each displayed second boundary.

## Change the policy deliberately

Setting `cfg.Sampling = nil` before `cfg.Build()` disables this configured sampler. It does not modify an already constructed logger, a separate logger built elsewhere, or another sampling layer in your pipeline. The [Config API](https://pkg.go.dev/go.uber.org/zap@v1.27.0#Config) documents that nil disables sampling.

For a busy worker, consider what the records are for. A counter can report every completed item while sampled logs provide representative diagnostics. If every item needs a durable audit record, design an explicit delivery and storage path rather than assuming an unsampled logger guarantees retention.

Avoid inserting the item ID into the message just to escape sampling. Keep stable messages and structured fields, and choose a policy that matches the information you need. Large numbers of distinct messages also make aggregation harder and do not turn a bounded sampler into a reliable per-item ledger.

Finally, keep the two failure domains visible. If the direct output has 1,000 records but the backend has fewer, investigate the writer, agent, transport, ingestion limits, and query filters. If the direct output already has 109, the collector cannot recover the 891 records the application sampler never emitted. `Sync` flushes pending output; it cannot bring discarded entries back.
