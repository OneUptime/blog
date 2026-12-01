# How to Apply Different Root Sampling Rates Within One JavaScript TracerProvider

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, JavaScript, Sampling

Description: Route new root spans to different sampling ratios inside one JavaScript TracerProvider, while preserving parent decisions across instrumentation scopes.

A service may run a checkout handler, a background worker, and a heartbeat loop under one tracer provider. Giving each module a different tracer name does not give it a separate sampling policy. In JavaScript SDK 2.12.1, the provider passes the same configured sampler to its tracers; the sampler callback does not receive the instrumentation scope name. Choose a policy using information available when the span starts, such as an initial application attribute. The [provider implementation](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/TracerProvider.ts) shows where this shared configuration is applied.

This guide uses `@opentelemetry/sdk-trace` 2.12.1 and `@opentelemetry/api` 1.9.0. The provider class in this package is `TracerProvider`. Check the [versioned package guide](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/README.md) when adapting examples written for older package names.

## Put the router inside ParentBasedSampler

The policy has two layers. `ParentBasedSampler` handles spans with a valid parent. Its root delegate chooses a ratio only when there is no valid parent. With the default parent branches, both local and remote children follow the parent's sampled flag. This means a heartbeat operation nested inside a sampled checkout remains sampled, even if independent heartbeat traces are disabled. The [parent sampler implementation](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/sampler/ParentBasedSampler.ts) makes that delegation explicit.

Use a small, bounded attribute vocabulary such as `checkout`, `heartbeat`, and `background`. These are application-defined values. Avoid raw URLs, user IDs, or arbitrary caller-provided strings as the policy key. Missing or unrecognized values should use a deliberate fallback.

Create an empty directory, install the dependencies, and save the following as `sampling.cjs`:

```sh
npm init -y
npm install --save-exact @opentelemetry/api@1.9.0 @opentelemetry/sdk-trace@2.12.1
```

```javascript
const assert = require('node:assert/strict');
const { ROOT_CONTEXT, trace, TraceFlags } = require('@opentelemetry/api');
const {
  TracerProvider, ParentBasedSampler, TraceIdRatioBasedSampler,
} = require('@opentelemetry/sdk-trace');

class OperationRoots {
  constructor(rates, fallback) {
    const make = rate => {
      if (!Number.isFinite(rate) || rate < 0 || rate > 1) {
        throw new RangeError('sampling ratio must be between 0 and 1');
      }
      return new TraceIdRatioBasedSampler(rate);
    };
    this.byOperation = new Map(Object.entries(rates).map(
      ([operation, rate]) => [operation, make(rate)]
    ));
    this.fallback = make(fallback);
  }
  shouldSample(context, traceId, name, kind, attributes, links) {
    const delegate = this.byOperation.get(attributes['app.operation'])
      ?? this.fallback;
    return delegate.shouldSample(context, traceId, name, kind, attributes, links);
  }
  toString() { return 'OperationRoots'; }
}

async function main() {
  // Endpoint ratios make this demonstration deterministic.
  const provider = new TracerProvider({
    sampler: new ParentBasedSampler({
      root: new OperationRoots({ checkout: 1, heartbeat: 0 }, 0),
    }),
  });
  const checkoutTracer = provider.getTracer('checkout-module');
  const workerTracer = provider.getTracer('worker-module');
  const checkout = checkoutTracer.startSpan('checkout', {
    attributes: { 'app.operation': 'checkout' },
  }, ROOT_CONTEXT);
  const heartbeat = workerTracer.startSpan('heartbeat', {
    attributes: { 'app.operation': 'heartbeat' },
  }, ROOT_CONTEXT);
  const child = workerTracer.startSpan('send heartbeat', {
    attributes: { 'app.operation': 'heartbeat' },
  }, trace.setSpan(ROOT_CONTEXT, checkout));
  const sampled = span => Boolean(span.spanContext().traceFlags & TraceFlags.SAMPLED);
  assert.equal(sampled(checkout), true);
  assert.equal(sampled(heartbeat), false);
  assert.equal(sampled(child), true);
  assert.equal(child.spanContext().traceId, checkout.spanContext().traceId);
  console.log('checkout=true heartbeat=false child=true');
  child.end(); checkout.end(); heartbeat.end();
  await provider.shutdown();
}
main().catch(error => { console.error(error); process.exitCode = 1; });
```

Run it with `node sampling.cjs`. The expected output is:

```text
checkout=true heartbeat=false child=true
```

This executable check uses ratios of zero and one so its outcome does not depend on random trace IDs. It creates spans through two tracers from the same provider, then proves that a child created through the worker tracer retains the checkout trace's decision. No exporter or backend is needed to inspect the sampled flag. The example uses explicit contexts because the standalone tracing package does not install automatic async context propagation.

## Set the actual rates

After the endpoint check passes, change the root delegate to the desired policy:

```javascript
root: new OperationRoots({ checkout: 0.5, heartbeat: 0.01, background: 0.05 }, 0.1)
```

Those fractions apply to new root traces in each category. They do not promise that precisely half of a small checkout batch will be sampled, nor that half of exported spans will come from checkout. Trace sizes and traffic mix affect the span totals. The [ratio sampler](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/sampler/TraceIdRatioBasedSampler.ts) decides deterministically from the trace ID; measure each category over many fresh root trace IDs.

The constructor validates the configuration before installing it. That turns non-numeric or out-of-range ratios into a startup error instead of silently selecting an unintended rate. Keep configuration parsing outside `shouldSample`; this callback executes during span creation and should perform only cheap local work.

`TraceIdRatioBased` is deprecated in the current OpenTelemetry specification, with compatibility requirements extending until at least January 1, 2027. This example deliberately uses the implementation available in the pinned SDK. Review supported sampler APIs when upgrading rather than substituting a specification name that your installed package does not export. See the [sampling specification](https://opentelemetry.io/docs/specs/otel/trace/sdk/#traceidratiobased).

## Diagnose unexpected decisions

If every operation uses the fallback, inspect the attributes passed to `startSpan`. Calling `span.setAttribute('app.operation', 'checkout')` afterward is too late for this decision. The SDK passes initial attributes into the sampler during [span creation](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/Tracer.ts).

If a supposedly zero-rate operation is still sampled, first inspect its parent. Continuing a sampled upstream trace is expected with this composition. Conversely, a checkout child under an unsampled parent stays unsampled even when checkout roots use a ratio of one. Do not clear the real parent merely to force the root branch; that would disconnect the operation from its trace.

If production spans never reach this policy, confirm that the application or instrumentation uses this provider. The sample obtains tracers directly for isolation; application initialization must wire the configured provider into the tracing setup it actually uses. Finally, sampled spans still need a span processor and exporter to reach a backend. The local check validates routing and inheritance, not network export.
