# Make JavaScript OTel Resource Detector Merge Order Deterministic

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, JavaScript, Node.js, TypeScript, Observability

Description: Pin OpenTelemetry JavaScript resource detector precedence, bound async IMDS timeouts, and stop SDK upgrades from flipping host.name or service.name.

You upgrade `@opentelemetry/sdk-node` and `@opentelemetry/resources`, deploy to staging, and nothing throws. Ten minutes later, your dashboards split in two: `host.name` suddenly switches from the container hostname to the value in `OTEL_RESOURCE_ATTRIBUTES` (or the reverse), `service.instance.id` starts appearing with random UUIDs, or your early startup spans carry a different `host.name` than spans exported fifty milliseconds later.

Nothing in your application code changed. What changed was **resource detector merge precedence** inside OpenTelemetry JavaScript: which detectors run by default, where `envDetector` sits in the array, how `Resource.merge()` orders synchronous versus asynchronous attributes, and how `NodeSDK.start()` layers `configuration.resource`, `detectResources()`, and `configuration.serviceName`.

This guide breaks down the exact upstream mechanics across `opentelemetry-js` `1.x`, `2.x`, and `3.x`, shows how to audit shadowed attributes in seconds, and gives you a drop-in TypeScript module plus `node --test` contract tests that lock your precedence order permanently across future SDK upgrades.

## Why Resource Attributes Flip After an SDK Upgrade

Three separate upstream changes across `opentelemetry-js` `1.x`, `2.x`, and `3.x` alter which detector wins on conflicting keys:

