# Exocortex release matrix

The production set is Chronos, Gryphon, Hyperion, Kernel, Laboratory, Saturn,
Servitor, Volt, Window and Wyvern. General publishes the engineering
documentation. Release inputs use exact tags, source revisions and authenticated digests.

## Verified stable releases

GitHub latest was verified on 2026-12-08 for the coordinated Exocortex
publication. These tags describe published releases. Deployments have their own
version records.

| Project | Verified stable/latest |
| --- | --- |
| Chronos | [`chronos-v0.2.16`](https://github.com/psewdon1m-exocortex/chronos/releases/tag/chronos-v0.2.16) |
| General | [`general-v0.0.13`](https://github.com/psewdon1m-exocortex/general/releases/tag/general-v0.0.13) |
| Gryphon | [`gryphon-v0.1.13`](https://github.com/psewdon1m-exocortex/gryphon/releases/tag/gryphon-v0.1.13) |
| Hyperion | [`hyperion-v0.3.1`](https://github.com/psewdon1m-exocortex/hyperion/releases/tag/hyperion-v0.3.1) |
| Kernel | [`kernel-v0.4.9`](https://github.com/psewdon1m-exocortex/kernel/releases/tag/kernel-v0.4.9) |
| Laboratory | [`laboratory-v0.2.15`](https://github.com/psewdon1m-exocortex/laboratory/releases/tag/laboratory-v0.2.15) |
| Saturn | [`saturn-v0.2.20`](https://github.com/psewdon1m-exocortex/saturn/releases/tag/saturn-v0.2.20) |
| Servitor | [`servitor-v0.6.31`](https://github.com/psewdon1m-exocortex/servitor/releases/tag/servitor-v0.6.31) |
| Volt | [`volt-v0.2.18`](https://github.com/psewdon1m-exocortex/volt/releases/tag/volt-v0.2.18) |
| Window | [`window-v0.0.11`](https://github.com/psewdon1m-exocortex/window/releases/tag/window-v0.0.11) |
| Wyvern | [`wyvern-v0.0.13`](https://github.com/psewdon1m-exocortex/wyvern/releases/tag/wyvern-v0.0.13) |

## Release requirements

- Servitor 0.6.31 provides signed AMD64 and ARM64 packages and a compatibility
  installer. The canonical worker can start on a prepared clean host.
  `servitor backup upgrade --payload` advances an installed worker from a
  verified bundle, retains its Saturn client identity and restores the
  previous executable and systemd unit if the running version or identity
  differs. The host CLI and the backup worker are upgraded separately.
- Chronos, Kernel, Laboratory and Volt package the signed Servitor 0.6.31
  backup worker. Gryphon, Window and Wyvern qualify against Servitor 0.6.31.
  Window's supported minimum remains 0.6.17. The
  [0.6.26 bridge](https://github.com/psewdon1m-exocortex/servitor/releases/tag/updater-v0.6.26)
  and other older signed archives remain available for their installed clients.
- Chronos 0.2.16 and the Saturn 0.2.21 candidate pin the signed Gryphon 0.1.13
  archive. Laboratory 0.2.15 pins the signed Wyvern 0.0.13 manifest. Wyvern
  0.0.13 qualified against exact Kernel 0.4.9, Volt 0.2.18, Laboratory 0.2.14
  and reviewed Mastermind sources. Laboratory 0.2.15 then verified the new
  Wyvern release as a downstream consumer.
- Gryphon 0.1.13 passed native AMD64 registration and rollback, native ARM64
  runtime checks, consumer restart continuity and recovery of the scoped archive.
  The publisher verified both signed architectures and the public Part 12 report.
- The Saturn 0.2.21 candidate pins Servitor 0.6.31 and Gryphon 0.1.13. Its
  release contracts reference Kernel 0.4.9 and Volt 0.2.18. Isolated package
  assembly verified the signed helper bytes and the bundle size limit. Saturn
  stable remains 0.2.20 during the final CI and exact signed OCI qualification.
- Hyperion 0.3.1 qualifies against Kernel 0.4.9. The signed MSI and portable ZIP share the exact executable. Native qualification covered first install, both update paths, rollback package retention and migration of 12 Windows test profiles from the signed Neptune 0.2.5 bridge.
- Keep Windows sync and Linux backup identities distinct. Existing Saturn
  registrations, previous signed package identities and compatibility unit
  names remain valid during the transition. General release gates use the
  reviewed source commit and catalog digest.
- Kernel, Volt, Chronos and Laboratory restore pending browser enrollment
  hints with the same request ID.

## Candidates awaiting release acceptance

| Candidate | Missing release evidence |
| --- | --- |
| Saturn 0.2.21 | The source-bound Package 8 review binds all 101 conditional cases and 35 changed runtime inputs. Stage 13 recorded 2,094 passes. A Windows release build processed 53.02 files/s and verified 1,040 files after restart. Current-source CI and exact final signed OCI acceptance are pending. |
