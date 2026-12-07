# Detect Compounded Log Loss Across App Loggers and OTel Collector Sampling

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Logging, Sampling, Go, Observability

Description: Detect and fix silent double sampling when zerolog or zap app loggers and the OpenTelemetry Collector probabilistic_sampler drop the same log stream.

You add 10% log sampling inside a noisy Go service with `zerolog` or `zap` to cut stdout serialization CPU during peak traffic. Three months later, the platform team enables a 10% `probabilistic_sampler` in the shared OpenTelemetry Collector gateway to bring log storage spend under control. Both configurations look healthy in isolation, Collector dashboards report a textbook 10% pass rate, and zero warnings appear in Collector logs. Then a payment outage hits: 99% of your service's logs vanish, only 1 out of 98 `ERROR` events reaches your log backend, and your threshold-weighted volume dashboards undercount traffic by more than 10x.

This happens because application-side log samplers and the OpenTelemetry Collector's [`probabilistic_sampler`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md) operate completely blind to each other by default. Application loggers such as `rs/zerolog` and `uber-go/zap` drop events in-process without exporting drop counters or stamping sampling metadata onto emitted logs. Downstream, the Collector's `probabilistic_sampler` (currently `alpha` for logs in [`v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml)) treats every arriving log record as unsampled (`100%`) and slices it down again. Teams frequently hit this setup when adopting independent log sampling because trace `tail_sampling` cannot drive log pipeline decisions (as tracked in [Discussion #45857](https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857)).

Every behavior, metric name, failure mode, and configuration in this guide was verified against pinned upstream Go source and executed live in Go against `github.com/rs/zerolog v1.35.1`, `go.uber.org/zap v1.28.0`, and `opentelemetry-collector-contrib v0.166.0`.

## Why Two-Stage Log Sampling Collapses Silently

When two independent sampling stages filter the same stream without coordination, their retention probabilities multiply:

```text
p_effective = p_app * p_collector
total_loss  = 1 - (p_app * p_collector)
```

Because `zerolog` drops 90% of events before writing a single byte to stdout or OTLP, the OpenTelemetry Collector never knows those 9,000 logs existed. From the Collector's perspective, 1,000 records arrived and 96 left - an apparently clean 10% reduction.

```mermaid
flowchart LR
    RAW["10,000 raw app logs (98 ERRORs)"] --> APP["Stage 1: zerolog BasicSampler N=10 (10%)"]
    APP -->|"9,000 silently dropped (no counter, no metadata)"| DROP1["Lost in-process (invisible to Collector)"]
    APP -->|"1,000 emitted (15 ERRORs, no sampling fields)"| COL["Stage 2: OTel Collector probabilistic_sampler (10%)"]
    COL -->|"904 dropped (counted as normal 90% cut)"| DROP2["Dropped at Collector"]
    COL -->|"96 exported (1 ERROR, sampling.threshold=e668)"| BACKEND["Log Backend / OneUptime (0.96% effective, 10.4x undercount)"]
```

Moderate-looking percentages at two layers collapse fast, and any downstream dashboard that reconstructs raw log volume by inverting only the Collector's `sampling.threshold` (`1 / p_collector`) silently underreports real traffic by `1 / p_app`:

| App logger rate (`p_app`) | Collector rate (`p_collector`) | Effective retention (`p_effective`) | Total log loss | Expected survivors per 10,000 logs | Volume undercount if inverting Collector threshold only |
| --- | --- | --- | --- | --- | --- |
| 50% | 20% | **10.00%** | 90.00% | 1,000 | **2x undercount** |
| 20% | 10% | **2.00%** | 98.00% | 200 | **5x undercount** |
| 10% | 10% | **1.00%** | 99.00% | 100 | **10x undercount** |
| 10% | 5% | **0.50%** | 99.50% | 50 | **10x undercount** |
| 5% | 5% | **0.25%** | 99.75% | 25 | **20x undercount** |

Running 10,000 structured logs (9,902 `INFO` and 98 pseudo-uniform `ERROR` records, each carrying a 16-byte W3C `trace_id`) through `zerolog.New(&buf).Sample(&zerolog.BasicSampler{N: 10})` and then feeding the emitted records into `probabilisticsamplerprocessor v0.166.0` configured at `sampling_percentage: 10` reproduces the silent collapse across all three Collector modes:

```text
# Stage 1: zerolog v1.35.1 BasicSampler{N: 10}
raw=10000 (errors=98) -> app_emitted=1000 (errors=15/98, app_retention=10.00%)
sample JSON line:
{"level":"info","trace_id":"2b41719aa1b14bb390b5589d2c8e134a","seq":0,"message":"request completed"}

# Stage 2: OTel Collector v0.166.0 probabilistic_sampler (sampling_percentage: 10)
mode=hash_seed    : kept=96/10000 (0.96% effective, 99.04% loss), errors=1/98, th=e668, est_vol=960.2 (true=10000)
mode=proportional : kept=87/10000 (0.87% effective, 99.13% loss), errors=1/98, th=e666, est_vol=869.9 (true=10000)
mode=equalizing   : kept=87/10000 (0.87% effective, 99.13% loss), errors=1/98, th=e666, est_vol=869.9 (true=10000)

# Collector internal metrics reported for mode=hash_seed (looks completely normal!):
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler"} 1000
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler"} 96
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="false"} 904
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="true"} 96
```

Notice two crucial details in that live output:

1. **`zerolog` emits zero sampling provenance.** Look at [`log.go`](https://github.com/rs/zerolog/blob/v1.35.1/log.go#L517-L528) and [`sampler.go`](https://github.com/rs/zerolog/blob/v1.35.1/sampler.go#L41-L58) in `rs/zerolog v1.35.1`: `Logger.should(lvl)` calls `l.sampler.Sample(lvl)` before allocating an `Event`, returns `false` on dropped records, and never writes any sampling field into the JSON payload of kept records.
2. **Even `mode: equalizing` double-sampled the stream down to 0.87%.** Because no `sampling.threshold` attribute arrived on the log records, `equalizingSampler.decide` in [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go#L267-L272) assumed 100% incoming volume and dropped another 91.3% of the surviving records.

## Why Stateful App Samplers Break Volume Reconstruction Even Worse

Uniform multiplication (`0.10 * 0.10 = 0.01`) is actually the *best* case. Most Go services do not use uniform random sampling; they use stateful rate limiters such as `zerolog.BurstSampler` or `zapcore.NewSamplerWithOptions`. When a stateful app rate limiter sits ahead of a probabilistic Collector sampler, the effective retention rate stops being constant and collapses precisely during incidents.

### `zerolog.BurstSampler`: Visibility Collapses When Traffic Spikes

In [`rs/zerolog/sampler.go`](https://github.com/rs/zerolog/blob/v1.35.1/sampler.go#L60-L106), `BurstSampler` allows `Burst` events per `Period` through untouched and delegates everything above the burst cap to `NextSampler` (or drops 100% if `NextSampler == nil`). Testing `&zerolog.BurstSampler{Burst: 5, Period: time.Second, NextSampler: &zerolog.BasicSampler{N: 10}}` ahead of a 10% Collector `probabilistic_sampler` (`mode: equalizing`) produces wildly different retention rates under steady load versus an incident burst:

- **Steady load (100 logs at 5 logs/sec over 20s):** App emits **100/100 (100.0%)** -> Collector keeps **7/100 (7.0% effective)**.
- **Incident spike (1,000 logs inside 1 second):** App emits **105/1,000 (10.50%)** (first 5 burst + 100 from `BasicSampler{N: 10}`) -> Collector keeps **10/1,000 (1.00% effective)**.

During steady traffic, the Collector's `sampling.threshold: "e666"` (`adjusted_count = 10`) estimates traffic accurately. The second an outage triggers an error burst, effective retention drops by 10x while the Collector's threshold stays fixed at `"e666"`, underreporting the spike by an order of magnitude.

### `zapcore.NewSamplerWithOptions`: Repeated Errors Suffer 11x Harsher Loss

In [`go.uber.org/zap/zapcore/sampler.go`](https://github.com/uber-go/zap/blob/v1.28.0/zapcore/sampler.go#L28-L48), `NewSamplerWithOptions(core, tick, first, thereafter, opts...)` does not maintain a single global counter. It hashes `(entry.Level, entry.Message)` into a fixed 4,096-bucket array per level (`fnv32a(key) % 4096`), emits the first `first` occurrences per `tick`, and emits every `thereafter`-th occurrence after that.

Testing `zapcore.NewSamplerWithOptions(baseCore, time.Second, 10, 10, zapcore.SamplerHook(...))` ahead of a 10% Collector `probabilistic_sampler` on two 1,000-log bursts in the same 1-second window exposes severe message-dependent bias:

- **1,000 identical `"payment gateway timeout"` errors:** `zap` `SamplerHook` records `emitted=109, dropped=891` (**10.9%**) -> Collector keeps **8/1,000 (0.80% effective)**.
- **1,000 distinct messages (`"order processed #0000"` through `"#0999"`):** `zap` `SamplerHook` records `emitted=1000, dropped=0` (**100.0%**) -> Collector keeps **88/1,000 (8.80% effective)**.

Inside the exact same service, during the exact same second, repeated incident errors suffer **11x harsher compounded loss** than unique log lines. No constant scale factor in the backend can reconstruct true counts from a stream filtered by both a per-message stateful limiter and a probabilistic sampler.

| Sampler | Algorithm | Statefulness | Default drop metrics | Default metadata on emitted logs | Preserves `ERROR`/`FATAL` by default? |
| --- | --- | --- | --- | --- | --- |
| `zerolog.BasicSampler{N}` | Deterministic 1-in-N atomic counter | Stateful counter | None | None | **No** (unless wrapped in `LevelSampler`) |
| `zerolog.BurstSampler` | First `Burst` per `Period`, then `NextSampler` | Stateful window | None | None | **No** (unless wrapped in `LevelSampler`) |
| `zapcore.NewSamplerWithOptions` | First `N`, then 1-in-`M` per `(level, msg)` bucket | Stateful per-message window | None (opt-in via `SamplerHook`) | None | **No** (samples every enabled level unless split with `NewTee`) |
| Collector `probabilistic_sampler` (`hash_seed`) | 14-bit FNV hash over TraceID or `from_attribute` | Stateless | Yes (`count_logs_sampled`) | `sampling.threshold` + `sampling.randomness` | **No** (unless configured via `sampling_priority` or `routing`) |
| Collector `probabilistic_sampler` (`equalizing` / `proportional`) | 56-bit OTEP 235 consistent threshold over TraceID or `sampling.randomness` | Stateless | Yes (`count_logs_sampled`) | `sampling.threshold` | **No** (unless configured via `sampling_priority` or `routing`) |

## The Naive `sampling.threshold` Trap in OTel Collector `v0.166.0`

Once engineers realize `probabilistic_sampler` has an `equalizing` mode designed to avoid double-sampling already-sampled telemetry, a tempting shortcut comes to mind: *"Keep `zerolog.BasicSampler{N: 10}` in the app, stamp `sampling.threshold: "e666"` (10%) on every emitted log, and switch the Collector to `mode: equalizing` at 10%."*

Do **not** do this with `zerolog` or `zap`. In OpenTelemetry Collector Contrib `v0.166.0`, stamping `sampling.threshold` onto records sampled by a non-OTEP-235 app sampler makes compounded loss dramatically worse - up to a **100% log wipe** - with zero `info`-level warnings.

```mermaid
flowchart TD
    IN["1,000 logs from zerolog BasicSampler N=10, stamped sampling.threshold=e666"] --> MODE{"Collector probabilistic_sampler mode (10%)"}
    MODE -->|"hash_seed (fail_closed: true)"| H1["hashingSampler sees existing threshold -> ErrThresholdInUse (debug only)"]
    H1 --> H2["0 / 1,000 kept (100% total log wipe)"]
    MODE -->|"equalizing (fail_closed: true)"| E1["consistencyCheck tests W3C TraceID R >= e666"]
    E1 --> E2["908/1,000 fail ErrInconsistentArrivingTValue (debug only)"]
    E2 --> E3["92 / 1,000 kept (0.92% effective - still compounded!)"]
    MODE -->|"proportional (fail_closed: true)"| P1["consistencyCheck drops 908/1,000 inconsistent logs"]
    P1 --> P2["Remaining 92 multiplied by 10% -> th=fd70a (1%)"]
    P2 --> P3["13 / 10,000 raw kept (0.13% effective - triple loss!)"]
    OTEP["994 logs from true OTEP-235 TraceID sampler, th=e666"] --> EQ["equalizing 10% (fail_closed: true)"]
    EQ --> OK["994 / 994 pass consistencyCheck -> 9.94% effective (0 double-drops)"]
