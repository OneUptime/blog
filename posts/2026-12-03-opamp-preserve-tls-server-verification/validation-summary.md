# Validation Summary: How to Preserve TLS Server Verification When OpAMP Connection Settings Change

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector OpAMP Supervisor (`cmd/opampsupervisor` v0.118.0 - v0.166.0)
- OpenTelemetry Collector (`otelcol-contrib` v0.166.0, `extension/opampextension`, `exporter/otlphttpexporter` (`otlp_http`), `config/configtls`)
- OpAMP Specification (`opamp-spec`) and `opamp-go` (v0.25.0)
- TLS / mTLS certificate verification and Go binary module inspection (`go version -m`)
- OneUptime OpenTelemetry OTLP ingestion

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/security/advisories/GHSA-c35f-chp7-9chr - Verified advisory details: CVSS 4.0 score 9.2 Critical (`CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`), CWE-295, no CVE ID assigned, affected versions `>= 0.119.0, < 0.165.0`, patched in `0.165.0`, commit `4ee3b7a`, three vulnerability conditions, workarounds, and two breaking behavior changes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/commit/4ee3b7a8d3964b5a7672e1e37645d506c0613089 - Verified patch diff in `cmd/opampsupervisor/supervisor/supervisor.go` and `supervisor_test.go`.
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.118.0/cmd/opampsupervisor/supervisor/supervisor.go and `v0.119.0` / `v0.164.0` / `v0.165.0` / `v0.166.0` - Verified `onOpampConnectionSettings` evolution (`configtls.ClientConfig{Insecure: true}` in v0.118.0 vs `InsecureSkipVerify = true` starting in v0.119.0 through v0.164.0, fixed in v0.165.0 and v0.166.0), pinned line ranges (`v0.164.0#L1099-L1131`, `v0.166.0#L1129-L1153`, `v0.166.0#L1180-L1190`), `last_recv_remote_config.dat`, `effective.yaml`, `startOpAMPClient()`, and `addSpecialConfigFiles()` / `composeMergedConfig()` config merge order.
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go and `confmap.go` - Verified `DefaultSupervisor()` (`#L461-L474`, `AcceptsOpAMPConnectionSettings: false`), YAML config keys (`server`, `headers`, `tls`, `capabilities`, `storage.directory`, `agent.executable`, `agent.config_files`), `$REMOTE_CONFIG`, and `envprovider` support for `${env:...}` expansion.
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/cmd/opampsupervisor/supervisor/supervisor_test.go - Verified regression tests at `#L4637-L4695` covering field-by-field `server::tls` preservation and client certificate clearing/replacement.
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/cmd/opampsupervisor/main.go, `main_others.go`, and `README.md` - Verified absence of a `--version` flag, alpha stability status, and official `curl` release binary download URL format.
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/cmd/opampsupervisor/examples/supervisor.yaml and `go.mod` - Verified scalar string syntax for `server.headers` and dependency versions (`opamp-go v0.25.0`, `configtls v1.72.0`).
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/extension/opampextension/config.go and `opamp_agent.go` - Verified `opamp` extension capabilities (`#L85-L97`) and confirmed it does not advertise or implement `AcceptsOpAMPConnectionSettings` or `OnOpampConnectionSettings`.
- https://raw.githubusercontent.com/open-telemetry/opamp-spec/61372c6916c4be08eb0409f7e1001e25cedb891f/specification.md and `proto/opamp/v1/opamp.proto` - Verified exact line ranges and text for `TLSConnectionSettings` (`#L2303-L2311`), `OpAMPConnectionSettings.certificate` (`#L2109-L2116`), and `TLSCertificate.ca_cert` (`#L498-L504`).
- https://raw.githubusercontent.com/open-telemetry/opamp-go/v0.25.0/client/wsclient.go, `client/httpclient.go`, and `client/internal/clientcommon.go` - Verified `Start()` delegates connection dialing asynchronously via `StartConnectAndRun` in a background goroutine and returns `nil`.
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/v0.166.0/config/configtls/configtls.go, `README.md`, and `v0.118.0/config/configtls/configtls.go` - Verified `LoadTLSConfig` returning `nil` when `Insecure: true` without CA in v0.118.0, `Validate()` rejecting simultaneous file+PEM settings, `TPMConfig.Enabled` routing key loading through `tpmCertificate`, and YAML keys (`ca_file`, `ca_pem`, `cert_file`, `cert_pem`, `key_file`, `key_pem`, `server_name_override`, `min_version`, `max_version`, `insecure`, `insecure_skip_verify`, `tpm`).
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/v0.166.0/exporter/otlphttpexporter/internal/metadata/generated_status.go and `config.go` - Verified canonical exporter type `otlp_http` (`DeprecatedType = otlphttp`) and `confighttp.ClientConfig` TLS settings.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/cmd%2Fopampsupervisor%2Fv0.166.0/opampsupervisor_0.166.0_linux_amd64 (and `v0.165.0` / `darwin_arm64`) - Verified HTTP 200 download availability.
- https://vuln.go.dev/index/vulns.json and https://api.osv.dev/v1/vulns/GHSA-c35f-chp7-9chr - Verified no `vuln.go.dev` entry or CVE alias currently exists for `GHSA-c35f-chp7-9chr`.
- https://oneuptime.com/docs/telemetry/open-telemetry - Verified OneUptime OTLP endpoint (`https://oneuptime.com/otlp`) and authentication header (`x-oneuptime-token`).

## Issues Found
- **Imprecise explanation for clearing `TPMConfig` (line 150):** The sentence previously grouped `TPMConfig` with `CertFile` and `KeyFile` as being cleared because `configtls` rejects specifying both a file path and inline PEM at the same time. Per `opentelemetry-collector/v0.166.0/config/configtls/configtls.go`, `Validate()` rejects simultaneous file+PEM fields (`CertFile`/`CertPem` and `KeyFile`/`KeyPem`), whereas leaving `TPMConfig.Enabled` set causes `loadCertificate()` to invoke `tpmCertificate()` instead of loading the offered PEM key with `tls.X509KeyPair`. Updated line 150 in `README.md` to explain both reasons accurately.

## Review Notes
- Verified all 23 Markdown links in `README.md` (including all 3 sibling OneUptime blog posts and all pinned GitHub line-range links): all returned HTTP 200 and use absolute URLs.
- Validated all 5 YAML blocks with a YAML parser, checked all 3 Mermaid diagrams (`sequenceDiagram`, `flowchart TD`, `stateDiagram-v2`), and audited formatting rules (no em/en dashes, all 21 fenced code blocks have language tags and are properly closed, clean heading hierarchy, no `<S>`/`<B>`/`<I>`/`<U>` generics, front matter preserved unchanged).
- Post folder contains only `README.md`, `validation.json`, and `validation-summary.md`.
