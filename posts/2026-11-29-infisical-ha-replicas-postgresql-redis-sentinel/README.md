# Run Infisical with App Replicas, PostgreSQL, and Redis Sentinel

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Kubernetes, PostgreSQL, Redis, High Availability

Description: Configure multiple Infisical application replicas against shared HA PostgreSQL and Redis Sentinel, with consistent keys, separate credentials, placement controls, and realistic failover checks.

Three Infisical pods can survive an application process failure. They cannot make a single PostgreSQL server or Redis primary highly available. The application, database, Redis service, and ingress each need a failure plan.

This guide connects three Kubernetes application replicas to **existing HA PostgreSQL and Redis Sentinel services**, using Infisical **v0.167.17** as the configuration reference. It assumes an existing `infisical` namespace, at least three eligible worker nodes, and a TLS ingress or load balancer. It does not install the database or Sentinel cluster. Infisical's [Kubernetes deployment guidance](https://infisical.com/docs/self-hosting/deployment-options/kubernetes-helm) also recommends external production data services instead of treating its bundled databases as HA.

## Establish the shared data services

Every application replica must use the same PostgreSQL database through a stable **writer endpoint**. Use a managed HA database or an operator-managed primary and replicas with a tested promotion mechanism. A read-replica endpoint is not a substitute for the writer. Configure database authentication and TLS for your provider, and account for the combined connection pools of all application and worker processes when sizing the database connection budget.

For Redis, prepare a primary with replicas and at least three Sentinel instances placed in independent failure domains. The application contacts Sentinel to discover the current primary, then connects directly to that Redis node. With three Sentinels, a detection quorum of two is a common setup; failover authorization also requires a majority of Sentinels. These are separate conditions. Redis documents both the [deployment requirements and quorum behavior](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/).

Obtain the actual monitored master name, Sentinel addresses, and both sets of credentials from the Redis operator. Every application pod must reach the Sentinels **and every Redis node that could become primary**. Discovery can succeed while the returned node address is unreachable. Check advertised addresses and ports when NAT or port mapping is involved.

Sentinel does not eliminate Redis data-loss risk: asynchronous replication can lose acknowledged writes during a failure. Include Redis persistence, recovery, and background-job behavior in your availability plan.

## Check the release's Sentinel TLS behavior first

The example below uses plaintext Redis connections on a protected private network. Do not expose its Redis or Sentinel ports publicly.

There is a material limitation in the pinned release. Infisical's [v0.167.17 Redis builder](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/lib/config/redis.ts) forwards `REDIS_SENTINEL_ENABLE_TLS`, but does not supply the `tls` or `sentinelTLS` options. Its locked ioredis 5.11.1 [Sentinel connector](https://github.com/redis/ioredis/blob/v5.11.1/lib/connectors/SentinelConnector/index.ts) needs those options for the discovered Redis connection and Sentinel discovery connection respectively. **Setting that environment flag alone does not enable TLS on either hop in this code path.**

If your deployment requires encrypted Redis transport, resolve that requirement with a supported configuration or release and verify both connections before adopting this example. Adding a CA file alone does not correct the missing TLS options. Do not infer transport security from the flag's name.

## Give every replica the same instance configuration

Create or synchronize a Kubernetes Secret named `infisical-runtime` in the `infisical` namespace through your existing secret provisioning process. It should contain these values:

| Secret key | Shared value |
| --- | --- |
| `ENCRYPTION_KEY` | The existing instance encryption key |
| `AUTH_SECRET` | The existing authentication secret |
| `DB_CONNECTION_URI` | The same PostgreSQL writer endpoint, database, credentials, and TLS settings |
| `REDIS_USERNAME`, `REDIS_PASSWORD` | Credentials for the Redis data nodes |
| `REDIS_SENTINEL_USERNAME`, `REDIS_SENTINEL_PASSWORD` | Credentials for Sentinel discovery |

