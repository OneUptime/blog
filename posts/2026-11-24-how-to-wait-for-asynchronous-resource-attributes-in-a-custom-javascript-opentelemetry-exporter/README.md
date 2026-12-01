# How to Wait for Asynchronous Resource Attributes in a Custom JavaScript OpenTelemetry Exporter

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, JavaScript

Description: Wait for JavaScript resource detection before a custom exporter serializes spans, preserve its callback contract, and test the asynchronous boundary.

A custom exporter can successfully send a span while omitting resource attributes that are still being detected. Reading `span.resource.attributes` too early can also produce the diagnostic message `Accessing resource attributes before async attributes settled`. Adding a fixed startup sleep makes this timing-dependent; waiting on the resource gives the serializer an explicit completion boundary.

The examples below target the JavaScript SDK 2.x resource API. They use a small custom JSON format to demonstrate the ordering, not an OTLP encoder.

## Find the code that reads the resource

First identify whether the early read happens in your exporter, a custom span processor, or startup diagnostics. Search for `.resource.attributes` and resource logging near SDK initialization. Capturing the attributes into a plain object before the wait also captures an incomplete snapshot; waiting later does not update that object.

The public [Resource interface](https://open-telemetry.github.io/opentelemetry-js/interfaces/_opentelemetry_resources.Resource.html) exposes `asyncAttributesPending` and the optional `waitForAsyncAttributes()` method. Await the latter before reading attributes that may still be pending. Its documented promise resolves when asynchronous attributes have finished being added and does not reject.

Do not assume every custom exporter needs to repair the standard processor. The SDK's [SimpleSpanProcessor](https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-sdk-trace-base/src/export/SimpleSpanProcessor.ts) and [BatchSpanProcessor](https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-sdk-trace-base/src/export/BatchSpanProcessorBase.ts) already wait before handing spans to the exporter in this release. An early read elsewhere, direct exporter calls in a test, or a custom processor can bypass that boundary. Check the implementation matching your installed SDK when diagnosing a different release.

## Wait before building the payload

Save this helper as `serialize-ready-spans.mjs`. It accepts SDK readable spans and waits once per distinct resource object in the batch:

```javascript
export async function serializeReadySpans(spans) {
  const resources = new Set(spans.map(span => span.resource));

  await Promise.all(
    [...resources].map(resource => resource.waitForAsyncAttributes?.()),
  );

  return spans.map(span => ({
    name: span.name,
    traceId: span.spanContext().traceId,
    spanId: span.spanContext().spanId,
    resource: { ...span.resource.attributes },
  }));
}
```

Waiting on every resource avoids relying on the first span's resource to represent the whole batch. Calling the method on an already settled resource is harmless. The optional call also matches the public interface. If avoiding an asynchronous hop matters in a specialized path, `asyncAttributesPending` can identify whether waiting is necessary.

This helper deliberately serializes only a few fields. Retain your real encoder's timestamps, span attributes, events, links, status, and other required fields. The fix is the ordering of resource resolution and serialization.

## Preserve the export callback

The JavaScript [SpanExporter interface](https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-sdk-trace-base/src/export/SpanExporter.ts) reports completion through a result callback; returning a promise alone does not satisfy that interface.

Add these imports to your existing exporter module:

```javascript
import { ExportResultCode } from '@opentelemetry/core';
import { serializeReadySpans } from './serialize-ready-spans.mjs';
```

The following is an `export` method fragment inside your existing exporter class. Here `this.send(payload)` is your transport method: it returns a promise that resolves after successful delivery and rejects on failure.

```javascript
export(spans, resultCallback) {
  void serializeReadySpans(spans)
    .then(payload => this.send(payload))
    .then(
      () => resultCallback({ code: ExportResultCode.SUCCESS }),
      error => resultCallback({
        code: ExportResultCode.FAILED,
        error: error instanceof Error ? error : new Error(String(error)),
      }),
    );
}
```

Do not report success before `send` finishes. Keep the exporter's existing shutdown, flush, request cancellation, and timeout handling around this operation. This fragment is not a complete exporter lifecycle implementation. The [exporter specification](https://opentelemetry.io/docs/specs/otel/trace/sdk/#span-exporter) describes those responsibilities.

## Reproduce the race without a backend

Save this as `check-resource-wait.mjs` beside the helper, in a project with a compatible `@opentelemetry/resources` 2.x package installed:

```javascript
import assert from 'node:assert/strict';
import { resourceFromAttributes } from '@opentelemetry/resources';
import { serializeReadySpans } from './serialize-ready-spans.mjs';

let resolveHost;
const host = new Promise(resolve => { resolveHost = resolve; });
const resource = resourceFromAttributes({
  'service.name': 'checkout-api',
  'host.name': host,
});
const span = {
  name: 'checkout',
  resource,
  spanContext: () => ({ traceId: '1'.repeat(32), spanId: '2'.repeat(16) }),
};

let finished = false;
const pending = serializeReadySpans([span]).then(payload => {
  finished = true;
  return payload;
});
await Promise.resolve();
assert.equal(finished, false);

resolveHost('worker-a');
const payload = await pending;
assert.equal(payload[0].resource['host.name'], 'worker-a');
assert.equal(resource.asyncAttributesPending, false);
console.log('Resource wait passed');
```

Run `node check-resource-wait.mjs`. The test uses a minimal span-shaped fixture, not an SDK-generated span or a live export. It verifies that serialization waits and includes the resolved value. Then test your exporter with a rejected transport promise and assert that its callback reports failure exactly once.

Waiting does not guarantee every desired attribute exists. The [resource implementation](https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-resources/src/ResourceImpl.ts) handles rejected attribute promises by omitting those values. A detector that never finishes can also delay the operation, so give custom detector I/O its own deadline. Finally, inspect one real exported payload: if an attribute is present there but missing in the backend, investigate downstream processing rather than adding another wait.
