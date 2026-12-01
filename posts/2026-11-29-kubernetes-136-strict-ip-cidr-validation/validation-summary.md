# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Networking, CIDR, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://v1-36.docs.kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/
- https://v1-36.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/apimachinery/pkg/util/validation/ip.go
- https://docs.python.org/3/library/ipaddress.html
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/networking/validation/validation.go
- https://v1-36.docs.kubernetes.io/docs/concepts/services-networking/network-policies/
- https://www.kubernetes.dev/resources/keps/4858/
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/core/validation/validation.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go

## Review and checks

- {"check": "Pinned1.36 implementation and current official docs", "result": "Browsed versioned feature-gate/apply/NetworkPolicy docs, KEP4858 and pinned validator. Read complete ip.go, NetworkPolicy update collection and ValidateIPBlock, core wrappers9673ff and feature-gate table2045ff. Native module ip.go hash exactly matches pinned Kubernetes1.36.0 source."}
- {"check": "Initial harness failures preserved", "evidence": ["[local validation fixture]", "[local validation fixture]"], "result": "Attempt01 Python and shell checks passed; go mod tidy failed because module root enclosed downloaded runtime tests/cache. Probe moved into separate child module. Attempt03 tidy passed; go run failed to compile an untyped nested map literal in the fixture. Fixed fixture only. Neither failed attempt executed native assertions."}
- {"check": "Exact final examples and native helper execution", "evidence": "[local validation fixture]", "result": "Passed with Go1.27.4 darwin/arm64 and apimachinery v0.36.0;16 helper cases validate exact input/error/warning behavior, canonical replacements and old-value allowances. Exact README YAML decoded, both CIDRs passed legacy strict helper; independent netip subset assertion passed. Exact Python fence ran under Python3.9.6 with all3expected values. All3shell fences passed bash -n; kubectl commands were not executed."}
- {"check": "Links, metadata and owned artifacts", "evidence": ["[local validation fixture]", "[local validation fixture]"], "result": "All7technical URLs returned200; final URLs unchanged. Final925words/4fences, author/title/tags/description correct, README-only directory,9fixture artifact hashes and all final fence bytes verified."}
- {"check": "Worktree scope", "result": "Tracked/staged diff name checks empty; scoped untracked status contains only the new README. No Todo/catalog edits or commit performed."}
- {"check": "Fresh isolated native helper and exact README snippets", "result": "Passed 16 apimachinery v0.36.0 cases on Go1.27.4, exact YAML CIDRs/subset, exact Python output and 3 Bash syntax checks. Module validator hash matches pinned Kubernetes v1.36.0. New caches/outputs only; reused prior Go runtime read-only.", "evidence": "[local validation fixture]"}
- {"check": "Official documentation revalidation", "result": "Browsed 1.36 feature gate (beta/default true), kubectl apply, IP validator, NetworkPolicy update/strict-subset validation, NetworkPolicy docs, KEP4858 and Python ipaddress. Findings agree with recovered article."}
- {"check": "Limits", "result": "No API server, kubectl request, full NetworkPolicy admission, CNI, traffic or live immutable Service update executed."}
- {"name": "Final content and coverage", "result": "passed", "details": "Read complete final README and author coverage evidence. Root searched all existing README bodies for strict IP/CIDR/noncanonical workflow and found none before draft. Existing basic NetworkPolicy/Python network articles do not cover1.36 rejection rules and old-value update allowances. Final prose includes root-suggested distinction between kubectl schema validation and server semantic validation."}
- {"name": "Pinned implementation", "result": "passed", "evidence": "root-sources-00856.json", "details": "Independently fetched/read1.36.0 ip.go, core wrappers, NetworkPolicy validation and feature table. Confirmed1.33alpha false/1.36beta true; legacy versus new-field IPv6 canonicalization; leading-zero/mapped-IP/host-bit errors; old CIDR collection; strict exception subset check; no general immutability exemption."}
- {"name": "Exact native and documented example boundaries", "result": "passed", "evidence": "root-artifact-review-00856.json", "details": "Nine artifacts and nine source hashes plus Go archive checksum verified; published module ip.go matches pinned source. All four fences byte-match checked files. Read all16actual helper outputs and corrected Go probe, exact YAML/subset results and Python output. Kubernetes-connected commands only syntax checked; adequate native evidence reused without rerun."}
- {"name": "Official docs and operational meaning", "result": "passed", "details": "Browsed KEP4858 goals/non-goals, versioned apply dry-run/schema flags, NetworkPolicy plugin/additive behavior and Python interface/network distinction. Subnet versus single-host choice is explicit and no blind mask rewrite advised. Article separates API acceptance from CNI connectivity."}
- {"name": "Failure and revision history", "result": "passed", "details": "Attempt01 failed module scanning of nested runtime/cache; attempt03 failed Go fixture map literal compilation. Both stopped before native assertions and are retained with original verifiers/source. Attempt04 passed exact final5c2... bytes. Initial link-fetch hash7e46... predates schema prose clarification; citations and fences unchanged, final structure evidence recorded."}
- {"name": "References and layout", "result": "passed", "details": "All seven cited technical URLs returned200; final links match checked set.925words,4balanced fences, matching metadata and README-only directory. No corrections after final author handoff."}

## Limitations

- Server-connected kubectl fences received Bash syntax checks only; no cluster requests were sent.
- Native helper checks do not run full NetworkPolicy object validation or its update strategy. NetworkPolicy wrapper and old-value collection were separately source-inspected.
- No admission/webhook, immutable field update or CNI/traffic execution.
- Warnings were called directly through GetWarningsForIP/CIDR; no API warning-header test.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `5c2dc8e2648fd90f798cc9f123624cf16db0b0751caa613b45090149d74194c1`
