# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Monitoring, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/concepts/workloads/pods/probes/
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://kubernetes.io/docs/concepts/workloads/pods/
- https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/
- https://raw.githubusercontent.com/Kludex/uvicorn/main/docs/settings.md
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/
- https://curl.se/docs/manpage.html

## Review and checks

- Bash block 1 syntax passed
- Bash block 2 syntax passed
- Bash block 3 syntax passed
- Bash block 4 syntax passed
- YAML parsed; named probe port resolves to declared container port; host omitted
- Bash block 6 syntax passed
- All article tags exist in Tags.md; metadata matches scoped title and README-only layout.
- Catalog-title and substantive coverage searches found no guide diagnosing this kubelet-to-Pod-IP versus application-loopback mismatch.
- YAML parsed; named port matches containerPort and host defaults to Pod IP
- Independently checked Kubernetes HTTP default Pod-IP target, hostNetwork exception, shared Pod loopback, named HTTP probe port and kubectl exec/wait usage against official documentation.
- Independently checked Uvicorn default host, IPv4/IPv6 binding, APP syntax and CLI-over-environment precedence against official upstream settings.
- Verified exact scoped title, existing tags, and README-only post directory.

## Limitations

- No live Kubernetes, Pod network, curl request, or server execution was performed.
- Uvicorn is not installed locally; its flags, default bind address and CLI precedence were checked against official documentation.
- Bash/YAML checks validate syntax and internal example consistency, not deployment reachability.
- No live Kubernetes, kubelet network path, Service, curl request, or Uvicorn execution was performed.
- Syntax and configuration consistency checks do not establish deployment reachability.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `140d0d32e7a7a004678fb4cea2191ad7a768cdab872328c47f736f2512700da8`
