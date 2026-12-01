# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Observability, JavaScript

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/open-telemetry/opentelemetry-js/issues/5539
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/main/CHANGELOG.md
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v2.0.1/packages/opentelemetry-resources/src/ResourceImpl.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v2.0.0/packages/opentelemetry-resources/src/detect-resources.ts
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-js/v2.0.1/experimental/packages/opentelemetry-sdk-node/README.md
- https://nodejs.org/api/cli.html#--unhandled-rejectionsmode
- https://docs.npmjs.com/cli/v11/commands/npm-ls/
- https://github.com/open-telemetry/opentelemetry-js/blob/main/CHANGELOG.md#201
- https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/packages/opentelemetry-resources/src/ResourceImpl.ts
- https://github.com/open-telemetry/opentelemetry-js/blob/v2.0.1/experimental/packages/opentelemetry-sdk-node/README.md#resourcedetectors

## Review and checks

- Independently verified 2.0.0 rejection timing and 2.0.1 fix boundary from upstream report, changelog, and versioned implementation.
- Verified separate early-attribute diagnostic fix and explicit resourceDetectors precedence over OTEL_NODE_RESOURCE_DETECTORS.
- Verified npm ls --all and Node strict rejection behavior against official references.
- Compared exact README standalone example to fixture and executed it with bundled Node and resources 2.0.1; exit 0, expected output, both assertions passed.
- Verified exact scoped title, existing tags, fragment labeling, and README-only post directory.
- Executed exact README check-detector-rejection.mjs in a separate process with --unhandled-rejections=strict against resources 2.0.1; both assertions passed and process exit was zero.
- Confirmed historical affected/fixed boundary against upstream issue and changelog, and immediate rejection guard against versioned 2.0.1 source.
- Verified title and Tags.md metadata.

## Limitations

- Historical resources 2.0.0 failure was checked against official source/report, not executed.
- No real cloud metadata, NodeSDK bootstrap, export, or backend integration test.
- Initial unqualified node was unavailable; runtime check succeeded using the bundled absolute Node executable.
- Did not install or execute resources 2.0.0; historical failure behavior verified from official issue and source.
- No real cloud metadata service, NodeSDK bootstrap, exporter or backend test.
- Detector-isolation example is explicitly a fragment for an existing SDK options object.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `cb2624431014c9f3badbbfb199f9ffb18a9c3f909fdf7e711059170bcd02253d`
