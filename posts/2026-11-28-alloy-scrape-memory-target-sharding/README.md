# How to Reduce Grafana Alloy Scrape Memory by Verifying Target Sharding Across Cluster Peers

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Prometheus, Monitoring, Memory

Description: Verify Alloy cluster membership, shared target identity, and actual scrape ownership before using more replicas to reduce per-process memory.

Adding three Alloy replicas can produce three copies of the scrape workload. Process clustering and component clustering are separate settings, and a healthy membership table alone does not prove that `prometheus.scrape` has distributed its targets.

Start by recording each process's memory, scrape target population, sample rate, and remote-write backlog. Then verify ownership before changing memory limits or adding more replicas. This distinguishes a distribution problem from one exceptionally expensive exporter or a blocked destination.

## Enable both layers

For an existing Helm installation, merge these settings into its values file:

```yaml
controller:
  type: statefulset
  replicas: 3
alloy:
  clustering:
    enabled: true
```

Preserve the installation's configuration, storage, and other values. Grafana's [cluster configuration guide](https://grafana.com/docs/alloy/latest/configure/clustering/configure-alloy/) recommends a StatefulSet for a multi-replica collector pool. A DaemonSet is appropriate when each process needs node-local resources.

Next enable distribution in the scrape component. This complete example uses two network endpoints reachable from every peer:

```alloy
prometheus.scrape "applications" {
  targets = [
    {"__address__" = "api-1.internal:9100", "service" = "api"},
    {"__address__" = "api-2.internal:9100", "service" = "api"},
  ]
  job_name        = "applications"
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

Replace endpoints and supply authentication for your receiver. Use identical component names and target-producing configuration on the peers. For a real fleet, replace the static list with shared service discovery.

The [scrape reference](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.scrape/#clustering) explicitly says the component's clustering block has no effect when process clustering is disabled. The reverse mistake also matters: enabling the process flag without the component block leaves that scrape job undistributed.

## Confirm that peers can communicate

For standalone deployments, an illustrative invocation on the first host is:

```bash
alloy run /etc/alloy/config.alloy \
  --server.http.listen-addr=0.0.0.0:12345 \
  --cluster.enabled \
  --cluster.name=production-scrapers \
  --cluster.node-name=alloy-1 \
  --cluster.advertise-address=alloy-1.internal:12345 \
  --cluster.join-addresses=alloy-2.internal:12345,alloy-3.internal:12345
```

Use a unique node name and advertised address on each host. Bind and firewall the HTTP listener appropriately for the private monitoring network; it also exposes Alloy's UI and diagnostics. Configure cluster TLS where required. Peer communication uses the built-in HTTP server, so copying an unrelated gossip-port convention can leave discovery broken. Check the [run flags](https://grafana.com/docs/alloy/latest/reference/cli/run/) against your installed version.

Open the Clustering page on every peer. All should converge on the same expected membership. A process that sees only itself may legitimately decide that it owns every target. Fix DNS, routing, cluster names, advertised addresses, and network policy before interpreting a memory benchmark.

## Compare target identities and active owners

Inspect the output of the discovery/relabel components on each peer, then the scrape component's debug information. The former establishes the candidate target set; the latter shows the targets actually being scraped and their last results.

Record a small ownership table during a stable period:

| Target | Peer 1 | Peer 2 | Peer 3 |
|---|---|---|---|
| api-1 | active | absent | absent |
| api-2 | absent | active | absent |

Two targets need not occupy all three peers. With hundreds of targets, expect a broader distribution, but equal counts do not imply equal cost. Capture a second observation after several scrape intervals so a membership transition is not mistaken for permanent duplication.

Alloy uses consistent hashing and eventual convergence. Peers must agree on the labels used for ownership. Current Alloy excludes `__meta_` labels and supports explicit `excluded_labels`; do not casually exclude distinguishing labels to hide a discovery inconsistency. Exclusion changes hashing, not target deduplication. If you add a different collector hostname to each candidate target, first determine whether that label is causing peers to hash different identities.

Do not shard embedded Unix exporters or `localhost` targets across arbitrary remote peers. Those endpoints describe the local machine. Keep node-local collection local and shard a separate pool of genuinely interchangeable network targets. Grafana's [clustering overview](https://grafana.com/docs/alloy/latest/get-started/clustering/) explains the interchangeability requirement and uneven load from large targets.

## Recheck memory after ownership settles

Compare the same workload before and after the change. Use independently scraped Alloy process metrics, including resident memory, alongside the scrape component's target gauge and forwarded-sample rate. Inspect `scrape_samples_scraped` and scrape duration to find outsized targets.

Expect fixed runtime and discovery overhead on every peer; adding replicas does not divide every allocation. A single huge target remains assigned as a unit. A remote-write outage can also fill queues even when target ownership is correct. Inspect pending samples, retries, and destination health before increasing concurrency. The [remote-write reference](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/) documents those queue controls.

Finally, stop one peer in staging and confirm the remaining peers take over its targets without exceeding their memory budgets. Configuration validation checks the wiring, but only this controlled deployment test establishes actual ownership, failure capacity, and memory improvement.
