# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Prometheus, TLS, Monitoring

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#http-probes
- https://github.com/prometheus/blackbox_exporter/blob/v0.27.0/CONFIGURATION.md
- https://github.com/prometheus/blackbox_exporter/blob/v0.27.0/README.md
- https://github.com/prometheus/blackbox_exporter/blob/v0.27.0/prober/tls.go
- https://prometheus.io/docs/guides/multi-target-exporter/
- https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/

## Review and checks

- {"executed": "YAML parsed; Bash syntax passed; 14-day threshold arithmetic checked. Module fields compared to pinned official schema.", "limits": "No Blackbox exporter, Prometheus rule engine, or Kubernetes runtime executed. TLS scenario tests are explicit reader acceptance workflow."}

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `df021c7c00eb5a273fe1dfab1b7b59deeae4ad00bcb8dcf280d750e4c0dcd5e5`
