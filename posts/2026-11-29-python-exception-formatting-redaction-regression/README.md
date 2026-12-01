# How to Test That Python Exception Formatting Does Not Reintroduce Redacted Secrets

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Python, Logging, Security

Description: Test Python redaction after complete exception formatting, including chained exceptions, cached traceback text, and both handler orders.

A log message can look sanitized while its traceback still contains the secret. Python's formatter merges the message and arguments, then appends exception information. A filter that checks only `record.getMessage()` runs before that later text appears.

Test the final emitted representation with secrets in the message, the exception, and a chained exception. Also test more than one handler: cached exception text can make behavior depend on which formatter runs first.

## Include every text-producing stage

The [`Formatter.format()` reference](https://docs.python.org/3/library/logging.html#logging.Formatter.format) documents both exception-text caching in `exc_text` and the later addition of stack information. The [traceback API](https://docs.python.org/3/library/traceback.html#traceback.print_exception) includes chained causes and contexts by default.

For a text handler, a final formatter-level redaction pass can inspect the complete string produced by those stages. The example below uses a synthetic canary pattern so the test measures pipeline placement rather than pretending to recognize every kind of secret.

## Test message, exception chain, and handler order

Save this script and run it with your application interpreter. It passed with Python 3.15.0:

```python
import copy
import io
import logging
import re

CANARY = re.compile(r"SECRET_[A-Z]+")

class RedactingFormatter(logging.Formatter):
    def format(self, record):
        clone = copy.copy(record)
        if clone.exc_info:
            clone.exc_text = None
        complete = super().format(clone)
        return CANARY.sub("[REDACTED]", complete)

def check_order(safe_first):
    raw, safe = io.StringIO(), io.StringIO()
    raw_handler = logging.StreamHandler(raw)
    safe_handler = logging.StreamHandler(safe)
    raw_handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))
    safe_handler.setFormatter(RedactingFormatter("%(levelname)s %(message)s"))
    handlers = [safe_handler, raw_handler] if safe_first else [raw_handler, safe_handler]
    logger = logging.getLogger("exception_demo." + str(safe_first))
    logger.setLevel(logging.INFO)
    logger.propagate = False
    for handler in handlers:
        logger.addHandler(handler)
    try:
        try:
            raise ValueError("upstream SECRET_ALPHA")
        except ValueError as cause:
            try:
                raise RuntimeError("retry SECRET_BETA") from cause
            except RuntimeError:
                logger.exception("job=r-17 request=%s", "SECRET_GAMMA")
        assert "SECRET_ALPHA" in raw.getvalue()
        assert "SECRET_BETA" in raw.getvalue()
        result = safe.getvalue()
        assert not CANARY.search(result)
        for expected in ["ValueError", "RuntimeError", "Traceback", "job=r-17"]:
            assert expected in result
    finally:
        for handler in handlers:
            logger.removeHandler(handler)
            handler.close()

check_order(True)
check_order(False)
print("message, exception chain, and handler order checks passed")
```

The unchanged handler is an in-memory test control. It proves both exception secrets existed in the event. The protected handler must remove all canaries while retaining the exception types, traceback structure, and job identifier.

Reversing the handlers exercises the case where the ordinary formatter has already cached raw exception text on the original record. The redacting formatter copies that record and clears the copy's cache when `exc_info` is available, allowing its own formatting path to build the traceback before the final substitution.

If there is only preformatted `exc_text` and no exception tuple, this formatter keeps that text and sanitizes the complete result. Clearing it unconditionally would discard useful diagnostic information that could not be reconstructed.

## Why a message-only filter is insufficient

A filter can replace `record.msg` and clear `record.args` correctly, yet leave `record.exc_info` unchanged. When the formatter later renders the exception, the original exception message returns. A filter that only edits cached `exc_text` can also miss the first formatting pass, when the cache is still empty.

Keep a message-only negative control in your test suite if that was the original failure. It should demonstrate that the message canary disappears while the exception canary remains. Then run the final-output policy and require all expected canaries to disappear.

This formatter does not mutate the exception object or sanitize arbitrary attributes in memory. Its scope is the string returned to this handler. Another handler, exporter, or structured formatter can access those original fields independently.

## Adapt the test to your serialization format

For JSON logging, apply redaction to the structured fields before serialization or sanitize the final structured representation with a policy that preserves valid JSON. Blindly replacing text in serialized JSON can change keys, escape sequences, or values in unintended ways.

For queued logging, inspect the producer and consumer stages. The standard [`QueueHandler.prepare()`](https://docs.python.org/3/library/logging.handlers.html#logging.handlers.QueueHandler.prepare) formats the record and removes fields such as arguments and exception information from the prepared representation. Test what actually crosses the queue boundary; do not assume the consumer still has an exception tuple to reformat.

Add stack information, exception notes, nested exception groups where supported, and your custom formatter fields to the corpus. Use unique synthetic markers and assert that an expected event still arrives. A missing record or missing traceback is not equivalent to a correctly sanitized diagnostic.

Keep the policy close to the final output boundary it protects, while also avoiding sensitive data at the source. The useful regression result is a complete, readable error record whose required diagnostic fields survive and whose synthetic secrets are absent from every intended destination.
