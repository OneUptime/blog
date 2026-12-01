# How to Alert on Hosts That Stop Sending Metrics Through Grafana Alloy

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Prometheus, PromQL, Alerting

Description: Detect Alloy hosts that stop delivering metrics with independent inventory, stable host labels, and separate scrape-failure and missing-sender rules.

When Alloy scrapes an exporter successfully, it generates `up = 1`. When that scrape fails, it generates `up = 0`. But when Alloy itself stops, it cannot send either value. An alert that only checks `up == 0` therefore misses a common failure: the monitoring agent, machine, or network path has disappeared.

Evaluate sender-presence rules in the receiving metrics system or another independent rule evaluator. A rule running on the failed host cannot reliably notify you that its own process has stopped.

## Give every host a durable identity

Choose a stable identity such as an inventory hostname or machine ID, plus an environment or site namespace. Do not rely on `instance="localhost:9100"`: every host can use that same local scrape address.

For an Alloy deployment scraping a separate Node Exporter, this complete example attaches identity before remote write:

```alloy
prometheus.scrape "host" {
  targets = [{
    "__address__" = "127.0.0.1:9100",
    "host"        = "edge-01",
    "site"        = "warehouse-a",
  }]
  job_name        = "host"
  scrape_interval = "30s"
  forward_to      = [prometheus.remote_write.central.receiver]
}

prometheus.remote_write "central" {
  endpoint {
    url = "https://metrics.example.com/api/v1/write"
  }
}
```

Replace the endpoint and configure its authentication. Generate `host` and `site` from deployment inventory for each machine. If you use Alloy's embedded Unix exporter, apply the same labels to its exported targets with `discovery.relabel` before scraping them. Preserve these labels through subsequent metric and write relabeling. The [scrape component reference](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.scrape/) documents target labels and forwarding.

## Keep expectations outside the monitored sender

Expose an inventory metric from a central inventory exporter, configuration-management system, or other independently collected source:

```text
alloy_host_expected{site="warehouse-a",host="edge-01"} 1
alloy_host_expected{site="warehouse-a",host="edge-02"} 1
```

This metric is your own contract, not an Alloy built-in. Both identities must also occur on the corresponding `up{job="host"}` series. Exporting the expectation from each monitored Alloy host would make it vanish in the same outage and defeat the comparison.

Manage planned retirements in this inventory. A retired host should stop being expected before its collector is removed. Monitor inventory collection separately, including refresh freshness: a continuously scraped inventory exporter can still serve an outdated snapshot.

## Install two different alerts

The first rule catches an active sender reporting unsuccessful scrapes. The second detects an expected sender with no recent scrape result:

```yaml
groups:
  - name: alloy-host-delivery
    interval: 30s
    rules:
      - alert: AlloyHostScrapeFailed
        expr: up{job="host"} == 0
        for: 5m
        labels:
          severity: warning
      - alert: AlloyHostMetricsMissing
        expr: |
          max by (site, host) (alloy_host_expected == 1)
          unless on (site, host)
          max by (site, host) (
            present_over_time(up{job="host"}[10m])
          )
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "No recent host metrics from {{ $labels.site }}/{{ $labels.host }}"
```

`present_over_time` checks for samples, including zero-valued ones. Consequently a failing exporter can keep the sender-presence rule quiet while the scrape-failure rule fires. The `unless` comparison preserves each expected identity absent from the observed set. Aggregation removes unrelated labels such as the inventory exporter's own `job` and `instance`. See the Prometheus [range functions](https://prometheus.io/docs/prometheus/latest/querying/functions/#aggregation_over_time) and [set matching rules](https://prometheus.io/docs/prometheus/latest/querying/operators/#logical-set-binary-operators).

Ten minutes of absence followed by two minutes pending implies roughly twelve minutes after the last sample, plus evaluation and notification scheduling. Choose that budget deliberately. Longer windows tolerate transport interruptions but delay detection.

## Do not use fleet-wide absence to identify one missing host

This query is useful for detecting total loss of the selected stream:

```promql
absent_over_time(up{job="host"}[10m])
```

It cannot enumerate missing hosts. If `edge-02` is still sending, the selection contains samples, even if `edge-01` has vanished. For one explicitly configured host, a selector containing its exact `site` and `host` works; for a changing fleet, use independent inventory.

## Diagnose the path after an alert

Check the host service, the latest received sample timestamp, and other hosts at the same site. Simultaneous missing senders can indicate shared connectivity or receiver trouble rather than many machine failures.

On an accessible host, inspect Alloy's component UI and logs: is discovery still returning the exporter, is the scrape healthy, and is remote write retrying? Alloy [remote write](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/) queues samples in a WAL. Recovery can deliver historical samples whose original timestamps remain old; an HTTP success alone does not prove current telemetry has caught up.

Test healthy delivery, repeated `up=0`, a stopped sender, and one missing host while another stays healthy. Also test inventory failure and label changes. This article's rules were checked with offline Prometheus rule fixtures; deployment-specific ingestion delay, credentials, and notification delivery still need a controlled end-to-end test.
