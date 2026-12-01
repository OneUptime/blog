# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Python, Sampling, Distributed Tracing

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://www.github.com/nawazdhandala
- https://github.com/open-telemetry/opentelemetry-python/issues/4430
- https://www.w3.org/TR/trace-context/#sampled-flag
- https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-sdk/src/opentelemetry/sdk/trace/sampling.py
- https://github.com/open-telemetry/opentelemetry-python/blob/v1.45.2/opentelemetry-api/src/opentelemetry/trace/propagation/tracecontext.py

## Review and checks

- Read current official tracing SDK and W3C context specifications and Python v1.45.2 sampler/propagator source.
- Ran extracted article Python HTTP app with actual curl requests using SDK/API 1.45.2 on Python 3.13.
- Asserted no-header/00/01 recording and sampled flags, valid remote parent trace ID preservation, and exactly two console exports.
- Repeated with always_on: all three requests recorded/sampled and three console exports. Servers shut down.

## Limitations

- Manual HTTP instrumentation reproduction; no framework-specific instrumentation or OTLP backend test.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `18fcc1613b25c0aefc08bea259de7fd2d56ba54c02e49a8e827c9672f2327e13`
