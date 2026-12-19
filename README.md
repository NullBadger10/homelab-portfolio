# Homelab | Infrastructure Engineering Portfolio

A multi-device homelab built to develop practical skills in systems administration, virtualization, automation, monitoring, and disaster recovery.

I use this environment to build useful services, troubleshoot infrastructure problems, automate repetitive tasks, and validate recovery procedures.

## December 2026 field notes

[**December 18 accomplishments**](docs/december-18-accomplishments.md) — full-day overview of the application/database migration, maintenance automation, remote administration and Linux client projects.

[How I diagnosed backup alerts after a reboot](docs/maintenance-and-recovery.md) · [Monitoring design](docs/incident-monitoring.md) · [Year in review](docs/year-in-review-2026.md)

A maintenance window exposed two problems that looked related. A USB disk disappeared during startup, and the monitoring service lost the timestamps it used to judge earlier backup runs. I traced the scheduled jobs in the journal, checked the replica and tested two kernels before recovering the storage.

The December 18 application and database migration also standardized both active PostgreSQL instances on 18.7 while retaining the retired database volume for recovery. [Read the migration case study](docs/immich-database-migration.md).

The same day I standardized remote administration and integrated five native Linux applications on a handheld. [Cross-platform administration case study](docs/linux-client-integration.md).

## Current environment

Three core systems provide virtualization, application services and storage. They are complemented by an isolated Windows domain lab and Linux client systems.

| Verified milestone | Result |
| --- | --- |
| Database recovery | About 700 records restored from an off-host PostgreSQL backup in an isolated test |
| Automated monitoring | Six conditions evaluated every five minutes with incident history |
| Database lifecycle | Two independent active PostgreSQL instances at version 18.7; old database volume preserved after Immich restore |
| Storage lifecycle | 150-file checksum comparison and successful application download before reclaiming 87 GiB |
| Windows administration | Windows Server 2025 domain controller, domain-joined Windows 11 client and verified secure channel |
| Change control | Git-managed documentation, explicit validation criteria and a scheduled maintenance review |

[**Operations, service inventory and roadmap**](docs/operations-and-roadmap.md) · [Architecture](docs/architecture.md)

## Infrastructure

| Component | Technologies | Purpose |
| --- | --- | --- |
| Virtualization host | Windows, Hyper-V, Docker | Virtual machines and containerized services |
| Application server | Ubuntu Server, Nginx, FastAPI, PostgreSQL | Dashboard, API, database, and backup automation |
| Storage server | Debian, Samba, ext4, SSH | Network storage and off-host backups |
| Monitoring | Uptime Kuma, Python, Bash, systemd | Service health and infrastructure telemetry |
| Identity lab | Windows Server 2025, Active Directory, DNS, Windows 11 | Isolated domain and client administration |

## Featured Projects

### PostgreSQL Backup and Disaster Recovery

Implemented scheduled PostgreSQL backups and replication to a separate physical computer.

- Automated custom-format database backups
- Archive validation and local retention
- systemd-triggered replication through SSH and rsync
- Restricted backup access
- Isolated test database restoration
- Verified recovery of approximately 700 records

**Remaining work:** Additional failure testing, remote retention verification, and recovery drills.

[Backup and recovery details](docs/backup-and-recovery.md)

### Infrastructure Dashboard

Built a web-based infrastructure dashboard using FastAPI, PostgreSQL, Nginx, and JavaScript.

- REST API endpoints
- CPU, memory, disk, and uptime metrics
- Remote Linux telemetry ingestion
- PostgreSQL-backed inventory and maintenance history
- systemd-managed application service

[Architecture overview](docs/architecture.md)

### Automated Infrastructure Incident Monitoring

Extended the dashboard with an unattended Python monitoring service, PostgreSQL incident history and recovery tracking.

- Six health checks for backup age, job results, telemetry freshness and disk utilization
- Five-minute `systemd` scheduling independent of the web browser
- Deduplicated open incidents with automatic recovery timestamps
- Read-only FastAPI endpoints and dashboard incident history
- Verified incident creation, deduplication and recovery using an isolated test table

[Monitoring architecture and verification](docs/incident-monitoring.md)

### Immich Photo Cloud and Database Lifecycle

Deployed Immich for self-hosted photo and video management using Docker and Debian network storage.

- Application services hosted in containers
- Photo originals stored on a separate Debian computer
- Automated transfer of database backup archives
- Mobile photo and video backup workflow

