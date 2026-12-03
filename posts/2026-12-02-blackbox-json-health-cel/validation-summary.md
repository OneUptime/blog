# Validation Summary: Validate JSON Health Responses with Blackbox Exporter CEL

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus Blackbox Exporter (`v0.29.1`, CEL support introduced in `v0.27.0`)
- Common Expression Language (CEL / `cel.dev/cel-go` `v0.32.0`)
- JSON health check validation and HTTP probing
- Go `encoding/json` decoding behavior (`json.Unmarshal` into `any`)
- Python 3 HTTP test fixture (`http.server`, `urllib.request`) and `curl`

## Sources Consulted
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CHANGELOG.md - Verified CEL JSON body matching was introduced in `v0.27.0` (`#1255`) and confirmed `v0.29.1` release details (`cel-go` `v0.32.0`, Go `1.27.3`).
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md#http_probe - Verified `#http_probe` anchor and HTTP module keys (`valid_status_codes`, `follow_redirects`, `headers`, `fail_if_header_not_matches`, `fail_if_body_json_matches_cel`, `fail_if_body_json_not_matches_cel`).
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go - Verified `NewCELProgram` compiles expressions with `cel.Variable("body", cel.DynType)`, YAML scalar unmarshaling for both CEL settings, and config-load compile errors.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/http.go - Verified `matchCELExpressions` unmarshals into `any` via `json.Unmarshal`, exposes `body`, fails on JSON errors/eval errors/nonboolean results for both polarities, exports `probe_failed_due_to_cel` (remaining `0` when earlier checks fail), and shares `byteCounter` with `matchRegularExpressions` causing `unexpected end of JSON input` when body regex and CEL are combined.
- https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go and https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go - Verified CLI flags (`--config.file`, `--config.check`, `--web.listen-address` via `exporter-toolkit`) and `/probe` endpoint behavior including `debug=true` and HTTP 200 metrics responses.
- https://github.com/cel-expr/cel-spec/blob/master/doc/langdef.md - Verified `type()`, `has()` map key presence semantics, and `map`/`bool`/`double` value types.
- https://pkg.go.dev/encoding/json#Unmarshal - Verified `#Unmarshal` anchor and Go's rule decoding JSON numbers into `float64` when unmarshaling into `any`.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `blackbox.yml`, `app.py`, `check.py`, and debug `curl` command from the post against the official `blackbox_exporter` `v0.29.1` binary; `--config.check` succeeded and all 15 positive and negative test cases in `check.py` passed.
- Independently verified all 5 compile-time and runtime control expressions from the error-handling table across both `fail_if_body_json_matches_cel` and `fail_if_body_json_not_matches_cel` settings, as well as the body-regex plus CEL stream-exhaustion failure (`unexpected end of JSON input`).
- Checked all external URLs and anchors (all returned HTTP 200 with valid anchors), formatting (no em dashes, all fenced code blocks tagged and closed, valid heading hierarchy, valid Mermaid flowchart syntax, no relative internal blog links).
