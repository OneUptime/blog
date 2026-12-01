# How to Redact urllib3 URL Secrets Stored in Python LogRecord.args

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Python, Logging, Security

Description: Redact URL query secrets after Python logging merges msg and args, with tuple and mapping tests that preserve harmless URL fields and status codes.

A filter that rewrites only `record.msg` can miss a URL secret held in `record.args`. Python logging commonly keeps a format string and its arguments separate until the message is formatted. The secret may therefore be absent from the template and appear only when the handler renders the event.

Use a synthetic URL to reproduce the problem. The [urllib3 connection-pool source](https://github.com/urllib3/urllib3/blob/main/src/urllib3/connectionpool.py) includes parameterized logging calls; inspect the version installed in your application rather than assuming every event has the same argument layout.

## Inspect the message and arguments together

For a call such as `logger.debug("GET %s", url)`, the template is `GET %s` and the URL is an argument. Python's [`LogRecord.getMessage()`](https://docs.python.org/3/library/logging.html#logging.LogRecord.getMessage) combines them using the logging API's normal formatting behavior.

A practical text-output policy can render the message once, sanitize the result, replace `msg`, and clear `args`. Clearing the arguments is essential: otherwise a later formatter may attempt another interpolation against an already rendered string.

## Test tuple and mapping arguments

The following standalone script does not make an HTTP request. It recreates parameterized library-log shapes and captures the handler output. The demonstration policy masks the values of `token` and `api_key` query parameters:

```python
import io
import logging
import re

PARAM = re.compile(r"([?&](?:token|api_key)=)[^&#\s\"']*", re.IGNORECASE)

class URLSecretFilter(logging.Filter):
    def filter(self, record):
        rendered = record.getMessage()
        record.msg = PARAM.sub(lambda m: m.group(1) + "[REDACTED]", rendered)
        record.args = ()
        return True

output = io.StringIO()
handler = logging.StreamHandler(output)
handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))
handler.addFilter(URLSecretFilter())
logger = logging.getLogger("urllib3.connectionpool.redaction_demo")
logger.setLevel(logging.DEBUG)
logger.propagate = False
logger.addHandler(handler)
url = "https://example.test/search?token=SECRET_ALPHA&page=2"
logger.debug("%s %s -> %d", "GET", url, 200)
logger.debug("GET %(url)s -> %(status)d", {"url": url, "status": 201})
lines = output.getvalue().splitlines()
assert len(lines) == 2
assert all("SECRET_ALPHA" not in line for line in lines)
assert all("token=[REDACTED]&page=2" in line for line in lines)
assert lines[0].endswith("200") and lines[1].endswith("201")
print("tuple and mapping arguments redacted")
```

Both records must arrive, both must lose the canary, and the ordinary page parameter and status codes must remain. The mapping case matters because `record.args` is not always a tuple. Rendering through `getMessage()` avoids a filter that incorrectly assumes every argument is an independent string.

The regular expression is intentionally narrow. It matches selected query-parameter names in text and retains their names. It is not a complete URL parser or a universal secret detector.

## Attach the filter to the destination

For real urllib3 logs, install the filter on each handler that exports those events. An ancestor logger's filters are not automatically applied to records emitted by its descendants. The [logging propagation rules](https://docs.python.org/3/library/logging.html#logging.Logger.propagate) explain why a filter on the `urllib3` logger alone can miss events from `urllib3.connectionpool`.

The script uses a private logger namespace and disables propagation so it cannot accidentally write its canary through another handler. In an application, inspect the complete handler tree and avoid adding duplicate handlers every time a module is imported.

This filter changes the record in place. Other handlers that later receive the same record will see the modified message. When handlers require different representations, Python 3.12 and later support returning a replacement record from a handler filter; use that mechanism instead of relying on handler order.

## Expand the policy deliberately

Test repeated query parameters, blank values, uppercase parameter names, percent-encoded values, fragments, and messages containing more than one URL. If a secret can appear in a username, password, path segment, header, or exception, add a policy for that location rather than assuming a query-parameter rule covers it.

Encoded parameter names such as a percent-encoded spelling of `token` are outside this expression's scope. Prefer structured sanitization at the source when you control URL construction, and avoid putting credentials in URLs when an appropriate authentication mechanism is available.

Also inspect custom JSON formatters. They may export extra fields, the original arguments, or exception data separately from the rendered message. Replacing `msg` and clearing `args` does not sanitize arbitrary attributes attached through `extra`.

## Verify after exception formatting and export

A formatter can append exception text after the message filter runs. Include an exception-bearing fixture if the library logs failures with `exc_info`, and inspect the actual serialized output sent to your destination. A clean `getMessage()` result alone cannot establish that a complete log record is safe.

Keep all regression inputs synthetic and retain a harmless identifier in each event. A failed formatting operation can cause the logging system to emit its own diagnostic containing the original arguments, so include malformed-format handling in your application's tests instead of treating any missing output as successful redaction.
