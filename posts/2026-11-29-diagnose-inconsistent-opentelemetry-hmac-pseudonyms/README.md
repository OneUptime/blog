# How to Diagnose Inconsistent HMAC Log Pseudonyms Across OpenTelemetry Collectors

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Compare HMAC algorithms, key versions, exact input bytes, and pipeline order to explain why identical-looking identifiers produce different log pseudonyms.

If two Collectors turn the same user identifier into different pseudonyms, start by comparing the inputs to HMAC. The algorithm is deterministic for the same key and message bytes. Differences usually come from configuration, encoding, normalization, or a second redaction pass.

This guide uses Collector Contrib v0.166.0. Its redaction processor supports `hmac-sha256` and `hmac-sha512`, and the [configuration validation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/config.go) requires keys of at least 32 and 64 bytes respectively.

## Establish one exact field

Begin with a string attribute named `user.id` and a synthetic value such as `customer-123`:

```yaml
processors:
  redaction/pseudonymize:
    allow_all_keys: true
    blocked_key_patterns: ['^user\.id$']
    hash_function: hmac-sha256
    hmac_key: '${env:REDACTION_HMAC_KEY}'
    summary: silent
```

Do not configure `masking_string` alongside a hash function. The processor rejects that combination. Keep the key in your secret delivery mechanism rather than in the committed configuration.

For this string-valued key rule, the processor hashes the whole attribute. Its [implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go) returns a lowercase hexadecimal digest. With a value regex instead, only the matched substring is hashed; surrounding text can remain.

## Verify one Collector independently

Run a local test with a disposable key and capture the exported `user.id`. Calculate the expected value using Python's [HMAC module](https://docs.python.org/3/library/hmac.html):

```python
import hashlib
import hmac
import os

key = os.environ["REDACTION_HMAC_KEY"].encode("utf-8")
message = "customer-123".encode("utf-8")
expected = hmac.new(key, message, hashlib.sha256).hexdigest()
print(expected)  # Use a disposable test key and synthetic identifier.
```

Use the same test environment value for the Collector and this script. Do not print or paste a production key while debugging. An independently computed match confirms the algorithm, input, and digest encoding for this fixture.

## Compare the two deployments

Check these items in order:

| Item | Typical mismatch |
| --- | --- |
| Algorithm | SHA-256 on one instance, SHA-512 on another |
| Secret version | One pod still has the old key |
| Key representation | Literal hexadecimal text versus decoded bytes |
| Input representation | `customer-123` versus a value with trailing whitespace |
| Match boundary | Whole attribute versus a substring match |
| Pipeline path | Identifier hashed once versus twice |

An environment substitution supplies the configured string to this processor. A value that looks like base64 or hex is not automatically decoded by the HMAC implementation. Decide on one representation and distribute it consistently.

For environment-injected keys, updating a secret store does not necessarily update the running process. Verify how your deployment loads changes and whether a rollout or restart is required. Compare secret version identifiers and deployment revisions without exposing the secret contents.

## Check preprocessing and repeated hashing

Place the same synthetic identifier at the entry point of each route. Compare the value immediately before pseudonymization in an isolated test. A trim, case conversion, JSON serialization, or numeric conversion can change the bytes even when dashboards display similar text.

Do not normalize real identifiers casually. Case or whitespace may be meaningful to the application. Define a canonical input format only when the identifier's semantics permit it, and keep that rule the same across producers.

Also check agent-to-gateway paths. If both stages select `user.id` by key, the second stage hashes the first digest. Its result will differ from a route that hashes only once. Use a clearly named pseudonym field and a pipeline contract that identifies which stage owns the transformation.

## Plan rotation as a correlation change

A new key intentionally produces new pseudonyms. During a rolling deployment, old and new instances can split one logical user into two groups. Coordinate the rollout and attach a non-secret key-version label if your query model needs to distinguish the periods.

Repeat the canary on every instance after rotation. Confirm that all instances using the same policy version agree, while a deliberately different test key produces a different result. Keep pseudonyms access-controlled: stable correlation is useful, but hashing does not turn the surrounding log record into anonymous data or remove secrets stored in other fields.
