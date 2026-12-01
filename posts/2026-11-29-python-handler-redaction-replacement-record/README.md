# How to Redact One Log Handler in Python 3.12+ Without Mutating Records Sent to Another

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Python, Logging, Security

Description: Use Python 3.12+ handler filters to return a sanitized LogRecord copy, test both handler orders, and avoid shared nested-data mutations.

A filter that mutates a shared `LogRecord` can change what other handlers receive. That is useful when every destination should see the same sanitized event, but it is wrong when you need independent transformations at different destinations.

Python 3.12 added the ability for a filter to return a replacement `LogRecord`. Attach that filter to the specific handler, copy the record, and modify only the copy. The [logging reference](https://docs.python.org/3/library/logging.html#filter-objects) explicitly describes this as a way to avoid side effects on other handlers.

## Return a replacement record

The following standalone script requires Python 3.12 or newer. It sends one synthetic event to two in-memory handlers: one unchanged control and one sanitized destination. No real credentials or external destinations are involved.

```python
import copy
import io
import logging
import sys

if sys.version_info < (3, 12):
    raise RuntimeError("This example requires Python 3.12 or newer")

class RedactedCopy(logging.Filter):
    def filter(self, record):
        clone = copy.copy(record)
        clone.msg = record.getMessage().replace("SECRET_ALPHA", "[REDACTED]")
        clone.args = ()
        return clone

def check_order(sanitized_first):
    plain = io.StringIO()
    sanitized = io.StringIO()
    plain_handler = logging.StreamHandler(plain)
    safe_handler = logging.StreamHandler(sanitized)
    safe_handler.addFilter(RedactedCopy())
    handlers = [safe_handler, plain_handler] if sanitized_first else [plain_handler, safe_handler]
    logger = logging.getLogger("isolation_demo." + str(sanitized_first))
    logger.setLevel(logging.INFO)
    logger.propagate = False
    for handler in handlers:
        logger.addHandler(handler)
    try:
        logger.info("job=r-17 token=%s", "SECRET_ALPHA")
        assert plain.getvalue() == "job=r-17 token=SECRET_ALPHA\n"
        assert sanitized.getvalue() == "job=r-17 token=[REDACTED]\n"
    finally:
        for handler in handlers:
            logger.removeHandler(handler)
            handler.close()

check_order(True)
check_order(False)
print("handler isolation passed in both orders")
```

Run it with the interpreter used by your application. The script checks the version instead of silently accepting different behavior on older Python releases. It was exercised with Python 3.15.0.

The unchanged output is a test control that proves isolation. It is not a recommendation to retain raw credentials in production. Give each real destination an explicit policy appropriate to the data it receives.

## Why copying and returning both matter

`copy.copy(record)` creates a new record object. Assigning the sanitized string to `clone.msg` and the empty tuple to `clone.args` leaves the original record's message and arguments unchanged. Returning the clone tells the handler to emit that replacement.

Returning `True` instead would accept the original record; the modified clone would be unused. Mutating `record` and returning it would still affect other handlers. The [logging cookbook](https://docs.python.org/3/howto/logging-cookbook.html#imparting-contextual-information-in-handlers) demonstrates this replacement-record approach for handler-specific context.

Place the filter on the handler, not on the logger, when the change should be local to one destination. A logger filter runs earlier and its replacement can become the record passed to all subsequent handlers.

## Test both handler orders

The two `check_order` calls are deliberate. A shared-record mutation can appear correct when the unchanged control runs first, then fail when the sanitized handler runs first. Reversing the order catches that hidden dependency.

Keep exact output assertions and a harmless identifier such as `job=r-17`. Merely checking that the protected output contains no canary would also pass if the handler stopped emitting entirely.

In a larger test, add multiple events and verify their order and count. Logging configuration changes can add duplicate handlers, so a correct mask on one copy does not prove every emitted copy is protected.

## Understand the shallow-copy boundary

Python's [copy documentation](https://docs.python.org/3/library/copy.html) distinguishes shallow copies from recursively copied objects. This example only assigns new top-level values. A nested dictionary stored in an extra attribute can still be shared between the original and the clone.

If your policy edits `clone.context["token"]` in place, copy that dictionary first or build a new sanitized context object. Do not assume that copying the `LogRecord` isolates every mutable object reachable from it. Test nested attributes explicitly when a structured formatter exports them.

Avoid blindly deep-copying an entire record. It may contain exceptions, traceback objects, or application values that are not appropriate to copy recursively. Copy or reconstruct the specific fields your policy transforms.

## Check exceptions and serialization separately

This demonstration protects the formatted message only. Exception information, cached exception text, stack information, and custom structured attributes have separate paths into the output. A handler-local clone does not sanitize those fields automatically.

Use an exception-bearing regression case with the actual formatter and inspect the final emitted representation. For an asynchronous or queued handler, identify where the record is serialized and ensure the intended transformation happens before the relevant persistence or export boundary.

On Python older than 3.12, returning a new record from a filter does not provide this replacement behavior. Upgrade or implement an explicitly isolated handler/formatter path, then test it; do not deploy this example behind a removed version guard and assume it still protects the destination.