```

Two exact source paths in `v0.166.0` explain why naive threshold stamping explodes:

1. **In `mode: hash_seed`, arriving `sampling.threshold` triggers `ErrThresholdInUse`.** In [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go#L151-L158), `hashingSampler.randomnessFromLogRecord` rejects any log that already carries `sampling.threshold`. Because `ErrThresholdInUse` is typed as a `samplerError`, [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go#L486-L499) logs it only at **`debug` level** and drops 100% of records under default `fail_closed: true`.
2. **In `mode: equalizing` and `mode: proportional`, `consistencyCheck` mathematically verifies the threshold against the TraceID.** Look at [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go#L363-L370):

```go
if tv, has := carrier.threshold(); has {
	if !tv.ShouldSample(rnd.randomness()) {
		// In case we fail open, the threshold is cleared as
		// recommended in the OTel spec.
		carrier.clearThreshold()
		return ErrInconsistentArrivingTValue
	}
}
```

Because `zerolog.BasicSampler{N: 10}` selected every 10th event without checking whether the trailing 56 bits of `TraceID` were `>= 0xe6660000000000`, roughly 90% of emitted logs fail `tv.ShouldSample(rnd.randomness())`. Every live test below ran 10,000 uniform traced logs through Stage 1 and then into `probabilisticsamplerprocessor v0.166.0`:

| Stage 1 app sampler (10,000 raw logs) | Collector config (`v0.166.0`) | Input to Collector | Kept logs | Effective retention | Exported `sampling.threshold` | Estimated volume (true = 10,000) | Why |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `zerolog.BasicSampler{N: 10}` + naive `th="e666"` | `hash_seed` 10%, `fail_closed: true` | 1,000 | **0** | **0.00%** | none | **0.0** | `ErrThresholdInUse` (`debug` log only) dropped 100% |
| `zerolog.BasicSampler{N: 10}` + naive `th="e666"` | `equalizing` 10%, `fail_closed: true` | 1,000 | **92** | **0.92%** | `e666` (92) | **919.9** | 908/1,000 failed `consistencyCheck` (`ErrInconsistentArrivingTValue`) |
| `zerolog.BasicSampler{N: 10}` + naive `th="e666"` | `equalizing` 10%, `fail_closed: false` | 1,000 | **1,000** | **10.00%** | `0` (908), `e666` (92) | **1,827.9** | Fail-open cleared `th` and stamped `"0"` on 908 logs (5.5x undercount) |
| `zerolog.BasicSampler{N: 10}` + naive `th="e666"` | `proportional` 10%, `fail_closed: true` | 1,000 | **13** | **0.13%** | `fd70a` (13) | **1,300.0** | Dropped 908 on `consistencyCheck`, then multiplied remaining 92 by 10% |
| OTEP-235 TraceID sampler (`th="e666"`) | `equalizing` 10%, `fail_closed: true` | 994 | **994** | **9.94%** | `e666` (994) | **9,939.4** | Every surviving TraceID satisfied `R >= e666`; 0 double-drops |
| OTEP-235 TraceID sampler (`th="e666"`) | `proportional` 50%, `fail_closed: true` | 994 | **481** | **4.81%** | `f333` (481) | **9,619.4** | Cleanly composed `0.10 * 0.50 = 0.05` (`f333`) |

If your pipeline also runs `transform` or `redaction` processors between Collector tiers, see our companion guide on [preserving `sampling.threshold` and `sampling.randomness` through OTTL transforms](https://oneuptime.com/blog/post/2026-12-04-preserve-otel-probabilistic-log-sampler-threshold-attributes/view) to prevent downstream `ErrInconsistentArrivingTValue` drops.

## How to Detect Compounded Log Loss in Production

You cannot detect compounded log loss from Collector metrics alone, because Collector counters start at the records that *survived* the application logger. Detection requires pairing three signals: an unsampled app-side decision counter, the Collector's receiver/processor/exporter counters, and an explicit provenance attribute stamped on emitted logs.

```mermaid
sequenceDiagram
    participant App as Go App (zerolog or zap)
    participant Col as OTel Collector v0.166.0
    participant Prom as Prometheus / OneUptime Metrics
    participant Logs as OneUptime Logs

    App->>Prom: app_log_records_total (outcome=emitted, outcome=dropped)
    App->>Col: OTLP or JSON logs carrying log.sampling.stage=app
    Col->>Prom: otelcol_receiver_accepted_log_records
    Col->>Prom: otelcol_processor_probabilistic_sampler_count_logs_sampled
    Col->>Prom: otelcol_exporter_sent_log_records
    Col->>Logs: Exported logs (plus log.sampling.compounded audit flag)
    Prom->>Prom: Compare R_app vs R_collector vs R_effective -> Alert if both < 0.95
