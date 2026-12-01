# How to Remove Noisy Pino Headers While Masking Authorization with a Custom Serializer

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Node.js, Logging, Security

Description: Use a Pino request serializer to retain a small header set, mask authorization after serialization, and test the final JSON without mutating the request.

A request log rarely needs every incoming header. A small serializer can retain the operational fields you need, while a redaction rule masks the credential that remains in that selected shape. This keeps the policy understandable: selection decides which fields exist; redaction decides how the retained sensitive field is represented.

Use a new summary object rather than deleting properties from the live request. Request objects can still be needed by authentication middleware or application code after logging.

## Define the output shape first

For this example, keep the HTTP method, a request ID, and a masked authorization field. Omit cookies and user-agent data entirely. Leaving a masked authorization field can help distinguish a request that supplied credentials from one that did not, but omit the field too if that distinction is unnecessary.

Pino's [serializer API](https://github.com/pinojs/pino/blob/v10.4.0/docs/api.md#serializers-object) selects serializers by the top-level property name. A serializer registered as `req` runs for `log.info({ req })`; it does not automatically run for an object named `request`.

## Verify serialization followed by redaction

Install Pino 10.4.0 in a test project, save this as `serializer-test.cjs`, and run it with Node. It uses an in-memory destination so the assertions inspect the final JSON:

```javascript
const assert = require('node:assert/strict');
const pino = require('pino');
const rows = [];
function requestSummary(req) {
  if (!req || typeof req !== 'object') return {};
  const h = req.headers || {};
  return {
    method: req.method,
    headers: {
      authorization: h.authorization,
      'x-request-id': h['x-request-id']
    }
  };
}
const log = pino({
  base: null, timestamp: false,
  serializers: { req: requestSummary },
  redact: { paths: ['req.headers.authorization'], censor: '[MASKED]' }
}, { write(line) { rows.push(JSON.parse(line)); } });
const req = {
  method: 'GET',
  headers: {
    authorization: 'SECRET_AUTH',
    'x-request-id': 'request-17',
    cookie: 'SECRET_COOKIE',
    'user-agent': 'noisy-agent'
  }
};
log.info({ req }, 'request received');
log.info({ req: null }, 'missing request');
assert.equal(rows.length, 2);
assert.deepEqual(rows[0].req, {
  method: 'GET',
  headers: { authorization: '[MASKED]', 'x-request-id': 'request-17' }
});
assert.deepEqual(rows[1].req, {});
assert.equal(req.headers.authorization, 'SECRET_AUTH');
assert.ok(!JSON.stringify(rows).includes('SECRET_'));
console.log('serializer and redaction passed');
```

The exact-object assertion proves that noisy headers disappeared while the request ID survived. It also proves the authorization field was masked after the serializer constructed the selected shape. Pino's [serialization implementation](https://github.com/pinojs/pino/blob/v10.4.0/lib/tools.js) applies the matching serializer before its redaction-aware stringifier.

The null case checks a routine boundary condition. Pino expects serializers to return a JSON-compatible value and avoid throwing. In a real integration, define the accepted input type and keep the serializer small; avoid network calls or expensive work in a function that runs during logging.

## Keep the path aligned with the serializer

If you rename the returned `headers` object to `requestHeaders`, the old `req.headers.authorization` path no longer reaches the value. Change the path and regression fixture in the same edit. Test against the output shape, not the shape of the original HTTP request.

This example accepts lowercase header names, matching Node's normal incoming `headers` object. If your application creates mixed-case objects, normalize them deliberately or include the required exact-case paths. A JavaScript lookup for `authorization` does not find a property called `Authorization`.

Pino's [redaction documentation](https://github.com/pinojs/pino/blob/v10.4.0/docs/redaction.md) also supports removal. One redaction options object has one `remove` setting, so a serializer is useful when you want to omit several fields but mask a particular retained field. Keep that split visible in tests.

## Check framework wrappers separately

The example configures plain Pino. A wrapper such as an HTTP logging middleware can apply its own standard request serializer, rename fields, or pass an already serialized request to a custom callback. Check the wrapper's documented input contract before copying this function into its configuration.

Run the same synthetic request through the real middleware in a local test and capture its final destination output. Include automatically emitted completion logs as well as explicit application log calls. They may use different bindings or property names.

## Avoid restoring raw copies elsewhere

Do not spread the original request or all headers back into the returned object after building the summary. Likewise, a convenient `raw`, `original`, or JSON-string copy defeats the allow-list selection. Inspect message strings, errors, and child bindings for independent copies of the credential.

This policy intentionally omits the URL. If you add one, decide how query parameters and path identifiers should be handled; retaining only selected headers says nothing about secrets embedded in a URL. Add a unique synthetic canary for each additional representation and require its absence from the final JSON.

Keep the harmless-control assertions when extending the policy. A redaction test should establish both privacy behavior and that developers still receive the fields needed to connect related log events during an incident.
