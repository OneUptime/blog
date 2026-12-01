# How to Project and Rotate Cluster CA Trust with `ClusterTrustBundle` Instead of Copying CA Secrets

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, ClusterTrustBundle, TLS, Security, Certificate

Description: Publish public CA certificates once, project them into Pods with ClusterTrustBundle, and rotate trust through an overlap period while verifying application reloads.

Copying the same CA certificate into Secrets in every namespace creates a distribution problem: every copy must change when the CA rotates. A `ClusterTrustBundle` holds public trust anchors at cluster scope, and a projected volume lets kubelet deliver them to Pods as a file that updates when the bundle changes.

The file update is only one part of rotation. An application that loaded its CA pool once at startup can keep using the old trust indefinitely. This guide separates publishing the bundle, delivering the file, and proving that clients actually use the new trust.

## Enable the Kubernetes 1.36 feature explicitly

This example targets Kubernetes 1.36 and `certificates.k8s.io/v1beta1`. Both `ClusterTrustBundle` and `ClusterTrustBundleProjection` are beta features disabled by default in the [1.36 feature definitions](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go).

Your cluster administrator needs to enable those feature gates on the relevant API server and kubelet components, and enable the API resource on kube-apiserver with:

```text
--runtime-config=certificates.k8s.io/v1beta1/clustertrustbundles=true
```

Follow your distribution's configuration procedure for those settings. The [versioned projected-volume documentation](https://v1-36.docs.kubernetes.io/docs/concepts/storage/projected-volumes/#clustertrustbundle-projected-volumes) describes the required opt-in. Discover the resource before publishing anything:

```bash
kubectl api-resources --api-group=certificates.k8s.io
kubectl explain clustertrustbundle --api-version=certificates.k8s.io/v1beta1
kubectl auth can-i create clustertrustbundles.certificates.k8s.io
```

The publishing identity also needs permission to update or patch the bundle. Restrict that write access: replacing a trust anchor can change which peers applications accept.

ClusterTrustBundles are intended to be readable across the cluster. Put **public CA certificates only** in them. Keep CA private keys, server keys, and client credentials in the systems that already protect those secrets. The [ClusterTrustBundle API](https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/certificates/v1beta1/types.go) requires PEM certificate blocks with valid CA basic constraints and rejects duplicate anchors within one object.

## Publish one named trust bundle

Obtain `old-root.pem` and `new-root.pem` from your PKI administrator. Each should contain the intended public CA certificate, with no private key or duplicate certificate. This guide distributes application trust; it does not rotate the Kubernetes control plane's own CA or issue new server certificates.

Define this shell helper to generate the same cluster-scoped object from a PEM file:

```bash
bundle_manifest() {
  jq -n --rawfile pem "$1" '{
    apiVersion: "certificates.k8s.io/v1beta1",
    kind: "ClusterTrustBundle",
    metadata: {name: "internal-api-roots"},
    spec: {trustBundle: $pem}
  }'
}

bundle_manifest old-root.pem > internal-api-roots.json
kubectl apply --dry-run=server -f internal-api-roots.json
kubectl apply -f internal-api-roots.json
```

There is no namespace and no `signerName`. This is a signer-unlinked bundle selected by its exact name, which keeps the example independent of signer controllers and selector configuration.

Review the stored object:

```bash
kubectl get clustertrustbundle internal-api-roots -o json |
  jq '{name: .metadata.name,
       resourceVersion: .metadata.resourceVersion,
       trustBundle: .spec.trustBundle}'
```

## Project the bundle into a Pod

Save this diagnostic Pod as `trust-reader.yaml`. In an application, put the same volume and mount in its workload's Pod template.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: trust-reader
  namespace: default
spec:
  automountServiceAccountToken: false
  restartPolicy: Never
  containers:
    - name: reader
      image: busybox:1.36.1
      command: ["sleep", "3600"]
      volumeMounts:
        - name: ca-trust
          mountPath: /etc/cluster-trust
          readOnly: true
  volumes:
    - name: ca-trust
      projected:
        defaultMode: 0444
        sources:
          - clusterTrustBundle:
              name: internal-api-roots
              path: roots.pem
              optional: false
