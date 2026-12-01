# How to Audit Per-Signal TLS and Compression Settings When JavaScript Traces Work but Logs Fail

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, JavaScript, TLS, Troubleshooting

Description: Audit JavaScript OTLP exporter versions, signal overrides, TLS credentials, and compression when traces arrive but logs fail.

A successful trace export proves that one exporter can reach its destination. Your log exporter may use another package, endpoint, certificate, or compression setting. JavaScript also had a historical configuration bug that made some log settings follow trace settings.

This guide covers **Node.js exporters**. Browser exporters do not use this Node environment and certificate-file configuration. The implementation details below are checked against OTLP packages **0.301.2**, with older release boundaries called out explicitly.

## Establish the version and transport

Record the resolved versions from the deployed lockfile, including `@opentelemetry/otlp-exporter-base`, `@opentelemetry/otlp-grpc-exporter-base`, and both signal exporters. Checking only the application's top-level SDK version can miss a different dependency tree.

Two releases matter:

- **0.54.0** fixed signal-specific compression, client certificate/key, and gRPC insecure settings that could incorrectly use trace-specific variables for metrics or logs. The 0.53.0 gRPC source also reads the trace CA variable in its shared credential helper. [Release notes](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md#0540), [0.53.0 implementation](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.53.0/experimental/packages/otlp-grpc-exporter-base/src/util.ts).
- **0.207.0** added certificate environment-variable handling to Node HTTP exporters. A release containing the earlier fix does not necessarily support HTTP certificate variables. [0.207.0 release notes](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.207.0/experimental/CHANGELOG.md#02070).

If affected, upgrade the compatible SDK/exporter dependency set using its migration guidance. Do not make logs depend on trace-prefixed variables as a permanent workaround.

Identify the actual import: `exporter-logs-otlp-grpc` uses gRPC; `exporter-logs-otlp-proto` uses HTTP/protobuf; `exporter-logs-otlp-http` uses HTTP/JSON. An explicitly constructed exporter keeps its transport even if `OTEL_EXPORTER_OTLP_LOGS_PROTOCOL` names another one. [Protobuf constructor](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/exporter-logs-otlp-proto/src/platform/node/OTLPLogExporter.ts), [JSON constructor](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/exporter-logs-otlp-http/src/platform/node/OTLPLogExporter.ts).

## Inventory configuration without exposing credentials

Run this inside the same container, with the application's environment, working directory, and operating-system user. It prints configuration presence and file readability without printing endpoints, headers, paths, or key contents:

```bash
node --input-type=module <<'JS'
import { accessSync, constants } from 'node:fs';
const allowed = {
  PROTOCOL: ['grpc', 'http/protobuf', 'http/json'],
  COMPRESSION: ['none', 'gzip'],
  INSECURE: ['true', 'false'],
};
const suffixes = ['ENDPOINT', 'PROTOCOL', 'COMPRESSION', 'CERTIFICATE',
  'CLIENT_CERTIFICATE', 'CLIENT_KEY', 'INSECURE', 'HEADERS'];
for (const signal of ['', 'TRACES_', 'METRICS_', 'LOGS_']) {
  for (const suffix of suffixes) {
    const key = `OTEL_EXPORTER_OTLP_${signal}${suffix}`;
    const value = process.env[key]?.trim();
    let status = value ? 'set (value hidden)' : 'unset';
    if (value && allowed[suffix]?.includes(value)) status = value;
    if (value && ['CERTIFICATE', 'CLIENT_CERTIFICATE', 'CLIENT_KEY'].includes(suffix)) {
      try {
        accessSync(value, constants.R_OK);
        status = 'readable file';
      } catch {
        status = 'unreadable file';
      }
    }
    console.log(`${key}: ${status}`);
  }
}
JS
```

This is an inventory, not a dump of effective exporter state. Inspect endpoint values privately and compare constructor arguments too. A mounted file can be readable but expired, malformed, or intended for another endpoint.

## Reconstruct each exporter's effective settings

For valid endpoint and compression settings in 0.301.2, constructor options take priority, then the signal environment variable, then the generic variable, then defaults. Compression accepts `gzip` and `none`; its default is `none`. An invalid environment compression value warns and falls back, so a typo is not an explicit disable. [Compression parser](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/configuration/shared-env-configuration.ts), [constructor precedence](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/configuration/shared-configuration.ts).

| Setting | Node HTTP | Node gRPC |
| --- | --- | --- |
| Generic endpoint | Appends `v1/logs` for logs | Uses the gRPC destination |
| Log-specific endpoint or constructor `url` | Must contain the complete HTTP log path | Do not add `/v1/logs` |
| TLS selection | `https:` selects TLS | Without explicit credentials, `https:`/`http:` overrides `INSECURE`; a schemeless target consults it |
| Certificate variables | Configure the default HTTPS agent in supported versions | Configure channel credentials unless supplied in code |

These endpoint and transport distinctions follow the [OTLP specification](https://opentelemetry.io/docs/specs/otel/protocol/exporter/) and [JavaScript gRPC resolver](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/otlp-grpc-exporter-base/src/configuration/otlp-grpc-env-configuration.ts). `INSECURE=true` means plaintext gRPC here; it is not a certificate-verification bypass for HTTPS.

For certificates, `LOGS_CERTIFICATE` selects the server trust material; `LOGS_CLIENT_CERTIFICATE` and `LOGS_CLIENT_KEY` select the client identity for mTLS. Each falls back independently to its generic counterpart. Check the client pair together: setting only a log-specific certificate can accidentally combine it with a generic key. [HTTP file resolution](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-env-configuration.ts).

Inspect code for two overrides:

- gRPC `credentials` replaces environment-derived credentials. [Credential precedence](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/otlp-grpc-exporter-base/src/configuration/otlp-grpc-configuration.ts).
- HTTP `httpAgentOptions`, including a custom factory, replaces the environment-derived agent configuration. Even explicit `keepAlive` can take this path. Supply the required TLS options through that agent or remove the unnecessary override; environment CA/key settings are not merged into it. [Option conversion](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/convert-legacy-node-http-options.ts), [agent selection](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-configuration.ts).

## Repair logs and verify delivery

For an environment-configured HTTP exporter, a private-CA log destination could use:

```bash
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT='https://logs.example.com:4318/v1/logs'
export OTEL_EXPORTER_OTLP_LOGS_CERTIFICATE='/etc/otel/logs-ca.pem'
export OTEL_EXPORTER_OTLP_LOGS_COMPRESSION='gzip'
# Set both only when this destination requires mTLS:
export OTEL_EXPORTER_OTLP_LOGS_CLIENT_CERTIFICATE='/etc/otel/logs-client.pem'
export OTEL_EXPORTER_OTLP_LOGS_CLIENT_KEY='/etc/otel/logs-client-key.pem'
```

Replace the example destination and files with the approved configuration. Correct stale overrides at their deployment source and restart the application. Preserve intentional signal separation.

Exercise a real log record. For a standalone smoke project using Node **22.15.0+**, `@opentelemetry/api` **1.10.0**, `@opentelemetry/sdk-logs` **3.1.1**, and `@opentelemetry/exporter-logs-otlp-proto` **0.301.2**, save this as `logs-smoke.mjs` and run `node logs-smoke.mjs`:

```javascript
import { LoggerProvider, BatchLogRecordProcessor } from '@opentelemetry/sdk-logs';
import { OTLPLogExporter } from '@opentelemetry/exporter-logs-otlp-proto';

const provider = new LoggerProvider({
  processors: [new BatchLogRecordProcessor({ exporter: new OTLPLogExporter() })],
});
const marker = `otlp-log-audit-${Date.now()}`;
try {
  provider.getLogger('transport-audit').emit({ body: marker });
  await provider.forceFlush({ timeoutMillis: 10000 });
  console.log('Search the destination for:', marker);
} finally {
  await provider.shutdown();
}
```

This uses the log environment configuration and waits for pending work. Process completion alone does not establish ingestion; find the marker at the destination. [Batch processor options](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/packages/sdk-logs/src/export/BatchLogRecordProcessorBase.ts), [LoggerProvider API](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/packages/sdk-logs/src/LoggerProvider.ts), [runtime requirements](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/packages/sdk-logs/package.json).

An HTTP 404 suggests the endpoint path; a certificate error points to trust, identity, or hostname validation. If TLS succeeds but compressed requests fail, repeat with only `OTEL_EXPORTER_OTLP_LOGS_COMPRESSION=none`, keeping payload and destination constant. A successful uncompressed run narrows the investigation to compression handling along the route; check receiver and proxy evidence before restoring gzip.

For gRPC, use the `-grpc` log exporter and its TLS endpoint, commonly port 4317, without an HTTP signal suffix. Repeat the marker check through the application's actual log pipeline, then confirm traces still arrive. If the standalone probe works but application logs do not, inspect logger-provider registration, processors, and the logging-library bridge next.

## References

- [Configuration rewrite and historical fix, #4971](https://github.com/open-telemetry/opentelemetry-js/pull/4971/files)
- [Node HTTP certificate environment support, #6015](https://github.com/open-telemetry/opentelemetry-js/pull/6015)
- [OTLP exporter configuration specification](https://opentelemetry.io/docs/specs/otel/protocol/exporter/)
