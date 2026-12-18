# PostgreSQL Backup and Disaster Recovery

## Objective

Protect infrastructure application data and practice recovery from database failure or data loss.

## Backup Workflow

1. A systemd timer starts the scheduled backup service.
2. A Bash script creates a PostgreSQL custom-format dump.
3. The archive is validated before finalization.
4. Successful completion triggers a separate replication service.
5. SSH and rsync transfer backups to an independent physical computer.

## Recovery Validation

Backups have been restored into isolated PostgreSQL databases without overwriting the production database.

A later recovery test verified approximately 700 restored records.

## December verification

I matched three scheduled backups to successful replication jobs in the journal and located the latest corresponding dump on the external disk. A later outage showed why the destination filesystem matters. A reachable server can still be missing the intended disk.

[Read the storage incident and monitoring follow-up](maintenance-and-recovery.md).

## Application database recovery exercise

On December 18 I restored a verified Immich v4 database dump from PostgreSQL 14 into a new PostgreSQL 18.7 volume and observed the application return online with upgraded vector extensions. The original database volume remained available for rollback. This is a separate recovery exercise from the earlier ~700-record isolated infrastructure database restore. Independent media recovery, sample linked-original validation and verification of the new scheduled backups remain open. [Migration case study](immich-database-migration.md).

## Technologies

- PostgreSQL pg_dump and pg_restore
- Bash
- systemd services and timers
- SSH
- rsync
- Linux file permissions

## Remaining Work

- Verify remote retention policy behavior.
- Validate persistent job timestamps through a reboot and verify a failed transfer still alerts.
- Test additional restore scenarios.
- Expand recovery testing to other applications.

Database-level restoration does not establish full virtual-machine disaster recovery.
