# Fix PromQL Selectors Whose Matchers All Accept Empty Strings

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, PromQL, Labels, Troubleshooting

Description: Fix PromQL's non-empty matcher error without accidentally excluding unlabeled series, and test regex, negative, and metric-name selectors with promtool.

This selector looks like it should find every job, but Prometheus rejects it:

```promql
{job=~".*"}
```

The error is `vector selector must contain at least one non-empty matcher`. If you meant to inspect a particular metric, give it a name:

```promql
demo_metric{job=~".*"}
```

Here the job matcher imposes no additional restriction, so `demo_metric` alone would also work. If you instead meant “any metric with a nonempty job label,” use:

```promql
{job=~".+"}
```

Those repairs answer different questions. The first includes series without a populated `job`; the second excludes them. The examples below are verified with **Prometheus 3.16.0 `promtool`**, available from the [official downloads](https://prometheus.io/download/).

## Test the matcher against the empty string

For an ordinary PromQL vector selector, specify a metric name or include at least one matcher that **does not match `""`**. A regex containing characters is not necessarily such a matcher: `.*` allows zero characters.

The [pinned parser](https://github.com/prometheus/prometheus/blob/v3.16.0/promql/parser/parse.go) checks this explicitly with `Matches("")`. It rejects the selector when every matcher accepts that value. This check helps prevent an unintended selection across all metric families; it does not inspect whether your database currently contains matching series.

```mermaid
flowchart TD
    Q["Ordinary vector selector"] --> N{"Explicit metric name?"}
    N -->|Yes| V["Pass this validation check"]
    N -->|No| M{"Does any matcher reject the empty string?"}
    M -->|Yes| V
    M -->|No| E["Reject before evaluation"]
    V --> R["Evaluate all matchers against series labels"]
    R --> O["Result may contain series or be empty"]
```

Apply the operator as well as its string argument. The [matcher implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/model/labels/matcher.go) negates the regex result for `!~` and compares unequal values for `!=`.

| Matcher | Accepts `""`? | Valid as the sole matcher without a metric name? |
|---|---|---|
| `job=~".*"` | Yes | No |
| `job=~".+"` | No | Yes |
| `job=""` | Yes | No |
| `job!=""` | No | Yes |
| `job!="api"` | Yes | No |
| `job!~".+"` | Yes | No |
| `job!~".*"` | No | Yes, but returns no series |

The last row is a useful diagnostic counterexample. Negating a pattern that matches every string rejects every label value, including an absent label's empty value. It passes the non-empty-matcher check while selecting nothing. Syntactic acceptance does not guarantee a useful result.

## Account for absent labels and conjunctions

Prometheus treats an empty label value as equivalent to a missing label, as documented in its [data model](https://prometheus.io/docs/concepts/data_model/). Consequently, `demo_metric{job!="api"}` includes series without `job`: the empty value is not `api`.

When your requirement is a populated job other than `api`, require both conditions:

```promql
demo_metric{job!="",job!="api"}
```

```mermaid
flowchart LR
    S["demo_metric series<br/>a: api<br/>b: worker<br/>c: job absent<br/>e: api-v2"]
    S --> N["Exclude job api"]
    N --> R["Instances b, c, e"]
    S --> P["Require nonempty job<br/>and exclude api"]
    P --> T["Instances b, e"]
```

Matchers inside one selector are joined with AND, including repeated matchers for the same label. Only one must reject the empty string to satisfy the parser, but every matcher must pass for an actual series to be returned. For example, `{job=~".*",instance="c"}` is valid because of `instance="c"`; it still permits a missing job. See the [selector reference](https://prometheus.io/docs/prometheus/latest/querying/basics/#instant-vector-selectors).

Regex matching is fully anchored. `job=~"api"` selects `api`, not `api-v2`; use `job=~"api.*"` when a prefix match is intended. Adding anchors around `.*` does not make it reject an empty value. The [regex implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/model/labels/regexp.go) applies whole-string matching.

## Use metric-name constraints deliberately

A metric name is represented by the internal `__name__` label. This is an equivalent named selection:

```promql
{__name__="demo_metric",job=~".*"}
```

The empty-string rule still applies to regex matchers on `__name__`. `{__name__=~".*"}` is rejected; `{__name__=~".+"}` is accepted. The accepted version can cover essentially every named metric family, so it is usually a poor repair for a query intended to examine one family.

Prefer the actual metric name, or a deliberate family such as `{__name__=~"demo_.*"}`. Adding a name does not make a high-cardinality metric cheap to query. Parser validity, intended selection, and query cost are separate checks.

Wrapping an invalid selector in `sum(...)` does not bypass validation. Fix the selector inside the expression before investigating data availability or aggregation results.

## Reproduce the error and verify the selected identities

Save this as `bad-rule.yml`:

```yaml
groups:
  - name: selector-check
    rules:
      - record: demo:bad
        expr: '{job=~".*"}'
```

Run:

```bash
promtool check rules bad-rule.yml
```

A nonzero exit with the non-empty-matcher error is expected. This demonstrates a parser rejection, independently of any scrape data.

Next save this as `selectors-test.yml`. It checks exact labels and sample values, including zero and a negative value; neither is equivalent to an absent label or absent series.

```yaml
rule_files: []
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'demo_metric{job="api",instance="a"}'
        values: '1'
      - series: 'demo_metric{job="worker",instance="b"}'
        values: '0'
      - series: 'demo_metric{instance="c"}'
        values: '-2'
      - series: 'demo_metric{job="api-v2",instance="e"}'
        values: '5'
      - series: 'other_metric{job="api",instance="x"}'
        values: '9'
    promql_expr_test:
      - expr: 'demo_metric{job!="api"}'
        eval_time: 0m
        exp_samples:
          - labels: 'demo_metric{job="worker",instance="b"}'
            value: 0
          - labels: 'demo_metric{instance="c"}'
            value: -2
          - labels: 'demo_metric{job="api-v2",instance="e"}'
            value: 5
      - expr: 'demo_metric{job!="",job!="api"}'
        eval_time: 0m
        exp_samples:
          - labels: 'demo_metric{job="worker",instance="b"}'
            value: 0
          - labels: 'demo_metric{job="api-v2",instance="e"}'
            value: 5
      - expr: '{job=~".*",instance="c"}'
        eval_time: 0m
        exp_samples:
          - labels: 'demo_metric{instance="c"}'
            value: -2
      - expr: '{job!~".*"}'
        eval_time: 0m
        exp_samples: []
      - expr: 'demo_metric{job=~"api"}'
        eval_time: 0m
        exp_samples:
          - labels: 'demo_metric{job="api",instance="a"}'
            value: 1
      - expr: 'demo_metric{job=~"api.*"}'
        eval_time: 0m
        exp_samples:
          - labels: 'demo_metric{job="api",instance="a"}'
            value: 1
          - labels: 'demo_metric{job="api-v2",instance="e"}'
            value: 5
      - expr: '{__name__="demo_metric",job=""}'
        eval_time: 0m
        exp_samples:
          - labels: 'demo_metric{instance="c"}'
            value: -2
```

Run the [official expression test command](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/):

```bash
promtool test rules selectors-test.yml
```

All seven expression tests should pass. They demonstrate that an unnamed selector can be valid, that a negative equality matcher includes an absent label, and that a valid negative regex can return an empty vector. The anchored-regex cases also distinguish `api` from `api-v2`.

These checks use local synthetic series with Prometheus 3.16.0. They establish parser and selection behavior, not the cost of a broad selector against your production database or the behavior of a different PromQL-compatible backend. Keep the metric family and identity filters aligned with the question you intended to ask.
