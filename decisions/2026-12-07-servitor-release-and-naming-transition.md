# Servitor host transition

Servitor owns Linux host installation, verified updates and the local backup
worker. Hyperion owns Windows synchronization. Saturn remains the authority for
backup and synchronization registrations and receipts.

## Release families

An installed host must be able to reach a bridge through the tag family it
already recognises. The bridge reads stable versions from both tag families
and preserves signature verification and exact dependency pins. Consumer CI
qualifies the bridge and the canonical artifact before a new tag becomes
latest. Earlier tags and signatures remain addressable.

## Host and storage identity

An adoption must preserve the existing client identifier, credential files,
project bindings, durable queue and upload idempotency keys. Change the name of
the running service and install the verified worker without creating a second
writer or another Saturn registration. Test pause, resume, restart and
rollback against the same registration before release.

The operator-facing names are Servitor and Servitor Backup. Older socket
paths, API names, installer inputs and archive scopes remain available wherever
previously issued consumer releases or recovery archives still require them.

## Qualified releases

Installations that still select the previous tag family can reach the signed
bridge [Servitor 0.6.26](https://github.com/psewdon1m-exocortex/servitor/releases/tag/updater-v0.6.26).
The bridge preserves the adopted backup alias during repeated host preparation.
The canonical signed release is [Servitor 0.6.27](https://github.com/psewdon1m-exocortex/servitor/releases/tag/servitor-v0.6.27).
Previously issued installers can still authenticate the compatible artifacts.

Keep a browser enrollment operation recoverable when its heading changes. The
client reads saved hints from either naming generation and preserves the same
request ID. Saturn and Servitor continue to own the actual registration and job.
