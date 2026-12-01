# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, CSI, Storage

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/volume/csi/csi_mounter.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/storage/v1/types.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/storage/validation/validation.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/token/token_manager.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/registry/core/serviceaccount/storage/token.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/authentication/v1/types.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go
- https://kubernetes-csi.github.io/docs/token-requests.html
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/
- https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/
- https://kubernetes.io/blog/2026/01/07/kubernetes-v1-35-csi-sa-tokens-secrets-field-beta/

## Review and checks

- {"name": "Coverage decision at current hashes", "result": "passed", "evidence": "[local validation fixture]", "scope": "Reused root full/targeted reviews of4 existing articles and whole-repo search; verified catalog membership and unchanged hashes. No128preserved candidate."}
- {"name": "Native exact merge patch, API decoding and illustrative payload", "result": "passed", "evidence": "[local validation fixture]", "details": "[local validation fixture]", "scope": "Exact YAML patch applied by JSON merge patch; unrelated fields preserved, prior audiences replaced. Strict API0.36 CSIDriver/ServiceAccount/Pod decoding and wiring; unknown-field rejectioncontrol. Redacted payload decodes as TokenRequestStatus audience map and nestedJSONstring."}
- {"name": "Shell and post structure", "result": "passed", "evidence": "[local validation fixture]", "scope": "All4bash fences syntax-checked; exact title, currenttags, READMEonly, balancedfences, no trailing whitespace."}
- {"name": "Exact final jq query", "result": "passed", "evidence": "[local validation fixture]", "scope": "Final query extracted from README exercised against configured and unset synthetic nativeAPI snapshots; verifies defaults and safe metadataonlyprojection."}
- {"name": "Final prose correction and unchanged fixtures", "result": "passed", "evidence": "[local validation fixture]", "scope": "Root identified TTL precision issue; writer corrected phrase to returnedTokenRequest lifetime. Original README/hash preserved. All7fences identical, so successfulnative/shell/jq results apply to finalREADME; finalstructurechecked."}
- {"name": "Pinned behavior and command review", "result": "passed", "evidence": "[local validation fixture]", "scope": "Token identity/binding, transports, TTLbounds/issuance, refresh and republish source-reviewed. Kubectlget/describe/apply/patch flags reviewed, not run against API."}
- {"name": "Scope protection", "result": "passed", "scope": "git diff --check clean; trackedandstageddiffempty. Only new866README intendeduntracked repooutput; no catalog/Todo/index/commits or globalmemory changes."}
- {"name": "Full final content and pinned official source review", "result": "passed", "evidence": "root-sources-00866.json", "details": "Identity/Pod binding, transport optin, uniqueaudiences/durationbounds, cache/refresh/lifetime, republish and JWT revocation boundaries reviewed."}
- {"name": "Substantive coverage", "result": "passed", "evidence": "root-coverage-00866.json"}
- {"name": "Exact examples/native evidence", "result": "passed", "evidence": "root-artifact-review-00866.json", "details": "Full native main/output read,27artifact hashes/8source hashes/7fences/2pinned module types checked; 3strictAPIobjects, exact mergepatch preserves settings/replacesaudiences, 4shellsyntaxchecks and2jq snapshots passed."}
- {"name": "References/structure", "result": "passed", "evidence": "item-00866-links.json", "details": "Nine URLs200, README-only and exact correctedhash; prior passing checks reused after unchangedfences verification."}

## Corrections

- {"time": "2026-11-29T11:28:33.115130+00:00", "requested_by": "/root independent review", "before_sha256": "dc36bd98736863ba8f4f16d0031d688f2989303cd3eb1f4d2137343d60eb4eea", "final_sha256": "f456d2ab5b7b097a47ddd8dc47c46a8636c33c817d1a651e233fd734ad27fd0a", "change": "Clarify token manager bases refresh threshold on lifetime recorded in returned TokenRequest, potentially capped by API server, not necessarily original CSI duration.", "before_text": "refreshes around 80% of the requested lifetime or after 24 hours, with jitter.", "after_text": "refreshes around 80% of the lifetime recorded in the returned TokenRequest, or after 24 hours, with jitter.", "evidence": "Root reviewed Kubernetes v1.36.0 pkg/registry/core/serviceaccount/storage/token.go207–234 and cached token-manager requiresRefresh.", "unchanged_fences": 7, "native_checks_reused": "Exact final fences byte-for-byte unchanged; successful native/shell/jq checks remain applicable.", "final_structure": "exact title, README-only folder, balanced matched fences and no trailing whitespace passed"}

## Limitations

- No live Kubernetes API admission, kubelet token issuance/cache, CSI RPC, driver installation, mount, backend authorization, token exchange, real credentials, or renewal execution.
- Native strict API decoding is field/type validation, not full API semantic validation or proof of cluster feature availability; TTL and field dependency rules were source-reviewed.
- kubectl is absent from validation PATH; exact cluster commands were source-reviewed and parsed with bash -n, not executed. Server dry-run and mutations are reader steps only.
- Merge patch and query inputs are synthetic, typed fixtures. They verify final examples locally, not real CSI state. Redacted payload is illustrative, not a minted JWT.
- Actual driver name, audience, application image, PVC and backend trust/permissions must be supplied for the reader environment; all such prerequisites are explicit in article.
- No precise republish interval, instant external revocation, or universally supported driver/backend behavior is asserted. Lifetime wording corrected after root source review; unchanged executable checks reused.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `3efd348c364662c6c2a443f7d44efc7a840812aef86b15d62db6798048b8898a`
