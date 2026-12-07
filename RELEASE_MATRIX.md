# Exocortex release matrix

The production set is Chronos, Gryphon, Hyperion, Kernel, Laboratory, Saturn,
Servitor, Volt, Window and Wyvern. General publishes the engineering
documentation. The source pinner uses exact tags and authenticated digests.

## Verified stable releases

GitHub latest for the services was verified on 2026-12-08. This matrix is
prepared for General `general-v0.0.4`.

| Project | Verified stable/latest |
| --- | --- |
| Chronos | [`chronos-v0.2.11`](https://github.com/psewdon1m-exocortex/chronos/releases/tag/chronos-v0.2.11) |
| General | [`general-v0.0.4`](https://github.com/psewdon1m-exocortex/general/releases/tag/general-v0.0.4) |
| Gryphon | [`gryphon-v0.1.10`](https://github.com/psewdon1m-exocortex/gryphon/releases/tag/gryphon-v0.1.10) |
| Hyperion | [`hyperion-v0.3.0`](https://github.com/psewdon1m-exocortex/hyperion/releases/tag/hyperion-v0.3.0) |
| Kernel | [`kernel-v0.4.5`](https://github.com/psewdon1m-exocortex/kernel/releases/tag/kernel-v0.4.5) |
| Laboratory | [`laboratory-v0.2.10`](https://github.com/psewdon1m-exocortex/laboratory/releases/tag/laboratory-v0.2.10) |
| Saturn | [`saturn-v0.2.20`](https://github.com/psewdon1m-exocortex/saturn/releases/tag/saturn-v0.2.20) |
| Servitor | [`servitor-v0.6.27`](https://github.com/psewdon1m-exocortex/servitor/releases/tag/servitor-v0.6.27) |
| Volt | [`volt-v0.2.14`](https://github.com/psewdon1m-exocortex/volt/releases/tag/volt-v0.2.14) |
| Window | [`window-v0.0.7`](https://github.com/psewdon1m-exocortex/window/releases/tag/window-v0.0.7) |
| Wyvern | [`wyvern-v0.0.9`](https://github.com/psewdon1m-exocortex/wyvern/releases/tag/wyvern-v0.0.9) |

## Release requirements

- For consumers of Servitor, the canonical pin is `servitor-v0.6.27`.
  Verify the tag, archive, signed manifest and expected digest together.
  Older release selectors can reach that family through the signed
  [0.6.26 bridge](https://github.com/psewdon1m-exocortex/servitor/releases/tag/updater-v0.6.26).
  Its host preparation preserves the adopted systemd alias. The 0.6.25 tag
  was stopped before publication.
- Chronos and the next Saturn candidate use the qualified Gryphon 0.1.10
  archive. Laboratory uses the qualified Wyvern 0.0.9 archive. The Saturn
  candidate tests Kernel 0.4.5 and Volt 0.2.14 at their exact release commits.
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
| Gryphon 0.1.11 | Exact candidate Part 12 results and current dispositions |
| Hyperion 0.3.1 | Native acceptance of the exact Authenticode-signed Windows package for install, update, profiles and rollback |
| Saturn 0.2.21 | Source-bound Package 8 qualification, exact release image acceptance and stable publisher checks |

Published release state and deployment state are tracked independently.
