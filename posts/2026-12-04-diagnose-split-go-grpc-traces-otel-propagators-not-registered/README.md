# Diagnose Split Go gRPC Traces When OTEL_PROPAGATORS Is Never Registered

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, gRPC, OpenTelemetry, Context Propagation, Distributed Tracing

Description: Diagnose why Go gRPC traces split even when OTEL_PROPAGATORS is set, trace otelgrpc init-order and sync.Once traps, and fix propagation with autoprop and CI tests.

Your Kubernetes deployment sets `OTEL_PROPAGATORS=tracecontext,baggage` on every pod. Both your Go gRPC client (`orders-api`) and Go gRPC server (`inventory-svc`) use `otelgrpc` stats handlers and export spans cleanly to your tracing backend. Yet when you open an order trace, it stops dead at the client span (`SpanKind: CLIENT`), while the matching server call (`SpanKind: SERVER`) appears in a separate trace with a different `TraceID` and an empty `ParentSpanID`.

No error appears in stdout, no OTLP export fails, and your Envoy or ingress proxy is not stripping headers. The bug is inside core OpenTelemetry Go: **`go.opentelemetry.io/otel` and `go.opentelemetry.io/otel/sdk` never read `OTEL_PROPAGATORS` and default to a no-op `TextMapPropagator`**. Unless your Go binary explicitly calls `otel.SetTextMapPropagator(...)` (or passes `otelgrpc.WithPropagators(...)`), setting `OTEL_PROPAGATORS` in Kubernetes manifests, Dockerfiles, or Helm charts does nothing at all.

This guide verifies the exact upstream mechanics in pinned `go.opentelemetry.io/otel@v1.48.0`, `otelgrpc@v0.72.0`, `autoprop@v0.72.0`, and `google.golang.org/grpc@v1.85.0`, reproduces five real production failure modes locally over `bufconn`, uncovers two subtle traps (`internal/global`'s single-shot `sync.Once` delegation and `grpc-go`'s `metadata.MD.String()` redaction), and shows how to catch orphaned gRPC server spans in CI and in OneUptime.

## Why Setting OTEL_PROPAGATORS Does Nothing in Core Go OpenTelemetry

Polyglot teams hit this constantly because `OTEL_PROPAGATORS` is a standard [OpenTelemetry SDK environment variable](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/) that works out of the box in several other runtimes. In Go, core `otel` and `otel/sdk` intentionally leave propagator registration explicit.

| Runtime / SDK | Default Global Propagator Without Extra Code | Automatically Reads `OTEL_PROPAGATORS`? | Where Auto-Wiring Happens |
| :--- | :--- | :--- | :--- |
| **Go (`go.opentelemetry.io/otel@v1.48.0` + `sdk@v1.48.0`)** | No-op empty composite (`Fields() == []`) | **No** (0 references to `OTEL_PROPAGATORS` in core `otel` or `otel/sdk`) | Opt-in via `go.opentelemetry.io/contrib/propagators/autoprop` (`autoprop.NewTextMapPropagator()`) or `otelconf` |
| **Python (`opentelemetry-api` + `opentelemetry-sdk`)** | `tracecontext,baggage` | **Yes** (at import time of `opentelemetry.propagate`) | `opentelemetry.propagate._load_propagators()` reads `OTEL_PROPAGATORS` with default `tracecontext,baggage` |
| **Java (`opentelemetry-javaagent` / `AutoConfiguredOpenTelemetrySdk`)** | `tracecontext,baggage` (no-op only if using manual `OpenTelemetrySdk.builder()`) | **Yes** (with Java Agent or `AutoConfiguredOpenTelemetrySdk`) | `PropagatorConfiguration.configurePropagators` reads `OTEL_PROPAGATORS` / `-Dotel.propagators` |
| **Node.js (`@opentelemetry/sdk-node`)** | `tracecontext,baggage` (no-op only if using bare `NodeTracerProvider` without `NodeSDK`) | **Yes** (inside `NodeSDK.start()`) | `NodeSDK.start()` calls `setupPropagator(textMapPropagator ?? getPropagatorFromEnv())` |
| **.NET (`OpenTelemetry` SDK)** | `tracecontext,baggage` | Via .NET Auto-Instrumentation (manual SDK defaults directly to W3C composite) | `OpenTelemetry.Sdk` static constructor sets `Propagators.DefaultTextMapPropagator` to W3C TraceContext + Baggage |

You can verify Go's default behavior directly in pinned `go.opentelemetry.io/otel@v1.48.0` source code:

1. [`propagation.go` (lines 11-15)](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/propagation.go) delegates `otel.GetTextMapPropagator()` straight to `global.TextMapPropagator()`.
2. [`internal/global/state.go` (lines 38 and 192-196)](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/internal/global/state.go) initializes `globalPropagators` with `newTextMapPropagator()`.
3. [`internal/global/propagator.go` (lines 27-31 and 49-56)](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/internal/global/propagator.go) backs that default wrapper with an empty composite propagator whenever `SetTextMapPropagator` has not been called:

```go
func newTextMapPropagator() *textMapPropagator {
	return &textMapPropagator{
		noop: propagation.NewCompositeTextMapPropagator(),
	}
}
```

When `otelgrpc` runs on a client or server without a registered propagator:

- On the **client** ([`otelgrpc/stats_handler.go` line 286](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/instrumentation/google.golang.org/grpc/otelgrpc/v0.72.0/instrumentation/google.golang.org/grpc/otelgrpc/stats_handler.go)), `TagRPC` starts the client span and calls `inject(ctx, h.Propagators)`. The empty composite loops over zero inner propagators and writes **nothing** into outgoing `metadata.MD`.
- On the **server** ([`otelgrpc/stats_handler.go` lines 104-149](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/instrumentation/google.golang.org/grpc/otelgrpc/v0.72.0/instrumentation/google.golang.org/grpc/otelgrpc/stats_handler.go)), `TagRPC` calls `extract(ctx, h.Propagators)`. Because the propagator is a no-op, `extract` returns `ctx` unchanged, `trace.SpanContextFromContext(ctx)` is invalid (`TraceID` and `SpanID` are all zeros), and `h.tracer.Start(...)` mints a **brand-new root `TraceID`**.

