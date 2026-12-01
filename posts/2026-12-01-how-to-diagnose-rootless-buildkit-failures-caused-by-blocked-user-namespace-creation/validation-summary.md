# Validation review

Status: validated

Post type: technical tutorial

Technologies: BuildKit, Linux, Troubleshooting, Security

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/rootless-containers/rootlesskit/blob/v2.3.5/README.md
- https://docs.kernel.org/6.8/admin-guide/sysctl/user.html
- https://documentation.ubuntu.com/release-notes/24.04/
- https://rootlesscontaine.rs/getting-started/common/subuid/
- https://documentation.ubuntu.com/security/security-features/privilege-restriction/apparmor/
- https://github.com/moby/buildkit/blob/v0.26.2/docs/rootless.md

## Review and checks

- bash -n passed
- Reviewed distinction between namespace creation and Ubuntu capability restrictions, scalar limits vs exhausted capacity, mapping helpers vs storage/PID sandbox errors. Linux-only diagnostic examples were syntax checked, not executed on macOS; no sysctls, policies or daemon modified.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `567b43491cd6c30b0adaec5a5efd143600dc1022b6f9534727a0fb2cd9796b34`
