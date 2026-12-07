# Exocortex release matrix

The production set is Chronos, Gryphon, Hyperion, Kernel, Laboratory, Saturn,
Servitor, Volt, Window and Wyvern. General publishes the engineering
documentation. The source pinner uses exact tags and authenticated digests.

## Verified stable releases

GitHub latest for the services was verified on 2026-12-08. This matrix is
prepared for General `general-v0.0.7`.

| Project | Verified stable/latest |
| --- | --- |
| Chronos | [`chronos-v0.2.12`](https://github.com/psewdon1m-exocortex/chronos/releases/tag/chronos-v0.2.12) |
| General | [`general-v0.0.7`](https://github.com/psewdon1m-exocortex/general/releases/tag/general-v0.0.7) |
| Gryphon | [`gryphon-v0.1.10`](https://github.com/psewdon1m-exocortex/gryphon/releases/tag/gryphon-v0.1.10) |
| Hyperion | [`hyperion-v0.3.0`](https://github.com/psewdon1m-exocortex/hyperion/releases/tag/hyperion-v0.3.0) |
| Kernel | [`kernel-v0.4.6`](https://github.com/psewdon1m-exocortex/kernel/releases/tag/kernel-v0.4.6) |
| Laboratory | [`laboratory-v0.2.11`](https://github.com/psewdon1m-exocortex/laboratory/releases/tag/laboratory-v0.2.11) |
| Saturn | [`saturn-v0.2.20`](https://github.com/psewdon1m-exocortex/saturn/releases/tag/saturn-v0.2.20) |
| Servitor | [`servitor-v0.6.28`](https://github.com/psewdon1m-exocortex/servitor/releases/tag/servitor-v0.6.28) |
| Volt | [`volt-v0.2.15`](https://github.com/psewdon1m-exocortex/volt/releases/tag/volt-v0.2.15) |
| Window | [`window-v0.0.8`](https://github.com/psewdon1m-exocortex/window/releases/tag/window-v0.0.8) |
| Wyvern | [`wyvern-v0.0.10`](https://github.com/psewdon1m-exocortex/wyvern/releases/tag/wyvern-v0.0.10) |

## Release requirements

- Servitor 0.6.28 is stable/latest. Its signed canonical AMD64 and ARM64
  packages and its compatibility archive were verified against the existing
  release key.
- The current Chronos, Kernel, Laboratory, Volt, Window and Wyvern releases
  pin `servitor-v0.6.28`. Their build inputs use exact signed manifests and
  digests. Gryphon and the current Saturn candidate retain their qualified
  `servitor-v0.6.27` input while their next releases are reviewed.
  The signed [0.6.26 bridge](https://github.com/psewdon1m-exocortex/servitor/releases/tag/updater-v0.6.26)
  remains available to older selectors and preserves the adopted systemd alias.
- Chronos and the current Saturn candidate use the qualified Gryphon 0.1.10
  archive. Laboratory uses the qualified Wyvern 0.0.10 manifest. The current
  Saturn acceptance run is bound to Kernel 0.4.5 and Volt 0.2.14. A Saturn
  candidate must test any pin change to Kernel 0.4.6 or Volt 0.2.15 anew.
- Keep the Windows sync and Linux backup identities distinct. Installed
  Saturn connections keep their existing registrations. Compatibility unit
  aliases and signed historical packages remain available to older installs.
  General inputs are locked by their reviewed source commit and catalog digest.
- Kernel, Volt, Chronos and Laboratory include recovery of pending browser
  enrollment hints across the visible naming change. The hint carries the
  existing request ID and its recovery requires no new enrollment.

## Candidates awaiting release acceptance

| Candidate | Missing release evidence |
| --- | --- |
| Gryphon 0.1.11 | Current Part 12 evidence is incomplete. The exact AMD64 registration and native ARM64 runtime have been verified. |
| Hyperion 0.3.1 | Interactive GUI and full installed self-update acceptance, plus the protected publisher. Native MSI install, migration and rollback passed. The signed portable helper applied 0.3.1 and recorded healthy. |
| Saturn 0.2.21 | Source-bound Package 8, exact release image acceptance and stable publisher checks. File integrity and replay passed. Linux small-file throughput reached 34.08 files/s against the 50 files/s criterion. |

Published release state and deployment state are tracked independently.
