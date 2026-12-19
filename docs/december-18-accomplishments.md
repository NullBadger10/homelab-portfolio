# December 18, 2026 — Infrastructure Administration and Change Management

A full day of hands-on infrastructure work across Windows, Linux, Docker and PostgreSQL, following the December 17 maintenance window. The main achievement was a recovery-oriented migration of a live self-hosted application, followed by a centralized maintenance automation pilot, remote administration improvements and documentation.

## Outcomes at a glance

| Project | Verified outcome | Verification boundary |
| --- | --- | --- |
| Immich application upgrade | Application and machine-learning service upgraded to 4.0.0; UI online | Full post-upgrade client checks outstanding |
| PostgreSQL migration | Dedicated database restored from 14.19 into fresh 18.7 volume; extension versions confirmed | New post-migration dump/replica verification pending |
| Backup integrity | Two pre-change backups validated and copied to separate physical storage | Independent recovery of all photo originals untested |
| Maintenance lifecycle | Persistent systemd timer enabled; SQL insert/rollback test passed | Actual scheduled warning delivery and reboot persistence untested |
| Remote administration | Five OpenSSH aliases configured, including a jump host; SSH/SCP verified to two Linux targets | Other aliases configured, not all individually exercised that evening |
| Linux client administration | Five native packaged applications launched and exercised in their intended client environment | Full regression and save recovery not tested |
| Documentation | Public and private repositories updated; internal site rebuilt and deployed twice | Six endpoints returned HTTP 200 during evening verification |

## 1. Resolve the legacy database dependency

The lab runs two independent PostgreSQL databases. One powers a custom infrastructure dashboard on an Ubuntu VM. The other belongs to a containerized photo application on a Windows Docker host. The security review identified that the application database still used PostgreSQL 14 even though the dashboard already ran 18.7.

I chose to retire the unsupported database major version without merging these independent databases, modifying photo originals, or taking unrelated services offline. This was not an update to the dashboard database.

### Recovery-first preparation

Before changing the application, I separated the database volume, media storage, cache, and application configuration in my inventory. I checked filesystem and host capacity, the original four healthy containers, and the identity and read/write status of the backup filesystem.

- Created a pre-application-upgrade database export (approximately 37 MiB displayed).
- Verified its compressed archive integrity and byte-for-byte comparison with the replicated copy on separate Debian storage.
- Preserved the Docker Compose and environment configuration.
- Confirmed that the existing Samba-backed media and Valkey service could remain unchanged.
- Planned the application upgrade and database migration as two distinct change stages.

The backup destination is a separate physical computer from the Docker host. However, the photo originals and their replica remain on disks attached to one storage server. This is not an off-site backup or a proven whole-system disaster-recovery solution.

### Stage A — upgrade the application

I upgraded Immich and its machine-learning service from 3.4.0 to 4.0.0, including a named persistent cache volume. I verified that the application UI reported online before proceeding with the database work.

After the application change, I created a second backup (approximately 34 MiB displayed) under the new version. The archive was independently checked for integrity and compared with the copy archived to Debian. This gave me both a pre-application-change recovery point and a pre-database-change recovery point.

### Stage B — migrate PostgreSQL

The upstream automated migration workflow targeted a later major version. To standardize the running database versions on PostgreSQL 18, I used a logical backup and restore, rather than changing the major image tag on the original data directory.

1. Validated Compose configuration and the new database mount.
2. Stopped the affected application services while preserving unrelated workloads and media storage.
3. Initialized a fresh PostgreSQL 18.7 database volume.
4. Restored the verified v4 backup through the application's recovery workflow.
5. Observed the application return online and queried the installed PostgreSQL extensions.
6. Kept the inactive original database volume available until a controlled retirement review.

| Component | Before | After |
| --- | --- | --- |
| Immich and machine learning | 3.4.0 | 4.0.0 |
| PostgreSQL | 14.19 | 18.7 |
| VectorChord | 0.4.3 | 1.5.0 |
| pgvector | 0.8.1 | 0.8.7 |
| earthdistance | 1.1 | 1.2 |
| Server cache | Not persistent | Separate named volume |
| Original database volume | Active | Inactive; retained |
| Media store and Valkey | Existing | Unchanged |

Both active database instances now run 18.7 while remaining separate. This addresses the legacy dependency finding and demonstrates application-backed database recovery across major versions. It does not establish that every user-facing feature or every original media file has been recovered. See the [database migration case study](immich-database-migration.md) for the change and rollback boundaries.

## 2. Extend operations with scheduled maintenance

I wanted the Command Center to track planned infrastructure maintenance instead of relying only on a separate personal reminder. I used the existing PostgreSQL incident history and systemd scheduling to create a small maintenance pilot.

```mermaid
flowchart LR
    Timer["Persistent systemd timer"] --> Job["One-shot maintenance service"]
    Job -->|Deduplicated warning| DB[("PostgreSQL incident database")]
    DB --> API["Read-only dashboard API"]
    API --> UI["Command Center"]
    UI --> Review["Manual review and approval"]
```

