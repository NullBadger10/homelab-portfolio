# 2026 Homelab Year in Review

Reviewed December 18, 2026. This is a year-to-date review.

At the beginning of the year I was figuring out what I could build with hardware I already owned. I inventoried the machines and spare drives, started practicing Windows Server on Hyper-V, and kept looking for projects that would make the lab more useful to me. By December, an old laptop was serving files and receiving backups, a mini PC was running services I used regularly, and my gaming handheld had gone from Windows to Linux. The lab gave me work I could build, use, troubleshoot and improve throughout the year.

## From a barely usable laptop to a Debian server

I got the old laptop back to a workable keyboard-and-mouse setup, installed Debian, and set it up so I could administer it with SSH and Cockpit. Its existing hard drive and a spare USB drive provided roughly **1 TB of nominal storage** between them. I configured an ext4 mount by filesystem UUID, shared the storage through Samba, and verified that the USB mount and share were still accessible after reboot. That made the laptop a useful home for shared files, ROM copies and photo storage.

I added 5 GHz Wi‑Fi using a USB adapter and worked through driver, NetworkManager and routing settings. Later disconnects gave me a reason to add a watchdog and use systemd and Bash to check the storage itself. The USB drive also became the off-host destination for PostgreSQL backups from the Ubuntu VM. I restored a replicated dump into an isolated database and verified approximately **700 records**. By early December, I hadn’t noticed a problem with the Debian server for over a month.

## The mini PC and the services I use

The mini PC runs Docker workloads alongside Hyper-V. I used Compose and Portainer to manage services and learned to troubleshoot port bindings, persistent volumes, and networked storage as the stack grew.

- **Jellyfin and ErsatzTV** give me both a media library and a scheduled channel guide. The [Fire TV project](fire-tv-dashboard.md) put both daily workflows within easy reach of the remote.
- **Immich** lets me upload and browse photos using storage supplied by the Debian host. I tested a database restore and later restored Immich v4 into a new PostgreSQL 18.7 volume. The application returned online; independent recovery of the originals and additional client validation remain on the list.
- **RomM** catalogs my backed-up ROM files over a read-only share, with MariaDB and Valkey running alongside the app. It processed **104 entries across 12 platform folders** without duplicating the media onto the mini PC. The catalog and metadata work. Browser playback returned HTTP 404 and remains a follow-up.
- **Uptime Kuma** gives me service checks and receives storage status from the Debian host. The mini PC’s local apps were stable for several weeks by early December. The last local app failure I remember was Immich in early November. Intermittent Tailscale access was a separate remote-access issue.

## Ubuntu and Hyper-V gave me an application to own

I used Hyper-V to run Ubuntu Server without dedicating another physical machine to compute. On that VM I developed a dashboard with JavaScript, Nginx, FastAPI, Python and PostgreSQL. I built out telemetry, inventory, maintenance and incident history, then made the dashboard easier to use with a service directory and a redesigned interface. I used systemd to run services and scheduled checks, SSH to administer the hosts, and MkDocs and Git to make the procedures repeatable.

I also built a separate Windows Server and Windows 11 lab on an isolated Hyper-V network. I promoted a domain controller, verified AD and DNS services, joined the client, and checked its secure channel. That gave me a Windows infrastructure project alongside the Linux application and backup work.

## Replacing Windows on the Ally X

I didn’t enjoy Windows as the interface for a gaming handheld. In late June I wiped it from my 2024 ROG Ally X and installed Bazzite. Steam Gaming Mode gave me a controller-first experience, with a desktop available when I wanted to configure or troubleshoot something.

I set up EmuDeck, ROM and BIOS paths, and Steam ROM Manager. I used SSH from PowerShell, tried Decky plugins and appearance options, worked through controller and launcher behavior, adjusted handheld power settings, and experimented with Proton and game-specific graphics settings. The ROMs I keep on the Debian server also feed the RomM catalog on the mini PC. Automated emulator-save sync remains a separate project.

The handheld also gave me practice managing changes. I rolled back when a Bazzite update affected Wi-Fi settings, button behavior and power controls, then kept the known-good deployment pinned while moving to a later release. When joystick lighting stopped working as expected, I restored the effect I use with Colores. Earlier recompilation tests had ROM detection, controller, or latency problems. On December 18 I integrated five native ports and verified gameplay in Gaming Mode using upstream packages, checksums, launcher inspection and a targeted permission fix. Non-Steam streaming was tested but deferred due to input and display usability. [Client integration case study](linux-client-integration.md).

