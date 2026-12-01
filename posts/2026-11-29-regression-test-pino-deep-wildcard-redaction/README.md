# How to Regression-Test Deep Wildcard Redaction After a Pino Redaction Dependency Upgrade

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Node.js, Logging, Security

Description: Build a Pino upgrade regression corpus for deep wildcard paths, arrays, repeated calls, output preservation, and the resolved redaction dependency.

A dependency upgrade can change redaction behavior even when your logger configuration is unchanged. Keep a small test corpus that exercises the shapes your application emits, then run it against both the old and candidate lockfiles.

A historical [deep-wildcard issue](https://github.com/pinojs/redact/issues/19) reported failures with three or more consecutive wildcards and was closed through a fix. That report is a useful regression-test seed, not proof that a current release is broken. The examples below passed with Pino 10.4.0 and `@pinojs/redact` 0.4.0.

## Record the resolved versions

Inspect the dependency tree in the application directory:

```bash
npm ls pino @pinojs/redact fast-redact --all
```

Keep this output with the test result. Pino 10.4.0's [package manifest](https://github.com/pinojs/pino/blob/v10.4.0/package.json) names `@pinojs/redact` as its dependency. Older Pino versions may have a different redaction engine, so recording only the top-level application version is insufficient.

Run the baseline and candidate in separate checkouts or clean installations using their own lockfiles. An uncommitted dependency resolution change can invalidate the comparison even if both directories have the same `package.json`.

## Exercise multiple levels and representations

Save this as `deep-redaction.cjs`. It captures Pino's emitted JSON, includes an object case and an array case, and logs each input twice:

```javascript
const assert = require('node:assert/strict');
const pino = require('pino');
const cases = [
  { a: { b: { c: { token: 'SECRET_OBJECT', keep: 17 } } } },
  { a: [{ b: { token: 'SECRET_ARRAY', keep: 17 } }] },
  { a: { b: { c: { keep: 17 } } } }
];
function leaves(value, key) {
  if (!value || typeof value !== 'object') return [];
  return Object.entries(value).flatMap(([k, v]) =>
    k === key ? [v] : leaves(v, key));
}
for (const [index, payload] of cases.entries()) {
  const original = JSON.stringify(payload);
  const rows = [];
  const log = pino({
    base: null, timestamp: false,
    redact: { paths: ['payload.*.*.*.token'], censor: '[MASKED]' }
  }, { write(line) { rows.push(JSON.parse(line)); } });
  log.info({ caseId: index, payload });
  log.info({ caseId: index, payload });
  assert.equal(rows.length, 2);
  for (const row of rows) {
    assert.equal(row.caseId, index);
    assert.deepEqual(leaves(row.payload, 'keep'), [17]);
    assert.deepEqual(leaves(row.payload, 'token'), index < 2 ? ['[MASKED]'] : []);
    assert.ok(!JSON.stringify(row).includes('SECRET_'));
  }
  assert.equal(JSON.stringify(payload), original);
}
console.log('deep wildcard cases passed');
```

Run it with `node deep-redaction.cjs`. The [redaction package reference](https://github.com/pinojs/redact/blob/v0.4.0/README.md) describes supported object, array, and wildcard paths. Each wildcard position in this policy accounts for one property level; it is not a recursive search for every `token` anywhere in the record.

The assertions check more than secret absence. They require both output records, the expected mask, an unchanged harmless value, and preservation of the source object. These checks catch accidental record suppression, broad object removal, and state that leaks between repeated calls.

## Include boundaries around the intended depth

Add a token one level shallower and one level deeper than your policy. Decide whether those shapes are valid application inputs. If they are, add explicit additional paths and require masking. If they are not, reject or reshape them before logging; do not silently assume an exact-depth wildcard protects them.

Also add missing properties, empty arrays, null branches, several sibling secrets, hyphenated keys, and differently cased names. Use distinct synthetic canaries so a failure identifies the missed branch. Keep the corpus small and explain why each case belongs in it.

When you use a censor function, assert the function's output and the path information it receives. When you use `remove: true`, assert key absence while preserving neighboring fields. A test written only for a fixed string replacement does not establish either behavior.

## Test the logger integration too

A direct call to the redaction package can isolate a traversal bug, but the application ultimately depends on the logger's output. Retain an integration case with your real serializers, child bindings, and log-call shape. Inspect the final JSON before a pretty printer or downstream collector changes it.

If the candidate fails, preserve the failing fixture and resolved package versions before changing the policy. Reduce it to the smallest input that demonstrates the difference, then compare upstream fixes or a supported version. Avoid broadening wildcards merely to make the test green: first verify that the new policy still preserves the operational fields your queries need.
