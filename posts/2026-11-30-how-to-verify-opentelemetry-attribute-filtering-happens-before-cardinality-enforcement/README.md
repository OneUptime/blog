# How to Verify OpenTelemetry Attribute Filtering Happens Before Cardinality Enforcement

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Go, Metrics Cardinality, Metrics Filtering

Description: Test that an OpenTelemetry SDK View removes unwanted attributes before cardinality enforcement using a pinned Go SDK, a negative control, and exact aggregation assertions.

Removing a request ID from exported metrics is not sufficient evidence that it was removed before the SDK's cardinality limit. The SDK might have already merged measurements into overflow. Verify the ordering with a workload containing many raw combinations that collapse into a small, known set after filtering.

The test below sends 1,000 counter increments across two routes, assigning a different request ID to every increment. A matching View should produce two points, each containing 500. With a deliberately low cap and no matching View, the same workload must overflow. This contrast makes a missing View or incorrect instrument selector visible.

## Define the contract before testing

The current OpenTelemetry specification says cardinality enforcement **SHOULD** happen after attribute filtering. It also separates synchronous measurement accounting from asynchronous callback guidance. This experiment checks a synchronous cumulative counter in Go SDK 1.47.0; it does not establish behavior for every language or instrument. [Metrics SDK specification](https://opentelemetry.io/docs/specs/otel/metrics/sdk/#cardinality-limits).

For the filtered case, assert all of these properties:

- Exactly two output points exist.
- Their only attribute is `route`.
- Each route contains 500 increments.
- No overflow point exists, and the combined total is 1,000.

Checking just the final total would miss the bug: a counter can preserve all increments in an overflow point while losing the route information you wanted.

## Run an isolated SDK test

Use a fresh directory and Go 1.26 or a configured Go toolchain that satisfies the pinned module's requirements:

```bash
go mod init example.com/cardinality-check
go get go.opentelemetry.io/otel/sdk/metric@v1.47.0
```

Save this as `filter_test.go`:

```go
package cardinality_test

import (
	"context"
	"fmt"
	"testing"

	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/metric"
	sdkmetric "go.opentelemetry.io/otel/sdk/metric"
	"go.opentelemetry.io/otel/sdk/metric/metricdata"
)

func TestFilterBeforeLimit(t *testing.T) {
	for _, match := range []string{"", "jobs.done", "wrong.name"} {
		t.Run(match, func(t *testing.T) {
			ctx := context.Background()
			reader := sdkmetric.NewManualReader()
			opts := []sdkmetric.Option{
				sdkmetric.WithReader(reader), sdkmetric.WithCardinalityLimit(4),
			}
			if match != "" {
				opts = append(opts, sdkmetric.WithView(sdkmetric.NewView(
					sdkmetric.Instrument{Name: match},
					sdkmetric.Stream{AttributeFilter: attribute.NewAllowKeysFilter("route")},
				)))
			}
			provider := sdkmetric.NewMeterProvider(opts...)
			defer provider.Shutdown(ctx)
			counter, err := provider.Meter("filter-test").Int64Counter("jobs.done")
			if err != nil {
				t.Fatal(err)
			}
			for i := 0; i < 1000; i++ {
				counter.Add(ctx, 1, metric.WithAttributes(
					attribute.Int("route", i%2), attribute.Int("request.id", i),
				))
			}
			var data metricdata.ResourceMetrics
			if err := reader.Collect(ctx, &data); err != nil {
				t.Fatal(err)
			}
			points := data.ScopeMetrics[0].Metrics[0].Data.(metricdata.Sum[int64]).DataPoints
			var total, overflow int64
			routes := map[int64]int64{}
			for _, point := range points {
				total += point.Value
				if v, ok := point.Attributes.Value("otel.metric.overflow"); ok && v.AsBool() {
					overflow += point.Value
				}
				if match == "jobs.done" {
					if point.Attributes.Len() != 1 {
						t.Fatal(point.Attributes)
					}
					v, ok := point.Attributes.Value("route")
					if !ok {
						t.Fatal("missing route")
					}
					routes[v.AsInt64()] += point.Value
				}
			}
			if total != 1000 {
				t.Fatalf("total=%d", total)
			}
			if match == "jobs.done" {
				if len(points) != 2 || overflow != 0 || routes[0] != 500 || routes[1] != 500 {
					t.Fatalf("filtered: points=%d overflow=%d routes=%v", len(points), overflow, routes)
				}
			} else if len(points) != 4 || overflow != 997 {
				t.Fatalf("control: points=%d overflow=%d", len(points), overflow)
			}
			fmt.Printf("view=%q points=%d total=%d overflow=%d routes=%v\n", match, len(points), total, overflow, routes)
		})
	}
}
```

Run the named test:

```bash
go test -run TestFilterBeforeLimit -v .
```

`ManualReader` collects directly from the SDK, avoiding ambiguity from exporter translation, Collector transforms, or backend queries. Each subtest creates its own provider, so the filtered case cannot inherit state from the unfiltered case. Go's `Stream.AttributeFilter` and matching rules are documented in the [pinned SDK API](https://pkg.go.dev/go.opentelemetry.io/otel/sdk/metric@v1.47.0#NewView).

The native run produced:

| View selector | Points | Total | Overflow value |
| --- | ---: | ---: | ---: |
| No View | 4 | 1,000 | 997 |
| `jobs.done` | 2 | 1,000 | 0 |
| `wrong.name` | 4 | 1,000 | 997 |

The last row is intentional. A syntactically valid View that matches no instrument is not evidence of successful filtering. It behaves like the unfiltered control here.

## Measure the numeric boundary independently

Do not design the filtering experiment right on the limit boundary. This test keeps only two combinations under a configured limit of four, leaving room to distinguish ordering from boundary semantics.

A separate native boundary check with unique IDs and that same limit produced:

| Input combinations | Ordinary points | Overflow value |
| ---: | ---: | ---: |
| 2 | 2 | 0 |
| 3 | 3 | 0 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

OpenTelemetry Go SDK 1.47.0 reserves one slot for overflow. The current specification's no-overflow guarantee for distinct sets at or below the configured limit differs from this observed release behavior. Record the SDK version and measured boundary in your regression expectations; do not silently reinterpret the result as a portable specification guarantee.

The implementation supports the ordering result: filtered attribute identity is computed before the cumulative aggregator checks whether a new entry would exceed its capacity. The native test verifies that externally observable behavior without depending on private APIs. [Filtered identity source](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/metric/internal/aggregate/lazy_attributes.go), [bounded aggregation map source](https://github.com/open-telemetry/opentelemetry-go/blob/v1.47.0/sdk/metric/internal/aggregate/atomic.go).

## Investigate a failing result

If the matching View still overflows, first verify the instrument name and the provider actually used by the application. A library using another provider will not inherit this View. Check whether the retained attributes themselves have more combinations than expected; filtering request IDs does not bound raw URL paths masquerading as routes.

If the total is wrong, inspect collection temporality and workload execution before blaming cardinality. Reusing cumulative state across cases changes expected totals. Collecting delta output more than once changes which interval a result represents.

Finally, repeat the SDK check through your production exporter in staging. Backend series can multiply through resource labels, replicas, and histogram representation even when SDK filtering works. This local test validates ordering and aggregation for the pinned counter only; it does not measure application memory or certify downstream cardinality.
