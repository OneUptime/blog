# How to Configure a Node.js OTLP HTTP Exporter with a Custom Proxy Agent

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Node.js, OTLP, Proxy

Description: Route Node.js OTLP HTTP exports through a custom proxy agent while preserving TLS verification and checking the complete export path.

A Node.js application may need to send telemetry through a corporate forward proxy while its ordinary application traffic follows another route. Configure the agent on the OTLP exporter to make that choice explicit. Keep the exporter URL pointed at the telemetry destination: the agent handles the intermediary connection.

This guide uses an HTTPS OTLP destination and `HttpsProxyAgent`, which establishes an HTTP CONNECT tunnel through an HTTP or HTTPS proxy. After CONNECT succeeds, the agent establishes TLS to the destination through that tunnel. The proxy URL scheme describes the connection to the proxy, independently of the destination scheme. [HttpsProxyAgent documentation](https://github.com/TooTallNate/proxy-agents/tree/main/packages/https-proxy-agent).

## Check the constructor API and version

OpenTelemetry JavaScript added custom HTTP agent support in experimental package version **0.204.0**. The concrete exporter constructor accepts a function under **`httpAgentOptions`**. Its argument is the endpoint protocol, such as `https:`, and its result is a Node HTTP/HTTPS agent or a promise of one. It does not receive the complete endpoint URL. The lower-level transport configuration calls this property `agentFactory`; that is not the option to pass directly to `new OTLPTraceExporter(...)`. [Release notes](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md#02040), [constructor configuration](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/legacy-node-configuration.ts), [factory type](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-configuration.ts).

Proxy environment-variable support depends on both the Node version and the agent created by your exporter. Do not infer the route solely from `HTTPS_PROXY` being set or from a successful curl request. An explicit factory gives this exporter its own proxy configuration. [Node proxy support](https://nodejs.org/api/http.html#built-in-proxy-support), [exporter agent construction](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-configuration.ts).

## Configure and exercise one trace export

For a separate smoke-test project, these versions provide a reproducible dependency set. The OpenTelemetry packages below require Node 22.15.0 or newer:

```bash
npm install @opentelemetry/api@1.10.0 \
  @opentelemetry/sdk-node@0.301.2 \
  @opentelemetry/exporter-trace-otlp-proto@0.301.2 \
  https-proxy-agent@9.1.0
```

The `-proto` exporter sends protobuf over HTTP. Its `url` is the complete signal endpoint, including `/v1/traces`. This example requires HTTPS to keep the tunnel and trust behavior unambiguous. [Exporter implementation](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/exporter-trace-otlp-proto/src/platform/node/OTLPTraceExporter.ts), [SDK package metadata](https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/package.json).

Save this as `proxy-smoke.mjs`:

```javascript
import { diag, DiagConsoleLogger, DiagLogLevel, trace } from '@opentelemetry/api';
import { NodeSDK } from '@opentelemetry/sdk-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-proto';

diag.setLogger(new DiagConsoleLogger(), DiagLogLevel.INFO);

const endpoint = process.env.OTEL_EXPORTER_OTLP_TRACES_ENDPOINT;
const proxyUrl = process.env.OTLP_PROXY_URL;
if (!endpoint || !proxyUrl) throw new Error('Set the endpoint and proxy URL');
if (new URL(endpoint).protocol !== 'https:') {
  throw new Error('This example requires an HTTPS OTLP destination');
}

const agents = new Set();
const exporter = new OTLPTraceExporter({
  url: endpoint,
  httpAgentOptions: async (protocol) => {
    if (protocol !== 'https:') throw new Error('Unexpected endpoint protocol');
    const { HttpsProxyAgent } = await import('https-proxy-agent');
    const agent = new HttpsProxyAgent(proxyUrl, { keepAlive: true });
    agents.add(agent);
    return agent;
  },
});

const sdk = new NodeSDK({
  serviceName: 'otlp-proxy-smoke',
  traceExporter: exporter,
  metricReaders: [],
  logRecordProcessors: [],
});
sdk.start();

try {
  const span = trace.getTracer('proxy-check').startSpan('proxy-smoke-test');
  console.log('Look up trace ID:', span.spanContext().traceId);
  span.end();
} finally {
  try {
    await sdk.shutdown();
  } finally {
    for (const agent of agents) agent.destroy();
  }
}
```

The dynamic import delays loading the proxy library and its HTTP dependencies until the transport needs them. OpenTelemetry explicitly recommends lazy agent loading so HTTP instrumentation can install first. Set `keepAlive` on the agent itself: the factory path returns your agent directly instead of merging ordinary exporter agent options. The transport retains the created agent, and its shutdown method does not destroy it, so this standalone example destroys owned agents after SDK shutdown. In a running service, do that during your existing shutdown sequence. [Option conversion](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/otlp-exporter-base/src/platform/node/configuration/convert-legacy-node-http-options.ts), [transport lifecycle](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/otlp-exporter-base/src/platform/node/transport/http-exporter-transport.ts).

Run it with your actual destination and proxy:

```bash
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT='https://telemetry.example.com/v1/traces' \
OTLP_PROXY_URL='http://proxy.example.com:3128' \
OTEL_TRACES_SAMPLER='always_on' \
node proxy-smoke.mjs
```

`OTLP_PROXY_URL` is an application-defined variable read by this example. `HttpsProxyAgent` uses that explicit proxy; it does not interpret `NO_PROXY`. If you need bypass rules, select a proxy implementation that supports them or make the route decision using the known endpoint before creating the exporter.

## Separate authentication and certificate trust

Backend authentication belongs in the exporter's `headers` option, using your backend's required header. Proxy authentication belongs to the proxy agent's CONNECT request. `HttpsProxyAgent` supports proxy URL credentials and CONNECT headers; placing `Proxy-Authorization` in exporter headers sends it on the wrong request. Avoid logging credential-bearing proxy URLs. [Proxy authentication implementation](https://github.com/TooTallNate/proxy-agents/blob/https-proxy-agent%409.1.0/packages/https-proxy-agent/src/index.ts).

There can be two certificate chains: one for an HTTPS proxy, and another for the destination or corporate TLS inspection certificate. In this agent, constructor TLS options configure the proxy connection; they are not a general destination TLS configuration. Likewise, providing a custom factory takes precedence over the exporter's environment-derived agent factory, so do not assume `OTEL_EXPORTER_OTLP_CERTIFICATE` is merged into your custom agent. [Agent connection handling](https://github.com/TooTallNate/proxy-agents/blob/https-proxy-agent%409.1.0/packages/https-proxy-agent/src/index.ts), [configuration precedence](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-configuration.ts).

For this example, extend Node's default trust before starting the process:

```bash
export NODE_EXTRA_CA_CERTS='/absolute/path/to/approved-corporate-ca-bundle.pem'
```

Use a PEM bundle containing the approved CA certificates, then rerun the command above. Node reads this variable only at process startup. Explicit `ca` options replace default and extra CA trust for that connection, so review any such overrides separately. Keep certificate and hostname verification enabled. [Node certificate documentation](https://nodejs.org/api/cli.html#node_extra_ca_certsfile).

## Verify each hop

Look for a CONNECT request to the destination hostname and port in the proxy logs. A 407 points to proxy authentication; a denied CONNECT points to proxy policy or destination reachability. A successful tunnel followed by certificate errors points to TLS trust or hostname validation. These are different failures from a backend rejecting the OTLP request.

Finally, search the telemetry backend for the printed trace ID and `proxy-smoke-test` span. SDK shutdown flushes pending spans, but process exit alone is not proof of ingestion: inspect exporter diagnostics and verify the span at the destination. When the smoke test works, move the same factory into the application's existing exporter setup and repeat the check from its deployed runtime.

## References

- [OpenTelemetry JavaScript experimental changelog](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md)
- [Node SDK configuration and shutdown](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/opentelemetry-sdk-node/src/sdk.ts)
- [HttpsProxyAgent API](https://github.com/TooTallNate/proxy-agents/tree/main/packages/https-proxy-agent)
- [Node additional CA configuration](https://nodejs.org/api/cli.html#node_extra_ca_certsfile)
