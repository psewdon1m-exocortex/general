# Exocortex release matrix

The production set is Chronos, Gryphon, Hyperion, Kernel, Laboratory, Saturn,
Servitor, Volt, Window and Wyvern. General publishes the engineering
documentation. The source pinner uses exact tags and authenticated digests.

## Starting stable releases

GitHub releases verified at the start of the December 2026 integration work.

| Project | Observed stable/latest |
| --- | --- |
| Chronos | [`chronos-v0.2.9`](https://github.com/psewdon1m-exocortex/chronos/releases/tag/chronos-v0.2.9) |
| General | [`v0.0.2`](https://github.com/psewdon1m-exocortex/general/releases/tag/v0.0.2) |
| Gryphon | [`gryphon-v0.1.10`](https://github.com/psewdon1m-exocortex/gryphon/releases/tag/gryphon-v0.1.10) |
| Hyperion | [`hyperion-v0.3.0`](https://github.com/psewdon1m-exocortex/hyperion/releases/tag/hyperion-v0.3.0) |
| Kernel | [`kernel-v0.4.1`](https://github.com/psewdon1m-exocortex/kernel/releases/tag/kernel-v0.4.1) |
| Laboratory | [`laboratory-v0.2.8`](https://github.com/psewdon1m-exocortex/laboratory/releases/tag/laboratory-v0.2.8) |
| Saturn | [`saturn-v0.2.20`](https://github.com/psewdon1m-exocortex/saturn/releases/tag/saturn-v0.2.20) |
| Servitor | [`updater-v0.6.23`](https://github.com/psewdon1m-exocortex/servitor/releases/tag/updater-v0.6.23) |
| Volt | [`volt-v0.2.12`](https://github.com/psewdon1m-exocortex/volt/releases/tag/volt-v0.2.12) |
| Window | [`window-v0.0.6`](https://github.com/psewdon1m-exocortex/window/releases/tag/window-v0.0.6) |
| Wyvern | [`wyvern-v0.0.8`](https://github.com/psewdon1m-exocortex/wyvern/releases/tag/wyvern-v0.0.8) |

## Compatibility checks

- A consumer's build pin identifies the exact dependency tag, artifact and
  digest that passed its qualification. Check these together before publishing.
- Servitor's transition release is discoverable through the previously
  installed release selector. A canonical tag is qualified separately before
  selecting it as latest.
- Keep the Windows sync and Linux backup identities distinct. Existing
  Saturn registrations and Windows profiles remain readable across transitions.
- General is also pinned by its exact source commit and, where used, the
  published known-problem catalog digest.
