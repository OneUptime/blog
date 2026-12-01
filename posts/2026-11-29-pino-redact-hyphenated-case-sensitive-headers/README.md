# How to Redact Hyphenated and Case-Sensitive Header Keys in Pino Logs

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Node.js, Logging, Security

Description: Match Pino redaction paths to hyphenated and case-sensitive header properties, then assert that emitted JSON masks secrets and preserves useful fields.

A header can be present in a log object and still escape a redaction rule because its property name does not match the configured path. Two common causes are a hyphenated name written with dot notation and a case mismatch such as `Authorization` versus `authorization`.

Pino's [redaction path reference](https://github.com/pinojs/pino/blob/v10.4.0/docs/redaction.md#path-syntax) specifies bracket notation for hyphenated properties and case-sensitive paths. Treat those paths as object-property lookups, not HTTP header comparisons.

## Match the object that reaches the logger

Node's normal incoming HTTP [headers object](https://nodejs.org/api/http.html#messageheaders) uses lowercase header names. An application-created object, a test fixture, or a custom serializer can use different casing. HTTP's case-insensitive header semantics do not make JavaScript property names case-insensitive.

For this object:

```javascript
const req = {
  headers: {
    authorization: 'SECRET_LOWER',
    Authorization: 'SECRET_UPPER',
    'x-api-key': 'SECRET_HYPHEN',
    'x-request-id': 'request-17'
  }
};
```

The three sensitive locations require these exact paths:

```javascript
const paths = [
  'req.headers.authorization',
  'req.headers.Authorization',
  'req.headers["x-api-key"]'
];
```

Do not add every imaginable capitalization blindly. Inspect the synthetic output from the actual request serializer and define the shapes your application supports. If the application normalizes names, test that normalization before relying on a lowercase-only policy.

## Test the emitted JSON

Create an empty test project and install the version you intend to deploy. This example was exercised with Pino 10.4.0:

```bash
npm install --save-exact pino@10.4.0
```

Save the following as `header-test.cjs` and run it with `node header-test.cjs`:

```javascript
const assert = require('node:assert/strict');
const pino = require('pino');
const lines = [];
const logger = pino({
  base: null,
  timestamp: false,
  redact: {
    paths: [
      'req.headers.authorization',
      'req.headers.Authorization',
      'req.headers["x-api-key"]'
    ],
    censor: '[MASKED]'
  }
}, { write(line) { lines.push(JSON.parse(line)); } });

const headers = {
  authorization: 'SECRET_LOWER',
  Authorization: 'SECRET_UPPER',
  'x-api-key': 'SECRET_HYPHEN',
  'x-request-id': 'request-17'
};
logger.info({ req: { headers } }, 'request received');
assert.equal(lines.length, 1);
for (const key of ['authorization', 'Authorization', 'x-api-key']) {
  assert.equal(lines[0].req.headers[key], '[MASKED]');
}
assert.equal(lines[0].req.headers['x-request-id'], 'request-17');
assert.equal(headers.authorization, 'SECRET_LOWER');
assert.ok(!JSON.stringify(lines).includes('SECRET_'));
console.log('header redaction passed');
```

The capture destination inspects the serialized record. Looking only at the original `headers` object would be misleading: redaction protects the emitted output, and the object can still contain the original value after logging.

The harmless request ID is a useful control. Its presence proves the test did not merely remove the entire request object or suppress the record. The output-count assertion prevents an empty capture from passing an absence check.

## Add a deliberate mismatch

Temporarily remove the uppercase path from the test policy. The test should fail because `Authorization` is no longer masked. Restore the path and verify the test passes again. This negative control demonstrates that the fixture actually exercises the case-sensitive branch.

Also test a missing `headers` object and a request with no credential. A production policy needs to handle ordinary requests as well as the synthetic secret-bearing case. If your serializer renames `req` to `request`, update the redaction path and its tests together.

## Check other representations

A path rule targets structured properties. It does not automatically remove the same credential embedded in `msg`, an error stack, a serialized JSON string, or Node's `rawHeaders` array. Either avoid logging those copies or apply a separate policy designed for their representation.

For a header that should not appear at all, Pino supports `remove: true` in the redaction options. Test for the property's absence instead of checking for a mask. Use a fixed initialization-time policy; the [Pino API](https://github.com/pinojs/pino/blob/v10.4.0/docs/api.md#redact-array--object) warns against accepting redaction paths from untrusted input.

Run the fixture with your actual serializers and transport configuration before deployment. A correct path in an isolated object is only useful when it matches the final object your logging pipeline serializes.
