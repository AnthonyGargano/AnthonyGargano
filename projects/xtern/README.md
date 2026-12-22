# Xtern — Self-healing homelab

**Reliability engineering on repurposed hardware: observability, bounded auto-remediation, actionable alerts and tested recovery.**

[Architecture](#architecture) · [Monitoring](#monitoring-coverage) · [Self-healing](#self-healing) · [Validation](#validation-evidence) · [Design decisions](#engineering-decisions) · [Roadmap](#roadmap)

| 11 supervised containers | 23 infrastructure alert rules | 81 monitoring panels across 5 dashboards | 2 notification channels |
| --- | --- | --- | --- |

These are deployment counts from the December 2026 build, not continuously scraped status badges. The live system is private.

## Why I built it

I wanted to take spare desktop components and turn them into an always-on Linux backend for personal automation, telemetry and experiments, without making the workstation responsible for every persistent service. Rather than simply install applications, I approached the build as a small operational platform: secure access, visibility into failure modes, limited automatic recovery, and a backup that can actually be restored.

The lab is built around a repurposed Intel Core i7 system, 32 GB of RAM, an SSD for the operating system and four additional drives for downloads, scratch space, backups and archive storage. A Windows workstation remains a separate monitored node. This is a personal project, not an employer system or a production availability claim.

## Architecture

```mermaid
flowchart LR
    WIN["Windows workstation"] --> WE["Windows Exporter"]
    subgraph HOST["Xtern · Ubuntu Linux"]
        APP["Docker workloads"]
        OTel["OpenTelemetry Collector"]
        BUS["Kafka"]
        LOG["Loki"]
        TRACE["Tempo"]
        NODE["Node Exporter"]
        COL["Host collectors: SMART, services,<br/>VPN, backups, containers, Wi-Fi"]
        WATCH["systemd recovery watchdog"]
        STATE["Persistent restart history"]
        PROM["Prometheus"]
        GRAF["Grafana"]
        AM["Alertmanager"]
        RESTIC["Restic"]
        BACKUP[("Dedicated backup disk")]
        APP --> OTel
        OTel --> BUS
        OTel --> LOG
        OTel --> TRACE
        OTel --> PROM
        APP --> COL
        COL --> NODE
        WATCH -->|inspect / bounded start| APP
        WATCH --> STATE
        WATCH --> NODE
        NODE --> PROM
        PROM --> GRAF
        LOG --> GRAF
        TRACE --> GRAF
        PROM --> AM
        RESTIC --> BACKUP
        RESTIC --> COL
    end
    WE --> PROM
    AM --> EMAIL["Email"]
    AM --> TG["Telegram"]
```

Application telemetry and infrastructure health are complementary. OpenTelemetry supports application-specific signals, while Prometheus scrapes host and Windows exporters and evaluates infrastructure alarms. Alertmanager owns notification routing and deduplication independently of the n8n automation workload.

Remote administration is restricted to the private network and authenticated overlay access. Outbound VPN protection permits the management path and necessary VPN bootstrap traffic while blocking ordinary Internet traffic if the VPN disconnects. Practical outage tests are described below; this is not a claim of comprehensive security certification.

## Monitoring coverage

| Dashboard | Panels | Signals |
| --- | ---: | --- |
| Xtern System Overview | 18 | CPU, memory, uptime, load, disk throughput, Wi-Fi signal/link rate and available hardware sensors |
| Xtern Storage & SMART | 14 | Capacity, drive presence, disk temperatures, error and sector counters, IOPS and latency |
| Xtern VPN & Backups | 12 | Tunnel/service/route status, firewall-hook checks, backup age, repository size and job results |
| Xtern Docker & Services | 14 | Container CPU/RAM, runtime state, restart counters, health checks where configured and systemd state |
| Windows Desktop Health | 23 | CPU, memory, drive-letter capacity, disk and network I/O, service status |
| **Total** | **81** | **Two monitored hosts; four Xtern dashboards** |

The Grafana dashboards are provisioned from files rather than created only through manual UI edits. A Prometheus datasource and existing application telemetry dashboards are retained. Informational readings use neutral colors; thresholds are reserved for actual operational conditions.

Custom host collectors use the Node Exporter textfile interface and publish metrics atomically. Docker statistics are collected on the host rather than by giving a monitoring container control of the Docker socket. Collection success and freshness are exposed separately from monitored service state.

## Self-healing

Docker's existing restart policies provide the first layer of crash recovery. A separate systemd watchdog handles approved persistent containers that remain stopped, including the monitoring and workflow services themselves.

```mermaid
flowchart TD
    A["Periodic host-level inventory"] --> B{"Maintenance mode?"}
    B -->|Yes| C["Observe only"]
    B -->|No| D{"Allowlisted container exists?"}
    D -->|No| E["Raise missing-container alarm;<br/>never recreate automatically"]
    D -->|Yes| F{"Exited on two successive checks?"}
    F -->|No| G["Record state and restart deltas"]
    F -->|Yes| H{"Fewer than 3 watchdog<br/>attempts in rolling 24h?"}
    H -->|No| I["Stop watchdog retries;<br/>alert for investigation"]
    H -->|Yes| J["Recheck state and issue bounded Docker start"]
    J --> K{"Container reported running?"}
    K -->|Yes| L["Record successful recovery"]
    K -->|No| M["Record failed attempt"]
    L --> N["Publish distinct event metric"]
    M --> N
    N --> O["Prometheus rule → Alertmanager<br/>→ Email + Telegram"]
```

**Safety and recovery controls**

- Explicit allowlist; a missing container is not automatically recreated.
- Maintenance mode suppresses automatic starts during planned work.
- The watchdog checks state twice and verifies the target again before starting it.
- A rolling 24-hour history and retry budget are persisted across host reboots.
- Three observed restarts in 24 hours raise a separate instability alarm. The watchdog attempts a maximum of three recoveries per container in a rolling day; Docker's native restart policy is independent of that watchdog limit.
- Restarts observed via Docker's reported counter are tracked independently of starts issued by the watchdog. Historical counters are baselined on initial observation instead of creating false new incidents.
- Each recovery event receives a unique identity. Recovery notifications use an event-specific route without a redundant resolution notification, while stateful alarms can send firing and resolved messages.

The acceptance check is Docker's running state, not application readiness. The platform does not automatically delete files, repair disks, bypass the VPN, recreate removed containers, or take action on unhealthy workloads without an explicit remediation policy.

## Alert policy

The deployed configuration contains **23 Prometheus alert rules**, including:

| Condition | Example threshold / behavior |
| --- | --- |
| VPN disconnected or route missing | Critical after 2 minutes |
| Kill-switch hooks missing | Critical on evaluation |
| Missing or failing SMART drive | Critical; increasing disk errors also warn |
| Backup operation failed or backup storage absent | Critical |
| Last snapshot older than 26 hours | Warning after 5 minutes |
| Disk capacity | Warning above 80%, critical above 90%, with persistence windows |
| Sustained CPU or temperature pressure | Warning after the configured persistence window |
| Unexpectedly stopped / missing container | Separate stateful alarms |
| Recovery event | Event-specific notification through both channels |
| Container instability | At least 3 recorded restarts within a rolling 24-hour window |
| Retry budget exhausted while stopped | Critical; further watchdog attempts suspended |
| Collector failure or stale watchdog data | Separate monitoring-integrity alarm |

Rules are scoped to the server where appropriate rather than treating an intentionally powered-off workstation as a critical service failure. Thresholds are initial homelab defaults, not validated hardware limits or service-level objectives.

## Backup and recovery

An encrypted Restic repository lives on a dedicated physical drive. The backup scope includes host configuration, local scripts, personal application directories, selected Docker volumes and staged SQLite snapshots from live applications. SQLite snapshots are checked before backup instead of blindly copying active database and WAL files.

- Daily backup: seven daily, four weekly and six monthly snapshots.
- Weekly repository prune and full data-read verification.
- UUID/mount verification prevents accidentally writing the backup repository onto the OS disk when the backup drive is unavailable.
- A restore test recovered a host configuration file and a consistent n8n SQLite database snapshot to a temporary location.

Not all historical telemetry volumes, full media libraries or bare-metal system images are captured. The backup is local to the same machine; it is not a complete off-site disaster recovery strategy. Repository credentials and notification secrets are not included in this public documentation.

## Validation evidence

The following checks were performed against the actual personal lab. No production SLA or long-term availability measurement is implied.

| Test | Observed result |
| --- | --- |
| Headless cold boot | Linux reachable over SSH; core services, Docker and VPN guard active |
| Host VPN outage | Direct public IPv4 connectivity timed out while PIA was stopped |
| Container VPN outage | External connection from n8n timed out; remote administration remained accessible |
| VPN recovery | Host and n8n reported the same VPN public IPv4 address after reconnection |
| DNS routing | Ordinary DNS queries used VPN DNS when connected; stopped-tunnel test prevented ordinary lookup while VPN bootstrap resolution remained available |
| Storage validation | Both added disks detected; extended SMART tests completed without error; known historical disk errors retained as baselines |
| Backup restoration | Restored configuration matched the original; restored n8n SQLite database passed `PRAGMA quick_check` |
| Monitoring | Three scrape targets (server, workstation and application collector) confirmed up; textfile scrape error reported zero |
| Notification delivery | Synthetic alert received through both email and Telegram |
| Controlled failure injection | Stopped a Grafana container; watchdog started it; the follow-up check within 150 seconds showed it running again |
| Recovery audit trail | Watchdog journal recorded successful start; Prometheus exposed a unique recovery event and a restart count of one; both notification channels delivered the recovery event |

The controlled failure injection is the most important demonstration: **detection → automatic recovery → verified runtime state → persistent event → operator notification**, without a manual container start.

## Engineering decisions

| Decision | Rationale and trade-off |
| --- | --- |
| Keep monitoring, alert delivery and watchdog independent of n8n | An n8n outage must not prevent its own recovery or notification. The platform still has a single physical host failure domain. |
| Use host-level collectors and systemd timers | Reuse the installed exporter and avoid giving a monitoring container privileged Docker control. Sampling does not provide exact timestamps for every short native restart. |
| Use a bounded remediation allowlist | Limit recovery scope and avoid interfering with planned maintenance; this is not a general-purpose orchestration system. |
| Provision Grafana and alert rules as configuration | Repeatable deployment and reviewable dashboard definitions. This public case study does not yet contain a reproducible installer or the original live configuration. |
| Separate current state from historical errors | A nonzero lifetime SMART or container restart counter is not proof of a current incident; alert on changes and persistent conditions. |
| Test restoration and controlled failure | A successful backup job or green dashboard alone is insufficient evidence of recoverability. |
| Preserve private management and VPN boundaries | Do not trade fail-closed egress for convenience. A total VPN/host outage can also prevent outbound notifications, which requires independent external monitoring. |

## Roadmap

- Add application-readiness probes and distinguish runtime recovery from end-to-end service recovery.
- Exercise restart-instability and retry-exhaustion cases safely; those rules are configured but not yet failure-injection tested.
- Add independent external heartbeat monitoring and an off-site backup copy.
- Publish sanitized configuration templates and automated tests for the watchdog and collectors.
- Improve event and remediation history dashboards; optionally integrate lightweight incident tracking.

## Related personal project

- [Plex Queue](https://github.com/AnthonyGargano/plex-queue) — application automation and OpenTelemetry instrumentation; Xtern hosts the monitoring backend.

**Public-safe scope:** this architecture and test evidence are intentionally sanitized. Private network identifiers, account details, device serials, credentials, notification endpoints, live dashboard URLs, raw logs and machine-specific firewall configuration are omitted.
