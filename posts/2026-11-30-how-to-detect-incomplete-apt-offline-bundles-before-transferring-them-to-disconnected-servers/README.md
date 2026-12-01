# How to Detect Incomplete apt-offline Bundles Before Transferring Them to Disconnected Servers

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, Linux, Python

Description: Check apt-offline download status and verify every requested package archive against its manifest before transporting a bundle to a disconnected server.

A successful ZIP creation is a weak acceptance test for an offline delivery. An archive can be structurally valid while containing only half the requested packages. Discovering that after transferring it into a disconnected environment wastes another maintenance window.

Check the downloader first, then compare the archive with the target-generated request. The example below deliberately supports package-only requests from apt-offline 1.8.6's apt-get backend. It rejects index bundles, mixed requests, optional reports, and unfamiliar manifest formats instead of guessing whether they are complete.

## Capture the actual download result

Generate `packages.sig` on the disconnected target after its indexes have been refreshed. For example:

```bash
# Disconnected target
sudo apt-offline set packages.sig --apt-backend apt-get \
  --install-packages jq
```

Transfer that request to a fresh connected-machine directory. Run this block in Bash:

```bash
# Connected machine; packages.zip must be a new output
if apt-offline get packages.sig --bundle packages.zip >get.log 2>&1; then
  cat get.log
else
  result=$?
  cat get.log >&2
  exit "$result"
fi
```

Do not accept an interrupted run. In [apt-offline 1.8.6's fetcher](https://github.com/rickysarraf/apt-offline/blob/v1.8.6/apt_offline_core/AptOfflineCoreLib.py), accumulated download failures produce status 100, but the Ctrl-C handling path exits zero. It also prints the output location before reporting accumulated failures. A final path or zero status alone therefore cannot establish completeness.

Keep checksum checking enabled. The [apt-offline manual](https://manpages.debian.org/trixie/apt-offline/apt-offline.8.en.html) documents `--no-checksum` as bypassing download integrity verification. Retrying with that flag would weaken the evidence you are trying to collect.

## Compare package records with ZIP contents

Save this as `check-package-bundle.py` beside the request. It accepts four-field records containing an HTTP(S) URI, a simple `.deb` filename, a positive byte count, and an MD5Sum, SHA256, or SHA512 digest. This reflects the package request fields emitted by [APT's print-URI path](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-private/private-install.cc).

```python
import hashlib
from pathlib import Path
import re
import shlex
import sys
from urllib.parse import urlsplit
import zipfile


def require(condition, message):
    if not condition:
        raise ValueError(message)


def check(request_path, bundle_path):
    expected = {}
    algorithms = {"md5sum": "md5", "sha256": "sha256", "sha512": "sha512"}
    for number, line in enumerate(Path(request_path).read_text().splitlines(), 1):
        if not line.strip():
            continue
        fields = shlex.split(line)
        require(len(fields) == 4, f"line {number}: unsupported record")
        uri, name, size, checksum = fields
        url = urlsplit(uri)
        require(url.scheme in {"http", "https"} and url.hostname,
                f"line {number}: unsupported URI")
        require(re.fullmatch(r"[A-Za-z0-9][A-Za-z0-9+._%~-]*\.deb", name),
                f"line {number}: expected a plain .deb filename")
        require(size.isascii() and size.isdigit() and int(size) > 0,
                f"line {number}: invalid size")
        kind, separator, digest = checksum.partition(":")
        require(separator and kind.lower() in algorithms,
                f"line {number}: unsupported checksum")
        algorithm = algorithms[kind.lower()]
        length = hashlib.new(algorithm).digest_size * 2
        require(re.fullmatch(rf"[0-9a-fA-F]{{{length}}}", digest),
                f"line {number}: malformed digest")
        require(name not in expected, f"duplicate request: {name}")
        expected[name] = (int(size), algorithm, digest.lower())
    require(expected, "empty package request")

    with zipfile.ZipFile(bundle_path) as bundle:
        names = bundle.namelist()
        require(len(names) == len(set(names)), "duplicate ZIP entries")
        missing = sorted(set(expected) - set(names))
        extra = sorted(set(names) - set(expected))
        require(not missing and not extra, f"missing={missing}; extra={extra}")
        for name, (size, algorithm, digest) in expected.items():
            require(bundle.getinfo(name).file_size == size, f"size: {name}")
            calculated = hashlib.new(algorithm)
            count = 0
            with bundle.open(name) as payload:
                for chunk in iter(lambda: payload.read(1024 * 1024), b""):
                    count += len(chunk)
                    require(count <= size, f"oversized: {name}")
                    calculated.update(chunk)
            require(count == size, f"truncated: {name}")
            require(calculated.hexdigest() == digest, f"checksum: {name}")
    print(f"PASS: {len(expected)} requested package archives verified")


if __name__ == "__main__":
    try:
        require(len(sys.argv) == 3, "usage: checker REQUEST BUNDLE")
        check(sys.argv[1], sys.argv[2])
    except Exception as error:
        sys.exit(f"FAIL: {error}")
```

The checker reads members without extracting them, rejects duplicate names and unexpected content, and compares uncompressed size and digest. Reading each member to its end also exercises Python's ZIP integrity checks. The APIs are documented in [zipfile](https://docs.python.org/3/library/zipfile.html), [hashlib](https://docs.python.org/3/library/hashlib.html), and [shlex](https://docs.python.org/3/library/shlex.html).

```bash
python3 check-package-bundle.py packages.sig packages.zip
```

Expect a `PASS` line naming the verified package count. A missing member, malformed request, corrupt archive, unsupported digest, or mismatched payload returns nonzero. If your Python build disables MD5, the check fails rather than skipping that digest.

## Interpret the result narrowly

The `.sig` file is a request manifest, not a cryptographic signature. Matching it proves that the supported requested bytes arrived; it does not establish who authorized the request or that its dependency selection was correct. MD5 also has known collision weaknesses. Preserve the authenticated APT metadata and your approved transfer controls; the [APT archive trust chain](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html) remains separate from this completeness check.

Do not apply exact filename matching to index bundles. apt-offline can try alternative compression formats and add Release-related downloads. An index request needs validation appropriate to that format, followed by successful target import. Keep mixed bundles outside this checker’s scope.

For package failures, retain the log and request, fix connectivity or unavailable repository versions, and download into a fresh output. Repeat the check after transfer, then import with `apt-offline install` and perform the intended `apt-get --no-download install` transaction. A package omitted from the original request cannot be discovered by comparing that request with its ZIP.

The checker was executed against synthetic archives covering valid digests, missing and duplicate members, size and checksum mismatches, extra entries, malformed and unsupported requests, and truncated ZIPs. Those tests validate the Python check, not Debian package installation. Native apt-offline acquisition and APT installation were source-reviewed, not run on the macOS authoring host.
