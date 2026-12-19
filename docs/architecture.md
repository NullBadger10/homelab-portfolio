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

## Service and data boundaries

The Ubuntu VM runs the infrastructure PostgreSQL database, while Immich uses its own dedicated PostgreSQL Docker service. Both now run 18.7 following a staged application upgrade and logical restore, but neither shares its database volume or application data with the other. The original Immich database was retained for recovery after migration.

```mermaid
flowchart LR
    UI["Command Center"] --> API["FastAPI"]
    API --> Infra[("Infrastructure PostgreSQL 18.7")]
    Immich["Immich"] --> Photo[("Dedicated PostgreSQL 18.7")]
    Immich --> Originals["Samba photo originals"]
    Infra --> Dump["Scheduled database export"]
    Photo --> Archive["Application database archive"]
    Dump --> Replica["Debian backup replica"]
    Archive --> Replica
```

The backup workflows are separate, and individual archive validation, database restoration and independent media recovery are distinct checks. See [database migration](immich-database-migration.md) and [recovery design](backup-and-recovery.md).

## Operational Considerations

The Windows host runs both the dashboard VM and the container monitor. An outage of that host can remove both views at once. On Debian, separate disks protect against some storage failures while sharing the laptop and network. [December recovery case study](maintenance-and-recovery.md)

Application availability, data durability, and disaster recovery are separate concerns.

The lab uses off-host database backups, but not every application has a fully tested independent recovery procedure.

The diagram is intentionally sanitized and does not contain internal addresses or authentication details.

## Automated incident monitoring

A scheduled Python worker evaluates six infrastructure health conditions every five minutes, records incident transitions in PostgreSQL and exposes active/resolved incidents through read-only FastAPI routes. The dashboard displays those results; the worker operates without a browser session.

[Monitoring design, tests, and limits](incident-monitoring.md)

A persistent one-time maintenance timer also targets the incident database for a manually reviewed retirement warning. It does not delete resources. [Maintenance lifecycle](december-18-accomplishments.md#2-extend-operations-with-scheduled-maintenance) · [Operations and roadmap](operations-and-roadmap.md)
