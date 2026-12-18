# Recovery-oriented application and database upgrade

**December 2026 · Case study**  
**Technologies:** Docker Compose, PostgreSQL, VectorChord, pgvector, Linux, PowerShell, systemd, Samba, rsync

## Problem

A major release of my self-hosted photo application arrived while its dedicated PostgreSQL 14 database was already past upstream support. My infrastructure dashboard used a separate PostgreSQL 18 instance. I wanted to standardize the major version without merging the databases, moving the existing library, or taking unrelated services down.

## Change strategy

I split the work into two maintenance stages: application upgrade first, database migration second. I verified configuration, actual disk capacity, local and replicated compressed database backups, and the identity of the external backup filesystem. A media replica dry run identified a small set of pending files; full independent media recovery remains unverified.

The application was upgraded from Immich 3.4.0 to 4.0.0, adding a persistent server cache while retaining the existing application media and database volumes. I then generated another database dump under v4.

Rather than overwrite the old database or simply change its major image tag, I provisioned a fresh PostgreSQL 18 volume, retaining the prior volume for recovery. I validated the new mount, stopped the affected application services, brought up the new database and used the application recovery workflow to restore the verified v4 database backup against the existing media storage.

## Observed results

| Component | Before | After |
| --- | --- | --- |
| Immich | 3.4.0 | 4.0.0 |
| PostgreSQL | 14.19 | 18.7 |
| VectorChord | 0.4.3 | 1.5.0 |
| pgvector | 0.8.1 | 0.8.7 |

The new database initialized successfully and the application UI reported online after restoration. A SQL query confirmed the upgraded vector extensions. The old data volume remained present, and both active PostgreSQL instances now use 18.7. The independent dashboard database was not migrated.

This demonstrates application-backed database restoration into a new database major version and controlled change management. It does not establish complete recovery of the original photo files, all account/album relationships, mobile uploads, or host-level recovery. Those tests and verification of new PostgreSQL 18 backups remain follow-up work.

## Scheduled retirement

I added a one-time persistent systemd timer to schedule a maintenance warning in the existing dashboard database after a stabilization period. The insert was checked within a rolled-back SQL transaction and the upcoming activation was verified. The warning requests backup and functionality checks before retiring the old database; it does not automatically delete data. Actual scheduled execution and dashboard delivery remain to be observed.

This approach turns a one-off upgrade into a repeatable maintenance lifecycle: prepare, back up, migrate, validate, retain a recovery option, and retire deliberately.

[Backup and recovery](backup-and-recovery.md) · [Incident monitoring](incident-monitoring.md) · [Portfolio](../README.md)
