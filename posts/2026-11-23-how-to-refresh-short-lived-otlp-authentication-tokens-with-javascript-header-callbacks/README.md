# How to Refresh Short-Lived OTLP Authentication Tokens with JavaScript Header Callbacks

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, JavaScript, Authentication

Description: Refresh expiring OTLP HTTP credentials with async JavaScript header callbacks, shared token caching, bounded requests, and explicit failure handling.

An exporter can work at startup and begin returning HTTP 401 after its access token expires. Constructing a static authorization header once captures that token string. Obtaining a replacement elsewhere does not update the captured header.

JavaScript OTLP exporters gained an asynchronous `headers` factory in experimental release **0.208.0**. The [release notes](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md#02080) describe a callback evaluated before each export. Check the installed exporter and its dependencies in your lockfile; older versions do not have this contract.

## Keep the callback contract narrow

This guide uses the Node.js [HTTP/protobuf trace exporter](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.208.0/experimental/packages/exporter-trace-otlp-proto/README.md). Configure its complete trace URL, including `/v1/traces`. Do not transfer HTTP header configuration directly to a gRPC exporter, which has separate metadata and credential options.

The callback returns `Promise<Record<string, string>>`. Upstream explicitly requires that it **must not throw**. It supplies headers; it does not implement OAuth, interpret token expiry, or receive a rejected HTTP response. See the [configuration type](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.208.0/experimental/packages/otlp-exporter-base/src/configuration/legacy-base-configuration.ts) and [factory definition](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.208.0/experimental/packages/otlp-exporter-base/src/configuration/otlp-http-configuration.ts).

## Acquire a token with a separate deadline

The following server-side example assumes an OAuth client-credentials endpoint supporting HTTP Basic client authentication and returning `access_token`, `token_type: "Bearer"`, and numeric `expires_in`. Supply the four custom environment variables through your secret/configuration system. They are application settings, not built-in OpenTelemetry variables. Add provider-required scopes or audience parameters according to that provider's documentation.

```javascript
// Put both JavaScript blocks in your telemetry initialization module.
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-proto';

function required(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

const tokenUrl = new URL(required('OTLP_TOKEN_URL'));
const tracesUrl = new URL(required('OTLP_TRACES_URL'));
if (tokenUrl.protocol !== 'https:' || tracesUrl.protocol !== 'https:') {
  throw new Error('Token and telemetry endpoints must use HTTPS');
}
const clientId = required('OTLP_CLIENT_ID');
const clientSecret = required('OTLP_CLIENT_SECRET');
const formEncode = value => new URLSearchParams({ v: value }).toString().slice(2);
const basic = Buffer.from(
  `${formEncode(clientId)}:${formEncode(clientSecret)}`
).toString('base64');

async function requestToken() {
  const startedAt = Date.now();
  const response = await fetch(tokenUrl, {
    method: 'POST',
    redirect: 'error',
    headers: { authorization: `Basic ${basic}` },
    body: new URLSearchParams({ grant_type: 'client_credentials' }),
    signal: AbortSignal.timeout(3000),
  });
  if (!response.ok) throw new Error('Token endpoint rejected request');
  const body = await response.json();
  if (typeof body.access_token !== 'string' ||
      !/^[A-Za-z0-9._~+/-]+=*$/.test(body.access_token) ||
      String(body.token_type).toLowerCase() !== 'bearer' ||
      typeof body.expires_in !== 'number' ||
      !Number.isFinite(body.expires_in) || body.expires_in <= 30) {
    throw new Error('Invalid token response or insufficient lifetime');
  }
  return {
    token: body.access_token,
    usableUntil: startedAt + body.expires_in * 1000 - 30_000,
  };
}
```

The encoding of Basic credentials and the client-credentials grant follow [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749#section-2.3.1). Renewing this grant means requesting another access token; it does not require an OAuth refresh token. This example reserves 30 seconds for clock and delivery uncertainty, so adapt that margin if your provider issues very short tokens.

Use a Node.js runtime supported by your installed SDK with built-in `fetch` and [`AbortSignal.timeout`](https://nodejs.org/api/globals.html#static-method-abortsignaltimeoutdelay). Give token acquisition its own deadline: in the [0.208.0 Node transport](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.208.0/experimental/packages/otlp-exporter-base/src/transport/http-exporter-transport.ts), headers are awaited before the HTTP send starts. Exporter timeout settings are not a substitute for bounding your credential lookup.

## Cache credentials and share each refresh

Continue the same module with:

```javascript
let cached;
let pending;
let retryAfter = 0;

async function authHeaders() {
  if (!cached || Date.now() >= cached.usableUntil) {
    if (!pending && Date.now() >= retryAfter) {
      pending = requestToken()
        .then(value => { cached = value; })
        .catch(() => {
          retryAfter = Date.now() + 5000;
          console.warn('OTLP credential renewal failed');
        })
        .finally(() => { pending = undefined; });
    }
    if (pending) await pending;
  }
  const usable = cached && Date.now() < cached.usableUntil;
  return { authorization: usable ? `Bearer ${cached.token}` : '' };
}

// Fail initial setup explicitly rather than starting with missing credentials.
cached = await requestToken();
export const traceExporter = new OTLPTraceExporter({
  url: tracesUrl.href,
  timeoutMillis: 10_000,
  headers: authHeaders,
});
```

Pass `traceExporter` to your existing SDK or span processor. Concurrent exports await one token request, and later exports reuse the cache. A failed renewal introduces a five-second cooldown and emits a fixed message without credentials or response bodies. Use your initialization error policy for the initial acquisition failure.

Remove competing authorization entries from `OTEL_EXPORTER_OTLP_HEADERS` and signal-specific header settings. The exporter [merges configured and fallback headers](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.208.0/experimental/packages/otlp-exporter-base/src/configuration/otlp-http-configuration.ts); keeping authentication in one place avoids stale values and differently capitalized duplicates.

The empty-header fallback requires an ingestion endpoint that rejects missing credentials. It does not cancel an export or preserve its batch. If renewal remains unavailable, exports can fail and telemetry can be lost. The [0.208.0 HTTP retry classifier](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.208.0/experimental/packages/otlp-exporter-base/src/is-export-retryable.ts) excludes 401 and 403. Fix credentials before the next batch rather than assuming a rejected batch will automatically refresh and replay.

## Verify across the expiration boundary

In staging, emit identifiable test spans before and after at least two token lifetimes. Verify destination arrival and successful authentication after each renewal. Track token-request counts and durations without logging token values: many simultaneous exports should cause one renewal per process, not one per batch.

Then make the staging token endpoint unavailable. Confirm acquisition respects its deadline, warnings follow the cooldown, the callback resolves without rejecting, and ingestion refuses the empty credential. Restore access and verify a later export renews successfully. An issued but incorrectly scoped or revoked token can still produce 401/403; compare audience, scopes, and backend authorization rather than rebuilding the exporter repeatedly.

## References

- [JavaScript experimental changelog](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md)
- [Header callback implementation change](https://github.com/open-telemetry/opentelemetry-js/pull/5994)
- [OAuth client-credentials grant](https://www.rfc-editor.org/rfc/rfc6749#section-4.4)
