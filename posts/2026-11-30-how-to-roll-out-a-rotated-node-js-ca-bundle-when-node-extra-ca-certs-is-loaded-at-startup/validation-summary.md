# Validation review

Status: validated

Post type: technical tutorial

Technologies: Node.js, TLS, Kubernetes, Certificate Rotation

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://nodejs.org/api/cli.html#node_extra_ca_certsfile
- https://github.com/nodejs/node/blob/v24.22.3/doc/api/cli.md#node_extra_ca_certsfile
- https://github.com/nodejs/node/blob/v24.22.3/doc/api/tls.md#tlssetdefaultcacertificatescerts
- https://nodejs.org/api/tls.html#tlssetdefaultcacertificatescerts
- https://nodejs.org/api/https.html#class-httpsagent
- https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically
- https://kubernetes.io/docs/concepts/configuration/configmap/#immutable-configmaps
- https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_configmap/

## Review and checks

- Inspected Blogs.json and nearest Azure Key Vault Node.js certificate-management article; no existing startup-managed extra CA rollout workflow.
- Read official current and v24.22.3 CLI docs for startup variable selection, explicit ca override, and missing/malformed warning behavior. Read versioned TLS runtime API documentation and current v22/v24 introduction version note.
- Read official ConfigMap propagation/immutability and Pod template rollout guidance; verified kubectl create --from-file, patch --type and --patch-file syntax.
- Native Node v24.22.3 loopback fixture: initialized old process trusts A; atomically replace extra-bundle file with B; same old process on new connections still trusts A and rejects B; new process trusts B and rejects A.
- Native explicit ca option test: A-only ca overrides extra B trust; A succeeds and B fails. All checks used hostname/chain verification and dedicated agents without session caching.
- Exact article trust-check.mjs executed against B endpoint: status200 authorizedtrue; node --check passed. All bash snippets passed bash -n. YAML parsed using available PyYAML and referenced ConfigMap name matched creation commands.
- Temporary RSA CA/leaf keys generated using LibreSSL 3.3.6 in mkdtemp fixture; servers/children stopped and private-key directory deleted in finally. No host trust changed.
- Single README-only directory, metadata, existing tags and whitespace checked by integration helper.
- Final review amendment: exact README probe explicitly sets rejectUnauthorized:true and requires response.socket.authorized===true plus HTTP200. Reran Node v24.22.3 native fixture: trusted B endpoint exits0; untrusted A endpoint exits1, both with ambient NODE_TLS_REJECT_UNAUTHORIZED=0; explicit request setting enforces verification despite that environment. node --check passed. Fixture cleanup completed in finally.

## Limitations

- No Kubernetes cluster commands executed; rollout correctness reviewed against official docs and YAML parser.
- Native test initialized trust before replacing file; no claim about precise eager vs lazy PEM file-read timing.
- tls.setDefaultCACertificates runtime API was documented, not exercised; this article addresses NODE_EXTRA_CA_CERTS rollout.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `ec58572032cf03f4bd5577009ed6c11723ba7c6fe40a3a9db268d4a79869f014`
