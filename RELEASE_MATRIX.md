# Exocortex release matrix

The production set is Chronos, Gryphon, Hyperion, Kernel, Laboratory, Saturn,
Servitor, Volt, Window and Wyvern. General publishes the engineering
documentation. The source pinner uses exact tags and authenticated digests.

## Verified stable releases

GitHub latest for the services was verified on 2026-12-08. This matrix is
prepared for General `general-v0.0.10`.

| Project | Verified stable/latest |
| --- | --- |
| Chronos | [`chronos-v0.2.12`](https://github.com/psewdon1m-exocortex/chronos/releases/tag/chronos-v0.2.12) |
| General | [`general-v0.0.10`](https://github.com/psewdon1m-exocortex/general/releases/tag/general-v0.0.10) |
| Gryphon | [`gryphon-v0.1.10`](https://github.com/psewdon1m-exocortex/gryphon/releases/tag/gryphon-v0.1.10) |
| Hyperion | [`hyperion-v0.3.0`](https://github.com/psewdon1m-exocortex/hyperion/releases/tag/hyperion-v0.3.0) |
| Kernel | [`kernel-v0.4.6`](https://github.com/psewdon1m-exocortex/kernel/releases/tag/kernel-v0.4.6) |
| Laboratory | [`laboratory-v0.2.11`](https://github.com/psewdon1m-exocortex/laboratory/releases/tag/laboratory-v0.2.11) |
| Saturn | [`saturn-v0.2.20`](https://github.com/psewdon1m-exocortex/saturn/releases/tag/saturn-v0.2.20) |
| Servitor | [`servitor-v0.6.29`](https://github.com/psewdon1m-exocortex/servitor/releases/tag/servitor-v0.6.29) |
| Volt | [`volt-v0.2.15`](https://github.com/psewdon1m-exocortex/volt/releases/tag/volt-v0.2.15) |
| Window | [`window-v0.0.8`](https://github.com/psewdon1m-exocortex/window/releases/tag/window-v0.0.8) |
| Wyvern | [`wyvern-v0.0.10`](https://github.com/psewdon1m-exocortex/wyvern/releases/tag/wyvern-v0.0.10) |

## Release requirements

- Servitor 0.6.29 is stable/latest. Its signed canonical AMD64 and ARM64
  packages and its compatibility archive were verified against the existing
  release key. The signed worker installs on a prepared clean host. The
  systemd migration and rollback preserved existing backup credentials and
  the durable client identity.
- Chronos, Kernel and Saturn select the signed 0.6.29 backup payload in current
  `main` source. The Gryphon bootstrap review branch pins 0.6.29 and selects
  the Servitor CLI when present. The native qualification of the Gryphon
  0.1.12 candidate on `main` used Servitor 0.6.28.
- The published Chronos, Kernel, Laboratory, Volt, Window and Wyvern releases
  retain their verified 0.6.28 inputs. Older signed packages, including the
  [0.6.26 bridge](https://github.com/psewdon1m-exocortex/servitor/releases/tag/updater-v0.6.26),
  remain available for their original consumers.
- Chronos and the Saturn 0.2.21 candidate consume the published Gryphon 0.1.10
  archive. Laboratory uses the qualified Wyvern 0.0.10 manifest. The Saturn
  candidate pins Kernel 0.4.6 and Volt 0.2.15. The exact Kernel Register and
  Volt Settings contract tests passed. Gryphon 0.1.12 retained its registration
  on an isolated host with Servitor 0.6.28, Kernel 0.4.0 and Volt 0.2.12.
  The latter two versions describe that fixture.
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
| Gryphon 0.1.12 | Exact source, AMD64 existing-registration and native ARM64 checks passed. Part 12 is open for this source and these assets. The earlier 0.1.11 tag stays on its original commit. |
| Hyperion 0.3.1 | The signed portable update reached healthy and preserved its profiles. Clean Windows MSI acceptance and the protected publisher remain open. |
| Saturn 0.2.21 | Source-bound Package 8, exact release image acceptance and stable publisher checks. File integrity and replay passed. A paired Linux run reached 33.11 files/s on 0.2.21 and 33.24 on stable 0.2.20 against the 50 files/s criterion. The current Saturn candidate packages the signed 0.6.29 backup worker. |

Published release state and deployment state are tracked independently.
