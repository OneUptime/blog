# Validation Summary: Distinguish Auth and Resource Attributes in Collector headers_setter

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib v0.166.0 (`otelcol-contrib`)
- `headers_setter` extension (`headerssetterextension`)
- `basic_auth` authenticator extension (`basicauthextension`)
- OTLP receiver (`otlp`) and OTLP HTTP exporter (`otlp_http`)
- OpenTelemetry Collector `client` package, `batch` processor, and `exporterhelper` persistent queues
- Python 3 standard library (`http.server`, `urllib.request`) and Apache `htpasswd`

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/README.md - Verified `from_attribute`, `from_context`, `default_value`, `value`, `action`, and the distinction between `client.Info.Auth` and telemetry payload attributes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/internal/source/attribute.go - Verified `AttributeSource.Get` reads `client.FromContext(ctx).Auth.GetAttribute(ts.Key)`, returns `""` for `nil` (absent attribute), and dereferences `cl.Auth` directly.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/internal/source/context.go - Verified `ContextSource.Get` reads `client.Info.Metadata` and returns `DefaultValue` when absent.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/internal/action/action.go - Verified `Upsert.ApplyOnHeaders` calls `header.Set(a.Key, value)`, writing an empty string header when `AttributeSource.Get` returns `""`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/client/client.go - Verified `client.Info` (`Auth`, `Metadata`, `Addr`), `client.AuthData`, and case-insensitive `client.Metadata` lookup.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/basicauthextension/README.md and `extension.go` / `metadata.yaml` / `extension/internal/basicauth/basicauth.go` - Verified component type `basic_auth` (deprecated alias `basicauth`), separation of `htpasswd` server auth and `client_auth` client auth, and `username` / `raw` auth attributes.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md and `metadata.yaml` - Verified `otlp_http` component name, `encoding: json`, `compression: none`, `auth.authenticator`, `timeout`, `retry_on_failure`, and `sending_queue` options.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/confighttp/README.md, `server.go`, and `clientinfohandler.go` - Verified `include_metadata: true` copies HTTP headers to `client.Info.Metadata` independently of `authInterceptor` (which returns HTTP 401 on authentication failure).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/batch_processor.go - Verified `newShard` constructs a new `client.NewContext(context.Background(), client.Info{Metadata: client.NewMetadata(md)})` with only `Metadata` and without copying `Auth`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified persistent queue context propagation preserves client metadata but does not persist or propagate auth extension context.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go and `command_validate.go` - Verified `--version`, `validate --config`, and `--config` CLI usage.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified official `otelcol-contrib` v0.166.0 release binary (SHA-256 verified) and executed the full lab end-to-end.
- https://raw.githubusercontent.com/mermaid-js/mermaid/develop/packages/mermaid/src/diagrams/flowchart/parser/flow.jison - Verified Mermaid `flowchart LR` and `flowchart TD` syntax and node label lexing rules.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `htpasswd`, `collector.yaml`, `capture.py`, and `send.py` snippets from `README.md` against the official `otelcol-contrib` v0.166.0 binary (using free loopback ports locally to avoid port collision).
- `otelcol-contrib validate --config collector.yaml` exited 0 with no errors or deprecation warnings.
- Live main lab run matched the documented status codes (`200`, `200`, `200`, `401`, plus `401` for an incorrect password) and captured JSON fields (`auth_user`, `metadata_user`, `resource_user`) verbatim.
- Live negative control (`from_attribute: tenant.id`) reproduced HTTP `200` responses with `auth_user: ""` and confirmed `resource.attributes["tenant.id"]` was not consulted.
- Verified with a live `batch` processor (`metadata_keys: [username]`) test that losing `client.Info.Auth` causes `AttributeSource.Get` to dereference nil `cl.Auth`, confirming the post's warning that losing the auth context differs from looking up a missing attribute within valid auth data.
- Verified all 7 external URLs return HTTP 200, all 7 fenced code blocks have language tags and close cleanly, heading hierarchy is valid (`#` followed by `##`), Mermaid syntax is valid, and no em dashes, relative blog links, or disallowed HTML-like generics are present.
