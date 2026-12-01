# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Kubernetes Security, Authentication

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/externaljwt/apis/v1/api.proto
- https://www.kubernetes.dev/resources/keps/740/
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/controlplane/apiserver/options/validation.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/controlplane/apiserver/options/options.go
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_whoami/
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/serviceaccount/externaljwt/plugin/plugin.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/serviceaccount/externaljwt/plugin/keycache.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/cmd/kube-controller-manager/app/service_accounts.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/serviceaccount/jwt.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubeapiserver/options/authentication.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/cmd/kube-controller-manager/app/core.go
- https://v1-36.docs.kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/
- https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-auth/740-service-account-external-signing/README.md

## Review and checks

- {"name": "duplicate and prior-worktree review", "result": "passed", "evidence": "[local validation fixture]", "scope": "Catalog and actual adjacent article sections/full reads; no old commands reexecuted; prior128 has no reuse match."}
- {"name": "native protocol and exact examples", "result": "passed", "evidence": "[local validation fixture]", "scope": "Exact Bash fence with explicit kubectl stub; exact Python inspector; native v0.36.0 UDS Metadata/FetchKeys/Sign fixture; strict typed manifest decoding; metadata/identity rejection cases."}
- {"name": "RSA signature and static key-ID behavior", "result": "passed", "evidence": "[local validation fixture]", "scope": "Real RSA2048/SHA256 verification and tamper rejection; extracted verbatim v1.36.0 static lookup returns0 for arbitrary kid and1 for derived kid. No full API-server authentication."}
- {"name": "source and link checks", "result": "passed", "evidence": "[local validation fixture]", "scope": "10 primary article sources return200; cached bytes hashed; author-profile URL excluded."}
- {"name": "pinned module/source identity", "result": "passed", "evidence": "[local validation fixture]", "scope": "externaljwt v0.36.0 api.proto byte-identical to pinned v1.36.0 Kubernetes source; native API/generated bindings hashed."}
- {"name": "revision history", "result": "passed", "evidence": "[local validation fixture]", "scope": "Prior README preserved, all3 fences unchanged, both successful attempts retained; corrections and research miss recorded separately."}
- {"name": "metadata, README-only and path guard", "result": "passed", "evidence": "[local validation fixture]", "scope": "Exact Todo title, author, existing tags, unique catalog entry, README-only post; tracked/staged clean and only owned new README in scoped status."}
- {"name": "Substantive coverage", "result": "passed", "evidence": "root-coverage-00863.json", "details": "Root full-read token-rotation guide and whole-post no-match search; author read Fulcio regression guide and targeted OIDC provider section. Prior128 no reuse match."}
- {"name": "Independent source and procedure review", "result": "passed", "evidence": "root-sources-00863.json", "details": "Full protocol/plugin/cache plus gate, option validation/lifetime, legacy controller, static key getter/authenticator, KEP migration and whoami reference assessed. Trust preflight precedes canary restart; derived kid required during static-verifier overlap."}
- {"name": "Exact examples and native evidence", "result": "passed", "evidence": "root-artifact-review-00863.json", "details": "Three final fences, 108 artifacts, ten article source hashes, four module files and two verbatim source ranges verified. Full Python/Bash harness and Go fixture read: real local UDS RPC and RSA verification; stubbed kubectl identity/credential isolation, negative metadata cases and cleanup. Two native attempts passed."}
- {"name": "Provenance and limits", "result": "passed", "details": "Prior README hash and unchanged fences confirmed; link checks all200; failures/research misses preserved. Full final 1507-word README read; only README in post directory. No live API/KMS or rendered Mermaid claimed."}

## Limitations

- No live Kubernetes API server, TokenRequest, SelfSubjectReview, or ServiceAccount create/delete was executed; kubectl calls were intercepted by a documented fixture shim.
- Strict Pod type decoding checks the fragment schema types, not a complete Pod manifest or server admission.
- Real UDS/gRPC and RSA were exercised locally on macOS with an in-memory synthetic private key; no KMS/HSM, Linux hostPath mount/permissions, signer provider, or HA deployment was tested.
- Native protocol tests do not run the whole Kubernetes plugin/key-cache/startup path; those failure/default/lifetime behaviors are source-reviewed. Only RS256 was exercised; ECDSA support is source-backed.
- Static verifier functions were copied verbatim into an isolated package with import/package/interface scaffolding; this is not a full API-server authentication test.
- The Python inspector deliberately does not verify signatures; an invalid signature is accepted by that metadata inspector, and a separate native RSA verifier rejects signature tampering.
- Rotation/cache overlap, backend outage behavior in a real cluster, nonexpiring legacy-token migration, and remote-verifier trust remain integration tasks.
- Mermaid syntax and direction reviewed manually; diagram not rendered.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `97aed9a51c37f5a74cc28178ee9a1998fed228c8565d976dd2c8685b861b86e7`
