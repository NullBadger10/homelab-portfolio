# December 18, 2026 — accomplishments

A full day of infrastructure administration, change management, recovery work and Linux client integration. The most significant result was a staged application and database migration, followed by a centralized maintenance review pilot and a cross-platform administration session.

## 1. Infrastructure and database administration

- Identified the legacy PostgreSQL 14 instance in a self-hosted Immich container stack while the separate infrastructure dashboard database already ran 18.7.
- Checked capacity, container health and data mounts; preserved Compose/environment configuration and created **two independently verified pre-change compressed backups** (approximately 37 and 34 MiB), replicated to separate Debian storage with archive integrity and byte checks.
- Upgraded Immich and its machine-learning service from 3.4.0 to 4.0.0, adding persistent server cache storage.
- Migrated PostgreSQL 14.19 to 18.7 via a logical restore into a fresh volume, not an in-place major image-tag change. Verified the restored application UI was online and queried the upgraded extensions: VectorChord 1.5.0, pgvector 0.8.7 and earthdistance 1.2.
- Retained the retired database volume and compatible recovery approach; the two active database instances now use 18.7 but remain independent. Existing media storage and unrelated services were not migrated.
- Reviewed the media replica dry run; the pending synchronization and full independent recovery remain unverified.

[Application and database migration case study](immich-database-migration.md)

## 2. Automated maintenance lifecycle

Implemented a persistent one-time systemd timer on the central Linux application server to add a deduplicated planned-maintenance warning to the dashboard database after stabilization. Verified the enabled timer's next activation and tested the SQL insert with rollback. No destructive job was added. Actual scheduled execution, GUI delivery and reboot persistence are still open. This replaced reliance on a separate reminder alone.

## 3. Cross-platform administration and client integration

- Configured five SSH aliases (including a ProxyJump route), diagnosed a wrongly named OpenSSH configuration file, and verified transfers to two Linux targets.
- Located the correct active central storage directory, copied two files to central storage and the handheld's internal SSD, and preserved the existing read-only library configuration.
- Integrated five native Linux applications as non-Steam shortcuts and verified controller-first gameplay. Used checksums, symlinks, launcher inspection and a permission correction to resolve issues without unnecessary compiler installation.
- Paired a Moonlight client with an Apollo host and verified video/audio; deferred the workflow because display focus and mouse capture were disruptive.
- Configured a separate frame-generation experiment; comparative gameplay testing remains pending.

[Linux client integration case study](linux-client-integration.md)

## 4. Documentation and cumulative progress

Updated public and private Git documentation and successfully built and deployed the internal MkDocs site during two publication rounds. The evening deployment returned HTTP 200 for six tested pages.

This work builds on the earlier Windows/Hyper-V, Ubuntu application server, Debian storage, AD lab, media system, backup automation and incident-monitoring projects. The prior approximately 700-record independent PostgreSQL restore remains a separate milestone, not evidence of full host recovery today. The December 17 maintenance window covered host updates, storage recovery and backup-monitoring investigation; those achievements are not relabeled as today's work.

[2026 Year in Review](year-in-review-2026.md)

## Pending verification

Post-migration client and photo-original checks, new PostgreSQL 18 backup/replica, independent media recovery, actual timer execution and monitoring closure, and additional client configuration remain follow-ups. Hardware and DNS/service migration proposals were planning, not deployed changes. This summary excludes private identifiers, internal paths, credentials, and game data.
