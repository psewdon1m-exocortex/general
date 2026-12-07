# Exocortex General

Engineering standards for the independently released services and clients in
Exocortex. Start with the authority index, then follow the guides for the
change you are making.

[Specification](PART_00_SYSTEM_UNIFICATION_SPECIFICATION.md) · [Release matrix](RELEASE_MATRIX.md) · [Releases](https://github.com/psewdon1m-exocortex/general/releases)

## Documentation

| Work | Guides |
| --- | --- |
| Design an interface or workflow | [Interface and interaction](PART_01_INTERFACE_AND_INTERACTION_UNIFICATION.md), [operator workflows](PART_10_SERVICE_AGENTS_UI_AND_OPERATOR_WORKFLOWS.md) |
| Observe a system or recover data | [Observability and audit](PART_02_OBSERVABILITY_AUDIT_AND_LOG_EXPORT.md), [backup and recovery](PART_03_BACKUP_AND_RECOVERY.md) |
| Install or release a service | [Bootstrap and deployment](PART_04_BOOTSTRAP_AND_DEPLOYMENT.md), [CI and releases](PART_05_CI_RELEASES_AND_LOCAL_UPDATES.md), [acceptance checklist](PART_06_UNIFIED_ACCEPTANCE_CHECKLIST.md), [initial deployment](PART_11_INITIAL_MULTI_SERVICE_DEPLOYMENT.md) |
| Review access and exposure | [Security and exposure](PART_07_SECURITY_AND_EXPOSURE_CONTROL.md), [search visibility](PART_08_SEO_AND_GEO.md) |
| Integrate a host dependency | [Service lifecycle](PART_09_SERVICE_AGENTS_DEPLOYMENT_AND_LIFECYCLE.md), [host dependencies](PART_13_HOST_DEPENDENCIES_AND_EXTENSION_GUIDE.md) |
| Check release evidence | [Known deployment and operations problems](PART_12_KNOWN_DEPLOYMENT_AND_OPERATIONS_PROBLEMS.md), [decisions](decisions/) |

Servitor provides Linux host lifecycle and backup. Hyperion is the Windows
synchronization client. Saturn holds backup and synchronization registrations,
while Kernel publishes discovery and Volt stores referenced values. Project
documentation defines each component's concrete procedures.

Changes to the engineering contract are pinned by commit in consumer CI.
Released software remains independently versioned and is consumed through exact
verified pins.