```

### Step 1: Instrument App-Side Emitted vs Dropped Counters and Provenance

For `zerolog`, wrap your sampler in a tiny `OTelObservingSampler` (which executes inside `Logger.should()` before JSON encoding, so dropped events still allocate zero buffers) and attach a `ProvenanceHook` that stamps `log.sampling.stage`, `log.sampling.policy`, and `log.sampling.rate`. Wrapping with `zerolog.LevelSampler` guarantees `ERROR` and `FATAL` logs are never sampled at the app layer:

```go
package logging

import (
	"context"
	"io"

	"github.com/rs/zerolog"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/metric"
)

// OTelObservingSampler wraps any zerolog.Sampler and records exact emitted vs dropped
// counts before event serialization.
type OTelObservingSampler struct {
	inner   zerolog.Sampler
	counter metric.Int64Counter
	service string
}

func NewOTelObservingSampler(inner zerolog.Sampler, meter metric.Meter, service string) (*OTelObservingSampler, error) {
	counter, err := meter.Int64Counter(
		"app.log.records",
		metric.WithDescription("Application log records evaluated by the in-process sampler"),
		metric.WithUnit("{record}"),
	)
	if err != nil {
		return nil, err
	}
	return &OTelObservingSampler{inner: inner, counter: counter, service: service}, nil
}

