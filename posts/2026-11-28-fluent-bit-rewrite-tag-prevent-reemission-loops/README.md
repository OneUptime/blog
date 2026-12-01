# How to Prevent Fluent Bit Rewrite-Tag Rules from Reprocessing Their Own Emitted Records

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Logging, Observability

Description: Prevent Fluent Bit rewrite_tag filter loops with disjoint input and output tag patterns, then verify re-emission and KEEP behavior using a one-record fixture.

A `rewrite_tag` filter can turn one input record into repeated processing if its own emitted tag still matches the filter. The key detail is where the emitted record goes: when used in the filter chain, it starts again at the beginning of the pipeline.

Give each routing stage a distinct tag prefix. A stage should recognize the tags it consumes and emit tags outside that same match pattern.

## Follow the emitted record back to the start

The official [Rewrite Tag documentation](https://docs.fluentbit.io/manual/data-pipeline/filters/rewrite-tag) describes re-emission and the four-part rule format: `KEY REGEX NEW_TAG KEEP`. The rule checks a string field in the record, then emits a copy under the selected tag.

For an audit record, the intended path is:

```mermaid
flowchart LR
    A["Input: raw.app"] --> B["Start of filter chain"]
    B --> C{"Tag matches raw.*?"}
    C -->|Yes| D["Audit rule emits routed.audit"]
    D --> E["Internal emitter"]
    E --> B
    C -->|No| F["Continue to output"]
```

On the second pass, `routed.audit` does not match `raw.*`, so the rewriting stage is skipped. A filter with `match: '*'` would also accept its emitted record. If the payload still satisfies the rule, another rewrite can occur.

This explanation applies to `rewrite_tag` configured under `filters`. The documentation describes different continuation behavior when it is attached as an input processor; do not transfer the filter-chain model blindly to processor configurations.

## Use separate tag namespaces

Save this one-record example as `fluent-bit.yaml`:

```yaml
service:
  flush: 1

pipeline:
  inputs:
    - name: dummy
      tag: raw.app
      samples: 1
      dummy: '{"kind":"audit","event_id":"route-test-001"}'

  filters:
    - name: rewrite_tag
      match: 'raw.*'
      rule: $kind ^audit$ routed.audit false
      emitter_name: audit_router

  outputs:
    - name: stdout
      match: '*'
```

The [Dummy input](https://docs.fluentbit.io/manual/data-pipeline/inputs/dummy) emits one record. The routing rule checks the `kind` field, which is a string in this fixture. Its `false` argument discards the original after a successful rewrite, leaving the newly tagged copy to continue.

`KEEP false` alone does not prevent a loop: it controls the original record, while the emitted copy can still enter the same filter again. The disjoint `raw.*` and `routed.audit` tags provide the important boundary.

Run the fixture:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

Stop the process after the sample flushes. The default [stdout representation](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output) includes the tag, so you can check for one `route-test-001` record under `routed.audit`. A configuration dry run cannot prove that every possible tag transition terminates; inspect the actual one-record behavior too.

## Distinguish an intentional copy from repeated processing

Change the final rule value to `true` in the isolated fixture. The original `raw.app` record should continue as well as the emitted `routed.audit` copy. Because the lab output matches all tags, you should now observe two records for the same event ID.

That is the requested copy behavior. Repeatedly observing the same emitted tag, or watching emission continue after the input has stopped, points to a routing cycle or another source of repeated ingestion.

Change `kind` to `ordinary` for another check. With no matching rewrite rule, the original record should remain under `raw.app`. Your production outputs need an explicit decision for that route; [tag-based routing](https://docs.fluentbit.io/manual/data-pipeline/router) only sends records to outputs whose match patterns select their tags.

## Review every route that can return to this stage

For a larger configuration, list each rewriting stage's input match and possible output tags. Check static tags, capture substitutions, and tags built from record fields. A second stage that emits `raw.something` can reintroduce a cycle even when the first stage's own output looks safe.

Review earlier enrichment filters as well. Re-emitted records may encounter them again if their match patterns cover both tag namespaces. Make transformations safe to repeat or restrict them to the intended stage.

Keep emitter names distinct so their activity is identifiable in metrics. Buffer and storage settings help with downstream pressure, but they do not make a cyclic routing graph terminate. Validate the tag transitions first, then test stalled destinations and buffering separately.
