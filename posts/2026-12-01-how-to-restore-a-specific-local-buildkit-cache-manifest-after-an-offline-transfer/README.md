# How to Restore a Specific Local BuildKit Cache Manifest After an Offline Transfer

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Docker, BuildKit, Build Cache, Air-Gapped

Description: Restore the intended generation of a transferred BuildKit local cache by manifest digest, verify its presence, and distinguish successful cache import from actual cache reuse.

---

A transferred BuildKit cache directory can contain several generations of cached data. Its current index may point to a newer export than the one you intended to use. Restoring the directory and passing only `src=` therefore does not necessarily select your recorded build's cache.

The local cache importer accepts `digest=`. Use the saved cache-manifest digest to identify the exact generation, provided its manifest and referenced blobs survived the transfer and retention process.

## Record the cache identity at export time

Export cache into a dedicated directory outside the application context:

```bash
docker buildx build --builder connected-builder \
  --cache-to type=local,dest=../release-cache,mode=max \
  --load -t application:reviewed .
```

`mode=max` includes intermediate-stage cache records as well as the final-stage records. Choose the scope appropriate for your build and keep caches out of a broad `COPY . .` input.

Record the cache manifest digest printed by the export operation. Do not substitute the output application image digest: the cache artifact and runnable image are different objects.

Docker's [local cache documentation](https://docs.docker.com/build/cache/backends/local/) describes the OCI layout structure, manifest selection, and historical blob retention. With current versions, cache tags can identify multiple manifests in the same layout; reusing a tag changes its target. A digest identifies one exact manifest regardless of later tag movement.

Save the source commit, Dockerfile/frontend version, platform, relevant build arguments, BuildKit/Buildx versions, and cache digest in the transfer manifest. The digest alone does not explain which inputs the cache can match.

## Transfer a consistent directory

Stop writers or take a consistent snapshot before packaging the cache. Copying `index.json` while another export changes manifests and blobs can produce an incomplete bundle.

Transfer the entire selected cache snapshot, including its `oci-layout`, `index.json`, and `blobs` tree. An older manifest may not be the current tag target, so a process that copies only the latest reachable graph can omit the generation you recorded.

Verify bundle checksums and provenance before extraction. Extract into a new directory; avoid merging an incoming bundle into an unrelated cache and making the result appear complete because old files happened to fill gaps.

## Verify the selected manifest is present

On the receiving side, set the directory and the recorded cache digest. The environment variable must contain the complete `sha256:` value:

```bash
cache_dir=/srv/offline-cache/release-2026-12
: "${CACHE_MANIFEST_DIGEST:?Set the recorded cache manifest sha256 digest}"

python3 - "$cache_dir" "$CACHE_MANIFEST_DIGEST" <<'PY'
import hashlib
import json
import pathlib
import re
import sys

root = pathlib.Path(sys.argv[1])
digest = sys.argv[2]
if not re.fullmatch(r"sha256:[0-9a-f]{64}", digest):
    raise SystemExit("Expected a complete lowercase SHA-256 digest")
blob = root / "blobs" / "sha256" / digest.split(":", 1)[1]
content = blob.read_bytes()
if hashlib.sha256(content).hexdigest() != digest.split(":", 1)[1]:
    raise SystemExit("Selected manifest content does not match its digest")
manifest = json.loads(content)
print("Selected manifest verified:", digest)
print("Media type:", manifest.get("mediaType", "not specified"))
PY
```

This check verifies only the selected manifest blob and that it parses as JSON. It does not prove the referenced configuration and layers are all present. Validate the complete descriptor graph with your artifact tooling, including blob sizes and digests, before calling the bundle complete. The [OCI layout specification](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-layout.md) describes those references.

If the selected blob is missing, inspect the source snapshot and retention history. Current local-cache reset exports can remove untagged historical manifests and their unreferenced data. Naming the deleted digest cannot recover it. Restore another retained bundle or rebuild the cache on the preparation side.

## Import by digest and keep the next export separate

```bash
docker buildx build --builder offline-builder \
  --cache-from "type=local,src=$cache_dir,digest=$CACHE_MANIFEST_DIGEST" \
  --cache-to type=local,dest=/srv/offline-cache/next-export,mode=max \
  --progress=plain \
  --load -t application:offline .
```

Use a fresh `next-export` destination. This preserves the transferred cache as evidence and avoids changing the input while another build reads it. Docker documents that `digest` takes precedence when both digest and tag are supplied; the command above avoids that ambiguity entirely.

A local cache is an optimization input, not a complete application dependency mirror. The frontend, base images, remote contexts, and any uncached package installation still need valid offline sources.

## Prove reuse separately from import

Read plain progress output for both the import operation and `CACHED` build steps. A build that succeeds after a cache-import warning is not proof that the cache worked. Docker explicitly documents that a missing local cache source can leave the build continuing without that import.

Likewise, a valid imported manifest can produce misses when source content, build arguments, platform, or Dockerfile operations differ. Do not add `--no-cache` to a cache-reuse acceptance test; it defeats the property you are trying to measure.

Use a fresh disposable builder, the recorded inputs, and blocked public egress. Verify reuse of an expensive unchanged step, then confirm the resulting application's behavior. Retain the exact imported digest in the build record so later investigations can distinguish a bad transfer from an ordinary cache-key mismatch.
