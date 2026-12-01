# How to Change a JavaScript Head-Sampling Ratio Through a Delegating Sampler at Runtime

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, JavaScript, Sampling

Description: Change the ratio for future JavaScript root spans by replacing a sampler delegate, with executable checks that existing traces keep their parent sampling decisions.

A configuration refresh can change your desired trace volume while the process is running. Changing a variable that originally held the sampler will not update the sampler already held by a tracer. Instead, install one wrapper object at startup and replace the delegate inside that object whenever an accepted configuration change arrives.

This example targets `@opentelemetry/sdk-trace` 2.12.1 with API 1.9.0. In this version, a tracer keeps the sampler reference supplied during construction and calls it when starting a span. That behavior is visible in the [pinned tracer source](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/Tracer.ts). The wrapper below is application code; it is not a built-in remote configuration service.

## Keep the wrapper and replace its delegate

The wrapper implements `shouldSample` and `toString`, matching the [JavaScript sampler interface](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/Sampler.ts). Each successful update constructs a fresh ratio sampler. It never edits the built-in sampler's internal threshold or any private provider fields.

The wrapper belongs in the root branch of `ParentBasedSampler`. That limits changes to future root decisions. With its default branches, valid local and remote parents continue to control their children's sampled flags. See the [parent sampler source](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/sampler/ParentBasedSampler.ts).

In an empty directory, install the pinned packages:

```sh
npm init -y
npm install --save-exact @opentelemetry/api@1.9.0 @opentelemetry/sdk-trace@2.12.1
```

Save this as `runtime-sampling.cjs`:

```javascript
const assert = require('node:assert/strict');
const { ROOT_CONTEXT, trace, TraceFlags } = require('@opentelemetry/api');
const {
  TracerProvider, ParentBasedSampler, TraceIdRatioBasedSampler,
} = require('@opentelemetry/sdk-trace');

class RuntimeRatioSampler {
  #delegate;
  constructor(ratio) { this.setRatio(ratio); }
  setRatio(ratio) {
    if (!Number.isFinite(ratio) || ratio < 0 || ratio > 1) {
      throw new RangeError('ratio must be a finite number from 0 to 1');
    }
    const next = new TraceIdRatioBasedSampler(ratio);
    this.#delegate = next;
  }
  shouldSample(...args) {
    const current = this.#delegate;
    return current.shouldSample(...args);
  }
  toString() { return `RuntimeRatio{${this.#delegate.toString()}}`; }
}

async function main() {
  const runtimeRatio = new RuntimeRatioSampler(0);
  const provider = new TracerProvider({
    sampler: new ParentBasedSampler({ root: runtimeRatio }),
  });
  const tracer = provider.getTracer('runtime-demo');
  const sampled = span => Boolean(span.spanContext().traceFlags & TraceFlags.SAMPLED);
  const offRoot = tracer.startSpan('before update', {}, ROOT_CONTEXT);
  assert.equal(sampled(offRoot), false);

  runtimeRatio.setRatio(1);
  const onRoot = tracer.startSpan('after update', {}, ROOT_CONTEXT);
  const offChild = tracer.startSpan('old unsampled trace', {},
    trace.setSpan(ROOT_CONTEXT, offRoot));
  assert.equal(sampled(onRoot), true);
  assert.equal(sampled(offChild), false);
  assert.equal(sampled(offRoot), false);

  runtimeRatio.setRatio(0);
  const onChild = tracer.startSpan('old sampled trace', {},
    trace.setSpan(ROOT_CONTEXT, onRoot));
  const nextRoot = tracer.startSpan('new root', {}, ROOT_CONTEXT);
  assert.equal(sampled(onChild), true);
  assert.equal(sampled(nextRoot), false);
  const description = runtimeRatio.toString();
  assert.throws(() => runtimeRatio.setRatio(NaN), RangeError);
  assert.equal(runtimeRatio.toString(), description);
  console.log('new roots: off -> on -> off; existing parents preserved');
  for (const span of [offChild, onChild, offRoot, onRoot, nextRoot]) span.end();
  await provider.shutdown();
}
main().catch(error => { console.error(error); process.exitCode = 1; });
```

Run `node runtime-sampling.cjs`. It prints:

```text
new roots: off -> on -> off; existing parents preserved
```

The script keeps one provider and one tracer throughout. It checks both directions: increasing the ratio cannot resurrect an already dropped root or its parent-following child, and decreasing it does not drop a child of a sampled root. It also verifies that a rejected update preserves the current description. These checks ran locally with the pinned packages; they do not require a collector.

## Connect a configuration refresh

Hold onto `runtimeRatio` in your telemetry initialization module. After your configuration client receives and validates a new revision, call `runtimeRatio.setRatio(0.1)`. Do this in the configuration refresh path, outside the sampler callback. The sampling path should not make network requests, read files, or await a configuration service.

If the external format uses strings, parse them deliberately before calling `setRatio`. Reject empty strings and malformed values; accepting JavaScript's conversion of an empty string to zero can unexpectedly stop root sampling. The method itself requires a finite number in the inclusive range zero to one.

The replacement is synchronous within this JavaScript execution context. A callback takes a local reference to the current delegate and returns that delegate's result. Separate Node worker threads and separate processes have their own instances, so your configuration distribution must update each one. Log the applied configuration revision and ratio at update time to make a partial rollout visible. Avoid adding a log entry for every sampling call.

The [built-in ratio sampler](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/sampler/TraceIdRatioBasedSampler.ts) makes a deterministic decision from each trace ID. The zero/one test isolates update behavior without statistical noise. When validating an intermediate ratio, generate many fresh root trace IDs and count root decisions. Repeatedly testing one ID does not measure a sampling rate.

## Understand when the change becomes visible

A lower root ratio may take time to reduce exported span volume. Traces already sampled can continue producing children, span processors may still have queued spans, and different traces contain different numbers of spans. Keep a separate count of newly started roots when assessing the configuration change.

If an update appears ineffective, first confirm that the tracing setup uses the exact wrapper instance being updated. Assigning a new wrapper to a local variable after provider creation leaves the old object attached. Also check whether the request has an upstream parent: the root delegate is intentionally bypassed in that case. The sample passes explicit contexts, so it does not depend on automatic async context propagation or global provider registration.

`TraceIdRatioBased` is deprecated in the current specification, with compatibility retained until at least January 1, 2027. This guide uses the supported implementation in the stated SDK version; consult the [sampling specification](https://opentelemetry.io/docs/specs/otel/trace/sdk/#traceidratiobased) and your installed SDK's exports before migrating. The delegating-wrapper pattern can remain useful when the underlying supported sampler changes.
