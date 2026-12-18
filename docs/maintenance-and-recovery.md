# Two failures during a maintenance window

December 2026 · Linux, Windows, Docker, PostgreSQL and systemd

After patching a file server, I could log in and connect to Samba. The USB disk holding database replicas and a live application library was missing. I also had alerts about earlier PostgreSQL jobs. I needed to determine which data was accessible and whether the overnight backups had actually failed.

## When a share answers but the disk is missing

The first clue was the filesystem behind the storage path. It belonged to the internal system disk. A backup written there could appear successful and then disappear from view when the external disk returned.

| Test | Observation | Decision |
| --- | --- | --- |
| Compare the previous and current boot journals | The previous boot detected the drive immediately. The new boot had no disk to mount. | Investigate USB detection before changing the filesystem configuration. |
| Resume the USB hub | The kernel repeatedly failed to enable the port. | Avoid resetting a controller shared with the remote network adapter. |
| Boot the previously working kernel once | The device was still absent. | Keep the patched kernel as the default. |
| Shut down fully, then power on | The patched kernel detected the drive and mounted the expected filesystem read-write. | Check the storage probe, backup directories and client sessions. |

The cold start restored service. I could not isolate the cause to firmware, controller or device. For future copy jobs, the important check is whether the expected filesystem is mounted at the destination.

## Reconstructing the backup timeline

The journal showed three consecutive daily dumps followed by successful off-host transfers. The newest of those dumps was visible on the replica. That run finished before the later storage outage.

The monitoring worker also read the time each one-shot service last exited. After reboot those fields were empty. That made a missing runtime timestamp a likely source of the alerts. I observed separate persistent success markers for backup and replication. I still need to confirm that the worker reads them across a reboot and that a new failure takes precedence over an older success.

[Monitoring design and tests](incident-monitoring.md) · [Isolated restore results](backup-and-recovery.md)

## Moving a library with a fallback

Earlier in December I moved a media catalog’s underlying files to the external disk. A checksum-based dry run compared 150 files with zero transfers or deletions pending. I verified both container mounts were read-only, renamed the old directory and downloaded an item through the application before removing the old copy. That recovered 87 GiB on the internal disk.

This also gave the external disk a second role. The library is live data excluded from scheduled replication. Losing the disk would interrupt the catalog even if the database server stayed healthy. The successful download established file access. Browser emulation still needs a separate playback test.

## Verifying an application upgrade

After updating Docker Desktop I checked the engine, both previously running virtual machines and all 11 expected containers. Seven containers had health checks. I upgraded Portainer, Uptime Kuma and Jellyfin individually.

The first Jellyfin check showed a healthy container still running the previous build. I redeployed the stack and checked the binary version, server identity and watched media directories. I also recreated the configuration archives with Linux tooling after a Windows archive check failed. Both new archives could be listed successfully. An isolated application restore and client playback test remain separate checks.

## An application and database migration

On December 18 I upgraded Immich to v4, verified compressed backup copies and moved its retired PostgreSQL 14 database to a new PostgreSQL 18.7 volume through the application's recovery workflow. The application returned online and the new vector extensions were verified. I retained the old volume and scheduled a maintenance review instead of deleting it immediately. The upcoming timer activation and SQL rollback test passed; end-to-end client verification, actual scheduled delivery and independent photo recovery remain open. [Read the migration case study](immich-database-migration.md).

[Architecture](architecture.md) · [Portfolio](../README.md)