The timer was configured to request review of the retired PostgreSQL resources after a stabilization period. The service adds a uniquely keyed warning to the existing incident model. Planned maintenance uses a warning temporarily because the application does not yet have a dedicated maintenance lifecycle table.

- Enabled the persistent one-time timer and inspected its next activation.
- Tested the database insert inside a rolled-back transaction.
- Structured the warning to avoid duplicates and remain until manually resolved.
- Kept deletion outside the automation; the operator must verify backup and recovery evidence before approving retirement.

The actual scheduled activation, dashboard presentation and persistence through a reboot still need validation. No automatic deletion or notification delivery was implemented.

This extends the earlier [automated incident-monitoring project](incident-monitoring.md) into a controlled maintenance lifecycle: prepare, back up, migrate, validate, schedule follow-up and retire deliberately.

## 3. Storage reliability and network administration

The database work also required checking the underlying Debian storage. A media replica dry run reported 14 pending regular files, approximately 15.8 MB out of a roughly 40 GB comparison. A non-deleting synchronization was planned but its completion was not captured; I do not treat the media replica as fully verified.

The evening remote administration work streamlined access from my Windows workstation to the three Linux/Windows roles and a private Hyper-V guest:

- Configured five OpenSSH aliases and preserved a ProxyJump route to the isolated network.
- Diagnosed why an OpenSSH configuration saved with a text extension was ignored, inspected the resolved configuration, and verified SSH/SCP access to two Linux targets.
- Distinguished local hostname resolution from external DNS lookup; the SSH aliases use explicit destinations.
- Diagnosed an obsolete storage path after a transfer failed, found the active directory, and successfully copied files to the server and Linux client.
- Left the existing read-only application catalog and client storage architecture unchanged. A new catalog scan was not verified.

These tasks reinforced a useful distinction between connectivity, correct file paths, application access and end-to-end client validation.

## 4. Linux client administration and testing

I used the Bazzite handheld as another practical Linux endpoint. I integrated five native packaged applications into its existing graphical application library using freedesktop launchers, working directories, symbolic links and standard executable permissions.

One packaged application incorrectly reported that it needed to be built; inspecting its shell launcher and checking the binary's permissions showed that the executable already existed. Fixing its execute bit was enough. I used a transient systemd user service to collect diagnostics remotely, verified a required input file by SHA-256, and tested all five applications in their intended controller-first environment. No emulator paths were changed.

I also evaluated a Moonlight/Apollo remote-display workflow. Video and audio reached the client, but host display focus and input capture made it inconvenient for daily use. I deferred further integration rather than labeling it production-ready. A graphics-profile experiment was configured, with comparative measurements still pending.

This work is included for the transferable Linux administration and troubleshooting skills, not as a benchmark or game-development project. [Client integration case study](linux-client-integration.md).

## 5. Documentation, change control and project direction

I maintained separate Git repositories for internal operational instructions and this sanitized public portfolio. The internal documentation portal was built and published twice during the day. After the evening deployment, six tested routes returned HTTP 200, including the homepage, dated change record, annual review and project pages.

The revised annual and project records preserve version transitions, duplicate/retirement safeguards and outstanding verification, rather than replacing earlier historical evidence. See the [2026 year in review](year-in-review-2026.md) and [infrastructure architecture](architecture.md).

### Relationship to earlier milestones

The December 17 maintenance window involved updating hosts and containers, recovering the missing USB storage and reconstructing successful backup and replication jobs from journal evidence. Those are prior-day achievements, not relabeled as December 18 work. The earlier isolated restoration of approximately 700 database records also remains a separate milestone. These projects collectively informed today's migration strategy.

[Maintenance and recovery case study](maintenance-and-recovery.md) · [Backup and recovery](backup-and-recovery.md)

## Follow-up and verification boundaries

| Priority | Remaining work |
| --- | --- |
| Database recovery | Validate a newly generated PostgreSQL 18 backup and replicated archive, confirm sample account/album and search behavior, and keep the original volume until manual retirement approval. |
| Media durability | Verify pending replica changes and sample originals/videos, test independent recovery, and review earlier backup listing gaps. |
| Monitoring | Verify scheduled maintenance execution and dashboard presentation, and validate persistent backup status indicators across a reboot and controlled failure. |
| Security | Review firewall and remote exposure, update isolated Windows guests, and verify a scoped Active Directory policy and internal client DNS before infrastructure-wide changes. |
| Administration | Make repeated post-maintenance checks more repeatable and maintain versioned documentation. |

Hardware, additional service migrations and DNS filtering were evaluated as future work, not deployed changes.

The most meaningful result was a recovery-oriented major-version application migration with concrete validation evidence and a retained rollback path, followed by a practical maintenance automation improvement. The remaining work is deliberately recorded so that an online UI, healthy service, or backup timestamp is not confused with complete recoverability.