func (s *OTelObservingSampler) Sample(lvl zerolog.Level) bool {
	keep := true
	if s.inner != nil {
		keep = s.inner.Sample(lvl)
	}
	outcome := "dropped"
	if keep {
		outcome = "emitted"
	}
	s.counter.Add(context.Background(), 1, metric.WithAttributes(
		attribute.String("service.name", s.service),
		attribute.String("log.level", lvl.String()),
		attribute.String("outcome", outcome),
	))
	return keep
}

type SamplingMeta struct {
	Policy string
	Rate   float64
}

// ProvenanceHook stamps log.sampling.* fields onto every emitted zerolog record.
type ProvenanceHook struct {
	SampledLevels map[zerolog.Level]SamplingMeta
}

func (h ProvenanceHook) Run(e *zerolog.Event, lvl zerolog.Level, _ string) {
	if meta, ok := h.SampledLevels[lvl]; ok {
		e.Str("log.sampling.stage", "app").
			Str("log.sampling.policy", meta.Policy).
			Float64("log.sampling.rate", meta.Rate)
		return
	}
	e.Str("log.sampling.stage", "none").
		Float64("log.sampling.rate", 1.0)
}

func NewServiceLogger(w io.Writer, meter metric.Meter, service string) (zerolog.Logger, error) {
	levelSampler := zerolog.LevelSampler{
		InfoSampler:  &zerolog.BasicSampler{N: 10},
		WarnSampler:  &zerolog.BasicSampler{N: 2},
		ErrorSampler: nil, // never sample ERROR or FATAL
	}
	obs, err := NewOTelObservingSampler(levelSampler, meter, service)
	if err != nil {
		return zerolog.Logger{}, err
	}
	hook := ProvenanceHook{
		SampledLevels: map[zerolog.Level]SamplingMeta{
			zerolog.InfoLevel: {Policy: "basic_1_in_10", Rate: 0.10},
			zerolog.WarnLevel: {Policy: "basic_1_in_2", Rate: 0.50},
		},
	}
	return zerolog.New(w).Sample(obs).Hook(hook), nil
}
```

For `uber-go/zap`, `zapcore.NewSamplerWithOptions` already exposes [`zapcore.SamplerHook`](https://github.com/uber-go/zap/blob/v1.28.0/zapcore/sampler.go#L121-L125) to observe `zapcore.LogSampled` versus `zapcore.LogDropped`. Split `INFO`/`WARN` from `ERROR+` with `zapcore.NewTee` so errors bypass the sampler completely while still incrementing the `emitted` counter and stamping `log.sampling.stage: "none"`:

```go
package logging

