# How to Test Resource Attribute Types When Moving Configuration from Code to Environment Variables

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, Python

Description: Compare resource values and types before moving configuration into environment variables, and preserve numeric and Boolean attributes when their types matter.

Moving a resource attribute from application code to a deployment manifest can preserve its printed value while changing its type. An integer `8` becomes the string `"8"`; a Boolean `false` becomes the string `"false"`. A dashboard that renders both similarly can hide that change until a filter or transformation stops matching.

`OTEL_RESOURCE_ATTRIBUTES` treats every value as a string. It does not infer numbers, booleans, or arrays from their spelling. This is the specified behavior, not an SDK parsing defect. [Resource environment-variable specification](https://opentelemetry.io/docs/specs/otel/resource/sdk/#specifying-resource-information-via-an-environment-variable).

## Record the contract before changing configuration

List the attributes being moved, including the expected type. Use custom keys for application-specific concepts; do not change the prescribed type of a standard semantic-convention attribute to suit a deployment template.

| Custom attribute | Existing value | Required type |
| --- | --- | --- |
| `example.worker.count` | `8` | Integer |
| `example.feature.enabled` | `false` | Boolean |
| `example.release.code` | `007` | String |

The release code is deliberately numeric-looking. Converting everything that resembles a number would corrupt this identifier. OpenTelemetry's value model distinguishes strings, integers, booleans, and arrays; identical display text does not establish equivalent typed values. [Common value model](https://opentelemetry.io/docs/specs/otel/common/#anyvalue).

Also record which source currently wins: explicit application attributes, environment detection, or a later resource merge. Otherwise, a successful test might merely show that an old code value still overrides the new configuration.

## Compare the resources before export

In a disposable shell, set the proposed configuration:

```bash
export OTEL_RESOURCE_ATTRIBUTES='example.worker.count=8,example.feature.enabled=false,example.release.code=007'
```

Save the following as `compare_resource_types.py` and run it with the application's Python environment, where `opentelemetry-sdk` is installed:

```python
from opentelemetry.sdk.resources import Resource

expected = {
    "example.worker.count": 8,
    "example.feature.enabled": False,
    "example.release.code": "007",
}

# Explicit attributes represent the old code configuration.
before = Resource.create(expected).attributes
# No explicit attributes: these three keys now come from the environment.
after = Resource.create({}).attributes

changed = []
for key, expected_value in expected.items():
    old = before[key]
    new = after[key]
    assert type(old) is type(expected_value) and old == expected_value
    print(f"{key}: {old!r} ({type(old).__name__}) -> "
          f"{new!r} ({type(new).__name__})")
    if type(new) is not type(old) or new != old:
        changed.append(key)

# This demonstration succeeds when it detects the two expected changes.
assert set(changed) == {"example.worker.count", "example.feature.enabled"}
```

The first two entries should report `int -> str` and `bool -> str`; the release code remains a string. For a deployment gate, replace the final assertion with `assert not changed` after choosing the intended contract.

This example passed with Python SDK 1.39.0. Python's `Resource.create` combines detected resource information with explicit attributes, and the explicit values take precedence. This is why the comparison constructs both variants rather than inspecting the environment alone. [Python resource implementation](https://opentelemetry-python.readthedocs.io/en/latest/_modules/opentelemetry/sdk/resources.html#Resource.create).

Compare exact types as well as values. In Python, booleans are a subtype of integers, so `isinstance(True, int)` is insufficient for distinguishing those contracts. [Python numeric types](https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex).

## Preserve types where consumers require them

If strings are acceptable, make that an intentional contract change and update dependent queries. If the integer and Boolean types must remain, keep a small typed construction step. Deployment values can still live outside the source code:

```bash
export APP_WORKER_COUNT=8
export APP_FEATURE_ENABLED=false
```

The following bootstrap fragment validates those application-owned variables and supplies typed attributes:

```python
import os
from opentelemetry.sdk.resources import Resource

workers = int(os.environ["APP_WORKER_COUNT"])
if not 1 <= workers <= 1024:
    raise ValueError("APP_WORKER_COUNT must be between 1 and 1024")

enabled_text = os.environ["APP_FEATURE_ENABLED"].strip().lower()
if enabled_text not in {"true", "false"}:
    raise ValueError("APP_FEATURE_ENABLED must be true or false")

resource = Resource.create({
    "example.worker.count": workers,
    "example.feature.enabled": enabled_text == "true",
})
assert type(resource.attributes["example.worker.count"]) is int
assert type(resource.attributes["example.feature.enabled"]) is bool
```

The range is an example application policy, not an OpenTelemetry limit. Avoid `bool(os.environ[...])`: a nonempty string such as `"false"` is truthy. [Python truth-value testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing).

Pass `resource` to the application's existing provider configuration. The explicit values override the corresponding environment-detected strings; remove those two duplicate keys from `OTEL_RESOURCE_ATTRIBUTES` once the new path is deployed. Keep unrelated attributes there. Python documents the resource parameter and access to its attributes in its [resource API](https://opentelemetry-python.readthedocs.io/en/latest/sdk/resources.html).

## Check the final telemetry too

Test the real bootstrap path with valid, missing, and malformed configuration. Include `false`, numeric zero where allowed, leading-zero identifiers, and any arrays your contract uses. Putting JSON array text into `OTEL_RESOURCE_ATTRIBUTES` does not make it a typed array.

Finally, generate fresh telemetry and compare its resource at export and in the backend, including types where the backend exposes them. This local check does not test later Collector transformations or backend conversions. Keep the before/after values with the deployment change so a future SDK upgrade can repeat the same contract check.
