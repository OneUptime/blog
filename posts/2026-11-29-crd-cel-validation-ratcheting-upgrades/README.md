# Why Existing Custom Resources Fail New CEL Rules—and How CRD Validation Ratcheting Changes Upgrades

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CRD, Validation, CEL

Description: Understand how CRD validation ratcheting treats existing invalid values, why CEL rule scope and oldSelf matter, and how to test stricter schemas before upgrading.

A custom resource was valid when it was created. After you tighten its CRD schema, changing an unrelated field starts failing admission. The old resource has not disappeared: the proposed update is being checked against today's rules.

Validation ratcheting makes some of these upgrades easier. It can tolerate an unchanged value that violates a new constraint while continuing to reject newly introduced invalid values. It does not exempt the entire object from validation, repair stored data, or make every schema change compatible.

This guide targets Kubernetes **1.37**. CRD validation ratcheting has been stable and enabled by default since 1.33. The [official CRD documentation](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#validation-ratcheting) describes both its behavior and the constraints that remain outside it.

## Separate a stored object from a proposed update

Suppose an older schema allowed `spec.mode: legacy`. The new schema accepts only `safe` and `fast`.

Installing the stricter CRD does not walk through existing resources and rewrite their values. A later update or patch presents a new object for validation. A small merge patch is therefore not a request to validate only the JSON fields written in that patch.

Ratcheting compares the relevant old and new values. The location of a CEL rule determines what `self` means, and therefore the scope of that comparison.

## Put a field-only constraint on that field

Here is a schema fragment for `openAPIV3Schema.properties.spec`. Assume both fields already existed with these types and requirements; the upgrade adds the CEL rule under `mode`:

```yaml
type: object
required: [mode, replicas]
properties:
  mode:
    type: string
    maxLength: 16
    x-kubernetes-validations:
      - rule: "self in ['safe', 'fast']"
        message: "mode must be safe or fast"
  replicas:
    type: integer
    minimum: 1
    maximum: 100
```

This is a fragment to merge into the existing CRD, not a standalone Kubernetes object. The rule's `self` is the mode string. For an existing object with `mode: legacy`, changing `replicas` does not change that string.

With this schema, the expected behavior is:

| Operation | Result | Reason |
| --- | --- | --- |
| Create with `mode: legacy` | Rejected | There is no old value to preserve |
| Keep `legacy`, change replicas from 1 to 2 | Accepted by the CEL rule | The invalid mode is unchanged |
| Change `legacy` to another invalid value | Rejected | The invalid value changed |
| Change `legacy` to `safe` | Accepted | The proposed mode satisfies the rule |
| Change `safe` back to `legacy` | Rejected | A valid value cannot become invalid |

“Accepted” here describes this constraint. Required fields, other schema rules, admission policies, webhooks, and permissions still apply.

## A parent rule has a larger comparison scope

Now remove the rule from `mode` and put this rule on the `spec` object instead, leaving its properties unchanged:

```yaml
x-kubernetes-validations:
  - rule: "self.mode in ['safe', 'fast']"
    message: "mode must be safe or fast"
```

The expression still examines mode, but `self` is now the entire spec. Changing replicas changes the value at that rule's scope. If mode remains `legacy`, the rule fails and equality-based ratcheting does not excuse it.

An unchanged spec may be tolerated by this rule during an otherwise unrelated object update. That does not establish that the whole update is accepted: validate the actual request path and every other constraint involved. The [pinned CEL validator](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/schema/cel/validation.go) uses correlation and equality at the rule's node, or an available correlatable ancestor.

Place independent constraints at the narrowest meaningful schema node. Keep a rule on the parent when it expresses a real relationship between fields, and test the larger scope deliberately.

## Rules using oldSelf need their own compatibility policy

A CEL rule that refers to `oldSelf` is a transition rule. **Transition-rule failures are not automatically ratcheted**, even if the old and new values are equal. Adding an invariant to an existing transition expression can therefore block old objects that previously updated successfully.

Ordinary transition rules also skip evaluation when no old value is available, such as creation or introducing a previously absent field. They are not a substitute for create-time validation.

If you want to make grandfathering explicit, `optionalOldSelf: true` changes `oldSelf` to a CEL optional value and allows evaluation when no previous value exists. For example, this replacement schema for `mode` accepts the new modes or an unchanged existing mode:

```yaml
type: string
maxLength: 16
x-kubernetes-validations:
  - rule: >-
      self in ['safe', 'fast'] ||
      (oldSelf.hasValue() && self == oldSelf.value())
    optionalOldSelf: true
    message: "choose safe or fast, or retain the existing mode"
```

On creation, the optional old value is empty, so `legacy` is rejected. An unchanged existing `legacy` value passes the expression explicitly. Replacing it with another invalid value fails. Once changed to `safe`, it cannot return to `legacy`.

For this simple policy, the field-level rule without `oldSelf` is enough when automatic ratcheting applies. Use the explicit form when you need to own and test the compatibility logic. It does not automatically bypass other constraints on the field. See the [optionalOldSelf documentation](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#field-optional-oldself).

## Check correlation and schema exceptions

Old and new values must be meaningfully comparable. Items in a list with `x-kubernetes-list-type: map` can be correlated by their declared keys. Do not assume the same behavior for positional items in atomic or set lists. An unchanged correlatable ancestor can matter for automatic ratcheting, but it does not give every item an independently usable `oldSelf`.

The [transition-rule restrictions](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#transition-rules) also limit where rules referencing `oldSelf` can be declared. Changing list topology or map keys during an upgrade is itself outside automatic ratcheting; it is not a shortcut for making old data comparable.

Other documented exceptions include new `required` constraints; validations within `allOf`, `oneOf`, `anyOf`, or `not`; changes to property names; removing a previously specified `additionalProperties` validation; and Kubernetes' built-in metadata validation. Do not generalize a successful CEL field test into a promise that an entire schema upgrade is compatible.

Defaulting, conversion, and mutating admission can also affect the proposed object. Compare the values the API server evaluates, not just the source manifest in Git.

## Test old objects before changing the production CRD

In a disposable cluster using your target Kubernetes version, install the old CRD and create representative old resources **before** installing the new schema. Creating those invalid examples only after the upgrade tests rejection of new objects, not compatibility with stored ones.

For a resource named `Widget` in the group `ratcheting.example.com`, inspect the live object and try a server-side dry-run of an unrelated spec update:

```bash
kubectl get widget.ratcheting.example.com sample -n default -o yaml
kubectl patch widget.ratcheting.example.com sample -n default \
  --type=merge --patch '{"spec":{"replicas":2}}' \
  --dry-run=server -o yaml
```

Use the actual group, resource, namespace, and name from your CRD. Test unchanged invalid data, changed invalid data, a repair to valid data, and an attempted regression. Include omitted fields, defaults, list entries, served-version conversion, and the controller's real update or status-subresource requests where applicable.

The examples here were checked with Kubernetes 1.37's native CEL validator using explicit old/new objects and ratcheting correlation. Those checks do not exercise a running API server, conversion webhook, or admission chain. Use server-side tests to verify those deployment behaviors before rollout.

Finally, plan how to repair grandfathered values. Ratcheting keeps compatible operations possible during that transition; it does not make the legacy values valid under the new policy.