```mermaid
sequenceDiagram
    participant C as Go Client (otelgrpc)
    participant W as HTTP/2 gRPC Metadata
    participant S as Go Server (otelgrpc)

    Note over C,S: Broken - OTEL_PROPAGATORS set in env, no SetTextMapPropagator()
    C->>C: Start CLIENT span (TraceID A, SpanID 1)
    C->>W: noop.Inject() writes 0 headers (no traceparent)
    W->>S: Headers contain standard gRPC headers only (no traceparent)
    S->>S: noop.Extract() returns empty SpanContext
    S->>S: Start SERVER root span (TraceID B, ParentSpanID 0000000000000000)

    Note over C,S: Fixed - autoprop.NewTextMapPropagator() registered before handlers
    C->>C: Start CLIENT span (TraceID C, SpanID 2)
    C->>W: TraceContext.Inject() sets traceparent 00-TraceIDC-SpanID2-01
    W->>S: Headers include traceparent and baggage
    S->>S: TraceContext.Extract() attaches remote SpanContext
    S->>S: Start SERVER child span (TraceID C, ParentSpanID = SpanID 2)
```

Notice a subtle bonus detail in `otelgrpc/stats_handler.go` line 146: the server passes `trace.ContextWithRemoteSpanContext(ctx, trace.SpanContextFromContext(ctx))` into `h.tracer.Start`. Even when extraction is a no-op and the extracted `SpanContext` is empty (`IsValid() == false`, `SpanID == 0000000000000000`), `ContextWithRemoteSpanContext` still sets the `remote` bit to `true` on that zero-value parent. When writing Go tests, always assert `sp.Parent.IsValid()` and `sp.Parent.SpanID() == clientSpan.SpanContext.SpanID()`, never `sp.Parent.IsRemote()` alone.

