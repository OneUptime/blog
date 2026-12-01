# How to Diagnose Slow BuildKit Cache Hits Caused by Layer Download and Extraction

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Docker, BuildKit, Build Cache, Troubleshooting

Description: Separate cache-key reuse from blob transfer, snapshot extraction, and image export when a BuildKit build reports cache hits but still takes a long time.

---

The expensive dependency-install step says `CACHED`, yet the build still takes several minutes. That does not necessarily mean BuildKit ignored the cache. A cache hit can avoid executing a command while still requiring the builder to obtain and materialize the files represented by that result.

On a fresh CI worker, the cached metadata, compressed blobs, and unpacked filesystem snapshots may have very different availability. Measure those phases before changing Dockerfile cache keys.

## Separate reuse from materialization

An external cache provides records that let BuildKit match operations to existing results. The result's files may still be remote. A later operation that needs a filesystem can require layer downloads and extraction, while an image export can require blob transfer or compression.

The [BuildKit v0.26.2 cache implementation](https://github.com/moby/buildkit/blob/v0.26.2/cache/refs.go) contains separate extraction and lazy-materialization paths. Exactly when files are fetched depends on the worker, snapshotter, requested operation, and exporter. Do not assume every cache hit eagerly downloads all layers, or that every remote layer must be unpacked for every output.

```mermaid
flowchart LR
    A[Match cached operation] --> B[Locate result metadata]
    B --> C{Next operation needs files?}
    C -->|Yes| D[Fetch and materialize required data]
    C -->|No| E[Reuse available remote references]
    D --> F[Continue build or export]
    E --> F
```

## Capture a comparable cold and warm run

Use identical source, target platform, build arguments, frontend, cache reference, and output mode. Save logs outside the build context so the log itself cannot invalidate `COPY . .`:

```bash
set -o pipefail
build_log=$(mktemp /tmp/buildkit-transfer.XXXXXX)

/usr/bin/time -p docker buildx build --builder diagnostic-builder \
  --platform linux/amd64 \
  --cache-from type=registry,ref=registry.example.internal/team/application-cache:reviewed \
  --progress=plain \
  --load -t application:diagnostic \
  . 2>&1 | tee "$build_log"
```

Use a disposable builder for the cold run, then repeat on that same builder for the warm run. Do not prune a shared CI builder to create the experiment. Do not pass `--no-cache`, since the question is the cost of using the cache.

The example uses a reviewed cache tag that must remain stable across the comparison; an immutable reference is preferable when supported by your artifact workflow. Docker documents external cache import in [cache storage backends](https://docs.docker.com/build/cache/backends/).

## Locate the time after the cache hit

Read the whole progress log, including metadata import, downloads, extraction, and export. Match operations by their description, not just the numeric progress ID.

| Observation | Evidence to collect |
| --- | --- |
| Long cache-manifest import | Registry request latency, authentication, metadata response sizes |
| Slow blob transfer | Transferred bytes, registry throughput, network retransmissions |
| Transfer finishes but extraction remains slow | Worker CPU, storage latency, free space, inode pressure |
| Build steps finish quickly but export is slow | Compression, image loading, output registry upload |
| Cold run slow, warm run fast | Which blobs and snapshots persisted between runs |

BuildKit executes graph operations concurrently. Adding every displayed duration can exceed wall-clock time and produce a false breakdown. Correlate the slow interval with worker and registry telemetry instead.

For a remote builder, observe the remote worker's storage and network, not only the Buildx client's CPU. Context upload and local image loading can still involve the client-side path, so preserve the full topology in your notes.

## Inspect the correct storage layer

```bash
docker buildx du --builder diagnostic-builder --verbose
```

The [Buildx disk-usage command](https://docs.docker.com/reference/cli/docker/buildx/du/) describes the selected builder's cache usage. It does not measure registry transfer bandwidth or prove that all externally referenced layers are already unpacked.

Check whether the CI runner recreates the builder or discards its state volume between jobs. An external cache can preserve expensive computation while every ephemeral worker still pays a download and extraction cost. A persistent builder can reduce that cost, subject to appropriate isolation and retention policies.

Also examine unusually large layers. Package-manager caches, temporary archives, and broad source copies can make a reused result expensive to transport. Docker's [cache optimization guide](https://docs.docker.com/build/cache/optimize/) explains context reduction, layer ordering, bind mounts, and cache mounts. Choose an optimization that reduces the measured data path without breaking dependency reproducibility.

## Change one cost at a time

Compare a registry near the worker with the existing registry. Compare worker storage using the same build. If compression is the bottleneck, evaluate the supported compression settings with both producer and consumer versions, and include export CPU time in the result.

BuildKit's [exporter and cache options](https://github.com/moby/buildkit/blob/v0.26.2/README.md) include compression choices and forced recompression. Forcing recompression can itself add work; a smaller artifact is not automatically the fastest end-to-end build.

Keep the output mode constant in the main experiment. Replacing `--load` with a registry push may shift the bottleneck or avoid a local loading cost, but that is a different delivery workflow, not proof that the original cache was repaired.

Report the outcome as measured phases: which commands were reused, how much data moved, where extraction occurred, and where the remaining wall time went. That evidence tells you whether to improve cache locality, storage, layer size, or export behavior without chasing a cache miss that never happened.
