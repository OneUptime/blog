# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Node.js, OTLP, Proxy

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/CHANGELOG.md
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/legacy-node-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/packages/otlp-exporter-base/src/platform/node/configuration/convert-legacy-node-http-options.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-env-configuration.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/packages/otlp-exporter-base/src/platform/node/transport/http-exporter-transport.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/transport/http-exporter-transport.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/packages/otlp-exporter-base/src/platform/node/transport/http-transport-utils.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/packages/exporter-trace-otlp-proto/src/platform/node/OTLPTraceExporter.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/packages/opentelemetry-sdk-node/src/sdk.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/experimental/packages/opentelemetry-sdk-node/README.md
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/package.json
- https://raw.githubusercontent.com/TooTallNate/proxy-agents/main/packages/https-proxy-agent/README.md
- https://raw.githubusercontent.com/TooTallNate/proxy-agents/https-proxy-agent@9.1.0/packages/https-proxy-agent/src/index.ts
- https://nodejs.org/api/cli.html#node_extra_ca_certsfile
- https://nodejs.org/api/http.html#built-in-proxy-support
- https://registry.npmjs.org/@opentelemetry/sdk-node/latest
- https://registry.npmjs.org/@opentelemetry/exporter-trace-otlp-proto/latest
- https://registry.npmjs.org/https-proxy-agent/latest
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/convert-legacy-node-http-options.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/experimental/v0.301.2/experimental/packages/otlp-exporter-base/src/platform/node/configuration/otlp-node-http-env-configuration.ts

## Review and checks

- Exact Todo H1, required author URL, existing tags, one-line description, balanced code fences, no trailing whitespace, and only README.md in the new post directory verified. Final article is 980 whitespace-delimited words.
- Extracted the article JavaScript unchanged and passed Node --check; all three bash blocks passed bash -n.
- Installed only pinned smoke-test dependencies in scratch with pnpm install --ignore-scripts: api 1.10.0, sdk-node/exporter-trace-otlp-proto 0.301.2, https-proxy-agent 9.1.0.
- Executed exact article smoke code on Node v24.22.3 against local HTTP CONNECT and HTTPS CONNECT proxy fixtures. Each made one CONNECT and one HTTPS POST /v1/traces with application/x-protobuf; received body included the printed trace ID bytes and proxy-smoke-test span name. Both TLS chains used an ephemeral local trusted certificate through NODE_EXTRA_CA_CERTS with verification enabled.
- Proxy fixture and test evidence remain in [local validation fixture] No corporate proxy authentication or real telemetry backend ingestion was tested; those steps are reader verification procedures.
- Found main-branch changelog/source discrepancy: main attributes proxyEnv support to 0.300.0, but tagged experimental/v0.301.2 source lacks that logic. Removed that release guarantee; article neutrally explains runtime/agent-dependent environment proxy behavior.
- git diff --check produced no errors; explicit whitespace checks covered the untracked README.
- No npm validation commands, images, catalog/Todo/Tags edits, existing-post edits, commits or real infrastructure mutations performed.
- Read the complete new README, assigned scope entry, writer manifest, and substantive validation checklist steps 1-3 without running the validation script.
- Independently browsed official Node documentation and upstream tagged/main OpenTelemetry and https-proxy-agent implementations. Checked every article reference target for the intended source; the proxy package directory link was corroborated through its raw README when the browser fetch was restricted.
- Confirmed the article JavaScript exactly matches the scratch smoke-test script. Node --check passed; all three Bash snippets passed bash -n.
- Reran exact article JavaScript with pinned installed dependencies on Node v24.22.3 against local HTTP and HTTPS CONNECT proxies. Both produced one CONNECT and one HTTPS POST /v1/traces with application/x-protobuf, the printed trace ID bytes, and proxy-smoke-test. Certificate verification remained enabled; NODE_TLS_REJECT_UNAUTHORIZED and NODE_OPTIONS were removed from test process environment.
- Added and ran a separate local authentication fixture using the unchanged article script with test-only proxy URL credentials. Both proxy schemes received expected Basic credentials on CONNECT, and neither backend request received Proxy-Authorization.
- Confirmed H1 matches assigned Todo title, description/tags/author match writer metadata, balanced fences, no trailing whitespace, and new directory contains only README.md.
- No repository edits were necessary; writer metadata and README hash are unchanged. Saved independent local run results in post-016-fixture/reviewer-results.json and reviewer-auth-results.json.

## Limitations

- No real corporate proxy, enterprise authentication negotiation, deployed application instrumentation order, TLS inspection appliance, or production telemetry backend ingestion was exercised.
- Local fixtures validate transport, authentication header separation, TLS trust, and payload delivery; they do not decode the complete protobuf response or validate production ingestion.
- No npm validation command, validation.json, validation-summary.md, social-media image, catalog/Todo/Tags edit, commit, or live infrastructure change was performed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `063ab9613e9fdf929c388298bf8a91d246bd30bc578079805c53010cc4d4f10b`
