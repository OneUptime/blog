# How to Keep W3C Trace Headers When Adding a Baggage Propagator in JavaScript

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, JavaScript, Baggage, Context Propagation, Distributed Tracing

Description: Prevent W3CBaggagePropagator from dropping traceparent and tracestate headers in OpenTelemetry JavaScript by composing propagators, handling CORS, and testing in CI.

You enable OpenTelemetry Baggage in a browser app or Node.js service to pass cross-cutting context like `tenant.id` or `app.version` on every outgoing HTTP request (a common pattern seen in questions like StackOverflow `#79303448`). In DevTools or server logs, the `baggage` header shows up right on cue, yet every frontend-to-backend call suddenly splits into two disconnected root traces.

The culprit is almost always a single line of initialization code:

```ts
// Broken: replaces the global propagator with baggage-only propagation
propagation.setGlobalPropagator(new W3CBaggagePropagator());
```

Or the equivalent options in `NodeSDK` or OpenTelemetry JS SDK 2.x providers:

```ts
// Broken in @opentelemetry/sdk-node: overrides defaults AND OTEL_PROPAGATORS
const sdk = new NodeSDK({
  textMapPropagator: new W3CBaggagePropagator(),
});

// Broken in SDK 2.x WebTracerProvider / NodeTracerProvider
provider.register({
  propagator: new W3CBaggagePropagator(),
});
```

OpenTelemetry JavaScript keeps a single global `TextMapPropagator` slot. Registering a bare `W3CBaggagePropagator` does not add baggage alongside W3C Trace Context; it replaces the global propagator completely, so `traceparent` and `tracestate` are never injected or extracted.

Every behavior and code path in this guide was verified against pinned `open-telemetry/opentelemetry-js` source at `v3.1.2` (`@opentelemetry/api@1.10.0`, `@opentelemetry/core@3.1.2`, `@opentelemetry/sdk-trace@3.1.2`, `@opentelemetry/sdk-node@0.302.0`, `@opentelemetry/instrumentation-fetch@0.302.0`), compared against `v2.12.1` for teams still on SDK 2.x, and live-reproduced on Node.js `v26.13.1`.

## Why Adding `W3CBaggagePropagator` Alone Drops `traceparent` and `tracestate`

