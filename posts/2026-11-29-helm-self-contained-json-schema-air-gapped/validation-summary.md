# Validation review

Status: validated

Post type: technical tutorial

Technologies: Helm, Kubernetes, DevOps

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://helm.sh/docs/v3/topics/charts/#schema-files
- https://github.com/helm/helm/blob/v3.22.1/pkg/chartutil/jsonschema.go
- https://helm.sh/docs/v3/helm/helm_template/

## Review and checks

- {"check": "test-21.py native Helm3.22.1/4.3.2", "result": "Unreachable external ref rejected; internal schema accepts2/rejects0 before and after packaging", "limitation": "Loopback failure control; no actual network-isolated cluster"}
- {"check": "Extracted Markdown JSON/Python/Bash syntax and fences", "result": {"bash": 3, "json": 2, "yaml": 1}, "limitation": "Template/YAML behavior checked separately in native fixtures"}
- {"check": "Final executable code fences match tested draft; inspected matching native fixtures/results and official source/docs", "fixtures": ["test-21.py", "helm-fixtures-21/results.json"], "result": "matches final article", "rerun": false}

## Corrections

- {"reason": "The first command is helm version, so the former first-command wording named the wrong operation. Both render outcomes now name their replicaCount values.", "before": "The first command should render successfully. The second rendering command must fail with a schema constraint error.", "after": "The render with `replicaCount=2` should succeed. The render with `replicaCount=0` must fail with a schema constraint error.", "original_sha256": "d8965a81725cc8ad1db8683e73837c7290d571d76e67833b5a1defe1a2fa2ec4", "final_sha256": "e307a3a3dd9f5859c24584630ebb556a42a019fa63d1653fb2eb4a2fee6cd482", "sources": ["https://helm.sh/docs/v3/topics/charts/#schema-files", "[local validation fixture]"], "code_changed": false}

## Limitations

- Loopback unavailable-reference control only; no full air-gapped deployment.
- Reused inspected native Helm fixture results; prose-only correction did not change executable examples.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `e307a3a3dd9f5859c24584630ebb556a42a019fa63d1653fb2eb4a2fee6cd482`
