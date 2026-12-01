# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Monitoring, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#Probe
- https://curl.se/docs/manpage.html
- https://everything.curl.dev/cmdline/options.html
- https://everything.curl.dev/http/post/json.html

## Review and checks

- {"executed": {"yaml_blocks": 2, "healthy_exit": 0, "unhealthy_exit": 22, "requests": [["POST", "application/json", "{\"check\":\"local\"}"], ["POST", "application/json", "{\"check\":\"local\"}"]]}, "limits": "Local parsed-argv HTTP fixture only; no Kubernetes cluster execution."}

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `7cfff308ee7f602b0cc4280005844ff6070730e0026191091fbda452a20db399`
