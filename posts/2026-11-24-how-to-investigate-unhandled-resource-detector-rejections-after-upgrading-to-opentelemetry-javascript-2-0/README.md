# How to Investigate Unhandled Resource Detector Rejections After Upgrading to OpenTelemetry JavaScript 2.0

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, JavaScript

Description: Identify the JavaScript SDK 2.0.0 resource-detector rejection regression, isolate failing detectors, and verify the fix before rolling out an upgrade.

If a Node.js service started crashing during telemetry initialization after moving to OpenTelemetry JavaScript 2.0, inspect the resource detector before blaming the exporter. A detector can fetch host or cloud metadata asynchronously. Its promise may reject before any span reaches an exporter.

This was a specific regression in `@opentelemetry/resources` 2.0.0. The upstream report describes rejection handling being attached too late, during `waitForAsyncAttributes()`. The changelog records the fix in 2.0.1. That is the historical fix boundary, not a recommendation to install an old patch as your current production baseline. [Upstream regression report](https://github.com/open-telemetry/opentelemetry-js/issues/5539), [release history](https://github.com/open-telemetry/opentelemetry-js/blob/main/CHANGELOG.md#201).

## Establish which package is actually involved

Collect the installed dependency tree from the failing application or container:

```bash
node --version
npm ls --all @opentelemetry/resources @opentelemetry/sdk-node @opentelemetry/api
```

Look for multiple resource-package versions brought in by different dependencies. Updating a direct dependency does not prove that another copy used by a detector or SDK changed. `npm ls` shows the logical dependency tree and identifies invalid or missing dependencies. Retain the failing lockfile for comparison. [npm dependency-tree reference](https://docs.npmjs.com/cli/v11/commands/npm-ls/).

Capture the first error and its stack. A metadata request failure followed by an unhandled rejection is a different symptom from a Collector connection refusal. Also separate a process failure from an `Accessing resource attributes before async attributes settled` diagnostic. The latter means something read the resource too early; the 2.0.1 release included a separate fix for detection-time logging that triggered that diagnostic.

If the resolved resource package already contains the rejection guard, keep investigating. The historical issue does not explain every rejected application promise or every custom detector bug.

## Reproduce the timing without an exporter

Save this as `check-detector-rejection.mjs` in a disposable project containing the resource package version you want to test:

```javascript
import assert from 'node:assert/strict';
import { detectResources } from '@opentelemetry/resources';

const detector = {
  detect() {
    return {
      attributes: {
        'service.name': 'detector-check',
        'example.optional_metadata': Promise.reject(
          new Error('simulated metadata failure'),
        ),
      },
    };
  },
};

const resource = detectResources({ detectors: [detector] });

// Let the rejection occur before the first consumer waits for attributes.
await new Promise(resolve => setTimeout(resolve, 50));
await resource.waitForAsyncAttributes?.();

assert.equal(resource.attributes['service.name'], 'detector-check');
assert.equal(resource.attributes['example.optional_metadata'], undefined);
console.log('Detector rejection was contained');
```

Run the script as its own process:

```bash
node --unhandled-rejections=strict check-detector-rejection.mjs
```

Strict mode turns an unhandled rejection into an uncaught exception. It gives this isolated test a clear failure signal instead of relying on a test runner's process listeners or warning configuration. Do not add an `unhandledRejection` listener to make the test pass. [Node.js rejection modes](https://nodejs.org/api/cli.html#--unhandled-rejectionsmode).

With resources 2.0.0, this deliberately rejected attribute can terminate the process before the delayed wait. With 2.0.1, the guard is attached when the resource is constructed; it handles the rejection and resolves that attribute to `undefined`. After waiting, the failed attribute is omitted while the synchronous service name survives. [Versioned resource implementation](https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-resources/src/ResourceImpl.ts).

The delay creates the failure window for the test. It is not a startup workaround for your application.

## Isolate the detector in the real bootstrap

In a staging copy of the application's existing `NodeSDK` configuration, temporarily reduce detection to the environment detector. This is a configuration fragment; retain the application's exporters, instrumentation, and other options:

```javascript
import { envDetector } from '@opentelemetry/resources';

// Inside the existing new NodeSDK({ ... }) options:
resourceDetectors: [envDetector],
```

Reintroduce the other detectors one at a time and repeat cold starts, including a metadata-service failure. An explicit detector list changes which metadata is collected, so compare the resulting resource attributes as well as process survival.

For SDK versions following the documented 2.x setup, `OTEL_NODE_RESOURCE_DETECTORS` controls selection only when `resourceDetectors` was not supplied. An environment-variable change can therefore appear ineffective when bootstrap code already sets the list. [NodeSDK detector configuration](https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/experimental/packages/opentelemetry-sdk-node/README.md#resourcedetectors).

## Verify the upgrade and the missing metadata separately

Choose a compatible maintained SDK and detector set, review its migration notes, and rerun the regression check against the dependencies resolved by your application. Then repeat the staging failure with the real detector. Check both startup behavior and one exported resource.

For a custom detector, attach error handling when creating optional asynchronous attribute values and give metadata I/O a deadline. Returning `undefined` for unavailable optional metadata is preferable to inventing a host identity. Preserve enough diagnostic information to identify the failed lookup, without logging credentials.

A contained rejection means telemetry initialization can continue; it does not mean cloud metadata retrieval succeeded. Keep that distinction visible during rollout: a service that stays running with missing host attributes still needs its network access, metadata permissions, or detector configuration repaired.
