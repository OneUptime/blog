# How to Test That a Custom Head Sampler Uses the Original Span Name Before Instrumentation Renames It

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, JavaScript, Sampling

Description: Build a deterministic JavaScript test that captures the original name seen by a head sampler and proves that later span renaming changes export data without rerunning sampling.

A custom sampler matches `GET /checkout`, but requests to that route disappear. When you temporarily sample everything, the backend shows exactly that name. Both observations can be correct: instrumentation may start a span with `GET`, discover the route later, and rename the recording span before export.

The sampler sees the data present at span creation. The backend sees the data that survives until export. The [OpenTelemetry UpdateName documentation](https://opentelemetry.io/docs/specs/otel/trace/api/#updatename) explicitly distinguishes later name changes from the information available to a sampler.

This guide tests that timing with JavaScript SDK 2.12.1 and API 1.9.0. It simulates a delayed route resolution; it does not assume every HTTP instrumentation library uses these exact names.

## Observe both sides of the rename

Use two deterministic cases. First, accept only the final name, so the original name causes a drop. Second, accept the original name, so the span survives long enough to show its final exported name. This positive control matters: an empty exporter alone could indicate a missing processor or an unfinished span.

Create an empty directory and install the pinned dependencies:

```sh
npm init -y
npm install --save-exact @opentelemetry/api@1.9.0 @opentelemetry/sdk-trace@2.12.1
```

Save this as `rename-check.cjs`:

```javascript
const assert = require('node:assert/strict');
const { ROOT_CONTEXT, trace, SpanKind, TraceFlags } = require('@opentelemetry/api');
const {
  TracerProvider, SamplingDecision, SimpleSpanProcessor, InMemorySpanExporter,
} = require('@opentelemetry/sdk-trace');

class NameSampler {
  constructor(acceptedName) {
    this.acceptedName = acceptedName;
    this.seen = [];
  }
  shouldSample(context, traceId, name, kind, attributes, links) {
    this.seen.push({ name, route: attributes['http.route'] });
    return {
      decision: name === this.acceptedName
        ? SamplingDecision.RECORD_AND_SAMPLED
        : SamplingDecision.NOT_RECORD,
      traceState: trace.getSpanContext(context)?.traceState,
    };
  }
  toString() { return `NameSampler{${this.acceptedName}}`; }
}

async function runCase(rule, shouldExport) {
  const sampler = new NameSampler(rule);
  const exporter = new InMemorySpanExporter();
  const provider = new TracerProvider({
    sampler,
    spanProcessors: [new SimpleSpanProcessor({ exporter })],
  });
  try {
    const span = provider.getTracer('rename-fixture').startSpan('GET', {
      kind: SpanKind.SERVER,
      attributes: { 'http.request.method': 'GET' },
    }, ROOT_CONTEXT);
    assert.deepEqual(sampler.seen, [{ name: 'GET', route: undefined }]);
    assert.equal(Boolean(span.spanContext().traceFlags & TraceFlags.SAMPLED), shouldExport);

    // Simulate instrumentation resolving a route after span creation.
    span.updateName('GET /checkout');
    span.setAttribute('http.route', '/checkout');
    span.end();
    await provider.forceFlush();

    assert.equal(sampler.seen.length, 1);
    const finished = exporter.getFinishedSpans();
    assert.equal(finished.length, shouldExport ? 1 : 0);
    if (shouldExport) {
      assert.equal(finished[0].name, 'GET /checkout');
      assert.equal(finished[0].attributes['http.route'], '/checkout');
    }
    console.log(JSON.stringify({ rule, samplerSaw: sampler.seen[0].name,
      exported: finished.map(span => span.name) }));
  } finally {
    await provider.shutdown();
  }
}
(async () => {
  await runCase('GET /checkout', false);
  await runCase('GET', true);
})().catch(error => { console.error(error); process.exitCode = 1; });
```

Run `node rename-check.cjs`. The expected output is:

```json
{"rule":"GET /checkout","samplerSaw":"GET","exported":[]}
{"rule":"GET","samplerSaw":"GET","exported":["GET /checkout"]}
```

Both cases ran locally with the stated SDK versions. The assertions verify the name and missing route attribute at creation, the sampled flag, exactly one sampler invocation, and the final exported name and route in the positive case. No statistical sampling or network exporter is involved.

In this SDK version, `SimpleSpanProcessor` takes an options object containing `exporter`. Its [implementation](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/export/SimpleSpanProcessor.ts) exports sampled ended spans. The test flushes before reading the exporter, and reads before shutdown because [InMemorySpanExporter.shutdown](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/export/InMemorySpanExporter.ts) clears its stored spans.

## Why the two names disagree

The [tracer implementation](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/Tracer.ts) calls `shouldSample` with the `startSpan` name and initial attributes before constructing a recording span. A drop returns a non-recording span. Calling `updateName` on that object cannot turn it into a recorded span or recover attributes already discarded.

For a recording span, [Span.updateName](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/Span.ts) updates the name without invoking the sampler again. The first case therefore has nothing to export. The second exports `GET /checkout`, even though the sampler only saw `GET`.

The same timing issue applies to attributes. Adding `http.route` with `setAttribute` after creation makes it available on a recording span but does not make it available to the earlier sampling call. An exporter snapshot is consequently insufficient evidence for what the sampler could inspect.

## Adapt the test to your instrumentation

Keep the sampler's small observation record in a local integration test and trigger one known request through the real framework. Assert the actual initial name and attributes, then compare the exported span. Use a separate observation array per test and clear it between requests; the unbounded `seen` array is test scaffolding, not production instrumentation.

Start with a request that has no incoming trace context. If your application wraps the name sampler in `ParentBasedSampler` as its root policy, a valid parent can bypass the custom root rule. Test that inheritance separately. Otherwise, a correct parent decision can look like a failure in the name matcher.

Also confirm that the observed span is the server span you intended. Framework instrumentation may create additional handler spans whose names are known earlier. A test that matches any exported span can accidentally pass because a different span carries the route name.

## Choose a policy based on information available in time

For manual instrumentation, provide a stable name or a bounded application attribute in the `startSpan` options when that information is already known. For automatic instrumentation, verify the library's creation sequence before depending on a route attribute. A hook that merely edits an already-created span is too late to influence its head decision.

If the final route or completed operation outcome is essential to selection, consider whether a downstream tail-sampling policy fits the pipeline. It needs the relevant spans to reach it; it cannot restore spans that head sampling already discarded. The [OpenTelemetry sampling overview](https://opentelemetry.io/docs/concepts/sampling/) explains that distinction.

Keep the regression assertion on what `shouldSample` actually receives. That makes an instrumentation upgrade that changes initial names visible immediately, even when the backend's final names remain unchanged.
