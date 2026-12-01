# Validation review

Status: validated

Post type: technical tutorial

Technologies: k3s, Kubernetes, Air-Gapped, Upgrade, System Upgrade Controller

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://docs.k3s.io/upgrades/automated
- https://github.com/rancher/system-upgrade-controller/blob/master/pkg/apis/upgrade.cattle.io/v1/types.go
- https://github.com/rancher/system-upgrade-controller/blob/master/pkg/upgrade/plan/plan.go
- https://github.com/rancher/system-upgrade-controller/blob/master/pkg/upgrade/container/container.go
- https://github.com/rancher/k3s-upgrade/blob/master/scripts/upgrade.sh
- https://github.com/rancher/system-upgrade-controller/blob/master/pkg/upgrade/job/job.go

## Review and checks

- YAML parsed with Ruby; exact Plan fields checked against official type source; Bash syntax and README/diff checks passed
- Parsed Plan assertions passed: same version, channel absent, dependency name correct, conservative drain settings, concurrency1, plus/hyphen mapping
- No live API dry-run or controller/cluster rollout performed; article commands are instructions only
- Read complete README,original Todo scope,catalog metadata and author evidence. Catalog/front-matter/README-only checks passed; unchanged examples reuse recorded focused checks.
- Independently verified exact Plan API deleteEmptydirData spelling,drain implies cordon,version prevents channel resolution,Complete condition,MungeVersion plus-to-hyphen,and WithLatestTag retaining explicit tags/digests. Read prepare checks and separate helper policy. Reviewed both full Plans and recorded parsed assertions; no API dry-run or rollout executed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `9778c392f0417ebc1f99395d1b1cf6c6a64cb748644295d75dda5855833fedf5`
