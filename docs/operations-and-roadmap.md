# Operations, Reliability and Project Roadmap

**Last reviewed December 18, 2026**

I administer a small multi-device environment with a Windows virtualization and application host, an Ubuntu server for a custom Command Center, and Debian network storage. A separate Linux handheld is a client administration environment, not a production server. The design makes it possible to practice application operations, database recovery, identity, networking and automation against services I actually use.

[Architecture](architecture.md) · [December 18 accomplishments](december-18-accomplishments.md) · [2026 year in review](year-in-review-2026.md)

## System roles and current work

| System | Responsibilities | Operational considerations |
| --- | --- | --- |
| Windows virtualization and container host | Hyper-V guests; Docker Desktop; Portainer; Immich, Jellyfin, ErsatzTV, RomM and Uptime Kuma | Application and monitoring workloads share one host. Unattended post-reboot container startup needs testing. |
| Ubuntu application VM | Nginx, FastAPI, PostgreSQL 18.7, Command Center, MkDocs and systemd-managed jobs | Dashboard and monitoring depend on the physical Windows host. Maintain separately from the Immich database. |
| Debian storage server | Samba, ext4, persistent mounts, backup replicas and photo/media storage | Internal and external disks share one host. A successful share connection does not prove the intended disk is mounted. |
| Isolated Windows Server and Windows client | Active Directory, DNS, domain join and Group Policy practice | Private virtual network; verify guest updates and test a scoped policy before considering broader changes. |
| Linux client | Atomic OS management, SSH administration, application packaging and validation | Client use and local storage are separate from core infrastructure. |

## Service portfolio

| Service | Purpose | Evidence and limitations |
| --- | --- | --- |
| Command Center | Self-developed infrastructure visibility and operations portal | REST API, telemetry, inventory, maintenance and incident history; six unattended checks on a five-minute schedule. |
| PostgreSQL backup pipeline | Database resilience | Scheduled dumps, off-host replication over SSH/rsync, integrity and isolated restore verification of ~700 records. A full host recovery is not established. |
| Immich | Personal photo/video management | Upgraded app 3.4.0 to 4.0.0, dedicated PG14 to 18.7; UI and extensions verified. Newly generated backup and independent photo recovery remain open. |
| Uptime Kuma | Service availability | Monitors services and receives storage health reports. Host-level monitor dependency and controlled Down/Up validation remain. |
| Jellyfin / ErsatzTV | Media delivery and scheduled channels | Shared read-only media and application-managed program guide; client tests after changes remain separate from container health. |
| RomM | Network-backed catalog | Verified read-only mounts and catalog download; earlier browser playback failure remains a separate application issue. |
| Documentation portal | Versioned technical procedures | MkDocs built and served by Nginx. Dated field notes, runbooks and case studies; deployments verified by HTTP requests. |

## Recovery and reliability practices

- Verify the expected filesystem before transferring backups, rather than checking only that a directory exists.
- Separate application data, configuration, media, cache and backups. Preserve original data during a major database migration.
- Prefer staged and reversible changes, comparing health output with actual application behavior.
- Maintain both backup and replication status, and distinguish missing evidence after reboot from an observed transfer failure.
- Measure recovery by restoring and checking data, not just by successful backup jobs.
- Use manual approval for destructive retirement and scheduled reminders to track planned work.

Recent examples include a checksum-verified library move recovering 87 GiB, recovery of USB storage after a reboot, reconstruction of successful transfers from journal entries, and the Immich/PG18 logical restoration. [December maintenance](maintenance-and-recovery.md) · [Application migration](immich-database-migration.md).

## Next priorities

| Area | Planned validation or development |
| --- | --- |
| Storage and data protection | Test independent recovery of media originals, validate a fresh PostgreSQL 18 dump and replica, verify mount identity, and protect against failure of the shared physical host. |
| Maintenance automation | Observe the maintenance timer activation and dashboard warning; introduce a dedicated planned-maintenance lifecycle instead of using an incident warning permanently. |
| Network security | Review router and host firewall exposure, confirm off-LAN access only where intended, and validate client DNS with UDP/TCP before changing resolver configuration. |
| Systems administration | Verify Windows domain guest updates, normal domain-user login and scoped Group Policy; document the test and rollback. |
| Monitoring | Exercise a controlled storage/watchdog failure, verify the persistent success indicators across reboot and make post-maintenance checks repeatable. |
| Career development | Extend Bash, PowerShell and Python automation, build a reproducible small infrastructure project and practice cloud networking with cost safeguards. |

These are proposed follow-up projects, not completed deployment claims. Configuration values, internal endpoint details and authentication data are deliberately kept in private runbooks.
