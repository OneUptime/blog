# How to Detect Fluent Bit Collectors That Stop Forwarding After a Certificate-Triggered Hot Reload

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Kubernetes, Monitoring, Troubleshooting

Description: Detect stalled Fluent Bit pipelines after certificate rotation by correlating reload events with input progress, output progress, and downstream canary freshness.

A running pod and a reachable management port do not prove that Fluent Bit resumed collection after a certificate-triggered reload. The process can remain alive while an input stops accepting records or an output stops forwarding them.

Treat certificate rotation as a change that needs a data-path acceptance check. Record when the new files became visible, when the reload was requested, and when a fresh record arrived downstream from each affected collector.

## Separate rotation, reload, and delivery

A secret update and a Fluent Bit reload are separate events. Your sidecar, operator, or deployment automation might connect them, but inspect that mechanism rather than assuming a mounted certificate automatically triggers a reload.

For an HTTP-driven reload, Fluent Bit must enable the management server and hot reload:

```yaml
service:
  http_server: true
  http_listen: 127.0.0.1
  http_port: 2020
  hot_reload: true
```

From the collector's network namespace, capture the reload count and plugin metrics before and after rotation:

```bash
curl -fsS http://127.0.0.1:2020/api/v2/reload
curl -fsS http://127.0.0.1:2020/api/v1/metrics/prometheus
```

The [hot-reload documentation](https://docs.fluentbit.io/manual/administration/hot-reload) describes the count endpoint and HTTP or SIGHUP triggers. The count records reload activity; it is not a receipt from the destination. A localhost binding also means a remote Prometheus server needs an appropriate access arrangement rather than directly scraping the pod IP.

## Prove the rotated files are present

Check the file paths configured by the affected plugin. For plugins using Fluent Bit's common TLS settings, these can include `tls.ca_file`, `tls.crt_file`, and `tls.key_file`. Some integrations, including Kafka plugins, have their own client configuration; use that plugin's reference instead of assuming the common names apply.

Inspect only the public certificate material needed to identify the change:

```bash
openssl x509 -in /fluent-bit/certs/client.crt \
  -noout -serial -dates -fingerprint -sha256
```

The [OpenSSL x509 reference](https://docs.openssl.org/3.0/man1/openssl-x509/) documents these inspection options. A changed fingerprint confirms different certificate bytes; validity dates alone do not prove the peer trusts the new chain or that the configured key matches.

Kubernetes projects Secret updates asynchronously, and a `subPath` mount does not receive automated Secret updates. Check the actual files inside the collector before triggering reload, as described in the [Secret documentation](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod). Preserve the reload timeline and preceding TLS errors so an invalid replacement certificate can be distinguished from a pipeline stall.

## Track the specific input and output

Assign clear aliases to the existing input and output, then confirm their names in the metrics endpoint. The [monitoring reference](https://docs.fluentbit.io/manual/administration/monitoring) documents `name` labels that identify plugin instances or aliases.

For example, suppose the source is named `application_tail` and the destination output is named `primary_sink`. This Prometheus rule identifies continuing ingestion with no corresponding output progress:

```yaml
groups:
  - name: fluent-bit-forwarding
    rules:
      - alert: FluentBitNoForwardProgress
        expr: |
          sum by (job, instance) (
            increase(fluentbit_input_records_total{job="fluent-bit",name="application_tail"}[5m])
          ) > 0
          and on (job, instance)
          sum by (job, instance) (
            increase(fluentbit_output_proc_records_total{job="fluent-bit",name="primary_sink"}[5m])
          ) == 0
        for: 2m
        labels:
          severity: warning
```

Use labels that uniquely identify each collector in your deployment. Prometheus [increase](https://prometheus.io/docs/prometheus/latest/querying/functions/#increase) accounts for counter resets, and [vector matching](https://prometheus.io/docs/prometheus/latest/querying/operators/#logical-set-binary-operators) joins the input and output observations by collector identity.

Use an input and output connected by the intended route, and account for records deliberately dropped by filters. Other traffic on a shared output can mask one stalled source, which is why the canary check below remains necessary. Tune the window for normal buffering and startup delays. This rule requires both series to exist and enough samples to calculate an increase. Monitor scrape failure and missing expected targets separately. For S3, generic output counters do not establish delivery, so use completed-object checks instead.

## Detect inputs that stop collecting too

If both counters are flat, the rule above will not fire. That can mean quiet traffic, a paused input, or a stalled pipeline. A periodic source canary supplies the missing expectation.

Emit a record through the input being tested every 30 seconds, carrying fields such as:

```json
{
  "source_id": "node-a/application",
  "canary_sequence": 42,
  "emitted_at": "2026-11-28T12:00:00Z",
  "message": "certificate-reload-canary"
}
```

Generate a new sequence and timestamp each time. For Tail, write through the same monitored application log path. For a Kafka input, produce into the relevant topic and account for partition assignment: one record does not exercise every consumer. A Dummy input heartbeat bypasses those inputs and cannot demonstrate that their certificate-dependent connections recovered.

At the destination, record the newest received sequence and its creation time for each expected source or collector mapping. Alert when freshness exceeds the agreed delivery budget. Preserve source-to-collector identity so healthy collectors do not hide a stalled replica in an aggregate count. Check producer health and clock skew when interpreting a missing or old canary.

## Use the evidence to recover selectively

| Evidence after reload | Investigation |
| --- | --- |
| Input rises, output is flat | Output connection, retries, TLS trust, and queue growth |
| Both are flat despite confirmed source canaries | Input restart, subscription or file monitoring, and pipeline lifecycle |
| Output rises, destination canary is absent | Routing, downstream acceptance, indexing, and the observer's query |
| Metrics endpoint disappears | Process exit, restart, or management-server failure |

Historical [issue 10518](https://github.com/fluent/fluent-bit/issues/10518) reports a certificate-triggered reload stall on Fluent Bit 3.2.4. It is evidence for testing this failure mode, not proof that current releases share the defect. The [AWS debugging guide](https://github.com/aws/aws-for-fluent-bit/blob/mainline/troubleshooting/debugging.md) explains how to gather configuration and process evidence for an actionable investigation.

Preserve logs, state volumes, and measurements before a controlled restart. Restore a valid certificate configuration if necessary, then confirm fresh source canaries and backlog progress. Avoid a fleet-wide restart based only on one failed collector or a reload log message. Test the exact image and rotation mechanism on a small rollout, and expand only after the data path meets the same acceptance checks.