- Staged Immich 3.4.0 → 4.0.0 and PostgreSQL 14.19 → 18.7 separately, with two verified pre-change backups.
- Restored into a fresh database volume; verified online UI and vector extension versions while retaining the prior volume for recovery.
- Kept the dashboard database independent and standardized both active PostgreSQL instances on 18.7.

**Limitation:** Independent media recovery and post-restore client verification remain open. [Migration case study](docs/immich-database-migration.md).

### Scheduled Maintenance Automation

Implemented a persistent systemd timer and one-shot service that inserts a duplicate-protected planned-maintenance warning into the existing Command Center PostgreSQL database. The initial use case tracks retirement of the old Immich database after stabilization and validation.

- Verified next timer activation and tested the SQL insert in a rolled-back transaction.
- Preserved manual approval and backup/restore checks before any destructive operation.
- Actual timer execution, display and reboot persistence remain unverified.

[Maintenance lifecycle and December 18 results](docs/december-18-accomplishments.md#2-extend-operations-with-scheduled-maintenance)

### PowerShell TV Library Organizer

Developed a PowerShell workflow for organizing a television library.

- CSV-based move planning and auditing
- SHA-256 duplicate detection
- FFprobe integration
- Interrupted-operation recovery
- 272 media files organized

### Storage Administration and Monitoring

Configured persistent storage, cross-platform file sharing, and automated health checks using Samba, ext4, Bash, systemd, and Uptime Kuma. Recovered missing external storage after testing kernel and power-cycle behavior, then checked the mounted filesystem and application access. Investigated backup alerts against journal history and persistent success indicators.

[Maintenance and recovery case study](docs/maintenance-and-recovery.md)

### Fire TV Media Dashboard

Configured an ad-free Fire TV launcher for frequently used media apps, with Jellyfin as the playback client for an ErsatzTV channel lineup. Used ADB and Android activity logs to diagnose launcher handoffs and added a grid shortcut back to the stock interface.

[Fire TV dashboard case study](docs/fire-tv-dashboard.md)

### Self-Hosted Documentation Portal

Built a documentation portal using MkDocs Material and Nginx, integrated with the infrastructure dashboard.

### Windows administration and remote access

I built a private Hyper-V network, promoted a Windows Server 2025 domain controller and joined a Windows 11 client. I verified DNS and directory services, domain shares and the machine secure channel. A regular domain-user session and a scoped Group Policy test remain on the checklist.

I also tested the dashboard and photo application over a private overlay from a phone on cellular. The internal DNS pilot still needs a successful workstation query before I change client resolvers.

### Moving a live library

I moved 150 files between two storage devices, checked their contents with a checksum comparison and verified a download while the old path was unavailable. Removing the old copy recovered 87 GiB. [Storage and recovery decisions](docs/maintenance-and-recovery.md#moving-a-library-with-a-fallback)

### Cross-platform Remote Administration

Standardized OpenSSH aliases including a jump-host path to an isolated guest, verified SCP file transfers, and used terminal and service diagnostics to integrate packaged native Linux applications on a client. The focus is repeatable administration and troubleshooting, not gaming performance.

[Client integration case study](docs/linux-client-integration.md)

## Technical Skills

Linux administration, Windows, Hyper-V, Docker, PostgreSQL, Bash, PowerShell, Python, FastAPI, Nginx, Samba, SSH, rsync, Git, monitoring, backup, and recovery.

## Documentation

- [2026 Homelab Year in Review](docs/year-in-review-2026.md)
- [December 18 Accomplishments](docs/december-18-accomplishments.md)
- [Operations and Project Roadmap](docs/operations-and-roadmap.md)
- [Infrastructure Architecture](docs/architecture.md)
- [Automated Incident Monitoring](docs/incident-monitoring.md)
- [PostgreSQL Backup and Recovery](docs/backup-and-recovery.md)
- [Application and PostgreSQL Migration](docs/immich-database-migration.md)
- [Cross-platform Administration and Linux Client Integration](docs/linux-client-integration.md)
- [Maintenance and Recovery](docs/maintenance-and-recovery.md)
- [Fire TV Media Dashboard](docs/fire-tv-dashboard.md)

## Engineering Approach

My goal is to understand how infrastructure components interact, identify failure points, automate routine operations, document troubleshooting, and test recovery procedures.

This portfolio distinguishes verified implementations from planned improvements.