1. **The `Resource` merge engine was rewritten in `2.0.0`** ([PR #5350](https://github.com/open-telemetry/opentelemetry-js/pull/5350), documented in the [upgrade-to-2.x guide](https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/upgrade-to-2.x.md)). Sync and async detectors (`Detector` / `DetectorSync`) were unified into a single `ResourceDetector` interface, and `ResourceImpl` replaced separate `_syncAttributes` / `_asyncAttributesPromise` bags with a single ordered `_rawAttributes` list so array position, not promise settlement timing, controls precedence.
2. **`getResourceDetectorsFromEnv()` moved `envDetector` from first to last in `@opentelemetry/sdk-node@0.212.0`** ([PR #6345](https://github.com/open-telemetry/opentelemetry-js/pull/6345)). Services using `OTEL_NODE_RESOURCE_DETECTORS=all` flipped from letting `hostDetector` and `serviceInstanceIdDetector` overwrite `OTEL_RESOURCE_ATTRIBUTES` to letting `OTEL_RESOURCE_ATTRIBUTES` win.
3. **`NodeSDK`'s default constructor array moved `envDetector` from first to last in `@opentelemetry/sdk-node@0.301.0`** ([PR #6999](https://github.com/open-telemetry/opentelemetry-js/pull/6999)). Services that relied on bare `new NodeSDK()` flipped from `[envDetector, processDetector, hostDetector]` to `[serviceInstanceIdDetector, processDetector, hostDetector, osDetector, envDetector]`.

### Default Detector Order Across `opentelemetry-js` Versions

| `@opentelemetry/sdk-node` Version | `NodeSDK` Default (`OTEL_NODE_RESOURCE_DETECTORS` unset) | `OTEL_NODE_RESOURCE_DETECTORS=all` (`utils.ts`) | Winner on `host.name` Conflict (`OTEL_RESOURCE_ATTRIBUTES` vs `hostDetector`) |
| --- | --- | --- | --- |
| `0.57.0` (`1.x` line) | `[env, process, host]` | `[env, host, os, serviceinstance, process]` | `hostDetector` wins (overwrites env) |
| `0.200.0` - `0.211.0` (`2.x`) | `[env, process, host]` | `[env, host, os, serviceinstance, process]` | `hostDetector` wins (overwrites env) |
| `0.212.0` - `0.223.2` (`2.x`) | `[env, process, host]` | `[host, os, serviceinstance, process, env]` | `hostDetector` if unset; `envDetector` if `=all` |
| `0.300.0` (`3.0.0`) | `[env, process, host]` | `[host, os, serviceinstance, process, env]` | `hostDetector` if unset; `envDetector` if `=all` |
| `0.301.0` - `0.302.0` (`3.x`) | `[serviceinstance, process, host, os, env]` | `[host, os, serviceinstance, process, env]` | `envDetector` wins in both paths |

Look at row 3 (`0.212.0` - `0.223.2`) and row 5 (`0.301.0` - `0.302.0`): between `0.212.0` and `0.300.0`, merely setting or removing `OTEL_NODE_RESOURCE_DETECTORS=all` flipped whether `OTEL_RESOURCE_ATTRIBUTES` could override `host.name` or `service.instance.id`. Then upgrading from `0.300.0` to `0.301.0` or `0.302.0` flipped the default constructor as well, and added `serviceInstanceIdDetector` and `osDetector` even when you did not ask for them.

```mermaid
flowchart TD
    Upgrade["SDK Upgrade Path"] --> OldSDK["sdk-node 0.223.2 / 0.300.0 Default Constructor"]
    Upgrade --> NewSDK["sdk-node 0.301.0 / 0.302.0 Default Constructor"]

    OldSDK --> OldList["detectors: envDetector, processDetector, hostDetector"]
    OldList --> OldFold["Fold Left-to-Right: hostDetector Merged Last"]
    OldFold --> OldResult["hostDetector Overwrites OTEL_RESOURCE_ATTRIBUTES host.name"]

    NewSDK --> NewList["detectors: serviceInstanceId, process, host, os, envDetector"]
    NewList --> NewFold["Fold Left-to-Right: envDetector Merged Last"]
    NewFold --> NewResult["OTEL_RESOURCE_ATTRIBUTES Overwrites hostDetector host.name"]
```

You can verify both defaults directly in upstream source:

- [`experimental/v0.223.2` `sdk.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.223.2/experimental/packages/opentelemetry-sdk-node/src/sdk.ts) vs [`experimental/v0.302.0` `sdk.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.302.0/experimental/packages/opentelemetry-sdk-node/src/sdk.ts)
- [`experimental/v0.211.0` `utils.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.211.0/experimental/packages/opentelemetry-sdk-node/src/utils.ts) vs [`experimental/v0.212.0` `utils.ts`](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.212.0/experimental/packages/opentelemetry-sdk-node/src/utils.ts)

## Under the Hood: How `detectResources()` and `Resource.merge()` Actually Work

To make merge order completely deterministic, you need to understand four concrete implementation details inside `@opentelemetry/resources` and `@opentelemetry/sdk-node`.

### 1. The Last Detector in the Array Always Wins

In [`detect-resources.ts` (`v3.1.2`)](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-resources/src/detect-resources.ts) - identical in [`v2.12.1`](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/opentelemetry-resources/src/detect-resources.ts) and matching the fold direction in [`v1.30.1`](https://github.com/open-telemetry/opentelemetry-js/blob/v1.30.1/packages/opentelemetry-resources/src/detect-resources.ts) - `detectResources()` folds detectors left-to-right with `Array.prototype.reduce`:

```ts
return resources.reduce(
  (acc, resource) => acc.merge(resource),
  emptyResource()
);
```

Per the [OpenTelemetry Resource SDK Merge specification](https://opentelemetry.io/docs/specs/otel/resource/sdk/#merge), when `old.merge(updating)` runs, the `updating` resource takes precedence over `old`. In [`ResourceImpl.ts` (`v3.1.2`)](https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.2/packages/opentelemetry-resources/src/ResourceImpl.ts), `merge()` implements that rule by **prepending** the incoming resource's raw attribute list in front of `this`:

```ts
return ResourceImpl.FromAttributeList(
  [...resource.getRawAttributes(), ...this.getRawAttributes()],
  mergedOptions
);
```

Then, when `.attributes` is read, `ResourceImpl` scans `_rawAttributes` from index `0` onward and keeps the **first** non-null, settled value for each key:

```mermaid
flowchart LR
    D0["Index 0: Infra Detector (Lowest)"] --> Fold["detectResources() reduce(acc.merge(r))"]
    D1["Index 1: Host Detector"] --> Fold
    D2["Index 2: Process Detector"] --> Fold
    D3["Index 3: Env Detector (Highest)"] --> Fold

    Fold --> Raw["_rawAttributes List Order: D3, D2, D1, D0"]
    Raw --> Getter["resource.attributes Scans Front-to-Back"]
    Getter --> Winner["First Non-Null Settled Entry Per Key Wins (D3)"]
```

This is the single most important invariant to remember: **index `0` is lowest priority, and the last element in `detectors` (or the final `.merge(layer)` call) is highest priority.**

### 2. Async Resolution Order vs Array Index Order (and the Early-Read Trap)

Asynchronous resource detection has a long history in `opentelemetry-js` going back to [issue #1533](https://github.com/open-telemetry/opentelemetry-js/issues/1533), because cloud detectors (EC2 IMDS, GCP metadata server) and `hostDetector`'s machine ID lookup (`host.id`) cannot run synchronously in JavaScript without blocking the event loop.

In `@opentelemetry/resources@2.x` and `3.x`, every detector returns a plain `{ attributes }` object synchronously, where individual attribute values may be `Promise` instances. When `waitForAsyncAttributes()` runs in `ResourceImpl.ts`, it replaces each Promise **in place at its existing index** in `_rawAttributes`:

```ts
for (let i = 0; i < this._rawAttributes.length; i++) {
  const [k, v] = this._rawAttributes[i];
  this._rawAttributes[i] = [k, isPromiseLike(v) ? await v : v];
}
this._asyncAttributesPending = false;
```

That creates two critical behaviors that you must understand:

1. **After `waitForAsyncAttributes()`, array index order ALWAYS wins over wall-clock timing.** Even if a low-priority detector resolves in `5ms` and a high-priority detector resolves in `80ms` (or vice versa), the high-priority detector still occupies an earlier slot in `_rawAttributes` and wins.
2. **Before `waitForAsyncAttributes()` finishes, synchronous lower-priority values leak through.** Look at what `ResourceImpl.attributes` does while `_asyncAttributesPending === true`: if index `0` (high-priority async `host.name`) is still a `Promise`, the loop hits `if (isPromiseLike(v)) continue;` and **skips it**, falling straight through to index `1` (low-priority sync `host.name`)! Because `_memoizedAttributes` is only cached once `_asyncAttributesPending === false`, early reads get the wrong lower-priority value while later reads after settlement get the higher-priority value.

```mermaid
sequenceDiagram
    participant App as App / Startup Code
    participant Res as Merged Resource (_rawAttributes)
    participant Low as Detector 0 (Sync or 5ms)
    participant High as Detector 1 (Async 80ms)

    App->>Res: detectResources([Low, High])
    Note over Res: _rawAttributes = [High (Promise), Low (Sync/5ms)]

    App->>Res: Read resource.attributes at t=0ms (UNSAFE)
    Res-->>App: Skips pending High Promise -> leaks Low value!

    Low-->>Res: Settles at t=5ms
    App->>Res: await resource.waitForAsyncAttributes()
    High-->>Res: Settles at t=80ms
    Note over Res: _rawAttributes = [High (Settled), Low (Settled)]
    Note over Res: _asyncAttributesPending = false

    App->>Res: Read resource.attributes at t=80ms (SAFE)
    Res-->>App: Returns High value deterministically
```

Built-in processors (`BatchSpanProcessor`, `SimpleSpanProcessor`, `PeriodicExportingMetricReader`, `BatchLogRecordProcessor`) await `waitForAsyncAttributes?.()` before invoking exporters. However, any application startup logger, health endpoint, or [custom JavaScript exporter](https://oneuptime.com/blog/post/2026-11-24-how-to-wait-for-asynchronous-resource-attributes-in-a-custom-javascript-opentelemetry-exporter/view) that inspects `resource.attributes` synchronously before settlement will hit that leak.

Even worse, look at the `for` loop inside `waitForAsyncAttributes()` above: it awaits each Promise **sequentially** and never flips `_asyncAttributesPending` to `false` until **every** Promise settles. If a cloud IMDS endpoint is blackholed on a local laptop or air-gapped node and a detector returns a Promise that hangs for 30 seconds (or forever), simply racing `Promise.race([resource.waitForAsyncAttributes(), timeout])` unblocks your startup code **without** settling `_rawAttributes` - leaving `_asyncAttributesPending = true` so `BatchSpanProcessor` stalls on export. Bounding each detector's Promises at the detector boundary solves both startup and export stalls at once.

### 3. Edge Cases: `undefined`, Rejections, Throws, Empty Strings, and Malformed Env Vars

Testing `@opentelemetry/resources@3.1.2` live reveals several edge cases that frequently surprise teams during incident triage:

| Higher-Priority Detector Outcome | Lower-Priority Value | Final Merged Attribute Value | Why It Happens in `ResourceImpl.ts` / `detect-resources.ts` |
| --- | --- | --- | --- |
| Sync string `'ops-override'` | `'host-default'` | `'ops-override'` | First settled non-null entry in `_rawAttributes` wins |
| Slow async (`80ms`) `'high'` | Fast async (`5ms`) `'low'` | `'high'` | `waitForAsyncAttributes()` preserves `_rawAttributes` index order |
| Pending async (read BEFORE `waitForAsyncAttributes()`) | Sync `'low-fallback'` | `'low-fallback'` (bug!) | Unsettled `Promise` is skipped with `continue` and falls through |
| `undefined` (sync or resolved Promise) | `'base'` | `'base'` | `v == null` falls through to next entry in `_rawAttributes` |
| Rejected Promise (`Promise.reject(...)`) | `'base'` | `'base'` | `guardedRawAttributes()` catches rejection, maps to `undefined`, logs at `debug` |
| Sync `throw new Error(...)` in `detect()` | `'base'` | `'base'` | `detectResources()` catches and substitutes `emptyResource()` |
| Empty string `""` (including `OTEL_RESOURCE_ATTRIBUTES="host.name="`) | `'base'` | `""` (empty string!) | `""` is a valid simple attribute; OTel spec says empty updating value overrides old |
| Malformed `OTEL_RESOURCE_ATTRIBUTES` (for example unencoded `=`) | `'host-default'` | `'host-default'` | `ResourceAttributesEnvDetector` discards the **entire** env var on any parse error |

Two rows in that table deserve special attention:

- **Empty strings overwrite lower layers.** Setting `OTEL_RESOURCE_ATTRIBUTES="host.name=,cloud.region=us-east-1"` in a Helm chart when an env var template expands to empty will **wipe out** `hostDetector`'s `host.name` and replace it with `""`.
- **One malformed pair wipes out the entire `OTEL_RESOURCE_ATTRIBUTES` variable.** If a value contains an unencoded `=` or `,`, `ResourceAttributesEnvDetector` catches the error at `diag.debug` and drops every key in `OTEL_RESOURCE_ATTRIBUTES`, silently letting `hostDetector` take back `host.name`. See our guide on [percent-encoding commas and equals signs in `OTEL_RESOURCE_ATTRIBUTES`](https://oneuptime.com/blog/post/2026-11-24-how-to-percent-encode-commas-and-equals-signs-in-otel-resource-attributes/view) if you inject URLs or connection tags via environment variables.

### 4. `NodeSDK.start()` Overwrites Your `configuration.resource` by Default

Look closely at what [`NodeSDK.start()` (`experimental/v0.302.0`)](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.302.0/experimental/packages/opentelemetry-sdk-node/src/sdk.ts) does in three consecutive steps:

```ts
// Step 1 (in constructor):
this._resource = configuration.resource ?? defaultResource();

// Step 2 (in start(), when autoDetectResources is true - the default):
this._resource = this._resource.merge(detectResources({ detectors: this._resourceDetectors }));

// Step 3 (in start(), when configuration.serviceName is provided):
this._resource = this._resource.merge(
  resourceFromAttributes({ [ATTR_SERVICE_NAME]: this._serviceName })
);
```

This creates three common traps:

1. **Passing `resource` without `autoDetectResources: false`** puts your custom `resource` at the **bottom** of the stack. `detectResources()` runs on top of it, so `hostDetector` silently overwrites any `host.name` you passed in `configuration.resource`.
2. **Passing `resource: resourceFromAttributes(...)` skips `defaultResource()`**, dropping `telemetry.sdk.name`, `telemetry.sdk.language`, and `telemetry.sdk.version` unless you merge from `defaultResource()` yourself (covered in detail in [preserving `telemetry.sdk` attributes in custom JavaScript OTel resources](https://oneuptime.com/blog/post/2026-12-07-preserve-telemetry-sdk-attributes-custom-js-otel-resource/view)).
3. **Passing `serviceName: 'checkout-api'` directly on `new NodeSDK({ serviceName })`** merges **last**, after `envDetector`, which silently overrides `OTEL_SERVICE_NAME` set by platform operators in Kubernetes or Docker.

Note also that in `@opentelemetry/resources@3.x`, `envDetector` is deprecated in favor of two explicit detectors - `resourceAttributesEnvDetector` (reads `OTEL_RESOURCE_ATTRIBUTES`) and `serviceNameEnvDetector` (reads `OTEL_SERVICE_NAME`). Placing `serviceNameEnvDetector` after `resourceAttributesEnvDetector` ensures `OTEL_SERVICE_NAME` always overrides `service.name` inside `OTEL_RESOURCE_ATTRIBUTES`, matching the OpenTelemetry specification (and matching what the newer `startNodeSdk()` helper in `@opentelemetry/sdk-node@0.302.0` enforces internally).

## Diagnostic Workflow: Pinpoint Why an Attribute Changed

Before editing code, walk through this decision tree to confirm which mechanism caused the attribute flip in your service:

```mermaid
flowchart TD
    Start["Unexpected Resource Attribute After Upgrade"] --> Q1["Did attribute change between startup spans and later spans?"]
    Q1 -->|Yes| Cause1["Early read before waitForAsyncAttributes() settled"]
    Q1 -->|No| Q2["Did OTEL_RESOURCE_ATTRIBUTES stop working or suddenly start winning?"]
    Q2 -->|Yes| Q3["Check OTEL_LOG_LEVEL=debug for parse error in EnvDetector"]
    Q3 -->|Parse error logged| Cause2["Malformed OTEL_RESOURCE_ATTRIBUTES dropped entire env var"]
    Q3 -->|No parse error| Cause3["sdk-node upgrade flipped envDetector from index 0 to last"]
    Q2 -->|No| Q4["Is service.name ignoring OTEL_SERVICE_NAME?"]
    Q4 -->|Yes| Cause4["NodeSDK({ serviceName }) option runs after envDetector"]
    Q4 -->|No| Q5["Is attribute an empty string instead of detected host/cloud value?"]
    Q5 -->|Yes| Cause5["Higher-priority layer emitted empty string value"]
    Q5 -->|No| Cause6["NodeSDK autoDetectResources=true overwrote configuration.resource"]
```

### Step 1: Turn On Debug Diagnostics Locally

Enable `OTEL_LOG_LEVEL=debug` for a single startup run to expose swallowed detector errors, rejected async promises, and `OTEL_RESOURCE_ATTRIBUTES` parse failures:

```bash
OTEL_LOG_LEVEL=debug \
OTEL_RESOURCE_ATTRIBUTES="host.name=ops-override,deployment.environment.name=staging" \
OTEL_SERVICE_NAME="checkout-staging" \
node dist/index.js
```

Look specifically for:
- `ResourceAttributesEnvDetector failed:` or `EnvDetector failed:` (malformed `OTEL_RESOURCE_ATTRIBUTES` dropped everything)
- `Accessing resource attributes before async attributes settled` (something read `resource.attributes` before `waitForAsyncAttributes()`)
- `promise rejection for resource attribute:` (an async detector failed and fell through; see [investigating resource detector rejections after upgrading to OpenTelemetry JavaScript 2.0](https://oneuptime.com/blog/post/2026-11-24-how-to-investigate-unhandled-resource-detector-rejections-after-upgrading-to-opentelemetry-javascript-2-0/view))

### Step 2: Audit the Raw Precedence Stack with `resource.getRawAttributes()`

Because `@opentelemetry/resources@2.x` and `3.x` expose `resource.getRawAttributes()`, you can print every key where two layers collided and see the exact winner versus every shadowed value. We include an `auditResourcePrecedence()` helper in the module below that inspects `getRawAttributes()` directly - no guessing required.

## The Fix: A Deterministic, Upgrade-Proof Resource Builder

Stop relying on `NodeSDK`'s built-in detector array. Instead, centralize resource assembly in a single module with a **documented 5-layer precedence stack**, disable `NodeSDK`'s `autoDetectResources`, omit `NodeSDK`'s `serviceName` override, and lock the behavior with contract tests.

### Recommended 5-Layer Precedence Stack

| Priority (Lowest to Highest) | Layer | Source / Detectors | Typical Attributes |
| --- | --- | --- | --- |
| 1 (Lowest) | SDK Defaults | `defaultResource()` | `telemetry.sdk.name`, `telemetry.sdk.language`, `telemetry.sdk.version`, fallback `service.name` |
| 2 | Infrastructure / Cloud / K8s | `infraDetectors` (AWS, GCP, Azure, K8s, container detectors) | `cloud.provider`, `cloud.region`, `k8s.cluster.name`, `k8s.pod.name`, `container.id` |
| 3 | Runtime / Host / OS / Process | `serviceInstanceIdDetector`, `osDetector`, `hostDetector`, `processDetector` | `service.instance.id`, `os.type`, `host.name`, `host.id`, `process.pid` |
| 4 | Application Code Metadata | `resourceFromAttributes(appAttributes)` | Code defaults for `service.name`, `service.version`, `deployment.environment.name` |
| 5 (Highest) | Ops Environment Overrides | `resourceAttributesEnvDetector`, then `serviceNameEnvDetector` | `OTEL_RESOURCE_ATTRIBUTES`, then `OTEL_SERVICE_NAME` |

If your platform intentionally prefers a cloud detector's `host.name` (such as an EC2 private DNS name) over `os.hostname()` from `hostDetector`, place that cloud detector after `hostDetector` inside `runtimeDetectors` and assert that choice in your contract test. The invariant is that **your code owns the order explicitly**, never an SDK minor update.

Also remember that resource attributes belong strictly to process-wide entity identity - never merge per-request data such as tenant IDs into the resource (see [keeping request tenant IDs out of OpenTelemetry resources](https://oneuptime.com/blog/post/2026-12-06-keep-request-tenant-ids-out-of-opentelemetry-resources/view)).

### Step 1: Create `src/resource.ts` with Bounded Timeouts and Explicit Layering

The module below compiles cleanly under TypeScript `strict: true` (`skipLibCheck: false`) against `@opentelemetry/resources@3.1.2`. If your service is still on `@opentelemetry/resources@2.x`, pass `envDetectors: [envDetector]` until you upgrade to `3.x`.

```ts
import { diag } from '@opentelemetry/api';
import type { AnyValue, Attributes } from '@opentelemetry/api';
import {
  defaultResource,
  detectResources,
  hostDetector,
  osDetector,
  processDetector,
  resourceAttributesEnvDetector,
  resourceFromAttributes,
  serviceInstanceIdDetector,
  serviceNameEnvDetector,
} from '@opentelemetry/resources';
import type {
  DetectedResource,
  DetectedResourceAttributes,
  Resource,
  ResourceDetectionConfig,
  ResourceDetector,
} from '@opentelemetry/resources';

export interface DeterministicResourceOptions {
  /**
   * Lowest-priority detectors above defaultResource(): cloud IMDS, Kubernetes,
   * or container metadata detectors. Later items in this array win over earlier ones.
   */
  infraDetectors?: ResourceDetector[];
  /**
   * Runtime/host detectors. Defaults to serviceInstanceId, os, host, and process
   * in explicit order so SDK upgrades never alter precedence.
   */
  runtimeDetectors?: ResourceDetector[];
  /**
   * Static application metadata from build or package configuration
   * (e.g., service.name, service.version, deployment.environment.name).
   */
  appAttributes?: Attributes;
  /**
   * Highest-priority operator overrides from environment variables.
   * Defaults to OTEL_RESOURCE_ATTRIBUTES followed by OTEL_SERVICE_NAME
   * (so OTEL_SERVICE_NAME wins over service.name in OTEL_RESOURCE_ATTRIBUTES).
   */
  envDetectors?: ResourceDetector[];
  /**
   * Per-attribute timeout (ms) applied to async detector promises so an
   * unreachable metadata endpoint never stalls startup or exports.
   */
  detectorTimeoutMs?: number;
}

export interface PrecedenceCollision {
  key: string;
  winner: AnyValue | undefined;
  shadowed: Array<AnyValue | undefined>;
}

function isPromiseLike(value: unknown): value is PromiseLike<AnyValue | undefined> {
  return (
    value !== null &&
    typeof value === 'object' &&
    'then' in value &&
    typeof (value as { then?: unknown }).then === 'function'
  );
}

/**
 * Wraps a ResourceDetector so every Promise-valued attribute settles within
 * timeoutMs (falling back to undefined on timeout or rejection). This prevents
 * a stalled IMDS call from leaving asyncAttributesPending=true forever.
 */
export function withDetectorTimeout(
  detector: ResourceDetector,
  timeoutMs: number
): ResourceDetector {
  return {
    detect(config?: ResourceDetectionConfig): DetectedResource {
      const detected = detector.detect(config);
      if (!detected.attributes) {
        return detected;
      }

      const boundedAttributes: DetectedResourceAttributes = {};
      for (const [key, value] of Object.entries(detected.attributes)) {
        if (!isPromiseLike(value)) {
          boundedAttributes[key] = value;
          continue;
        }

        boundedAttributes[key] = new Promise<AnyValue | undefined>(resolve => {
          let settled = false;
          const timer = setTimeout(() => {
            if (settled) return;
            settled = true;
            diag.warn(
              `Resource attribute "${key}" timed out after ${timeoutMs}ms; falling back to lower-priority layers.`
            );
            resolve(undefined);
          }, timeoutMs);

          Promise.resolve(value).then(
            resolved => {
              if (settled) return;
              settled = true;
              clearTimeout(timer);
              resolve(resolved);
            },
            err => {
              if (settled) return;
              settled = true;
              clearTimeout(timer);
              diag.debug(
                `Resource attribute "${key}" rejected: ${err instanceof Error ? err.message : String(err)}`
              );
              resolve(undefined);
            }
          );
        });
      }

      return { ...detected, attributes: boundedAttributes };
    },
  };
}

/**
 * Builds a fully settled Resource using a fixed, upgrade-proof 5-layer stack
 * from lowest to highest precedence:
 *   1. defaultResource()                 (telemetry.sdk.* + fallback service.name)
 *   2. infraDetectors                    (cloud / Kubernetes / container metadata)
 *   3. runtimeDetectors                  (service.instance.id, os, host, process)
 *   4. appAttributes                     (code-defined service metadata)
 *   5. envDetectors                      (OTEL_RESOURCE_ATTRIBUTES, OTEL_SERVICE_NAME)
 */
export async function buildDeterministicResource(
  options: DeterministicResourceOptions = {}
): Promise<Resource> {
  const timeoutMs = options.detectorTimeoutMs ?? 1500;

  const infraDetectors = (options.infraDetectors ?? []).map(detector =>
    withDetectorTimeout(detector, timeoutMs)
  );

  const runtimeDetectors = (
    options.runtimeDetectors ?? [
      serviceInstanceIdDetector,
      osDetector,
      hostDetector,
      processDetector,
    ]
  ).map(detector => withDetectorTimeout(detector, timeoutMs));

  // On @opentelemetry/resources@2.x, pass envDetectors: [envDetector] instead.
  const envDetectors = (
    options.envDetectors ?? [
      resourceAttributesEnvDetector,
      serviceNameEnvDetector,
    ]
  ).map(detector => withDetectorTimeout(detector, timeoutMs));

  const layers: Resource[] = [
    defaultResource(),
    detectResources({ detectors: infraDetectors }),
    detectResources({ detectors: runtimeDetectors }),
    resourceFromAttributes(options.appAttributes ?? {}),
    detectResources({ detectors: envDetectors }),
  ];

  // Resource.merge(other) gives `other` higher precedence, so folding left-to-right
  // guarantees each subsequent layer overrides the layers before it.
  const merged = layers.reduce((acc, layer) => acc.merge(layer));

  // Settle all async attributes before passing the Resource to NodeSDK or providers
  // so no early span can observe a lower-priority sync fallback.
  if (merged.waitForAsyncAttributes) {
    await merged.waitForAsyncAttributes();
  }

  return merged;
}

/**
 * Inspects a settled Resource's raw attribute stack (highest precedence first)
 * and returns every key that was emitted by more than one layer.
 */
export function auditResourcePrecedence(
  resource: Resource
): PrecedenceCollision[] {
  const seen = new Map<string, Array<AnyValue | undefined>>();
  for (const [key, rawValue] of resource.getRawAttributes()) {
    const value = isPromiseLike(rawValue) ? undefined : rawValue;
    const list = seen.get(key) ?? [];
    list.push(value);
    seen.set(key, list);
  }

  const collisions: PrecedenceCollision[] = [];
  for (const [key, values] of seen.entries()) {
    const definedValues = values.filter(v => v != null);
    if (definedValues.length > 1) {
      collisions.push({
        key,
        winner: definedValues[0],
        shadowed: definedValues.slice(1),
      });
    }
  }

  return collisions;
}
```

### Step 2: Wire `NodeSDK` with `autoDetectResources: false` and Export to OneUptime

Now pass that settled `Resource` into `NodeSDK` with `autoDetectResources: false` and **without** setting `serviceName` on `NodeSDK`. That ensures `NodeSDK.start()` never runs a second pass of default detectors on top of your resource and never clobbers `OTEL_SERVICE_NAME`.

Below is a complete `src/sdk.ts` for `@opentelemetry/sdk-node@0.302.0`, `@opentelemetry/sdk-trace@3.1.2`, `@opentelemetry/sdk-metrics@3.1.2`, and `@opentelemetry/sdk-logs@3.1.2` sending traces, metrics, and logs over OTLP/HTTP to [OneUptime's OpenTelemetry endpoint](https://oneuptime.com/docs/en/telemetry/open-telemetry) (`https://oneuptime.com/otlp` with `x-oneuptime-token`):

```ts
import { OTLPLogExporter } from '@opentelemetry/exporter-logs-otlp-http';
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-http';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { BatchLogRecordProcessor } from '@opentelemetry/sdk-logs';
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';
import { NodeSDK } from '@opentelemetry/sdk-node';
import { BatchSpanProcessor } from '@opentelemetry/sdk-trace';
import {
  ATTR_SERVICE_NAME,
  ATTR_SERVICE_VERSION,
} from '@opentelemetry/semantic-conventions';
import { ATTR_DEPLOYMENT_ENVIRONMENT_NAME } from '@opentelemetry/semantic-conventions/incubating';
import { buildDeterministicResource } from './resource.ts';

export async function startTelemetry(): Promise<NodeSDK> {
  const otlpEndpoint =
    process.env.OTEL_EXPORTER_OTLP_ENDPOINT ?? 'https://oneuptime.com/otlp';
  const oneuptimeToken = process.env.ONEUPTIME_TOKEN ?? '';
  const headers: Record<string, string> = oneuptimeToken
    ? { 'x-oneuptime-token': oneuptimeToken }
    : {};

  const resource = await buildDeterministicResource({
    appAttributes: {
      [ATTR_SERVICE_NAME]: 'checkout-api',
      [ATTR_SERVICE_VERSION]: process.env.APP_VERSION ?? '1.0.0',
      [ATTR_DEPLOYMENT_ENVIRONMENT_NAME]: process.env.NODE_ENV ?? 'production',
    },
    detectorTimeoutMs: 1500,
  });

  // Disable NodeSDK auto-detection so it cannot re-run default detectors
  // on top of our deterministic resource after a future SDK upgrade.
  // Also omit `serviceName` here so it does not silently override OTEL_SERVICE_NAME.
  const sdk = new NodeSDK({
    resource,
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

  sdk.start();
  return sdk;
}
```

Note the v3.x constructor change if you are migrating from `2.x` (see the [3.x migration guide](https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/3.x/migration-guide.md)): `BatchSpanProcessor`, `SimpleSpanProcessor`, and `BatchLogRecordProcessor` now take an options object (`{ exporter }`) rather than a positional exporter argument, and `ATTR_DEPLOYMENT_ENVIRONMENT_NAME`, `ATTR_HOST_NAME`, and `ATTR_CLOUD_REGION` live under `@opentelemetry/semantic-conventions/incubating`.

Because every signal provider receives the exact same settled `Resource`, OneUptime correlates traces, metrics, and logs under one stable `service.name`, `host.name`, `service.instance.id`, and `deployment.environment.name` from the very first span emitted at process startup.

## End-to-End Verification: Contract Tests That Catch Upgrade Flips in CI

Code conventions drift over time; CI contract tests do not. Add `src/resource.test.ts` using Node's built-in `node:test` runner to verify all five failure modes every time Dependabot or Renovate opens an OpenTelemetry SDK upgrade PR:

1. Exact 5-layer precedence on colliding `host.name`, `service.name`, `cloud.region`, and `deployment.environment.name` (plus `OTEL_SERVICE_NAME` beating `service.name` in `OTEL_RESOURCE_ATTRIBUTES`).
2. Out-of-order async settlement (`5ms` lower-priority vs `80ms` higher-priority) still selecting by array index.
3. No early sync fallback leakage (`asyncAttributesPending === false` before returning).
4. Bounded recovery on a hung IMDS promise, a rejected promise, and a synchronous throw, plus spec-compliant empty-string override behavior.
5. Real `NodeSDK` integration with `InMemorySpanExporter`, contrasting the broken pre-`0.301.0` default order (`[envDetector, processDetector, hostDetector]`) against `autoDetectResources: false`.

```ts
import assert from 'node:assert/strict';
import { afterEach, describe, it } from 'node:test';
import { context, logs, metrics, propagation, trace } from '@opentelemetry/api';
import {
  detectResources,
  envDetector,
  hostDetector,
  processDetector,
} from '@opentelemetry/resources';
import type { ResourceDetector } from '@opentelemetry/resources';
import { NodeSDK } from '@opentelemetry/sdk-node';
import { InMemorySpanExporter, SimpleSpanProcessor } from '@opentelemetry/sdk-trace';
import {
  ATTR_SERVICE_NAME,
  ATTR_TELEMETRY_SDK_NAME,
} from '@opentelemetry/semantic-conventions';
import {
  ATTR_CLOUD_REGION,
  ATTR_DEPLOYMENT_ENVIRONMENT_NAME,
  ATTR_HOST_NAME,
} from '@opentelemetry/semantic-conventions/incubating';
import {
  auditResourcePrecedence,
  buildDeterministicResource,
} from './resource.ts';

function delay<ValueType>(ms: number, value: ValueType): Promise<ValueType> {
  return new Promise(resolve => {
    setTimeout(() => resolve(value), ms);
  });
}

function resetOtelGlobals(): void {
  trace.disable();
  metrics.disable();
  logs.disable();
  context.disable();
  propagation.disable();
}

function withEnv(
  vars: Record<string, string | undefined>,
  fn: () => Promise<void>
): Promise<void> {
  const previous = new Map<string, string | undefined>();
  for (const [key, value] of Object.entries(vars)) {
    previous.set(key, process.env[key]);
    if (value === undefined) {
      delete process.env[key];
    } else {
      process.env[key] = value;
    }
  }
  return fn().finally(() => {
    for (const [key, value] of previous.entries()) {
      if (value === undefined) {
        delete process.env[key];
      } else {
        process.env[key] = value;
      }
    }
  });
}

afterEach(() => {
  resetOtelGlobals();
});

describe('deterministic resource detector merge order', () => {
  it('applies exact 5-layer precedence across conflicting keys', async () => {
    const infraDetector: ResourceDetector = {
      detect: () => ({
        attributes: {
          [ATTR_HOST_NAME]: 'imds-host',
          [ATTR_CLOUD_REGION]: delay(80, 'us-east-1'),
          [ATTR_DEPLOYMENT_ENVIRONMENT_NAME]: 'infra-default',
        },
      }),
    };

    const runtimeDetector: ResourceDetector = {
      detect: () => ({
        attributes: {
          [ATTR_HOST_NAME]: 'runtime-host',
          [ATTR_CLOUD_REGION]: delay(5, 'eu-central-1'),
          [ATTR_DEPLOYMENT_ENVIRONMENT_NAME]: 'runtime-default',
        },
      }),
    };

    await withEnv(
      {
        OTEL_RESOURCE_ATTRIBUTES: `${ATTR_HOST_NAME}=ops-override,${ATTR_SERVICE_NAME}=attr-service`,
        OTEL_SERVICE_NAME: 'env-service-name',
      },
      async () => {
        const resource = await buildDeterministicResource({
          infraDetectors: [infraDetector],
          runtimeDetectors: [runtimeDetector],
          appAttributes: {
            [ATTR_SERVICE_NAME]: 'code-service',
            [ATTR_DEPLOYMENT_ENVIRONMENT_NAME]: 'staging',
          },
          detectorTimeoutMs: 500,
        });

        assert.equal(resource.asyncAttributesPending, false);
        assert.equal(resource.attributes[ATTR_TELEMETRY_SDK_NAME], 'opentelemetry');
        assert.equal(resource.attributes[ATTR_HOST_NAME], 'ops-override');
        assert.equal(resource.attributes[ATTR_SERVICE_NAME], 'env-service-name');
        assert.equal(resource.attributes[ATTR_CLOUD_REGION], 'eu-central-1');
        assert.equal(
          resource.attributes[ATTR_DEPLOYMENT_ENVIRONMENT_NAME],
          'staging'
        );

        const collisions = auditResourcePrecedence(resource);
        const hostCollision = collisions.find(c => c.key === ATTR_HOST_NAME);
        assert.ok(hostCollision);
        assert.equal(hostCollision.winner, 'ops-override');
        assert.deepEqual(hostCollision.shadowed, ['runtime-host', 'imds-host']);
      }
    );
  });

  it('uses array order even when a higher-priority async detector finishes last', async () => {
    const fastLowerDetector: ResourceDetector = {
      detect: () => ({
        attributes: {
          [ATTR_HOST_NAME]: delay(5, 'fast-lower-5ms'),
          [ATTR_CLOUD_REGION]: delay(5, 'us-west-2'),
        },
      }),
    };

    const slowHigherDetector: ResourceDetector = {
      detect: () => ({
        attributes: {
          [ATTR_HOST_NAME]: delay(80, 'slow-higher-80ms'),
          [ATTR_CLOUD_REGION]: delay(80, 'ap-south-1'),
        },
      }),
    };

    await withEnv(
      {
        OTEL_RESOURCE_ATTRIBUTES: undefined,
        OTEL_SERVICE_NAME: undefined,
      },
      async () => {
        const resource = await buildDeterministicResource({
          infraDetectors: [fastLowerDetector, slowHigherDetector],
          runtimeDetectors: [],
          detectorTimeoutMs: 500,
        });

        assert.equal(resource.asyncAttributesPending, false);
        assert.equal(resource.attributes[ATTR_HOST_NAME], 'slow-higher-80ms');
        assert.equal(resource.attributes[ATTR_CLOUD_REGION], 'ap-south-1');
      }
    );
  });

  it('prevents early sync fallback leakage when a higher-priority key is async', async () => {
    const syncLower: ResourceDetector = {
      detect: () => ({
        attributes: { [ATTR_HOST_NAME]: 'sync-lower-fallback' },
      }),
    };
    const asyncHigher: ResourceDetector = {
      detect: () => ({
        attributes: { [ATTR_HOST_NAME]: delay(40, 'async-authoritative') },
      }),
    };

    // Unsettled detectResources leaks the sync lower-priority value if read too early
    const unsettled = detectResources({ detectors: [syncLower, asyncHigher] });
    assert.equal(unsettled.asyncAttributesPending, true);
    assert.equal(unsettled.attributes[ATTR_HOST_NAME], 'sync-lower-fallback');

    // buildDeterministicResource waits for settlement before returning
    await withEnv(
      {
        OTEL_RESOURCE_ATTRIBUTES: undefined,
        OTEL_SERVICE_NAME: undefined,
      },
      async () => {
        const settled = await buildDeterministicResource({
          infraDetectors: [syncLower],
          runtimeDetectors: [asyncHigher],
          detectorTimeoutMs: 500,
        });
        assert.equal(settled.asyncAttributesPending, false);
        assert.equal(settled.attributes[ATTR_HOST_NAME], 'async-authoritative');
      }
    );
  });

  it('falls back cleanly on timeout, rejected promise, or sync throw without stalling', async () => {
    const fallbackDetector: ResourceDetector = {
      detect: () => ({
        attributes: {
          [ATTR_CLOUD_REGION]: 'fallback-region',
          [ATTR_HOST_NAME]: 'fallback-host',
          'custom.tag': 'fallback-tag',
        },
      }),
    };

    const flakyHigherDetector: ResourceDetector = {
      detect: () => ({
        attributes: {
          // Never resolves -> hits detectorTimeoutMs
          [ATTR_CLOUD_REGION]: new Promise<string>(() => {}),
          // Rejects -> resolves to undefined and falls through
          [ATTR_HOST_NAME]: Promise.reject(new Error('IMDS 503')),
          // Explicit empty string -> overrides lower layer per OTel spec
          'custom.tag': '',
        },
      }),
    };

    const throwingDetector: ResourceDetector = {
      detect: () => {
        throw new Error('sync detector crash');
      },
    };

    await withEnv(
      {
        OTEL_RESOURCE_ATTRIBUTES: undefined,
        OTEL_SERVICE_NAME: undefined,
      },
      async () => {
        const start = Date.now();
        const resource = await buildDeterministicResource({
          infraDetectors: [fallbackDetector, flakyHigherDetector, throwingDetector],
          runtimeDetectors: [],
          detectorTimeoutMs: 60,
        });
        const elapsedMs = Date.now() - start;

        assert.equal(resource.asyncAttributesPending, false);
        assert.ok(elapsedMs < 300, `expected bounded startup, took ${elapsedMs}ms`);
        assert.equal(resource.attributes[ATTR_CLOUD_REGION], 'fallback-region');
        assert.equal(resource.attributes[ATTR_HOST_NAME], 'fallback-host');
        assert.equal(resource.attributes['custom.tag'], '');
      }
    );
  });

  it('keeps deterministic precedence inside NodeSDK with autoDetectResources: false', async () => {
    await withEnv(
      {
        OTEL_RESOURCE_ATTRIBUTES: `${ATTR_HOST_NAME}=ops-prod-host,${ATTR_DEPLOYMENT_ENVIRONMENT_NAME}=production`,
        OTEL_SERVICE_NAME: 'checkout-prod',
        OTEL_NODE_RESOURCE_DETECTORS: undefined,
        OTEL_METRICS_EXPORTER: 'none',
        OTEL_LOGS_EXPORTER: 'none',
      },
      async () => {
        // Show legacy pre-0.301.0 order fails to honor OTEL_RESOURCE_ATTRIBUTES host.name
        const legacyExporter = new InMemorySpanExporter();
        const legacyProcessor = new SimpleSpanProcessor({ exporter: legacyExporter });
        const legacySdk = new NodeSDK({
          resourceDetectors: [envDetector, processDetector, hostDetector],
          spanProcessors: [legacyProcessor],
        });
        legacySdk.start();
        trace.getTracer('legacy').startSpan('legacy-span').end();
        await legacyProcessor.forceFlush();
        const legacyHost =
          legacyExporter.getFinishedSpans()[0]?.resource.attributes[ATTR_HOST_NAME];
        await legacySdk.shutdown();
        assert.notEqual(legacyHost, 'ops-prod-host');

        resetOtelGlobals();

        // Now verify our deterministic resource + autoDetectResources: false
        const resource = await buildDeterministicResource({
          appAttributes: {
            [ATTR_SERVICE_NAME]: 'checkout-default',
            [ATTR_DEPLOYMENT_ENVIRONMENT_NAME]: 'development',
          },
        });
        const deterministicExporter = new InMemorySpanExporter();
        const deterministicProcessor = new SimpleSpanProcessor({
          exporter: deterministicExporter,
        });
        const sdk = new NodeSDK({
          resource,
          autoDetectResources: false,
          spanProcessors: [deterministicProcessor],
        });
        sdk.start();
        trace.getTracer('deterministic').startSpan('deterministic-span').end();
        await deterministicProcessor.forceFlush();
        const exportedAttrs =
          deterministicExporter.getFinishedSpans()[0]?.resource.attributes;
        await sdk.shutdown();

        assert.ok(exportedAttrs);
        assert.equal(exportedAttrs[ATTR_HOST_NAME], 'ops-prod-host');
        assert.equal(exportedAttrs[ATTR_SERVICE_NAME], 'checkout-prod');
        assert.equal(
          exportedAttrs[ATTR_DEPLOYMENT_ENVIRONMENT_NAME],
          'production'
        );
        assert.equal(exportedAttrs[ATTR_TELEMETRY_SDK_NAME], 'opentelemetry');
      }
    );
  });
});
```

With `"type": "module"` in `package.json` and `"module": "NodeNext"`, `"moduleResolution": "NodeNext"`, `"strict": true`, `"allowImportingTsExtensions": true`, `"verbatimModuleSyntax": true`, and `"noEmit": true` in `tsconfig.json`, run both strict TypeScript compilation and the contract tests on Node.js 22.18+ / 24+ (verified on Node.js v24.1.0 with `@opentelemetry/resources@3.1.2`, `@opentelemetry/sdk-node@0.302.0`, `@opentelemetry/sdk-trace@3.1.2`, and `@opentelemetry/semantic-conventions@1.45.0`):

```bash
npx tsc --noEmit
node --test src/resource.test.ts
```

Expected output:

```text
▶ deterministic resource detector merge order
  ✔ applies exact 5-layer precedence across conflicting keys
  ✔ uses array order even when a higher-priority async detector finishes last
  ✔ prevents early sync fallback leakage when a higher-priority key is async
  ✔ falls back cleanly on timeout, rejected promise, or sync throw without stalling
  ✔ keeps deterministic precedence inside NodeSDK with autoDetectResources: false
✔ deterministic resource detector merge order
ℹ tests 5
ℹ suites 1
ℹ pass 5
ℹ fail 0
```

## Summary

Resource attribute regressions after an OpenTelemetry JavaScript upgrade almost never come from flaky networking; they come from implicit defaults shifting underneath your service. To lock down merge order permanently:

- **Remember the merge direction:** `detectResources()` folds left-to-right via `acc.merge(next)`, so the **last** detector in the array wins, regardless of whether an async detector resolves early or late.
- **Disable `NodeSDK` auto-detection:** assemble one `Resource` explicitly starting from `defaultResource()`, pass it to `new NodeSDK({ resource, autoDetectResources: false })`, and omit `NodeSDK`'s `serviceName` option so `OTEL_SERVICE_NAME` stays authoritative.
- **Place environment overrides last:** run `resourceAttributesEnvDetector` followed by `serviceNameEnvDetector` (or `envDetector` on `2.x`) at the top of your merge stack.
- **Bound and await async detectors before `sdk.start()`:** wrap detectors with a per-attribute timeout and await `waitForAsyncAttributes()` so unreachable cloud metadata endpoints fall through cleanly and early spans never leak lower-priority sync values.
- **Pin precedence with a `node --test` contract suite** so any future SDK upgrade or refactor that reorders layers fails immediately in CI instead of splitting your production dashboards.

### Related Reading

- [Preserve `telemetry.sdk` Attributes in Custom JavaScript OTel Resources](https://oneuptime.com/blog/post/2026-12-07-preserve-telemetry-sdk-attributes-custom-js-otel-resource/view)
- [Wait for Async Resource Attributes in JavaScript OTel Exporters](https://oneuptime.com/blog/post/2026-11-24-how-to-wait-for-asynchronous-resource-attributes-in-a-custom-javascript-opentelemetry-exporter/view)
- [Investigate Resource Detector Rejections in OpenTelemetry JavaScript 2.0](https://oneuptime.com/blog/post/2026-11-24-how-to-investigate-unhandled-resource-detector-rejections-after-upgrading-to-opentelemetry-javascript-2-0/view)
- [How to Percent-Encode Commas and Equals Signs in `OTEL_RESOURCE_ATTRIBUTES`](https://oneuptime.com/blog/post/2026-11-24-how-to-percent-encode-commas-and-equals-signs-in-otel-resource-attributes/view)
- [How to Keep Request Tenant IDs Out of Process-Wide OpenTelemetry Resources](https://oneuptime.com/blog/post/2026-12-06-keep-request-tenant-ids-out-of-opentelemetry-resources/view)