```

The resulting path is `/etc/cluster-trust/roots.pem`. Mount the directory as shown, without `subPath`; a subPath mount does not receive projected-volume updates. Configure the application's TLS client to use this CA file. Mounting it does not automatically replace the container's system trust store or reconfigure every TLS library.

Check that the server retains the projection field, then create the Pod:

```bash
kubectl apply --dry-run=server -f trust-reader.yaml -o json |
  jq -e '.spec.volumes[] | select(.name == "ca-trust") |
    .projected.sources[0].clusterTrustBundle.name == "internal-api-roots"'
kubectl apply -f trust-reader.yaml
kubectl wait -n default --for=condition=Ready pod/trust-reader --timeout=90s
kubectl exec -n default trust-reader -c reader -- cat /etc/cluster-trust/roots.pem
```

`optional: false` makes a missing source a startup error rather than an empty trust file. If the Pod cannot mount the volume, inspect `kubectl describe pod trust-reader -n default`, the bundle name, API availability, and kubelet feature settings. This startup requirement does not mean that deleting a bundle instantly stops running containers or removes trust already cached in an application.

Kubelet may normalize and reorder the PEM certificates. The [pinned bundle manager](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/kubelet/clustertrustbundle/clustertrustbundle_manager.go) works with certificate contents rather than preserving the original byte layout. Compare parsed certificates or their DER fingerprints, not a checksum of the entire PEM text. Refresh is asynchronous; a successful API update is not proof that every Pod already has the new file.

## Rotate through an overlap period

Keep the bundle name stable. First, publish both the old and new CA certificates using the helper defined above:

```bash
{
  cat old-root.pem
  printf '\n'
  cat new-root.pem
} > overlap.pem
bundle_manifest overlap.pem > internal-api-roots.json
kubectl apply --dry-run=server -f internal-api-roots.json
kubectl apply -f internal-api-roots.json
```

The roots must be distinct. Projection can deduplicate selected certificates, but that does not make duplicate anchors valid inside a single ClusterTrustBundle.

Before changing server certificates, verify that affected Pods have received both roots and that their applications have reloaded the trust pool. Applications may need a supported reload signal, a file watcher that reopens the projected path, or a controlled rollout. Holding an old file descriptor or retaining an in-memory certificate pool can leave them on the previous trust set.

For an offline chain check, copy the projected file from the diagnostic Pod:

```bash
kubectl exec -n default trust-reader -c reader -- \
  cat /etc/cluster-trust/roots.pem > projected-roots.pem
openssl verify -CAfile projected-roots.pem -purpose sslserver \
  old-server.pem new-server.pem
```

Here, `old-server.pem` and `new-server.pem` are valid server certificates signed directly by the respective roots. If your servers use intermediates, supply the required chain with OpenSSL's `-untrusted` option. This checks certificate chains for server use; it does not test a live connection, hostname matching, or the application's loaded trust pool.

Once clients demonstrably trust both chains, roll out server certificates issued under the new CA. Test fresh TLS connections from the real applications, with their normal hostname verification enabled. Existing connections and resumed sessions can conceal a stale trust configuration, so include tests that exercise a new certificate validation.

Only after no required peer depends on the old CA, and your rollback plan permits its removal, publish the new root alone:

```bash
bundle_manifest new-root.pem > internal-api-roots.json
kubectl apply --dry-run=server -f internal-api-roots.json
kubectl apply -f internal-api-roots.json
```

Again, verify delivery and application reload. New-chain connections should succeed. A controlled old-chain test should fail unless another configured trust source still accepts that chain. Removing a root from this file does not close existing connections or remove the same root from other application trust stores.

## Keep the publisher and consumers separate

The publisher manages the cluster-scoped public bundle; kubelet delivers the projected file; the application decides when to reload and how to verify peers. Give each of those steps an observable success condition. Bundle existence, file contents, and a fresh verified application connection answer different questions.

After the diagnostic work, remove the test Pod with `kubectl delete pod trust-reader -n default`. Keep `internal-api-roots` while application Pods depend on it, and manage its contents through the same reviewed PKI change process used for the rotation.
