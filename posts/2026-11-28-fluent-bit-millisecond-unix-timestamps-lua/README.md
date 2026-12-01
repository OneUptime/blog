# How to Convert Millisecond Unix Timestamps into Fluent Bit Event Time with Lua

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Logging, Lua

Description: Convert numeric Unix milliseconds to Fluent Bit event timestamps with a Lua filter, preserving millisecond precision and handling invalid values explicitly.

An application might emit `event_ms: 1795827723456` while Fluent Bit's event timestamp still reflects when the collector received the record. Adding a readable date field does not change that event timestamp. You need to return a replacement timestamp through the Lua filter API.

This guide assumes `event_ms` is a JSON number containing whole Unix milliseconds. It deliberately rejects numeric strings, negative values, and fractional milliseconds. Make the input contract explicit before adding conversion logic.

## Split the value into seconds and nanoseconds

For the example value, integer division produces `1795827723` seconds and a remainder of `456` milliseconds. Multiply that remainder by one million to obtain `456000000` nanoseconds.

Returning one floating-point value such as `1795827723.456` unnecessarily combines the large seconds component with the fraction. Fluent Bit's [Lua filter documentation](https://docs.fluentbit.io/manual/data-pipeline/filters/lua) provides `time_as_table` for timestamps represented as separate `sec` and `nsec` values.

Save this as `event-time.lua`:

```lua
function use_event_time(tag, timestamp, record)
    local ms = record["event_ms"]

    -- Application policy: accept whole milliseconds from 1970 through
    -- 2100-01-01T00:00:00Z. This is not a Fluent Bit platform limit.
    if type(ms) ~= "number"
        or ms ~= ms
        or ms < 0
        or ms > 4102444800000
        or ms ~= math.floor(ms) then
        return 0, timestamp, record
    end

    local seconds = math.floor(ms / 1000)
    local nanoseconds = (ms - seconds * 1000) * 1000000

    return 1, {sec = seconds, nsec = nanoseconds}, record
end
```

The bound is a sample application policy, not a universal acceptable-date range. Narrow it for your service if old dates or far-future clocks indicate corruption. All accepted integer milliseconds fit exactly in the double-precision number representation described by the [Lua 5.1 manual](https://www.lua.org/manual/5.1/manual.html#2.2). The guard also excludes NaN and infinities before doing arithmetic.

Return code `1` tells Fluent Bit to use the returned timestamp and record. Code `2` only replaces the record and keeps the original timestamp, so it would defeat this conversion. Code `0` leaves an invalid record unchanged instead of dropping it.

## Run one controlled record through the callback

Place this `fluent-bit.yaml` beside the Lua file:

```yaml
service:
  flush: 1

pipeline:
  inputs:
    - name: dummy
      tag: milliseconds.lab
      samples: 1
      dummy: '{"event_ms":1795827723456,"message":"checkout completed"}'

  filters:
    - name: lua
      match: milliseconds.lab
      script: event-time.lua
      call: use_event_time
      time_as_table: true
      type_int_key: event_ms
      protected_mode: true

  outputs:
    - name: stdout
      match: milliseconds.lab
      format: json_lines
      json_date_key: parsed_event_time
      json_date_format: iso8601
```

The [Dummy input](https://docs.fluentbit.io/manual/data-pipeline/inputs/dummy) generates the test record once because `samples` is one. It avoids file-position state while you debug the transformation. Run from the directory containing both files so the relative script path resolves consistently across releases:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

Stop the process after the record appears. The [stdout plugin](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output) should print `parsed_event_time` representing `2026-11-28T01:02:03.456Z`; additional trailing fractional zeros are harmless. The original `event_ms` remains available for comparison. `type_int_key` keeps that field encoded as an integer when Lua returns the record.

## Exercise the boundary cases

A callback that works for one contemporary timestamp can still mishandle a second boundary or invalid data. If you have a standalone Lua interpreter, save this as `test-event-time.lua` beside the callback and run `lua test-event-time.lua`:

```lua
dofile("event-time.lua")
local original = {sec = 42, nsec = 7}
local cases = {
    {0, 0, 0},
    {999, 0, 999000000},
    {1000, 1, 0},
    {1001, 1, 1000000},
    {1795827723456, 1795827723, 456000000}
}
for _, case in ipairs(cases) do
    local code, result = use_event_time("test", original,
        {event_ms = case[1]})
    assert(code == 1 and result.sec == case[2]
        and result.nsec == case[3])
end
local code, result = use_event_time("test", original, {})
assert(code == 0 and result == original)
print("timestamp cases passed")
```

Also test strings, booleans, negative values, fractional milliseconds, and values beyond your date policy. A standalone test checks Lua arithmetic and branching; it does not replace the Fluent Bit integration check or a query against your destination.

Keeping invalid records unchanged means they still carry their previous event time. Decide how to identify and investigate those records separately, so a malformed application timestamp does not disappear into an apparently healthy stream. When you introduce the filter into production, query a unique fixture ID and verify the backend's actual event time, not merely its displayed `event_ms` field.
