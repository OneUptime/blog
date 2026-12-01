# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Collector, OTTL, Routing

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlresource/README.md
- https://opentelemetry.io/docs/specs/otel/logs/data-model/
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md

## Review and checks

- Pinned0.166.0 full config validate/runtime combinedpredicate1/5; resource-only4/2; log-only3/3; explicit-context legacy unqualified forms same4/2 and3/3.
- Executed exact published Python generator and YAML against Collector: review1 exactlybodyboth, other5. Wrong explicit resource context for mixed log path rejected by Collectorvalidate.
- YAML/Python/bash syntax checked. Runtime cases isolated loopback; no live collectors.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `08ce2f9fe4e5c548877df692f7c901943fb5e8d70f68281b3a48dd05d690cb70`
