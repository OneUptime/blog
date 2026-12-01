# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, Alloy, Exemplars, Observability, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/prometheus/latest/querying/api/#status
- https://prometheus.io/docs/prometheus/latest/querying/api/#querying-exemplars
- https://prometheus.io/docs/prometheus/latest/configuration/configuration/#tsdb
- https://prometheus.io/docs/prometheus/latest/feature_flags/#exemplars-storage
- https://github.com/prometheus/prometheus/blob/v3.9.0/tsdb/exemplar.go
- https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/exemplar.go
- https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/head.go
- https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/head_append.go
- https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/head_append_v2.go
- https://github.com/prometheus/prometheus/blob/v3.16.0/storage/remote/write_handler.go
- https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.scrape/#clustering
- https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/#troubleshooting
- https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/#endpoint
- https://github.com/grafana/alloy/issues/1117

## Review and checks

- Independently reviewed the entire article and matched its title and path to scope id 10.
- Confirmed author, description and tag metadata match writer evidence; all five tags exist in Tags.md; made no metadata changes.
- Checked Prometheus 3.9.0 ordering predicate and 3.16.0 strict lower window boundary and equal-timestamp value/label ordering directly in official versioned source.
- Confirmed Head.ApplyConfig passes storage.tsdb.out_of_order_time_window to enabled exemplar storage in 3.16.0; checked YAML keys, exemplar feature requirement and ordinary sample impact.
- Traced 3.16.0 remote-write v1 exemplar append errors, v2 out-of-order exemplar partial errors, accepted-data commit, HTTP 400 and written response statistics.
- Checked Alloy consistent-hash ownership, eventual convergence, duplicate-scraper troubleshooting, protobuf_message and send_exemplars settings in official documentation.
- Checked status/buildinfo, status/config, query_exemplars parameters and response shape against official API docs.
- Passed bash -n for both shell blocks; passed the exact jq projection against a representative API response fixture.
- Confirmed all five code fences are balanced, YAML and Alloy snippets are explicitly fragments, and git diff --check passes for the assigned README.

## Corrections

- Clarified that prometheus_tsdb_exemplar_out_of_order_exemplars_total is not a complete rejection count. In Prometheus 3.16.0, headAppenderV2.appendExemplars calls ValidateExemplar, which invokes validateExemplar with appended=false; rejected exemplars never reach AddExemplar and therefore need not increment this counter. Added the pinned appender source and explicit flat-counter caveat.

## Limitations

- No live Prometheus receiver, Alloy cluster or scrape handoff was run; ingestion outcomes were verified by official source paths, not an integration replay.
- YAML, Alloy and PromQL examples were checked against official schema and source manually; no Prometheus or Alloy binary was installed or invoked.
- The historical Prometheus issue #13577 could not be fetched through the web tool; approval relies on the independently fetched versioned implementation, not that issue.
- No npm validation, metadata catalog edits, commits, excluded validation artifacts or automation memory changes were performed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `c37e8ac78ba3f4202e0e9d2f518bd0879173eba3b505f9e2b18d18bcb814fdc6`