import (
	"context"
	"time"

	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/metric"
	"go.uber.org/zap"
	"go.uber.org/zap/zapcore"
)

type countingCore struct {
	zapcore.Core
	counter metric.Int64Counter
	service string
}

func (c *countingCore) With(fields []zapcore.Field) zapcore.Core {
	return &countingCore{Core: c.Core.With(fields), counter: c.counter, service: c.service}
}

func (c *countingCore) Check(ent zapcore.Entry, ce *zapcore.CheckedEntry) *zapcore.CheckedEntry {
	if c.Enabled(ent.Level) {
		c.counter.Add(context.Background(), 1, metric.WithAttributes(
			attribute.String("service.name", c.service),
			attribute.String("log.level", ent.Level.String()),
			attribute.String("outcome", "emitted"),
		))
	}
	return c.Core.Check(ent, ce)
}

func NewInstrumentedZapLogger(out zapcore.WriteSyncer, counter metric.Int64Counter, service string) *zap.Logger {
	enc := zapcore.NewJSONEncoder(zap.NewProductionEncoderConfig())

	// Branch 1: INFO and WARN are sampled and tagged log.sampling.stage="app".
	lowLevels := zap.LevelEnablerFunc(func(lvl zapcore.Level) bool {
		return lvl >= zapcore.InfoLevel && lvl < zapcore.ErrorLevel
	})
	lowCore := zapcore.NewCore(enc, out, lowLevels).With([]zapcore.Field{
		zap.String("log.sampling.stage", "app"),
		zap.String("log.sampling.policy", "zap_first10_thereafter10"),
	})
	sampledLowCore := zapcore.NewSamplerWithOptions(
		lowCore,
		time.Second,
		10, // first
		10, // thereafter
		zapcore.SamplerHook(func(ent zapcore.Entry, dec zapcore.SamplingDecision) {
			outcome := "emitted"
			if dec&zapcore.LogDropped > 0 {
				outcome = "dropped"
			}
			counter.Add(context.Background(), 1, metric.WithAttributes(
				attribute.String("service.name", service),
				attribute.String("log.level", ent.Level.String()),
				attribute.String("outcome", outcome),
			))
		}),
	)

	// Branch 2: ERROR and above bypass sampling completely.
	highLevels := zap.LevelEnablerFunc(func(lvl zapcore.Level) bool {
		return lvl >= zapcore.ErrorLevel
	})
	unsampledHighCore := &countingCore{
		Core: zapcore.NewCore(enc, out, highLevels).With([]zapcore.Field{
			zap.String("log.sampling.stage", "none"),
			zap.Float64("log.sampling.rate", 1.0),
		}),
		counter: counter,
		service: service,
	}

	return zap.New(zapcore.NewTee(sampledLowCore, unsampledHighCore))
}
```

When your service exports via an OpenTelemetry Go log bridge (`otelzerolog` or `otelzap`), or when a Collector `filelog` receiver parses JSON stdout with a `json_parser` (`parse_to: attributes`), these `log.sampling.*` fields land directly in `log.attributes["log.sampling.*"]` for the Collector rules below.

### Step 2: Compare App Counters Against Collector `v0.166.0` Metrics

In OpenTelemetry Collector `v0.166.0`, the internal Prometheus pull exporter applies [`applyPrometheusDefaults`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go#L151-L161), which sets `without_type_suffix: true`, `without_units: true`, and `without_scope_info: true` automatically even when you declare a custom `service.telemetry.metrics.readers` block. That means the default scraped counter names from [`receiverhelper/metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/receiverhelper/metadata.yaml), [`exporterhelper/metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/metadata.yaml), and [`probabilisticsamplerprocessor/metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml) do **not** have a `_total` suffix unless you explicitly set `without_type_suffix: false`:

- `otelcol_receiver_accepted_log_records`
- `otelcol_exporter_sent_log_records`
- `otelcol_processor_probabilistic_sampler_count_logs_sampled` (labels: `policy`, `sampled="true"|"false"`)

By contrast, OTel Go SDK metrics exported through `go.opentelemetry.io/otel/exporters/prometheus` (with default Prometheus naming) convert `app.log.records` with UCUM annotation unit `{record}` to `app_log_records_total` (curly-brace annotations are omitted per the OTel-to-Prometheus spec, while metric attributes `service.name` and `log.level` are sanitized to `service_name` and `log_level` - check `/metrics` once if you pass custom options such as `WithoutCounterSuffixes`).

Combining these four counters yields four ratios that isolate exactly where logs vanish:

| Ratio | Formula | Healthy single-stage app (10%) | Healthy single-stage Collector (10%) | **Compounded double sampling (10% x 10%)** | Transport / shipper drop | Collector `fail_closed` refusal |
| --- | --- | --- | --- | --- | --- | --- |
| `R_app` | `app_emitted / (app_emitted + app_dropped)` | `~0.10` | `1.00` | **`~0.10`** | `1.00` | `1.00` |
| `R_ingest` | `collector_accepted / app_emitted` | `~1.00` | `~1.00` | **`~1.00`** | **`< 0.95`** (check log shipper / OTLP queue) | `~1.00` |
| `R_collector` | `collector_sent / collector_accepted` | `~1.00` | `~0.10` | **`~0.10`** | `~1.00` | **`<< target`** (check `missing_randomness` or `ErrThresholdInUse`) |
| `R_effective` | `collector_sent / (app_emitted + app_dropped)` | `~0.10` | `~0.10` | **`~0.01`** (10x collapse) | `< 0.95` | `<< target` |