> Note on `otelgrpc` API versions: In `otelgrpc@v0.72.0`, the legacy `UnaryClientInterceptor`, `UnaryServerInterceptor`, `StreamClientInterceptor`, and `StreamServerInterceptor` APIs have been removed completely. Always instrument Go gRPC services with `grpc.WithStatsHandler(otelgrpc.NewClientHandler(...))` and `grpc.StatsHandler(otelgrpc.NewServerHandler(...))`. If you are migrating older interceptor-based services, see our guide on [troubleshooting Go gRPC interceptor ordering with OpenTelemetry](https://oneuptime.com/blog/post/2026-02-06-troubleshoot-go-grpc-interceptor-ordering-otel/view).

## Four-Way Diagnostic Flowchart: Isolate Which Side Dropped Context

Before touching proxies, service meshes, or collector configs, run a 60-second check on three observable facts:

1. `otel.GetTextMapPropagator().Fields()` in the client process
2. Incoming `md.Get("traceparent")` inside the gRPC server handler
3. `otel.GetTextMapPropagator().Fields()` in the server process

```mermaid
flowchart TD
    A["Split Go gRPC Traces (Different TraceIDs on Client and Server)"] --> B{"Check client: len(otel.GetTextMapPropagator().Fields()) > 0?"}
    B -- "No (empty slice)" --> C["Client has no propagator registered. Call otel.SetTextMapPropagator(...) or otelgrpc.WithPropagators(...) on client."]
    B -- "Yes" --> D{"Inspect server incoming md.Get(traceparent): non-empty?"}
    D -- "No (empty)" --> E{"Was client handler created before a 2nd SetTextMapPropagator call?"}
    E -- "Yes" --> F["Client otelgrpc handler holds stale propagator snapshot from newConfig(). Reorder startup or pass WithPropagators."]
    E -- "No" --> G["Network hop stripped traceparent (proxy, API gateway, or custom client interceptor overwriting outgoing metadata.MD)."]
    D -- "Yes (00-traceid-spanid-flags arrives)" --> H{"Check server: len(otel.GetTextMapPropagator().Fields()) > 0?"}
    H -- "No (empty slice)" --> I["Server forgot SetTextMapPropagator(). Header reached the server intact, but server Extract() is a no-op."]
    H -- "Yes" --> J["Check propagator format mismatch (e.g. client B3 vs server W3C), server stale handler snapshot, or WithPublicEndpoint() creating a new root."]
```

### Watch Out for the grpc-go v1.85.0 metadata.MD.String() Redaction Trap

When engineers debug step 2 by printing incoming gRPC metadata in Go:

```go
md, _ := metadata.FromIncomingContext(ctx)
log.Printf("incoming md: %v", md) // Trap in grpc-go v1.85.0!
```

In [`google.golang.org/grpc@v1.85.0/metadata/metadata.go` (lines 104-162)](https://github.com/grpc/grpc-go/blob/v1.85.0/metadata/metadata.go), `MD.String()` only prints an allowlist of standard protocol headers (`content-type`, `te`, `user-agent`, `grpc-*`) and censors every other key - **including `traceparent`, `tracestate`, and `baggage`** - behind `<N redacted>`:

```text
map[content-type:[application/grpc] user-agent:[grpc-go/1.85.0] <3 redacted>]
```

Because `traceparent` is hidden from `%v` and `%s`, you can easily waste an hour blaming Envoy when the header actually arrived. Always inspect propagation keys explicitly (gRPC's `MD.Get` automatically lowercases keys per HTTP/2 rules):

```go
if md, ok := metadata.FromIncomingContext(ctx); ok {
	log.Printf("traceparent=%v tracestate=%v baggage=%v",
		md.Get("traceparent"),
		md.Get("tracestate"),
		md.Get("baggage"),
	)
}
```

### Split-Trace Diagnostic Matrix

| Client Global `Fields()` | Server Incoming `md.Get("traceparent")` | Server Global `Fields()` | Exact Root Cause |
| :--- | :--- | :--- | :--- |
| `[]` (empty) | `[]` (missing) | `[]` (empty) | Neither Go service registered a propagator (`OTEL_PROPAGATORS` is ignored by core `opentelemetry-go`). |
| `[]` (empty) | `[]` (missing) | `[traceparent tracestate baggage]` | Only the Go client forgot `SetTextMapPropagator(...)`. |
| `[traceparent tracestate baggage]` | `[00-<client-tid>-<client-sid>-01]` | `[]` (empty) | One-sided registration: wire is fine, Go server forgot `SetTextMapPropagator(...)` (common when Java/Python/Node calls Go). |
| `[traceparent tracestate baggage]` | `[]` (missing) | `[traceparent tracestate baggage]` | Either client `otelgrpc` handler snapped a stale propagator (init-order / `sync.Once` bug), a custom interceptor overwrote `metadata.NewOutgoingContext`, or an intermediary proxy stripped `traceparent`. |
| `[traceparent tracestate baggage]` | `[00-<client-tid>-<client-sid>-01]` | `[traceparent tracestate baggage]` | Server `otelgrpc` handler snapped a stale propagator, server enabled `otelgrpc.WithPublicEndpoint()` (which forces `trace.WithNewRoot()` and attaches the incoming context as a span link), or client/server use incompatible formats (e.g. `b3` vs `tracecontext`). |

## Live Reproduction: Five Real Go gRPC Scenarios Over bufconn

Every snippet and output below was compiled and executed with **Go 1.26.0** against pinned modules:

- `go.opentelemetry.io/otel v1.48.0` and `go.opentelemetry.io/otel/sdk v1.48.0`
- `go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc v0.72.0`
- `go.opentelemetry.io/contrib/propagators/autoprop v0.72.0`
- `google.golang.org/grpc v1.85.0` (using standard `grpc_health_v1` over `bufconn`, requiring zero `protoc` codegen)

First, confirm with `grep` that core `opentelemetry-go` never reads `OTEL_PROPAGATORS`:

```bash
GOMODCACHE=$(go env GOMODCACHE)
grep -rn "OTEL_PROPAGATORS" \
  "$GOMODCACHE/go.opentelemetry.io/otel@v1.48.0" \
  "$GOMODCACHE/go.opentelemetry.io/otel/sdk@v1.48.0"
# Exit status 1: 0 matches in core otel and otel/sdk
```

Because `internal/global`'s `delegateTextMapPropagatorOnce` is a process-wide `sync.Once`, run each scenario in its own `go test -v -count=1 -run ^TestScenario...$` invocation so every test starts with clean global SDK state.

### Shared Test Fixture (bufconn + In-Memory Span Exporters)

Save this as `propagation_test.go` in a fresh Go module (append the test functions from Scenarios 1, 3, and 5 below, plus `AssertPropagatorRegistered` from Scenario 5, so all imports are used):

```go
package lab

import (
	"context"
	"fmt"
	"net"
	"slices"
	"testing"

	"go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc"
	"go.opentelemetry.io/contrib/propagators/autoprop"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/baggage"
	"go.opentelemetry.io/otel/propagation"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	"go.opentelemetry.io/otel/sdk/trace/tracetest"
	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	"google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/metadata"
	"google.golang.org/grpc/test/bufconn"
)

type inspectingHealthServer struct {
	grpc_health_v1.UnimplementedHealthServer
	capturedMDString    string
	capturedTraceparent []string
	capturedBaggage     string
}

func (s *inspectingHealthServer) Check(ctx context.Context, _ *grpc_health_v1.HealthCheckRequest) (*grpc_health_v1.HealthCheckResponse, error) {
	if md, ok := metadata.FromIncomingContext(ctx); ok {
		s.capturedMDString = md.String()
		s.capturedTraceparent = md.Get("traceparent")
	}
	s.capturedBaggage = baggage.FromContext(ctx).String()
	return &grpc_health_v1.HealthCheckResponse{
		Status: grpc_health_v1.HealthCheckResponse_SERVING,
	}, nil
}

type rpcFixture struct {
	client   grpc_health_v1.HealthClient
	srvImpl  *inspectingHealthServer
	clientEx *tracetest.InMemoryExporter
	serverEx *tracetest.InMemoryExporter
	cleanup  func()
}

func newFixture(t *testing.T, clientOpts, serverOpts []otelgrpc.Option) *rpcFixture {
	t.Helper()

	clientEx := tracetest.NewInMemoryExporter()
	serverEx := tracetest.NewInMemoryExporter()
	clientTP := sdktrace.NewTracerProvider(sdktrace.WithSyncer(clientEx))
	serverTP := sdktrace.NewTracerProvider(sdktrace.WithSyncer(serverEx))

	cOpts := append([]otelgrpc.Option{otelgrpc.WithTracerProvider(clientTP)}, clientOpts...)
	sOpts := append([]otelgrpc.Option{otelgrpc.WithTracerProvider(serverTP)}, serverOpts...)

	lis := bufconn.Listen(1024 * 1024)
	srvImpl := &inspectingHealthServer{}
	grpcServer := grpc.NewServer(grpc.StatsHandler(otelgrpc.NewServerHandler(sOpts...)))
	grpc_health_v1.RegisterHealthServer(grpcServer, srvImpl)

	go func() {
		_ = grpcServer.Serve(lis)
	}()

	conn, err := grpc.NewClient(
		"passthrough:///bufnet",
		grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) {
			return lis.DialContext(ctx)
		}),
		grpc.WithTransportCredentials(insecure.NewCredentials()),
		grpc.WithStatsHandler(otelgrpc.NewClientHandler(cOpts...)),
	)
	if err != nil {
		t.Fatalf("grpc.NewClient: %v", err)
	}

	return &rpcFixture{
		client:   grpc_health_v1.NewHealthClient(conn),
		srvImpl:  srvImpl,
		clientEx: clientEx,
		serverEx: serverEx,
		cleanup: func() {
			_ = conn.Close()
			grpcServer.GracefulStop()
			_ = lis.Close()
			_ = clientTP.Shutdown(context.Background())
			_ = serverTP.Shutdown(context.Background())
		},
	}
}
```

### Scenario 1: OTEL_PROPAGATORS Set in Env, No SetTextMapPropagator Called

```go
func TestScenario1_EnvSetWithoutRegistration(t *testing.T) {
	t.Setenv("OTEL_PROPAGATORS", "tracecontext,baggage")

	fx := newFixture(t, nil, nil)
	defer fx.cleanup()

	bag, _ := baggage.Parse("tenant.id=acme")
	ctx := baggage.ContextWithBaggage(context.Background(), bag)
	if _, err := fx.client.Check(ctx, &grpc_health_v1.HealthCheckRequest{}); err != nil {
		t.Fatalf("Check RPC failed: %v", err)
	}

	cSpan := fx.clientEx.GetSpans()[0]
	sSpan := fx.serverEx.GetSpans()[0]
	t.Logf("global propagator fields: %v", otel.GetTextMapPropagator().Fields())
	t.Logf("server incoming md.String(): %s", fx.srvImpl.capturedMDString)
	t.Logf("server incoming md.Get(traceparent): %v", fx.srvImpl.capturedTraceparent)
	t.Logf("server incoming baggage: %q", fx.srvImpl.capturedBaggage)
	t.Logf("CLIENT span=%q kind=%s traceID=%s spanID=%s parentSpanID=%s",
		cSpan.Name, cSpan.SpanKind, cSpan.SpanContext.TraceID(), cSpan.SpanContext.SpanID(), cSpan.Parent.SpanID())
	t.Logf("SERVER span=%q kind=%s traceID=%s spanID=%s parentSpanID=%s parentValid=%v parentRemote=%v",
		sSpan.Name, sSpan.SpanKind, sSpan.SpanContext.TraceID(), sSpan.SpanContext.SpanID(), sSpan.Parent.SpanID(), sSpan.Parent.IsValid(), sSpan.Parent.IsRemote())
}
```

Observed output from `go test -v -count=1 -run ^TestScenario1_EnvSetWithoutRegistration$ .`:

```text
=== RUN   TestScenario1_EnvSetWithoutRegistration
    propagation_test.go:120: global propagator fields: []
    propagation_test.go:121: server incoming md.String(): map[content-type:[application/grpc] user-agent:[grpc-go/1.85.0] <1 redacted>]
    propagation_test.go:122: server incoming md.Get(traceparent): []
    propagation_test.go:123: server incoming baggage: ""
    propagation_test.go:124: CLIENT span="grpc.health.v1.Health/Check" kind=client traceID=5f15fbae4b398979bac64b321c08381f spanID=ddab6bea5607ba14 parentSpanID=0000000000000000
    propagation_test.go:126: SERVER span="grpc.health.v1.Health/Check" kind=server traceID=b1e30fa70219c23cb8d6ef66b8b8922f spanID=438148dde66f7980 parentSpanID=0000000000000000 parentValid=false parentRemote=true
--- PASS: TestScenario1_EnvSetWithoutRegistration (0.00s)
```

Even with `OTEL_PROPAGATORS="tracecontext,baggage"` present in the process environment, `Fields()` is `[]`, `traceparent` never hits the wire, baggage vanishes, and the server invents `b1e30fa70219c23cb8d6ef66b8b8922f` instead of joining `5f15fbae4b398979bac64b321c08381f`.

### Scenario 2: The Startup-Order and sync.Once Snapshot Trap in otelgrpc

In [`otelgrpc/config.go` (lines 75-87)](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/instrumentation/google.golang.org/grpc/otelgrpc/v0.72.0/instrumentation/google.golang.org/grpc/otelgrpc/config.go), `NewClientHandler` and `NewServerHandler` call `newConfig(opts)` eagerly at construction time:

```go
func newConfig(opts []Option) *config {
	c := &config{
		Propagators:    otel.GetTextMapPropagator(),
		TracerProvider: otel.GetTracerProvider(),
		MeterProvider:  otel.GetMeterProvider(),
		semconvMode:    parseSemconvMode(),
	}
	for _, o := range opts {
		o.apply(c)
	}
	return c
}
```

How `h.Propagators` behaves when `otel.SetTextMapPropagator(...)` runs **after** handler construction is subtler than most engineers assume. Inspecting [`internal/global/state.go` (lines 106-130)](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/internal/global/state.go) and [`internal/global/propagator.go` (lines 36-44)](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/internal/global/propagator.go) reveals **three distinct runtime outcomes**:

```mermaid
flowchart TD
    S["Process start: globalPropagators holds *global.textMapPropagator (noop fallback)"] --> A{"When is otelgrpc.NewClientHandler() called?"}
    A -- "Before ANY SetTextMapPropagator()" --> B["Handler stores *global.textMapPropagator wrapper"]
    B --> B1["Early RPCs before registration: SPLIT TRACE (noop)"]
    B --> B2["1st SetTextMapPropagator(P1): delegateTextMapPropagatorOnce sets wrapper delegate = P1"]
    B2 --> B3["If P1 is TraceContext: later RPCs unify. If P1 is empty/B3, 2nd SetTextMapPropagator(P2) NEVER updates wrapper (sync.Once already fired), causing PERMANENT SPLIT"]
    A -- "After 1st SetTextMapPropagator(P1)" --> C["globalPropagators now stores concrete P1 directly (no wrapper)"]
    C --> C1["Handler snapshots concrete P1 in config.Propagators"]
    C1 --> C2["2nd SetTextMapPropagator(P2) updates globalPropagators to P2, so global Fields() looks healthy"]
    C2 --> C3["Existing otelgrpc handler STILL holds stale P1 forever, causing PERMANENT SPLIT"]
```

We reproduced all three paths in isolated test processes:

1. **Before the very first `SetTextMapPropagator` (Scenario 2A):**
   - RPC #1 (for example an eager bootstrap call to fetch config or auth keys before `initTelemetry()` finishes) splits: client `125caf3230a69c2e1233f2dbc0cd5e54` vs server `e29fc6117f0daf1eac6284072a30289f`.
   - Once the **first** `otel.SetTextMapPropagator(autoprop.NewTextMapPropagator())` runs, `delegateTextMapPropagatorOnce` activates the delegate on the wrapper held by the handler, so RPC #2 unifies on `4b34097d2a12cf4b66b474b812f12e32`.
2. **Handler built after an earlier registration and before a second registration (Scenario 2B):**
   - Suppose a shared telemetry helper, framework bootstrap, or test fixture called `otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator())` (or configured B3) first, then your DI container constructed the gRPC `ClientConn` and `grpc.Server`, and finally your service called `otel.SetTextMapPropagator(autoprop.NewTextMapPropagator())`.
   - Look at the actual test output:

```text
=== RUN   TestScenario2B_StaleSnapshotAfterReconfiguration
    propagation_test.go:209: after second SetTextMapPropagator, global Fields()=[traceparent tracestate baggage]
    propagation_test.go:217: global propagator fields: [baggage traceparent tracestate]
    propagation_test.go:217: server incoming md.Get(traceparent): []
    propagation_test.go:217: CLIENT span="grpc.health.v1.Health/Check" kind=client traceID=df626ae782dd1c629738db6d44d19c54 spanID=5a79da8938cbe497 parentSpanID=0000000000000000
    propagation_test.go:217: SERVER span="grpc.health.v1.Health/Check" kind=server traceID=2d1ac58c846f69660e950991130b828e spanID=2996fc523e6803aa parentSpanID=0000000000000000
--- PASS: TestScenario2B_StaleSnapshotAfterReconfiguration (0.00s)
```

3. **Handler built before any registration, followed by two `SetTextMapPropagator` calls (Scenario 2C):**
   - The first `SetTextMapPropagator` call consumes `delegateTextMapPropagatorOnce` (and `p.once` inside `textMapPropagator.SetDelegate`). Even after a second `SetTextMapPropagator(autoprop.NewTextMapPropagator())` updates `otel.GetTextMapPropagator().Fields()` to `[traceparent tracestate baggage]`, the pre-existing handler stays permanently locked to the first delegate and splits client `cf5a81bdae8601bdf6075b62d144ec7e` from server `e5eceb5b247dbbd7e1f9a833d79460ae`.

This is the nastiest flavor of the bug in production: **`otel.GetTextMapPropagator().Fields()` reports `[traceparent tracestate baggage]` at runtime, yet your gRPC client/server handlers never send or parse a single `traceparent` header**. Always initialize OpenTelemetry once at the very start of `main()` before wiring gRPC clients and servers, or pass `otelgrpc.WithPropagators(prop)` explicitly.

### Scenario 3: One-Sided Registration (Client Injects, Server Forgets)

In polyglot architectures, a Java, Python, or Node.js gateway automatically sends `traceparent`, while a downstream Go gRPC service forgets `SetTextMapPropagator`. Simulating this by passing `otelgrpc.WithPropagators(...)` on the client only:

```go
func TestScenario3_OneSidedRegistration(t *testing.T) {
	clientProp := propagation.NewCompositeTextMapPropagator(
		propagation.TraceContext{},
		propagation.Baggage{},
	)
	fx := newFixture(t, []otelgrpc.Option{otelgrpc.WithPropagators(clientProp)}, nil)
	defer fx.cleanup()

	bag, _ := baggage.Parse("tenant.id=acme")
	ctx := baggage.ContextWithBaggage(context.Background(), bag)
	if _, err := fx.client.Check(ctx, &grpc_health_v1.HealthCheckRequest{}); err != nil {
		t.Fatalf("Check RPC failed: %v", err)
	}

	cSpan := fx.clientEx.GetSpans()[0]
	sSpan := fx.serverEx.GetSpans()[0]
	t.Logf("global propagator fields: %v", otel.GetTextMapPropagator().Fields())
	t.Logf("server incoming md.String(): %s", fx.srvImpl.capturedMDString)
	t.Logf("server incoming md.Get(traceparent): %v", fx.srvImpl.capturedTraceparent)
	t.Logf("server incoming baggage: %q", fx.srvImpl.capturedBaggage)
	t.Logf("CLIENT span=%q kind=%s traceID=%s spanID=%s parentSpanID=%s",
		cSpan.Name, cSpan.SpanKind, cSpan.SpanContext.TraceID(), cSpan.SpanContext.SpanID(), cSpan.Parent.SpanID())
	t.Logf("SERVER span=%q kind=%s traceID=%s spanID=%s parentSpanID=%s",
		sSpan.Name, sSpan.SpanKind, sSpan.SpanContext.TraceID(), sSpan.SpanContext.SpanID(), sSpan.Parent.SpanID())
}
```

Observed output:

```text
=== RUN   TestScenario3_OneSidedRegistration
    propagation_test.go:269: global propagator fields: []
    propagation_test.go:269: server incoming md.String(): map[content-type:[application/grpc] user-agent:[grpc-go/1.85.0] <3 redacted>]
    propagation_test.go:269: server incoming md.Get(traceparent): [00-ea3b69fbcf828802e6929d30a23658fc-c34179465979bc60-01]
    propagation_test.go:269: server incoming baggage: ""
    propagation_test.go:269: CLIENT span="grpc.health.v1.Health/Check" kind=client traceID=ea3b69fbcf828802e6929d30a23658fc spanID=c34179465979bc60 parentSpanID=0000000000000000
    propagation_test.go:269: SERVER span="grpc.health.v1.Health/Check" kind=server traceID=657e48b68b557d6004884419918b0645 spanID=39f35fb726d7fb48 parentSpanID=0000000000000000
--- PASS: TestScenario3_OneSidedRegistration (0.00s)
```

Look closely at those four lines:

- `md.Get("traceparent")` arrived intact: `00-ea3b69fbcf828802e6929d30a23658fc-c34179465979bc60-01`, matching the client's exact `TraceID` and `SpanID`.
- `md.String()` hid `traceparent`, `baggage`, and `:authority` behind `<3 redacted>`.
- Because the server's `Fields()` is `[]`, `extract` ignored `traceparent` completely, dropped `baggage`, and started a disconnected root trace `657e48b68b557d6004884419918b0645`.

### Scenario 4: Fixing Propagation with autoprop and Explicit Composites

To make Go honor `OTEL_PROPAGATORS` just like Java, Python, and Node.js, wire [`go.opentelemetry.io/contrib/propagators/autoprop`](https://pkg.go.dev/go.opentelemetry.io/contrib/propagators/autoprop) before building gRPC handlers:

```go
package telemetry

import (
	"go.opentelemetry.io/contrib/propagators/autoprop"
	"go.opentelemetry.io/otel"
)

func InitPropagator() {
	// Reads OTEL_PROPAGATORS; falls back to W3C TraceContext + Baggage when unset.
	otel.SetTextMapPropagator(autoprop.NewTextMapPropagator())
}
```

If you do not want runtime environment variables to alter wire headers (for instance, in tightly standardized W3C-only fleets where an accidental `OTEL_PROPAGATORS=none` would break tracing), register an explicit composite from [`go.opentelemetry.io/otel/propagation`](https://pkg.go.dev/go.opentelemetry.io/otel/propagation) instead:

```go
otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
	propagation.TraceContext{},
	propagation.Baggage{},
))
```

Running the same `bufconn` RPC after registering `autoprop.NewTextMapPropagator()` before handler creation produces a unified trace and preserves W3C Baggage across the gRPC boundary:

```text
=== RUN   TestScenario4_FixedWithAutopropAndEdgeCases
    propagation_test.go:342: global propagator fields: [traceparent tracestate baggage]
    propagation_test.go:342: server incoming md.String(): map[content-type:[application/grpc] user-agent:[grpc-go/1.85.0] <3 redacted>]
    propagation_test.go:342: server incoming md.Get(traceparent): [00-c3ec4e5f19da93f30fb9d284684b8308-8d2d650f20bad5fe-01]
    propagation_test.go:342: server incoming baggage: "tenant.id=acme,region=us-east-1"
    propagation_test.go:342: CLIENT span="grpc.health.v1.Health/Check" kind=client traceID=c3ec4e5f19da93f30fb9d284684b8308 spanID=8d2d650f20bad5fe parentSpanID=0000000000000000
    propagation_test.go:342: SERVER span="grpc.health.v1.Health/Check" kind=server traceID=c3ec4e5f19da93f30fb9d284684b8308 spanID=c2e84c82cbfcf07b parentSpanID=8d2d650f20bad5fe
--- PASS: TestScenario4_FixedWithAutopropAndEdgeCases (0.00s)
```

Both spans share `traceID=c3ec4e5f19da93f30fb9d284684b8308`, `SERVER.parentSpanID == CLIENT.spanID` (`8d2d650f20bad5fe`), and `tenant.id=acme,region=us-east-1` arrives cleanly on the server context.

## Deep Dive into autoprop v0.72.0 Edge Cases (Including the Whitespace Trap)

Inspecting [`autoprop/propagator.go`](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/propagators/autoprop/v0.72.0/propagators/autoprop/propagator.go) and [`autoprop/registry.go`](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/propagators/autoprop/v0.72.0/propagators/autoprop/registry.go) turns up several edge cases that surprise teams during rollouts. Most notably, line 78 of `autoprop/propagator.go` splits the environment variable without trimming whitespace:

```go
func parseEnv() (propagation.TextMapPropagator, error) {
	propStrs := os.Getenv(otelPropagatorsEnvKey)
	if propStrs == "" {
		return nil, nil
	}
	return TextMapPropagator(strings.Split(propStrs, ",")...)
}
```

If a Helm chart or Terraform variable sets `OTEL_PROPAGATORS="tracecontext, baggage"` (with a space after the comma), `" baggage"` does **not** match `"baggage"` in the registry! `autoprop` reports `unknown propagator:  baggage` to `otel.Handle(err)` and silently drops W3C Baggage propagation while keeping `TraceContext`.

Here is the complete live-verified behavior table for `autoprop@v0.72.0`:

| `OTEL_PROPAGATORS` Value | Resulting `Fields()` | Calls `otel.Handle(err)`? | Notes |
| :--- | :--- | :--- | :--- |
| *(unset or empty `""`)* | `[baggage traceparent tracestate]` | No | Falls back to `props...` passed to `NewTextMapPropagator(props...)`, or W3C `TraceContext` + `Baggage` if no args are passed. |
| `tracecontext,baggage` | `[baggage traceparent tracestate]` | No | Standard W3C Trace Context ([spec](https://www.w3.org/TR/trace-context/)) and W3C Baggage ([spec](https://www.w3.org/TR/baggage/)). |
| `tracecontext, baggage` *(space after comma)* | `[traceparent tracestate]` | **Yes**: `unknown propagator:  baggage` | **Whitespace trap**: `strings.Split` does not trim spaces, silently dropping `baggage`. Never put spaces in `OTEL_PROPAGATORS`. |
| `b3` | `[b3]` | No | Zipkin B3 single-header encoding. |
| `b3multi` | `[x-b3-flags x-b3-sampled x-b3-spanid x-b3-traceid]` | No | Zipkin B3 multi-header encoding. |
| `jaeger` | `[uber-trace-id]` | No | Legacy Jaeger format (deprecated in OTel spec). |
| `xray` | `[X-Amzn-Trace-Id]` | No | AWS X-Ray format (`grpc-go` `metadata.MD` automatically lowercases keys on `Set`/`Get` for HTTP/2). |
| `ottrace` | `[ot-tracer-sampled ot-tracer-spanid ot-tracer-traceid]` | No | Legacy OpenTracing format (deprecated in OTel spec). |
| `none` | `[]` | No | Returns `noopPropagator` intentionally disabling propagation. |
| `tracecontext,none` | `[]` | No | `autoprop/registry.go:135` short-circuits to `noopPropagator` whenever `"none"` appears anywhere (unlike Java, which throws `ConfigurationException`). |
| `tracecontext,bogus` | `[traceparent tracestate]` | **Yes**: `unknown propagator: bogus` | Known names still compose; unknown names are reported via `otel.Handle(err)`. |
| `bogus` *(all unknown)* | `[baggage traceparent tracestate]` | **Yes**: `unknown propagator: bogus` | `TextMapPropagator` returns `nil, err`, so `NewTextMapPropagator` falls back to its default (or custom fallback `props...`). |

## Choosing the Right Go Propagation Pattern

Not every Go service should wire propagators the same way. If you also use OpenTelemetry Go's declarative YAML config ([`otelconf/propagator.go` v0.27.0](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.27.0/otelconf/propagator.go)), note that omitting the `propagator:` block in YAML also yields an empty no-op composite, while configuring `composite` or `composite_list` delegates to `autoprop.TextMapPropagator(...)`.

```mermaid
flowchart LR
    D["Go Service Propagation Strategy"] --> P1["Platform uses OTEL_PROPAGATORS across polyglot K8s pods"]
    D --> P2["Fleet is strictly W3C-only and env overrides should not disable tracing"]
    D --> P3["Multi-tenant binary or tests need isolated propagators per gRPC connection"]
    D --> P4["Platform standardizes on OTel YAML Declarative Configuration"]

    P1 --> S1["otel.SetTextMapPropagator(autoprop.NewTextMapPropagator()) at top of main()"]
    P2 --> S2["otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(TraceContext{}, Baggage{}))"]
    P3 --> S3["Pass otelgrpc.WithPropagators(prop) directly to NewClientHandler and NewServerHandler"]
    P4 --> S4["Use go.opentelemetry.io/contrib/otelconf with explicit propagator.composite YAML section"]
```

| Pattern | Honors `OTEL_PROPAGATORS`? | Immune to Global Init-Order / `sync.Once` Traps? | Best For |
| :--- | :--- | :--- | :--- |
| `otel.SetTextMapPropagator(autoprop.NewTextMapPropagator())` | Yes | Only if called once before constructing any `otelgrpc` / `otelhttp` handler | Polyglot Kubernetes fleets standardized on `OTEL_PROPAGATORS` |
| `otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(...))` | No (ignores env) | Only if called once before constructing handlers | Pure-W3C fleets that want zero env-var drift and minimal dependency footprint (no `contrib/propagators/*` transitive deps) |
| `otelgrpc.WithPropagators(prop)` on client & server handlers | Only if `prop` comes from `autoprop.NewTextMapPropagator()` | **Yes** (never reads `otel.GetTextMapPropagator()`) | Shared libraries, DI containers with complex init graphs, and parallel Go tests |
| `go.opentelemetry.io/contrib/otelconf` YAML config | Uses YAML `propagator:` block (delegates to `autoprop`) | Depends on passing `sdk.TextMapPropagator()` explicitly or calling `otel.SetTextMapPropagator` early | Teams adopting OpenTelemetry Declarative Configuration files |

## Scenario 5: Fail Fast at Startup and Lock Down Propagation in CI

Because Go lets a misconfigured no-op propagator pass compilation and run silently in production, add two lightweight safeguards to every Go gRPC service: a startup assertion and a `bufconn` unit test.

### 1. Startup Assertion Guard

Call this immediately after initializing telemetry (and before opening gRPC listeners) so a pod crashes in staging instead of shipping orphaned traces to production. Passing `"traceparent", "baggage"` catches all three common failures at startup: a forgotten `SetTextMapPropagator`, an accidental `OTEL_PROPAGATORS=none`, and the `OTEL_PROPAGATORS="tracecontext, baggage"` whitespace trap that drops `baggage`. Note that `compositeTextMapPropagator.Fields()` iterates over a Go map and returns header names in non-deterministic order, so always check membership with `slices.Contains` rather than slice equality:

```go
package telemetry

import (
	"fmt"
	"slices"

	"go.opentelemetry.io/otel"
)

// AssertPropagatorRegistered fails fast if the global propagator is a no-op
// or is missing any required wire headers (for example "traceparent", "baggage").
func AssertPropagatorRegistered(required ...string) error {
	fields := otel.GetTextMapPropagator().Fields()
	if len(fields) == 0 {
		return fmt.Errorf(
			"global OpenTelemetry TextMapPropagator is a no-op (Fields() is empty); " +
				"register propagation.TraceContext or autoprop.NewTextMapPropagator()",
		)
	}
	for _, req := range required {
		if !slices.Contains(fields, req) {
			return fmt.Errorf(
				"global OpenTelemetry TextMapPropagator missing required header %q (registered: %v)",
				req, fields,
			)
		}
	}
	return nil
}
```

### 2. Automated bufconn CI Regression Test

Drop this self-contained test alongside your gRPC server constructor so no refactor can accidentally remove `SetTextMapPropagator`, reorder initialization, or overwrite outgoing metadata:

```go
func TestGRPCTraceContextPropagation(t *testing.T) {
	// Register once before constructing otelgrpc client and server handlers.
	otel.SetTextMapPropagator(autoprop.NewTextMapPropagator())
	if err := AssertPropagatorRegistered("traceparent", "baggage"); err != nil {
		t.Fatalf("startup assertion failed: %v", err)
	}

	fx := newFixture(t, nil, nil)
	defer fx.cleanup()

	member, err := baggage.NewMember("tenant.id", "acme")
	if err != nil {
		t.Fatalf("baggage.NewMember: %v", err)
	}
	bag, err := baggage.New(member)
	if err != nil {
		t.Fatalf("baggage.New: %v", err)
	}
	ctx := baggage.ContextWithBaggage(context.Background(), bag)

	if _, err := fx.client.Check(ctx, &grpc_health_v1.HealthCheckRequest{}); err != nil {
		t.Fatalf("Check RPC failed: %v", err)
	}

	cSpans := fx.clientEx.GetSpans()
	sSpans := fx.serverEx.GetSpans()
	if len(cSpans) != 1 || len(sSpans) != 1 {
		t.Fatalf("expected 1 client span and 1 server span, got %d and %d", len(cSpans), len(sSpans))
	}
	if cSpans[0].SpanContext.TraceID() != sSpans[0].SpanContext.TraceID() {
		t.Fatalf("split gRPC trace: client traceID=%s server traceID=%s",
			cSpans[0].SpanContext.TraceID(), sSpans[0].SpanContext.TraceID())
	}
	if !sSpans[0].Parent.IsValid() || sSpans[0].Parent.SpanID() != cSpans[0].SpanContext.SpanID() {
		t.Fatalf("broken parent link: server parentSpanID=%s (valid=%v) client spanID=%s",
			sSpans[0].Parent.SpanID(), sSpans[0].Parent.IsValid(), cSpans[0].SpanContext.SpanID())
	}
	if got := fx.srvImpl.capturedBaggage; got != "tenant.id=acme" {
		t.Fatalf("baggage did not propagate: got %q, want %q", got, "tenant.id=acme")
	}
	t.Logf("unified traceID=%s clientSpanID=%s == serverParentSpanID=%s baggage=%q",
		cSpans[0].SpanContext.TraceID(), cSpans[0].SpanContext.SpanID(), sSpans[0].Parent.SpanID(), fx.srvImpl.capturedBaggage)
}
```

Verified `go test -v -count=1 -run ^TestGRPCTraceContextPropagation$ .` output:

```text
=== RUN   TestGRPCTraceContextPropagation
    propagation_test.go:205: unified traceID=3aca34635288c087d83e87f2d0e104c1 clientSpanID=b089721fe19c8a13 == serverParentSpanID=b089721fe19c8a13 baggage="tenant.id=acme"
--- PASS: TestGRPCTraceContextPropagation (0.00s)
```

## Spotting Split Go gRPC Traces in OneUptime and the OpenTelemetry Collector

When a Go gRPC service drops context propagation in production, three unmistakable symptoms show up inside [OneUptime's Traces Explorer](https://oneuptime.com/docs/en/telemetry/traces-explorer) and [Services Catalog](https://oneuptime.com/docs/en/telemetry/services):

1. **Orphaned root gRPC server spans**: Filtering traces for your internal downstream gRPC service shows spans with `SpanKind = SERVER`, `rpc.system.name = grpc` (or `rpc.system = grpc` under older semconv), and an **empty `ParentSpanId`**. Internal microservices that are never called directly from public browsers should have near-zero root `SERVER` spans.
2. **Dead-end client spans**: Upstream services show `SpanKind = CLIENT` gRPC spans with no child spans underneath them, even when both services export 100% of traces.
3. **Broken service dependency graphs**: Service maps infer caller-to-callee edges by joining `CLIENT.SpanId == SERVER.ParentSpanId` within the same `TraceId`. When propagation is missing, the downstream Go service floats as an isolated node with zero incoming edges.

### Collector Pipeline Audit Check Before Exporting to OneUptime

If you route Go services through an OpenTelemetry Collector to [OneUptime over OTLP](https://oneuptime.com/docs/en/telemetry/open-telemetry), you can tag suspected orphaned internal gRPC server spans directly in the Collector using the `transform` processor so they are trivial to filter and alert on in OneUptime:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  transform/detect_orphan_grpc:
    error_mode: ignore
    trace_statements:
      - set(span.attributes["otel.propagation.orphan_grpc_server"], true) where span.kind == SPAN_KIND_SERVER and span.parent_span_id == SpanID(0x0000000000000000) and (span.attributes["rpc.system.name"] == "grpc" or span.attributes["rpc.system"] == "grpc")
  batch:
    send_batch_size: 1024
    timeout: 5s

exporters:
  otlp_http/oneuptime:
    endpoint: https://otlp.oneuptime.com
    headers:
      x-oneuptime-token: "${ONEUPTIME_INGESTION_TOKEN}"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [transform/detect_orphan_grpc, batch]
      exporters: [otlp_http/oneuptime]
```

Once that attribute flows into OneUptime, searching for `otel.propagation.orphan_grpc_server = true` grouped by `service.name` immediately surfaces every internal Go gRPC service whose `SetTextMapPropagator` call is missing, misordered, or broken by a malformed `OTEL_PROPAGATORS` value.

## Related OpenTelemetry Go Guides

- [Diagnose Go WithSampler Overriding OTel Sampling Environment Variables](https://oneuptime.com/blog/post/2026-11-30-how-to-diagnose-an-opentelemetry-sampling-environment-variable-overridden-by-go-withsampler/view) - another classic Go SDK env-var trap where `OTEL_TRACES_SAMPLER` is silently overridden in code.
- [How to Troubleshoot Go gRPC Interceptor Ordering Issues That Break Tracing](https://oneuptime.com/blog/post/2026-02-06-troubleshoot-go-grpc-interceptor-ordering-otel/view) - migrating legacy gRPC interceptors to `otelgrpc` stats handlers.
- [How to Use OpenTelemetry Context Propagation](https://oneuptime.com/blog/post/2026-02-02-opentelemetry-context-propagation/view) - deeper overview of HTTP, gRPC, and async context propagation across services.
- [How to Detect Dropped Span Links When Batch Size Exceeds the SDK Link Limit](https://oneuptime.com/blog/post/2026-12-04-detect-dropped-span-links-batch-size-exceeds-sdk-limit/view) - diagnosing another silent SDK truncation issue when using links or public endpoints.

## Official References

- [OpenTelemetry Go `propagation` package documentation](https://pkg.go.dev/go.opentelemetry.io/otel/propagation)
- [OpenTelemetry Go `autoprop` package documentation](https://pkg.go.dev/go.opentelemetry.io/contrib/propagators/autoprop)
- [OpenTelemetry Go `otelgrpc` package documentation](https://pkg.go.dev/go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc)
- [OpenTelemetry Go Instrumentation Guide](https://opentelemetry.io/docs/languages/go/instrumentation/)
- [OpenTelemetry Context Propagation Concepts](https://opentelemetry.io/docs/concepts/context-propagation/)
- [OpenTelemetry SDK Environment Variables Specification](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/)
