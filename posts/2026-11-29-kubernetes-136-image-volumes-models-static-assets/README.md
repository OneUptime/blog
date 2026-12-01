# How to Mount Models and Static Assets from an OCI Registry with Kubernetes 1.36 Image Volumes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, OCI, Storage, Container

Description: Package model files and static assets in a data image, mount selected directories with Kubernetes 1.36 image volumes, and verify digest selection, credentials, and read-only behavior.

An application image and its model weights often change on different schedules. Kubernetes image volumes let a Pod consume files from another registry image without running that image as a container. The same approach works for static websites, lookup tables, and configuration bundles that should remain immutable while a Pod runs.

`ImageVolume` is stable and enabled by default in Kubernetes 1.36. Your nodes still need a container runtime that supports image volumes; a working Kubernetes API alone does not establish runtime support. The official [image-volume task](https://v1-36.docs.kubernetes.io/docs/tasks/configure-pod-container/image-volumes/) also documents `subPath` support, available since 1.33.

## Package files in a normal image filesystem

Use a standard container image containing files for this first test. Arbitrary OCI artifacts with custom layer media types are not universally mountable: supported object types depend on the runtime. A successful generic artifact upload does not prove that the node can unpack it.

In a new working directory, create a small, clearly labeled model placeholder and a static page:

```bash
mkdir -p bundle/models bundle/static
printf '%s\n' 'Model placeholder: replace with real weights before inference.' \
  > bundle/models/MODEL-PLACEHOLDER.txt
printf '%s\n' '<h1>Static assets from an image volume</h1>' \
  > bundle/static/index.html
chmod 755 bundle bundle/models bundle/static
chmod 644 bundle/models/MODEL-PLACEHOLDER.txt bundle/static/index.html
```

Save this as `Dockerfile`:

```dockerfile
FROM scratch
COPY bundle/ /bundle/
```

The resulting filesystem contains `/bundle/models` and `/bundle/static`. It needs no shell, entrypoint, or `VOLUME` instruction because Kubernetes will mount its contents. Docker documents [`scratch` as an empty starting point](https://docs.docker.com/build/building/base-images/#create-a-minimal-base-image-using-scratch). Replace the placeholder with the files your inference runtime expects, and keep generated caches outside this data image.

Authenticate your builder to a registry you control. Replace the example repository below, then publish for the Linux/amd64 nodes used by this demonstration:

```bash
set -eu
export DATA_REPO=registry.example.com/team/model-assets
docker buildx build --platform linux/amd64 --push \
  --tag "$DATA_REPO:v1" --metadata-file build-metadata.json .
```

The [Buildx metadata file](https://docs.docker.com/reference/cli/docker/buildx/build/#write-build-result-metadata-to-a-file---metadata-file) records `containerimage.digest`, the image result digest. Use that value, rather than the distinct configuration-object digest. Match the build platform and Pod placement to your environment; architecture-independent data does not eliminate image platform metadata.

## Mount the model and static directories

Keep using the same shell so `DATA_REPO` remains set. This generates a Pod manifest with the published digest:

```bash
set -eu
: "${DATA_REPO:?Set DATA_REPO to the repository used for the build}"
DATA_DIGEST="$(python3 - <<'PY'
import json
import re

with open("build-metadata.json") as source:
    digest = json.load(source)["containerimage.digest"]
if not re.fullmatch(r"sha256:[0-9a-f]{64}", digest):
    raise SystemExit("Unexpected image digest in build-metadata.json")
print(digest)
PY
)"
cat > image-volume-pod.yaml <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: model-assets
  namespace: default
spec:
  os:
    name: linux
  nodeSelector:
    kubernetes.io/os: linux
    kubernetes.io/arch: amd64
  containers:
    - name: reader
      image: busybox:1.37.0
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: content
          mountPath: /models
          subPath: bundle/models
          readOnly: true
        - name: content
          mountPath: /site
          subPath: bundle/static
          readOnly: true
  volumes:
    - name: content
      image:
        reference: ${DATA_REPO}@${DATA_DIGEST}
        pullPolicy: IfNotPresent
EOF
```

`subPath` is relative to the data image's filesystem root. Here, `bundle/models` becomes `/models` inside `reader`; the application does not see an extra `/bundle` beneath that mount. Without `subPath`, mounting the whole image at `/data` would expose these files under `/data/bundle/`.

For a private repository, add `imagePullSecrets: [{name: registry-read}]` under the Pod's `spec`, using an existing registry credential Secret in the `default` namespace. Node credentials and service-account pull secrets can also supply credentials. Image volumes use the same pull-credential discovery as container images, as specified in the [v1.36.0 API type](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/core/v1/types.go).

## Verify the mount on a compatible node

Use an unused demonstration Pod name, or remove only a previous instance of this demonstration before recreating it. First validate the request, then start the Pod and read both files:

```bash
kubectl apply --dry-run=server -f image-volume-pod.yaml
kubectl apply -f image-volume-pod.yaml
kubectl wait -n default --for=condition=Ready pod/model-assets --timeout=180s
kubectl exec -n default model-assets -c reader -- \
  cat /models/MODEL-PLACEHOLDER.txt /site/index.html
```

Expect the placeholder sentence and HTML line created earlier. This checks file delivery, not model inference or HTTP serving. For real weights, compare file checksums with the release artifact and run your application's model-loading check. Large layers may require a longer startup timeout and sufficient node image storage.

The mount is read-only regardless of whether an application would prefer to write there. As a diagnostic, this command should fail with a read-only filesystem error:

```bash
kubectl exec -n default model-assets -c reader -- touch /models/write-probe
```

Give writable caches or generated output a separate `emptyDir` or PVC. `fsGroupChangePolicy` does not change image-volume ownership, so package suitable file permissions rather than relying on that setting to repair them. The [volume reference](https://v1-36.docs.kubernetes.io/docs/concepts/storage/volumes/#image) describes these restrictions and pull policies.

## Roll forward deliberately and diagnose startup failures

Image content is resolved at Pod startup. Publishing a new value for `:v1` does not refresh files in an existing Pod. For production, update the digest in a Deployment's Pod template and roll out replacement Pods; retain the prior digest for rollback. With the digest pinned and `IfNotPresent`, cached content can be reused without letting a moved tag select different data.

If the Pod does not become ready, inspect its events and assigned node:

```bash
kubectl describe pod model-assets -n default
kubectl get pod model-assets -n default -o wide
kubectl get nodes -o custom-columns=NAME:.metadata.name,RUNTIME:.status.nodeInfo.containerRuntimeVersion
```

Check registry authentication and reachability, the exact digest, node runtime support, and whether both subdirectories exist in the published filesystem. A server dry run cannot prove that the node can pull or mount the image. Pull or resolution failures block container startup and are retried with volume backoff.

Do not require a resolved volume digest to appear in Pod status as your basic health check. In 1.36, the separate `ImageVolumeWithDigest` feature remains alpha and disabled by default, even though `ImageVolume` is stable. The [pinned feature definitions](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go) distinguish them.

Local checks covered the exact asset creation, digest-to-manifest rendering, Dockerfile parsing with BuildKit, and Pod decoding against Kubernetes 1.36.0 API types. The image build, registry push, API admission, and runtime mount were not executed in that environment. Complete the node-side verification above before using the pattern for production assets.