Per the [OpenTelemetry Propagators API specification](https://opentelemetry.io/docs/specs/otel/context/api-propagators/), each propagator is focused on one wire format:

- [`W3CTraceContextPropagator`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-core/src/trace/W3CTraceContextPropagator.ts) reads and writes `SpanContext` using the [W3C Trace Context](https://www.w3.org/TR/trace-context/) headers `traceparent` and `tracestate`. Its `fields()` method returns `['traceparent', 'tracestate']`.
- [`W3CBaggagePropagator`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-core/src/baggage/propagation/W3CBaggagePropagator.ts) reads and writes [W3C Baggage](https://www.w3.org/TR/baggage/) entries using only the `baggage` header. Its `fields()` method returns `['baggage']`, and its `inject()` implementation never touches `SpanContext`.
- [`CompositePropagator`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-core/src/propagation/composite.ts) combines multiple propagators into one `TextMapPropagator`, executing them in list order during `inject()` and `extract()` and deduplicating `fields()` with a `Set`.

When you register `W3CBaggagePropagator` by itself, HTTP instrumentations still call `propagation.inject(context.active(), headers)` on every outbound call, and the global propagator happily serializes `baggage` while omitting `traceparent` and `tracestate`.

```mermaid
flowchart LR
    subgraph Broken["Broken: Bare W3CBaggagePropagator"]
        B1["Active Span + Baggage"] --> B2["propagation.inject()"]
        B2 --> B3["Headers: baggage only (no traceparent)"]
        B3 --> B4["API Server propagation.extract()"]
        B4 --> B5["New Root Trace ID (Split Trace)"]
    end

    subgraph Fixed["Fixed: CompositePropagator"]
        F1["Active Span + Baggage"] --> F2["propagation.inject()"]
        F2 --> F3["Headers: traceparent + baggage (+ tracestate if set)"]
        F3 --> F4["API Server propagation.extract()"]
        F4 --> F5["Child Span Joins Same Trace ID"]
    end
```

### Default Propagator Behavior Across OpenTelemetry JS Entry Points

One reason engineers accidentally drop W3C trace headers is that default propagator behavior differs sharply between the raw API, SDK 3.x (`@opentelemetry/sdk-trace`), SDK 2.x (`WebTracerProvider` / `NodeTracerProvider`), and `@opentelemetry/sdk-node`.

In October 2026, OpenTelemetry JS SDK 3.0 consolidated `@opentelemetry/sdk-trace-base`, `@opentelemetry/sdk-trace-node`, and `@opentelemetry/sdk-trace-web` into a single [`@opentelemetry/sdk-trace`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/doc/3.x/migration-guide.md) package whose `TracerProvider` intentionally removes `.register()`. That makes manual `propagation.setGlobalPropagator(...)` calls much more common in SDK 3.x browser and Node.js setups.

| Entry Point | Default Propagator When Unconfigured | What Happens If You Pass Bare `W3CBaggagePropagator` | Pinned Source Reference |
| :--- | :--- | :--- | :--- |
| `@opentelemetry/api@1.10.0` alone | `NoopTextMapPropagator` (`fields()` is `[]`) | Only `baggage` is injected and extracted | `api/src/api/propagation.ts` (lines 32, 116-118) |
| `@opentelemetry/sdk-trace@3.1.2` (`TracerProvider`) | None (`TracerProvider` has no `.register()`; remains `NoopTextMapPropagator` until you call `setGlobalPropagator`) | Only `baggage` is active; `traceparent` and `tracestate` are never registered | `doc/3.x/migration-guide.md` (`sdk-trace-web` / `sdk-trace-node` sections) |
| `@opentelemetry/sdk-node@0.302.0` (`NodeSDK`) | `CompositePropagator([W3CTraceContextPropagator, W3CBaggagePropagator])` when both `textMapPropagator` and `OTEL_PROPAGATORS` are unset | Explicit `textMapPropagator` bypasses `OTEL_PROPAGATORS` and replaces the default composite with `baggage` only | `experimental/packages/opentelemetry-sdk-node/src/sdk.ts` (lines 197-201), `utils.ts` (lines 264-286) |
| `OTEL_PROPAGATORS` env var in `NodeSDK` | Defaults to `tracecontext,baggage` when unset | Setting `OTEL_PROPAGATORS=baggage` (without `tracecontext`) registers bare `W3CBaggagePropagator` | `experimental/packages/opentelemetry-sdk-node/src/utils.ts` (lines 192-242) |
| SDK 2.x `WebTracerProvider.register()` / `NodeTracerProvider.register()` (`v2.12.1`) | `CompositePropagator([W3CTraceContextPropagator, W3CBaggagePropagator])` when `config.propagator === undefined` | Passing `{ propagator: new W3CBaggagePropagator() }` replaces the default composite with `baggage` only | `packages/opentelemetry-sdk-trace-web/src/WebTracerProvider.ts` (lines 40-60, 86-90) |

Notice an important takeaway from that table: if you are on `NodeSDK` (or SDK 2.x `WebTracerProvider.register()` with no `propagator` option), **W3C Baggage propagation is already enabled out of the box** alongside W3C Trace Context. You only need to configure a custom propagator when you want non-default formats (such as B3) or custom behavior (such as default baggage values on every request).

## Live Reproduction: Four Ways Trace Headers Silently Disappear

To verify every failure mode, we ran a local Node.js `v26.13.1` harness using `@opentelemetry/api@1.10.0`, `@opentelemetry/core@3.1.2`, `@opentelemetry/sdk-trace@3.1.2`, `@opentelemetry/sdk-node@0.302.0`, and `@opentelemetry/context-async-hooks@3.1.2` sending real HTTP requests to a local `node:http` server.

### 1. Registering a Bare `W3CBaggagePropagator`

With an active span and active baggage (`tenant.id=acme`, `feature.flag=checkout-v2`), registering `new W3CBaggagePropagator()` directly produces the exact split-trace symptom:

```text
=== SCENARIO 1: Bare W3CBaggagePropagator ===
propagation.fields(): [ 'baggage' ]
Outbound traceId:    63e32556c8dc5501acdd008f7351d8b4
Received traceparent: undefined
Received tracestate:  undefined
Received baggage:     tenant.id=acme,feature.flag=checkout-v2
Extracted traceId:    undefined
Extracted baggage:    { 'tenant.id': 'acme', 'feature.flag': 'checkout-v2' }
```

The downstream server receives and parses `baggage` cleanly, yet `Received traceparent` and `Extracted traceId` are both `undefined`. Any server-side HTTP instrumentation has no parent span context and creates a brand-new root trace.

### 2. Overriding `NodeSDK` via `textMapPropagator` or `OTEL_PROPAGATORS=baggage`

In [`experimental/packages/opentelemetry-sdk-node/src/sdk.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/experimental/packages/opentelemetry-sdk-node/src/sdk.ts) (lines 197-201), `NodeSDK.start()` evaluates:

```ts
setupPropagator(
  this._configuration?.textMapPropagator === null
    ? null // null means don't set, so we cannot fall back to env config.
    : (this._configuration?.textMapPropagator ?? getPropagatorFromEnv())
);
```

That creates two easy footguns in production Node.js services:

1. Passing `textMapPropagator: new W3CBaggagePropagator()` overrides `OTEL_PROPAGATORS=tracecontext,baggage` set in Kubernetes or Docker.
2. Setting `OTEL_PROPAGATORS=baggage` in your deployment manifest (assuming `tracecontext` stays on implicitly) makes [`getPropagatorFromEnv()`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/experimental/packages/opentelemetry-sdk-node/src/utils.ts) return a single `W3CBaggagePropagator`.

Both cases produce identical broken output in our live reproduction:

```text
=== SCENARIO 1b: NodeSDK with bare W3CBaggagePropagator ===
NodeSDK with OTEL_PROPAGATORS=tracecontext,baggage + explicit textMapPropagator:
propagation.fields(): [ 'baggage' ]

=== SCENARIO 1c: NodeSDK with OTEL_PROPAGATORS=baggage ===
NodeSDK with OTEL_PROPAGATORS=baggage:
propagation.fields(): [ 'baggage' ]
```

### 3. The Duplicate `setGlobalPropagator()` Registration Trap

Another subtle bug happens when a team tries to "add" baggage by calling `propagation.setGlobalPropagator(...)` in one module and letting `NodeSDK.start()` or `provider.register()` register W3C Trace Context in another (or vice versa).

Look at [`api/src/api/propagation.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/api/src/api/propagation.ts) (lines 59-61) and [`api/src/internal/global-utils.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/api/src/internal/global-utils.ts) (lines 48-64): `setGlobalPropagator()` calls `registerGlobal('propagation', propagator, DiagAPI.instance())` with `allowOverride = false`. Once any propagator is registered, every subsequent `setGlobalPropagator()` call returns `false` and keeps the first propagator. Worse, the error is sent to `diag.error(...)`, which emits nothing at all unless you have configured `diag.setLogger(...)`!

```mermaid
flowchart TD
    A["Call propagation.setGlobalPropagator(p)"] --> B{"Is global propagation slot empty?"}
    B -- "Yes" --> C["Store propagator in globalThis symbol"]
    C --> D["Return true"]
    B -- "No (already registered)" --> E["Keep FIRST propagator unchanged"]
    E --> F{"Is DiagLogger configured?"}
    F -- "Yes" --> G["Log: Attempted duplicate registration of API: propagation"]
    F -- "No (default)" --> H["Silent no-op (no console error)"]
    G --> I["Return false"]
    H --> I
```

Live verification with `DiagConsoleLogger` enabled confirms the second registration is completely ignored:

```text
=== SCENARIO 2: Duplicate setGlobalPropagator() Trap ===
Error: @opentelemetry/api: Attempted duplicate registration of API: propagation
    at registerGlobal (file:///.../node_modules/@opentelemetry/api/dist/internal/global-utils.mjs:19:31)
    at PropagationAPI.setGlobalPropagator (file:///.../node_modules/@opentelemetry/api/dist/api/propagation.mjs:35:10)
1st setGlobalPropagator returned: true
2nd setGlobalPropagator returned: false
Active propagation.fields():      [ 'baggage' ]
```

If you ever need to replace a global propagator cleanly in tests or during hot reload, call `propagation.disable()` first, or register a single `CompositePropagator` once at process startup.

### Broken vs. Fixed Propagator Configuration Matrix

| Configuration | `propagation.fields()` Output | Outbound Headers Emitted | Traces Linked? |
| :--- | :--- | :--- | :--- |
| `setGlobalPropagator(new W3CBaggagePropagator())` | `['baggage']` | `baggage` only | No (split traces) |
| `new NodeSDK({ textMapPropagator: new W3CBaggagePropagator() })` | `['baggage']` | `baggage` only | No (split traces) |
| `OTEL_PROPAGATORS=baggage` | `['baggage']` | `baggage` only | No (split traces) |
| `setGlobalPropagator(baggage)` then `sdk.start()` | `['baggage']` (2nd call returns `false`) | `baggage` only | No (split traces) |
| `OTEL_PROPAGATORS=tracecontext,baggage` (or unset in `NodeSDK`) | `['traceparent', 'tracestate', 'baggage']` | `traceparent`, `baggage` (plus `tracestate` when set) | Yes |
| `new CompositePropagator({ propagators: [new W3CTraceContextPropagator(), new W3CBaggagePropagator()] })` | `['traceparent', 'tracestate', 'baggage']` | `traceparent`, `baggage` (plus `tracestate` when set) | Yes |

## Fix 1: Compose W3C Trace Context and W3C Baggage with `CompositePropagator`

Always combine `W3CTraceContextPropagator` and `W3CBaggagePropagator` inside `CompositePropagator` whenever you set a global propagator explicitly.

### OpenTelemetry JS SDK 3.x (`@opentelemetry/sdk-trace@3.1.2`)

In SDK 3.x, `TracerProvider` does not register globals for you, so wire the tracer provider, context manager, and composite propagator explicitly once at startup:

```ts
import { context, propagation, trace } from '@opentelemetry/api';
import { AsyncLocalStorageContextManager } from '@opentelemetry/context-async-hooks';
import {
  CompositePropagator,
  W3CBaggagePropagator,
  W3CTraceContextPropagator,
} from '@opentelemetry/core';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { BatchSpanProcessor, TracerProvider } from '@opentelemetry/sdk-trace';

const provider = new TracerProvider({
  spanProcessors: [
    new BatchSpanProcessor({
      exporter: new OTLPTraceExporter({
        url: 'https://oneuptime.com/otlp/v1/traces',
        headers: {
          'x-oneuptime-token': process.env.ONEUPTIME_TOKEN ?? '',
        },
      }),
    }),
  ],
});

trace.setGlobalTracerProvider(provider);
context.setGlobalContextManager(new AsyncLocalStorageContextManager().enable());

const registered = propagation.setGlobalPropagator(
  new CompositePropagator({
    propagators: [
      new W3CTraceContextPropagator(),
      new W3CBaggagePropagator(),
    ],
  })
);

if (!registered) {
  throw new Error('Failed to register global CompositePropagator (duplicate registration).');
}
```

### `@opentelemetry/sdk-node` (`v0.302.0`) and `OTEL_PROPAGATORS`

If you only need standard W3C Trace Context and W3C Baggage in Node.js, the cleanest configuration is to **omit `textMapPropagator` completely** and either leave `OTEL_PROPAGATORS` unset or explicitly set both values per the [OpenTelemetry SDK environment variable spec](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/):

```bash
export OTEL_PROPAGATORS="tracecontext,baggage"
```

When you do need programmatic control in `NodeSDK` (for instance, composing a custom propagator or avoiding environment overrides), pass a `CompositePropagator`:

```ts
import {
  CompositePropagator,
  W3CBaggagePropagator,
  W3CTraceContextPropagator,
} from '@opentelemetry/core';
import { NodeSDK } from '@opentelemetry/sdk-node';

const sdk = new NodeSDK({
  serviceName: 'orders-api',
  textMapPropagator: new CompositePropagator({
    propagators: [
      new W3CTraceContextPropagator(),
      new W3CBaggagePropagator(),
    ],
  }),
});

sdk.start();
```

### OpenTelemetry JS SDK 2.x (`WebTracerProvider` / `NodeTracerProvider`, `v2.12.1`)

If your application is still on SDK 2.x (supported for one year following SDK 3.0), omitting `propagator` inside `provider.register()` already installs `CompositePropagator([W3CTraceContextPropagator, W3CBaggagePropagator])`. If you must pass `propagator` explicitly, wrap both propagators:

```ts
import {
  CompositePropagator,
  W3CBaggagePropagator,
  W3CTraceContextPropagator,
} from '@opentelemetry/core';
import { ZoneContextManager } from '@opentelemetry/context-zone';
import { WebTracerProvider } from '@opentelemetry/sdk-trace-web';

const provider = new WebTracerProvider();
provider.register({
  contextManager: new ZoneContextManager(),
  propagator: new CompositePropagator({
    propagators: [
      new W3CTraceContextPropagator(),
      new W3CBaggagePropagator(),
    ],
  }),
});
```

### Live Round-Trip Verification

Re-running our Node.js HTTP client-to-server test with `CompositePropagator` immediately restores trace stitching alongside baggage:

```text
=== SCENARIO 3: Fixed CompositePropagator ===
propagation.fields(): [ 'traceparent', 'tracestate', 'baggage' ]
Outbound traceId:     155e25ece69ee130a84a5db1502bf322
Received traceparent: 00-155e25ece69ee130a84a5db1502bf322-acad67ebc7824194-01
Received baggage:     tenant.id=acme,feature.flag=checkout-v2
Extracted traceId:    155e25ece69ee130a84a5db1502bf322
Same trace linked?:   true
Extracted baggage:    { 'tenant.id': 'acme', 'feature.flag': 'checkout-v2' }
```

## Fix 2: Attaching Default Baggage Headers to Every Request Without Breaking Traces or Overwriting Caller Baggage

The exact problem behind StackOverflow `#79303448` goes one step further: what if you want every outgoing browser `fetch()` or Node.js HTTP request to carry default baggage (for example `app.version=2.14.0` or the signed-in `client.surface=web-checkout`) without wrapping every call site in `context.with(propagation.setBaggage(...), ...)`?

### Avoid the Naive Second-Propagator Overwrite Bug

A tempting shortcut is to append a custom static-baggage propagator to `CompositePropagator` after `W3CBaggagePropagator`:

```ts
import type { TextMapPropagator } from '@opentelemetry/api';

// Anti-pattern: overwrites caller baggage on Headers.prototype.set()
const naiveStatic: TextMapPropagator = {
  inject(_ctx, carrier, setter) {
    setter.set(carrier, 'baggage', 'app.version=2.14.0');
  },
  extract(ctx) {
    return ctx;
  },
  fields() {
    return ['baggage'];
  },
};
```

Because [`CompositePropagator.inject()`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-core/src/propagation/composite.ts) executes propagators sequentially and [`@opentelemetry/instrumentation-fetch`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/experimental/packages/opentelemetry-instrumentation-fetch/src/fetch.ts) (lines 182-191) injects headers using `h.set(k, v)` (`Headers.prototype.set`), the second write replaces the entire `baggage` header. Live-testing that anti-pattern with active caller baggage `tenant.id=acme` confirmed it silently wiped out the caller's entry:

```text
Naive 2nd baggage propagator overwrote caller baggage -> app.version=2.14.0
```

Setting `baggage` inside `FetchInstrumentationConfig.requestHook` hits the reverse problem: `fetch.ts` lines 464-465 run `_callRequestHook()` *before* `_addHeaders()` calls `propagation.inject()`, so `W3CBaggagePropagator` overwrites any `baggage` header set by `requestHook` whenever active baggage exists.

### The Safe Pattern: Wrap `W3CBaggagePropagator` Inside `CompositePropagator`

Instead of writing the `baggage` header twice, wrap `W3CBaggagePropagator` in a small `DefaultBaggagePropagator` (`propagation.ts`) that merges defaults with `propagation.getBaggage(ctx)` in memory before delegating serialization once to `W3CBaggagePropagator.inject()`:

```ts
import {
  propagation,
  type BaggageEntry,
  type Context,
  type TextMapGetter,
  type TextMapPropagator,
  type TextMapSetter,
} from '@opentelemetry/api';
import {
  CompositePropagator,
  W3CBaggagePropagator,
  W3CTraceContextPropagator,
} from '@opentelemetry/core';

export type DefaultBaggageSource =
  | Record<string, string | undefined>
  | (() => Record<string, string | undefined>);

export class DefaultBaggagePropagator implements TextMapPropagator {
  private readonly delegate = new W3CBaggagePropagator();
  private readonly defaults: DefaultBaggageSource;

  constructor(defaults: DefaultBaggageSource) {
    this.defaults = defaults;
  }

  inject(ctx: Context, carrier: unknown, setter: TextMapSetter): void {
    const rawDefaults =
      typeof this.defaults === 'function' ? this.defaults() : this.defaults;
    const merged: Record<string, BaggageEntry> = {};

    for (const [key, value] of Object.entries(rawDefaults)) {
      if (key && value !== undefined && value !== '') {
        merged[key] = { value };
      }
    }

    const activeBaggage = propagation.getBaggage(ctx);
    if (activeBaggage) {
      for (const [key, entry] of activeBaggage.getAllEntries()) {
        // Per-request baggage takes precedence over defaults and keeps metadata
        merged[key] = entry;
      }
    }

    if (Object.keys(merged).length === 0) {
      return;
    }

    const mergedCtx = propagation.setBaggage(
      ctx,
      propagation.createBaggage(merged)
    );
    this.delegate.inject(mergedCtx, carrier, setter);
  }

  extract(ctx: Context, carrier: unknown, getter: TextMapGetter): Context {
    // Never inject local client defaults into inbound extracted context
    return this.delegate.extract(ctx, carrier, getter);
  }

  fields(): string[] {
    return this.delegate.fields();
  }
}

export function createW3CPropagator(
  defaults?: DefaultBaggageSource
): CompositePropagator {
  return new CompositePropagator({
    propagators: [
      new W3CTraceContextPropagator(),
      defaults
        ? new DefaultBaggagePropagator(defaults)
        : new W3CBaggagePropagator(),
    ],
  });
}
```

Delegating to `W3CBaggagePropagator` buys you four spec guarantees for free:

1. **Single header write:** `setter.set(carrier, 'baggage', ...)` runs exactly once, so `FetchInstrumentation` (`Headers.set`), `XMLHttpRequestInstrumentation` (`xhr.setRequestHeader`), and Node.js `http` all behave identically.
2. **Caller precedence:** Any key set via `propagation.setBaggage(...)` overrides the matching default and keeps its `BaggageEntryMetadata`.
3. **Automatic W3C encoding and limits:** Percent-encoding and the W3C Baggage limits enforced by `@opentelemetry/core` (180 name-value pairs, 4,096 bytes per pair, 8,192 bytes total) stay intact.
4. **Suppression safety:** When an exporter marks its own OTLP request with `suppressTracing(ctx)`, `W3CBaggagePropagator.inject()` detects `isTracingSuppressed(ctx)` and skips injection so your defaults do not leak onto telemetry export calls.

Here is the live Node.js output verifying all four edge cases (including using the exact Fetch `Headers` setter from `@opentelemetry/instrumentation-fetch`):

```text
=== SCENARIO 4: DefaultBaggagePropagator inside CompositePropagator ===
propagation.fields(): [ 'traceparent', 'tracestate', 'baggage' ]
4a (no caller baggage) traceparent: 00-6a4fcadd5a1747cd23445d28b2e721bd-1e289113f77b5534-01
4a (no caller baggage) baggage:     app.version=2.14.0,client.surface=web-checkout
4b (caller override)   traceparent: 00-ca95800c831c3c245816613f7a0f0196-761f87f54aaa1311-01
4b (caller override)   baggage:     app.version=2.14.0,client.surface=mobile-web,tenant.id=acme
4c (suppressed trace)  traceparent: null
4c (suppressed trace)  baggage:     null
4d (extract) traceId: 4bf92f3577b34da6a3ce929d0e0e4736
4d (extract) baggage entries: [ [ 'tenant.id', { value: 'globex' } ] ]
```

### Choosing the Right Propagator Setup

```mermaid
flowchart TD
    Q1{"Need default baggage on every request?"}
    Q1 -- "Yes" --> A1["Use CompositePropagator with W3CTraceContextPropagator + DefaultBaggagePropagator"]
    Q1 -- "No" --> Q2{"Using @opentelemetry/sdk-node?"}
    Q2 -- "Yes" --> Q3{"Need custom/legacy formats like B3?"}
    Q3 -- "No" --> A2["Omit textMapPropagator (or set OTEL_PROPAGATORS=tracecontext,baggage)"]
    Q3 -- "Yes" --> A3["Pass CompositePropagator (or OTEL_PROPAGATORS=tracecontext,baggage,b3multi)"]
    Q2 -- "No (SDK 3.x TracerProvider or Browser)" --> A4["Register CompositePropagator with W3CTraceContextPropagator + W3CBaggagePropagator"]
```

## Browser `fetch()` and `XMLHttpRequest`: CORS Preflight Rules for `traceparent` and `baggage`

In browser applications, fixing `CompositePropagator` is only half of the end-to-end path. When your frontend at `https://app.example.com` calls an API at `https://api.example.com`, two browser gates decide whether `traceparent` and `baggage` ever reach your backend:

1. **Client-side `propagateTraceHeaderCorsUrls`:** In [`experimental/packages/opentelemetry-instrumentation-fetch/src/fetch.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/experimental/packages/opentelemetry-instrumentation-fetch/src/fetch.ts) (lines 163-176), `_addHeaders()` checks `shouldPropagateTraceHeaders(spanUrl, propagateTraceHeaderCorsUrls)`. For same-origin URLs it returns `true`. For cross-origin URLs that do not match `propagateTraceHeaderCorsUrls`, the instrumentation skips `propagation.inject()` completely (logging `headers inject skipped due to CORS policy` at `diag.debug`), so **neither** `traceparent` nor `baggage` is sent.
2. **Server-side CORS preflight (`Access-Control-Allow-Headers`):** None of `traceparent`, `tracestate`, or `baggage` are CORS-safelisted request headers. Adding `baggage` to cross-origin `fetch()` calls makes the browser include `baggage` in `Access-Control-Request-Headers` during the `OPTIONS` preflight. If your backend CORS policy only allows `traceparent` and `tracestate` (or forgot `baggage`), the browser blocks the actual request before it leaves the page.

```mermaid
sequenceDiagram
    participant Browser as Browser SPA (app.example.com)
    participant FetchInst as FetchInstrumentation + CompositePropagator
    participant API as Node.js API (api.example.com)
    participant O1U as OneUptime Traces Explorer

    Browser->>FetchInst: fetch POST https://api.example.com/api/orders
    FetchInst->>FetchInst: Match propagateTraceHeaderCorsUrls
    FetchInst->>FetchInst: Inject traceparent, baggage (and tracestate if set)
    FetchInst->>API: OPTIONS /api/orders (Access-Control-Request-Headers: baggage, content-type, traceparent)
    API-->>FetchInst: 204 No Content (Access-Control-Allow-Headers: authorization, baggage, content-type, traceparent, tracestate)
    FetchInst->>API: POST /api/orders (traceparent + baggage)
    API->>API: propagation.extract links parent spanId and reads baggage
    API-->>Browser: 200 OK
    FetchInst->>O1U: Export client span (traceId T1, spanId S1)
    API->>O1U: Export server span (traceId T1, parentSpanId S1)
```

### Complete Browser SDK 3.x Setup + Backend CORS Allowlist

Here is a clean browser initialization snippet using SDK 3.x (`@opentelemetry/sdk-trace@3.1.2`, `@opentelemetry/core@3.1.2`, `@opentelemetry/context-zone`, and `@opentelemetry/instrumentation-fetch@0.302.0`):

```ts
import { context, propagation, trace } from '@opentelemetry/api';
import { ZoneContextManager } from '@opentelemetry/context-zone';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { registerInstrumentations } from '@opentelemetry/instrumentation';
import { FetchInstrumentation } from '@opentelemetry/instrumentation-fetch';
import { BatchSpanProcessor, TracerProvider } from '@opentelemetry/sdk-trace';
import { createW3CPropagator } from './propagation';

export function initBrowserTelemetry(
  getCurrentTenantId: () => string | undefined
): void {
  const provider = new TracerProvider({
    spanProcessors: [
      new BatchSpanProcessor({
        // Route browser OTLP spans through a same-origin proxy or Collector
        // instead of shipping backend ingest tokens in browser bundles.
        exporter: new OTLPTraceExporter({
          url: '/otel/v1/traces',
        }),
      }),
    ],
  });

  trace.setGlobalTracerProvider(provider);

  // ZoneContextManager keeps active span + baggage context across async Promises
  context.setGlobalContextManager(new ZoneContextManager().enable());

  const ok = propagation.setGlobalPropagator(
    createW3CPropagator(() => ({
      'app.version': '2.14.0',
      'tenant.id': getCurrentTenantId(),
    }))
  );
  if (!ok) {
    throw new Error('Global propagator was already registered.');
  }

  registerInstrumentations({
    instrumentations: [
      new FetchInstrumentation({
        // Match ONLY first-party APIs so baggage never leaks to third-party origins
        propagateTraceHeaderCorsUrls: [/^https:\/\/api\.example\.com\/.*/],
      }),
    ],
  });
}
```

And on your Node.js / Express API server, make sure `Access-Control-Allow-Headers` includes all three W3C headers:

```ts
import cors from 'cors';
import express from 'express';

const app = express();

app.use(
  cors({
    origin: 'https://app.example.com',
    methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
    allowedHeaders: [
      'Content-Type',
      'Authorization',
      'traceparent',
      'tracestate',
      'baggage',
    ],
  })
);
```

### Browser Header Propagation and Security Checklist

| Header | Propagator Responsible | Triggers CORS Preflight? | Server `Access-Control-Allow-Headers` | Security / Data Hygiene Note |
| :--- | :--- | :--- | :--- | :--- |
| `traceparent` | `W3CTraceContextPropagator` | Yes | Required (`traceparent`) | Contains trace ID, parent span ID, and sampling flags; no PII |
| `tracestate` | `W3CTraceContextPropagator` | Yes | Required (`tracestate`) | Carries vendor-specific trace state when present |
| `baggage` | `W3CBaggagePropagator` / `DefaultBaggagePropagator` | Yes | Required (`baggage`) | Plain HTTP header visible to proxies and logs; never store secrets, tokens, or raw PII, and restrict `propagateTraceHeaderCorsUrls` to trusted first-party origins |

One extra note on `ZoneContextManager`: if you rely solely on `DefaultBaggagePropagator` with static or store-backed values, `StackContextManager` (exported from `@opentelemetry/sdk-trace`) will still emit your defaults. However, if you set per-user-action baggage with `context.with(propagation.setBaggage(context.active(), ...), async () => { await fetch(...); })`, you need `ZoneContextManager` in the browser (or `AsyncLocalStorageContextManager` in Node.js) so the active context survives across `await` boundaries. See our [guide on browser-to-server context propagation](https://oneuptime.com/blog/post/2026-02-06-context-propagation-browser-to-server-traces/view) for deeper frontend async patterns.

## Catch Propagator Regressions Early with a Startup Guard and `node:test` CI Suite

Because missing trace headers do not throw exceptions at runtime, add a lightweight startup assertion (`assert-propagation.ts`) right after initializing OpenTelemetry so misconfigured `OTEL_PROPAGATORS` or bare `W3CBaggagePropagator` calls fail fast before deployment:

```ts
import { propagation } from '@opentelemetry/api';

export function assertW3CPropagation(
  requiredFields: readonly string[] = ['traceparent', 'tracestate', 'baggage']
): void {
  const activeFields = new Set(
    propagation.fields().map(field => field.toLowerCase())
  );
  const missing = requiredFields.filter(
    field => !activeFields.has(field.toLowerCase())
  );

  if (missing.length > 0) {
    throw new Error(
      `Incomplete OpenTelemetry global propagator. Missing header(s): ${missing.join(', ')}. ` +
        `Active fields: [${Array.from(activeFields).join(', ')}]. ` +
        `Wrap W3CTraceContextPropagator and W3CBaggagePropagator inside CompositePropagator.`
    );
  }
}
```

Pair that guard with a unit test using Node's built-in `node:test` runner (`propagation.test.ts`):

```ts
import assert from 'node:assert/strict';
import { afterEach, describe, it } from 'node:test';
import { context, propagation, ROOT_CONTEXT, trace } from '@opentelemetry/api';
import { AsyncLocalStorageContextManager } from '@opentelemetry/context-async-hooks';
import {
  CompositePropagator,
  W3CBaggagePropagator,
  W3CTraceContextPropagator,
} from '@opentelemetry/core';
import { TracerProvider } from '@opentelemetry/sdk-trace';
import { assertW3CPropagation } from './assert-propagation.ts';
import {
  createW3CPropagator,
  DefaultBaggagePropagator,
} from './propagation.ts';

describe('W3C trace context + baggage propagation', () => {
  afterEach(() => {
    propagation.disable();
    context.disable();
    trace.disable();
  });

  it('rejects a bare W3CBaggagePropagator at startup', () => {
    const ok = propagation.setGlobalPropagator(new W3CBaggagePropagator());
    assert.equal(ok, true);
    assert.deepEqual(propagation.fields(), ['baggage']);
    assert.throws(
      () => assertW3CPropagation(),
      /Missing header\(s\): traceparent, tracestate/
    );
  });

  it('detects a silent duplicate registration after bare W3CBaggagePropagator', () => {
    assert.equal(
      propagation.setGlobalPropagator(new W3CBaggagePropagator()),
      true
    );
    const secondRegistered = propagation.setGlobalPropagator(
      createW3CPropagator()
    );
    assert.equal(secondRegistered, false);
    assert.deepEqual(propagation.fields(), ['baggage']);
  });

  it('injects both traceparent and baggage with CompositePropagator', () => {
    const provider = new TracerProvider();
    trace.setGlobalTracerProvider(provider);
    context.setGlobalContextManager(
      new AsyncLocalStorageContextManager().enable()
    );

    const registered = propagation.setGlobalPropagator(createW3CPropagator());
    assert.equal(registered, true);
    assertW3CPropagation();

    const tracer = trace.getTracer('ci-test');
    const bag = propagation.createBaggage({
      'tenant.id': { value: 'acme' },
    });

    context.with(propagation.setBaggage(context.active(), bag), () => {
      tracer.startActiveSpan('outbound-request', span => {
        const headers: Record<string, string> = {};
        propagation.inject(context.active(), headers);

        assert.match(
          headers.traceparent,
          new RegExp(`^00-${span.spanContext().traceId}-[0-9a-f]{16}-01$`)
        );
        assert.equal(headers.baggage, 'tenant.id=acme');
        span.end();
      });
    });
  });

  it('merges default baggage with caller baggage without dropping traceparent', () => {
    const provider = new TracerProvider();
    trace.setGlobalTracerProvider(provider);
    context.setGlobalContextManager(
      new AsyncLocalStorageContextManager().enable()
    );

    propagation.setGlobalPropagator(
      new CompositePropagator({
        propagators: [
          new W3CTraceContextPropagator(),
          new DefaultBaggagePropagator({
            'app.version': '2.14.0',
            'client.surface': 'web-checkout',
          }),
        ],
      })
    );
    assertW3CPropagation();

    const tracer = trace.getTracer('ci-test');
    const callerBag = propagation.createBaggage({
      'client.surface': { value: 'mobile-web' },
      'tenant.id': { value: 'acme' },
    });

    context.with(propagation.setBaggage(context.active(), callerBag), () => {
      tracer.startActiveSpan('fetch-checkout', span => {
        const fetchHeaders = new Headers();
        propagation.inject(context.active(), fetchHeaders, {
          set: (h, k, v) => h.set(k, typeof v === 'string' ? v : String(v)),
        });

        assert.equal(
          fetchHeaders.get('traceparent'),
          `00-${span.spanContext().traceId}-${span.spanContext().spanId}-01`
        );
        assert.equal(
          fetchHeaders.get('baggage'),
          'app.version=2.14.0,client.surface=mobile-web,tenant.id=acme'
        );
        span.end();
      });
    });

    const extracted = propagation.extract(ROOT_CONTEXT, {
      traceparent: '00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01',
      baggage: 'tenant.id=globex',
    });
    assert.equal(
      trace.getSpanContext(extracted)?.traceId,
      '4bf92f3577b34da6a3ce929d0e0e4736'
    );
    assert.equal(
      propagation.getBaggage(extracted)?.getEntry('tenant.id')?.value,
      'globex'
    );
    assert.equal(
      propagation.getBaggage(extracted)?.getEntry('app.version'),
      undefined
    );
  });
});
```

Running `node --test propagation.test.ts` on Node.js `v26.13.1` (with `"type": "module"` in `package.json`) executes the TypeScript test file directly with zero build step:

```text
▶ W3C trace context + baggage propagation
  ✔ rejects a bare W3CBaggagePropagator at startup (2.148646ms)
  ✔ detects a silent duplicate registration after bare W3CBaggagePropagator (0.558542ms)
  ✔ injects both traceparent and baggage with CompositePropagator (4.793319ms)
  ✔ merges default baggage with caller baggage without dropping traceparent (19.984882ms)
✔ W3C trace context + baggage propagation (29.175896ms)
ℹ tests 4
ℹ suites 1
ℹ pass 4
ℹ fail 0
```

### Troubleshooting Quick Reference

| Production Symptom | Root Cause | Fast Check | Fix |
| :--- | :--- | :--- | :--- |
| `baggage` arrives on server, `traceparent` is missing, traces split | Bare `W3CBaggagePropagator` registered, or `OTEL_PROPAGATORS=baggage` | Print `propagation.fields()` at startup; returns `['baggage']` | Wrap `W3CTraceContextPropagator` and `W3CBaggagePropagator` inside `CompositePropagator`, or set `OTEL_PROPAGATORS=tracecontext,baggage` |
| Neither `traceparent` nor `baggage` appears on cross-origin browser `fetch()` | API origin does not match `propagateTraceHeaderCorsUrls` | Enable `DiagConsoleLogger` at `DEBUG`; look for `headers inject skipped due to CORS policy` | Add your first-party API regex/URL to `propagateTraceHeaderCorsUrls` |
| Browser `fetch()` fails with CORS error right after enabling baggage | Server `Access-Control-Allow-Headers` omits `baggage` (or `traceparent` / `tracestate`) | Inspect `OPTIONS` response headers in DevTools Network tab | Allow `traceparent, tracestate, baggage` in backend CORS middleware |
| Custom propagator never runs after calling `setGlobalPropagator()` | Another call (`sdk.start()`, `provider.register()`, or earlier module) already filled the global slot | Check boolean return value of `propagation.setGlobalPropagator(...)` | Register one `CompositePropagator` once at boot (or pass `textMapPropagator` to `NodeSDK`) |
| Default baggage wipes out per-request `tenant.id` baggage | Two separate baggage propagators both called `setter.set(carrier, 'baggage', ...)` | Inspect outbound `baggage` header when active baggage is set | Use `DefaultBaggagePropagator` to merge entries before calling `W3CBaggagePropagator.inject()` once |
| Browser `baggage` set via `context.with(...)` vanishes before `fetch()` runs | `StackContextManager` loses context across Promises/timers | Check registered context manager in browser init | Register `ZoneContextManager` from `@opentelemetry/context-zone` |

## Verifying End-to-End Trace Stitching in OneUptime

When `W3CTraceContextPropagator` gets accidentally dropped, the failure is unmistakable inside [OneUptime Traces Explorer](https://oneuptime.com/docs/en/telemetry/traces-explorer) and [OneUptime Services](https://oneuptime.com/docs/en/telemetry/services):

- **Before the fix:** Browser `POST /api/orders` spans and Node.js server `POST /api/orders` spans appear as separate root traces with distinct `traceId` values. Even if a backend span processor copies `tenant.id=acme` from `baggage` onto span attributes, the service map loses the `web-checkout -> orders-api` dependency edge.
- **After the fix:** Searching by your browser trace ID in OneUptime Traces Explorer shows one unified waterfall where the Node.js HTTP server span's `parentSpanId` matches the browser `fetch` client span, downstream database spans nest underneath, and the dependency edge renders accurately on the Service Map.

For Node.js services exporting directly to [OneUptime OpenTelemetry ingest](https://oneuptime.com/docs/en/telemetry/open-telemetry) over OTLP/HTTP, configure standard environment variables alongside `OTEL_PROPAGATORS`:

```bash
export OTEL_SERVICE_NAME="orders-api"
export OTEL_EXPORTER_OTLP_ENDPOINT="https://oneuptime.com/otlp"
export OTEL_EXPORTER_OTLP_HEADERS="x-oneuptime-token=YOUR_ONEUPTIME_INGEST_TOKEN"
export OTEL_PROPAGATORS="tracecontext,baggage"
```

Keep browser telemetry pointed at a same-origin proxy or OpenTelemetry Collector that appends `x-oneuptime-token` server-side before forwarding to `https://oneuptime.com/otlp`, so ingest tokens never ship in public JavaScript bundles.

## Related Reading

- [How to Configure W3C Baggage Propagation in OpenTelemetry](https://oneuptime.com/blog/post/2026-02-06-w3c-baggage-propagation-opentelemetry/view)
- [How to Understand W3C Trace Context Format (traceparent and tracestate)](https://oneuptime.com/blog/post/2026-02-06-w3c-trace-context-format-traceparent-tracestate/view)
- [How to Configure Composite Propagators for Multi-Format Support](https://oneuptime.com/blog/post/2026-02-06-composite-propagators-multi-format-support/view)
- [How to Handle Context Propagation in Browser-to-Server Traces](https://oneuptime.com/blog/post/2026-02-06-context-propagation-browser-to-server-traces/view)
- [Diagnose Split Go gRPC Traces When OTEL_PROPAGATORS Is Never Registered](https://oneuptime.com/blog/post/2026-12-04-diagnose-split-go-grpc-traces-otel-propagators-not-registered/view)
- [OpenTelemetry JavaScript Propagation Documentation](https://opentelemetry.io/docs/languages/js/propagation/)
- [OpenTelemetry Baggage API Specification](https://opentelemetry.io/docs/specs/otel/baggage/api/)
