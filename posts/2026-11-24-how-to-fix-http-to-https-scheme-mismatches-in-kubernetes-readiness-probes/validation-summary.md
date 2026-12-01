# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Monitoring, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/concepts/workloads/pods/probes/
- https://kubernetes.io/docs/concepts/services-networking/ingress/#tls
- https://curl.se/docs/manpage.html
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/

## Review and checks

- All three Bash blocks passed bash -n; both YAML fragments parsed and scheme/port mappings asserted.
- Five local HTTP/TLS curl cases passed; --insecure did not rescue HTTPS against a plaintext listener, but allowed the self-signed TLS fixture.
- Confirmed exact title, existing tags, 770 words, balanced fences, and only README.md in the new post directory.
- Read entire README; verified title promise, example/fragment labels, official link targets, current probe scheme and certificate-verification behavior, Ingress termination boundary, named-port and Pod-IP routing details.
- Independently syntax-checked all three Bash blocks and parsed both YAML probe fragments; asserted path and HTTP/8080 versus HTTPS/8443 pairs.
- Ran five independent loopback curl cases using the shown diagnostic flags: plain HTTP passed; HTTPS against plaintext failed both with and without --insecure; self-signed TLS failed verification and passed with --insecure.
- Confirmed exact scope title, recognized tags, and README-only post directory.

## Limitations

- No live Kubernetes, Ingress controller, workload rollout, or node-to-Pod network test.
- Loopback tests validate curl protocol behavior only; kubectl commands were syntax checked and reviewed against official references, not executed against a cluster.
- The protocol comparison uses example workload identifiers and an application-provided /readyz endpoint.
- No live Kubernetes cluster, Ingress, rollout, or kubelet-to-Pod network test.
- The local HTTP/TLS fixture tests curl protocol behavior; kubectl syntax and semantics were reviewed against official references rather than executed against a cluster.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `014777e089089067623b30b70f6b3975c92539ef0546995a97d3c3de39ff449e`
