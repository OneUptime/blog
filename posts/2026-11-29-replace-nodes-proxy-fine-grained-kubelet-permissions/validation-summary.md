# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Kubelet, RBAC, Kubernetes Security

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/registry/core/node/rest/proxy.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/server/auth.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/server/server.go
- https://v1-36.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/
- https://curl.se/docs/manpage.html
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/cmd/kubelet/app/auth.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/plugin/pkg/auth/authorizer/rbac/rbac.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/rbac/v1/evaluation_helpers.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/apiserver/pkg/endpoints/request/requestinfo.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/plugin/pkg/auth/authorizer/rbac/bootstrappolicy/policy.go
- https://kubernetes.io/docs/reference/access-authn-authz/rbac/

## Review and checks

- {"name": "substantive duplicate and reuse review", "result": "passed", "evidence": "[local validation fixture]", "scope": "Author full/targeted reads plus independent root review; exact catalog/hash checks; prior128 no matches; no old technical commands rerun."}
- {"name": "native pinned authorization checks", "result": "passed", "evidence": "[local validation fixture]", "scope": "4typed objects,17endpoint mappings,11filter cases, API-server RequestInfo outer-proxy boundary,4wildcard rules. Verbatim isolated source functions; fake authentication/rules and synthetic handler."}
- {"name": "exact final commands", "result": "passed", "evidence": "[local validation fixture]", "scope": "Unchanged4fences; Bash syntax/apply/can-i passes reused from attempt01; curl success/403 retested after fixture escape correction; HTTP error body/status and restrictive credential files/cleanup verified through shims."}
- {"name": "official links and source identity", "result": "passed", "evidence": "[local validation fixture]", "scope": "9primary article URLs return200;12official source records hashed; native imported RequestInfo byte-matches pinned v1.36 source; extraction provenance checked."}
- {"name": "metadata and workspace guard", "result": "passed", "evidence": "[local validation fixture]", "scope": "Exact requested title, existing tags, author, unique catalog entry, README-only; tracked/staged clean and only owned new README in scoped status."}
- {"name": "preserved failure history", "result": "passed", "evidence": "[local validation fixture]", "scope": "Preparation path failure and initial curl shim escape failure preserved; expected negative checks distinguished; no redundant rerun of native passes."}
- {"name": "Substantive coverage", "result": "passed", "evidence": "root-coverage-00864.json", "details": "Root full-read proxy/general RBAC/kube-hunter guides and targeted five Collector RBAC sections. No replacement workflow/direct-vs-outer-proxy boundary already covered."}
- {"name": "Independent technical source and full content review", "result": "passed", "evidence": "root-sources-00864.json", "details": "Pinned mapper/filter/built-in role, API-server parser/proxy transport, RBAC matcher/helpers and auth cache reviewed, along with official curl options. GET proxy execution capability, role scope, additive groups and cache caveats accurate. All final content and edits read."}
- {"name": "Exact native/example evidence", "result": "passed", "evidence": "root-artifact-review-00864.json", "details": "Four exact fences/typed objects,17 endpoint cases,11filter cases, outer proxy parser,4wildcard rules. Protected-header success/403 fixtures verify argument and cleanup paths with explicit shims. Real infrastructure was not contacted."}
- {"name": "Provenance and limits", "result": "passed", "details": "Initial extraction-path and curl expectation failures retained; later targeted successful rerun matches finalhash and unchanged sources. Nine primary article links200; only README in post; no unexecuted live test claims."}

## Limitations

- No live Kubernetes cluster, API mutation, TokenReview, delegated SAR network call, TLS connection, or container operation was executed.
- kubectl and curl were explicit fixture shims; they test final shell arguments, protected header-file handling, output/error flow and cleanup, not real tool transport or cluster acceptance.
- Typed strict manifest decoding checks types/shape, not server admission or RBAC escalation/bind policy.
- Native request mapper/auth filter/RuleAllows and evaluation helpers were isolated verbatim source with package/import/interface/constants scaffolding; the feature fixture selects the1.36GA branch rather than importing the entire Kubernetes feature registry.
- Native filter uses fake authenticated identity and in-memory supplied rules, plus a synthetic200handler; real binding resolution, aggregation, external authorization modes, webhook caches, TLS SAN/CA, token audience and deployment connectivity remain integration checks.
- Dangerous endpoint names were only request-path strings passed to mapper/filter fixtures; no actual execution, attach, checkpoint, or port-forward handler ran.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `75457771aad335c616561a232009d71ad2109c80d974ad626662fc6e3e83c86d`