Use the credentials appropriate to your Redis authentication configuration. Sentinel authentication and Redis-node authentication are distinct in the [Infisical configuration](https://infisical.com/docs/self-hosting/configuration/envars); one password does not automatically configure both services or grant their required permissions.

Preserve any other instance-specific settings, such as an explicitly configured `COOKIE_SECRET_SIGN_KEY`, consistently across replicas. Keep this Secret limited to the intended runtime settings. The example uses the default combined API and worker run modes; do not inject a worker-only `INFISICAL_RUN_MODES` value into these API pods.

Copy the existing instance keys when adding replicas. Generating a different encryption key or authentication secret for each pod creates inconsistent access to shared data and tokens. Keep recoverable copies outside the cluster as described in the [backup and restore guide](https://oneuptime.com/blog/post/2026-11-29-infisical-postgresql-backup-restore-keys/view).

## Deploy the application replicas

Save the following as `infisical-ha.yaml`. Replace the example site URL, Sentinel hostnames, and monitored master name. The Secret and namespace must already exist. Choose resource requests and limits from your load tests; the values shown are starting allocations, not a capacity guarantee. Pin the reviewed image digest in your production release process.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: infisical-config
  namespace: infisical
data:
  NODE_ENV: production
  HOST: 0.0.0.0
  PORT: "8080"
  SITE_URL: https://secrets.example.com
  REDIS_SENTINEL_HOSTS: sentinel-a.internal:26379,sentinel-b.internal:26379,sentinel-c.internal:26379
  REDIS_SENTINEL_MASTER_NAME: infisical-primary
  REDIS_SENTINEL_ENABLE_TLS: "false"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: infisical
  namespace: infisical
spec:
  replicas: 3
  selector:
    matchLabels:
      app: infisical
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: infisical
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: infisical
              topologyKey: kubernetes.io/hostname
      containers:
        - name: infisical
          image: infisical/infisical:v0.167.17
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: infisical-config
            - secretRef:
                name: infisical-runtime
          env:
            - name: REDIS_URL
              value: ""
            - name: REDIS_CLUSTER_HOSTS
              value: ""
          resources:
            requests:
              cpu: 500m
              memory: 1Gi
            limits:
              memory: 2Gi
          startupProbe:
            httpGet:
              path: /api/status
              port: http
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 60
          readinessProbe:
            httpGet:
              path: /api/status
              port: http
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: infisical
  namespace: infisical
spec:
  selector:
    app: infisical
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: infisical
  namespace: infisical
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: infisical
```

The explicit empty `REDIS_URL` and `REDIS_CLUSTER_HOSTS` values matter. The pinned Redis builder checks URL mode first, Cluster mode second, and Sentinel last. A stale URL can silently select the wrong path. Explicit container `env` values override matching `envFrom` values, so these entries also neutralize old topology settings in the referenced Secret. Remove competing settings from your source configuration as well.

Hard pod anti-affinity places the three replicas on different nodes. It requires three eligible nodes with sufficient resources; it does not by itself spread them across availability zones. If a node fails and no spare node is available, a replacement can remain Pending while the other two continue serving. Add zone placement appropriate to your cluster if surviving a zone failure is a requirement.

The rolling-update settings permit one unavailable replica and no surge. This avoids requiring a fourth node merely to place a surge pod beside three replicas with hard anti-affinity. The PDB separately requests two available replicas for voluntary evictions through the eviction API. It does not prevent node failures, and it does not constrain Deployment rolling updates. See Kubernetes' [disruption rules](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/).

These replica settings do not make mixed application versions safe. Infisical runs schema migrations at startup; plan image upgrades separately using the [migration-aware upgrade procedure](https://oneuptime.com/blog/post/2026-11-29-infisical-startup-schema-migration-upgrade/view). A migration lock coordinates migration work, not application compatibility or zero-downtime upgrades.

## Verify readiness and the real application path

Apply the reviewed configuration and wait for the Deployment:

```bash
kubectl apply -f infisical-ha.yaml
kubectl -n infisical rollout status deployment/infisical --timeout=15m
kubectl -n infisical get pods -l app=infisical -o wide
kubectl -n infisical get endpointslices -l kubernetes.io/service-name=infisical -o yaml
kubectl -n infisical get pdb infisical
```

Confirm three ready pods on distinct nodes and inspect `endpoints[].conditions.ready` in the EndpointSlice output. Point your TLS ingress or load balancer at the `infisical` Service on port 80, using the hostname configured in `SITE_URL`.

The startup probe gives the process roughly ten minutes before repeated failures trigger a restart; size that allowance for your measured startup and migration time. Kubernetes delays readiness probing until the startup probe succeeds. Readiness failures remove a pod from normal Service traffic. These [probe semantics](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) help route requests but do not establish an availability target.

In this release, `/api/status` calls instance-configuration services and reports configuration fields. Its `redisConfigured` value means Redis was configured, not that a Redis failover test passed. The [status handler](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/server/routes/index.ts) is therefore a useful application readiness signal, not a complete dependency audit.

Verify a real authenticated workflow through the public endpoint: retrieve a known test secret and check that it decrypts, then write and read a disposable test secret. Exercise the background integration or job type your installation depends on. Do not log returned secret values in a monitoring system. Check replica logs for repeated Redis authentication errors, unreachable discovered addresses, or database connection exhaustion.

## Rehearse each failure separately

Use a staging deployment and a documented recovery window before testing production failures:

| Controlled failure | Evidence to collect |
| --- | --- |
| One application pod stops | Requests continue through the Service, and a replacement becomes ready |
| One application node is unavailable | Surviving replicas serve traffic; replacement scheduling behaves as planned |
| PostgreSQL primary is promoted away | The writer endpoint follows the new primary, connections recover, and test secrets remain readable and writable |
| Redis primary fails | Sentinels agree on the new primary, every app replica reconnects, and required jobs resume |
| One Sentinel is unavailable | Remaining Sentinels retain discovery and the required voting capacity |

Measure errors and recovery time, not just the eventual return of a green dashboard. Inspect Redis persistence and queue state after failover; an application request succeeding does not prove every background job survived. Keep the tested database and key recovery procedure available even with replication in place.

The manifest was checked with native Kubernetes API types and configuration cross-checks. No live Infisical, PostgreSQL promotion, Redis Sentinel failover, or TLS handshake was executed for this guide. Validate those behaviors against your selected infrastructure and exact application release before relying on the deployment for availability.
