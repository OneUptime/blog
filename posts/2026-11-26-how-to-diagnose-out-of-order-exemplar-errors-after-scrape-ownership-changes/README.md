# How to Diagnose Out-of-Order Exemplar Errors After Scrape Ownership Changes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Alloy, Exemplars, Observability, Troubleshooting

Description: Diagnose exemplar rejection during scraper handoffs by checking receiver versions, write protocols, target ownership, and retained trace IDs.

An Alloy rollout finishes, request-rate graphs look normal, and remote-write logs suddenly mention an out-of-order exemplar. The timestamp in that error belongs to the exemplar observation. It need not match the timestamp of the metric sample carrying it, and losing that exemplar does not necessarily mean losing the sample.

Investigate the receiver's behavior and the scraper handoff together. Historical advice that Prometheus cannot accept out-of-order exemplars no longer applies to every release.

## Identify the receiver and write protocol

Record the receiver version, effective storage configuration, Alloy version, and the endpoint's `protobuf_message` setting. For a Prometheus receiver, these read-only requests capture the first two; replace the local address with your receiver:

```bash
curl --fail --silent --show-error \
  http://localhost:9090/api/v1/status/buildinfo
curl --fail --silent --show-error \
  http://localhost:9090/api/v1/status/config
```

The [Prometheus API reference](https://prometheus.io/docs/prometheus/latest/querying/api/#status) documents these endpoints. A query gateway may not expose the ingesting server's configuration, so obtain equivalent information from the actual storage service when necessary.

Protocol matters. In the [Prometheus 3.16.0 remote-write handler](https://github.com/prometheus/prometheus/blob/v3.16.0/storage/remote/write_handler.go), the v1 path logs exemplar append failures without failing the request solely for those failures. The v2 path can return HTTP 400 for out-of-order exemplars while committing other accepted data and reporting written counts. Consequently, neither HTTP success nor an error count alone proves how many ordinary samples survived. Query samples and exemplars separately.

## Reconstruct one target's handoff

Alloy's [scrape clustering documentation](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.scrape/#clustering) describes ownership based on consistent hashing. Membership changes redistribute targets with eventual consistency. Peers need matching configuration and a convergent view of target labels used for ownership.

A plausible sequence is:

1. Scraper A queues an exemplar observed at 12:00:10.
2. Ownership moves to scraper B, which delivers an exemplar observed at 12:00:20.
3. A's delayed write arrives afterward with the older observation.

This is a diagnostic hypothesis, not proof that every rollout causes rejection. Compare rollout and cluster membership times with queue delays and receiver logs. Keep the complete final metric label set, exemplar labels, observation timestamp, and request protocol for one failing example.

Check for an old Alloy instance still running, mismatched discovery results, and relabeling that collapses distinct targets into identical stored series. Alloy's [remote-write troubleshooting guide](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/#troubleshooting) specifically calls out duplicate scrapers and temporary overlap during cluster changes. A short burst during convergence and errors continuing long after convergence require different remedies.

## Check the version's exemplar ordering rule

In [Prometheus 3.9.0](https://github.com/prometheus/prometheus/blob/v3.9.0/tsdb/exemplar.go), exemplar storage rejects nonduplicate older exemplars relative to the newest exemplar for that series. Increasing the ordinary sample out-of-order window does not change that implementation.

In [Prometheus 3.16.0](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/exemplar.go), older exemplars can be accepted within an out-of-order window. The [TSDB configuration application](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/head.go) passes `storage.tsdb.out_of_order_time_window` to exemplar storage as well. For an already enabled exemplar store, this configuration fragment illustrates a two-minute tolerance:

```yaml
storage:
  tsdb:
    out_of_order_time_window: 2m
  exemplars:
    max_exemplars: 100000
```

Merge it into the existing configuration. It does not enable exemplar storage by itself; check the deployed binary's exemplar-storage feature setting. The [TSDB configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#tsdb) documents the shared setting, which also changes ordinary sample ingestion.

For the 3.16.0 exemplar implementation, an older timestamp must be strictly newer than `newest exemplar timestamp - window`; the exact lower boundary is rejected. Equal timestamps also have value and label ordering checks. Compare complete exemplar records, not timestamps alone.

Choose a tolerance from measured handoff delay and receiver capacity. Verify the exact deployed backend: a managed service or another Prometheus-derived receiver can have different support and tenant policies. A larger window does not correct permanently duplicated scrapers.

## Verify the missing trace IDs directly

Query the receiver immediately, before exemplar buffer turnover obscures the incident. Replace the selector and time range with the failing series and handoff interval:

```bash
curl --fail --silent --show-error --get \
  http://localhost:9090/api/v1/query_exemplars \
  --data-urlencode 'query=handoff_requests_total{job="checkout"}' \
  --data-urlencode 'start=2026-11-26T12:00:00Z' \
  --data-urlencode 'end=2026-11-26T12:05:00Z' \
  | jq '.data[] | {seriesLabels, exemplars}'
```

The [exemplar API](https://prometheus.io/docs/prometheus/latest/querying/api/#querying-exemplars) returns series labels separately from exemplar labels, values, and timestamps. Compare these records with the source observations. Check ordinary metric continuity independently.

For Prometheus's built-in exemplar store, inspect rejection changes around the handoff:

```promql
increase(prometheus_tsdb_exemplar_out_of_order_exemplars_total[5m])
```

This counter is supporting evidence, not a complete rejection count or a list of lost trace IDs. In 3.16.0, the [appender can reject an exemplar during validation](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/head_append_v2.go) before the circular store's append path increments this counter. A flat counter therefore does not rule out rejection. Receiver logs and the narrow API query provide the missing context.

## Apply and verify the smallest fix

Remove unintended scrapers and align discovery first. If legitimate delayed arrivals exceed the deployed receiver's support, upgrade or configure a verified compatible receiver. Then repeat one controlled handoff in staging with known exemplar IDs and check both ingestion errors and retained records.

If temporarily sacrificing trace links is acceptable, Alloy documents [`send_exemplars` on the remote-write endpoint](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/#endpoint):

```alloy
// Fragment inside the affected prometheus.remote_write component.
endpoint {
  url            = "https://metrics.example.net/api/v1/push"
  send_exemplars = false
}
```

Preserve the endpoint's existing authentication and other settings. This stops sending new exemplars; it does not repair ordering or recover discarded ones. Restore forwarding after the handoff test demonstrates the intended retention behavior.
