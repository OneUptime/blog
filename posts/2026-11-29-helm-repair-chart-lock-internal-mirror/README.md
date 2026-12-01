# How to Repair Chart.lock After Moving Helm Dependencies to an Internal Mirror

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Regenerate Chart.lock after a repository migration, preserve the approved dependency version, and verify mirror download URLs and archive integrity.

Changing a dependency's repository in `Chart.yaml` changes the dependency declaration. An existing `Chart.lock` can then fail Helm's consistency check even when the mirrored chart has exactly the same name and version. Regenerate the lockfile through Helm, review what changed, and verify that the mirror serves the intended artifact.

Do this in a clean preparation checkout before the offline deployment window. The workflow below was tested with Helm 3.22.1 and 4.3.2 using two local repository URLs serving the same chart archive.

## Preserve the intended version first

Record the version currently resolved in `Chart.lock`. If the declaration uses a range, an update can select a newer matching version from the mirror. Temporarily or permanently pin the intended exact version when the goal is only a repository migration:

```yaml
apiVersion: v2
name: monitor-stack
version: 0.1.0
dependencies:
  - name: telemetry-agent
    version: 1.2.3
    repository: https://charts.internal.example/approved
```

Replace the example version with the one approved for your release. Preserve any existing alias, condition, tags, and import-values fields. Moving a repository should not accidentally change how values reach the child.

Register the internal repository and verify that it advertises that version:

```bash
helm repo add internal https://charts.internal.example/approved
helm repo update internal
helm search repo internal/telemetry-agent --versions
```

Use the required internal CA and authentication configuration for your environment. Do not solve a mirror trust failure by disabling TLS verification as part of the lock repair.

## Regenerate, then inspect the diff

After editing `Chart.yaml`, run:

```bash
helm dependency update ./monitor-stack
helm dependency list ./monitor-stack
git diff -- monitor-stack/Chart.yaml monitor-stack/Chart.lock
```

The [update command](https://helm.sh/docs/v3/helm/helm_dependency_update/) resolves declarations and writes a new lockfile. The [build command](https://helm.sh/docs/v3/helm/helm_dependency_build/) instead attempts to reconstruct the already locked state and checks that it agrees with the declaration. Repeating build cannot repair an inconsistent declaration and lockfile pair.

Review the dependency name, repository, and resolved version in the new lock. Expect its digest and generation metadata to change when the dependency declaration changes. If a dependency version changed unexpectedly, stop and correct the constraints or mirror contents before accepting the new lock.

Do not hand-edit only the URL inside `Chart.lock`, or paste a new digest into it. The [resolver's hash implementation](https://github.com/helm/helm/blob/v3.22.1/internal/resolver/resolver.go) computes consistency information from dependency metadata. Let Helm generate the matching result.

## Verify where the archive comes from

An internal `index.yaml` can still contain absolute archive URLs pointing outside your network. Check the repository index and the actual download path. The [repository guide](https://helm.sh/docs/v3/topics/chart_repository/) explains that index entries identify the downloadable chart archives; hosting only the index internally is insufficient.

Pull the approved artifact from the mirror for inspection:

```bash
mkdir -p mirror-check
helm pull internal/telemetry-agent --version 1.2.3 \
  --destination ./mirror-check
shasum -a 256 ./mirror-check/telemetry-agent-1.2.3.tgz
```

Compare the checksum with your retained approved artifact or another trusted release record. On Linux, `sha256sum` is an equivalent common tool. If you use chart provenance, verify the appropriate signed artifact as well.

The digest in `Chart.lock` is not a replacement for this archive-integrity check. A repository can serve different bytes under the same version name; your artifact retention and verification process must address that separately.

## Rebuild from the repaired lock

In a disposable clean copy with the same declaration and lockfile, run:

```bash
helm dependency build ./monitor-stack
helm template mirror-check ./monitor-stack > rendered.yaml
```

Confirm the expected child resources and values. Then package the chart and test the transferred archive in the disconnected environment. Keep the repaired declaration, lockfile, archive checksum, Helm version, and rendered checks in the same release record.

The native test for this guide first built a lock against an original repository, changed only the declaration's URL, and observed the expected out-of-sync failure. Running update against the mirror regenerated the lock without changing the exact dependency version. A subsequent build succeeded and downloaded identical archive bytes from the mirror on both tested Helm versions.

## Handle aliases and future updates explicitly

If the declaration uses `@repository-name`, ensure that every preparation worker resolves that alias to the intended mirror. A repository alias is local Helm configuration; it is not a universally shared endpoint. Explicit repository URLs can make the declared source easier to review, while credentials should remain outside the chart.

Finally, separate the migration from a dependency upgrade when possible. A small diff that changes only the source location is easier to assess than a combined mirror move, version bump, and values migration. Once the mirror workflow is reproducible, restore broader version constraints only through the normal upgrade review process.
