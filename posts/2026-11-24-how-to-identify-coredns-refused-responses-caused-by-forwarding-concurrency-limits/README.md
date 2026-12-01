# How to Identify CoreDNS REFUSED Responses Caused by Forwarding Concurrency Limits

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CoreDNS, Troubleshooting

Description: Distinguish CoreDNS forwarding-concurrency rejections from upstream REFUSED replies by correlating the same replica's responses, rejection counter, and forwarding latency.

An application reports intermittent DNS failures, and a manual query returns `REFUSED`. That response alone does not identify the rejecting component. An upstream resolver can refuse a query, but CoreDNS can also reject it locally before making an upstream request.

Diagnose the origin before changing resolver access controls or raising a limit. Capture the affected replica, query name, record type, and incident window together.

## Understand the admission limit

The [`forward` plugin](https://coredns.io/plugins/forward/) uses `max_concurrent` to bound concurrent requests through that forwarder. Once the limit is occupied, another matching request receives `REFUSED`; this rejection does not count as an upstream health-check failure. It is an in-flight limit, not a per-second allowance or a per-client quota.

The [v1.13.0 implementation](https://github.com/coredns/coredns/blob/v1.13.0/plugin/forward/forward.go#L90-L104) increments the rejection counter and returns before selecting an upstream. Consequently, adding `failover REFUSED` cannot rescue a request rejected at this admission check: that option handles responses received from upstreams later in the forwarding path.

A quiet health-check graph therefore does not rule out local saturation.

## Confirm the response from one replica

Start with the CoreDNS Pods and configured Corefile. Adjust the namespace, selector, and ConfigMap name if your installation differs:

```bash
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
kubectl -n kube-system get configmap coredns -o jsonpath='{.data.Corefile}{"\n"}'
```

Inspect the matching zone and its `forward` block, including imported configuration. A file currently stored in a ConfigMap is not, by itself, proof that every process successfully loaded it; check the deployment's reload/rollout status and logs.

From the affected client Pod, or a diagnostic container with equivalent network access, query a selected CoreDNS Pod IP. Replace both example values with the actual replica and failing name:

```bash
DNS_IP=10.244.2.15
TARGET=api.example.net.

dig @"$DNS_IP" "$TARGET" A   +time=2 +tries=1 +noall +comments +answer +stats
```

Keep the response header and server address; `+short` hides the response code you need. Test the application's actual record type, including AAAA when relevant. This direct-replica comparison removes Service selection from that particular observation; repeat through the normal resolver afterward. [Kubernetes DNS diagnostics](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/) and [dig options](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility).

A successful low-rate query does not disprove an intermittent saturation problem. Correlate observations with the incident window rather than flooding production DNS to force a reproduction.

## Read the dedicated rejection counter

CoreDNS exposes metrics through the `prometheus` plugin, normally at `/metrics` on port 9153. Inspect the actual address in your Corefile. To inspect the same named Pod, run this in one terminal:

```bash
POD=coredns-example
kubectl -n kube-system port-forward "pod/$POD" 19153:9153
```

After the tunnel is ready, fetch a snapshot in another terminal:

```bash
curl --fail --silent --show-error --max-time 3   --output coredns-metrics.txt http://127.0.0.1:19153/metrics
```

After a successful fetch, inspect the `coredns_forward_max_concurrent_rejects_total` sample. Record another snapshot during the affected interval. Stop the tunnel with Ctrl-C. The tunnel inspects metrics through an administrative path; it does not test the application's DNS route. [Metrics endpoint](https://coredns.io/plugins/metrics/) and [port-forward reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/).

For an already-scraped deployment, graph these separately in Prometheus, adjusting the job selector:

```promql
rate(coredns_forward_max_concurrent_rejects_total{job="coredns"}[5m])
```

```promql
rate(coredns_proxy_request_duration_seconds_count{
  job="coredns", proxy_name="forward", rcode="REFUSED"
}[5m])
```

The first measures local admission rejections. The second counts measured upstream exchanges returning `REFUSED`, by their available target and upstream labels. Keep replica/instance labels when comparing them; a cluster-wide total can hide the affected process. These are different populations, so do not assume their rates must match client errors. [Forward metrics](https://coredns.io/plugins/forward/#metrics).

The rejection counter has no built-in zone or upstream labels in the [v1.13.0 metric definition](https://github.com/coredns/coredns/blob/v1.13.0/plugin/forward/metrics.go). A rise identifies rejection in that process, not which of several forwarding blocks caused it. Use the effective configuration and query logs to narrow that down. Preserve scrape labels that identify the Pod.

`rate` accounts for counter resets; missing samples are not zero rejections. Check scrape health and process restarts before interpreting a flat or absent graph. [Prometheus rate semantics](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate).

## Fix the pressure, then verify the same signals

If local rejections rise, compare upstream latency, forwarded traffic, cache misses, and replica distribution over the same window. Slower upstreams hold admission slots longer even when request rate stays steady. Reduce unnecessary lookups or repair the slow forwarding path before assuming a larger limit is the answer.

For sizing, the forward documentation suggests starting above expected upstream query rate multiplied by latency. Treat that as a baseline, with measured burst headroom and memory constraints, not a universal value such as `1000`. Raising the limit can move overload to the upstream resolver.

Test one change in a controlled rollout, then compare the same replica-level rejection rate, upstream latency, and application lookup outcomes. If client `REFUSED` replies continue while the local counter stays flat and scrapes are healthy, investigate upstream policy or another responding DNS component instead. A falling local counter is useful evidence; application recovery is the final check.
