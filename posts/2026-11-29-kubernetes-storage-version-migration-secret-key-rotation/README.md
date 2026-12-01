# Kubernetes `StorageVersionMigration`: Rewrite Secrets Before Retiring an At-Rest Encryption Key

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Security, Encryption, Secret

Description: Rewrite stored Secrets with StorageVersionMigration, verify the new encryption key is in use, and retire the old live key without breaking recovery.

Changing the API server's encryption configuration changes how subsequent writes are stored. It does not automatically rewrite every existing Secret. Removing the old decryption key too early can therefore make older objects unreadable.

`StorageVersionMigration` gives you a controller-managed way to request that rewrite and observe its completion. This guide targets **Kubernetes 1.37**, where `storagemigration.k8s.io/v1` is stable and `StorageVersionMigrator` is enabled by default. Kubernetes 1.36 uses the beta API and requires enabling the feature; do not send this v1 manifest to that cluster. The [pinned feature table](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/features/kube_features.go) records the version transition.

The example assumes you administer an existing API-server encryption configuration and are rotating its `aescbc` key from `key1` to `key2`. Those are key names, not key material. Keep using your established key generation and protected distribution process. For a managed control plane, use the provider's supported encryption-rotation procedure if it does not expose these controls.

## Prepare every API server before migrating

Keep the old key available throughout the rewrite. In a highly available control plane, use two separate rollouts:

| Phase | Write key | Keys every API server can read |
| --- | --- | --- |
| Add the new key after the old key | `key1` | `key1`, `key2` |
| Promote the new key to the first position | `key2` | `key2`, `key1` |
| Migrate and verify stored Secrets | `key2` | `key2`, `key1` |
| Retire the old key from the live configuration | `key2` | `key2` |

Complete the first rollout on **every** API server before starting the second. Complete the second before creating the migration. Restart or reload each server using your deployment's supported procedure, and verify the configuration was actually adopted. A load balancer reaching one healthy server does not establish that every server uses the new write key.

