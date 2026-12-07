# Preserve telemetry.sdk Attributes in Custom JavaScript OTel Resources

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, JavaScript, TypeScript, Node.js, Observability

Description: Keep telemetry.sdk.name, language, and version intact when supplying a custom Resource in OpenTelemetry JS 2.x and 3.x without clobbering service.name.

You configure a custom OpenTelemetry `Resource` in a Node.js or TypeScript service so your spans, metrics, and logs carry `service.name`, `service.version`, and `deployment.environment.name`. The service boots cleanly and shows up under the right name in your observability UI. Then someone checks your SDK version inventory, a Collector routing rule filters on `telemetry.sdk.language == "nodejs"`, or an upgrade audit queries `telemetry.sdk.version` - and all three `telemetry.sdk.*` attributes are completely gone.

Worse, if you spot the missing fields and patch your bootstrap code with `customResource.merge(defaultResource())`, the `telemetry.sdk.*` attributes come back, **but your service name silently reverts to `unknown_service:/usr/bin/node`** while `service.version` stays intact.

This happens because OpenTelemetry JavaScript SDK `2.x` and `3.x` intentionally stopped auto-merging `defaultResource()` whenever you pass a custom `resource` to `TracerProvider`, `MeterProvider`, `LoggerProvider`, or even `NodeSDK`. Below is exactly why that happens in the upstream source, how `Resource.merge()` precedence works, how async resource detectors interact with shared resource modules, and how to lock the behavior down with automated tests.

## Why telemetry.sdk Attributes Disappear with a Custom Resource

