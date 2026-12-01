# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Logging, Security, Window

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/windowseventlogreceiver/README.md
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/operator/input/windows/xml.go
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/operator/input/windows/security.go
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/operator/input/windows/config_all.go
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/windowseventlogreceiver/internal/metadata/generated_status.go

## Review and checks

- {"check": "Native Collector0.166.0 check-20.py, extracted processor source in windows-fixtures/collector.yaml", "result": "Three synthetic structured records pass all canary-removal, absent optional field, and useful metadata assertions; local OTLP HTTP to file exporter; configs validated by Collector CLI", "limitation": "Windows receiver cannot run on macOS; full Windows receiver configuration reviewed against source, not run"}
- {"check": "Negative mutation control", "result": "Without rendering_info.message deletion canary remains while structured field is masked, as expected"}
- {"check": "Legacy-array shape control", "result": "Map-specific statement does not mask array element, demonstrating documented mismatch"}
- {"check": "Duplicate search", "result": "Catalog title/description search plus full closest receiver guide read; no equivalent redaction article"}
- {"check": "Extracted Markdown code fence syntax", "result": {"json": 2, "yaml": 1}, "limitation": "Syntax checks alone do not establish runtime semantics"}
- {"check": "Exact Markdown YAML and JSON extraction", "result": "Config byte-equivalent to runtime fixture source; JSON parses; source-reviewed Windows receiver settings; SHA matches final README"}
- {"check": "Final examples matched archived fixtures; inspected recorded native outcomes and corresponding official source/docs", "fixtures": ["check-20.py", "windows-fixtures/results.json", "redaction-fixtures/post-20/decoded.json", "redaction-fixtures/post-20-negative-rendering/decoded.json", "redaction-fixtures/post-20-legacy-control/decoded.json"], "result": "matches final article", "rerun": false}

## Limitations

- Windows receiver not executed on macOS; only source-verified schema and synthetic native OTLP transformation tested.
- Reused original native test evidence without reviewer rerun.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `bc832eb658787696d4d155fcbcc7859801a8b9c668df3239c9aff4f497f15110`
