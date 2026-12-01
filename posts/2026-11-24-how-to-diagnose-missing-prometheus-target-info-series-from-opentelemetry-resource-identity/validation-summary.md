# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Prometheus, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/guides/opentelemetry/
- https://prometheus.io/docs/prometheus/latest/querying/api/
- https://prometheus.io/docs/prometheus/latest/querying/basics/
- https://prometheus.io/docs/prometheus/latest/configuration/configuration/
- https://opentelemetry.io/docs/specs/semconv/resource/service/
- https://opentelemetry-python.readthedocs.io/en/latest/sdk/resources.html
- https://opentelemetry-python.readthedocs.io/en/latest/sdk/metrics.html
- https://raw.githubusercontent.com/prometheus/prometheus/main/storage/remote/otlptranslator/prometheusremotewrite/helper.go
- https://raw.githubusercontent.com/prometheus/prometheus/v3.5.0/storage/remote/otlptranslator/prometheusremotewrite/helper.go

## Review and checks

- Exact Python resource fragment executed using existing Python SDK 1.39.0 fixture; UUID v4 and service identity assertions passed.
- Integrated that resource with InMemoryMetricReader/MeterProvider and verified a datapoint service.name remains separate from the resource service.name.
- Bash query block passed bash -n.
- All selected tags exist in Tags.md; balanced code fences and 874 words.
- Compared v3.5.0 and current upstream translator source for identity-only omission behavior.
- Read mapped README in full.
- Confirmed mapped post is in Blogs.json.
- Verified README hash matches writer evidence.
- Independently opened official Prometheus documentation and checked identity mapping and retention behavior.
- Confirmed primary mapped README is in current Blogs.json.
- Read both candidate README files in full.
- Searched catalog for OTLP/resource/Prometheus coverage and all post READMEs for keep_identifying_resource_attributes.
- Checked official Prometheus guide: keep_identifying_resource_attributes retains the identifying fields on target_info in addition to job/instance; resource promotion is a separate ordinary-series configuration.
- Independently compared addResourceTargetInfo in current upstream and v3.5.0: current guard includes !KeepIdentifyingResourceAttributes; v3.5.0 returns for identity-only resources before applying retention.
- Confirmed native OTLP scope, service identity to job/instance mapping, retention default, query limit/time parameters and five-minute default lookback against official docs.
- Executed exact Python fragment plus independent InMemoryMetricReader/MeterProvider assertions with SDK 1.39.0. UUID v4 and provider resource identity passed; datapoint service.name remains separate.
- Exact Bash block passed bash -n.
- Title and existing tags match scope; code fences balanced; README unchanged.

## Limitations

- No live Prometheus server, native OTLP request, Collector or backend query was executed.
- No Prometheus binary/promtool was available; query API and selector usage were checked against official documentation.
- Translator behavior was source-reviewed, not executed; article explicitly distinguishes older v3.5.0 behavior from current upstream implementation.
- Coverage audit only; no comprehensive revalidation or modification of existing article and no live Prometheus tests.
- Coverage audit only; no live Prometheus test and no comprehensive technical revalidation or edits to existing articles.
- No live Prometheus, OTLP ingestion, Collector or backend query performed.
- Translator behavior source-reviewed rather than runtime-tested; no release boundary beyond the explicitly compared v3.5.0 and current upstream source is claimed.
- Python code is intentionally a resource-construction fragment, not a complete exporter setup.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `4cd4b83f93981268b7114fcf9c0698a87a899e0d9892573d9641cecc824d6c4d`
