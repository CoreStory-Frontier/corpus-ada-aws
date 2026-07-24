# Provenance

This repository is a **hard copy**, not a GitHub fork, of:

https://github.com/AdaCore/aws

taken at upstream commit `02cbd01c2f96c288440415a46bf865616c0ee0f8` (2026-07-15)
and committed here as a single clean snapshot with no inherited commit history.

## What this is

**AWS (Ada Web Server)** — AdaCore's mature HTTP/HTTPS/SOAP/SSL web
application framework, in production use for decades. Real, substantial
Ada source: 1,229 `.adb`/`.ads` files (~26MB). Chosen over other Ada
candidates (GNAT itself, the Muen separation kernel) as the "real business
application" pick for this collection — Ada's own market fit tends toward
DoD/avionics/safety-critical, but AWS represents the more general
enterprise-web-application shape.

Upstream is actively maintained (this snapshot's commit is from this
month) — a genuine refresh is possible later, but would be a new snapshot
replacing this repo's contents wholesale, not a merge.

## Why a hard copy instead of a fork

This repo exists as a **test/eval corpus** — real-world Ada code used to
benchmark code-intelligence tooling. Not tied to any one consumer; any tool
needing a labeled Ada corpus can use it. A GitHub fork would carry the full
upstream commit history forward and stay linked in GitHub's fork network,
neither of which is wanted for a corpus repo that should stay small and
self-contained.

## License / redistribution

GPLv3 (`COPYING3`) plus the GCC Runtime Library Exception v3.1
(`COPYING.RUNTIME`) — the same licensing shape GNAT itself uses, which is
what makes it safe to link Ada programs against without GPL-infecting them.
Both carried forward verbatim.

## Updating

Since upstream is actively maintained, a genuine refresh is possible later
— but that would be a new snapshot replacing this repo's contents
wholesale, not a merge; there is no tracking relationship to upstream to
preserve.
