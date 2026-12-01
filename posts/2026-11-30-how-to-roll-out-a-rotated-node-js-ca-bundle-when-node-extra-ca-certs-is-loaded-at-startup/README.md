# How to Roll Out a Rotated Node.js CA Bundle When NODE_EXTRA_CA_CERTS Is Loaded at Startup

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Node.js, TLS, Kubernetes, Certificate Rotation

Description: Roll out Node.js extra CA trust with an overlap bundle, immutable Kubernetes configuration, new application processes, and verification-enabled HTTPS probes.

A Pod can show the new CA bundle on disk while its Node.js application still rejects certificates from the new issuer. File projection and application trust installation are separate events. When the application relies on `NODE_EXTRA_CA_CERTS`, treat the bundle as startup configuration and roll out new processes with a known bundle version.

The [Node.js CLI documentation](https://nodejs.org/api/cli.html#node_extra_ca_certsfile) states that this environment variable is read when the process starts. Assigning a different value to `process.env.NODE_EXTRA_CA_CERTS` inside the application has no effect on that process. Replacing a mounted file is not a request to reload its trust store.

## Establish which trust configuration the client uses

Launch Node with the variable already set:

```bash
NODE_EXTRA_CA_CERTS=/etc/node-trust/ca.pem node server.mjs
```

The PEM file extends default trust with additional CA certificates. An explicit `ca` option on a TLS or HTTPS client replaces the default selection, including the extra certificates, so inspect custom agents and SDK configuration before diagnosing a bundle rollout. Missing or malformed extra files emit a warning, but Node can continue running. Startup success therefore does not prove the intended trust loaded. These behaviors are also documented in the [v24.22.3 CLI source](https://github.com/nodejs/node/blob/v24.22.3/doc/api/cli.md#node_extra_ca_certsfile).

Do not disable certificate verification to make a rollout appear healthy. Keep hostname verification enabled and test the actual destination name and chain.

## Add the new trust before rotating servers

For a planned CA migration, prepare a temporary overlap bundle containing the approved old and new roots. Roll that bundle out to clients first, verify they accept endpoints under both issuers, and only then move servers to the new chain. After every required endpoint and client has migrated, remove the old root through another versioned rollout.

```bash
cat old-root.pem new-root.pem > overlap-ca.pem
```

Use public CA certificates in this file. A certificate bundle does not need private keys. Keep the previous bundle version available during the migration, and ensure any rollback still trusts the chains servers are currently presenting. A rollback to old-only trust is ineffective after servers have moved entirely to the new issuer.

## Couple the bundle version to the Pod template

Updating a mutable ConfigMap and immediately restarting containers creates two independent operations. Kubernetes documents that [mounted ConfigMap changes propagate eventually](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically). A process can restart before the replacement contents arrive.

A more deterministic workflow creates a new object name for each bundle and makes it immutable before use. In this example, namespace `apps` and Deployment/container `worker` already exist:

```bash
kubectl -n apps create configmap node-extra-ca-20261130-v2 \
  --from-file=ca.pem=overlap-ca.pem
kubectl -n apps patch configmap node-extra-ca-20261130-v2 \
  --type=merge -p '{"immutable":true}'
```

Create `node-ca-v2.patch.yaml` with this strategic-merge patch, adjusting the existing container name and mount location to your application:

```yaml
spec:
  template:
    spec:
      containers:
        - name: worker
          env:
            - name: NODE_EXTRA_CA_CERTS
              value: /etc/node-trust/ca.pem
          volumeMounts:
            - name: node-trust
              mountPath: /etc/node-trust
              readOnly: true
      volumes:
        - name: node-trust
          configMap:
            name: node-extra-ca-20261130-v2
```

Apply the template change and observe its rollout:

```bash
kubectl -n apps patch deployment worker --type=strategic \
  --patch-file=node-ca-v2.patch.yaml
kubectl -n apps rollout status deployment/worker
```

The new Pod references the new object's exact name. It cannot start with the previous object's contents under that reference. Kubernetes supports [immutable ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/#immutable-configmaps), and changing the Pod template [triggers a Deployment rollout](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment). No separate restart command is needed. Keep replica capacity and readiness checks sufficient for the rolling replacement; copy the equivalent change into your deployment source of truth.

## Verify a full handshake with the intended bundle

Save this diagnostic as `trust-check.mjs`. It expects a URL returning HTTP 200 and uses a dedicated agent without connection reuse or TLS session caching:

```javascript
import https from 'node:https';

const agent = new https.Agent({keepAlive: false, maxCachedSessions: 0});
const request = https.get(process.argv[2], {agent, rejectUnauthorized: true}, (response) => {
  console.log(JSON.stringify({
    status: response.statusCode,
    authorized: response.socket.authorized,
    fingerprint: response.socket.getPeerCertificate().fingerprint256,
  }));
  if (response.statusCode !== 200 || response.socket.authorized !== true) {
    process.exitCode = 1;
  }
  response.resume();
  response.on('end', () => agent.destroy());
});
request.setTimeout(5000, () => request.destroy(new Error('probe timeout')));
request.on('error', (error) => {
  console.error(error.code ?? error.message);
  agent.destroy();
  process.exitCode = 1;
});
```

Run it as a fresh process with the candidate bundle:

```bash
NODE_EXTRA_CA_CERTS=/etc/node-trust/ca.pem \
  node trust-check.mjs https://api.internal.example/health
```

Expect `authorized: true`, status 200, and the intended peer fingerprint. The [HTTPS agent documentation](https://nodejs.org/api/https.html#class-httpsagent) defines `maxCachedSessions: 0` as disabling TLS session caching. This diagnostic proves that a new process can authenticate the endpoint. Also exercise an application-owned connection after rollout: a separately launched probe does not inspect an older process's already initialized trust.

A local Node.js v24.22.3 test first connected successfully using root A, then replaced the bundle with root B. The original process still accepted A and rejected B on new connections; a newly launched process accepted B and rejected A. An explicit A-only `ca` option overrode the extra B bundle. The diagnostic above also passed against the B endpoint. These checks used temporary loopback servers and generated keys, all cleaned up afterward; Kubernetes commands were reviewed against documentation, not run against a cluster.

## Keep runtime APIs distinct from startup configuration

Node also offers `tls.setDefaultCACertificates`, introduced in v24.5.0 and v22.19.0. It explicitly replaces default trust for subsequent connections in the current thread; previously cached HTTPS sessions are unaffected. That is a separate application-managed mechanism with its own rollout requirements, described in the [TLS API documentation](https://nodejs.org/api/tls.html#tlssetdefaultcacertificatescerts). Its existence does not make `NODE_EXTRA_CA_CERTS` a file watcher.

For startup-managed trust, record the bundle version with each replica, verify application traffic, and retain overlap until every consumer has moved. A changed file hash is useful deployment evidence, but successful authenticated connections from the replacement processes complete the check.
