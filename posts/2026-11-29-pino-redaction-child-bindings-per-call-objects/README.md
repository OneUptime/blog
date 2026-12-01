# How to Verify Pino Redaction Covers Child Logger Bindings as Well as Per-Call Objects

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Node.js, Logging, Security

Description: Test inherited Pino redaction across child bindings, per-call objects, and grandchildren, including raw-line checks and child policy override pitfalls.

Child logger bindings are attached to every log line, so a missed credential in a binding can leak repeatedly even when per-call objects are redacted correctly. Test both entry points, including grandchildren and any child-specific redaction overrides.

The example below uses Pino 10.4.0 and captures raw emitted lines. It keeps binding fields and per-call fields in different namespaces so the test cannot hide one value behind a duplicate JSON key.

## Build a three-location fixture

Pino's [child logger API](https://github.com/pinojs/pino/blob/v10.4.0/docs/api.md#loggerchildbindings-options--logger) describes bindings as fields included on every line from the child. A root redaction policy can cover those bindings and later log-call objects.

Install `pino@10.4.0` in a test project, save this as `binding-test.cjs`, and run it with Node:

```javascript
const assert = require('node:assert/strict');
const pino = require('pino');
const raw = [];
const log = pino({
  base: null, timestamp: false,
  redact: {
    paths: ['auth.token', 'request.token', 'job.token'],
    censor: '[MASKED]'
  }
}, { write(line) { raw.push(line); } });
const child = log.child({ auth: { token: 'SECRET_BINDING' }, requestId: 'r-17' });
child.info({ request: { token: 'SECRET_CALL' } }, 'first');
child.info({ request: { token: 'SECRET_SECOND' } }, 'second');
const grandchild = child.child({ job: { token: 'SECRET_JOB' } });
grandchild.info({ request: { token: 'SECRET_THIRD' } }, 'third');
assert.equal(raw.length, 3);
for (const line of raw) {
  assert.ok(!line.includes('SECRET_'));
  const row = JSON.parse(line);
  assert.equal(row.auth.token, '[MASKED]');
  assert.equal(row.request.token, '[MASKED]');
  assert.equal(row.requestId, 'r-17');
}
assert.equal(JSON.parse(raw[2]).job.token, '[MASKED]');
console.log('binding and per-call redaction passed');
```

The fixture requires the binding token to be masked on all three lines, each per-call token to be masked, and the grandchild token to be masked on its line. The harmless request ID confirms that useful bindings survived.

Checking the raw line before parsing matters. JSON can contain duplicate property names, and a parser may expose only the last value. If a raw sensitive binding and a masked per-call field use the same key, inspecting the parsed object alone can overlook the earlier plaintext occurrence. A raw canary search and structured assertions complement each other.

## Understand when bindings are processed

Pino precomputes child bindings when creating the child. The [binding serialization implementation](https://github.com/pinojs/pino/blob/v10.4.0/lib/tools.js) applies matching serializers and redaction stringifiers to that data. Per-call objects take their own serialization path when the log method runs.

This timing matters for serializers that read mutable state. A serializer applied to a child binding does not rerun for every message from that child. If a value must be derived per event, pass it with the log call and test that path separately.

Do not mutate the original binding object and assume a previously created child logger will pick up a new policy or new value. Build the desired logging context deliberately and capture the resulting output to verify it.

## Audit child-level overrides

The [child options reference](https://github.com/pinojs/pino/blob/v10.4.0/docs/api.md#optionsredact-array--object) states that a child's `redact` option overrides the parent's configuration. It is not an automatic union of path lists. An empty list removes the inherited redaction setting for the child's newly processed values.

If an application module supplies its own child policy, test that exact construction. For example, a child policy containing only `request.token` no longer provides `auth.token` coverage for a new binding introduced at that child. Prefer a shared full policy definition when multiple modules need the same redaction contract.

Already serialized ancestor bindings are a separate case. Adding a stricter policy at a descendant is not a reliable way to repair an ancestor binding that was captured without protection. Put the policy in place before creating secret-bearing context, and avoid binding raw credentials in the first place.

## Extend the test to real context creation

Exercise the same logger factory used by request handlers, background jobs, and message consumers. Include optional credentials, absent nested objects, serializer-renamed properties, and repeated calls. If a module uses `setBindings`, test it too; the API warns that it can add duplicate keys rather than replacing existing bindings.

Keep secrets out of message strings and error objects unless those representations have their own policy. The three structured paths in this example do not scrub arbitrary text under `msg` or `err.message`.

Finally, run the fixture after a Pino upgrade, a serializer change, or a logger-factory refactor. Preserve a stable harmless identifier in each case and assert the output count. Those controls distinguish successful masking from a test that stopped producing logs altogether.
