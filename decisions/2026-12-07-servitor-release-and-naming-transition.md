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
