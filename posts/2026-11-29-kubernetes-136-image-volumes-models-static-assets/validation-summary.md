# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, OCI, Storage, Container

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://v1-36.docs.kubernetes.io/docs/tasks/configure-pod-container/image-volumes/
- https://docs.docker.com/build/building/base-images/#create-a-minimal-base-image-using-scratch
- https://docs.docker.com/reference/cli/docker/buildx/build/#write-build-result-metadata-to-a-file---metadata-file
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/core/v1/types.go
- https://v1-36.docs.kubernetes.io/docs/concepts/storage/volumes/#image
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go
- https://raw.githubusercontent.com/moby/buildkit/v0.24.0/frontend/dockerfile/parser/parser.go

## Review and checks

- {"check": "Pinned Kubernetes1.36 semantics and primary documentation", "result": "Browsed1.36 image task/volumes docs and Docker scratch/Buildx metadata docs. Read pinned API image source/type comments, ImageVolume/WithDigest feature definitions, image plugin readonly attribute, and image-source validation function. Confirmed GA default and separate alpha digest-status gate; runtime support/formats remain prerequisites."}
- {"check": "Exact final offline examples", "evidence": "[local validation fixture]", "result": "Final7fences extracted unchanged. All6Bash fences passed bash -n; exact asset creation ran with expected contents/modes. Exact digest/manifest fence ran with explicitly synthetic metadata; distinct image and config digests prove field selection. Invalid image digest exits1 before overwriting the successful manifest. Kubernetes/build/push commands not executed."}
- {"check": "Native parser and exact Kubernetes API types", "evidence": "[local validation fixture]", "result": "Go1.27.4 used BuildKit0.24.0 parser to check FROM scratch/COPY layout; decoded generated Pod with k8s.io/api v0.36.0 and checked volume source, digest, pull policy, Linux/amd64 placement, two read-only subPaths and local data contents/permissions. API types source SHA matches pinned Kubernetes1.36.0 bytes exactly. This is typed decode/field assertion, not API/runtime acceptance."}
- {"check": "Preserved initial harness failure", "evidence": "[local validation fixture]", "result": "Local asset/render/negative-digest checks passed; native probe failed its scratch-base assertion because fixture compared uppercase parser Node.Value to lowercase. Source confirms original casing; changed fixture comparison to EqualFold. Initial verifier and main preserved. No README change or executed image-build failure occurred."}
- {"check": "Links, metadata and scoped artifact guard", "evidence": ["[local validation fixture]", "[local validation fixture]"], "result": "All6technical article links HTTP200; 1038words/7fences; README-only directory, exact author/title/description and existing tags. All16artifact hashes and final fence bytes match successful evidence. Tracked/staged diff names empty and scoped status only new README; no Todo/catalog edits or commit."}
- {"check": "Prior native validation provenance, freshly verified", "evidence": "[local validation fixture]", "result": "Unchanged README hash; all16prior execution artifact hashes and7exact fence bytes verified. Six Bash fences pass fresh syntax check. Read full successful verifier, commands, results and limitations. Prior asset/render/invalid-digest fixtures and pinned BuildKit parser/KubernetesAPI native checks passed; not rerun without new concern."}
- {"check": "Fresh primary documentation review", "result": "Browsed versioned task/volume docs, Buildx metadata docs and pinned feature source, including stable/runtime distinction and alpha digest-status gate. No discrepancy found."}
- {"check": "Limits", "result": "No build/push, registry, API request/admission, CRI mount, runtime read-only check or model inference executed. Synthetic metadata and typed decode are explicitly limited."}
- {"name": "Coverage and full final prose", "result": "passed", "evidence": "root-coverage-00857.json", "details": "Root full-read closest Podman article and final857 README, checked author catalog/prior128 evidence. Kubernetes API/runtime/mount workflow is new; old generic OCI and Podman commands are not represented as freshly validated."}
- {"name": "Version-specific claims", "result": "passed", "evidence": "root-sources-00857.json", "details": "Independently browsed versioned volume/task docs, Docker scratch and Buildx metadata docs; read exact1.36.0 API comments and feature table. GA ImageVolume and separate alpha-disabled digest-status gate, read-only semantics, subPath root, credentials, pull policy, lifecycle, platform constraints and runtime-format caveats align."}
- {"name": "Exact examples and native artifacts", "result": "passed", "evidence": "root-artifact-review-00857.json", "details": "Seven exact fences,16artifact hashes and7official source hashes verified. Reviewed actual manifest, go.mod, full probe/verifier, synthetic metadata, local asset outputs and native result. Invalid digest exits before overwrite. Parser and Kubernetes typed decoding checks accurately bounded; no need repeat adequate successful execution."}
- {"name": "Failure preservation", "result": "passed", "details": "Initial fixture compared Node.Value against lowercase from/copy while input casing remained uppercase; Dump renders lowercase. EqualFold fixes only fixture. Original script/source/log retained, README unchanged. Root initial explanatory note corrected after direct source read."}
- {"name": "Links, metadata and allowed files", "result": "passed", "details": "Six technical citation URLs200;1038words and7balanced fences. Metadata matches title/description/current tags; new post directory contains README.md only. Final author structure evidence agrees."}

## Limitations

- Docker/Buildx and container runtime were unavailable; image build and registry push were not executed.
- Build metadata is a named synthetic local fixture with distinct image/config digest values, not a published artifact.
- Pod YAML decoded against exact1.36.0 API types; this is not API-server schema/admission or full Pod semantic validation.
- kubectl fences received Bash syntax checks only; no requests, CRI pulls/mounts, read-only runtime probe or model inference executed.
- Source inspection supports runtime semantics and feature maturity; native probe does not reproduce kubelet/CRI behavior.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `504870f5a79fa6882ce1d82a176ff0dca6e7936ff02e979ca4566bf1c120084c`
