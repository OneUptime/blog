# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Monitoring, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/concepts/workloads/pods/probes/
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/kubelet/prober/worker.go#L287-L303
- https://raw.githubusercontent.com/kubernetes/kubernetes/master/pkg/kubelet/prober/worker.go
- https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/kubelet/prober/prober_manager.go#L309-L350
- https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/
- https://kubernetes.io/docs/reference/kubernetes-api/core/node-v1/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/
- https://jqlang.org/manual/
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.35.0/pkg/kubelet/prober/worker.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.35.0/pkg/kubelet/prober/prober_manager.go

## Review and checks

- Three exact Bash blocks passed bash -n.
- YAML container-spec fragment parsed; startup/readiness ports agree and readiness delay is zero.
- Both exact jq filters executed against false, started-but-unready, missing-status, and restarted-container fixtures; all eight cases passed, with correct container selection and false-value preservation.
- Kubelet v1.35.0 source independently inspected for initial-delay check against Running.StartedAt followed by Started gating. Current master also checked, but article pins implementation claims to v1.35.0.
- Exact title, author, existing tags, balanced fences, and README-only directory verified.
- Independently read pinned v1.35.0 worker lines 287-303: initialDelaySeconds is compared with Running.StartedAt before the separate Started gate; no post-startup timer is initialized there.
- Independently checked v1.35.0 probe-manager startup/result-cache handling and manual readiness trigger; article correctly distinguishes request eligibility from observed API status.
- Rolling probe documentation explicitly says delays begin after startup success; the article discloses this discrepancy and pins its implementation claims rather than presenting documentation prose as measured behavior.
- All three exact Bash blocks passed bash -n.
- The container-spec YAML fragment parsed successfully with matching ports and readiness initialDelaySeconds set to zero.
- Both exact jq filters passed ten independently created cases covering not-started, started-but-unready, ready, restarted, and missing-status snapshots; correct container selection, false values, restart identity, timestamps, and missing-status arrays were verified.
- Verified exact scoped title, author format, existing tags, balanced code fences, and README-only post directory.

## Limitations

- No live Kubernetes cluster, kubelet execution, or vendor build tested.
- Timing table is source-based eligibility reasoning, not a measured request schedule.
- Rolling documentation says delays begin after startup success; the article explicitly discloses that this differs from the pinned kubelet implementation and directs readers to check their node build.
- Offline fixtures verify parsing and filtering, not kubectl watch transport or API propagation timing.
- No live Kubernetes cluster, kubelet execution, vendor build, or application endpoint was tested.
- Timing examples are deductions from the pinned implementation, not measured probe schedules.
- Offline fixtures validate jq selection and formatting, not kubectl watch transport, real-time clocks, or API propagation.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `81fc2c315426bb2d6c77a3562049b9602b3b7442e0326b1f133cb61f7efb86ef`
