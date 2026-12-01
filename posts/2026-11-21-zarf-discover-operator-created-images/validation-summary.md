# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Helm, Air-Gapped

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://docs.zarf.dev/commands/zarf_dev_find-images/
- https://docs.zarf.dev/ref/components/
- https://docs.zarf.dev/commands/zarf_package_inspect_images/
- https://kubernetes.io/docs/concepts/extend-kubernetes/operator/

## Review and checks

- Read complete article and current official Zarf/Kubernetes references, including command flags and v1beta1 image examples.
- Exact jq Pod image expression passed native jq fixture including init, regular, ephemeral and Job-like Pod entries with optional arrays missing.

## Limitations

- Zarf binary was not executed; component is a documented fragment with placeholder image references.
- No package build, actual registry pull, Kubernetes Operator or disconnected lifecycle test was performed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `7b69858bced7418b8894b5ea41f92b400a0f4228fe585de439e65099cc72f8b0`
