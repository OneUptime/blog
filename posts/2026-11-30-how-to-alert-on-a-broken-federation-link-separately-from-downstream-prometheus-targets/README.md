# How to Alert on a Broken Federation Link Separately from Downstream Prometheus Targets

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Federation, Alerting, Monitoring

Description: Distinguish federation transport failures from source target failures by separating imported up metrics, matching source identity, and testing alert behavior during outages.

A central Prometheus can contain two different meanings of `up`: the result of its own federation scrape and the results of application scrapes performed by the source Prometheus. A broad `up == 0` alert mixes those meanings and can send a network problem to the application team.

Give imported target health its own metric name, preserve source identity, and write separate alerts for the two collection boundaries. This example uses one federation endpoint for the source named `west`.

## Understand the two observations

Prometheus creates `up` for each target it scrapes: one means the scrape succeeded and zero means it failed. This is documented under [jobs and instances](https://prometheus.io/docs/concepts/jobs_instances/). In a federation hierarchy, that interpretation applies at every tier.

| Observation at the destination | What it establishes |
| --- | --- |
| Local `up{job="federation-west"}` is zero | The destination failed to scrape the source's federation endpoint |
| Imported target health is zero | The source failed to scrape that particular downstream target |
| Local link is one and imported health is absent | Collection succeeded, but the expected target-health series is unavailable |

A failed federation scrape can come from networking, authentication, timeout, parsing or ingestion limits. Calling it a link failure identifies the collection boundary, not a proven network root cause.

## Rename only the imported health samples

On the destination, add this scrape job to `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: federation-west
    scrape_interval: 30s
    metrics_path: /federate
    honor_labels: true
    honor_timestamps: true
    track_timestamps_staleness: true
    params:
      match[]:
        - 'up{job="node"}'
    static_configs:
      - targets: ['prometheus-west.internal:9090']
        labels:
          federation_source: west
    metric_relabel_configs:
      - source_labels: [__name__]
        regex: up
        target_label: __name__
        replacement: federated_target_up
```

The imported series retain their source `job="node"` and source `instance` because `honor_labels` is enabled. Reserve `federation_source` for this destination-side label; a conflicting source label would take precedence under that policy. Assign a distinct source identity to each independent endpoint.

The rename applies to samples received in the federation payload. It does not rename the destination's automatically generated `up`, because [metric relabeling excludes automatically generated series](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#metric_relabel_configs). Confirm both names in the destination's expression browser before enabling alerts.

## Define independent alerts

Save the following as `federation-alerts.yml` and include it in the destination's `rule_files` configuration:

```yaml
groups:
  - name: federation-health
    rules:
      - alert: FederationLinkDown
        expr: up{job="federation-west"} == 0
        for: 2m
        labels:
          severity: warning
      - alert: FederatedTargetDown
        expr: |
          (federated_target_up{federation_source="west"} == 0)
          and on (federation_source)
          (up{job="federation-west"} == 1)
        for: 5m
        labels:
          severity: warning
      - alert: FederationLinkMissing
        expr: absent(up{job="federation-west",federation_source="west"})
        for: 2m
        labels:
          severity: warning
```

The downstream alert requires a currently successful link. The `and on (federation_source)` operation retains matching left-hand target series, including their source labels; see [PromQL set operators and matching](https://prometheus.io/docs/prometheus/latest/querying/operators/#logicalset-binary-operators). Do not add `bool` to `== 1`: a false result with value zero would still be a present series for a set operation.

This gate prevents an old imported failure from generating a downstream alert while the link is broken. It also clears or resets that alert when the gate disappears. Choose this behavior deliberately: if an already known application failure must remain firing during a link outage, use a different incident policy or source-local alerting. The `for` timer requires the same alert label set to remain active across evaluations, as described in the [alerting rules reference](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/).

The missing-link alert covers accidental removal of the configured target. It assumes `west` is expected to exist. Generate expected-source rules from inventory when the source list is dynamic; absence cannot infer which sources should exist.

## Exercise the failure combinations

Validate the files before reloading Prometheus:

```bash
promtool check config prometheus.yml
promtool check rules federation-alerts.yml
```

Test with a disposable application target. Stop that target while keeping the source reachable: `federated_target_up` should become zero, the local link should remain one, and only the downstream condition should be active. Restore it, then break the federation endpoint: the local link condition should become active and the gated downstream condition should disappear.

A local Prometheus 3.16.0 source/destination test verified the rename, retained source labels, and both failure classifications. Separate `promtool test rules` cases checked healthy, source-down, link-down, simultaneous-failure and missing-link states, including the pending durations. These tests did not validate Alertmanager routing or a real network failure.

Finally, treat missing target health as its own contract. Removing a target from source discovery does not necessarily produce a persistent zero; the series may disappear. For critical fixed targets, compare against an expected inventory or add a targeted absence rule. Keep source-local application alerts available when the central federation path is unavailable, and route the federation alert to the team that can restore that path.
