# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Monitoring, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/concepts/workloads/pods/probes/
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.35.0/pkg/probe/http/http.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.35.0/pkg/kubelet/prober/prober.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.35.0/pkg/probe/http/request.go
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_events/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/
- https://curl.se/docs/manpage.html
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/probe/http/http.go
- https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/kubelet/prober/prober.go
- https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/probe/http/request.go

## Review and checks

- Bash block 1 syntax passed
- Bash block 2 syntax passed
- Bash block 3 syntax passed
- Readiness YAML parsed and expected fields checked
- Independent local HTTP fixture: exact curl flags returned first 302 response, preserved Host, and sent only one GET without following redirect
- Metadata, tags, fences, and README-only folder verified
- Independently verified official redirect handling and v1.35 warning-to-success branch, URL hostname comparison, Pod-IP default and Host-header separation
- Verified kubectl event filtering and get/watch flags against official command references
- Catalog title search and repository-specific redirect/ProbeWarning search found no prior guide for this failure and remedy.
- Three Bash blocks passed bash -n; final multi-line curl formatting was syntax checked.
- YAML fragment parsed and checked for expected readiness handler, numeric port, and Host header.
- Exact curl options tested against an ephemeral local HTTP server: one GET with configured Host header returned 302 and Location; curl showed that first response without following the redirect.
- Tags confirmed in Tags.md; balanced fences and README-only new directory confirmed.

## Limitations

- No live Kubernetes cluster, kubelet, Pod-network path, or rollout was tested.
- Local HTTP fixture verifies curl first-response inspection only; kubelet behavior was independently source-reviewed.
- No Kubernetes cluster, kubelet runtime, or live application rollout was tested.
- Warning-to-success and URL-host comparison behavior were verified against official documentation and versioned v1.35 source, not reproduced through a live kubelet.
- Local curl fixture checks first-response inspection only, not node-to-Pod network behavior.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `d8ca82dffa0a677d54b7bf56bc61b79da3377a4c6931d3947f66739615bcb81e`
