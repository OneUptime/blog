# How to Validate Prometheus Rule YAML and PromQL with `promtool check rules`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Monitoring, Alerting

Description: Build a reliable promtool validation gate that checks rule structure, PromQL, duplicate-rule lint, and the difference between syntax and alert behavior.

A generic YAML parser can accept a rule file that Prometheus rejects. YAML only describes the document's shape; Prometheus also needs recognized rule fields, valid expressions, and valid rule names. `promtool check rules` checks that Prometheus-specific layer before you send a reload request.

Use the `promtool` binary shipped with the same release as the server that will evaluate the rules. That keeps the checker aligned with the server's supported syntax and features. The examples below were checked with Prometheus 3.16.0, but the workflow does not require upgrading your deployment to that release.

## Start with a complete rule document

Save this as `rules/availability.yml`, creating the directory first:

```yaml
groups:
  - name: availability
    rules:
      - alert: ScrapeTargetDown
        expr: up{job="payments"} == 0
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: 'Scraping {{ $labels.instance }} is failing'
```

The top level is `groups`, not an individual `alert` or a Kubernetes resource. A file containing only the inner `rules` list is a fragment; wrap it in a group before treating it as a deployable rule file. [Rule-file structure](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/).

Run the checker from the directory containing `rules`:

```bash
promtool --version
promtool check rules rules/availability.yml
```

A successful exit establishes that the checker accepted this document. Read diagnostics as well as the exit code when lint is enabled. Do not hide a failure behind an unconditional `echo` or a later command whose success becomes the script's final status.

## Separate syntax errors from unsupported fields

Common failures include incorrect indentation, a missing `expr`, a malformed PromQL range selector, and a field your deployed version does not recognize. For example, `rate(http_requests_total[5m)` has an unmatched delimiter. That is a parse problem, not an alert threshold problem.

Keep custom deployment metadata outside the rule document unless your rendering step removes it. The command offers `--ignore-unknown-fields`, but that is unsuitable as a general production acceptance gate: the server applies strict checks, and ignoring a misspelled field can conceal the error you wanted to catch. [promtool flags](https://prometheus.io/docs/prometheus/latest/command-line/promtool/).

For a `PrometheusRule` custom resource, validate the Kubernetes manifest with the cluster's schema and validate its rendered `.spec` as the native rule document. These are distinct formats. The Operator's API defines `PrometheusRule.spec.groups`; native Prometheus does not read the resource's `apiVersion`, `kind`, or `metadata` wrapper. [Prometheus Operator API](https://prometheus-operator.dev/docs/api-reference/api/).

## Make a directory check fail when it finds no files

For a Bash CI step, explicitly check the input set before invoking the tool:

```bash
#!/usr/bin/env bash
set -euo pipefail
shopt -s nullglob

files=(rules/*.yml)
if ((${#files[@]} == 0)); then
  echo 'No rule files matched rules/*.yml' >&2
  exit 1
fi

promtool check rules --lint=duplicate-rules --lint-fatal "${files[@]}"
```

This example deliberately accepts only `.yml`. Change the patterns if your repository uses `.yaml` too. Passing the expanded array also handles spaces in filenames. Without an explicit empty-set check, a changed directory layout can leave a validation job checking a different set of files from the set you intended.

`--lint-fatal` makes lint findings affect the exit status; duplicate-rule lint is useful for accidental repeated definitions. A successful lint pass still does not establish that every alert has a distinct operational purpose. Review overlapping expressions and routing labels as part of the change.

## Check behavior separately

The example's `== 0` expression selects failed scrape targets. Adding `bool` would change comparison behavior: false comparisons could remain as samples with value zero. An alert is active when its expression returns vector elements, not only when those elements have value one. That change can parse correctly while breaking the alert's meaning. [Alert activation](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/), [comparison operators](https://prometheus.io/docs/prometheus/latest/querying/operators/).

Use `promtool test rules` to prove expected firing behavior. Save this as `availability.test.yml` alongside the `rules` directory:

```yaml
rule_files:
  - rules/availability.yml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'up{job="payments",instance="api-1"}'
        values: '0 0 0'
    alert_rule_test:
      - eval_time: 2m
        alertname: ScrapeTargetDown
        exp_alerts:
          - exp_labels:
              job: payments
              instance: api-1
              severity: warning
            exp_annotations:
              summary: 'Scraping api-1 is failing'
```

```bash
promtool test rules availability.test.yml
```

This fixture supplies a stable failed target for two minutes and asserts the resulting labels and annotation. Add a healthy-target case and a recovery case for a real change. The official [rule-testing format](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) supports synthetic samples and explicit expected alerts.

Finally, validate the complete main configuration with `promtool check config` in an environment containing its referenced files. After deployment, inspect the running rule and evaluation health. Syntax checks, behavioral fixtures, and runtime verification answer different questions; use all three when the rule is responsible for waking someone up.

## References

- [promtool command reference](https://prometheus.io/docs/prometheus/latest/command-line/promtool/)
- [Prometheus rule configuration](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
- [Rule unit tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
