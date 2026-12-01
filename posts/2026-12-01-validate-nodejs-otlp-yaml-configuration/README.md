# Validate Node.js OTLP Signals After Moving SDK Settings to YAML

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Node.js, YAML, Troubleshooting

Description: Validate Node.js declarative SDK configuration with explicit per-signal endpoints, a local Collector, and matching trace, metric, and log markers.

Moving OpenTelemetry settings into YAML can leave an application running normally while one telemetry signal disappears. A valid file proves that the configuration can be parsed. It does not prove that the SDK created every provider or that the destination received its data.

Use a small, repeatable test that emits all three signals and checks their contents at the receiver. This walkthrough uses Node.js **22.15.0 or newer**, `@opentelemetry/sdk-node` and `@opentelemetry/configuration` **0.301.2**, API **1.10.0**, and Collector **0.166.0**. These are a compatible pinned set, not instructions to mix versions into an older SDK installation. See the [SDK package metadata](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/package.json) and [Collector release](https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0).

## Verify how your application loads YAML

In this SDK version, `startNodeSdk()` checks `OTEL_CONFIG_FILE` and starts from that file. The older `new NodeSDK(...).start()` path does not become declarative merely because the variable exists. Replace the initialization path deliberately, and initialize only once before loading instrumented application modules. The [startup implementation](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/src/start.ts) and [NodeSDK class](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/src/sdk.ts) show the distinction.

The configuration package is experimental and supports file formats `1.0` and `1.1` in this release. Its [parser documentation](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/configuration/README.md) also links to the per-field support matrix. Check actual implementation support when migrating advanced settings.

```mermaid
flowchart LR
    Y[SDK YAML] --> I[startNodeSdk]
    I --> T[Tracer provider and processor]
    I --> M[Meter provider and reader]
    I --> L[Logger provider and processor]
    T --> CT[Collector traces pipeline]
    M --> CM[Collector metrics pipeline]
    L --> CL[Collector logs pipeline]
```

## Build a local test with explicit signal endpoints

Create a separate directory and install the pinned packages:

```bash
mkdir otel-yaml-smoke
cd otel-yaml-smoke
npm init -y
npm install --save-exact @opentelemetry/api@1.10.0 \
  @opentelemetry/sdk-node@0.301.2 \
  @opentelemetry/configuration@0.301.2
```

Save this as `sdk.yaml`. It sends synthetic data over loopback using HTTP/JSON so requests are easy to inspect:

```yaml
file_format: "1.1"
resource:
  attributes:
    - name: service.name
      value: yaml-migration-smoke
tracer_provider:
  sampler:
    always_on: {}
  processors:
    - batch:
        exporter:
          otlp_http:
            endpoint: http://127.0.0.1:14318/v1/traces
            encoding: json
            timeout: 3000
meter_provider:
  readers:
    - periodic:
        interval: 10000
        timeout: 3000
        exporter:
          otlp_http:
            endpoint: http://127.0.0.1:14318/v1/metrics
            encoding: json
            timeout: 3000
logger_provider:
  processors:
    - batch:
        exporter:
          otlp_http:
            endpoint: http://127.0.0.1:14318/v1/logs
            encoding: json
            timeout: 3000
```

Each exporter has a complete signal URL. Copying `/v1/traces` into the metrics or logs section sends the wrong message type to that route. `otlp_http` selects HTTP; `encoding` selects JSON or Protobuf. For `otlp_grpc`, use the configured gRPC destination instead of HTTP signal paths. The [JavaScript exporter factories](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/src/create-from-config.ts) implement these choices separately for each signal.

The metric interval and timeout above are milliseconds. Keep the reader interval at least as large as its timeout. The always-on sampler makes this synthetic trace deterministic; preserve the intended production sampler when migrating the real application.

## Start a Collector that accepts all three signals

Install the **core Collector 0.166.0** binary for your platform from the linked release and make `otelcol` available on your command path. Save this separate file as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
exporters:
  debug:
    verbosity: detailed
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      exporters: [debug]
    logs:
      receivers: [otlp]
      exporters: [debug]
