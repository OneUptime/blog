# Validation review

Status: validated

Post type: technical tutorial

Technologies: APT, Debian, Linux, Python

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/rickysarraf/apt-offline/blob/v1.8.6/apt_offline_core/AptOfflineCoreLib.py
- https://manpages.debian.org/trixie/apt-offline/apt-offline.8.en.html
- https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-private/private-install.cc
- https://docs.python.org/3/library/zipfile.html
- https://docs.python.org/3/library/hashlib.html
- https://docs.python.org/3/library/shlex.html
- https://manpages.debian.org/trixie/apt/apt-secure.8.en.html

## Review and checks

- Pinned apt-offline 1.8.6 fetcher source: error list exit100, Ctrl-C exit0, bundle location printed before failure summary; URI parsing and compressed-index fallback reviewed.
- APT 3.0.4 print-URI record shape source-reviewed; apt-offline checksum and ZIP member basename implementations inspected.
- Extracted and executed published Python checker with 18 synthetic fixture cases: SHA256/SHA512/MD5Sum passes; missing, duplicate, extra, size/hash failures, empty/duplicate/unsafe/malformed/index/unsupported requests, negative size and truncated ZIP all rejected.
- All Bash snippets parse with bash -n; Python checker compiles.

## Limitations

- Synthetic file bytes test the Python completeness check, not validity of .deb format, native APT resolution or installation.
- Checker deliberately accepts only package-only HTTP(S), simple .deb names, positive sizes, MD5Sum/SHA256/SHA512 four-field requests. Index and mixed requests rejected. Manifest matches do not establish authenticity or dependency closure.
- No native APT or apt-offline acquisition on macOS.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `172d7327960f245d09fdd8e616842c176a6549b205dbe70904907ac11fd1c4fb`
