# 2026 Homelab Year in Review

Reviewed December 6, 2026. This is a year-to-date summary.

The lab started with Windows infrastructure practice and grew into a small environment I actively operate. Hyper-V hosts the Windows and Linux lab workloads, Debian provides shared storage, and a container host runs media and photo services. The most useful work was learning to verify changes and recover services, then documenting the steps so I could repeat them.

## What I built and verified

| Area | Result |
| --- | --- |
| Windows administration | Built a Windows Server domain on an isolated Hyper-V network. Verified domain controller services, DNS, a Windows 11 domain join, and the client secure channel. |
| Linux and storage | Set up Debian file sharing and persistent removable storage. Verified that storage remounted and file sharing worked after reboot. |
| PostgreSQL recovery | Automated validated dumps and off-host replication. Restored a replicated archive to an isolated database and verified approximately 700 records. |
| Monitoring and operations | Built a FastAPI and PostgreSQL dashboard with host telemetry, service navigation, and incident history. Added scheduled checks and recorded recovery outcomes. |
| Media services | Used Jellyfin and ErsatzTV for the local library and a channel guide. Built a remote-friendly Fire TV grid with direct shortcuts between the custom and stock screens. |
| Documentation and rollback | Published an internal MkDocs site and kept dated runbooks and incident reports. Retained a bootable fallback during a handheld Linux upgrade. |

## Timeline

- **Early 2026:** Practiced Hyper-V and Windows Server administration. The more detailed runbooks start in October.
- **October:** Established the core Linux, storage and container services. Tested database recovery, published the internal documentation, and investigated Wi-Fi and media upload incidents.
- **November:** Deployed the updated operations dashboard, added isolated Active Directory infrastructure, and verified cellular access to selected services through Tailscale.
- **December 1–6:** Documented the handheld Linux upgrade and rollback, continued per-game validation, and completed the Fire TV dashboard and its operational notes.

## What remains open

The next steps are end-to-end client DNS and internal HTTPS validation, a scoped Group Policy test, a controlled outage test for recovery automation, and a complete independent photo recovery exercise. The Fire TV layout is in daily use while I monitor startup and wake behavior.

## Project details

- [PostgreSQL backup and recovery](backup-and-recovery.md)
- [Monitoring and incident tracking](incident-monitoring.md)
- [Infrastructure architecture](architecture.md)
- [Fire TV media dashboard](fire-tv-dashboard.md)
