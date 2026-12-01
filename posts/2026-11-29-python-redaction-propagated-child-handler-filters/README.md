# How to Apply Python Log Redaction to Propagated Child Records with Handler Filters

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Python, Logging, Security

Description: Place Python redaction filters on handlers that receive propagated child events, with a failing parent-filter control and a passing handler-filter test.

A redaction filter on a parent logger can appear to work in a small test and fail for records emitted by child loggers. The difference is where the filter is installed. Propagated events go directly to ancestor handlers; they do not pass through the ancestor logger's filters.

Put a destination-wide redaction policy on the handler that writes to that destination, and test it with a child logger rather than only with the parent itself.

## Follow the actual logging route

Python's [propagation reference](https://docs.python.org/3/library/logging.html#logging.Logger.propagate) distinguishes a logger's filters from its handlers. The path for an enabled child event is approximately:

```mermaid
flowchart LR
    A[Child logger level and filters] --> B[Child handlers]
    B --> C{Propagation enabled?}
    C -->|Yes| D[Ancestor handlers]
    D --> E[Handler level and filters]
    E --> F[Formatter and destination]
```

The ancestor logger's own filter is not an extra checkpoint on that route. Its level also is not reapplied to an already accepted child event. A child with level `NOTSET` can still inherit an ancestor's effective level before creating the event; these are different stages.

## Prove the difference with a canary

This standalone test runs the same event twice: first with the filter on the parent logger, then with it on the parent's handler. It uses synthetic data and an in-memory destination:

```python
import io
import logging

class CanaryFilter(logging.Filter):
    def __init__(self):
        super().__init__()
        self.calls = 0

    def filter(self, record):
        self.calls += 1
        record.msg = record.getMessage().replace("SECRET_ALPHA", "[REDACTED]")
        record.args = ()
        return True

def capture(on_handler):
    parent = logging.getLogger("redaction_demo." + str(on_handler))
    child = parent.getChild("worker")
    parent.propagate = False
    parent.setLevel(logging.WARNING)
    child.setLevel(logging.DEBUG)
    output = io.StringIO()
    handler = logging.StreamHandler(output)
    handler.setLevel(logging.DEBUG)
    policy = CanaryFilter()
    target = handler if on_handler else parent
    target.addFilter(policy)
    parent.addHandler(handler)
    try:
        child.debug("job=r-17 token=%s", "SECRET_ALPHA")
        return output.getvalue(), policy.calls
    finally:
        parent.removeHandler(handler)
        target.removeFilter(policy)
        handler.close()

unprotected, calls = capture(False)
assert calls == 0 and "SECRET_ALPHA" in unprotected
protected, calls = capture(True)
assert calls == 1 and "SECRET_ALPHA" not in protected
assert "job=r-17 token=[REDACTED]" in protected
assert len(protected.splitlines()) == 1
print("handler filter covers propagated child record")
```

The first result deliberately contains the canary and reports zero filter calls. The second result must contain the mask and one filter call. Both tests use a child set to `DEBUG` even though the parent is set to `WARNING`, demonstrating why changing the parent's level is not a substitute for a handler policy.

The replacement of one fixed canary is a test mechanism, not a production secret detector. Substitute your actual structured-field or text-redaction function once the placement is correct.

## Configure every relevant handler

A service may send the same record to a console handler, a file handler, and an OpenTelemetry logging handler. A filter attached to one of them does not protect the others. Inventory the configured destinations and put the intended policy on each path that needs it.

The [handler filter API](https://docs.python.org/3/library/logging.html#logging.Handler.filter) applies filters before a handler emits the record. If a filter returns false, the record is suppressed for that handler; that is different from returning true after sanitizing it.

Avoid attaching duplicate handlers at multiple levels unless duplicate delivery is deliberate. Otherwise, one event may appear several times, possibly through a branch that lacks the policy. Test output counts as well as values.

## Check propagation boundaries

A child with `propagate = False` stops the walk at that logger. A central root handler cannot sanitize records that never reach it. Libraries or frameworks sometimes install their own handlers and alter propagation, so inspect the effective configuration after the application has initialized.

Use representative logger names in an integration test: an application module, an HTTP client, and any framework logger that produces sensitive data. Emit a distinct synthetic canary from each and confirm the expected destination receives exactly the intended sanitized record.

## Account for shared records and formatting

The demonstration filter mutates `msg` and `args` in place. Later handlers can observe those changes. If destinations require independent transformations, use Python 3.12's replacement-record support on handler filters and verify both handler orders.

A handler filter also runs before its formatter. Exception text, stack information, and custom structured fields can be rendered afterward. Test the final output, especially for exception-bearing events, rather than asserting only that the filter changed `record.msg`.

Keep the placement test small enough to run after logging configuration changes. It catches a common regression: moving a working filter from a handler to a seemingly equivalent parent logger and accidentally removing protection from every propagated child event.