You can translate that matrix directly into Prometheus or OneUptime metric alert rules:

```promql
# 1. App-level retention ratio per service (only while the service is actively logging)
(
  sum by (service_name) (rate(app_log_records_total{outcome="emitted"}[5m]))
  or 0 * sum by (service_name) (rate(app_log_records_total[5m]))
)
/
(sum by (service_name) (rate(app_log_records_total[5m])) > 0)

# 2. Collector probabilistic_sampler retention ratio (v0.166.0 default without_type_suffix: true)
(sum(rate(otelcol_processor_probabilistic_sampler_count_logs_sampled{sampled="true"}[5m])) or vector(0))
/
(sum(rate(otelcol_processor_probabilistic_sampler_count_logs_sampled[5m])) > 0)

# 3. Alert expression: fires when BOTH the app logger AND the Collector drop > 5% of active log traffic
(
  (
    (sum(rate(app_log_records_total{outcome="emitted"}[5m])) or vector(0))
    /
    (sum(rate(app_log_records_total[5m])) > 0)
  ) < 0.95
)
and
(
  (
    (sum(rate(otelcol_exporter_sent_log_records[5m])) or vector(0))
    /
    (sum(rate(otelcol_receiver_accepted_log_records[5m])) > 0)
  ) < 0.95
)

# 4. Alert expression: fires if ANY app-side ERROR, DPANIC, PANIC, or FATAL logs are dropped in-process
sum by (service_name, log_level) (
  rate(app_log_records_total{log_level=~"error|dpanic|fatal|panic", outcome="dropped"}[5m])
) > 0
```

If you run a multi-tenant gateway Collector shared by many services, pair the pipeline-level ratio above with per-service provenance auditing in Step 3 so you immediately know *which* service is double-sampled.

### Step 3: Flag Double-Sampled Records in OneUptime Logs

Before changing production sampling rates, add a non-destructive audit `transform` processor right after `probabilistic_sampler` to tag any log record that was already sampled by an app logger (`log.sampling.stage == "app"`) **and** received a non-100% Collector threshold (`sampling.threshold != "0"`):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1024

  probabilistic_sampler/logs:
    mode: equalizing
    sampling_percentage: 10
    fail_closed: true

  # Audit flag: marks logs that suffered both app-side and Collector-side sampling.
  transform/flag_compounded:
    error_mode: ignore
    log_statements:
      - set(log.attributes["log.sampling.compounded"], true) where log.attributes["log.sampling.stage"] == "app" and log.attributes["sampling.threshold"] != nil and log.attributes["sampling.threshold"] != "0"

  batch:
    send_batch_size: 2048
    timeout: 2s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  telemetry:
    metrics:
      level: normal
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
                without_type_suffix: true
                without_units: true
  pipelines:
    logs:
      receivers: [otlp]
      processors: [memory_limiter, probabilistic_sampler/logs, transform/flag_compounded, batch]
      exporters: [otlp_http/oneuptime]
```

Once logs flow into [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) via `otlp_http/oneuptime`, filtering OneUptime Logs on `log.sampling.compounded = true` grouped by `service.name` gives you an exact inventory of every service losing data to two-stage sampling.

## How to Fix Compounded Log Loss Cleanly

The simplest rule in observability pipeline design is **one authoritative sampling stage per log record**, plus an unconditional pass-through for `ERROR` and `FATAL` events. Pick the pattern that fits your ingest budget and fleet layout:

```mermaid
flowchart TD
    Q1{"Can the Collector absorb 100% of raw app log egress?"}
    Q1 -->|"Yes (most services)"| F1["Fix 1: Remove app sampling; centralize in Collector probabilistic_sampler"]
    Q1 -->|"No (high-QPS services need edge CPU/egress relief)"| Q2{"Are you willing to sample in-app by W3C TraceID (OTEP 235)?"}
    Q2 -->|"Yes (distributed multi-tier budgets)"| F4["Fix 4: OTEP-235 TraceID app sampler + Collector mode=equalizing or proportional"]
    Q2 -->|"No (keep zerolog or zap app samplers)"| Q3{"Can your Collector use routing connector pipelines?"}
    Q3 -->|"Yes (cleanest separation)"| F2["Fix 2: routing connector bypasses sampler for log.sampling.stage=app and ERROR+"]
    Q3 -->|"No (must keep a single pipeline)"| F3["Fix 3: transform sets sampling.priority=100 for pre-sampled logs and ERROR+"]