```

The SDK file configures providers inside Node.js. The Collector file configures receivers and pipelines in another process. Their schemas are different.

In one terminal, run:

```bash
otelcol validate --config=collector.yaml
otelcol --config=collector.yaml
```

This receiver binds only to loopback, exports only to local logs, and disables the Collector's own metrics listener for this test. Detailed [debug exporter output](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/debugexporter/README.md) exposes record contents. Keep the test synthetic; the format is intended for troubleshooting and can change between releases.

## Emit an identifiable record for every signal

Save this as `smoke.mjs`:

```javascript
import { parseConfigFile } from '@opentelemetry/configuration';
import { startNodeSdk } from '@opentelemetry/sdk-node';
import { trace, metrics, logs } from '@opentelemetry/api';
import { randomUUID } from 'node:crypto';

const file = process.env.OTEL_CONFIG_FILE;
if (!file) throw new Error('OTEL_CONFIG_FILE is required');
parseConfigFile(file);
const sdk = startNodeSdk();
const run = randomUUID();
const attributes = { 'validation.run_id': run };
try {
  const span = trace.getTracer('yaml-smoke').startSpan('yaml-migration-check');
  span.setAttributes(attributes);
  span.end();
  metrics.getMeter('yaml-smoke').createCounter('yaml.migration.check')
    .add(1, attributes);
  logs.getLogger('yaml-smoke').emit({
    body: 'yaml-migration-check',
    attributes,
  });
  console.log('Find this run in all three signals:', run);
} finally {
  await sdk.shutdown();
}
```

`parseConfigFile()` performs a preflight check and throws on parsing or schema errors. `startNodeSdk()` then constructs and registers providers. Its returned object is already started; use `shutdown()` to finish pending exports. This example uses the API's log emitter explicitly: configuring a logger provider alone does not turn `console.log()` into an OTLP log record.

From a second terminal in the same directory, run this POSIX-shell command:

```bash
env -i PATH="$PATH" OTEL_CONFIG_FILE="$PWD/sdk.yaml" node smoke.mjs
```

The clean environment isolates this test from legacy exporter variables. In 0.301.2, some omitted exporter options can still fall back to environment configuration; the implementation tracks this in TODO 6959. Do not assume that switching to YAML makes every leftover `OTEL_*` variable irrelevant. Explicitly migrate intended options and audit the deployed environment without printing credentials.

Match the printed run ID in the Collector output:

| Signal | Expected evidence |
| --- | --- |
| Trace | Span named `yaml-migration-check` with `validation.run_id` |
| Metric | Counter `yaml.migration.check`, value `1`, with that run ID |
| Log | Body `yaml-migration-check` with that run ID |
| All three | Resource `service.name` equals `yaml-migration-smoke` |

The exact example was exercised locally with the pinned SDK and Collector. All three signals arrived with the shared marker and resource name, and the counter value was `1`. A separate loopback HTTP capture also verified each signal's URL and JSON content type. This establishes the local export path, not acceptance by your production backend.

## Test failures that parsing cannot catch

In a copy of `sdk.yaml`, change the metric reader interval to `1000` while leaving its timeout at `3000`. With these pinned versions, parsing succeeds, but provider creation fails because the interval is smaller than the timeout. The SDK logs the failure and returns a no-op handle. The smoke process can still exit successfully while no signals arrive.

That negative test demonstrates why process status is insufficient. Restore the valid file before continuing. Also remove `logger_provider` in a disposable copy and repeat: traces and metrics arriving cannot compensate for the missing log marker.

```mermaid
flowchart TD
    A[Parse the exact deployed file] --> B[Inspect SDK creation diagnostics]
    B --> C[Emit all required signals]
    C --> D[Match markers and attributes at receiver]
    D --> E[Repeat through production ingestion path]
```

For the real migration, compare each signal's destination, encoding, authentication, TLS settings, resource attributes, sampling, and processing rules against the previous setup. Then exercise the application's actual instrumentation and logging bridge, not only this manual probe. Repeat with the intended backend and verify the same markers after its processing and storage stages.

Keep the previous configuration available until those checks pass. Stop the local Collector with Ctrl+C when finished.
