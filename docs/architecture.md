# Infrastructure Architecture

## Overview

The homelab combines Windows virtualization, an Ubuntu application server, and Debian network storage.

```mermaid
flowchart TD
    Host["Windows virtualization host"] --> Apps["Docker applications"]
    Host --> VM["Ubuntu application server"]
    Host --> Lab["Isolated Windows domain lab"]
    Apps -->|Shared files| Debian["Debian file server"]
    VM -->|Database replication| Debian
    Debian --> HDD["Photo originals and local archives"]
    Debian --> USB["Backup replicas and live library"]
    Apps --> Media["Read-only media on host storage"]
```

## Technical Design

- Hyper-V provides Linux virtualization on the Windows host.
- Docker runs application containers.
- Nginx serves the infrastructure dashboard and proxies API requests.
- FastAPI processes monitoring and inventory requests.
- PostgreSQL stores application data and telemetry.
- Debian provides shared storage and backup destinations.
- systemd manages Linux services and automated tasks.

## Operational Considerations

The Windows host runs both the dashboard VM and the container monitor. An outage of that host can remove both views at once. On Debian, separate disks protect against some storage failures while sharing the laptop and network. [December recovery case study](maintenance-and-recovery.md)

Application availability, data durability, and disaster recovery are separate concerns.

The lab uses off-host database backups, but not every application has a fully tested independent recovery procedure.

The diagram is intentionally sanitized and does not contain internal addresses or authentication details.

## Automated incident monitoring

A scheduled Python worker evaluates six infrastructure health conditions every five minutes, records incident transitions in PostgreSQL and exposes active/resolved incidents through read-only FastAPI routes. The dashboard displays those results; the worker operates without a browser session.

[Monitoring design, tests, and limits](incident-monitoring.md)