This ordering follows the [Kubernetes key-rotation procedure](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/#rotating-a-decryption-key). It matters because normal writes can happen during migration. If one server still writes with `key1`, it can put old-key data back into storage even while the migration is succeeding.

Securely retain the encryption configuration and keys needed for your etcd backups. A migration of live objects does not rewrite old snapshots or [historical etcd revisions](https://etcd.io/docs/v3.6/learning/data_model/).

## Check that the migration API is available

Use a cluster-admin workflow with permission to create and inspect these cluster-scoped resources:

```bash
kubectl version
kubectl api-resources --api-group=storagemigration.k8s.io
kubectl explain storageversionmigration --api-version=storagemigration.k8s.io/v1
```

Also confirm the matching migration controller is running in `kube-controller-manager`. API discovery alone does not prove that a controller will process your request. If the API is absent or disabled, resolve that with the control-plane operator before proceeding.

## Create a fresh migration for Secrets

Save this as `secrets-rekey.yaml`:

```yaml
apiVersion: storagemigration.k8s.io/v1
kind: StorageVersionMigration
metadata:
  generateName: secrets-rekey-
spec:
  resource:
    group: ""
    resource: secrets
```

The empty group selects the core API group. This resource targets Secrets across namespaces; it has no namespace or label selector. In the [v1 API](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/api/storagemigration/v1/types.go), `spec.resource` is a group/resource pair, so do not add a `version` field copied from an older example.

Validate and create the request:

```bash
kubectl create --dry-run=server -f secrets-rekey.yaml
migration=$(kubectl create -f secrets-rekey.yaml -o name)
printf '%s\n' "$migration"
```

Keep the returned name for the following commands and your change record. `generateName` gives each invocation a new migration object. Reapplying an already completed object does not start another pass; the [controller skips migrations already marked succeeded or failed](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/controller/storageversionmigrator/storageversionmigrator.go).

## Wait for the terminal result

```bash
kubectl wait --for=condition=Succeeded "$migration" --timeout=20m
kubectl get "$migration" -o json |
  jq '{name: .metadata.name,
       checkpoint: .status.resourceVersion,
       conditions: .status.conditions}'
```

The timeout is an observation window, not cancellation. On timeout or `Failed=True`, keep the old key and inspect the condition reasons/messages and controller logs. Fix the underlying problem; after a terminal failure, create a fresh migration object for another attempt.

For an explicit success check:

```bash
kubectl get "$migration" -o json |
  jq -e 'any(.status.conditions[]?;
    .type == "Succeeded" and .status == "True")'
```

Check `Succeeded=True`, rather than requiring `Running=False`. The checkpoint is a resource-version boundary used by the controller, not an encryption-key identifier.

The controller processes objects at or before its checkpoint and accounts for concurrent updates or deletions. Success records completion of that migration pass. It does **not** inspect every stored ciphertext to certify which encryption key was used. That is why the all-server write-key rollout must precede the migration, and storage verification follows it.

## Verify the live stored records

Reading a Secret through `kubectl` proves that an API server can decrypt it; it does not reveal its storage key. Kubernetes documents [checking the raw etcd representation](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/#verifying-that-data-is-encrypted). For this `aescbc` example, the expected stored prefix is `k8s:enc:aescbc:v1:key2:`.

A single sample is useful during rollout but is insufficient evidence that all old-key records are gone. If you administer etcd, the following checker examines every value returned by a prefix query without printing Secret values. The [etcdctl documentation](https://github.com/etcd-io/etcd/blob/v3.6.0/etcdctl/README.md#output-formats) specifies base64-encoded keys and values in JSON output. Save this as `check-secret-prefix.py`:

```python
import base64
import json
import sys

expected = sys.argv[1].encode("ascii")
response = json.load(sys.stdin)
if response.get("more"):
    sys.exit("Incomplete etcd response; do not retire the old key")
records = response.get("kvs", [])
if not records:
    sys.exit("No records checked; verify the endpoint and storage prefix")

mismatches = 0
for record in records:
    value = base64.b64decode(record["value"], validate=True)
    mismatches += not value.startswith(expected)

print(f"Checked {len(records)} live records; unexpected prefixes: {mismatches}")
sys.exit(1 if mismatches else 0)
```

Set `ETCD_ENDPOINTS`, `ETCD_CA_FILE`, `ETCD_CLIENT_CERT`, and `ETCD_CLIENT_KEY` to the approved endpoint and client credentials for the etcd store that holds Secrets. The default Kubernetes storage prefix is `/registry`; adapt the query if your cluster uses a different prefix or resource-specific etcd routing.

```bash
set -o pipefail
ETCDCTL_API=3 etcdctl \
  --endpoints="$ETCD_ENDPOINTS" \
  --cacert="$ETCD_CA_FILE" \
  --cert="$ETCD_CLIENT_CERT" \
  --key="$ETCD_CLIENT_KEY" \
  get /registry/secrets/ --prefix --write-out=json |
  python3 check-secret-prefix.py 'k8s:enc:aescbc:v1:key2:'
```

This check concerns current records in the queried store. It is not a scan of snapshots, compacted history, another etcd cluster, or other resource kinds. On very large stores, use an equivalent controlled, paginated audit rather than loading the whole response into memory. For KMS encryption, use the provider's key-version verification procedure; a KMS provider prefix alone does not establish which external key version remains necessary.

## Remove the old live key after verification

Proceed only after all API servers write with `key2`, the fresh migration succeeded, and the live storage check has no unexpected prefixes. If the same old key protects ConfigMaps or other resources, migrate and verify those separately before removing it from any configuration that still needs it.

Roll out removal of `key1` from the live encryption configuration, then verify API-server health and Secret reads across the control plane. Keep a recovery copy of the previous configuration while validating that rollout. If reads fail, restore a configuration containing the required decryption key and investigate the missed records.

Removing a key from active configuration and destroying its recovery copy are separate decisions. Retain old keys for as long as retained backups or other recovery data require them; confirm that policy with an actual restore test. Migration success makes current storage ready for the next step, not historical backups independent of their encryption keys.
