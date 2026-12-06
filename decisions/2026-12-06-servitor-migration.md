# Servitor host and backup service migration

## Decision

Servitor becomes the Linux host product. Its privileged process owns the Updater lifecycle and its unprivileged process owns the Neptune Linux backup, mirror, reader and policy execution. Neptune Windows keeps its existing repository and sync protocol. The approved transition renames the repository and active contracts after the signed bridge is qualified.

## In-place adoption

- Take the incumbent installation and host-operation locks. Preserve installed binaries and systemd definitions for rollback. The first backup handoff runs the byte-exact incumbent worker under `servitor-backup.service` and checks the same durable client identity through the scoped Unix socket.
- Preserve per-project tokens, identifiers, scopes, schedules, revisions, SQLite state, queued archives, Mastermind generation receipts and expected namespaces. A resumed upload uses the original run key and Saturn offset. Preserve archived `.exorecovery` formats and keys for existing host recovery sources.
- Keep the existing local socket and service aliases during consumer migration. Publish and verify the signed Servitor bootstrap and repository move before switching package pins. Verify mixed versions through the service UI, the host CLI and both recovery flows. Remove aliases after supported hosts and consumers have migrated.
- The operator switches Kernel Register keys after upgrading the consumers. Installed Servitor continues using the existing scoped principal and credentials during the transition.

## Release boundary

Qualify amd64 and arm64 payloads, the systemd handoff and boot after interruption, a suspended upload and rollback with no duplicate execution. Verify new signed releases and historic immutable downloads through the actual repository rename. Existing reports and published evidence stay as authored.
