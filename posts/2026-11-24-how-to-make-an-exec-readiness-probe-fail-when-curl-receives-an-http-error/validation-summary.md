# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Monitoring, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/concepts/workloads/pods/probes/
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.35/#execaction-v1-core
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/
- https://curl.se/docs/manpage.html
- https://everything.curl.dev/http/response.html

## Review and checks

- Independently read official Kubernetes probe/ExecAction semantics and curl HTTP failure, timeout, proxy and response-status options.
- Extracted and parsed exact README YAML with PyYAML; verified command arguments are strings and curl maximum duration is below probe timeout.
- Four shell code blocks passed bash -n.
- Independently executed exact curl command array against an ephemeral local HTTP server: 200/204/302 returned 0, 404/500/503 returned 22. Removing --fail reproduced HTTP 500 returning 0.
- Executed exact strict-200 shell fragment: only 200 succeeded across 200/204/302/404/500/503.
- Confirmed exact scoped title, approved tags, balanced fences and README-only post folder.
- Exact curl command array from YAML tested on local ephemeral HTTP server with curl 8.7.1: 200/204/302 returned zero; 404/500/503 returned 22.
- Without --fail, the same command returned zero for HTTP 500, reproducing the article failure mode.
- Exact-200 shell fragment tested with 200/204/302/404/500/503: only 200 returned zero.
- Four shell blocks passed bash -n; YAML parsed with PyYAML, command arguments verified as strings, curl timeout checked below probe timeout.
- Tags confirmed in Tags.md; 805 words; only assigned README added.

## Limitations

- No live Kubernetes, kubelet, kubectl remote execution or rollout test.
- Local test used macOS curl 8.7.1, not the reader container image.
- Authentication exceptions, TLS, proxy and timeout failure paths were reviewed from official documentation, not exercised.
- No live Kubernetes cluster, kubelet execution, kubectl remote command, rollout or EndpointSlice test.
- Local curl tests used macOS curl 8.7.1 and a controlled HTTP server, not the reader's container image.
- Authentication exceptions, proxies, timeout behavior and TLS were source-reviewed rather than exercised.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `c09ae44fe30a9216bf977379dd2245868b12b08bc018fd61c669731b083d222f`