## From Command Prompt to cross-platform terminal work

I started with individual commands on Windows. PowerShell became where I organized files, moved data between systems, connected over SSH, and started making changes I could repeat. Switching between a local Windows shell, remote Bash, and an ADB session taught me to check the machine, shell, and path before I ran a command. That habit mattered when setting up VMs, working with container mounts, and deploying documentation.

I learned to pick a command for the question I needed to answer. I used `dig` and `Resolve-DnsName` to compare server-side DNS results with Windows client behavior, `ip` and `nmcli` to inspect networking, and `findmnt` and `df` to check storage. I used `systemctl` and `journalctl` to inspect Linux services and `curl` to validate a deploy from the client side. I edited configuration with shell tools and small Python scripts, then reviewed the changes with Git.

## What the three Linux systems taught me

- **Debian:** I went from getting a laptop usable at the keyboard to managing it remotely as a file and backup server. I learned to diagnose the difference between a host responding, a share showing up, and a client having permission to use it.
- **Ubuntu:** I learned to operate an application stack I’d built. I deployed the dashboard, traced requests through Nginx and FastAPI, worked with PostgreSQL, scheduled monitoring and backups, and published the docs.
- **Bazzite:** I worked with Linux as a daily driver. Coming from Windows, I configured Steam Gaming Mode, ROM and BIOS paths, emulators, and plugins. I also learned to inspect atomic deployments and roll back when an update interfered with the handheld’s controls and settings.

## What changed during December maintenance

I recovered 87 GiB by moving a library and verifying a download before retiring its old path. A week later, a reboot left the new disk unavailable while file sharing still answered. That changed how I check recovery. I now look for the intended disk, a usable file and a working client before closing an incident.

The same maintenance window exposed a gap in my PostgreSQL monitoring. I could reconstruct successful transfers from the journal even when the worker had lost its runtime timestamps. [The recovery case study](maintenance-and-recovery.md) covers both investigations and the tests still open.

On December 18, I addressed a legacy application database dependency identified during the security review. I created and validated two compressed backups with off-host copies, upgraded Immich from 3.4.0 to 4.0.0 and added a persistent cache, then restored the v4 backup into a new PostgreSQL 18.7 volume. I confirmed the application UI was online and queried the upgraded vector extensions. This standardized both independent database instances on 18.7 without merging them or replacing the photo originals. I preserved the old database so that retirement could be a separate approved change. [Migration case study](immich-database-migration.md).

I also integrated a persistent systemd maintenance timer with the existing incident database. The next activation and a rolled-back SQL insert were verified; the warning is intended to prompt manual backup and recovery review, not automatically delete the retired database. [Maintenance lifecycle](december-18-accomplishments.md#2-extend-operations-with-scheduled-maintenance).

I standardized five OpenSSH aliases, including a jump-host route, and verified file transfers to two Linux targets. [Administration case study](linux-client-integration.md).

[Full December 18 accomplishments](december-18-accomplishments.md) — including detailed database upgrade evidence, both verified pre-change backups, persistent maintenance timer and client integration.

## Skills I’m taking forward

I’d spent years troubleshooting enterprise application escalations. This work gave me more direct practice provisioning Hyper-V guests, running Windows and Linux services, managing Compose stacks, writing PowerShell and Bash automation, and developing with Python, SQL, FastAPI, and JavaScript. A few examples pull those skills together: I verified a Windows client’s secure channel after a domain join, traced RomM’s browser-playback failure beyond the storage layer, and recovered roughly 700 PostgreSQL records from an off-host backup.

I’m more comfortable taking a service through deployment, troubleshooting, verification, and recovery. The next practical checks are end-to-end client DNS and internal HTTPS, a scoped Group Policy test, a controlled watchdog recovery, and independent recovery of the Immich photo originals.

## Project details

- [Operations, service inventory and roadmap](operations-and-roadmap.md)
- [December 18 accomplishments](december-18-accomplishments.md)
- [Application and database migration](immich-database-migration.md)

- [PostgreSQL backup and recovery](backup-and-recovery.md)
- [Monitoring and incident tracking](incident-monitoring.md)
- [Infrastructure architecture](architecture.md)
- [Fire TV media dashboard](fire-tv-dashboard.md)
