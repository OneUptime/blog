# Validation review

Status: validated

Post type: technical tutorial

Technologies: Grafana, Prometheus, Exemplars, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://grafana.com/docs/grafana/latest/datasources/prometheus/query-editor/
- https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-standard-options/
- https://github.com/grafana/grafana/blob/main/packages/grafana-data/src/valueFormats/dateTimeFormatters.ts
- https://github.com/grafana/grafana/blob/main/packages/grafana-data/src/valueFormats/categories.ts
- https://prometheus.io/docs/prometheus/latest/querying/api/#querying-exemplars
- https://github.com/prometheus/prometheus/blob/main/web/api/v1/api.go
- https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile
- https://prometheus.io/docs/practices/naming/
- https://raw.githubusercontent.com/grafana/grafana/v11.0.0/packages/grafana-prometheus/src/dataquery.ts
- https://raw.githubusercontent.com/grafana/grafana/main/packages/grafana-data/src/valueFormats/dateTimeFormatters.ts
- https://raw.githubusercontent.com/prometheus/prometheus/main/web/api/v1/api.go

## Review and checks

- Panel JSON parsed successfully.
- Bash exemplar-query example passes bash -n.
- Executed extracted upstream Grafana toSeconds function with simple numeric formatting stubs: 0.25 becomes 250 ms; 1.25 remains 1.25 s.
- All four tags already exist in Tags.md; post directory contains README.md only.
- Independent official documentation/source review confirms exemplar endpoint extracts metric selectors and returns stored observations without expression arithmetic.
- Grafana toSeconds source independently inspected: 0.001 <= abs(value) < 1 formats milliseconds; greater durations choose larger units. The post correctly limits the claim.
- Official documentation confirms range/instant exemplar behavior, presentation-only standard options, classic histogram le aggregation, endpoint parameters and response fields.
- Panel JSON independently parsed; unit s and range/instant/exemplar settings verified against versioned classic query model.
- Bash example independently passes bash -n.
- Exact scoped title, author/description format, existing tags, balanced fences and README-only directory checked.

## Limitations

- No live Grafana panel or Prometheus server used. Formatter check verifies upstream unit branching, not rendering or axis placement.
- Current upstream documentation/source checked; no claim of regression behavior for every Grafana release. Classic target JSON fields were checked against the versioned v11.0.0 query model.
- No live Grafana UI or Prometheus endpoint was exercised.
- No npm validation commands ran; no broad dependency installation or generated post artifacts.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `e1258ef9d3703e421e624c62c3c9f34d4d76e00b658d6c185e3e7e3f25c6ea47`
