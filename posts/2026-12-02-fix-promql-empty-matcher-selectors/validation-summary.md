# Validation Summary: Fix PromQL Selectors Whose Matchers All Accept Empty Strings

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0)
- PromQL (Instant Vector Selectors, Label Matchers, Regular Expressions)
- `promtool` (`promtool check rules`, `promtool test rules`)

## Sources Consulted
- https://github.com/prometheus/prometheus/blob/v3.16.0/promql/parser/parse.go - Verified `VectorSelector` AST validation checks `n.Name != ""` (skipping the non-empty matcher check for explicit metric names) and otherwise requires `!lm.Matches("")` unless `BypassEmptyMatcherCheck` is set (as for `info()`'s second argument), returning the exact parse error `vector selector must contain at least one non-empty matcher`.
- https://github.com/prometheus/prometheus/blob/v3.16.0/model/labels/matcher.go - Verified `Matcher.Matches(s string)` implements `=`, `!=`, `=~`, and `!~` (negating `m.re.MatchString(s)` for `!~` and using `s != m.Value` for `!=`).
- https://github.com/prometheus/prometheus/blob/v3.16.0/model/labels/regexp.go - Verified `NewFastRegexMatcher` parses patterns with `syntax.Perl|syntax.DotNL` and compiles fully anchored whole-string regexes (`^(?s:pattern)$`).
- https://prometheus.io/docs/concepts/data_model/ - Verified that labels with empty values are treated as equivalent to absent labels and that metric names are internally represented via `__name__`.
- https://prometheus.io/docs/prometheus/latest/querying/basics/#instant-vector-selectors - Verified official selector rules, `#instant-vector-selectors` anchor, full regex anchoring, AND conjunction semantics across multiple matchers (including repeated label names), non-empty matcher requirements, and `__name__` matching.
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified `promtool test rules` CLI invocation and YAML schema (`rule_files`, `evaluation_interval`, `tests`, `interval`, `input_series`, `promql_expr_test`, `eval_time`, `exp_samples`, `labels`, `value`).
- https://prometheus.io/download/ - Verified Prometheus 3.16.0 is an active official release available from the downloads page.

## Issues Found
No technical issues found.

## Review Notes
- Executed the official Prometheus v3.16.0 `promtool` binary locally against the post's exact `bad-rule.yml` and `selectors-test.yml` files: `promtool check rules bad-rule.yml` exited with status 1 and produced `parse error: vector selector must contain at least one non-empty matcher`, and `promtool test rules selectors-test.yml` passed all 7 `promql_expr_test` assertions with exit status 0.
- Tested every selector expression from the prose and summary table (`{job=~".*"}`, `demo_metric{job=~".*"}`, `demo_metric`, `{job=~".+"}`, `{job=""}`, `{job!=""}`, `{job!="api"}`, `{job!~".+"}`, `{job!~".*"}`, `{job=~"^.*$"}`, `{job=~".*",instance="c"}`, `{__name__="demo_metric",job=~".*"}`, `{__name__=~".*"}`, `{__name__=~".+"}`, `{__name__=~"demo_.*"}`, `sum({job=~".*"})`, and `{__name__="demo_metric",job=""}`) with `promtool` v3.16.0; all results matched the post's claims.
- Verified all 8 external URLs return HTTP 200 and resolve to the intended documentation or pinned v3.16.0 source files.
- Verified markdown formatting: no em dashes, all 11 fenced code blocks have language tags and are properly closed, valid heading hierarchy (single H1 followed by H2 sections), no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and valid Mermaid flowchart syntax.
