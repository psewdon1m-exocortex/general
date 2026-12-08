# Exocortex release matrix

The production set is Chronos, Gryphon, Hyperion, Kernel, Laboratory, Saturn,
Servitor, Volt, Window and Wyvern. General publishes the engineering
documentation. Release inputs use exact tags, source revisions and authenticated digests.

## Verified stable releases

GitHub latest for the services was verified on 2026-12-08. This matrix is
prepared for General `general-v0.0.12`.

| Project | Verified stable/latest |
| --- | --- |
| Chronos | [`chronos-v0.2.14`](https://github.com/psewdon1m-exocortex/chronos/releases/tag/chronos-v0.2.14) |
| General | [`general-v0.0.12`](https://github.com/psewdon1m-exocortex/general/releases/tag/general-v0.0.12) |
| Gryphon | [`gryphon-v0.1.10`](https://github.com/psewdon1m-exocortex/gryphon/releases/tag/gryphon-v0.1.10) |
| Hyperion | [`hyperion-v0.3.0`](https://github.com/psewdon1m-exocortex/hyperion/releases/tag/hyperion-v0.3.0) |
| Kernel | [`kernel-v0.4.8`](https://github.com/psewdon1m-exocortex/kernel/releases/tag/kernel-v0.4.8) |
| Laboratory | [`laboratory-v0.2.14`](https://github.com/psewdon1m-exocortex/laboratory/releases/tag/laboratory-v0.2.14) |
| Saturn | [`saturn-v0.2.20`](https://github.com/psewdon1m-exocortex/saturn/releases/tag/saturn-v0.2.20) |
| Servitor | [`servitor-v0.6.30`](https://github.com/psewdon1m-exocortex/servitor/releases/tag/servitor-v0.6.30) |
| Volt | [`volt-v0.2.17`](https://github.com/psewdon1m-exocortex/volt/releases/tag/volt-v0.2.17) |
| Window | [`window-v0.0.10`](https://github.com/psewdon1m-exocortex/window/releases/tag/window-v0.0.10) |
| Wyvern | [`wyvern-v0.0.12`](https://github.com/psewdon1m-exocortex/wyvern/releases/tag/wyvern-v0.0.12) |

## Release requirements

- Servitor 0.6.30 includes independently verified signed AMD64 and ARM64
  packages and a compatibility installer. The canonical worker can be installed
  on a prepared clean host. `servitor backup upgrade --payload` advances an
  installed worker from a signed bundle, preserves its Saturn client identity,
  and restores the previous executable and systemd unit if the running version
  or identity differs. The host CLI update and worker upgrade are separate.
- Stable Chronos, Kernel, Laboratory and Volt include the same signed
  Servitor 0.6.30 backup worker. Window and Wyvern pin Servitor 0.6.30.
  Window supports Servitor 0.6.17 and later. Older signed packages, including
  the [0.6.26 bridge](https://github.com/psewdon1m-exocortex/servitor/releases/tag/updater-v0.6.26),
  remain available for their installed consumers.
- Chronos 0.2.14 and the Saturn 0.2.21 candidate use the signed Gryphon 0.1.10
  archive. Laboratory 0.2.14 uses the signed Wyvern 0.0.12 release. Wyvern fixed
  its qualification inputs to the exact Kernel 0.4.8, Volt 0.2.17, Laboratory
  0.2.13 and reviewed Mastermind source revisions. Laboratory 0.2.14 then
  qualified the new Wyvern as a consumer.
- The Saturn candidate pins Servitor 0.6.30, Kernel 0.4.8 and Volt 0.2.17.
  Isolated runs verified the signed bundle, Kernel Register and Settings
  contracts against those inputs. The published Saturn channel remains 0.2.20.
- The unsigned Gryphon 0.1.12 review candidate used an exact Servitor 0.6.29
  pin for its native upgrade and rollback, retaining the existing registration.
  Its native ARM64 and isolated Docker checks also passed. Promotion depends
  on evidence for the final pinned source revision and exact assets. The 0.6.30
  pin is prepared on a separate qualification branch.
- Keep Windows sync and Linux backup identities distinct. Existing Saturn
  registrations, previous signed package identities and compatibility unit
  names remain valid throughout the transition. General release gates use
  the reviewed source commit and catalog digest.
- Kernel, Volt, Chronos and Laboratory recover pending browser enrollment
  hints with the same request ID.

## Candidates awaiting release acceptance

| Candidate | Missing release evidence |
| --- | --- |
| Gryphon 0.1.12 | Candidate-specific Part 12 qualification has 56 unresolved checks. Existing-registration AMD64, native ARM64 and isolated container checks passed within their recorded scopes. |
| Hyperion 0.3.1 | Signed portable update preserved profiles. Installed MSI acceptance requires a clean Windows fixture with trusted signing, followed by the protected publisher. The current candidate pins the Kernel 0.4.8 contract. |
| Saturn 0.2.21 | Source-bound Package 8 and exact final OCI acceptance remain open. The paired Linux run on candidate `ee9bc65` reached 20.28 files/s, and stable 0.2.20 reached 20.32 against the 50 files/s criterion. File integrity and replay passed. |

Published release state and deployment state are tracked independently.
