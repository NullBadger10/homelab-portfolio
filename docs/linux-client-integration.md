# Cross-platform administration and Linux client integration

**December 18, 2026 · Project field notes**

I used a Windows workstation to administer Linux systems, transfer files to a Debian server and integrate native applications into a Bazzite handheld. This followed the day's [database migration](immich-database-migration.md) and [maintenance and recovery work](maintenance-and-recovery.md).

## Approach and evidence

- Configured five OpenSSH aliases including a ProxyJump route for a private Hyper-V guest. Diagnosed an incorrectly named SSH configuration file; verified resolved configuration and completed SSH/SCP transfers to two Linux machines.
- Distinguished DNS lookup from local hostname resolution. Located the active Debian library directory after a transfer failed on an outdated path. Uploaded two archives to central storage and the handheld; the read-only RomM catalog source was unchanged, and a fresh scan was not verified.
- Integrated five native Linux game ports through freedesktop application launchers and non-Steam shortcuts, preserving the existing emulator setup. Reused packaged applications and verified gameplay in the intended controller-first environment.
- Diagnosed a misleading "build first" error by reading the launcher script and checking its executable bit. The prebuilt binary was present; a permission correction avoided installing a toolchain. Used a transient user systemd service to collect diagnostic output remotely.
- Verified an original ROM by SHA-256 and kept it unchanged using a symbolic link and separate patch selection.
- Tested Moonlight/Apollo streaming to a 16:9 handheld from an ultrawide workstation. Video and audio reached the client, but display focus and input capture made the workflow unsatisfactory. Deferred further work instead of claiming a production-ready experience.
- Installed a per-game frame generation profile for a separate graphics experiment; comparative gameplay and latency measurements remain pending.

## Results and limits

All five native ports played in Gaming Mode. Two NES ports offered widescreen presentation and the 3D port improved camera control. One required ROM selection again after restarting; some controller mappings and aspect-ratio preferences remain. Full playthroughs and save recovery were not tested.

The takeaway: verify the application in its actual operating environment. A successful connection does not establish usability, and an executable launch does not establish correct controls. Targeted fixes, repeatable configuration and clear verification boundaries make the next maintenance session easier.

This public case study excludes addresses, account names, credentials, internal paths, ROM files and save data.
