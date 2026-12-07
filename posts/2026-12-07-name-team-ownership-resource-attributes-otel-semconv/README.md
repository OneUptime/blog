# Name Team Ownership Resource Attributes Without OTel Semconv Collisions

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Semantic Conventions, Resource Attributes, OpenTelemetry Collector, Kubernetes, Observability

Description: Learn how to namespace custom team ownership OpenTelemetry Resource Attributes without colliding with official Semantic Conventions, and enforce them in CI.

An alert fires on `checkout-api` at 02:14 UTC. The trace shows a database timeout, logs show connection pool exhaustion, and the on-call engineer still has to hunt through three wikis to figure out which team owns the service and which cost center owns its telemetry spend.

The instinct is almost universal: open `OTEL_RESOURCE_ATTRIBUTES` and add `service.team=checkout-core`, `service.owner=commerce`, or a bare `owner=checkout`. Within months, another squad adds `acme.owner=payments` on logs while a sibling service emits `acme.owner.slack=#payments-ops` on traces. Then you upgrade OpenTelemetry Semantic Conventions to `v1.45.0`, Elasticsearch starts rejecting log batches with a `mapper_parsing_exception`, and your custom `service.*` keys collide head-on with newly standardized OpenTelemetry attributes.

OpenTelemetry does not yet define a stable semantic convention for team ownership (an active proposal, [semantic-conventions#3101](https://github.com/open-telemetry/semantic-conventions/issues/3101), is still open). That does not mean anything goes. The [OpenTelemetry Naming specification](https://opentelemetry.io/docs/specs/semconv/general/naming/) (the destination of the [Attribute Naming spec](https://opentelemetry.io/docs/specs/otel/common/attribute-naming/)) lays out strict rules for custom namespaces, prefix collisions, and reserved roots. Follow them up front, and your ownership schema will survive every future OpenTelemetry release, work cleanly across Kubernetes and non-Kubernetes runtimes, and feed straight into automated incident routing.

---

## Why Naive Team Ownership Names Break OpenTelemetry Pipelines

Four specific failure modes show up repeatedly when teams invent ownership attributes without reading the naming spec.

### 1. Invading Official OpenTelemetry Namespaces (`service.*`, `deployment.*`, `k8s.*`, `otel.*`)

The [OpenTelemetry Naming specification](https://opentelemetry.io/docs/specs/semconv/general/naming/) explicitly advises against placing company-specific attributes inside existing OpenTelemetry namespaces:

- `otel.*` is **strictly reserved** for the OpenTelemetry specification itself. Any new `otel.*` attribute must be approved upstream.
- `service.*`, `deployment.*`, `k8s.*`, `cloud.*`, `app.*`, `code.*`, `vcs.*`, `user.*`, and `telemetry.*` are active OpenTelemetry Semantic Conventions namespaces. In [`open-telemetry/semantic-conventions@v1.45.0`](https://github.com/open-telemetry/semantic-conventions/tree/v1.45.0/model), **79 active top-level attribute namespaces** are already claimed (93 when you include deprecated and moved roots such as `enduser`, `peer`, `gen_ai`, and `mcp`).

This collision risk is not hypothetical. Look at what [`model/service/registry.yaml` in `v1.45.0`](https://github.com/open-telemetry/semantic-conventions/blob/v1.45.0/model/service/registry.yaml) already defines under `service.*`:

- `service.name`, `service.version`, `service.namespace`, `service.instance.id` (stable)
- `service.criticality` (alpha, string enum with values `critical`, `high`, `medium`, `low`)
- `service.instance.cost_center.id` and `service.instance.cost_center.name` (development)

If your organization added `service.criticality=1` (an integer) or `service.instance.cost_center=cc-4102` (a flat string) two years ago, upgrading to `v1.45.0` immediately creates a type mismatch on `service.criticality` and a prefix collision on `service.instance.cost_center`. And if [`semantic-conventions#3101`](https://github.com/open-telemetry/semantic-conventions/issues/3101) lands with `service.owner.name`, `service.owner.url`, and `service.owner.contact`, every team that put a scalar string in `service.owner` will hit an instant namespace clash.

A related trap is overloading `service.namespace` to store team names. Although the spec notes `service.namespace` can group related services, [`model/service/entities.yaml`](https://github.com/open-telemetry/semantic-conventions/blob/v1.45.0/model/service/entities.yaml) marks `service.namespace` as an **identifying** attribute (alongside `service.name` and `service.instance.id`). When an org reorg moves `checkout-api` from `team-alpha` to `team-commerce`, changing `service.namespace` mints a brand-new service identity in your observability backend, breaking metric continuity, SLO burn history, and dependency maps. Service identity and team ownership evolve on different lifecycles and belong in different attributes.

### 2. Bare Single-Segment Keys (`team`, `owner`, `tier`, `env`)

Bare attribute keys without a namespace violate the OpenTelemetry Naming specification and fail OpenTelemetry Weaver's [`naming_convention_attr_has_namespace`](https://github.com/open-telemetry/opentelemetry-weaver-packages/blob/main/policies/check/naming_conventions/names.rego) policy (`^[a-z0-9_]+\.([a-z0-9._]+)+$`). In practice, bare keys collide with span attributes set by third-party libraries, Prometheus relabeled `target_info` labels, and Kubernetes labels flattened into metric tags.

### 3. Scalar-vs-Namespace Prefix Collisions (`acme.owner` + `acme.owner.team`)

An attribute key cannot simultaneously hold a scalar value and act as a dot-delimited namespace prefix for child attributes. If one service emits `acme.owner="checkout-core"` and another emits `acme.owner.team="checkout-core"`, any JSON- or document-oriented backend that expands dotted keys into nested objects (such as Elasticsearch, OpenSearch, or ClickHouse JSON columns) sees a structural conflict:

```json
{
  "acme": {
    "owner": "checkout-core",
    "owner": {
      "team": "checkout-core"
    }
  }
}
```

OpenTelemetry ran into this exact limitation itself and had to deprecate `deployment.environment` in favor of `deployment.environment.name` (see [`model/deployment/deprecated/registry-deprecated.yaml`](https://github.com/open-telemetry/semantic-conventions/blob/v1.45.0/model/deployment/deprecated/registry-deprecated.yaml)). Weaver enforces this rule automatically in [`attribute_name_collisions.rego`](https://github.com/open-telemetry/opentelemetry-weaver-packages/blob/main/policies/check/naming_conventions/attribute_name_collisions.rego) via `naming_convention_attribute_namespace_collision`.

### 4. Generated Constant Collisions (`acme.owner.team_name` vs `acme.owner.team.name`)

A subtler rule lives right next to prefix checks in [`attribute_name_collisions.rego`](https://github.com/open-telemetry/opentelemetry-weaver-packages/blob/main/policies/check/naming_conventions/attribute_name_collisions.rego): `naming_convention_attribute_constant_collision`. When code generators (like OpenTelemetry Weaver) turn attribute keys into language constants by replacing `.` with `_`, both `acme.owner.team_name` and `acme.owner.team.name` collapse to `acme_owner_team_name` (or `ACME_OWNER_TEAM_NAME`), breaking generated SDK packages.

```mermaid
flowchart TD
    A["Incoming Resource Attributes"] --> B{"Top-Level Namespace?"}

    B -->|"otel.*"| C["BLOCKED: Reserved strictly for OTel spec"]
    B -->|"service.*, deployment.*, k8s.*"| D["COLLISION RISK: Official OTel Semconv namespaces"]
    B -->|"No dot (team, owner, tier)"| E["INVALID: Violates OTel namespace rule"]
    B -->|"acme.owner.*"| F["SAFE: Dedicated Org Namespace"]

    D --> D1["v1.45.0 already claims service.criticality and service.instance.cost_center.*"]
    D --> D2["Issue #3101 proposes service.owner.name and service.owner.url"]

    F --> G{"Prefix or Constant Clash?"}
    G -->|"acme.owner (string) + acme.owner.team (string)"| H["FAIL: JSON object/scalar clash in Elasticsearch and Weaver"]
    G -->|"acme.owner.team_name + acme.owner.team.name"| I["FAIL: Identical codegen constant acme_owner_team_name"]
    G -->|"Leaf keys only (acme.owner.team, acme.owner.org, acme.owner.tier)"| J["PASS: Schema-safe across SDKs, Collectors, and Backends"]
```

### Bad vs Good Team Ownership Attribute Names

| Naive Attribute | Spec Rule or Failure Mode | Concrete Collision Scenario | Safe Replacement |
| --- | --- | --- | --- |
| `service.team` | Invades official `service.*` namespace | Conflicts with future `service.*` semconv additions or third-party SDKs | `acme.owner.team` |
| `service.owner` | Invades official `service.*` + scalar/namespace clash | Directly clashes with proposed `service.owner.name` in `semantic-conventions#3101` | `acme.owner.team` |
| `service.tier` | Invades official `service.*` namespace | Overlaps conceptually and lexically with `service.criticality` (`v1.45.0`) | `service.criticality` (official) or `acme.owner.tier` |
| `service.instance.cost_center` | Scalar-vs-namespace collision inside `service.*` | Collides directly with `service.instance.cost_center.id` and `.name` in `v1.45.0` | `service.instance.cost_center.id` or `acme.owner.cost_center` |
| `otel.team` | Strictly reserved `otel.*` namespace | Spec forbids non-OTel keys under `otel.*` | `acme.owner.team` |
| `owner` or `team` | Missing namespace (`naming_convention_attr_has_namespace`) | Collides with ad-hoc span tags, K8s labels, and Prometheus labels | `acme.owner.team` |
| `team.name` or `org.name` | Generic unprefixed namespace | Risk of future OTel semconv or third-party library claiming `team.*` / `org.*` | `acme.owner.team` / `acme.owner.org` |
| `acme.owner` + `acme.owner.slack` | Scalar-vs-namespace prefix collision | Elasticsearch `mapper_parsing_exception` and Weaver violation | `acme.owner.team` + `acme.owner.slack_channel` |
| `acme.ownerTeam` or `acme.cost-center` | Violates lowercase `snake_case` format (`names.rego`) | Fails Weaver regex and causes case-sensitive duplicate keys across SDKs | `acme.owner.team` / `acme.owner.cost_center` |

### Official Semantic Conventions (`v1.45.0`) Namespaces Near Ownership

Before inventing any custom key, verify what [`open-telemetry/semantic-conventions@v1.45.0`](https://opentelemetry.io/docs/specs/semconv/resource/) already defines in adjacent areas:

| Top-Level Namespace | Key Attributes in `v1.45.0` | Stability | Guidance for Ownership Metadata |
| --- | --- | --- | --- |
| [`service.*`](https://opentelemetry.io/docs/specs/semconv/registry/attributes/service/) | `service.name`, `service.version`, `service.namespace`, `service.instance.id`, `service.criticality`, `service.instance.cost_center.id`, `service.instance.cost_center.name` | Stable (core), Alpha (`criticality`), Development (`cost_center.*`) | Reuse the exact standard keys where semantics match; never add custom keys under `service.*`. |
| [`deployment.*`](https://opentelemetry.io/docs/specs/semconv/registry/attributes/deployment/) | `deployment.environment.name`, `deployment.name`, `deployment.id`, `deployment.status` | Stable (`environment.name`), Development (others) | Use `deployment.environment.name` for env; never put team or owner under `deployment.*`. |
| [`k8s.*`](https://opentelemetry.io/docs/specs/semconv/registry/attributes/k8s/) | `k8s.cluster.name`, `k8s.namespace.name`, `k8s.deployment.name`, `k8s.pod.label.<key>` | Stable | Raw pod labels belong in `k8s.pod.label.<key>`; project normalized ownership into `acme.owner.*`. |
| [`otel.*`](https://opentelemetry.io/docs/specs/semconv/registry/attributes/otel/) | `otel.scope.name`, `otel.scope.version`, `otel.status_code`, `otel.component.type` | Stable / Development | Strictly reserved for OpenTelemetry itself. Never write custom keys here. |
| `vcs.*` | `vcs.repository.url.full`, `vcs.repository.name`, `vcs.ref.head.revision` | Release Candidate | Use for source repository links instead of inventing `acme.owner.repo` if you track code provenance. |
| `user.*` | `user.id`, `user.email`, `user.name`, `user.roles` | Development | Describes end users of the application, not the engineering team operating the service. |
| `app.*` / `code.*` | `app.installation.id`, `app.crash.id`, `code.function.name`, `code.file.path` | Development (`app.*`), Stable (`code.*`) | Client-side app telemetry (`app.*`) and source locations (`code.*`); do not use for service ownership. |
| `org.*` / `team.*` / `owner.*` | None in `v1.45.0` | Unclaimed | Still unsafe for internal attributes because generic roots can be claimed by future OTel releases or vendor SDKs. |

---

## Designing a Collision-Proof Organization Ownership Schema

The **Recommendations for application developers** section of the [OpenTelemetry Naming specification](https://opentelemetry.io/docs/specs/semconv/general/naming/) gives two clear options for custom attributes:

1. **Internal company telemetry** (`acme.owner.*`): Prefix every custom attribute with your short, lowercase organization slug (for example, `acme.owner.team`). Use this when telemetry stays inside your organization's observability stack and you govern the `acme.*` namespace centrally.
2. **Cross-company or distributed vendor telemetry** (`com.acme.owner.*`): Prefix with your reverse domain name when your software ships into customer environments or shares a trace pipeline with other vendors.

Whichever root you pick, apply four structural rules to every ownership attribute:

- **Always name the leaf property**: Use `acme.owner.team` instead of `acme.owner`, leaving `acme.owner.*` permanently open for sibling fields (`acme.owner.org`, `acme.owner.tier`, `acme.owner.cost_center`).
- **Stick to `^[a-z][a-z0-9]*([._][a-z0-9]+)*$`**: Lowercase ASCII letters, digits, dots for hierarchy, and underscores within multi-word segments. No hyphens, no camelCase, no consecutive dots.
- **Keep cardinality low and tied to the process lifecycle**: Resource Attributes describe the immutable entity emitting telemetry, not individual requests or rotating humans. Store stable team slugs (`checkout-core`), not individual engineer emails (which churn whenever someone switches teams) and never per-request tenant IDs (see [How to Keep Request Tenant IDs Out of Process-Wide OpenTelemetry Resources](https://oneuptime.com/blog/post/2026-12-06-keep-request-tenant-ids-out-of-opentelemetry-resources/view)).
- **Combine with official OTel attributes instead of duplicating them**: Set standard `service.name`, `service.version`, `deployment.environment.name`, and `service.criticality` alongside `acme.owner.*`.

```mermaid
flowchart TD
    S["Need a new Resource Attribute"] --> Q1{"Exists in OTel Semconv v1.45.0?"}
    Q1 -->|"Yes, exact match"| R1["Reuse official key (e.g. service.criticality, deployment.environment.name)"]
    Q1 -->|"No"| Q2{"Telemetry leaves your company or ships to customers?"}
    Q2 -->|"Yes"| P1["Use reverse-DNS prefix: com.acme.{domain}.{property}"]
    Q2 -->|"No, internal only"| P2["Use company prefix: acme.{domain}.{property}"]
    P1 --> Q3{"Is the value fixed per process/service?"}
    P2 --> Q3
    Q3 -->|"No (changes per request/user)"| R2["Put on Span/Log/Metric attributes, NOT Resource"]
    Q3 -->|"Yes"| Q4{"Could this object gain sibling properties later?"}
    Q4 -->|"Yes"| R3["Add explicit leaf property (acme.owner.team, NOT acme.owner)"]
    Q4 -->|"No, atomic leaf"| R4["Verify lowercase snake_case and zero constant collisions in Weaver"]
    R3 --> R4
```

### Recommended `acme.owner.*` Ownership Taxonomy

| Attribute Key | Type | Example Values | Cardinality | Primary Operational Use |
| --- | --- | --- | --- | --- |
| `acme.owner.team` | `string` | `checkout-core`, `payments-ledger` | Low (10s to 100s) | Incident routing, on-call assignment, service catalog ownership, team dashboards |
| `acme.owner.org` | `string` | `commerce`, `platform`, `data` | Very low (5 to 20) | Executive reliability rollups, department-level SLO reporting |
| `acme.owner.cost_center` | `string` | `cc-4102`, `cc-2088` | Low (10s to 100s) | Telemetry ingest chargeback and cloud cost allocation (or pair with `service.instance.cost_center.id`) |
| `acme.owner.tier` | `string` (enum) | `tier-0`, `tier-1`, `tier-2`, `tier-3` | Very low (4) | Internal support tier and escalation policy mapping (complements official `service.criticality`) |
| `acme.owner.oncall_schedule` | `string` | `checkout-primary`, `payments-primary` | Low (10s to 100s) | Direct mapping to an on-call rotation or escalation policy when one team runs multiple rotations |

---

## Diagnostic Workflow: Auditing Live Workloads for Collisions

Before migrating anything, inspect what your workloads are already emitting. Most clusters accumulate three or four competing ownership conventions across Helm charts, Terraform modules, and Collector configs.

### 1. Audit Kubernetes `OTEL_RESOURCE_ATTRIBUTES` and OTel Annotations

Run this one-liner against your cluster to list every Resource Attribute key configured via `OTEL_RESOURCE_ATTRIBUTES` environment variables or `resource.opentelemetry.io/*` Pod annotations across all namespaces:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== OTEL_RESOURCE_ATTRIBUTES env keys across Deployments ==="
kubectl get deployments --all-namespaces -o json | jq -r '
  .items[]
  | .metadata.namespace as $ns
  | .metadata.name as $dep
  | .spec.template.spec.containers[]?
  | .env[]?
  | select(.name == "OTEL_RESOURCE_ATTRIBUTES" and .value != null)
  | .value
  | split(",")[]
  | split("=")[0]
  | "\($ns)/\($dep)\t\(.)"
' | sort -u

echo "=== resource.opentelemetry.io/* Pod annotations across Deployments ==="
kubectl get deployments --all-namespaces -o json | jq -r '
  .items[]
  | .metadata.namespace as $ns
  | .metadata.name as $dep
  | (.spec.template.metadata.annotations // {})
  | to_entries[]
  | select(.key | startswith("resource.opentelemetry.io/"))
  | "\($ns)/\($dep)\t\(.key | sub("^resource\\.opentelemetry\\.io/"; ""))"
' | sort -u
```

### 2. Diagnostic Symptom-to-Cause Matrix

| Observed Symptom | Most Likely Root Cause | Where to Verify |
| --- | --- | --- |
| Elasticsearch / OpenSearch drops log or trace documents with `mapper_parsing_exception: object mapping for [acme.owner] tried to parse field [owner] as object, but found a concrete value` | Scalar-vs-namespace prefix collision: one workload emits `acme.owner` while another emits `acme.owner.team` | Collector `debug` exporter output or backend index mapping |
| Duplicate services appear in your service catalog after a team reorg | Team name was stuffed into `service.namespace`, which is an identifying service attribute | Resource attributes on spans/metrics before and after deployment |
| Weaver fails CI with `naming_convention_attribute_constant_collision` | Both `acme.owner.team_name` and `acme.owner.team.name` exist in the registry | `weaver registry check` output |
| Pod ownership label is ignored or overridden unexpectedly | `OTEL_RESOURCE_ATTRIBUTES` from the SDK takes precedence over `k8sattributes` (which uses set-if-absent), or Operator annotation precedence overrides it | Check [debugging resource attribute precedence](https://oneuptime.com/blog/post/2026-11-24-how-to-debug-resource-attribute-precedence-between-operator-environment-variables-annotations-and-labels/view) |
| Kubernetes services have ownership tags, but AWS Lambda / EC2 jobs do not | Dashboards query `k8s.pod.label.acme.io/team` directly instead of a runtime-neutral `acme.owner.team` | Compare resource attributes across K8s and non-K8s workloads |

---

## Bridging Kubernetes Labels to `acme.owner.*` in the Collector

In Kubernetes, teams usually already stamp Deployments and Namespaces with standard labels like `acme.io/team`, `acme.io/org`, `acme.io/cost-center`, and `acme.io/tier`. You could stop at `k8s.pod.label.acme.io/team`, which is a valid OpenTelemetry template attribute, but that ties every alert rule and dashboard to Kubernetes. Any workload running on AWS Lambda, EC2, or a managed queue worker will never emit `k8s.pod.label.*`.

Instead, project Kubernetes labels into your runtime-neutral `acme.owner.*` Resource Attributes inside the OpenTelemetry Collector's [`k8sattributes` processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/README.md), while non-Kubernetes services set the exact same `acme.owner.*` keys through `OTEL_RESOURCE_ATTRIBUTES` (or [OpenTelemetry declarative config](https://oneuptime.com/blog/post/2026-12-07-carry-otel-resource-attributes-into-declarative-config/view)). If you also run the OpenTelemetry Operator, see [Opt In to Kubernetes Label Resource Attributes with OpenTelemetry Operator](https://oneuptime.com/blog/post/2026-12-04-opt-in-k8s-label-resource-attributes-opentelemetry-operator/view).

### Source-Verified Precedence Trick: Pod Labels Override Namespace Defaults

A subtle detail in [`processor/k8sattributesprocessor/processor.go` (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/processor.go) makes hierarchical fallback effortless. In `processResource`, the processor:

1. Applies `pod.Attributes` first,
2. Applies `namespace` attributes second, and
3. Uses `setResourceAttribute()`, which only writes a key if it is currently missing or empty (`if !found || attr.AsString() == ""`).

That gives you a clean three-tier precedence chain automatically:

1. **Application SDK (`OTEL_RESOURCE_ATTRIBUTES` / `resource.opentelemetry.io/*`)** wins if set explicitly.
2. **Pod label (`acme.io/team` with `from: pod`)** fills in if the SDK did not set `acme.owner.team`.
3. **Namespace label (`acme.io/team` with `from: namespace`)** provides an automatic fallback default for any Pod in that Namespace that forgot to declare an owner label.

```mermaid
flowchart LR
    subgraph K8s["Kubernetes Workloads"]
        P["Pod Labels: acme.io/team, acme.io/org, acme.io/cost-center, acme.io/tier"]
        NS["Namespace Fallback Label: acme.io/team"]
    end

    subgraph NonK8s["Non-K8s Workloads (VM, Lambda, Batch)"]
        ENV["OTEL_RESOURCE_ATTRIBUTES: acme.owner.team, service.criticality"]
    end

    subgraph Col["OpenTelemetry Collector (v0.166.0)"]
        K8SP["k8sattributes processor (maps labels to acme.owner.*)"]
        TR["transform/migrate_ownership (dual-write, collision fix, oneuptime.label.team)"]
        BAT["batch processor"]
        EXP["otlp_http/oneuptime exporter"]
    end

    subgraph OU["OneUptime"]
        CAT["Service Catalog (auto-labeled team:checkout-core)"]
        RULES["Label and Owner Rules (assign owning team)"]
        EXPUI["Logs, Traces, Metrics Explorers and Incident Routing"]
    end

    P --> K8SP
    NS --> K8SP
    ENV --> K8SP
    K8SP --> TR --> BAT --> EXP
    EXP -->|"HTTPS OTLP + x-oneuptime-token"| CAT
    CAT --> RULES --> EXPUI
```

### Kubernetes Namespace and Deployment Manifest

Label both the Namespace (as a safe default) and the Pod template (for service-level overrides), and keep standard OpenTelemetry attributes in `OTEL_RESOURCE_ATTRIBUTES`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: commerce
  labels:
    acme.io/org: commerce
    acme.io/team: commerce-platform
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-api
  namespace: commerce
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: checkout-api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: checkout-api
        acme.io/team: checkout-core
        acme.io/org: commerce
        acme.io/cost-center: cc-4102
        acme.io/tier: tier-1
        acme.io/oncall-schedule: checkout-primary
    spec:
      containers:
        - name: checkout-api
          image: ghcr.io/acme/checkout-api:2.4.1
          env:
            - name: OTEL_SERVICE_NAME
              value: checkout-api
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "service.namespace=commerce,service.version=2.4.1,service.criticality=critical,deployment.environment.name=production"
```

### Collector `k8sattributes` Configuration (`v0.166.0`)

The configuration below has been validated against `k8sattributesprocessor` (`v1.5.0`, shipped in `opentelemetry-collector-contrib@v0.166.0`):

```yaml
processors:
  k8sattributes:
    auth_type: serviceAccount
    passthrough: false
    extract:
      otel_annotations: true
      metadata:
        - service.name
        - service.namespace
        - service.version
        - k8s.cluster.uid
        - k8s.namespace.name
        - k8s.deployment.name
        - k8s.pod.name
        - k8s.pod.uid
      labels:
        - tag_name: acme.owner.team
          key: acme.io/team
          from: pod
        - tag_name: acme.owner.org
          key: acme.io/org
          from: pod
        - tag_name: acme.owner.cost_center
          key: acme.io/cost-center
          from: pod
        - tag_name: acme.owner.tier
          key: acme.io/tier
          from: pod
        - tag_name: acme.owner.oncall_schedule
          key: acme.io/oncall-schedule
          from: pod
        # Fallback if a Pod omits acme.io/team; Pod labels still win because
        # k8sattributes evaluates Pod before Namespace and uses set-if-absent.
        - tag_name: acme.owner.team
          key: acme.io/team
          from: namespace
    pod_association:
      - sources:
          - from: resource_attribute
            name: k8s.pod.uid
      - sources:
          - from: resource_attribute
            name: k8s.pod.ip
      - sources:
          - from: connection
```

> Note: Make sure the Collector's ClusterRole includes `get`, `list`, and `watch` on `pods` and `namespaces` (and `replicasets` if you also enable `k8s.deployment.uid`).

---

## Zero-Downtime Migration from Legacy `service.team` and `owner`

If your alerts, dashboards, and chargeback queries already depend on `service.team`, `service.tier`, or bare `owner`, renaming them in one shot will blind your on-call rotations. Instead, run a three-phase migration in the OpenTelemetry Collector [`transform` processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md).

```mermaid
sequenceDiagram
    participant App as Workloads (Legacy + Migrated)
    participant Col as OTel Collector (transform)
    participant Backend as Telemetry Backend and Alerts

    Note over App,Backend: Phase 1 - Dual-Write and Immediate Collision Fix
    App->>Col: Legacy emits service.team, owner, or colliding scalar acme.owner
    Col->>Col: Copy acme.owner -> acme.owner.team and delete colliding scalar acme.owner
    Col->>Col: Copy service.team / owner -> acme.owner.team (if nil), keep legacy keys
    Col->>Backend: Emits BOTH service.team and acme.owner.team (zero alert breakage)

    Note over App,Backend: Phase 2 - Migrate Queries, Alerts, and Manifests
    Backend->>Backend: Update dashboards, SLOs, and routing rules to acme.owner.team
    App->>Col: Roll out acme.io/* labels and acme.owner.* SDK config across teams
    Col->>Col: Guard (where acme.owner.team == nil) preserves canonical values

    Note over App,Backend: Phase 3 - Drop Legacy Colliding Keys
    Col->>Col: Backfill any stragglers, then delete service.team, service.owner, service.tier, owner
    Col->>Backend: Clean OTel service.* namespace + canonical acme.owner.* only
```

### Phase 1 Config: Dual-Write and Immediate Scalar Collision Remediation

Deploy this `transform/migrate_ownership` processor across traces, metrics, and logs. It fixes active scalar-vs-namespace collisions (`acme.owner`) immediately, dual-writes legacy `service.team` / `service.owner` / `owner` / `team` / `service.tier` into `acme.owner.*` without overwriting already-migrated services, and projects `acme.owner.team` into `oneuptime.label.team` for OneUptime service labeling (covered in the OneUptime section below).

This exact configuration was verified against `transformprocessor@v0.166.0` on live `ptrace.Traces`, `pmetric.Metrics`, and `plog.Logs` payloads:

```yaml
processors:
  transform/migrate_ownership:
    error_mode: ignore
    trace_statements:
      - context: resource
        statements:
          # 1. Fix scalar-vs-namespace prefix collision immediately (acme.owner -> acme.owner.team)
          - set(attributes["acme.owner.team"], attributes["acme.owner"]) where attributes["acme.owner.team"] == nil and attributes["acme.owner"] != nil
          - delete_key(attributes, "acme.owner") where attributes["acme.owner"] != nil
          # 2. Dual-write legacy keys into canonical acme.owner.* without clobbering migrated services
          - set(attributes["acme.owner.team"], attributes["service.team"]) where attributes["acme.owner.team"] == nil and attributes["service.team"] != nil
          - set(attributes["acme.owner.team"], attributes["service.owner"]) where attributes["acme.owner.team"] == nil and attributes["service.owner"] != nil
          - set(attributes["acme.owner.team"], attributes["owner"]) where attributes["acme.owner.team"] == nil and attributes["owner"] != nil
          - set(attributes["acme.owner.team"], attributes["team"]) where attributes["acme.owner.team"] == nil and attributes["team"] != nil
          - set(attributes["acme.owner.tier"], attributes["service.tier"]) where attributes["acme.owner.tier"] == nil and attributes["service.tier"] != nil
          # 3. Project canonical ownership team into OneUptime service label attribute
          - set(attributes["oneuptime.label.team"], attributes["acme.owner.team"]) where attributes["acme.owner.team"] != nil
    metric_statements:
      - context: resource
        statements:
          - set(attributes["acme.owner.team"], attributes["acme.owner"]) where attributes["acme.owner.team"] == nil and attributes["acme.owner"] != nil
          - delete_key(attributes, "acme.owner") where attributes["acme.owner"] != nil
          - set(attributes["acme.owner.team"], attributes["service.team"]) where attributes["acme.owner.team"] == nil and attributes["service.team"] != nil
          - set(attributes["acme.owner.team"], attributes["service.owner"]) where attributes["acme.owner.team"] == nil and attributes["service.owner"] != nil
          - set(attributes["acme.owner.team"], attributes["owner"]) where attributes["acme.owner.team"] == nil and attributes["owner"] != nil
          - set(attributes["acme.owner.team"], attributes["team"]) where attributes["acme.owner.team"] == nil and attributes["team"] != nil
          - set(attributes["acme.owner.tier"], attributes["service.tier"]) where attributes["acme.owner.tier"] == nil and attributes["service.tier"] != nil
          - set(attributes["oneuptime.label.team"], attributes["acme.owner.team"]) where attributes["acme.owner.team"] != nil
    log_statements:
      - context: resource
        statements:
          - set(attributes["acme.owner.team"], attributes["acme.owner"]) where attributes["acme.owner.team"] == nil and attributes["acme.owner"] != nil
          - delete_key(attributes, "acme.owner") where attributes["acme.owner"] != nil
          - set(attributes["acme.owner.team"], attributes["service.team"]) where attributes["acme.owner.team"] == nil and attributes["service.team"] != nil
          - set(attributes["acme.owner.team"], attributes["service.owner"]) where attributes["acme.owner.team"] == nil and attributes["service.owner"] != nil
          - set(attributes["acme.owner.team"], attributes["owner"]) where attributes["acme.owner.team"] == nil and attributes["owner"] != nil
          - set(attributes["acme.owner.team"], attributes["team"]) where attributes["acme.owner.team"] == nil and attributes["team"] != nil
          - set(attributes["acme.owner.tier"], attributes["service.tier"]) where attributes["acme.owner.tier"] == nil and attributes["service.tier"] != nil
          - set(attributes["oneuptime.label.team"], attributes["acme.owner.team"]) where attributes["acme.owner.team"] != nil
```

### Phase 3 Config: Drop Legacy Keys Once Queries Are Migrated

After Phase 2 completes (confirming zero active dashboards, monitors, or alerts still filter on `service.team`, `service.owner`, `service.tier`, `owner`, or `team`), switch the `transform` statements to strip the legacy keys before export while still rescuing any unmigrated straggler service:

```yaml
processors:
  transform/migrate_ownership:
    error_mode: ignore
    trace_statements:
      - context: resource
        statements:
          - set(attributes["acme.owner.team"], attributes["acme.owner"]) where attributes["acme.owner.team"] == nil and attributes["acme.owner"] != nil
          - set(attributes["acme.owner.team"], attributes["service.team"]) where attributes["acme.owner.team"] == nil and attributes["service.team"] != nil
          - set(attributes["acme.owner.team"], attributes["service.owner"]) where attributes["acme.owner.team"] == nil and attributes["service.owner"] != nil
          - set(attributes["acme.owner.team"], attributes["owner"]) where attributes["acme.owner.team"] == nil and attributes["owner"] != nil
          - set(attributes["acme.owner.team"], attributes["team"]) where attributes["acme.owner.team"] == nil and attributes["team"] != nil
          - set(attributes["acme.owner.tier"], attributes["service.tier"]) where attributes["acme.owner.tier"] == nil and attributes["service.tier"] != nil
          - delete_key(attributes, "service.team")
          - delete_key(attributes, "service.owner")
          - delete_key(attributes, "service.tier")
          - delete_key(attributes, "owner")
          - delete_key(attributes, "team")
          - delete_key(attributes, "acme.owner")
          - set(attributes["oneuptime.label.team"], attributes["acme.owner.team"]) where attributes["acme.owner.team"] != nil
    # Repeat identical context: resource statements under metric_statements and log_statements
```

---

## Enforcing Ownership Naming Automatically in CI

Documentation alone will not stop a new service from sneaking `service.team=growth` or `acme.owner=growth` into production six months from now. Enforce the convention at two layers:

1. **Schema Governance with OpenTelemetry Weaver (`v0.29.0`)**: Validates your canonical custom ownership registry against `semantic-conventions@v1.45.0` and official Rego collision policies.
2. **Manifest and Collector Config Linting (`lint_otel_ownership.py`)**: Scans Kubernetes manifests, Pod annotations, and Collector YAML in pull requests to catch ad-hoc violations that bypass the registry.

### Layer 1: Custom Telemetry Schema Checked with OpenTelemetry Weaver (`v0.29.0`)

Following the [Weaver custom telemetry schema guide (`v0.29.0`)](https://github.com/open-telemetry/weaver/blob/v0.29.0/docs/define-your-own-telemetry-schema.md), create a tiny registry directory (`acme-registry/`) that declares OpenTelemetry Semantic Conventions `v1.45.0` as an upstream dependency:

`acme-registry/manifest.yaml`:

```yaml
file_format: definition_manifest/2.0
schema_url: https://acme.example.com/schemas/1.0.0
description: Acme internal ownership and telemetry conventions.
stability: stable
dependencies:
  - schema_url: https://opentelemetry.io/schemas/1.45.0
    registry_path: https://github.com/open-telemetry/semantic-conventions@v1.45.0[model]
```

`acme-registry/ownership.yaml`:

```yaml
file_format: definition/2
attributes:
  - key: acme.owner.team
    type: string
    stability: stable
    brief: Canonical engineering team slug responsible for operating this service.
    examples: ["checkout-core", "payments-ledger"]
  - key: acme.owner.org
    type: string
    stability: stable
    brief: Engineering organization or business domain that owns the team.
    examples: ["commerce", "platform"]
  - key: acme.owner.cost_center
    type: string
    stability: stable
    brief: Internal finance cost center code used for telemetry and cloud chargeback.
    examples: ["cc-4102", "cc-2088"]
  - key: acme.owner.tier
    type:
      members:
        - id: tier_0
          value: "tier-0"
          brief: Foundational infrastructure required for all customer traffic.
          stability: stable
        - id: tier_1
          value: "tier-1"
          brief: Revenue-critical customer-facing service with 24/7 paging.
          stability: stable
        - id: tier_2
          value: "tier-2"
          brief: Important service with graceful degradation or fallback.
          stability: stable
        - id: tier_3
          value: "tier-3"
          brief: Internal tooling or asynchronous batch workload.
          stability: stable
    stability: stable
    brief: Internal Acme operational support tier mapping to SLO and paging policies.
    examples: ["tier-1", "tier-2"]
  - key: acme.owner.oncall_schedule
    type: string
    stability: stable
    brief: Identifier of the primary on-call rotation in OneUptime.
    examples: ["checkout-primary", "payments-primary"]

entities:
  - type: acme.owner
    brief: Organizational ownership metadata attached to a telemetry-producing resource.
    stability: stable
    requirement_level: recommended
    identity:
      - ref: acme.owner.team
    description:
      - ref: acme.owner.org
        requirement_level: recommended
      - ref: acme.owner.cost_center
        requirement_level: recommended
      - ref: acme.owner.tier
        requirement_level: recommended
      - ref: acme.owner.oncall_schedule
        requirement_level: opt_in
```

Add a short Rego policy (`policies/org_namespace.rego`) so Weaver also rejects any local attribute defined outside `acme.*`:

```rego
package after_resolution

import rego.v1

# Every attribute defined locally in Acme's registry must live under the `acme.` namespace
# so it can never collide with OpenTelemetry Semantic Conventions (service.*, k8s.*, otel.*, etc.).
deny contains finding if {
    some attr in input.registry.attributes
    not startswith(attr.key, "acme.")

    finding := {
        "id": "acme_namespace_required",
        "context": {
            "attribute_key": attr.key,
        },
        "message": sprintf(
            "Custom attribute '%s' must be prefixed with 'acme.' to avoid collisions with OpenTelemetry Semantic Conventions.",
            [attr.key],
        ),
        "level": "violation",
    }
}
```

Run `weaver registry check` in CI with both the official [`opentelemetry-weaver-packages` naming policies](https://github.com/open-telemetry/opentelemetry-weaver-packages/blob/main/policies/check/naming_conventions/attribute_name_collisions.rego) and your local `policies/` directory:

```bash
#!/usr/bin/env bash
set -euo pipefail

weaver registry check \
  -r ./acme-registry \
  -p "https://github.com/open-telemetry/opentelemetry-weaver-packages@main[policies/check/naming_conventions]" \
  -p ./policies \
  --v2
```

When tested live against `weaver 0.29.0`, the clean `acme-registry` exits `0` with `No after_resolution policy violation`. If a PR attempts to add scalar `acme.owner` alongside `acme.owner.team` or places `service.team` inside the official `service.*` namespace, Weaver fails CI immediately with exit code `1` (excerpt):

```text
Violation: naming_convention_attribute_namespace_collision
  - Message   : Attribute 'acme.owner' name is used as a namespace in the following attribute 'acme.owner.team'.
  - Level     : violation
  - Context   :
    - attribute_key : acme.owner
    - colliding_attribute_key : acme.owner.team

Violation: acme_namespace_required
  - Message   : Custom attribute 'service.team' must be prefixed with 'acme.' to avoid collisions with OpenTelemetry Semantic Conventions.
  - Level     : violation
  - Context   :
    - attribute_key : service.team
```

### Layer 2: Lightweight Python CI Linter for Kubernetes and Collector Configs

Weaver guards your schema repository, but application teams still edit `Deployment` YAML and Collector configs every day. Save this linter as `scripts/lint_otel_ownership.py` (requires `pyyaml`) and run it on pull requests:

```python
#!/usr/bin/env python3
"""Lint OpenTelemetry Resource Attributes across K8s manifests, Collector configs, and env strings.

Checks:
1. Lowercase dot-delimited snake_case format (OTel naming spec and Weaver names.rego).
2. Mandatory namespace prefix (no bare single-segment keys like 'team' or 'owner').
3. No unauthorized keys inside reserved OpenTelemetry Semantic Conventions (v1.45.0) namespaces.
4. Custom attributes must use the organization namespace prefix (default: 'acme.').
5. No scalar-vs-namespace prefix collisions ('acme.owner' + 'acme.owner.team')
   and no codegen constant collisions ('acme.owner.team_name' + 'acme.owner.team.name').
"""

from __future__ import annotations

import argparse
import pathlib
import re
import sys
from typing import Iterable

import yaml

# Matches official opentelemetry-weaver-packages naming_conventions/names.rego
VALID_NAME_RE = re.compile(r"^[a-z][a-z0-9]*([._][a-z0-9]+)*$")

# All 93 top-level namespaces in open-telemetry/semantic-conventions@v1.45.0
# (79 active + 14 deprecated/moved roots), including strictly reserved 'otel'.
RESERVED_OTEL_NAMESPACES = frozenset({
    "android", "app", "artifact", "aspnetcore", "aws", "az", "azure",
    "browser", "cassandra", "cicd", "client", "cloud", "cloudevents",
    "cloudfoundry", "code", "container", "cpu", "cpython", "db", "deployment",
    "destination", "device", "disk", "dns", "dotnet", "elasticsearch",
    "enduser", "error", "event", "exception", "faas", "feature_flag", "file",
    "gcp", "gen_ai", "geo", "go", "graphql", "heroku", "host", "http", "hw",
    "ios", "jsonrpc", "jvm", "k8s", "kafka", "linux", "log", "mainframe",
    "mcp", "message", "messaging", "net", "network", "nfs", "nodejs", "oci",
    "onc_rpc", "openai", "openshift", "opentracing", "oracle", "oracle_cloud",
    "os", "otel", "peer", "pool", "pprof", "process", "profile", "rabbitmq",
    "rocketmq", "rpc", "security_rule", "server", "service", "session",
    "signalr", "source", "state", "system", "telemetry", "test", "thread",
    "tls", "url", "user", "user_agent", "v8js", "vcs", "webengine", "zos",
})

# Official OTel attributes commonly configured on Resources (semconv v1.45.0).
ALLOWED_STANDARD_ATTRS = frozenset({
    "service.name",
    "service.namespace",
    "service.version",
    "service.instance.id",
    "service.criticality",
    "service.instance.cost_center.id",
    "service.instance.cost_center.name",
    "deployment.environment.name",
    "cloud.provider",
    "cloud.account.id",
    "cloud.region",
    "cloud.availability_zone",
    "cloud.platform",
    "k8s.cluster.name",
    "k8s.cluster.uid",
    "k8s.namespace.name",
    "k8s.deployment.name",
    "k8s.pod.name",
    "k8s.pod.uid",
})

# Template and vendor-owned prefixes explicitly permitted alongside your org prefix.
ALLOWED_TEMPLATE_PREFIXES = (
    "k8s.pod.label.",
    "k8s.namespace.label.",
    "k8s.deployment.label.",
    "k8s.node.label.",
    "oneuptime.label.",
)

OTTL_RESOURCE_CTX_SET_RE = re.compile(r'set\(\s*(?:resource\.)?attributes\["([^"]+)"\]')
OTTL_EXPLICIT_RESOURCE_SET_RE = re.compile(r'set\(\s*resource\.attributes\["([^"]+)"\]')


def parse_otel_resource_attributes(raw: str) -> list[str]:
    keys: list[str] = []
    for entry in raw.split(","):
        entry = entry.strip()
        if not entry or "=" not in entry:
            continue
        key, _ = entry.split("=", 1)
        keys.append(key.strip())
    return keys


def extract_keys_from_doc(doc: object, source: str) -> list[tuple[str, str]]:
    found: list[tuple[str, str]] = []
    if not isinstance(doc, dict):
        return found

    # 1. Kubernetes Pod and Workload templates (env vars + resource.opentelemetry.io annotations)
    pod_templates: list[dict] = [doc]
    spec = doc.get("spec")
    if isinstance(spec, dict):
        tmpl = spec.get("template")
        if isinstance(tmpl, dict):
            pod_templates.append(tmpl)
        job_tmpl = spec.get("jobTemplate")
        if isinstance(job_tmpl, dict) and isinstance(job_tmpl.get("spec"), dict):
            jt_tmpl = job_tmpl["spec"].get("template")
            if isinstance(jt_tmpl, dict):
                pod_templates.append(jt_tmpl)

    seen_meta_ids: set[int] = set()
    seen_spec_ids: set[int] = set()
    for holder in pod_templates:
        meta = holder.get("metadata")
        if isinstance(meta, dict) and id(meta) not in seen_meta_ids:
            seen_meta_ids.add(id(meta))
            annotations = meta.get("annotations") or {}
            if isinstance(annotations, dict):
                for ann_k in annotations:
                    if isinstance(ann_k, str) and ann_k.startswith("resource.opentelemetry.io/"):
                        found.append(
                            (ann_k.removeprefix("resource.opentelemetry.io/"), f"{source} (annotation)")
                        )
        h_spec = holder.get("spec")
        if isinstance(h_spec, dict) and id(h_spec) not in seen_spec_ids:
            seen_spec_ids.add(id(h_spec))
            for container_list_key in ("containers", "initContainers"):
                containers = h_spec.get(container_list_key)
                if isinstance(containers, list):
                    for c in containers:
                        if not isinstance(c, dict):
                            continue
                        for env in c.get("env") or []:
                            if isinstance(env, dict) and env.get("name") == "OTEL_RESOURCE_ATTRIBUTES":
                                val = env.get("value")
                                if isinstance(val, str):
                                    for k in parse_otel_resource_attributes(val):
                                        found.append((k, f"{source} (OTEL_RESOURCE_ATTRIBUTES)"))

    # 2. OpenTelemetry Collector processor configs
    processors = doc.get("processors")
    if isinstance(processors, dict):
        for proc_name, proc_cfg in processors.items():
            if not isinstance(proc_cfg, dict):
                continue
            extract = proc_cfg.get("extract")
            if isinstance(extract, dict):
                for rule_key in ("labels", "annotations"):
                    for rule in extract.get(rule_key) or []:
                        if isinstance(rule, dict) and isinstance(rule.get("tag_name"), str):
                            found.append((rule["tag_name"], f"{source} ({proc_name}.extract.{rule_key})"))
            for attr in proc_cfg.get("attributes") or []:
                if (
                    isinstance(attr, dict)
                    and attr.get("action") != "delete"
                    and isinstance(attr.get("key"), str)
                ):
                    found.append((attr["key"], f"{source} ({proc_name}.attributes)"))
            for stmt_group_key in ("trace_statements", "metric_statements", "log_statements"):
                for item in proc_cfg.get(stmt_group_key) or []:
                    if isinstance(item, dict):
                        ctx = item.get("context")
                        stmts = item.get("statements") or []
                        regex = OTTL_RESOURCE_CTX_SET_RE if ctx == "resource" else OTTL_EXPLICIT_RESOURCE_SET_RE
                    else:
                        stmts = [item]
                        regex = OTTL_EXPLICIT_RESOURCE_SET_RE
                    for s in stmts:
                        if isinstance(s, str):
                            for match in regex.finditer(s):
                                found.append((match.group(1), f"{source} ({proc_name}.{stmt_group_key})"))

    return found


def lint_keys(entries: Iterable[tuple[str, str]], org_prefix: str) -> list[str]:
    violations: list[str] = []
    seen_keys: dict[str, str] = {}

    for key, loc in entries:
        seen_keys.setdefault(key, loc)

        if key.startswith(ALLOWED_TEMPLATE_PREFIXES):
            continue

        if not VALID_NAME_RE.match(key):
            violations.append(
                f"[FORMAT] {loc}: '{key}' must be lowercase snake_case segments separated by '.'"
            )
            continue

        if "." not in key:
            violations.append(
                f"[NO_NAMESPACE] {loc}: '{key}' has no namespace; prefix with '{org_prefix}'"
            )
            continue

        root = key.split(".", 1)[0]
        if root == "otel":
            violations.append(
                f"[RESERVED_OTEL] {loc}: '{key}' uses the strictly reserved 'otel.*' namespace"
            )
        elif root in RESERVED_OTEL_NAMESPACES:
            if key not in ALLOWED_STANDARD_ATTRS:
                violations.append(
                    f"[OTEL_NAMESPACE_COLLISION] {loc}: '{key}' invades official OTel namespace '{root}.*'; "
                    f"move custom attributes under '{org_prefix}'"
                )
        elif not key.startswith(org_prefix):
            violations.append(
                f"[MISSING_ORG_PREFIX] {loc}: '{key}' is not in an OTel standard namespace and must start with '{org_prefix}'"
            )

    sorted_keys = sorted(seen_keys)
    for key in sorted_keys:
        if key.startswith(ALLOWED_TEMPLATE_PREFIXES):
            continue
        prefix = key + "."
        for other in sorted_keys:
            if other != key and other.startswith(prefix):
                violations.append(
                    f"[PREFIX_COLLISION] '{key}' ({seen_keys[key]}) is a scalar attribute AND a namespace prefix of "
                    f"'{other}' ({seen_keys[other]})"
                )

    const_map: dict[str, list[str]] = {}
    for key in sorted_keys:
        if key.startswith(ALLOWED_TEMPLATE_PREFIXES):
            continue
        const_map.setdefault(key.replace(".", "_"), []).append(key)
    for const_name, keys in const_map.items():
        if len(keys) > 1:
            violations.append(
                f"[CONSTANT_COLLISION] {keys} all map to the same generated constant '{const_name}'"
            )

    return violations


def main() -> int:
    parser = argparse.ArgumentParser(description="Lint OpenTelemetry ownership resource attributes.")
    parser.add_argument("paths", nargs="*", help="YAML files (K8s manifests or OTel Collector configs)")
    parser.add_argument("--org-prefix", default="acme.", help="Required org namespace prefix (default: acme.)")
    parser.add_argument("--env", dest="env_raw", default="", help="Raw OTEL_RESOURCE_ATTRIBUTES string to lint")
    args = parser.parse_args()

    org_prefix = args.org_prefix if args.org_prefix.endswith(".") else args.org_prefix + "."
    entries: list[tuple[str, str]] = []

    if args.env_raw:
        for k in parse_otel_resource_attributes(args.env_raw):
            entries.append((k, "--env"))

    for raw_path in args.paths:
        p = pathlib.Path(raw_path)
        if not p.is_file():
            print(f"ERROR: file not found: {p}", file=sys.stderr)
            return 2
        try:
            docs = list(yaml.safe_load_all(p.read_text(encoding="utf-8")))
        except yaml.YAMLError as exc:
            print(f"ERROR: failed to parse YAML in {p}: {exc}", file=sys.stderr)
            return 2
        for doc in docs:
            entries.extend(extract_keys_from_doc(doc, str(p)))

    violations = lint_keys(entries, org_prefix=org_prefix)
    if violations:
        print(f"FAIL: found {len(violations)} OpenTelemetry resource attribute violation(s):")
        for v in violations:
            print(f"  - {v}")
        return 1

    print(f"PASS: checked {len(entries)} resource attribute reference(s); zero violations.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Running the linter against a manifest containing `service.team`, bare `owner`, `otel.team`, camelCase `acme.ownerTeam`, unprefixed `team.name`, scalar `acme.owner` alongside `acme.owner.team`, and colliding `acme.owner.team_name` / `acme.owner.team.name` catches all 10 violations in one pass:

```text
FAIL: found 10 OpenTelemetry resource attribute violation(s):
  - [OTEL_NAMESPACE_COLLISION] bad-deployment.yaml (OTEL_RESOURCE_ATTRIBUTES): 'service.team' invades official OTel namespace 'service.*'; move custom attributes under 'acme.'
  - [NO_NAMESPACE] bad-deployment.yaml (OTEL_RESOURCE_ATTRIBUTES): 'owner' has no namespace; prefix with 'acme.'
  - [RESERVED_OTEL] bad-deployment.yaml (OTEL_RESOURCE_ATTRIBUTES): 'otel.team' uses the strictly reserved 'otel.*' namespace
  - [FORMAT] bad-deployment.yaml (OTEL_RESOURCE_ATTRIBUTES): 'acme.ownerTeam' must be lowercase snake_case segments separated by '.'
  - [MISSING_ORG_PREFIX] bad-deployment.yaml (OTEL_RESOURCE_ATTRIBUTES): 'team.name' is not in an OTel standard namespace and must start with 'acme.'
  - [PREFIX_COLLISION] 'acme.owner' (bad-deployment.yaml (annotation)) is a scalar attribute AND a namespace prefix of 'acme.owner.team' (bad-deployment.yaml (annotation))
  - [PREFIX_COLLISION] 'acme.owner' (bad-deployment.yaml (annotation)) is a scalar attribute AND a namespace prefix of 'acme.owner.team.name' (bad-deployment.yaml (annotation))
  - [PREFIX_COLLISION] 'acme.owner' (bad-deployment.yaml (annotation)) is a scalar attribute AND a namespace prefix of 'acme.owner.team_name' (bad-deployment.yaml (annotation))
  - [PREFIX_COLLISION] 'acme.owner.team' (bad-deployment.yaml (annotation)) is a scalar attribute AND a namespace prefix of 'acme.owner.team.name' (bad-deployment.yaml (annotation))
  - [CONSTANT_COLLISION] ['acme.owner.team.name', 'acme.owner.team_name'] all map to the same generated constant 'acme_owner_team_name'
```

And against a compliant manifest setting `acme.owner.team`, `acme.owner.org`, `acme.owner.cost_center`, `acme.owner.tier`, `service.namespace`, `service.criticality`, and `deployment.environment.name`:

```text
PASS: checked 7 resource attribute reference(s); zero violations.
```

---

## Routing Telemetry and Incidents by Team Ownership in OneUptime

Once your Collector normalizes every workload onto `acme.owner.*`, exporting to [OneUptime over OTLP](https://oneuptime.com/docs/en/telemetry/open-telemetry) turns those Resource Attributes into automated service catalog ownership and alert routing without leaking vendor-specific keys into application code.

Configure the [`otlp_http` exporter](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md) (note that `otlp_http` replaced the deprecated `otlphttp` component alias in recent Collector releases) pointing at `https://oneuptime.com/otlp` with your project ingestion key in `x-oneuptime-token`:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
  # Insert k8sattributes and transform/migrate_ownership blocks shown above
  batch:
    send_batch_size: 1024
    timeout: 5s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    encoding: proto
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, transform/migrate_ownership, batch]
      exporters: [otlp_http/oneuptime]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, transform/migrate_ownership, batch]
      exporters: [otlp_http/oneuptime]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, transform/migrate_ownership, batch]
      exporters: [otlp_http/oneuptime]
```

Two details work together cleanly once telemetry lands in OneUptime:

1. **Preserve vendor-neutral `acme.owner.*` on every signal**: OneUptime preserves custom Resource Attributes on ingested traces, metrics, and logs so engineers can filter and group across Logs, Traces, and Metrics Explorers by `acme.owner.team`, `acme.owner.org`, `acme.owner.cost_center`, or `acme.owner.tier` (if you want an automated smoke test, see [Verify Backend Support for Custom OpenTelemetry Resource Attributes](https://oneuptime.com/blog/post/2026-11-24-how-to-verify-that-a-telemetry-backend-preserves-custom-opentelemetry-resource-attributes/view)).
2. **Project `acme.owner.team` to `oneuptime.label.team` at the Collector edge**: Per the [OneUptime Services documentation](https://oneuptime.com/docs/en/telemetry/services), any resource attribute matching `oneuptime.label.<name>` automatically attaches the label `<name>:<value>` to the discovered service (so `oneuptime.label.team=checkout-core` attaches `team:checkout-core`). Notice that `oneuptime.label.*` follows the exact same vendor-namespacing rule from the OpenTelemetry Naming spec. Pair those auto-attached labels with [OneUptime Label and Owner Rules](https://oneuptime.com/docs/en/configuration/label-and-owner-rules) so newly discovered services matching `team:checkout-core` automatically inherit the Checkout Core owner team, and alerts or incidents on those services route cleanly to the right team and on-call policy.

---

## End-to-End Verification Checklist

Before declaring your ownership naming rollout complete, verify all four checkpoints:

1. **Schema check passes**: Run `weaver registry check` against `acme-registry/` with both the upstream `naming_conventions` policies and `policies/org_namespace.rego`, and confirm exit code `0`.
2. **CI linter blocks regressions**: Run `python3 scripts/lint_otel_ownership.py` across all Kubernetes manifests and Collector YAML files in your repository and verify zero violations.
3. **Collector transform preserves canonical keys and removes collisions**: Send a synthetic span with legacy `service.team=payments-ledger` and a second span with colliding scalar `acme.owner=checkout-core` through the Collector, and confirm the exported resource contains `acme.owner.team` (and `oneuptime.label.team`) with zero `acme.owner` scalar key.
4. **Live backend verification**: Open **Services** and **Traces** in OneUptime, verify `checkout-api` displays the `team:checkout-core` label, confirm `acme.owner.team`, `acme.owner.org`, `acme.owner.cost_center`, and `acme.owner.tier` appear on spans and logs, and confirm your Owner Rule assigned the expected team.

---

## Summary

- **Never put custom ownership keys inside `service.*`, `deployment.*`, `k8s.*`, or `otel.*`**. OpenTelemetry Semantic Conventions `v1.45.0` already claims 79 active top-level namespaces, including `service.criticality`, `service.instance.cost_center.id`, and `service.instance.cost_center.name`, and `service.owner.*` is actively proposed in `semantic-conventions#3101`.
- **Keep service identity and team ownership separate**. Leave `service.namespace` for logical service grouping and put ownership under a dedicated company namespace (`acme.owner.*` internally, or reverse-DNS `com.acme.owner.*` across company boundaries).
- **Avoid scalar-vs-namespace and constant-name collisions**. Always name the leaf property (`acme.owner.team`, never bare `acme.owner`) and never define both `acme.owner.team_name` and `acme.owner.team.name`.
- **Normalize at the Collector and enforce in CI**. Map Kubernetes Pod and Namespace labels to `acme.owner.*` in `k8sattributes`, migrate legacy `service.team` keys with a zero-downtime 3-phase `transform` rollout, project `oneuptime.label.team` for automated OneUptime Owner Rules, and gate pull requests with OpenTelemetry Weaver plus a manifest linter.
