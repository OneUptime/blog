# Validation review

Status: validated

Post type: technical tutorial

Technologies: GCP, Prometheus, Exemplars, Troubleshooting, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://docs.cloud.google.com/stackdriver/docs/managed-prometheus/exemplars
- https://prometheus.github.io/client_python/instrumenting/exemplars/
- https://prometheus.github.io/client_python/instrumenting/histogram/
- https://docs.cloud.google.com/stackdriver/docs/managed-prometheus/query-api-ui
- https://docs.cloud.google.com/monitoring/api/ref_v3/rest/v1/projects.location.prometheus.api.v1/query_exemplars
- https://docs.cloud.google.com/sdk/gcloud/reference/auth/print-access-token
- https://prometheus.io/docs/practices/histograms/

## Review and checks

- Read the complete drafted README, assigned scope entry, writer evidence, and manual review steps 1-3. Article is technically relevant and fulfills its counter-exemplar diagnosis title.
- Independently verified Google histogram-only exemplar ingestion, counter exclusion, distribution conversion, managed collection auto-enablement, self-deployed exemplar-storage flag, and Cloud Trace exemplar label requirements against official documentation.
- Independently verified scoped project meaning, OAuth2 authentication, query_exemplars support, GET URL with global location, and RFC3339 start/end parameters against official Google documentation.
- Executed the exact Python code block with Python 3.9.6 and preinstalled prometheus-client 0.25.0. Asserted the expected counter exemplar, le=0.5 histogram exemplar, trace ID, and OpenMetrics EOF.
- Confirmed legacy Prometheus exposition omits the fixture exemplars. Saved focused output outside the repository as post-012-review-fixture-output.txt.
- Both Bash code blocks pass bash -n. Fixture is clearly labeled as standalone output only; endpoint and cloud values are explicitly replaceable placeholders.
- Independently verified histogram count-as-request-rate guidance against official Prometheus documentation.
- Checked section anchors against downloaded official HTML; all four final fragment links exist.
- Title and path match scope; description and tags match writer metadata; all five tags exist in Tags.md; README has no trailing whitespace.

## Corrections

- Corrected Google exemplar ingestion anchor from #enable-ingestion to #prom-exemplars-enable.
- Corrected Google Prometheus HTTP API anchor from #prometheus-http-api to #api-prometheus.
- Corrected Google Cloud Trace integration anchor from #integrate-with-cloud-trace to #trace-compatibility.

## Limitations

- No authenticated Google Cloud query, real managed or self-deployed ingestion, or Cloud Trace lookup was performed. Backend behavior is verified against current official documentation, not a live cloud fixture.
- Shell blocks were syntax-checked; no HTTP scrape of a deployed application or execution of gcloud authentication was performed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `881040371ff04027a467497534b9a7984f7dd166081679663df5f3421dc38c14`
