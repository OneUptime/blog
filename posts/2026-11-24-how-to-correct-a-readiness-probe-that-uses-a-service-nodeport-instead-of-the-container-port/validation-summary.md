# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Monitoring, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/concepts/workloads/pods/probes/
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://kubernetes.io/docs/concepts/services-networking/service/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/
- https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/
- https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/

## Review and checks

- Independently checked HTTP default Pod-IP target, named HTTP/TCP probe ports versus numeric gRPC ports, Service targetPort and nodePort semantics, kubectl exec container selection, and Ready wait behavior against official docs.
- Three exact Bash blocks passed bash -n.
- Two YAML fragments parsed independently; verified readiness port and Service targetPort both resolve to container port name http/8080 while Service port is 80 and nodePort is 30080.
- Verified scoped H1, author metadata, existing tags, and README-only post folder.
- Both YAML fragments parsed with PyYAML; probe port and Service targetPort resolve to the declared container port name, keeping the NodePort distinct.
- Confirmed balanced code fences, required metadata, existing tags and no exact catalog title.

## Limitations

- No live Kubernetes cluster, kubelet, application listener, or Service routing tests.
- YAML parsing is not Kubernetes API schema/admission validation.
- No live Kubernetes, kubelet, Service routing, or application listener test performed.
- YAML parsing and cross-reference checks are local checks, not Kubernetes API schema or admission validation.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `dcc2c4761cac1bbd46df68d313f6409fe48ed64e426363d4e800d7434a44910b`
