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

## What changed for each machine

**Debian storage server.** I brought an older laptop back into practical use and combined its existing hard drive with external USB storage for about **1 TB of nominal capacity**. Samba made the storage available across the lab. I used an ext4 filesystem and a UUID-based mount, then verified the share after a reboot. I added 5 GHz Wi-Fi, investigated later disconnects, and wrote a scheduled storage health check. The machine now hosts shared files and receives PostgreSQL backups from a separate Ubuntu VM.

**Windows mini PC.** Docker Desktop, Compose and Portainer became my tools for running and inspecting services I use regularly. Jellyfin and ErsatzTV give me on-demand playback and a channel guide through one client. Immich provides photo uploads and browsing, and RomM catalogs a shared game collection. RomM processed 104 entries across 12 platform folders using read-only SMB storage. Its library and metadata worked, while browser game requests returned HTTP 404. Separating the catalog from the original files avoided copying the collection onto the container host.

**Ubuntu VM.** I built a FastAPI and PostgreSQL application behind Nginx, then expanded it from a telemetry dashboard to a service directory and incident history. Hyper-V kept the server separate from the Windows host’s daily workloads. I used SSH, Bash, Python and systemd to administer it and schedule operations, and MkDocs to publish the procedures. Testing a backup restore on an isolated database checked whether that process could actually recover data.

**Bazzite handheld.** I used an Ally X as a daily-use Linux test machine, from remote SSH access and Steam Gaming Mode to EmuDeck, controller behavior and plugin configuration. I kept a bootable fallback through an OS upgrade, restored joystick lighting with an alternate plugin, and recorded where ROM detection, controller input and compatibility trials broke down. These gave me more practice with reversible changes and per-application verification.

## Skills I can apply to infrastructure work

- **Host and VM administration:** Hyper-V provisioning and networking, isolated Active Directory and DNS, Debian and Ubuntu services, SSH, and Linux storage.
- **Container and application support:** Compose, Portainer, SMB-backed storage, Nginx, FastAPI, and tracing failures across host, network, application, and database layers.
- **Automation and verification:** PowerShell for media organization and remote administration workflows, Bash and systemd for jobs, Python and PostgreSQL for monitoring, and Git and MkDocs for documenting repeatable work.

## Reliability in daily use

By early December, I hadn’t noticed an issue with the Debian file server in over a month. The mini PC’s apps had also been steady for several weeks. The last local app failure I remember was Immich in early November. I tracked intermittent Tailscale access separately because it affected reaching services remotely.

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
