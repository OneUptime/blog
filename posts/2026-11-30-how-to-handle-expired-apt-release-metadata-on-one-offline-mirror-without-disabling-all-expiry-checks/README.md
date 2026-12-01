# How to Handle Expired APT Release Metadata on One Offline Mirror Without Disabling All Expiry Checks

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, Linux, Security

Description: Apply a bounded metadata-validity window to one intermittently refreshed Debian mirror while preserving archive signatures, clock checks, and expiry enforcement on other sources.

An offline mirror can contain intact packages and correctly signed metadata and still fail `apt-get update` because its Release metadata expired during transfer. The signature establishes who published the metadata. Its validity period limits how long that publication may be replayed as current.

For an intermittently refreshed mirror, prefer a bounded allowance on its source entry. This example targets Debian 13 trixie with APT 3.0.4 and a local copy of the `trixie-updates` archive. It assumes the mirror preserves Debian's original signed metadata, the `debian-archive-keyring` package is installed, and the mirror's files are readable by APT.

## Check the clock and the publication

First confirm that the client's clock is reasonable:

```bash
date -u
sudo apt-get --error-on=any update
```

Identify the exact source named in the expired-Release error. A different message saying the metadata is not valid yet points toward a future publication date or an incorrect client clock.

Suppose the imported mirror lives at `/srv/apt-mirror/debian`. Inspect its date fields:

```bash
sed -n '/^Date:/p; /^Valid-Until:/p' \
  /srv/apt-mirror/debian/dists/trixie-updates/InRelease
```

If that mirror publishes a detached `Release` and `Release.gpg` pair instead, inspect `Release`. This reads diagnostic text; it does not authenticate the file. APT must still verify the repository signature before accepting its contents.

Compare the publication date with the mirror's transfer records. Copying a file today does not make its signed metadata recent. If the transfer accidentally imported an older snapshot, correct that before extending the accepted age. The [APT configuration manual](https://manpages.debian.org/trixie/apt/apt.conf.5.en.html) describes validity in relation to the Release `Date`, not a local file timestamp.

## Choose a finite allowance

Imagine the mirror is imported weekly and operations allow up to fourteen days between publication and use. Fourteen days is `1209600` seconds. Choose your actual limit from the maximum staleness your environment accepts, including transport delays; it is not a universal recommended window.

Edit the existing source definition, for example `/etc/apt/sources.list.d/offline-mirror.sources`:

```text
Types: deb
URIs: file:/srv/apt-mirror/debian
Suites: trixie-updates
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
Check-Date: yes
Check-Valid-Until: yes
Valid-Until-Min: 1209600
Valid-Until-Max: 1209600
```

Keep this mirror in its own stanza. If a stanza contains several URIs or suites, its options apply to all of them. Preserve the other sources' existing definitions and reconcile any duplicate entry for this same URI and suite.

`Valid-Until-Min` extends a shorter publisher-supplied validity period. `Valid-Until-Max` caps acceptance relative to the publication date and also supplies a limit when the publisher omitted `Valid-Until`. Both are source-level options documented by [Debian sources.list](https://manpages.debian.org/trixie/apt/sources.list.5.en.html).

Using the same nonzero value for both establishes a fourteen-day window for metadata with a valid `Date`. This can shorten a publisher's longer validity period as well as extend a shorter one. In APT 3.0.4, the [metadata parser](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-pkg/deb/debmetaindex.cc) first applies the minimum to an existing expiry, then applies the maximum. The minimum alone does not create an expiry when the original metadata has none.

## Calculate the deadline before retrying

The allowance starts at publication, not at the time you add the configuration. For example, a publication dated November 15 reaches a fourteen-day deadline on November 29:

```bash
python3 - <<'PYDATE'
from datetime import timedelta
from email.utils import parsedate_to_datetime

# Replace with the actual Date field read from the mirror.
published = parsedate_to_datetime('Sun, 15 Nov 2026 12:00:00 UTC')
deadline = published + timedelta(seconds=1209600)
print('Publication:', published.isoformat())
print('Fourteen-day deadline:', deadline.isoformat())
PYDATE
```

This optional calculation requires Python 3 and illustrates the proposed policy; it does not verify a signature or replace APT's checks. Metadata from that example remains too old on November 30, even if you copied it that morning. Refreshing the mirror is the next action when it exceeds the chosen bound.

Do not edit `Date` or `Valid-Until` inside upstream metadata to make it appear fresh. Those fields belong to the signed publication. A separately maintained internal archive must publish and sign its own metadata under an explicitly trusted archive key.

## Verify the narrow configuration

Review any existing global overrides:

```bash
apt-config dump | grep -iE 'Check-Date|Check-Valid-Until|Min-ValidTime|Max-ValidTime'
sudo grep -RInE 'Check-Date|Check-Valid-Until|Valid-Until-(Min|Max)' \
  /etc/apt/sources.list.d 2>/dev/null
sudo apt-get --error-on=any update
```

Default values may not appear in `apt-config dump`. If an earlier workaround set a global check to false, remove that override from its owning configuration before claiming the rest of the system still enforces expiry. Legacy `.list` entries use lowercase option names, so inspect those too if present.

For metadata inside the allowance, expect the expiry failure to disappear while signature verification remains required. Past the deadline, the source should fail again. APT's [acquisition code](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-pkg/acquire-item.cc) rejects metadata after its effective validity time.

An intentionally frozen historical archive is a different policy choice. If it must remain usable indefinitely, `Check-Valid-Until: no` can be applied only to that archive's separate stanza, replacing its bounded-expiry settings. This relinquishes freshness enforcement for that source while retaining signature checks. Keep date checks enabled and avoid global `Acquire::Check-Valid-Until` or `Acquire::Check-Date` bypasses.

Validation covered the date arithmetic, shell syntax, Debian manuals, and APT 3.0.4's validity calculation and rejection paths. No native APT refresh was executed on the macOS authoring host.
