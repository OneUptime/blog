# How to Reduce Duplicate Metric Scrapes While a Grafana Alloy Cluster Starts

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Prometheus, High Availability, Monitoring

Description: Reduce Alloy startup scrape duplication with working peer discovery, component sharding, and a carefully chosen minimum cluster size and timeout.

During a cold start, several Alloy instances can briefly see themselves as the only collector. Each then owns the entire target set until membership converges. The result can be extra requests to exporters, a CPU spike, and overlapping samples arriving at the metrics backend.

A short overlap during convergence differs from permanent duplicate collection. First establish which one you have. Alloy clustering uses eventual consistency; it is not an exactly-once scraping protocol.

## Confirm the duplicate requests originate from Alloy

Pick one stable exporter and examine its access logs or request counter while starting the collector pool. Compare request times and source addresses with Alloy membership-change logs. Inspect the scrape component's active-target debug information on every peer.

If duplication persists after membership stabilizes, check for a second scrape component, another collector deployment, mismatched target labels, or missing component clustering. A shared dashboard displaying one series does not prove there was only one scrape: identical labels can conceal multiple senders until their timestamps conflict.

All participating processes need clustering enabled, identical scrape component names, and convergent target identities. The component must opt in too. For example:

```alloy
prometheus.scrape "shared" {
  targets = [
    {"__address__" = "api-1.internal:9100"},
    {"__address__" = "api-2.internal:9100"},
  ]
  job_name        = "shared-applications"
  scrape_interval = "30s"
  forward_to      = [prometheus.remote_write.central.receiver]
  clustering {
    enabled = true
  }
}

prometheus.remote_write "central" {
  endpoint {
    url = "https://metrics.example.com/api/v1/write"
  }
}
```

These must be network targets accessible from every peer. Keep local exporters and local files in a separate collection path. See the [scrape clustering contract](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.scrape/#clustering).

## Make peer discovery work before adding a wait

Check the Clustering UI from every instance. Confirm that node names are unique, cluster names match, and the advertised addresses are reachable on Alloy's HTTP listener. Inspect DNS and network policy from the collector network, not only from an administrator's laptop.

If startup logs report failed joins followed by bootstrapping a new cluster, waiting may conceal the underlying connectivity failure for a while. Fix discovery first. The [cluster configuration guide](https://grafana.com/docs/alloy/latest/configure/clustering/configure-alloy/) describes join addresses, discovery, rejoining, and the UI checks.

Use controlled rolling changes when practical. A complete simultaneous restart creates more ownership uncertainty and a larger temporary load than replacing one peer at a time. Still test cold starts: power failures and maintenance can restart everything together.

## Add a minimum size with an explicit timeout

For an existing Helm deployment, this values fragment illustrates a six-peer pool that waits for at least two peers:

```yaml
controller:
  type: statefulset
  replicas: 6
  parallelRollout: true
alloy:
  clustering:
    enabled: true
  extraArgs:
    - --cluster.wait-for-size=2
    - --cluster.wait-timeout=90s
```

Merge it with existing configuration and storage settings. `parallelRollout` avoids an ordered creation pattern in which later Pods cannot be created until the first becomes ready. Verify the rendered StatefulSet and your installed chart version before deploying these [chart values](https://github.com/grafana/alloy/blob/main/operations/helm/charts/alloy/values.yaml).

For a non-Helm deployment, add the same two flags to the existing `alloy run` invocation, alongside its clustering and peer-discovery flags. `--cluster.wait-for-size=0` disables the size requirement. `--cluster.wait-timeout=0` means no timeout. A positive timeout allows processing with available peers when it expires. These are the documented [run flag semantics](https://grafana.com/docs/alloy/latest/reference/cli/run/).

The numbers above are illustrative. Choose the threshold well below normal availability and below the minimum population your scaling and disruption policies permit. The remaining peers need enough capacity for their larger shares. Expiring the timeout does not create that capacity.

## Account for later membership loss

Do not treat the threshold as a startup-only switch. In Alloy v1.22.0, dropping below the minimum can make cluster-enabled components stop processing again. A configured wait timeout is restarted for that transition; expiration allows processing with the smaller membership. The [versioned readiness implementation](https://github.com/grafana/alloy/blob/v1.22.0/internal/service/cluster/cluster_readonly.go) makes this behavior explicit.

For example, setting the minimum equal to all six replicas makes an ordinary one-peer restart affect collection. A lower threshold preserves room for outages. Conversely, too low a threshold may allow a small group to take more load than it can handle. Test both constraints rather than copying the replica count into the flag.

## Verify the result without masking missing data

Repeat cold start, rolling restart, temporary peer isolation, and below-threshold tests in staging. Measure duplicate exporter requests, time until fresh samples arrive, peak memory, and the interval with no active owner. Continue observing after membership appears healthy because ownership updates and scrape scheduling also take time.

Avoid adding Mimir HA replica labels to sharded peers as a quick workaround. Mimir's [HA tracker](https://grafana.com/docs/mimir/latest/configure/configure-high-availability-deduplication/) elects among equivalent replicas; peers that each collect different targets are not interchangeable full replicas. Incorrectly grouping shards can discard unique data.

A successful change reduces startup overlap while keeping a tested collection-availability budget. Some transient overlap remains possible, and backend acceptance of delayed or out-of-order samples is a separate policy.
