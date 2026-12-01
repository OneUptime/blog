# How to Share OpenTelemetry Resource Metadata with Application Logging Without a Global getResource API

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, JavaScript

Description: Assemble a JavaScript OpenTelemetry resource once, share approved metadata with application logging, and avoid private SDK state or mismatched service identity.

Your traces say `checkout-api`, but your JSON logs have no service name. It is tempting to look for a global `getResource()` beside `trace.getTracer()`. The JavaScript instrumentation API does not expose such a getter. Resource construction and provider configuration belong to the SDK; keep a reference where your application initializes telemetry. [JavaScript API exports](https://github.com/open-telemetry/opentelemetry-js/blob/main/api/src/index.ts).

The useful design is to assemble metadata once, give the resource to the SDK, and pass approved fields to your logger. Application modules should not inspect private properties such as `sdk._resource`.

## Decide which logging path needs the metadata

An OpenTelemetry `LoggerProvider` associates its resource with the log records it produces. If an existing logging bridge exports through that provider, configure the provider's resource; copying every resource attribute into every log record is unnecessary. [Resource SDK specification](https://opentelemetry.io/docs/specs/otel/resource/sdk/).

Plain JSON written to stdout is a different path. Your logging formatter needs explicit fields, and the log ingestion pipeline must parse them. This guide addresses that case. A JSON property named `resource` does not by itself make the line an OTLP log record.

## Assemble a resource your application owns

In a JavaScript SDK 2.x application, save this module as `telemetry-resource.mjs`. It uses the installed `@opentelemetry/resources` package:

```javascript
import {
  defaultResource,
  detectResources,
  hostDetector,
  resourceFromAttributes,
} from '@opentelemetry/resources';

export const resource = defaultResource()
  .merge(detectResources({ detectors: [hostDetector] }))
  .merge(resourceFromAttributes({
    'service.name': process.env.OTEL_SERVICE_NAME || 'checkout-api',
    'service.version': '3.7.0',
    'deployment.environment.name': 'staging',
  }));

await resource.waitForAsyncAttributes?.();

const logKeys = [
  'service.name',
  'service.version',
  'deployment.environment.name',
  'host.name',
];

export const logResource = Object.freeze(Object.fromEntries(
  logKeys
    .map((key) => [key, resource.attributes[key]])
    .filter(([, value]) => typeof value === 'string'),
));
```

Replace the release and environment values with your deployment configuration. This example intentionally selects one detector and explicitly reads `OTEL_SERVICE_NAME`; it does not parse `OTEL_RESOURCE_ATTRIBUTES` or reproduce every NodeSDK default detector. Add the supported detectors your deployment requires to this assembly step. Detector results are combined into a resource by [`detectResources`](https://github.com/open-telemetry/opentelemetry-js/blob/main/packages/opentelemetry-resources/src/detect-resources.ts).

Merges return a new resource, and the right-hand resource wins when keys collide. Here the application's explicit identity takes precedence over detected values. Awaiting `waitForAsyncAttributes` before reading attributes prevents an early snapshot from missing asynchronously discovered metadata. The public [Resource interface](https://github.com/open-telemetry/opentelemetry-js/blob/main/packages/opentelemetry-resources/src/Resource.ts) documents both operations.

The snapshot includes only approved string fields. It does not expose arbitrary detector output, command-line arguments, or an entire configuration object to every log event.

## Give the SDK the same assembled resource

Merge these options into your existing telemetry bootstrap, retaining its exporters, instrumentation, and shutdown handling:

```javascript
import { NodeSDK } from '@opentelemetry/sdk-node';
import { resource } from './telemetry-resource.mjs';

const sdk = new NodeSDK({
  resource,
  autoDetectResources: false,
  // Keep your existing exporter and instrumentation options here.
});
sdk.start();
```

This is an integration fragment, not a complete exporter setup. Initialize it before loading the application modules that require automatic instrumentation. [NodeSDK configuration and initialization](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/opentelemetry-sdk-node/README.md).

Disabling automatic detection here is deliberate: detection already ran in the shared module. Otherwise NodeSDK can merge additional attributes internally, leaving your retained resource and logger snapshot different from the resource used for export. Also avoid a separate `serviceName` option that overrides the name you assembled. These transformations are visible in the [NodeSDK implementation](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/opentelemetry-sdk-node/src/sdk.ts).

## Inject the snapshot into logging

For an existing logger, configure equivalent static fields or a child logger. This minimal formatter illustrates the separation without adding a logging dependency:

```javascript
import { logResource } from './telemetry-resource.mjs';

export function logInfo(message, attributes = {}) {
  console.log(JSON.stringify({
    timestamp: new Date().toISOString(),
    level: 'info',
    message,
    resource: logResource,
    attributes,
  }));
}

logInfo('Order accepted', { 'order.id': 'order-42' });
```

Request-specific values stay under `attributes`, so they cannot replace the service identity. Use your production logger's normal filtering, redaction, serialization, and output handling. Resource metadata describes the source; event attributes describe an individual occurrence. [OpenTelemetry log data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/).

## Verify both outputs

Start a test process with a distinctive `OTEL_SERVICE_NAME`, emit a log, and generate a span using the real bootstrap. Compare the log's selected fields with the resource attached to the exported span. Repeat without the environment override to check the fallback.

Confirm that unapproved resource fields are absent from stdout, and that event attributes cannot overwrite the nested identity. Finally inspect the backend: Collector processors or log parsing rules may rename, drop, or replace metadata after it leaves the process. Matching local values proves the shared configuration works; matching backend values verifies the rest of the pipeline.
