# How to Test All Five ParentBased Sampler Branches with Local and Remote Span Contexts

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, JavaScript, Sampling, Testing

Description: Build a deterministic JavaScript test matrix for all five ParentBased sampler branches, including invalid-parent and sampled-link controls.

A parent-based sampler selects one of five delegates: root, sampled remote parent, unsampled remote parent, sampled local parent, and unsampled local parent. A test that checks only the final sampled decision cannot prove that selection is correct. Both sampled-parent delegates usually return the same decision, so swapping them can leave such a test green.

Use a named delegate for each branch, assert which delegate ran, and separately check the default decisions. That gives you a small regression test for configuration builders without creating an HTTP server, Collector, or tracing backend.

This example was run with Node.js 24, `@opentelemetry/api` **1.9.0**, and the released `@opentelemetry/sdk-trace` **2.12.1** package. The package name is intentional: the pinned release publishes its tracing SDK under that name. [Pinned package metadata](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/package.json)

## Define the matrix before the test

For a parent-based sampler with an always-off root and default parent delegates, expect:

| Parent validity | Remote | Sampled bit | Selected delegate | Decision |
| --- | --- | --- | --- | --- |
| Absent or invalid | Irrelevant | Irrelevant | `root` | Drop |
| Valid | true | Set | `remoteParentSampled` | Record and sample |
| Valid | true | Unset | `remoteParentNotSampled` | Drop |
| Valid | false | Set | `localParentSampled` | Record and sample |
| Valid | false | Unset | `localParentNotSampled` | Drop |

The root policy is your choice. The four parent defaults follow the parent's sampled bit. Remote versus local comes from the parent `SpanContext`; it does not come from the child span's `SpanKind`. [ParentBased specification](https://opentelemetry.io/docs/specs/otel/trace/sdk/#parentbased)

## Assert routing and decisions

Install the pinned packages in an empty directory:

```bash
npm init -y
npm install --save-exact @opentelemetry/api@1.9.0 @opentelemetry/sdk-trace@2.12.1
```

Save this as `parent-branches.cjs`:

```javascript
const assert = require('node:assert/strict');
const { ROOT_CONTEXT, SpanKind, TraceFlags, trace } = require('@opentelemetry/api');
const {
  AlwaysOffSampler, ParentBasedSampler, SamplingDecision,
} = require('@opentelemetry/sdk-trace');

const traceId = '94df63b03874c83da3cc8e207789df94';
const spanId = '17fb4659f79f7ca2';
const DROP = SamplingDecision.NOT_RECORD;
const KEEP = SamplingDecision.RECORD_AND_SAMPLED;
const calls = [];

function parent(isRemote, sampled) {
  return trace.setSpanContext(ROOT_CONTEXT, {
    traceId, spanId, isRemote,
    traceFlags: sampled ? TraceFlags.SAMPLED : TraceFlags.NONE,
  });
}

function marker(name, decision) {
  return {
    shouldSample() {
      calls.push(name);
      return { decision, attributes: { 'test.branch': name } };
    },
    toString() { return name; },
  };
}

const decisions = {
  root: DROP,
  remoteParentSampled: KEEP,
  remoteParentNotSampled: DROP,
  localParentSampled: KEEP,
  localParentNotSampled: DROP,
};
const sampler = new ParentBasedSampler(Object.fromEntries(
  Object.entries(decisions).map(([name, decision]) => [name, marker(name, decision)])
));
const cases = [
  ['root', ROOT_CONTEXT],
  ['remoteParentSampled', parent(true, true)],
  ['remoteParentNotSampled', parent(true, false)],
  ['localParentSampled', parent(false, true)],
  ['localParentNotSampled', parent(false, false)],
];

function sample(target, context, links = []) {
  return target.shouldSample(context, traceId, 'work', SpanKind.INTERNAL, {}, links);
}

for (const [branch, context] of cases) {
  calls.length = 0;
  const result = sample(sampler, context);
  assert.deepEqual(calls, [branch]);
  assert.equal(result.attributes['test.branch'], branch);
  assert.equal(result.decision, decisions[branch]);
  console.log(branch, 'OK');
}

const invalid = trace.setSpanContext(ROOT_CONTEXT, {
  traceId: '0'.repeat(32), spanId, isRemote: true, traceFlags: TraceFlags.SAMPLED,
});
for (const [context, links] of [
  [invalid, []],
  [ROOT_CONTEXT, [{ context: trace.getSpanContext(parent(true, true)) }]],
]) {
  calls.length = 0;
  assert.equal(sample(sampler, context, links).decision, DROP);
  assert.deepEqual(calls, ['root']);
}

const defaults = new ParentBasedSampler({ root: new AlwaysOffSampler() });
for (const [branch, context] of cases) {
  assert.equal(sample(defaults, context).decision, decisions[branch]);
}
console.log('invalid parent, sampled link, and default decisions OK');
```

Execute it directly:

```bash
node parent-branches.cjs
```

Expect five branch lines followed by the final control-check line. All assertions passed in the local run. The test uses the SDK's actual `ParentBasedSampler`; only the delegates are test doubles. JavaScript names the drop decision `NOT_RECORD` and the sampled decision `RECORD_AND_SAMPLED`. These are the language API names, not the specification's literal enum spellings. [Pinned sampler interface](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/Sampler.ts)

## Why the context construction matters

Every case begins with `ROOT_CONTEXT`, then explicitly attaches the intended parent. This prevents an active span left behind by another test from selecting a different branch. Passing context directly also means this unit test needs no registered context manager.

`trace.setSpanContext()` supplies a non-recording wrapper around the identifiers and flags. That wrapper is sufficient for sampling: parent-based routing reads its context, not whether the wrapper can record events. The test therefore does not need to manufacture a real parent span or export it. [Context utility implementation](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/api/src/trace/context-utils.ts)

The invalid-parent case is deliberately sampled and remote but has an all-zero trace ID. It must still select the root delegate. This catches tests that confuse the presence of an object with a valid parent. The sampled-link control checks another boundary: a link to a sampled span is not itself a parent. A custom root sampler can inspect links, but parent-based routing still selects the root branch for this case. [Pinned branch implementation](https://github.com/open-telemetry/opentelemetry-js/blob/v2.12.1/packages/sdk-trace/src/sampler/ParentBasedSampler.ts)

## Use the test at the right layer

Replace the literal configuration object with your application's sampler factory to validate that factory's wiring. Keep branch names distinct even when delegates return identical decisions. As a deliberate failure check, temporarily swap the local and remote sampled delegates; the branch assertions should fail.

This test establishes synchronous sampler routing and default policy. It does not establish that HTTP headers are extracted correctly, that asynchronous work preserves context, or that an exporter delivers spans. Add a separate integration check for the boundary you actually use, then inspect the resulting child span's trace ID and sampled bit. Keeping those checks distinct makes a failure actionable: routing failures point to the sampler configuration, while propagation failures point to the context reaching it.