```

### Fix 1: Centralize Sampling in the Collector (Preferred Default)

For most microservices, removing `.Sample(...)` from `zerolog` or `zapcore.NewSamplerWithOptions` from `zap` is the highest-leverage fix:

- You keep one place to tune rates across the entire fleet without redeploying application binaries.
- Every surviving log gets an accurate, uniform `sampling.threshold` attribute, so volume reconstruction works reliably across steady load and incident bursts.
- If you still want an emergency safety net against runaway logging loops in Go, set a very high `BurstSampler` ceiling (for example, `Burst: 5000, Period: time.Second`) and alert whenever `app_log_records_total{outcome="dropped"} > 0`.

### Fix 2: Bypass Collector Re-Sampling With the `routing` Connector

When high-volume services genuinely need `zerolog` or `zap` in-process sampling to cut CPU or node log egress, use the [`routing` connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) in `v0.166.0` to separate pre-sampled logs (and all `ERROR`/`FATAL` records, OpenTelemetry `severity_number >= 17`) from unsampled logs before `probabilistic_sampler` runs:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1024

  probabilistic_sampler/logs:
    mode: hash_seed
    sampling_percentage: 10
    hash_seed: 42
    attribute_source: traceID
    from_attribute: log.record.uid
    fail_closed: true

  transform/tag_collector_sampling:
    error_mode: ignore
    log_statements:
      - set(log.attributes["log.sampling.stage"], "collector")
      - set(log.attributes["log.sampling.policy"], "probabilistic_10pct")

  batch:
    send_batch_size: 2048
    timeout: 2s

connectors:
  routing/sampling_guard:
    error_mode: ignore
    default_pipelines: [logs/sample]
    table:
      - condition: log.attributes["log.sampling.stage"] == "app" or log.severity_number >= 17
        pipelines: [logs/bypass]

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  telemetry:
    metrics:
      level: normal
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
                without_type_suffix: true
                without_units: true
  pipelines:
    logs/in:
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [routing/sampling_guard]
    logs/bypass:
      receivers: [routing/sampling_guard]
      processors: [batch]
      exporters: [otlp_http/oneuptime]
    logs/sample:
      receivers: [routing/sampling_guard]
      processors: [probabilistic_sampler/logs, transform/tag_collector_sampling, batch]
      exporters: [otlp_http/oneuptime]
```

Feeding our instrumented `zerolog` service (`991` app-sampled `INFO` logs + `98` unsampled `ERROR` logs = `1,089` records from 10,000 raw events) together with `1,000` unsampled `INFO` logs from a legacy service through this exact `v0.166.0` pipeline confirmed zero compounded drops:

```text
checkout-api (app-sampled + ERRORs) -> logs/bypass : 1089 / 1089 kept (98 / 98 ERRORs preserved)
legacy-billing (unsampled INFO)     -> logs/sample :  113 / 1000 kept (~10% Collector sampling)
```

