# How to Monitor Certificate Expiry When an HTTPS Liveness Probe Still Passes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Prometheus, TLS, Monitoring

Description: Close the certificate-validation gap in Kubernetes HTTPS probes with a separate verified TLS check and alerts for expiry, probe failure, and scrape failure.

A green HTTPS liveness probe does not establish that clients will trust the certificate. Kubernetes skips certificate verification for its built-in HTTPS probe. An application can keep responding while clients reject an expired certificate, an unknown issuer, or the wrong hostname.

The [Kubernetes HTTP probe documentation](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#http-probes) documents this behavior. HTTPS still encrypts the connection; the probe is simply not your certificate-validity monitor.

Keep liveness focused on whether restarting a container can restore its local operation. Add a separate TLS monitor that follows the name, trust roots, and network path used by the clients you care about.

## Decide which certificate you need to observe

TLS can terminate at several places. A Pod probe may connect to an application listener, while users see a certificate presented by an ingress controller or external load balancer.

| Check | Destination | What it establishes |
| --- | --- | --- |
| HTTPS liveness | Pod IP and container port | The local HTTPS health request responds under kubelet probe rules |
| User-path TLS monitor | Public or internal service hostname | A client can negotiate TLS and validate the served identity |
| Backend TLS monitor | Backend listener with its expected name | The certificate used on the internal hop remains valid |

Monitor both hops if ingress re-encrypts traffic to the backend. Do not infer backend certificate health from a successful connection to the ingress, or infer ingress renewal from the Secret mounted into a Pod.

## Configure a verified endpoint check

This example uses the configuration supported by [Blackbox Exporter v0.27.0](https://github.com/prometheus/blackbox_exporter/blob/v0.27.0/CONFIGURATION.md). Install and operate the exporter through your normal deployment process.

```yaml
# blackbox.yml
modules:
  verified_https:
    prober: http
    timeout: 5s
    http:
      method: GET
      valid_status_codes: [200]
      follow_redirects: false
      fail_if_not_ssl: true
      tls_config:
        insecure_skip_verify: false
        # For an internal CA, mount the approved trust bundle and set:
        # ca_file: /etc/blackbox/trust/internal-ca.pem
```

Use a hostname URL such as `https://api.internal.example/health/`. This gives the monitor the intended hostname for TLS identity checking and virtual hosting. If you deliberately connect to an IP address, configure an explicit TLS `server_name` and the correct HTTP Host header in a dedicated module.

The endpoint should return a direct 200 response. Disabling redirects makes an accidental redirect visible instead of checking a different destination. A private CA requires a correctly distributed trust bundle; turning off verification would recreate the same gap as the kubelet probe.

Test the exporter manually:

```bash
curl --silent --show-error --get \
  --data-urlencode 'module=verified_https' \
  --data-urlencode 'target=https://api.internal.example/health/' \
  http://127.0.0.1:9115/probe
```

Run this where the exporter is reachable, or use your approved local port-forward. Expect `probe_success 1` and a `probe_ssl_earliest_cert_expiry` timestamp for a valid TLS response. Use the exporter's `debug=true` parameter in a restricted diagnostic session when the check fails.

## Scrape the target through the exporter

```yaml
# Fragment of prometheus.yml
scrape_configs:
  - job_name: verified-https
    metrics_path: /probe
    params:
      module: [verified_https]
    scrape_interval: 1m
    scrape_timeout: 10s
    static_configs:
      - targets:
          - https://api.internal.example/health/
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter.monitoring.svc:9115
```

Replace the exporter address and target. Prometheus's [multi-target exporter guide](https://prometheus.io/docs/guides/multi-target-exporter/) explains why the target becomes a request parameter while the actual scrape goes to the exporter.

## Alert on expiry and missing measurements

Use three complementary conditions in your alerting rules:

```promql
# Certificate lifetime below 14 days.
probe_ssl_earliest_cert_expiry{job="verified-https"} - time() < 14 * 86400
```

```promql
# Target check failed, including TLS or HTTP failures.
probe_success{job="verified-https"} == 0
```

```promql
# Prometheus could not scrape the target's exporter request.
up{job="verified-https"} == 0
```

Choose thresholds and `for` durations that leave enough time for your renewal process. [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) distinguish an active condition from a firing alert after its pending duration.

The expiry metric is the earliest expiration among certificates presented by the peer, as shown in the [exporter's TLS implementation](https://github.com/prometheus/blackbox_exporter/blob/v0.27.0/prober/tls.go). It is a timestamp, not a duration. A failed TLS handshake may leave no usable expiry measurement, which is why the failure alert is necessary. Removed discovery targets require a separate inventory check because all their series can disappear.

Before relying on this monitor, test a near-expiry certificate, a hostname mismatch, and an unreachable exporter in a controlled environment. After renewal, confirm that the certificate actually served on each relevant path has changed. A passing liveness probe remains useful, but certificate trust and renewal now have their own observable result.
