# How to Migrate JavaScript Resource Construction to resourceFromAttributes in OpenTelemetry 2.x

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, JavaScript

Description: Replace JavaScript Resource constructors with OpenTelemetry 2.x factories, preserve default metadata, and verify the resulting resource before deployment.

An OpenTelemetry upgrade can fail before your application sends its first span. If startup reports that `Resource` is not a constructor, or TypeScript says it only refers to a type, check the resource import in your telemetry bootstrap file. In the JavaScript SDK 2.x generation, `Resource` is an interface; construction moved to factory functions. [Official migration guide](https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/upgrade-to-2.x.md).

Treat this as a small bootstrap migration with a measurable result: the application should start, and its exported telemetry should retain the same service identity.

## Check the installed dependency tree

Run this from the application directory:

```bash
npm ls @opentelemetry/resources @opentelemetry/sdk-node @opentelemetry/api
```

The output identifies installed versions and reports missing or invalid dependencies. Inspect the package actually resolved by the application, especially in a monorepo where a shared telemetry package might have its own dependencies. [npm ls reference](https://docs.npmjs.com/cli/v11/commands/npm-ls/).

Do not change every `@opentelemetry/*` dependency to the same major number. The API and semantic-conventions packages have independent versioning; the SDK's stable and experimental package lines also use different numbers. Select compatible versions for your existing SDK setup and review the lockfile change.

Before editing, capture one exported resource from a working deployment. Record the expected service name and version so that a successful build is not your only migration check.

## Replace construction and static helpers

This is the old 1.x pattern, shown only for comparison:

```javascript
import { Resource } from '@opentelemetry/resources';

const resource = new Resource({
  'service.name': 'checkout-api',
  'service.version': '3.7.0',
});
```

Use the matching factory for each operation:

| Previous code | 2.x replacement |
| --- | --- |
| `new Resource(attributes)` | `resourceFromAttributes(attributes)` |
| `Resource.default()` | `defaultResource()` |
| `Resource.empty()` or `Resource.EMPTY` | `emptyResource()` |
| Type annotation `IResource` | Type annotation `Resource` |

These replacements are documented in the [resource API migration section](https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/upgrade-to-2.x.md#-opentelemetryresources-api-changes). Search shared bootstrap helpers and tests as well as the application's main entrypoint.

For TypeScript, keep the type import separate from the runtime factory:

```typescript
import type { Resource } from '@opentelemetry/resources';
import { resourceFromAttributes } from '@opentelemetry/resources';

const resource: Resource = resourceFromAttributes({
  'service.name': 'checkout-api',
});
```

The `Resource` interface describes the returned object. Obtain that object through the public factories rather than importing an internal implementation class. [Resource interface](https://github.com/open-telemetry/opentelemetry-js/blob/main/packages/opentelemetry-resources/src/Resource.ts).

## Keep the intended default attributes

`resourceFromAttributes` constructs a resource from the attributes you supply. It is not a request to discover the host or read all SDK environment settings. When your bootstrap explicitly owns resource assembly, merge the default resource with your application attributes:

```javascript
import {
  defaultResource,
  resourceFromAttributes,
} from '@opentelemetry/resources';

const resource = defaultResource().merge(
  resourceFromAttributes({
    'service.name': 'checkout-api',
    'service.version': '3.7.0',
  }),
);
```

The default resource supplies SDK identification metadata and a fallback service name. In `left.merge(right)`, the right-hand resource wins for a conflicting attribute, so this order preserves your explicit service name. The merge returns a resource; retain its return value. [Resource factory implementation](https://github.com/open-telemetry/opentelemetry-js/blob/main/packages/opentelemetry-resources/src/ResourceImpl.ts).

Pass this value into the `resource` option of your existing SDK configuration, keeping its exporters and instrumentation configuration. If your application uses `NodeSDK`, its resource detectors are a separate configuration concern and can contribute additional attributes. Keep that detection policy explicit during the migration. [NodeSDK configuration](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/opentelemetry-sdk-node/README.md).

## Verify construction before testing the pipeline

Save this standalone check as `resource-smoke.mjs` in the application directory, where the upgraded resources package is installed:

```javascript
import assert from 'node:assert/strict';
import {
  defaultResource,
  emptyResource,
  resourceFromAttributes,
} from '@opentelemetry/resources';

const custom = resourceFromAttributes({
  'service.name': 'checkout-api',
  'service.version': '3.7.0',
});
const resource = defaultResource().merge(custom);

assert.equal(resource.attributes['service.name'], 'checkout-api');
assert.equal(resource.attributes['service.version'], '3.7.0');
assert.equal(resource.attributes['telemetry.sdk.language'], 'nodejs');
assert.deepEqual(emptyResource().attributes, {});
console.log(resource.attributes);
```

Run it with `node resource-smoke.mjs`. These synchronous attributes let the check isolate imports, factory behavior, and merge order without a Collector or network connection. It does not exercise asynchronous detectors or prove that the application exports telemetry.

Next, start the real application with its normal telemetry bootstrap and generate a request. Inspect the resource attached to the resulting telemetry at the first export boundary and in the backend. Confirm the expected service identity and `telemetry.sdk.*` metadata. If the standalone check passes but the exported resource differs, inspect the resource actually passed to the SDK, detector overrides, and Collector processing. That narrows the problem without repeatedly changing the factory call.
