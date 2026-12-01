# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Exemplars, Python, Observability, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://opentelemetry.io/docs/specs/otel/metrics/sdk/
- https://opentelemetry.io/docs/specs/otel/metrics/data-model/#exemplars
- https://opentelemetry-python.readthedocs.io/en/latest/sdk/metrics.export.html#opentelemetry.sdk.metrics.export.InMemoryMetricReader
- https://github.com/open-telemetry/opentelemetry-python/blob/v1.41.1/opentelemetry-sdk/src/opentelemetry/sdk/metrics/_internal/exemplar/exemplar_reservoir.py
- https://github.com/open-telemetry/opentelemetry-python/blob/v1.41.1/opentelemetry-sdk/src/opentelemetry/sdk/metrics/_internal/aggregation.py
- https://opentelemetry.io/docs/specs/otel/metrics/sdk/#metricreader
- https://opentelemetry.io/docs/specs/otel/metrics/sdk/#exemplarreservoir
- https://opentelemetry.io/docs/specs/otel/metrics/sdk/#simplefixedsizeexemplarreservoir
- https://github.com/open-telemetry/opentelemetry-specification/issues/3891

## Review and checks

- {"name": "Executed README Python code", "result": "passed", "details": "Isolated external venv with opentelemetry-sdk==1.41.1. Assertions verify cumulative monotonic sums 2,5,5; exemplar values [2],[3],[]; same start timestamp; distinct nonzero trace/span IDs; no exemplar after point end. Exact output captured in post-007-check-output.txt."}
- {"name": "Structure and tags", "result": "passed", "details": "Exact scope H1, author link, description, balanced fenced blocks, 869 words, all five tags already exist."}
- {"name": "Documentation/source verification", "result": "passed", "details": "Browsed current official metrics SDK/data-model and Python API docs; checked v1.41.1 reservoir/aggregation source rather than treating historical issue 3891 as normative."}
- {"name": "Limitations", "result": "documented", "details": "No live Collector, exporter, trace store or dashboard test. Pinned Python SDK behavior is not generalized to all SDKs. Initial strict lower timestamp-bound assertion failed because first measurement timestamp may precede initialized metric start time; article documents ordering caveat, while final check verifies exemplar not after point end."}
- {"name": "Independent technical review", "result": "passed", "details": "Read the complete README and independently opened current official SDK/data model/API documentation and pinned Python source. Confirmed exemplar values are observations, cumulative synchronous points persist across idle collections, and sampling-state reset is distinct from stored-exemplar retention. The historical issue is context, not treated as a normative universal retention policy."}
- {"name": "Exact README example execution", "result": "passed", "details": "Extracted and executed the Python fence directly from the reviewed README using the existing external venv, independently verified installed opentelemetry-sdk==1.41.1, and observed exact output 2 [2], 5 [3], 5 []. All article assertions passed. Additional checks verified increasing collection end timestamps and distinct span IDs."}
- {"name": "Pinned implementation inspection", "result": "passed", "details": "Read pinned repository source and inspected installed InMemoryMetricReader.get_metrics_data and _SumAggregation.collect. get_metrics_data performs a synchronous collection; cumulative values carry forward while exemplars are collected independently. The fixed-size reservoir clears bucket contents and resets its measurement counter."}
- {"name": "Metadata and structure", "result": "passed", "details": "Exact scope title and path match; description and tags match writer metadata; all five tags exist in Tags.md; fenced blocks are balanced. The full program has explicit setup/run instructions and expected output."}
- {"name": "Relevance and title promise", "result": "passed", "details": "The article directly explains cumulative counter exemplar refresh and idle disappearance, with a deterministic backend-free demonstration and production diagnosis guidance."}

## Limitations

- Executed only Python SDK 1.41.1; no claim that other SDKs share its exemplar retention behavior.
- No live Collector, exporter, trace storage, Prometheus, or Grafana validation; the article explicitly limits the exercise to local SDK collection.
- Did not enforce a lower exemplar timestamp bound against first start_time_unix_nano because the documented measurement/start-time initialization ordering can differ; verified exemplar timestamps do not exceed collection end times.
- No npm validation command or repository validation artifacts generated.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `83ca10b352049084ee4deb725fa2c1d037a250e2bc6479565556daba4ce6009d`
