# How to Test Observable Metrics at the OpenTelemetry Cardinality Limit

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Go, Metrics Cardinality, Monitoring

Description: Test observable counters and gauges around a pinned OpenTelemetry cardinality limit, including callback order changes, overflow values, and recovery after the observed set shrinks.

A cardinality test for an observable metric must check which entities remain visible, what overflow means for that instrument, and what happens on the next collection. A test that merely sums every exported value can be misleading, especially for gauges.

This reproducible test uses OpenTelemetry Go SDK 1.47.0, a limit of four, and one manual reader. It observes the same synthetic numbers through an observable counter and an observable gauge. The numbers are deliberately identical so differences come from aggregation rather than input data.

## Separate asynchronous behavior from synchronous guarantees

The specification's exactly-once accounting requirement appears in its synchronous instrument section. For asynchronous instruments, the cardinality guidance says implementations should prefer the first attributes observed in a callback. Do not extrapolate a synchronous counter's conservation test into a universal asynchronous guarantee. [Cardinality limits](https://opentelemetry.io/docs/specs/otel/metrics/sdk/#cardinality-limits).

An observable counter reports an existing cumulative count. An observable gauge represents a non-additive value such as temperature; adding room temperatures is not a useful fleet total. The appropriate assertion is the expected value for each retained entity, with overflow behavior checked separately. [Observable instrument semantics](https://opentelemetry.io/docs/specs/otel/metrics/api/#asynchronous-gauge).

## Run the boundary and lifecycle cases

In a new directory, using Go 1.26 or a compatible automatically selected toolchain:

```bash
go mod init example.com/observable-limit
go get go.opentelemetry.io/otel/sdk/metric@v1.47.0
```

Save the following as `observable_test.go`:

```go
package cardinality_test

import (
	"context"
	"fmt"
	"reflect"
	"testing"

	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/metric"
	sdkmetric "go.opentelemetry.io/otel/sdk/metric"
	"go.opentelemetry.io/otel/sdk/metric/metricdata"
)

func TestObservableLimit(t *testing.T) {
	ctx := context.Background()
	reader := sdkmetric.NewManualReader()
	provider := sdkmetric.NewMeterProvider(
		sdkmetric.WithReader(reader), sdkmetric.WithCardinalityLimit(4),
	)
	defer provider.Shutdown(ctx)
	meter := provider.Meter("observable-test")
	counter, err := meter.Int64ObservableCounter("completed")
	if err != nil {
		t.Fatal(err)
	}
	gauge, err := meter.Int64ObservableGauge("temperature")
	if err != nil {
		t.Fatal(err)
	}
	var order []string
	values := map[string]int64{"a": 10, "b": 20, "c": 30, "d": 40, "e": 50}
	registration, err := meter.RegisterCallback(func(_ context.Context, o metric.Observer) error {
		for _, id := range order {
			option := metric.WithAttributes(attribute.String("entity", id))
			o.ObserveInt64(counter, values[id], option)
			o.ObserveInt64(gauge, values[id], option)
		}
		return nil
	}, counter, gauge)
	if err != nil {
		t.Fatal(err)
	}
	defer registration.Unregister()
	cases := []struct {
		order                          []string
		ordinary                       map[string]int64
		counterOverflow, gaugeOverflow int64
	}{
		{[]string{"a", "b"}, map[string]int64{"a": 10, "b": 20}, 0, 0},
		{[]string{"a", "b", "c"}, map[string]int64{"a": 10, "b": 20, "c": 30}, 0, 0},
		{[]string{"a", "b", "c", "d"}, map[string]int64{"a": 10, "b": 20, "c": 30}, 40, 40},
		{[]string{"a", "b", "c", "d", "e"}, map[string]int64{"a": 10, "b": 20, "c": 30}, 90, 50},
		{[]string{"e", "d", "c", "b", "a"}, map[string]int64{"e": 50, "d": 40, "c": 30}, 30, 10},
		{[]string{"b"}, map[string]int64{"b": 20}, 0, 0},
	}
	for _, tc := range cases {
		order = tc.order
		var data metricdata.ResourceMetrics
		if err := reader.Collect(ctx, &data); err != nil {
			t.Fatal(err)
		}
		if len(data.ScopeMetrics) != 1 || len(data.ScopeMetrics[0].Metrics) != 2 {
			t.Fatal("missing instruments")
		}
		for _, m := range data.ScopeMetrics[0].Metrics {
			var points []metricdata.DataPoint[int64]
			var wantOverflow int64
			switch d := m.Data.(type) {
			case metricdata.Sum[int64]:
				points = d.DataPoints
				wantOverflow = tc.counterOverflow
				if d.Temporality != metricdata.CumulativeTemporality || !d.IsMonotonic {
					t.Fatal("unexpected counter aggregation")
				}
			case metricdata.Gauge[int64]:
				points = d.DataPoints
				wantOverflow = tc.gaugeOverflow
			default:
				t.Fatalf("unexpected %T", m.Data)
			}
			wantPoints := len(tc.ordinary)
			if wantOverflow != 0 {
				wantPoints++
			}
			if len(points) != wantPoints {
				t.Fatalf("points=%d want=%d", len(points), wantPoints)
			}
			got := map[string]int64{}
			var overflow int64
			for _, p := range points {
				if p.Attributes.Len() != 1 {
					t.Fatal("unexpected attributes", p.Attributes)
				}
				if v, ok := p.Attributes.Value("entity"); ok {
					got[v.AsString()] = p.Value
				} else if v, ok := p.Attributes.Value("otel.metric.overflow"); ok && v.AsBool() {
					overflow = p.Value
				} else {
					t.Fatal("unknown point", p)
				}
			}
			if !reflect.DeepEqual(got, tc.ordinary) || overflow != wantOverflow {
				t.Fatalf("%s order=%v ordinary=%v overflow=%d", m.Name, order, got, overflow)
			}
			fmt.Printf("%s order=%v ordinary=%v overflow=%d\n", m.Name, order, got, overflow)
		}
	}
}
```

Run it with:

```bash
go test -run TestObservableLimit -v .
```

The test registers both instruments with one callback and explicitly collects after each change of input order. There is no exporter timer or sleep. The mutable `order` variable is safe here because collection and mutation are sequential; a production callback reading changing application state needs appropriate synchronization. The registration API and observer methods are documented in the [pinned Go metrics API](https://pkg.go.dev/go.opentelemetry.io/otel/metric@v1.47.0#Meter).

## Interpret the observed results

The native run produced this matrix:

| Callback order | Entities retaining labels | Counter overflow | Gauge overflow |
| --- | --- | ---: | ---: |
| a, b | a, b | None | None |
| a, b, c | a, b, c | None | None |
| a, b, c, d | a, b, c | 40 | 40 |
| a, b, c, d, e | a, b, c | 90 | 50 |
| e, d, c, b, a | e, d, c | 30 | 10 |
| b | b | None | None |

OpenTelemetry Go SDK 1.47.0 reserves a slot for overflow, so the fourth distinct entity already overflows under this configuration. That measured boundary differs from the current specification's guarantee concerning distinct sets at or below the limit. Treat it as a pinned release observation, and re-run the test on upgrades.

For five forward observations, the counter overflow contains `40 + 50`. The gauge overflow contains only the last excess observation, 50. It is neither the sum nor the maximum by contract. The reverse case makes this especially clear: its gauge overflow is 10, although another excess observation was 20. [Pinned last-value implementation](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/metric/internal/aggregate/lastvalue.go).

Changing callback order reassigns which entities land in overflow. Even the counter overflow falls from 90 to 30 without any underlying entity counter decreasing. Treating that overflow point as a stable population for rate calculations would be unsafe. The SDK's precomputed cumulative sum clears the observed aggregation state between collections, consistent with the shrink case returning only entity b. [Pinned observable sum implementation](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/metric/internal/aggregate/sum.go).

## Turn the test into an upgrade check

Keep the boundary cases, reversed enumeration, and shrinking set in your SDK upgrade suite. Avoid relying on map iteration order in a callback: stable ordering makes admission predictable, but does not restore entities that exceed capacity.

For a real metric, bound the observed entity set or normalize attributes before aggregation. Preserve the dimensions needed for operational decisions. If the set legitimately needs more capacity, choose a measured limit and continue monitoring overflow.

This test exercised default cumulative collection for observable counters and default gauge aggregation. It did not test delta conversion, concurrent callbacks, callback timeouts, or backend staleness. Add those cases when your deployed reader or exporter uses them; do not infer their behavior from the table above.
