# Validation review

Status: validated

Post type: technical tutorial

Technologies: Helm, Kubernetes, Security

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://helm.sh/docs/v3/topics/provenance/
- https://github.com/helm/helm/blob/v3.22.1/pkg/provenance/sign.go
- https://github.com/helm/helm/blob/v4.3.2/pkg/provenance/sign.go
- https://helm.sh/docs/v3/helm/helm_verify/
- https://helm.sh/docs/v3/helm/helm_package/
- https://www.gnupg.org/documentation/manuals/gnupg24/gpg.1.html
- https://raw.githubusercontent.com/helm/helm/v3.22.1/pkg/provenance/sign.go
- https://raw.githubusercontent.com/helm/helm/v4.3.2/pkg/provenance/sign.go

## Review and checks

- {"check": "Native signed fixture recompression, signature vs digest, renamed file, original restoration", "evidence": "test-36-results.json", "results": [{"version": "3.22.1", "args": ["verify", "[local validation fixture]", "--keyring", "[local validation fixture]"], "exit_code": 0, "stdout": "Signed by: Helm Fixture <fixture@example.invalid>\nUsing Key With Fingerprint: FE6EFC88DC66E33C2DCBFDAD1B970163CD171E13\nChart Hash Verified: sha256:d3e0657b4b389b0d3b4a618651980f29e510dc8fa0ed10734fbb1e023fadda4e\n", "stderr": ""}, {"version": "3.22.1", "args": ["verify", "[local validation fixture]", "--keyring", "[local validation fixture]"], "exit_code": 1, "stdout": "", "stderr": "Error: sha256 sum does not match for demo-0.1.0.tgz: \"sha256:d3e0657b4b389b0d3b4a618651980f29e510dc8fa0ed10734fbb1e023fadda4e\" != \"sha256:a6c754bd6ce04d61e047061bb2f590e2b7e5508c6d209b2d6172fa32f24a6068\"\n"}, {"version": "3.22.1", "args": ["template", "demo", "[local validation fixture]"], "exit_code": 0, "stdout": "---\n# Source: demo/templates/configmap.yaml\napiVersion: v1\nkind: ConfigMap\nmetadata:\n  name: demo\ndata:\n  mode: offline\n", "stderr": ""}, {"version": "3.22.1", "args": ["template", "demo", "[local validation fixture]"], "exit_code": 0, "stdout": "---\n# Source: demo/templates/configmap.yaml\napiVersion: v1\nkind: ConfigMap\nmetadata:\n  name: demo\ndata:\n  mode: offline\n", "stderr": ""}, {"check": "GPG verifies provenance signature alone despite changed chart bytes", "version": "3.22.1", "exit_code": 0, "stderr": "gpg: Signature made Sun Nov 29 03:43:11 2026 GMT\ngpg:                using RSA key FE6EFC88DC66E33C2DCBFDAD1B970163CD171E13\ngpg: Good signature from \"Helm Fixture <fixture@example.invalid>\" [ultimate]\n", "original_sha256": "d3e0657b4b389b0d3b4a618651980f29e510dc8fa0ed10734fbb1e023fadda4e", "recompressed_sha256": "a6c754bd6ce04d61e047061bb2f590e2b7e5508c6d209b2d6172fa32f24a6068", "identical_decompressed_tar": true, "identical_rendered_manifest": true}, {"version": "3.22.1", "args": ["verify", "[local validation fixture]", "--keyring", "[local validation fixture]"], "exit_code": 1, "stdout": "", "stderr": "Error: provenance does not contain a SHA for a file named \"renamed-0.1.0.tgz\"\n"}, {"version": "3.22.1", "args": ["verify", "[local validation fixture]", "--keyring", "[local validation fixture]"], "exit_code": 0, "stdout": "Signed by: Helm Fixture <fixture@example.invalid>\nUsing Key With Fingerprint: FE6EFC88DC66E33C2DCBFDAD1B970163CD171E13\nChart Hash Verified: sha256:d3e0657b4b389b0d3b4a618651980f29e510dc8fa0ed10734fbb1e023fadda4e\n", "stderr": ""}, {"version": "4.3.2", "args": ["verify", "[local validation fixture]", "--keyring", "[local validation fixture]"], "exit_code": 0, "stdout": "Signed by: Helm Fixture <fixture@example.invalid>\nUsing Key With Fingerprint: FE6EFC88DC66E33C2DCBFDAD1B970163CD171E13\nChart Hash Verified: sha256:d400345a0c9e2588bb33f58d76595e2611ff9c1d5d39ca29779fcc55968c4f8b\n", "stderr": ""}, {"version": "4.3.2", "args": ["verify", "[local validation fixture]", "--keyring", "[local validation fixture]"], "exit_code": 1, "stdout": "", "stderr": "Error: sha256 sum does not match for demo-0.1.0.tgz: \"sha256:d400345a0c9e2588bb33f58d76595e2611ff9c1d5d39ca29779fcc55968c4f8b\" != \"sha256:a6c754bd6ce04d61e047061bb2f590e2b7e5508c6d209b2d6172fa32f24a6068\"\n"}, {"version": "4.3.2", "args": ["template", "demo", "[local validation fixture]"], "exit_code": 0, "stdout": "---\n# Source: demo/templates/configmap.yaml\napiVersion: v1\nkind: ConfigMap\nmetadata:\n  name: demo\ndata:\n  mode: offline\n", "stderr": ""}, {"version": "4.3.2", "args": ["template", "demo", "[local validation fixture]"], "exit_code": 0, "stdout": "---\n# Source: demo/templates/configmap.yaml\napiVersion: v1\nkind: ConfigMap\nmetadata:\n  name: demo\ndata:\n  mode: offline\n", "stderr": ""}, {"check": "GPG verifies provenance signature alone despite changed chart bytes", "version": "4.3.2", "exit_code": 0, "stderr": "gpg: Signature made Sun Nov 29 03:43:11 2026 GMT\ngpg:                using RSA key FE6EFC88DC66E33C2DCBFDAD1B970163CD171E13\ngpg: Good signature from \"Helm Fixture <fixture@example.invalid>\" [ultimate]\n", "original_sha256": "d400345a0c9e2588bb33f58d76595e2611ff9c1d5d39ca29779fcc55968c4f8b", "recompressed_sha256": "a6c754bd6ce04d61e047061bb2f590e2b7e5508c6d209b2d6172fa32f24a6068", "identical_decompressed_tar": true, "identical_rendered_manifest": true}, {"version": "4.3.2", "args": ["verify", "[local validation fixture]", "--keyring", "[local validation fixture]"], "exit_code": 1, "stdout": "", "stderr": "Error: provenance does not contain a SHA for a file named \"renamed-0.1.0.tgz\"\n"}, {"version": "4.3.2", "args": ["verify", "[local validation fixture]", "--keyring", "[local validation fixture]"], "exit_code": 0, "stdout": "Signed by: Helm Fixture <fixture@example.invalid>\nUsing Key With Fingerprint: FE6EFC88DC66E33C2DCBFDAD1B970163CD171E13\nChart Hash Verified: sha256:d400345a0c9e2588bb33f58d76595e2611ff9c1d5d39ca29779fcc55968c4f8b\n", "stderr": ""}], "limitation": "Local files and generated key; no registry or cluster action"}
- {"check": "Extracted Markdown JSON/Python/Bash syntax and fences", "result": {"yaml": 1, "text": 1, "bash": 2, "python": 1}, "limitation": "Template/YAML behavior checked separately in native fixtures"}
- {"check": "Exact final Python archive comparison block executed", "stdout": "upstream 299 d3e0657b4b389b0d3b4a618651980f29e510dc8fa0ed10734fbb1e023fadda4e\nrepacked 279 a6c754bd6ce04d61e047061bb2f590e2b7e5508c6d209b2d6172fa32f24a6068\nSame archive bytes: False\nSame tar stream: True\n"}
- Read full README/evidence/fixture and exact Python result; source verifies signature then basename/digest; final fenced blocks and hash/catalog confirmed.

## Limitations

- Local disposable signed artifacts, not registry or Kubernetes validation.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `810145c349cd33368b13d281c8d1185dab91eef0b469db84ab1598393db2c617`