The [OpenTelemetry Resource SDK specification](https://opentelemetry.io/docs/specs/otel/resource/sdk/) requires an SDK to expose a default `Resource` containing at least the [SDK-provided semantic convention defaults](https://opentelemetry.io/docs/specs/semconv/resource/) (`telemetry.sdk.name`, `telemetry.sdk.language`, `telemetry.sdk.version`, and fallback `service.name`). Crucially, the specification states that this default resource MUST be associated with a provider **if another resource was not explicitly specified**.

In OpenTelemetry JS `1.x` (for example [`v1.30.1` `BasicTracerProvider`](https://github.com/open-telemetry/opentelemetry-js/blob/v1.30.1/packages/opentelemetry-sdk-trace-base/src/BasicTracerProvider.ts)), the SDK did not follow that part of the spec: `BasicTracerProvider`, `MeterProvider`, `LoggerProvider`, and `NodeSDK` automatically ran `Resource.default().merge(providedResource)`. In `1.28.0`, [PR #4617](https://github.com/open-telemetry/opentelemetry-js/pull/4617) added a temporary `mergeResourceWithDefaults` opt-out flag (defaulting to `true`) with a warning that the next major version would align with the specification.

In OpenTelemetry JS `2.0.0`, [Issue #5132](https://github.com/open-telemetry/opentelemetry-js/issues/5132) removed `mergeResourceWithDefaults` across every provider and `NodeSDK`, while [PR #5421](https://github.com/open-telemetry/opentelemetry-js/pull/5421) and [PR #5467](https://github.com/open-telemetry/opentelemetry-js/pull/5467) replaced `new Resource()` / `Resource.default()` with the factory functions `resourceFromAttributes()`, `defaultResource()`, and `emptyResource()` (documented in the [2.x upgrade guide](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/doc/upgrade-to-2.x.md)).

Every provider constructor in both `2.x` (`v2.12.1`) and `3.x` (`v3.1.2`) now uses nullish coalescing (`??`) instead of merging:

- [`TracerProvider` (`@opentelemetry/sdk-trace` `v3.1.2`)](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/sdk-trace/src/TracerProvider.ts) and [`v2.12.1`](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/TracerProvider.ts): `this._resource = options.resource ?? defaultResource();`
- [`MeterProvider` (`@opentelemetry/sdk-metrics` `v3.1.2`)](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/sdk-metrics/src/MeterProvider.ts): `options?.resource ?? defaultResource()`
- [`LoggerProvider` (`@opentelemetry/sdk-logs` `v3.1.2`)](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/sdk-logs/src/LoggerProvider.ts): `resource: config.resource ?? defaultResource()`
- [`NodeSDK` (`@opentelemetry/sdk-node` `v0.302.0`)](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.302.0/experimental/packages/opentelemetry-sdk-node/src/sdk.ts): `this._resource = configuration.resource ?? defaultResource();`

The `NodeSDK` case catches the most teams off guard. Even when `autoDetectResources` stays at its default (`true`), `NodeSDK#start()` only merges the output of `detectResources(...)` (`serviceInstanceIdDetector`, `processDetector`, `hostDetector`, `osDetector`, and `envDetector` in `0.302.0`; `envDetector`, `processDetector`, and `hostDetector` in `0.223.2`). **None of those detectors emit `telemetry.sdk.*`**. If you pass a bare `resourceFromAttributes(...)` object to `NodeSDK`, your spans still show `host.name` and `process.pid`, which makes the configuration look healthy while `telemetry.sdk.name`, `telemetry.sdk.language`, and `telemetry.sdk.version` are silently missing.

### What `defaultResource()` Actually Supplies

In [`packages/opentelemetry-resources/src/ResourceImpl.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-resources/src/ResourceImpl.ts), `defaultResource()` combines [`SDK_INFO`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-core/src/platform/node/sdk-info.ts) with platform-specific [`defaultServiceName()`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-resources/src/detectors/platform/node/default-service-name.ts):

| Attribute | Node.js Value (`v3.1.2` / `v2.12.1`) | Browser / Edge Value | Source File |
| :--- | :--- | :--- | :--- |
| `telemetry.sdk.name` | `"opentelemetry"` | `"opentelemetry"` | `packages/opentelemetry-core/src/platform/{node,browser}/sdk-info.ts` |
| `telemetry.sdk.language` | `"nodejs"` | `"webjs"` | `packages/opentelemetry-core/src/platform/{node,browser}/sdk-info.ts` |
| `telemetry.sdk.version` | Installed `@opentelemetry/core` version (e.g. `"3.1.2"` or `"2.12.1"`) | Installed `@opentelemetry/core` version | `packages/opentelemetry-core/src/version.ts` (generated by `scripts/version-update.js`) |
| `service.name` | `"unknown_service:" + process.argv0` (or `"unknown_service"` if unavailable) | `"unknown_service"` | `packages/opentelemetry-resources/src/detectors/platform/{node,browser}/default-service-name.ts` |

Notice the fourth row: `defaultResource()` also populates `service.name` with `unknown_service:<process.argv0>` (for example, `unknown_service:/opt/homebrew/bin/node` or `unknown_service:node`). That single attribute is what makes merge order critical.

### Behavior Across OpenTelemetry JS 1.x, 2.x, and 3.x

| Configuration Passed to SDK / Provider | SDK 1.x (`v1.30.1`, default `mergeResourceWithDefaults: true`) | SDK 2.x (`v2.12.1` / `sdk-node@0.223.2`) | SDK 3.x (`v3.1.2` / `sdk-node@0.302.0`) |
| :--- | :--- | :--- | :--- |
| No `resource` option passed | Keeps `telemetry.sdk.*` + `unknown_service:*` | Keeps `telemetry.sdk.*` + `unknown_service:*` | Keeps `telemetry.sdk.*` + `unknown_service:*` |
| `NodeSDK({ serviceName: "checkout-api" })` (no `resource`) | Keeps `telemetry.sdk.*` + `"checkout-api"` | Keeps `telemetry.sdk.*` + `"checkout-api"` | Keeps `telemetry.sdk.*` + `"checkout-api"` |
| `TracerProvider` / `MeterProvider` / `LoggerProvider` with bare `resourceFromAttributes(...)` | Merged `Resource.default()` automatically (`telemetry.sdk.*` kept) | **Drops `telemetry.sdk.*`** | **Drops `telemetry.sdk.*`** |
| `NodeSDK({ resource: resourceFromAttributes(...) })` with `autoDetectResources: true` | Merged `Resource.default()` automatically (`telemetry.sdk.*` kept) | **Drops `telemetry.sdk.*`** (keeps `host.*`, `process.*`) | **Drops `telemetry.sdk.*`** (keeps `host.*`, `os.*`, `process.*`, `service.instance.id`) |
| `NodeSDK({ resource: resourceFromAttributes(...) })` with `autoDetectResources: false` | Merged `Resource.default()` automatically (`telemetry.sdk.*` kept) | **Drops `telemetry.sdk.*` and all detectors** | **Drops `telemetry.sdk.*` and all detectors** |
| Any provider or `NodeSDK` with `defaultResource().merge(resourceFromAttributes(...))` | Equivalent to `Resource.default().merge(new Resource(...))` | **Keeps `telemetry.sdk.*` + custom `service.name`** | **Keeps `telemetry.sdk.*` + custom `service.name`** |

## How Resource.merge() Precedence Works Under the Hood

Inspecting `ResourceImpl#merge()` in [`packages/opentelemetry-resources/src/ResourceImpl.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-resources/src/ResourceImpl.ts) shows exactly why merge order matters:

```typescript
public merge(resource: Resource | null): Resource {
  if (resource == null) return this;

  // Order is important
  // Spec states incoming attributes override existing attributes
  const mergedSchemaUrl = mergeSchemaUrl(this, resource);
  const mergedOptions: ResourceOptions | undefined = mergedSchemaUrl
    ? { schemaUrl: mergedSchemaUrl }
    : undefined;

  return ResourceImpl.FromAttributeList(
    [...resource.getRawAttributes(), ...this.getRawAttributes()],
    mergedOptions
  );
}
```

When you call `base.merge(updating)`:

1. `ResourceImpl` builds a new raw attribute list with **`updating`'s entries first**, followed by `base`'s entries.
2. When `resource.attributes` is evaluated, it walks that list from index `0` onward using a **"first non-nullish value wins"** rule (`if (Object.hasOwn(attrs, k))` skip; `if (v == null)` skip).
3. As a result, **`updating` overrides `base` for every overlapping key whose value is neither `null` nor `undefined`**.

```mermaid
flowchart LR
    subgraph P1["1. Bare Custom Resource (Broken)"]
        B1["resourceFromAttributes({ service.name: 'checkout-api' })"] --> R1["Result: service.name='checkout-api' / MISSING telemetry.sdk.*"]
    end

    subgraph P2["2. Reversed Merge Order (Broken)"]
        C2["custom ({ service.name: 'checkout-api', service.version: '2.4.0' })"] --> M2["custom.merge(defaultResource())"]
        D2["defaultResource() ({ service.name: 'unknown_service:node', telemetry.sdk.* })"] --> M2
        M2 --> R2["Result: telemetry.sdk.* kept / CLOBBERED service.name='unknown_service:node'"]
    end

    subgraph P3["3. Correct Merge Order (Safe)"]
        D3["defaultResource() ({ service.name: 'unknown_service:node', telemetry.sdk.* })"] --> M3["defaultResource().merge(custom)"]
        C3["custom ({ service.name: 'checkout-api', service.version: '2.4.0' })"] --> M3
        M3 --> R3["Result: service.name='checkout-api' + service.version='2.4.0' + telemetry.sdk.*"]
    end
```

That diagram highlights why the reversed-order bug (`custom.merge(defaultResource())`) is easy to miss during a quick code review: `service.version` and `deployment.environment.name` are not in `defaultResource()`, so they survive untouched while `service.name` silently flips to `unknown_service:<argv0>`.

### Merge Precedence and `schemaUrl` Rules

`ResourceImpl` also reconciles `schemaUrl` on every `.merge()` call via `mergeSchemaUrl(old, updating)`:

| Expression | `service.name` | `telemetry.sdk.*` | Resulting `schemaUrl` |
| :--- | :--- | :--- | :--- |
| `resourceFromAttributes({ "service.name": "checkout-api" })` | `"checkout-api"` | **Missing** | `undefined` (or custom option) |
| `custom.merge(defaultResource())` | **`"unknown_service:<argv0>"` (clobbered)** | Present | `custom.schemaUrl` |
| `defaultResource().merge(custom)` | `"checkout-api"` | Present | `custom.schemaUrl` (because `defaultResource().schemaUrl` is `undefined`) |
| `emptyResource().merge(custom)` | `"checkout-api"` | **Missing** | `custom.schemaUrl` |
| `resA(schemaUrl: ".../1.40.0").merge(resB(schemaUrl: ".../1.40.0"))` | From `resB` (if set) | Preserved if in `resA` or `resB` | `"https://opentelemetry.io/schemas/1.40.0"` |
| `resA(schemaUrl: ".../1.40.0").merge(resB(schemaUrl: ".../1.37.0"))` | From `resB` (if set) | Preserved if in `resA` or `resB` | **`undefined`** (logs `diag.warn` schema URL conflict) |

One additional `3.x` rule worth noting from the [OpenTelemetry JS 3.x migration guide](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/doc/3.x/migration-guide.md): while spans and log records now support complex `AnyValue` attributes, **resource attributes only accept simple values** (strings, numbers, booleans, and homogeneous arrays of those primitives). Nested objects or mixed arrays passed into `resourceFromAttributes()` are dropped with a `diag.warn` message.

## NodeSDK vs Standalone Providers and Async Detectors

Understanding where `defaultResource()`, custom attributes, environment variables, and async detectors merge is essential when you either use `NodeSDK` or construct standalone providers.

```mermaid
flowchart TD
    Start["Bootstrap Telemetry"] --> Branch{"Using NodeSDK or Standalone Providers?"}

    Branch -->|"NodeSDK (start())"| N1["Step 1: base = configuration.resource ?? defaultResource()"]
    N1 --> N2{"autoDetectResources !== false?"}
    N2 -->|"Yes (default)"| N3["Step 2: base = base.merge(detectResources(detectors)) - envDetector overrides Step 1"]
    N2 -->|"No"| N4["Skip built-in detector merge"]
    N3 --> N5{"configuration.serviceName set?"}
    N4 --> N5
    N5 -->|"Yes"| N6["Step 3: base = base.merge({ service.name: serviceName }) - highest precedence"]
    N5 -->|"No"| N7["Pass final resource to TracerProvider, MeterProvider, and LoggerProvider"]
    N6 --> N7

    Branch -->|"Standalone Providers"| S1["Build sharedResource = defaultResource().merge(detectors).merge(custom).merge(env)"]
    S1 --> S2["Pass sharedResource to TracerProvider, MeterProvider, and LoggerProvider"]
```

Two practical subtleties fall straight out of that pipeline:

1. **Precedence inside `NodeSDK#start()`**: Because `NodeSDK` merges `detectResources(...)` *after* `configuration.resource`, setting `OTEL_SERVICE_NAME` in the environment overrides a `service.name` inside `configuration.resource` when `autoDetectResources` is `true`. Meanwhile, the `serviceName` constructor option is merged *last*, so `new NodeSDK({ serviceName: "hardcoded" })` overrides even `OTEL_SERVICE_NAME`! If you want predictable precedence (for example, code defaults overridden by `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES`), compose the full resource yourself and pass `autoDetectResources: false` to `NodeSDK`.
2. **Async attributes when sharing a `Resource` with app code**: OpenTelemetry deliberately does not provide a global `getResource()` function in `@opentelemetry/api` (as discussed in this [Stack Overflow thread on retrieving resource attributes](https://stackoverflow.com/questions/77991192/how-to-retrieve-resource-attributes-whilst-using-opentelemetry-node-js-sdk)). The standard pattern is to build the `Resource` in a shared module and import it from both your instrumentation entrypoint and application code. However, detectors such as `hostDetector` (which resolves `host.id` asynchronously via `getMachineId()`) and cloud metadata detectors populate Promise-backed attributes.

```mermaid
sequenceDiagram
    participant App as App Startup and Logger
    participant Res as Merged Resource
    participant Det as Async ResourceDetector
    participant Proc as OTel Processor / Metric Reader

    App->>Res: defaultResource().merge(detectResources([hostDetector, cloudDetector])).merge(custom)
    Note over Res: asyncAttributesPending is true (telemetry.sdk.* and service.name are settled)
    App->>Res: Read resource.attributes synchronously (too early)
    Res-->>App: diag.error accessing resource attributes before async attributes settled (async keys omitted)
    Det-->>Res: Promises resolve (host.id and cloud.availability_zone)
    App->>Res: await resource.waitForAsyncAttributes?.()
    Note over Res: asyncAttributesPending is false
    App->>Res: Read resource.attributes
    Res-->>App: Complete attributes (telemetry.sdk.*, service.name, host.id, cloud.*)
    Proc->>Res: Awaits waitForAsyncAttributes() internally before invoking exporter
    Res-->>Proc: Complete attributes passed to OTLP exporter
```

Built-in span/log processors and metric readers (`BatchSpanProcessor`, `SimpleSpanProcessor`, `PeriodicExportingMetricReader`, `BatchLogRecordProcessor`, and `SimpleLogRecordProcessor`) await `waitForAsyncAttributes?.()` before invoking exporters, which is why exported spans still receive `host.id`, while synchronous application code inspecting `resource.attributes` at startup logs `Accessing resource attributes before async attributes settled` and sees `undefined` for async keys. (If you write a custom exporter or bypass built-in processors, see [how to wait for asynchronous resource attributes in a custom JavaScript exporter](https://oneuptime.com/blog/post/2026-11-24-how-to-wait-for-asynchronous-resource-attributes-in-a-custom-javascript-opentelemetry-exporter/view).)

## Diagnostic Decision Tree

If your telemetry backend is missing `telemetry.sdk.*` attributes, showing `unknown_service:*`, or dropping detected cloud/host attributes, trace the failure in order:

```mermaid
flowchart TD
    Start["Inspect exported resource attributes on a span, metric, or log"] --> Q1{"Are telemetry.sdk.name, language, and version present?"}

    Q1 -->|"No"| F1["Custom resource replaced defaultResource()"]
    F1 --> Fix1["Wrap custom resource with defaultResource().merge(customResource)"]

    Q1 -->|"Yes"| Q2{"Does service.name start with unknown_service?"}

    Q2 -->|"Yes"| F2["Either service.name was never set, or merge order is reversed: custom.merge(defaultResource())"]
    F2 --> Fix2["Flip merge order so defaultResource() is the receiver: defaultResource().merge(customResource)"]

    Q2 -->|"No"| Q3{"Is service.name overridden by an unexpected value?"}

    Q3 -->|"Yes"| F3["Check NodeSDK precedence: serviceName overrides OTEL_SERVICE_NAME overrides resource"]
    F3 --> Fix3["Remove hardcoded serviceName option or control merge order explicitly with autoDetectResources: false"]

    Q3 -->|"No"| Q4{"Are host.id or cloud.* missing in app code reads?"}

    Q4 -->|"Yes"| F4["resource.attributes read before async detectors settled (diag.error logged)"]
    F4 --> Fix4["Call await resource.waitForAsyncAttributes?.() before reading resource.attributes"]

    Q4 -->|"No"| OK["Resource metadata is healthy across signals"]
```

You can also inspect what `defaultResource()` and your merged resource resolve to directly from the terminal before touching production:

```bash
node --input-type=module -e "
  import { defaultResource, resourceFromAttributes } from '@opentelemetry/resources';
  const custom = resourceFromAttributes({ 'service.name': 'checkout-api', 'service.version': '2.4.0' });
  console.log('default:', defaultResource().attributes);
  console.log('reversed (BUG):', custom.merge(defaultResource()).attributes);
  console.log('correct:', defaultResource().merge(custom).attributes);
"
```

## Production-Ready Fixes

All code examples below were compiled with `tsc --strict --noEmit` and verified live on Node.js `24.1.0` with OpenTelemetry JS `3.x` (`@opentelemetry/resources@3.1.2`, `@opentelemetry/sdk-trace@3.1.2`, `@opentelemetry/sdk-metrics@3.1.2`, `@opentelemetry/sdk-logs@3.1.2`, `@opentelemetry/sdk-node@0.302.0`, `@opentelemetry/semantic-conventions@1.45.0`). Differences for `2.x` (`v2.12.1`) are called out explicitly below.

### 1. Create a Shared Resource Factory Module

Keep resource construction in one small module so every signal provider and any application logger (see [sharing OpenTelemetry resource metadata with application logs](https://oneuptime.com/blog/post/2026-11-24-how-to-share-opentelemetry-resource-metadata-with-application-logging-without-a-global-getresource-api/view)) consumes the exact same `Resource`. Also remember to keep per-request or high-cardinality values like tenant IDs out of process-wide resources (see [keeping request tenant IDs out of OpenTelemetry resources](https://oneuptime.com/blog/post/2026-12-06-keep-request-tenant-ids-out-of-opentelemetry-resources/view)).

```typescript
// src/telemetry-resource.ts
import type { Attributes } from '@opentelemetry/api';
import {
  defaultResource,
  detectResources,
  envDetector,
  hostDetector,
  osDetector,
  processDetector,
  resourceFromAttributes,
  serviceInstanceIdDetector,
  type Resource,
  type ResourceDetector,
} from '@opentelemetry/resources';
import {
  ATTR_DEPLOYMENT_ENVIRONMENT_NAME,
  ATTR_SERVICE_NAME,
  ATTR_SERVICE_VERSION,
} from '@opentelemetry/semantic-conventions';

export interface AppResourceOptions {
  serviceName: string;
  serviceVersion: string;
  deploymentEnvironment: string;
  extraAttributes?: Attributes;
  detectors?: ResourceDetector[];
  schemaUrl?: string;
}

/**
 * Builds an OpenTelemetry Resource that preserves SDK default attributes
 * (telemetry.sdk.name, telemetry.sdk.language, telemetry.sdk.version)
 * while applying application defaults and allowing OTEL_* env overrides.
 */
export function buildAppResource(options: AppResourceOptions): Resource {
  const detectors = options.detectors ?? [
    serviceInstanceIdDetector,
    processDetector,
    hostDetector,
    osDetector,
  ];

  // Precedence (lowest -> highest):
  // 1. defaultResource()      -> telemetry.sdk.* and unknown_service:* fallback
  // 2. detectResources(...)   -> process.*, host.*, os.*, service.instance.id
  // 3. resourceFromAttributes -> service.name, service.version, deployment.environment.name
  // 4. envDetector            -> OTEL_RESOURCE_ATTRIBUTES and OTEL_SERVICE_NAME overrides
  const baseWithDetectors = defaultResource().merge(
    detectResources({ detectors })
  );

  const appMetadata = resourceFromAttributes(
    {
      [ATTR_SERVICE_NAME]: options.serviceName,
      [ATTR_SERVICE_VERSION]: options.serviceVersion,
      [ATTR_DEPLOYMENT_ENVIRONMENT_NAME]: options.deploymentEnvironment,
      ...options.extraAttributes,
    },
    options.schemaUrl ? { schemaUrl: options.schemaUrl } : undefined
  );

  const envOverrides = detectResources({ detectors: [envDetector] });

  return baseWithDetectors.merge(appMetadata).merge(envOverrides);
}

/**
 * Safely waits for async resource detectors (such as host.id or cloud metadata)
 * before reading resource.attributes in application startup or diagnostic code.
 */
export async function getSettledResourceAttributes(
  resource: Resource
): Promise<Attributes> {
  await resource.waitForAsyncAttributes?.();
  return { ...resource.attributes };
}
```

> Note on `@opentelemetry/semantic-conventions`: `ATTR_DEPLOYMENT_ENVIRONMENT_NAME` is exported directly from `@opentelemetry/semantic-conventions` in `1.45.0`. On older `1.x` releases of `@opentelemetry/semantic-conventions` where it was still incubating, import it from `@opentelemetry/semantic-conventions/incubating` or use the literal `'deployment.environment.name'`.

### 2. Wire into `NodeSDK` and Export OTLP to OneUptime

When passing `appResource` into `NodeSDK`, set `autoDetectResources: false` because `buildAppResource()` already ran the platform and environment detectors in an explicit precedence order. Disabling duplicate detection avoids spawning `hostDetector`'s machine-ID lookup twice and guarantees `NodeSDK` does not silently alter your merge order.

To send traces, metrics, and logs directly to [OneUptime's OpenTelemetry OTLP endpoint](https://oneuptime.com/docs/telemetry/open-telemetry), point the HTTP exporters at `https://oneuptime.com/otlp` (or your self-hosted OneUptime URL) with the `x-oneuptime-token` header:

```typescript
// src/instrumentation-node-sdk.ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-http';
import { OTLPLogExporter } from '@opentelemetry/exporter-logs-otlp-http';
import { BatchSpanProcessor } from '@opentelemetry/sdk-trace';
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';
import { BatchLogRecordProcessor } from '@opentelemetry/sdk-logs';
import { buildAppResource } from './telemetry-resource.ts';

const otlpEndpoint =
  process.env.OTEL_EXPORTER_OTLP_ENDPOINT ?? 'https://oneuptime.com/otlp';
const oneUptimeToken = process.env.ONEUPTIME_INGESTION_TOKEN ?? '';

const headers: Record<string, string> = oneUptimeToken
  ? { 'x-oneuptime-token': oneUptimeToken }
  : {};

export const appResource = buildAppResource({
  serviceName: 'checkout-api',
  serviceVersion: process.env.APP_VERSION ?? '2.4.0',
  deploymentEnvironment: process.env.NODE_ENV ?? 'production',
});

export const sdk = new NodeSDK({
  resource: appResource,
  // Detectors were already executed in buildAppResource() with explicit precedence.
  // Disabling autoDetectResources avoids running host/process/env detectors twice.
  autoDetectResources: false,
  spanProcessors: [
    new BatchSpanProcessor({
      exporter: new OTLPTraceExporter({
        url: `${otlpEndpoint}/v1/traces`,
        headers,
      }),
    }),
  ],
  metricReaders: [
    new PeriodicExportingMetricReader({
      exporter: new OTLPMetricExporter({
        url: `${otlpEndpoint}/v1/metrics`,
        headers,
      }),
      exportIntervalMillis: 30_000,
    }),
  ],
  logRecordProcessors: [
    new BatchLogRecordProcessor({
      exporter: new OTLPLogExporter({
        url: `${otlpEndpoint}/v1/logs`,
        headers,
      }),
    }),
  ],
});
```

Prefer letting `NodeSDK` run its built-in detectors instead of running `detectResources()` yourself? Pass `resource: defaultResource().merge(resourceFromAttributes({ ... }))` and leave `autoDetectResources: true` (the default). Just remember that `OTEL_SERVICE_NAME` / `OTEL_RESOURCE_ATTRIBUTES` will override keys in `configuration.resource`, and `configuration.serviceName` will override everything.

### 3. Wire into Standalone Providers (SDK 3.x, SDK 2.x, and Browser)

If you wire providers manually - in a lightweight Node.js service, an edge worker, or a browser app - pass the same `defaultResource().merge(...)` instance to every signal provider so traces, metrics, and logs report identical service and SDK metadata:

```typescript
// src/instrumentation-standalone.ts (OpenTelemetry JS SDK 3.x)
import { context, logs, metrics, propagation, trace } from '@opentelemetry/api';
import { AsyncLocalStorageContextManager } from '@opentelemetry/context-async-hooks';
import {
  CompositePropagator,
  W3CBaggagePropagator,
  W3CTraceContextPropagator,
} from '@opentelemetry/core';
import { defaultResource, resourceFromAttributes } from '@opentelemetry/resources';
import { BatchSpanProcessor, TracerProvider } from '@opentelemetry/sdk-trace';
import { MeterProvider, PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';
import { BatchLogRecordProcessor, LoggerProvider } from '@opentelemetry/sdk-logs';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-http';
import { OTLPLogExporter } from '@opentelemetry/exporter-logs-otlp-http';
import {
  ATTR_DEPLOYMENT_ENVIRONMENT_NAME,
  ATTR_SERVICE_NAME,
  ATTR_SERVICE_VERSION,
} from '@opentelemetry/semantic-conventions';

export function startStandaloneTelemetry(otlpBaseUrl: string, token: string) {
  const headers = { 'x-oneuptime-token': token };

  // Start from defaultResource() so telemetry.sdk.* survives in every provider.
  const sharedResource = defaultResource().merge(
    resourceFromAttributes({
      [ATTR_SERVICE_NAME]: 'checkout-api',
      [ATTR_SERVICE_VERSION]: '2.4.0',
      [ATTR_DEPLOYMENT_ENVIRONMENT_NAME]: 'production',
    })
  );

  const tracerProvider = new TracerProvider({
    resource: sharedResource,
    spanProcessors: [
      new BatchSpanProcessor({
        exporter: new OTLPTraceExporter({
          url: `${otlpBaseUrl}/v1/traces`,
          headers,
        }),
      }),
    ],
  });
  trace.setGlobalTracerProvider(tracerProvider);

  const meterProvider = new MeterProvider({
    resource: sharedResource,
    readers: [
      new PeriodicExportingMetricReader({
        exporter: new OTLPMetricExporter({
          url: `${otlpBaseUrl}/v1/metrics`,
          headers,
        }),
      }),
    ],
  });
  metrics.setGlobalMeterProvider(meterProvider);

  const loggerProvider = new LoggerProvider({
    resource: sharedResource,
    processors: [
      new BatchLogRecordProcessor({
        exporter: new OTLPLogExporter({
          url: `${otlpBaseUrl}/v1/logs`,
          headers,
        }),
      }),
    ],
  });
  logs.setGlobalLoggerProvider(loggerProvider);

  const contextManager = new AsyncLocalStorageContextManager().enable();
  context.setGlobalContextManager(contextManager);

  propagation.setGlobalPropagator(
    new CompositePropagator({
      propagators: [
        new W3CTraceContextPropagator(),
        new W3CBaggagePropagator(),
      ],
    })
  );

  return {
    resource: sharedResource,
    async shutdown() {
      await Promise.all([
        tracerProvider.shutdown(),
        meterProvider.shutdown(),
        loggerProvider.shutdown(),
      ]);
    },
  };
}
```

**Staying on OpenTelemetry JS `2.x` (`v2.12.1`) or running in the browser?** The `defaultResource().merge(resourceFromAttributes(...))` pattern is identical. Only the trace provider and processor imports/signatures differ between `2.x` and `3.x`:

- **SDK `2.x` Node/Browser**: Import `logs` from `@opentelemetry/api-logs` (it was folded into `@opentelemetry/api` in `1.10.0` / SDK `3.x`). For traces, use either `BasicTracerProvider` from `@opentelemetry/sdk-trace-base` (or `NodeTracerProvider` / `WebTracerProvider`) with positional span exporters (`new BatchSpanProcessor(exporter)` / `new SimpleSpanProcessor(exporter)`), or the unified `@opentelemetry/sdk-trace` package introduced in late `2.x` (such as `v2.12.1`). Note that `@opentelemetry/sdk-logs@0.223.2` already uses options objects for both `new BatchLogRecordProcessor({ exporter })` and `new SimpleLogRecordProcessor({ exporter })`.
- **SDK `3.x` Node/Browser**: `@opentelemetry/sdk-trace-base`, `@opentelemetry/sdk-trace-node`, and `@opentelemetry/sdk-trace-web` were consolidated into `@opentelemetry/sdk-trace` (`TracerProvider`), and span/log processors take `{ exporter }` options objects. In browser bundles, `#platform` conditional exports automatically resolve `defaultResource()` to `telemetry.sdk.language = "webjs"` and `service.name = "unknown_service"`.

## Automated Verification and Wire-Level Proof

Treat `telemetry.sdk.*` preservation as a unit-tested contract so a future refactor cannot silently strip SDK metadata or reverse the merge order. The test suite below uses Node's built-in test runner (`node:test`) and OpenTelemetry's in-memory exporters across all three signals plus `NodeSDK`:

```typescript
// src/resource.test.ts
import test from 'node:test';
import assert from 'node:assert/strict';
import { context, logs, propagation, trace } from '@opentelemetry/api';
import {
  defaultResource,
  resourceFromAttributes,
  type ResourceDetector,
} from '@opentelemetry/resources';
import {
  InMemorySpanExporter,
  SimpleSpanProcessor,
  TracerProvider,
} from '@opentelemetry/sdk-trace';
import {
  AggregationTemporality,
  InMemoryMetricExporter,
  MeterProvider,
  PeriodicExportingMetricReader,
} from '@opentelemetry/sdk-metrics';
import {
  InMemoryLogRecordExporter,
  LoggerProvider,
  SimpleLogRecordProcessor,
} from '@opentelemetry/sdk-logs';
import { NodeSDK } from '@opentelemetry/sdk-node';
import {
  ATTR_DEPLOYMENT_ENVIRONMENT_NAME,
  ATTR_SERVICE_NAME,
  ATTR_SERVICE_VERSION,
  ATTR_TELEMETRY_SDK_LANGUAGE,
  ATTR_TELEMETRY_SDK_NAME,
  ATTR_TELEMETRY_SDK_VERSION,
} from '@opentelemetry/semantic-conventions';
import {
  buildAppResource,
  getSettledResourceAttributes,
} from './telemetry-resource.ts';

function assertTelemetrySdkAttributes(
  attrs: Record<string, unknown>,
  expectedServiceName: string
) {
  assert.equal(attrs[ATTR_SERVICE_NAME], expectedServiceName);
  assert.equal(attrs[ATTR_TELEMETRY_SDK_NAME], 'opentelemetry');
  assert.equal(attrs[ATTR_TELEMETRY_SDK_LANGUAGE], 'nodejs');
  assert.match(String(attrs[ATTR_TELEMETRY_SDK_VERSION]), /^\d+\.\d+\.\d+/);
}

test('bare resourceFromAttributes drops telemetry.sdk.* in providers', async () => {
  const bare = resourceFromAttributes({ [ATTR_SERVICE_NAME]: 'checkout-api' });
  const exporter = new InMemorySpanExporter();
  const provider = new TracerProvider({
    resource: bare,
    spanProcessors: [new SimpleSpanProcessor({ exporter })],
  });

  provider.getTracer('test').startSpan('checkout').end();
  await provider.forceFlush();

  const attrs = exporter.getFinishedSpans()[0].resource.attributes;
  assert.equal(attrs[ATTR_SERVICE_NAME], 'checkout-api');
  assert.equal(attrs[ATTR_TELEMETRY_SDK_NAME], undefined);
  assert.equal(attrs[ATTR_TELEMETRY_SDK_LANGUAGE], undefined);
  assert.equal(attrs[ATTR_TELEMETRY_SDK_VERSION], undefined);

  await provider.shutdown();
});

test('reversed merge custom.merge(defaultResource()) clobbers service.name', () => {
  const custom = resourceFromAttributes({
    [ATTR_SERVICE_NAME]: 'checkout-api',
    [ATTR_SERVICE_VERSION]: '2.4.0',
  });

  const reversed = custom.merge(defaultResource());

  assert.match(String(reversed.attributes[ATTR_SERVICE_NAME]), /^unknown_service/);
  assert.equal(reversed.attributes[ATTR_SERVICE_VERSION], '2.4.0');
  assert.equal(reversed.attributes[ATTR_TELEMETRY_SDK_NAME], 'opentelemetry');
});

test('buildAppResource preserves telemetry.sdk.* across traces, metrics, and logs', async () => {
  const resource = buildAppResource({
    serviceName: 'checkout-api',
    serviceVersion: '2.4.0',
    deploymentEnvironment: 'production',
    detectors: [],
  });

  // 1. Traces
  const spanExporter = new InMemorySpanExporter();
  const tracerProvider = new TracerProvider({
    resource,
    spanProcessors: [new SimpleSpanProcessor({ exporter: spanExporter })],
  });
  tracerProvider.getTracer('checkout').startSpan('charge-card').end();
  await tracerProvider.forceFlush();
  assertTelemetrySdkAttributes(
    spanExporter.getFinishedSpans()[0].resource.attributes,
    'checkout-api'
  );
  assert.equal(
    spanExporter.getFinishedSpans()[0].resource.attributes[ATTR_DEPLOYMENT_ENVIRONMENT_NAME],
    'production'
  );
  await tracerProvider.shutdown();

  // 2. Metrics
  const metricExporter = new InMemoryMetricExporter(AggregationTemporality.CUMULATIVE);
  const meterProvider = new MeterProvider({
    resource,
    readers: [
      new PeriodicExportingMetricReader({
        exporter: metricExporter,
        exportIntervalMillis: 60_000,
      }),
    ],
  });
  meterProvider.getMeter('checkout').createCounter('orders.total').add(1);
  await meterProvider.forceFlush();
  assertTelemetrySdkAttributes(
    metricExporter.getMetrics()[0].resource.attributes,
    'checkout-api'
  );
  await meterProvider.shutdown();

  // 3. Logs
  const logExporter = new InMemoryLogRecordExporter();
  const loggerProvider = new LoggerProvider({
    resource,
    processors: [new SimpleLogRecordProcessor({ exporter: logExporter })],
  });
  loggerProvider.getLogger('checkout').emit({ body: 'payment settled' });
  await loggerProvider.forceFlush();
  assertTelemetrySdkAttributes(
    logExporter.getFinishedLogRecords()[0].resource.attributes,
    'checkout-api'
  );
  await loggerProvider.shutdown();
});

test('NodeSDK preserves telemetry.sdk.* when passed merged resource', async () => {
  const resource = buildAppResource({
    serviceName: 'checkout-api',
    serviceVersion: '2.4.0',
    deploymentEnvironment: 'staging',
    detectors: [],
  });

  const spanExporter = new InMemorySpanExporter();
  const spanProcessor = new SimpleSpanProcessor({ exporter: spanExporter });
  const sdk = new NodeSDK({
    resource,
    autoDetectResources: false,
    spanProcessors: [spanProcessor],
    metricReaders: [],
    logRecordProcessors: [],
  });

  sdk.start();
  trace.getTracer('checkout').startSpan('create-order').end();
  // Read finished spans after forceFlush() and BEFORE shutdown(), because
  // InMemorySpanExporter.shutdown() clears its internal buffer.
  await spanProcessor.forceFlush();

  const attrs = { ...spanExporter.getFinishedSpans()[0].resource.attributes };
  assertTelemetrySdkAttributes(attrs, 'checkout-api');
  assert.equal(attrs[ATTR_DEPLOYMENT_ENVIRONMENT_NAME], 'staging');

  await sdk.shutdown();
  trace.disable();
  logs.disable();
  context.disable();
  propagation.disable();
});

test('getSettledResourceAttributes awaits async detectors before reading attributes', async () => {
  const cloudZoneDetector: ResourceDetector = {
    detect() {
      return {
        attributes: {
          'cloud.availability_zone': new Promise((resolve) =>
            setTimeout(() => resolve('us-east-1a'), 15)
          ),
        },
      };
    },
  };

  const resource = buildAppResource({
    serviceName: 'checkout-api',
    serviceVersion: '2.4.0',
    deploymentEnvironment: 'production',
    detectors: [cloudZoneDetector],
  });

  assert.equal(resource.asyncAttributesPending, true);
  const settled = await getSettledResourceAttributes(resource);
  assert.equal(resource.asyncAttributesPending, false);
  assert.equal(settled['cloud.availability_zone'], 'us-east-1a');
  assertTelemetrySdkAttributes(settled, 'checkout-api');
});
```

Run strict type checking and the test suite (with `"type": "module"` in `package.json` and `"allowImportingTsExtensions": true` in `tsconfig.json` for Node 24 native TypeScript execution):

```bash
npx tsc --strict --noEmit && node --test src/resource.test.ts
```

Verified output:

```text
✔ bare resourceFromAttributes drops telemetry.sdk.* in providers (3.125666ms)
✔ reversed merge custom.merge(defaultResource()) clobbers service.name (0.279791ms)
✔ buildAppResource preserves telemetry.sdk.* across traces, metrics, and logs (5.776791ms)
✔ NodeSDK preserves telemetry.sdk.* when passed merged resource (2.287958ms)
✔ getSettledResourceAttributes awaits async detectors before reading attributes (16.512291ms)
ℹ tests 5
ℹ suites 0
ℹ pass 5
ℹ fail 0
```

### Confirming the OTLP/HTTP Wire Payload

When exporting a span built with `defaultResource().merge(custom)` through `@opentelemetry/exporter-trace-otlp-http` (configured with `x-oneuptime-token` for OneUptime's `/otlp/v1/traces` endpoint), the serialized `resourceSpans[0].resource.attributes` payload on the wire contains both your custom service attributes and the preserved `telemetry.sdk.*` fields:

```json
[
  {
    "key": "service.name",
    "value": {
      "stringValue": "checkout-api"
    }
  },
  {
    "key": "service.version",
    "value": {
      "stringValue": "2.4.0"
    }
  },
  {
    "key": "deployment.environment.name",
    "value": {
      "stringValue": "production"
    }
  },
  {
    "key": "telemetry.sdk.language",
    "value": {
      "stringValue": "nodejs"
    }
  },
  {
    "key": "telemetry.sdk.name",
    "value": {
      "stringValue": "opentelemetry"
    }
  },
  {
    "key": "telemetry.sdk.version",
    "value": {
      "stringValue": "3.1.2"
    }
  }
]
```

Once deployed, open any ingested trace, metric series, or log record in OneUptime and inspect its Resource Attributes panel to verify `service.name`, `deployment.environment.name`, `telemetry.sdk.name`, `telemetry.sdk.language`, and `telemetry.sdk.version` all appear together.

## Summary

- In OpenTelemetry JS `2.x` and `3.x`, `TracerProvider`, `MeterProvider`, `LoggerProvider`, and `NodeSDK` all use `configuration.resource ?? defaultResource()`. Passing a bare `resourceFromAttributes(...)` drops `telemetry.sdk.name`, `telemetry.sdk.language`, and `telemetry.sdk.version`, even when `NodeSDK` has `autoDetectResources: true`.
- Always call `defaultResource().merge(customResource)` - never `customResource.merge(defaultResource())`. In `a.merge(b)`, `b` overrides `a`, so putting `defaultResource()` on the right overwrites your `service.name` with `unknown_service:<process.argv0>`.
- Keep `schemaUrl` aligned when chaining multiple `.merge()` calls; `defaultResource()` has no `schemaUrl`, so merging a single schema-tagged resource onto it preserves that URL, whereas merging two different non-empty schema URLs clears `schemaUrl` to `undefined` with a warning.
- If your application reads `resource.attributes` directly (for structured logging or startup diagnostics), call `await resource.waitForAsyncAttributes?.()` first so async detectors like `hostDetector` (`host.id`) settle cleanly.

### Related Reading

- [Migrate to resourceFromAttributes in OpenTelemetry JavaScript 2.x](https://oneuptime.com/blog/post/2026-11-24-how-to-migrate-javascript-resource-construction-to-resourcefromattributes-in-opentelemetry-2-x/view)
- [Share OpenTelemetry Resource Metadata with Application Logs](https://oneuptime.com/blog/post/2026-11-24-how-to-share-opentelemetry-resource-metadata-with-application-logging-without-a-global-getresource-api/view)
- [Wait for Async Resource Attributes in JavaScript OTel Exporters](https://oneuptime.com/blog/post/2026-11-24-how-to-wait-for-asynchronous-resource-attributes-in-a-custom-javascript-opentelemetry-exporter/view)
- [How to Keep Request Tenant IDs Out of Process-Wide OpenTelemetry Resources](https://oneuptime.com/blog/post/2026-12-06-keep-request-tenant-ids-out-of-opentelemetry-resources/view)
- [How to Keep W3C Trace Headers When Adding a Baggage Propagator in JavaScript](https://oneuptime.com/blog/post/2026-12-04-keep-w3c-trace-headers-adding-baggage-propagator-javascript/view)
