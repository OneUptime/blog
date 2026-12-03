# Validation Summary: Preserve Dollar Signs in Collector Passwords and Relabel Rules

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Collector `confmap` Resolver & `env` Provider
- OpenTelemetry Prometheus Receiver (`prometheusreceiver`) & File Exporter (`fileexporter`)
- Prometheus Relabeling (`prometheus/prometheus` v0.316.0) & HTTP Basic Auth (`prometheus/common` v0.74.0)
- Go Regular Expression Replacement (`regexp.Regexp.Expand`)
- Docker Compose Interpolation & Helm Chart Templates
- Python 3 (`http.server`, `hmac`, `base64`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector/issues/8215 - Verified historical report of `$` in `${env:DB_PASSWORD}` on Collector 0.81.0, closed in August 2024.
- https://github.com/open-telemetry/opentelemetry-collector/pull/10510 - Verified `[confmap] Deprecate expandconverter` merged on 2024-08-07 closing issue #8215.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/expand.go - Verified recursive braced reference expansion (`expandValueRecursively`, `findURI`) and odd-preceding-`$` escape handling.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/resolver.go - Verified final dollar unescaping (`escapeDollarSigns` replacing `$$` with `$`) applied after recursive expansion.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/provider/envprovider/provider.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/internal/envvar/pattern.go - Verified env variable name validation regex `^[a-zA-Z_][a-zA-Z0-9_]*$` rejecting `${1}`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go, https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go, and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_print.go - Verified `validate` and `print-config --format=json` subcommands, default `env` scheme, and redacted/unredacted modes.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` configuration.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/prometheusreceiver/README.md - Verified `$$` escaping guidance for Prometheus receiver configurations.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/prometheusreceiver/go.mod and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/prometheusreceiver/config.go - Verified pinned `prometheus/prometheus` v0.316.0 and `prometheus/common` v0.74.0 dependencies and config loading.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `file` exporter `path`, `flush_interval`, and default OTLP JSON output format.
- https://github.com/prometheus/prometheus/blob/v0.316.0/model/relabel/relabel.go - Verified relabel `replace` action using `ExpandString` with Go-style `$1`/`${1}` and `$$` rules.
- https://pkg.go.dev/regexp#Regexp.Expand - Verified Go `regexp.Expand` handling of `$1`, `${1}`, and `$$` literal dollar emission.
- https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go - Verified `FileSecret.Fetch` (`os.ReadFile` + `strings.TrimSpace`) and `HTTPClientConfig.Validate()` mutual exclusivity between `password`, `password_file`, and `password_ref`.
- https://docs.docker.com/reference/compose-file/interpolation/ - Verified Compose dollar interpolation and `$$` escaping behavior.
- https://helm.sh/docs/chart_template_guide/variables/ and https://helm.sh/docs/chart_template_guide/debugging/ - Verified Helm template `$` variable scope and `helm template` inspection workflow.

## Issues Found
No technical issues found.

## Review Notes
- Executed live verification using the official `otelcol-contrib` v0.166.0 binary in an isolated `/tmp` scratch directory (cleaned up afterward).
- Verified all 5 environment-variable password expansion cases both via `print-config --mode=unredacted --format=json` and over the wire via `prometheusreceiver` HTTP Basic Authentication.
- Verified all Prometheus `metric_relabel_configs` replacement cases (`'$$1'`, `'$${1}'`, `'$$$$5'`, `'${1}'`, and unbraced `'$1'`), confirming `'${1}'` fails config resolution with an invalid environment-variable name error while the escaped forms resolve and relabel as documented.
- Executed the full local end-to-end test (`target.py`, `collector.yaml`, `otelcol-contrib validate`, `otelcol-contrib print-config --format=json`, `otelcol-contrib --config=collector.yaml`, and `check.py`); all assertions passed.
- Verified all 13 external URLs return HTTP 200, no relative internal blog links exist, formatting complies with all rules (no em dashes, all code fences have language tags, valid heading hierarchy, valid Mermaid diagrams).
