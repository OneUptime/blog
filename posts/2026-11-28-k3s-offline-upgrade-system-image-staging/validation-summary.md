# Validation review

Status: validated

Post type: technical tutorial

Technologies: k3s, Kubernetes, Air-Gapped, Upgrade, System Upgrade Controller

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://docs.k3s.io/upgrades/automated
- https://docs.k3s.io/installation/airgap
- https://docs.k3s.io/add-ons/import-images
- https://github.com/k3s-io/k3s/issues/12022
- https://github.com/rancher/k3s-upgrade/blob/master/scripts/upgrade.sh
- https://github.com/rancher/system-upgrade-controller/blob/master/pkg/upgrade/job/job.go
- https://github.com/rancher/system-upgrade-controller/blob/master/manifests/system-upgrade-controller.yaml

## Review and checks

- Bash syntax/README metadata/fences/diff passed
- Temporary file install+rename staging fixture passed; source helper-image assertions passed
- No downloads of large image assets or runtime imports; no K3s/controller/cluster integration performed
- Read complete README,original Todo scope,catalog metadata and author evidence. Catalog/front-matter/README-only checks passed; unchanged examples reuse recorded focused checks.
- Independently read offline image requirements,controller job separate kubectl image and policies,k3s-upgrade /opt/k3s binary replacement and prepare behavior. Reviewed checksum and staged-rename examples against watched suffix behavior. Reused recorded syntax and temporary file fixture checks; no downloads of large images,imports,Jobs or upgrades executed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `7dfbaaa5b9efeec7a0d756cd0fab53979b4ce8fa5ccfba89567ceda1cbc8902f`