Note that `probabilistic_sampler/logs` also sets `from_attribute: log.record.uid` so traceless logs from unsampled services do not get dropped by `missing_randomness` under `fail_closed: true` (see our guides on [diagnosing `missing_randomness` drops](https://oneuptime.com/blog/post/2026-12-03-diagnose-missing-randomness-opentelemetry-log-sampler/view) and [choosing a fallback key](https://oneuptime.com/blog/post/2026-12-03-fallback-key-opentelemetry-probabilistic-log-sampler/view)).

### Fix 3: Single-Pipeline Protection With `transform` + `sampling_priority`

If you want to keep a single `logs` pipeline without introducing a `routing` connector, use a `transform` processor before `probabilistic_sampler` to assign integer `sampling.priority = 100` to pre-sampled logs and errors:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1024

  transform/protect_presampled:
    error_mode: ignore
    log_statements:
      # Must be numeric 100 (int or double in (0, 100]); string "100" or >100 is silently ignored!
      - set(log.attributes["sampling.priority"], 100) where log.attributes["log.sampling.stage"] == "app" or log.severity_number >= 17

  probabilistic_sampler/logs:
    mode: hash_seed
    sampling_percentage: 10
    hash_seed: 42
    attribute_source: traceID
    from_attribute: log.record.uid
    sampling_priority: sampling.priority
    fail_closed: true

  transform/stamp_stage:
    error_mode: ignore
    log_statements:
      - set(log.attributes["log.sampling.stage"], "collector") where (log.attributes["log.sampling.stage"] == nil or log.attributes["log.sampling.stage"] == "none") and log.attributes["sampling.threshold"] != nil and log.attributes["sampling.threshold"] != "0"
      - set(log.attributes["log.sampling.stage"], "none") where log.attributes["log.sampling.stage"] == nil and log.attributes["sampling.threshold"] == "0"
      - delete_key(log.attributes, "sampling.priority")

  batch:
    send_batch_size: 2048
    timeout: 2s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  telemetry:
    metrics:
      level: normal
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
                without_type_suffix: true
                without_units: true
  pipelines:
    logs:
      receivers: [otlp]
      processors:
        - memory_limiter
        - transform/protect_presampled
        - probabilistic_sampler/logs
        - transform/stamp_stage
        - batch
      exporters: [otlp_http/oneuptime]
```

Testing this single-pipeline config live on `v0.166.0` with the same `1,089` traced `checkout-api` logs **plus `100` traceless cron logs carrying `log.sampling.stage = "app"`** yielded `1,189 / 1,189` `checkout-api` logs kept (including `98 / 98` errors preserved as `log.sampling.stage = "none"` and all `100` traceless logs!) and `113 / 1,000` unsampled legacy logs retained. Because `priorityFunc` executes *after* `failClosed` in [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go#L492-L505), `sampling.priority = 100` rescues even traceless pre-sampled records under `fail_closed: true`.

Keep two important `v0.166.0` caveats in mind (detailed further in [setting percentage-based log priorities](https://oneuptime.com/blog/post/2026-12-03-log-sampling-priority-opentelemetry-probabilistic-sampler/view)):

1. **`sampling.priority` must be numeric and in `(0, 100]`.** Strings like `"100"` or values like `150` are silently ignored by `logRecordToPriorityThreshold` in `logsprocessor.go` and fall back to the 10% base rate.
2. **Keep `log.sampling.stage` and `log.sampling.rate` intact.** `sampling.priority = 100` causes `probabilistic_sampler` to stamp `sampling.threshold = "0"` (meaning 100% kept by the Collector), so downstream queries must respect `log.sampling.rate` whenever `log.sampling.stage == "app"`.

### Fix 4: True Multi-Stage Coordination via OTEP-235 Consistent App Sampling

If you genuinely need coordinated multi-tier sampling (for example, 10% in the app and an optional emergency 50% gateway reduction during traffic surges without breaking trace-to-log correlation or volume math), replace `BasicSampler` with a 56-bit OTEP-235 TraceID check matching [`pkg/sampling/randomness.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/randomness.go#L47-L55):

```go
package sampling

import "encoding/binary"

const (
	maxAdjustedCount uint64 = 1 << 56
	randomnessMask   uint64 = maxAdjustedCount - 1

	// Threshold "e666" padded to 14 hex digits = 10% sampling at precision 4.
	Threshold10PctHex = "e666"
	threshold10Pct    = uint64(0xe6660000000000)
)

// ShouldSampleTrace10Pct matches OpenTelemetry Collector v0.166.0
// pkg/sampling.TraceIDToRandomness bit-for-bit using only the Go standard library.
func ShouldSampleTrace10Pct(traceID [16]byte) bool {
	r := binary.BigEndian.Uint64(traceID[8:]) & randomnessMask
	return r >= threshold10Pct
}
```

When `ShouldSampleTrace10Pct(tid)` returns `true`, emit the log record with attribute `sampling.threshold: "e666"`. Because the surviving TraceIDs satisfy the OTEP-235 invariant `R >= 0xe6660000000000`, a downstream Collector running `mode: equalizing` at `10%` passes 100% of surviving logs through (`120 / 120` in our bit-for-bit Go test, `994 / 994` in the 10,000-log run), while a `mode: proportional` gateway at `50%` cleanly composes `0.10 * 0.50 = 0.05` (`sampling.threshold: "f333"`) with accurate volume reconstruction.

## End-to-End Verification Checklist

Validate every Collector configuration and confirm your detection counters in staging before rolling out to production:

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. Validate Collector config syntax and component schemas
otelcol-contrib validate --config=collector-routing-guard.yaml

# 2. Inspect Collector pipeline log counters on the Prometheus endpoint
curl -fsS http://127.0.0.1:8888/metrics | grep -E \
  '^otelcol_(receiver_accepted_log_records|exporter_sent_log_records|processor_probabilistic_sampler_count_logs_sampled|processor_(incoming|outgoing)_items)'

# 3. Check app-side emitted vs dropped log counters
curl -fsS http://127.0.0.1:2112/metrics | grep -E '^app_log_records'
```

Verify these five invariants after sending a synthetic batch containing both `INFO` and `ERROR` logs:

1. **Zero `ERROR` or `FATAL` drops at every stage:** `app_log_records_total{log_level="error",outcome="dropped"} == 0` and every synthetic `ERROR` arrives in OneUptime Logs.
2. **Only one stage reports `< 95%` retention per service:** Either `R_app < 0.95` with `R_collector ~ 1.00` (bypassed), or `R_app == 1.00` with `R_collector ~ target`. Never both simultaneously unless you intentionally run OTEP-235 consistent sampling.
3. **Zero audit flags in OneUptime Logs:** Filtering `log.sampling.compounded = true` returns `0` matches after deploying the `routing` bypass or `sampling_priority` guard.
4. **No silent `fail_closed` drops:** On Collector `/metrics`, verify `otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="false"}` is `0`, and check `otelcol_processor_outgoing_items` matches your expected pass rate.
5. **Reconstructed volume matches raw app traffic:** `sum(rate(app_log_records_total[5m]))` aligns within sampling variance with your backend's weighted log count (`kept / effective_rate`), both under steady load and during a burst test.

## Summary

Compounded log loss stays hidden because application loggers (`zerolog`, `zap`) drop events silently before serialization while the OpenTelemetry Collector's `probabilistic_sampler` assumes every arriving log record represents 100% of upstream traffic. Worse, stateful app limiters (`BurstSampler` and `zap`'s per-message buckets) collapse retention by an extra 10x right when incident error bursts begin, and naively stamping `sampling.threshold` onto non-OTEP-235 app logs triggers `ErrThresholdInUse` or `ErrInconsistentArrivingTValue` drops at `debug` level only.

Instrument your app logger with emitted-versus-dropped counters and `log.sampling.stage` provenance, alert when both app retention and Collector retention dip below `0.95` at the same time, and enforce a single authoritative sampling stage - either centralized in the Collector or protected via `routing` connector bypass, `sampling_priority: 100`, or true OTEP-235 TraceID sampling - while keeping `ERROR` and `FATAL` logs 100% unsampled into OneUptime.
