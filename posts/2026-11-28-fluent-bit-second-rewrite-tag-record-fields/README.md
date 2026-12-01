# How to Apply a Second Fluent Bit Rewrite-Tag Rule Using Record Fields Instead of a Tag as a Key

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Logging, Observability

Description: Build two-stage Fluent Bit rewrite_tag routing by matching the current tag at the filter boundary and evaluating real record fields inside each rule.

The first rewrite succeeds, but a second rule never fires. A common cause is treating the new routing tag as though it were a key inside the log record. Fluent Bit carries the tag separately from the record's JSON fields.

Use the filter's `match` setting to select a routing stage. Use the rule's first operand to select an actual string field in the record.

## Keep three different concepts separate

The [Rewrite Tag reference](https://docs.fluentbit.io/manual/data-pipeline/filters/rewrite-tag) defines a rule as `KEY REGEX NEW_TAG KEEP`.

| Position | Example | Meaning |
|---|---|---|
| Filter `match` | `classified.checkout` | Select records currently carrying this tag |
| Rule `KEY` | `$level` | Read the record's string field named `level` |
| Rule `NEW_TAG` | `errors.$TAG` | Build an emitted tag using the current tag |

The documented `$TAG` interpolation belongs in the new-tag expression. Putting `$TAG` in the record-key position does not provide the same tag-matching operation as `match`.

A rule operand such as `$classified.checkout` also does not mean “records with that tag.” It asks for record data. If no such key exists, it cannot satisfy your intended condition.

## Give each stage a real record predicate

Consider an input record with `service: checkout` and `level: ERROR`. The first stage classifies the service. The second stage routes errors from that classified stream.

Save this as `fluent-bit.yaml`:

```yaml
service:
  flush: 1

pipeline:
  inputs:
    - name: dummy
      tag: raw.app
      samples: 1
      dummy: '{"service":"checkout","level":"ERROR","event_id":"second-stage-001"}'

  filters:
    - name: rewrite_tag
      match: 'raw.*'
      rule: $service ^checkout$ classified.checkout false
      emitter_name: service_router

    - name: rewrite_tag
      match: classified.checkout
      rule: $level ^ERROR$ errors.$TAG false
      emitter_name: error_router

  outputs:
    - name: stdout
      match: '*'
```

The [Dummy input](https://docs.fluentbit.io/manual/data-pipeline/inputs/dummy) creates one structured record. Both predicates select fields that actually exist and contain strings. The second emitted tag should be `errors.classified.checkout`.

The original record is discarded after each successful rewrite because both rules use `false` for `KEEP`. Each emitter has a distinct name, making the stages easier to identify during inspection.

## Account for re-entry into the filter chain

A record emitted by a `rewrite_tag` filter starts again at the beginning of the pipeline. It does not simply continue on the next line of your configuration with its tag changed in place.

The expected transitions are:

| Current tag | Matching stage | Result |
|---|---|---|
| `raw.app` | Service classifier | Emit `classified.checkout` |
| `classified.checkout` | Error router | Emit `errors.classified.checkout` |
| `errors.classified.checkout` | Neither rewrite stage | Continue to output |

The tag prefixes make this sequence terminate. A catch-all rewrite stage could accept its own output and introduce repeated processing. This example uses filter-chain placement; input-processor placement has different continuation behavior documented in the Rewrite Tag reference.

## Test the second predicate independently

Run the configuration in the foreground:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

After the sample flushes, stop Fluent Bit with Ctrl-C. The default [stdout output](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output) displays the record tag, which is useful for distinguishing the final route from an intermediate one.

Repeat the fixture with these changes:

- Change `level` to `INFO`: the record should finish under `classified.checkout`.
- Remove `level`: the service stage still matches, but the error stage has no matching string value.
- Change `service` to `catalog`: neither rewrite should apply, leaving `raw.app`.

If every fixture stops at `classified.checkout`, inspect the second filter's match pattern and the actual type and value of `level`. If `level` is buried inside an unparsed JSON string, parse it before the rewriting stages or select a real nested string field using the documented record-accessor syntax.

Keep the lab's catch-all output while diagnosing routes. Before production, map final, intermediate, and unmatched tags to their intended destinations. The [routing documentation](https://docs.fluentbit.io/manual/data-pipeline/router) explains that a tag with no matching output has no delivery route. A correct second rewrite therefore needs both a working predicate and an output that accepts its resulting tag.
