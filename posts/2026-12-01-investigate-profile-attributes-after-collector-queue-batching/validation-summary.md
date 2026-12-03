# Validation Summary: Investigate Profile Attribute Corruption After Collector Queue Batching

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector (core v0.166.0, historical regression on v0.149.0-v0.150.0, fixes in v0.151.0 and v0.162.0)
- OpenTelemetry Profiles signal (v1development OTLP/JSON schema and `ProfilesDictionary`)
- OpenTelemetry Collector OTLP HTTP Receiver (`otlp`) and OTLP HTTP Exporter (`otlp_http`)
- OpenTelemetry Collector Exporter Helper (`sending_queue` and `sending_queue.batch`)
- Python (`http.server`, `urllib.request`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector/issues/15084 - Verified original bug report on v0.149.0 describing resource/scope attribute corruption when exporter queue batching merges profiles with different dictionaries across marshal/unmarshal cycles.
- https://github.com/open-telemetry/opentelemetry-collector/pull/15134 - Verified fix in `pdata/pprofile/dictionary_helpers.go` unconditionally re-indexing `KeyStrindex` from `Key` during marshaling (`if kv.Key != ""`) and confirmed v0.149.0/v0.150.0 wire output behavior when `Key` and stale `KeyStrindex` both remained set.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.151.0/CHANGELOG.md - Verified the fix for #15084 shipped in v0.151.0 (not v0.150.0).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.162.0/CHANGELOG.md - Verified #15544 dictionary-merging performance optimization (`O(N*L^2)` to `O(N+L)`) appeared separately in v0.162.0.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/otlp/profiles_dictionary.go - Verified v0.166.0 clears resolved `KeyStrindex` to `0` and rejects attributes that set both `key` and `key_strindex`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/xexporterhelper/profiles.go - Verified `profilesRequest.ItemsCount()` returns `req.pd.SampleCount()` (samples, not profile records).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified `sending_queue` and `sending_queue.batch` configuration keys, defaults, and separation from pipeline `batch` processor; confirmed `pkg.exporterhelper.queueBatchEnabled` remains alpha in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md#profiles-development-version - Verified `/v1development/profiles` endpoint, `OTLP-Profiles-Development-Version` header (`"1"` in v0.166.0), and `#profiles-development-version` heading anchor.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md - Verified `otlp_http` component type, `profiles_endpoint`, `encoding: json`, `compression: none`, and `retry_on_failure` / `sending_queue` config keys.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/metadata.yaml - Verified `service.profilesSupport` feature gate ID and alpha stage.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` config validation.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/profileid.go - Verified `ProfileID` marshals/unmarshals as a 32-character hex string in OTLP JSON.
- https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/profiles/v1development/profiles.proto - Verified `ProfilesDictionary` tables and required zero entries, `Profile`, `ValueType`, and `Sample` fields.
- https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/common/v1/common.proto - Verified `KeyValue` (`key` and `key_strindex` mutual exclusivity) and `AnyValue` (`string_value` and `string_value_strindex`).

## Issues Found
- **`compare.py` silently ignored conflicting `key` and `keyStrindex` fields (masking issue #15084 on affected builds):** Previously, `attributes()` decoded attribute keys with `key = entry.get('key') or lookup(entry.get('keyStrindex', 0))`. On pre-0.151.0 builds affected by issue #15084 (`v0.149.0`/`v0.150.0`), `convertKeyValueToReferences` skipped re-indexing when `KeyStrindex != 0` and did not clear `Key`, causing `KeyValue.MarshalJSON` to emit both the original literal `key` and a stale `keyStrindex` on the wire. Short-circuiting on `entry.get('key')` ignored the stale `keyStrindex` and produced a false pass on corrupted payloads, while also failing to enforce the `common.proto` rule that `key` and `key_strindex` must not both be set. Fixed `compare.py` in `README.md` to assert `not (literal_key and key_index)` before resolving the key and updated the preceding description accordingly.

## Review Notes
- All 9 external documentation and GitHub source URLs (including the `#profiles-development-version` anchor) resolved cleanly with HTTP 200 and matched the post's claims.
- Every YAML configuration key in `collector.yaml`, CLI flag (`otelcol --version`, `otelcol validate`, `--feature-gates=service.profilesSupport`, `--config=collector.yaml`), OTLP JSON field name, `int64`/`uint64` string encoding, and 32-char hex `profileId` encoding was verified directly against OpenTelemetry Collector `v0.166.0` source code.
- Tested the updated `compare.py` locally against clean merged payloads, literal-key payloads, and simulated v0.149.0 corrupted payloads containing both `key` and stale `keyStrindex`.
- Formatting checks passed: no em dashes, all fenced code blocks have language tags, valid heading hierarchy, valid Mermaid diagrams, and no unclosed fences or unsupported generic tags.
