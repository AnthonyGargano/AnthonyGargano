# Xtern — Self-healing homelab

**A home lab built on spare hardware, with monitoring, automated recovery, infrastructure automation and encrypted backups. A place for me to experiment with ideas and technologies I've worked with professionally.**

[Architecture](#architecture) · [Monitoring](#monitoring-coverage) · [Application assurance](#application-assurance) · [Self-healing](#self-healing) · [External heartbeat monitoring](#external-heartbeat-monitoring) · [Incident journal](#incident-journal-and-recovery-evidence) · [Backup and recovery](#backup-and-recovery) · [Portable infrastructure](#portable-infrastructure) · [Incident reports](#real-incidents) · [Validation](#validation-evidence) · [Design decisions](#engineering-decisions) · [Roadmap](#roadmap)

| Scope | Deployed as of December 23, 2026 |
| --- | ---: |
| Watchdog-supervised containers (journal excluded) | 11 |
| Application health checks | 13 |
| Prometheus scrape targets | 6 |
| Prometheus alert rules | 90 (89 operational conditions + 1 heartbeat) |
| Infrastructure / assurance dashboards | 11 |
| Scheduled end-to-end synthetic transactions | 5 |
| Independent external heartbeat checks | 2 |
| Local notification / operator reply channels | 2 (email and Telegram) |
| Incident journal | Deployed, v0.1.2 |
| Recovery audit and functional verifier | Deployed; live self-healed classification validated |
| Incident pipeline and reply-channel monitoring | Deployed; 30-panel dashboard |
| Hardware and data protection | Deployed; 44-panel dashboard |
| Backup and restore | Daily encrypted backup and scheduled isolated restore verification; first expanded drill passed |
| Portable infrastructure package | Private Git repository; CI passed on the December 23 baseline; subsequent lab acceptance documented below |

These are deployment counts confirmed during the build, not continuously scraped status badges. The 90-rule count includes one intentionally always-firing heartbeat, not an incident. The expanded synthetic dashboard was visually validated; the aggregate panel count has not been recounted. The live system is private. Application health checks and synthetic transactions are tracked separately from container runtime state.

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
        PROBE["Application readiness probes"]
        SYNTH["Scheduled synthetic transactions"]
        WATCH["systemd container recovery watchdog"]
        VPN["VPN functional watchdog and DNS hooks"]
        HOSTPING["Independent host heartbeat timer"]
        N8N["Isolated n8n test workflow"]
        STATE["Persistent restart history"]
        PROM["Prometheus"]
        GRAF["Grafana"]
        AM["Alertmanager"]
        AUDIT["Durable recovery event spool"]
        VER["Functional recovery verifier"]
        JOURNAL["Private incident journal / SQLite"]
        RESTIC["Restic"]
        BACKUP[("Dedicated backup disk")]
        APP --> OTel
        OTel --> BUS
        OTel --> LOG
        OTel --> TRACE
        OTel --> PROM
        APP --> COL
        COL --> NODE
        PROBE -->|native endpoint checks| APP
        PROBE --> NODE
        SYNTH -->|OTLP HTTP| OTel
        SYNTH -->|retrieve exact trace| TRACE
        SYNTH -->|write and retrieve exact log| LOG
        SYNTH -->|produce and consume exact message| BUS
        SYNTH -->|validate isolated workflow response| N8N
        SYNTH --> NODE
        TRACE -->|native metrics| PROM
        VPN --> NODE
        PROM -->|self-scrape| PROM
        AM -->|native metrics| PROM
        WATCH -->|inspect / bounded start| APP
        WATCH --> STATE
        WATCH --> NODE
        WATCH --> AUDIT
        VPN --> AUDIT
        PROBE --> VER
        SYNTH --> VER
        JOURNAL -->|Read recovery evidence| VER
        VER --> AUDIT
        VER -->|Authenticated verification| JOURNAL
        AUDIT -->|Retrying authenticated delivery| JOURNAL
        NODE --> PROM
        PROM --> GRAF
        LOG --> GRAF
        TRACE --> GRAF
        PROM --> AM
        AM -->|Incident webhook| JOURNAL
        RESTIC --> BACKUP
        RESTIC --> COL
    end
    WE --> PROM
    AM --> EMAIL["Email"]
    AM --> TG["Telegram"]
    HOSTPING -->|direct HTTPS heartbeat| HC["External Healthchecks.io"]
    AM -->|dedicated heartbeat webhook| HC
    HC -->|missing heartbeat / recovery| EXT["Independent notification path"]
    OP["Remote operator<br/>private Tailscale access"] -->|HTTPS| PROM
    OP -->|HTTPS| AM
    OP -->|private overlay| GRAF
    OP -->|Private HTTPS| JOURNAL
    OP -->|Tagged replies| EMAIL
    OP -->|Replies and commands| TG
    EMAIL -->|Authorized sent replies| JOURNAL
    TG -->|Authorized operator replies| JOURNAL
```

Application telemetry and infrastructure health are complementary. Two separate outbound heartbeats allow an external service to detect missing host or monitoring-pipeline signals even when the local notification stack cannot deliver. OpenTelemetry supports application-specific signals, while Prometheus scrapes host and Windows exporters and evaluates infrastructure alarms. Alertmanager owns notification routing and deduplication independently of the n8n automation workload. The incident journal is an additional consumer, not a replacement for email, Telegram or the independent external heartbeat. It stores alert occurrences, notification receipts, operator notes and recovery evidence; watchdog actions are buffered locally if the journal is unavailable.

Remote administration is intended for the private network and authenticated overlay access. Network exposure and firewall-policy validation remain part of ongoing deployment review; these controls are not presented as a comprehensive access certification. Prometheus and Alertmanager are published only on host loopback and reached through private Tailscale Serve HTTPS proxies; the external URLs are configured persistently in Docker Compose. Grafana remains accessible on the private network/overlay. Notification links open the relevant Alertmanager receiver and the original Prometheus alert query rather than an internal Docker hostname. Access relies on trusted tailnet membership and policy; no public router port forwarding is required. Outbound VPN protection permits the management path and necessary VPN bootstrap traffic while blocking ordinary Internet traffic if the VPN disconnects. Practical outage tests are described below; this is not a claim of comprehensive security certification.

## Monitoring coverage

| Dashboard | Panels | Signals |
| --- | ---: | --- |
| Xtern System Overview | 18 | CPU, memory, uptime, load, disk throughput, Wi-Fi signal/link rate and available hardware sensors |
| Xtern Storage & SMART | 14 | Capacity, drive presence, disk temperatures, error and sector counters, IOPS and latency |
| Xtern VPN & Backups | 12 | Tunnel/service/route status, firewall-hook checks, backup age, repository size and job results |
| Xtern Docker & Services | 14 | Container CPU/RAM, runtime state, restart counters, health checks where configured and systemd state |
| Windows Desktop Health | 23 | CPU, memory, drive-letter capacity, disk and network I/O, service status |
| Xtern Application Health | 13 | Readiness/semantic health, probe completion, HTTP response codes, latency, freshness, state history and observed success rates |
| Xtern Application Internals | 6 | Tempo native metrics availability, polling progress, index errors and history |
| Xtern Synthetic Transactions | Expanded | Five scheduled transactions, ingestion/retrieval or response validation, duration, consecutive failures, last run/success and history |
| Xtern NOC Platform Health | 24 | Prometheus and Alertmanager scrape/configuration health, rule evaluation, active incidents, silences, notification queues, forwarding/delivery failures and time-series activity |
| Xtern Incident Pipeline Health | 30 | Journal HTTP/database readiness, collector freshness, audit queues, worker state, functional verification backlog, and Telegram/email polling health |
| Xtern Hardware & Data Protection | 44 | Filesystem coverage and forecasts, SMART health and scheduled self-test results, SSD endurance, backup repository and restore freshness, and protection-job status |
| **Total** | **11 dashboards** | **Two monitored hosts; ten Xtern dashboards** |

The NOC platform dashboard was deployed and visually validated. Both native scrape targets reported up, all ten new rules were loaded and healthy, and displayed rule/notification errors were zero at acceptance. Eight regression scenarios with 53 alert assertions passed. A zero at that moment is not a guarantee of future alert delivery.

The Grafana dashboards are provisioned from files rather than created only through manual UI edits. A Prometheus datasource and existing application telemetry dashboards are retained. Informational readings use neutral colors; thresholds are reserved for actual operational conditions.

Custom host collectors use the Node Exporter textfile interface and publish metrics atomically. Docker statistics are collected on the host rather than by giving a monitoring container control of the Docker socket. Collection success and freshness are exposed separately from monitored service state.

## Application assurance

The monitoring model distinguishes four levels of evidence. A process can be running without being ready; a ready application can still have broken internal operations; a successful functional check does not prove every possible workload is healthy.

| Layer | Implementation | What is verified |
| --- | --- | --- |
| Infrastructure and runtime | Node Exporter, Windows Exporter, host collectors and Docker inventory | Resource pressure, disks, network, container/process state and collector freshness |
| Application-level health | Host-side application checker, scheduled approximately once per minute | Native readiness, database and component health responses, HTTP status and response duration |
| Native application operations | Prometheus directly scrapes Tempo and now Prometheus and Alertmanager themselves | Storage polling progress, tenant-index errors and monitoring-stack operational metrics |
| Synthetic transaction | Five independent scheduled systemd jobs | Exact trace, log, Kafka message or isolated workflow response rather than mere endpoint reachability |

### Native application probes

| Application | Checks | Coverage |
| --- | ---: | --- |
| Grafana | 2 | Health response and database status across two instances |
| Loki | 2 | Readiness across two instances |
| Prometheus | 1 | Readiness |
| Alertmanager | 1 | Readiness |
| Grafana Alloy | 2 | Readiness and component health |
| Tempo | 1 | Readiness |
| n8n | 1 | Readiness |
| OpenTelemetry Collector | 2 | Native health extension and metrics endpoint |
| Kafka | 1 | Status of the existing configured Docker health check |
| **Total** | **13** | **11 containers** |

The checker enters the appropriate container network namespace to query its native loopback HTTP endpoint; no additional public ports are needed for probes. It distinguishes an unavailable container from an executed probe and publishes timestamped results atomically via Node Exporter. Kafka's existing health-check result is not a substitute for a producer/consumer transaction.

Readiness alerts are evaluated only when the corresponding container is running, the collector is fresh, and maintenance mode is off. They do not trigger automatic restarts. Dashboards report observed probe success over available sample windows, not end-to-end availability SLAs; synthetic failure-injection labels are excluded from those rates.

### End-to-end synthetic assurance

Each transaction publishes a common set of result, duration, consecutive-failure and timestamp metrics keyed by a bounded transaction name, with the trace/log/message correlation value kept out of metric labels. The existing trace check and four new transactions are scheduled separately; all five were confirmed successful in Prometheus without a textfile scrape error.

| Transaction | Functional assertion | Observed duration (one successful run) |
| --- | --- | ---: |
| OpenTelemetry → Tempo | Send a unique OTLP span and retrieve and verify it by trace ID | 4.05 s |
| Observability Loki | Write a unique synthetic entry and read back the exact entry | 0.020 s |
| Research-stack Loki | Independent write/read test against the second Loki deployment | 0.019 s |
| Kafka | Produce and consume the exact message on a dedicated topic at its expected offset | 4.01 s |
| n8n | Authenticate to an isolated test workflow and validate the exact response | 0.043 s |

These are sample measurements, not latency targets. The Loki checks use isolated synthetic streams. The Kafka topic has a single partition and replica with one-day/10 MiB retention limits; the transaction does not consume from application topics or advance their consumer offsets. The n8n workflow has a dedicated credential and is isolated from real business workflows. The tests do not prove durable storage, replication or all possible workflow paths.

A controlled n8n authorization failure used an intentionally invalid token in a temporary systemd mount namespace, leaving the actual credential untouched. Four consecutive failed executions were recorded and the critical alert was observed pending; a subsequent real-credential execution succeeded and reset the failure count. This short exercise did not prove critical notification delivery. All synthetic alert-rule tests passed under `promtool`, separately validating rule evaluation behavior.

### Trace transaction details

A scheduled synthetic job posts one labeled test span to the local OpenTelemetry HTTP receiver, then queries Tempo by a unique trace ID and verifies that the expected span is present. It uses a bounded retrieval deadline, persists the count of consecutive failed executions, and publishes ingestion success, retrieval success, overall result, elapsed transaction time, last-run time and last-success time. A file lock in the systemd unit prevents overlapping scheduled jobs. Unique trace IDs are logged, not used as Prometheus metric labels.

One span every roughly five minutes is a deliberately small workload. A one-time validation returned the expected trace in **4.16 seconds of retrieval time**, and the first scheduled transaction completed successfully in **6.12 seconds total** with zero consecutive failures. These are observed test results, not throughput benchmarks or latency guarantees.

The transaction verifies the ingest-to-query path, not guaranteed durable on-disk persistence of every newly accepted trace. Historical trace retrieval was separately validated after the Tempo repair.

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
    K -->|Yes| L["Record process-level recovery"]
    K -->|No| M["Record failed attempt"]
    L --> N["Publish distinct event metric"]
    M --> N
    N --> O["Prometheus rule → Alertmanager<br/>→ Email + Telegram + journal"]
    L --> P["Record exact instance and attempt"]
    P --> Q["Verify fresh functional probes"]
    Q --> R["Persist verification outcome in journal"]
```

**Safety and recovery controls**

- Explicit allowlist; a missing container is not automatically recreated.
- Maintenance mode suppresses automatic starts during planned work.
- The watchdog checks state twice and verifies the target again before starting it.
- A rolling 24-hour history and retry budget are persisted across host reboots.
- Three observed restarts in 24 hours raise a separate instability alarm. The watchdog attempts a maximum of three recoveries per container in a rolling day; Docker's native restart policy is independent of that watchdog limit.
- Restarts observed via Docker's reported counter are tracked independently of starts issued by the watchdog. Historical counters are baselined on initial observation instead of creating false new incidents.
- Each recovery event receives a unique identity. The incident journal correlates Docker restart audit records by the exact event ID and component; stateful alarms retain their own alert lifecycle. Recovery notifications can use an event-specific operator route, while the journal's authenticated webhook receives the incident lifecycle.

The watchdog's immediate acceptance check remains Docker's running state, not application readiness. A separate functional verifier now evaluates fresh application and synthetic evidence for exact watchdog-start incidents. Neither a readiness failure nor a synthetic failure initiates a Docker restart in this policy. The platform does not automatically delete files, repair disks, bypass the VPN, recreate removed containers, or take action on unhealthy workloads without an explicit remediation policy.

### VPN connectivity and DNS recovery

A second watchdog monitors functional VPN connectivity rather than relying only on an active systemd unit or a route through the tunnel. An actual outage exposed the gap: OpenVPN remained active with a tunnel route, but repeated TLS renegotiation failures prevented both direct Internet access and DNS. A full service restart restored connectivity; DNS also needed reconfiguration. OpenVPN route-up / route-pre-down hooks now apply and remove VPN-specific resolver settings with a tunnel-route check, preserving restricted bootstrap resolution on the LAN and Tailscale management access.

The functional watchdog runs approximately once per minute, verifies guard hooks, checks Internet reachability and DNS, repairs missing VPN DNS configuration, and requests a bounded OpenVPN restart after three consecutive connectivity failures. It persists restart attempts and enforces a cooldown and a separate rolling 24-hour budget of four restart attempts. It exports health, guard state, DNS repair count, restart history, consecutive failures and collection freshness. Repair does not disable the kill switch or permit ordinary public egress outside the VPN.

Two isolated fault-injection tests confirmed the policy: removing tunnel DNS triggered one recorded DNS repair in about one second; three injected connectivity-probe failures triggered an actual service restart, a changed systemd invocation identifier, and restored functional connectivity, DNS and guard status in about four seconds. The operator confirmed firing and resolved notifications for the DNS reconciliation and automatic restart through email and Telegram. These accelerated controlled tests are not a guarantee of real-world recovery time.

[Read the VPN failure and remediation incident report](incidents/vpn-functional-recovery.md).

## Alert policy

The deployed configuration contains **90 Prometheus alert rules** in ten groups: the original 51 infrastructure, application, telemetry, VPN, NOC and heartbeat rules, plus 15 incident-pipeline/communication rules, 16 hardware and data-protection rules and 8 SMART self-test rules. The heartbeat is intentionally always firing and routed exclusively to its external receiver. Examples:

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
| Running application fails its native health check | Warning after 3 minutes; critical after 10 minutes; maintenance and freshness gates |
| Application health collector missing/stale | Critical after a persistence window; last run older than 3 minutes triggers evaluation |
| Tempo tenant index errors | Warning when the estimated increase is at least 2 errors in a 10-minute window, sustained for 2 minutes; reset-aware |
| Tempo storage polling stalled | Critical when no counter progress is observed over approximately 15 minutes with sufficient scrape samples, sustained for 3 minutes |
| Tempo metrics unavailable while container is running | Warning after 3 minutes |
| Synthetic transaction failures | Warning after 2 consecutive failed executions; critical after 4; freshness and maintenance gates |
| VPN functional health / recovery | Watchdog health, DNS, guard, repeated restart and freshness conditions monitored separately from service state |
| NOC platform health | Failed self-scrapes or config reloads, rule failures/stalls/missed iterations, no discovered Alertmanager, congested notification queue, drops, forwarding errors and delivery failures |
| Monitoring pipeline heartbeat | Always-firing dedicated signal, sent to the external check rather than the incident notification receiver |
| Synthetic transaction collector missing/stale | Critical when no transaction has been executed within 12 minutes, with a 1-minute persistence window |

Rules are scoped to the server where appropriate rather than treating an intentionally powered-off workstation as a critical service failure. Thresholds are initial homelab defaults, not validated hardware limits or service-level objectives. Warning and critical alerts can both remain active during escalation; severity inhibition and distinct failure-path tests remain follow-up work.

## External heartbeat monitoring

A complete host outage, failure of the notification stack, or loss of outbound VPN connectivity can prevent local alerts from ever reaching the operator. Monitoring only inside that same failure domain leaves a blind spot. Xtern now sends two logically independent signals to hosted Healthchecks.io checks:

```mermaid
flowchart LR
    HOST["Host systemd heartbeat"] -->|HTTPS ping| H1["External host check"]
    PROM["Prometheus always-firing heartbeat rule"] --> AM["Alertmanager dedicated receiver"]
    AM -->|Webhook| H2["External pipeline check"]
    H1 --> EXT["External missing-heartbeat/recovery notification"]
    H2 --> EXT
    AM --> LOCAL["Regular Email + Telegram incidents"]
```

| Signal | Path | What a missing heartbeat can indicate |
| --- | --- | --- |
| Host heartbeat | Host systemd service → external HTTPS ping | Host, scheduler, DNS, VPN or outbound path unavailable |
| Monitoring pipeline heartbeat | Prometheus rule → Alertmanager → dedicated outbound webhook | Alert evaluation, forwarding, routing, webhook delivery or shared host/egress failure |

Both external checks use a two-minute expected interval plus a three-minute grace window. The pipeline heartbeat has its own receiver and repeats every two minutes; it does not page the normal incident receiver and is not an operational failure. Ping URLs are secret credentials stored outside the repository. The host timer runs without n8n or the local monitoring containers. Both paths still use the same physical host and VPN egress, so the two checks alone do not establish whether the host is powered off or merely disconnected. A green webhook heartbeat also does not prove that Gmail and Telegram delivery is healthy.

**Validation:** the host heartbeat returned HTTP 200; the pipeline heartbeat alert was active and mapped to the dedicated receiver, and Alertmanager reported a webhook notification attempt with no failed attempts. A time-limited, eight-minute silence scoped to only the heartbeat alert interrupted delivery without stopping Prometheus, Alertmanager or other services. The external pipeline check subsequently showed a DOWN alarm. After the silence expired, both hosted checks were confirmed green and the operator confirmed receipt of both external outage and recovery notifications through email and Telegram. The independent host heartbeat was not intentionally interrupted. Other incident routing was retained. Prometheus and Alertmanager native self-scrapes were both confirmed up; native operational metrics are used by the deployed NOC platform dashboard and its ten operational alert rules. Local self-monitoring complements, but cannot replace, the external heartbeat path.

## Incident journal and recovery evidence

This is a lightweight operations journal, rather than an enterprise ticketing system: the goal is to retain what happened, when the alert arrived and resolved, what an operator observed, what the system attempted, and the evidence for recovery.

### Incident lifecycle and operator channels

| Capability | Implementation / verified behavior |
| --- | --- |
| Automatic incident creation | Alertmanager firing/resolved webhook, per-alert fingerprint and occurrence timestamp; recurring occurrences are tracked separately |
| Incident history | Persistent SQLite database, source/receipt timestamps, alert details, operator notes, classification and chronological event timeline |
| Operator acknowledgment | Private HTTPS UI, authorized Telegram commands and single-alert replies; acknowledges without resolving the monitoring condition |
| Email replies | Read-only polling of the authorized account's Sent Mail, a single incident reply reference, reply-header and sender validation, ordinary text becomes a note; explicit ACK/NOTE/CLASSIFY remain supported |
| Idempotence | Duplicate delivery attempts use event identities where available; late firing notifications do not reopen resolved occurrences |
| Access and boundaries | Loopback-published private web app through authenticated HTTPS overlay, operator access control, distinct alert and recovery credentials, no public ingress or credential disclosure |

A controlled notification was ingested into the journal, acknowledged through Telegram, then resolved by its source. A later direct Telegram reply and ordinary email reply were recorded on that same incident; the original notification and appended notes remained in the timeline. Tagged single-alert replies avoid guessing which incident a grouped notification refers to. The journal intentionally excludes the always-firing external heartbeat. Receipt of a journal webhook is not proof that an email or Telegram message was delivered; those channels were exercised independently.

### Automated recovery audit

A root-only persistent local spool records attempted starts, observed restarts, outcomes, blocked recovery budgets and subsequent functional results. The PIA watchdog also records DNS repair and VPN restart attempts, command outcomes and later functional verification. A separate systemd delivery job sends authenticated records to the journal, retries unsuccessful deliveries and deletes a record only on an explicit accepted receipt. A journal outage does not prevent the watchdog from applying its existing bounded recovery policy; disk-write failures are logged without suppressing recovery.

Docker records link to restart notifications by exact attempt ID and component, irrespective of whether the audit records or alert arrive first. VPN/DNS records appear in the separate recovery audit view; exact association with PIA alert occurrences is still pending. The isolated, network-disabled disposable-container test proved a watchdog start plus request/result audit records linked to one incident. Unsupported containers cannot be labeled functionally recovered merely because they start.

### Functional recovery verifier

The verifier runs independently about once per minute. To verify a new Docker watchdog start, it requires the recorded process incarnation (container ID, start time and restart counter), current running state for that same incarnation, passing post-restart application probes, and passing applicable end-to-end synthetics. It observes a first post-restart sample and requires a second distinct fresh run from each required collector, avoiding acceptance of an old green sample. Application samples must be no older than three minutes and synthetic samples no older than seven minutes. The verification deadline is twenty minutes; missing/stale evidence, failed checks or a changed incarnation do not produce a successful classification. It checks the process identity again after reading evidence.

| Service coverage | Required verification |
| --- | --- |
| Grafana (two instances) | Database health |
| Alloy | Readiness and component health |
| Loki (two instances) | Readiness and corresponding log write/read transaction |
| Kafka | Docker health check and exact produce/consume transaction |
| n8n | Readiness and isolated workflow transaction |
| OpenTelemetry and Tempo | Each service's native probes and the shared end-to-end OTLP trace transaction |
| Prometheus and Alertmanager | Readiness evidence only; full native NOC verification remains pending, so not automatically classified as self-healed |

Successful verification produces an authenticated, idempotent recovery action only for the exact linked watchdog-start event. The journal marks the recovery verified without forcing the source alert to resolve. On source resolution, unknown classification becomes self-healed; explicit operator classifications are preserved. A recovery event's alert retention window is **not** measured service downtime. Unrelated outage alerts, manually restarted containers and historical events are not assigned a recovery classification based on time proximity alone.

The live controlled Grafana test verified the actual restart, matching incident correlation, fresh database probes, verification record and the journal's verified flag while the source alert was still firing. The transition to a final self-healed classification passed an isolated integration test and was subsequently observed in the live incident after the source alert resolved. A SQLite WAL filesystem sandbox issue was discovered during that test, fixed with a narrow service-specific path exception while retaining the read-only database connection and main file, and incorporated into the verifier's corrected deployment package. All 30 journal/audit tests and 11 verifier tests passed.

[Read the controlled recovery acceptance report](incidents/verified-container-recovery.md).

### Monitoring the incident pipeline itself

A dedicated collector now monitors journal HTTP and database health, audit queue depth and age, recovery-worker timers and last results, delivery failures, and overdue functional verification. Independent Telegram and email poll health distinguishes channel configuration, blocked or failed workers, last success, and stale observations from an idle but healthy channel. Freshness gates suppress secondary diagnoses based on stale collector evidence. The deployed 30-panel dashboard and 15 alert rules cover this pipeline; a controlled collector pause produced incident records, followed by resolution after restoration. The freshness rule correction was validated separately. Channel polling metrics and rule tests passed; a complete live failure injection of each reply channel remains untested.

## Backup and recovery

The following describes the original physical-host baseline captured during the initial build; the later two-VM replication and restore campaign is documented under [Portable infrastructure](#portable-infrastructure).

An encrypted Restic repository lives on a dedicated physical drive. Backups now include host configuration, local scripts, personal application directories, selected Docker volumes, consistent SQLite snapshots of n8n, both Grafana databases and the incident journal, plus persistent recovery state and queued events. Active database files and journals are excluded in favor of verified snapshots.

- Daily snapshot retention: seven daily, four weekly and six monthly snapshots.
- Weekly repository maintenance and full data-read verification is scheduled; the first scheduled execution has not yet been observed.
- Mountpoint and filesystem identity checks prevent backups from writing to the OS disk when the backup drive is missing.
- A separate daily isolated restore-verification job restores selected files to a temporary directory, validates the backup manifest, checks SQLite integrity and required schemas, and confirms the presence of required configuration and credential files without revealing their contents.
- The first expanded live restore drill passed: four databases, seven staged files and fifteen required configuration files were validated. No pending recovery queue records were present in that particular snapshot; the queue format and integrity checks are also covered by automated tests. The restore timer is enabled; its first scheduled run remains to be observed.

Historical Kafka messages, Prometheus/Loki/Tempo telemetry, Alertmanager state, media/scratch/archive drives and Docker images are outside current snapshot coverage. The local backup is not an offsite copy, and the isolated drill does not start restored applications or verify a bare-metal rebuild. Independent access to decryption credentials is a recovery requirement.

### Hardware health and capacity planning

All five physical drive roles are monitored. The expanded hardware/data-protection dashboard includes drive error trends, SSD endurance indicators, filesystem capacity predictions, backup and restore freshness, and self-test history. Capacity predictions require sufficient historical samples and are extrapolations, not guarantees of a failure date.

SMART short tests are scheduled weekly; extended tests are staggered across drives monthly. Monitoring distinguishes test results, overdue successful tests, test-log collection and schedule drift. A previously overdue short test on the backup drive passed during controlled validation. Existing lifetime disk error counts remain baselines for trend monitoring rather than proof of imminent failure. A separate archive-drive warning identifies existing reallocated sectors; an overall SMART pass is not a guarantee against future disk failure.

## Portable infrastructure

The deployed environment has been captured in a separate **private** Git repository as an Ansible-based platform, with reviewed configuration templates, application source, systemd units, provenance records, regression tests and a disaster-recovery runbook. This public case study does not expose live configurations, credentials, or repository contents.

### Isolated deployment acceptance — December 29, 2026

Two separate Ubuntu VMs on a Hyper-V lab host were used to validate application-node and remote-backup profiles against clean OS baselines. The original physical system was not targeted by this acceptance work. The VMs provide logical and repository isolation, not geographic separation or independent physical failure domains.

| Deployment profile | Intended use | Acceptance status |
| --- | --- | --- |
| Primary | Full application hosting, observability, incident management, local backup and remediation | Baseline captured; deployment validation pending |
| Remote backup | Authenticated encrypted backup reception and independent restore | Lab receiver, append-only HTTPS reception, pinned TLS, restricted overlay access, independently encrypted repository, two unattended replication and receiver-local recovery cycles accepted, including the final post-hardening verification |
| Application node | Selected applications, local backup, health monitoring and recovery | Clean-baseline installation, scoped activation, n8n workflow, monitoring, watchdog, local backup/restore and reboot persistence accepted |

Five reconstructed host-program templates were rendered and reconciled against the running installation. The initial private baseline passed five CI jobs; the subsequent lab campaign expanded coverage and added behavioral tests. On December 28 the reviewed code passed all six GitHub Actions jobs (Ansible, disposable integration, Compose, Prometheus, Python and secret scanning) on both push and pull-request runs: **12 of 12 checks**. All 12 checks also passed on the final pre-merge documentation commit. The reviewed Phase 4 branch was merged into the private repository's main branch on December 29, after the final independent receiver restore.

### How I build and test changes

I've approached this project much the same way I approach development at work. I define what needs to be built, how it should behave and what needs to be tested before moving forward.

I've designed and documented separate code-review (Bugbot) and security-review gates for my AI-assisted implementation workflow. Findings are corrected and both reviews are repeated before I approve a release. I also review the code myself, run regression tests, build and test locally in Docker containers, and validate the results independently. When a test doesn't actually prove what it's supposed to, we go back and fix it. These are review and release practices, not a guarantee that a passing review eliminates every defect.

The goal isn't just to get something working. It's to know what happens when it stops working, how it recovers and whether I can deploy it again without having to rebuild everything manually.

- **Clean-baseline installation:** verified package startup suppression, storage identity and mount guards, profile-scoped services, dedicated application runtime permissions and unchanged repeated applies.
- **Transactional change management:** arm and verify timed firewall rollback before modifying the live policy; confirm only from a separate management session. An actual unconfirmed transaction rolled back successfully. A later independently confirmed retry passed live traffic checks, service restarts and idempotent reapply.
- **Operational validation:** disposable workflow execution, bounded watchdog recovery and restart-budget testing, reboot persistence, encrypted local backup, independently verified restore and isolated application startup.
- **Remote protection:** authenticated append-only reception over a restricted private overlay, separate repository encryption, pinned TLS, explicit filesystem and repository identity checks, and source-to-destination snapshot correspondence. Both manually and automatically replicated snapshots were independently verified and restored from the receiver's local repository without contacting the source.
- **Replication automation:** packaged a scheduled service with durable successful-backup eligibility, shared locking, fail-closed identity checks, retry handling and distinct transfer, verification and backlog metrics. A controlled service run verified an existing remote snapshot with zero eligible backlog and no duplicate or unnecessary transfer. The scheduler is enabled and two consecutive unattended transfers of new daily snapshots passed. After the second cycle the receiver confirmed three expected snapshots, with the latest original ID matching the source exactly.

### Unattended backup and recovery acceptance — December 28–29, 2026

On two consecutive overnight cycles, the source's three scheduled jobs ran without an operator starting them. Each daily job recorded durable success evidence, replication copied exactly one new snapshot, and local restore verification validated that snapshot in isolation.

| Operation | December 28 | December 29 |
| --- | ---: | ---: |
| Daily backup | 2.085 s | 1.841 s |
| Remote replication | 4.832 s | 4.728 s |
| Local isolated restore verification | 1.665 s | 1.588 s |
| Independent receiver restore (about 53 MiB, 1,735 files) | 1.131 s | 1.138 s |

The receiver's full data-read integrity check and verified restore passed, including SQLite integrity, the backup manifest and presence of required application configuration. The three backup/replication password files were absent from the restored material. Repository identities matched, eligible replication backlog was zero, and no duplicate original snapshots were created. On December 29, the receiver held three expected snapshots; its full data-read check verified all indexes, snapshots and packs without error. Independent restoration reverified the manifest hashes, SQLite integrity and required schema, and n8n recovery configuration. Replication credentials, cache directories and the live database were absent from the restored material. These are two sets of small-lab measurements, not production RPO/RTO guarantees. Restoring and validating files from the remote repository is not the same as starting a replacement application host.

### CI fixture and operational closeout

The integration job exposed a gap in the original test fixture: its container did not run systemd, even though the hardened package role depended on it. Rather than weakening deployment safeguards, the test environment was rebuilt with real systemd, a disposable filesystem, staged Git archives, Linux line-ending policy and unique container cleanup. Six regression tests and five Docker integration tests passed locally. Both GitHub Actions runs then passed all six jobs.

Check-mode certificate validation, durable lab activation configuration and explicit Restic cache paths were corrected and validated with live apply, unchanged reapply and check mode. A second unattended cycle passed after these corrections, with no recurrence of the cache warnings and successful independent receiver recovery. **Phase 4 lab deployment readiness was accepted and merged into the private repository's main branch on December 29, 2026**, with the reviewed implementation history preserved. No production deployment was authorized.

Full primary-profile deployment, remote retention and maintenance, geographic disaster recovery, bare-metal recovery and full application recovery from the remote repository are not claimed complete.

## Real incidents

### Tempo: a green-but-broken application

During application-health work, Tempo intermittently returned HTTP 503, then recovered and reported ready even while its native storage poller encountered recurring tenant-index errors. The error counter reached **580** before repair. Investigation found the same malformed local storage block in backend and WAL locations; both copies consisted entirely of zero-byte files, including metadata and trace data.

Rather than automatically restart or delete data, I used maintenance mode, stopped only Tempo, created and verified a complete cold backup, quarantined both affected block directories and restarted the service. After recovery, Prometheus was scraping successfully, three post-repair polling cycles were observed with no new tenant-index error series, and an existing historical trace was retrieved successfully. A new end-to-end synthetic transaction also passed. Dedicated native-metric alerts now cover the failure mode even if readiness remains green.

[Read the detailed sanitized incident report](incidents/tempo-storage-index.md) for diagnostic evidence, recovery steps, verification and preventive controls. The immediate recovery was validated; long-term recurrence monitoring continues.

### VPN: active service, failed data path

A failed external host heartbeat revealed that the VPN unit and tunnel route were present but the data path was unusable. Repeated TLS failures, direct-IP timeouts and failed DNS queries distinguished transport failure from a DNS-only issue. Targeted restart and DNS repair restored Internet access and the heartbeat. The lifecycle hooks and bounded functional watchdog were then introduced and verified with controlled tests.

[Read the sanitized VPN incident report](incidents/vpn-functional-recovery.md).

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
| Backup restoration | Original configuration/n8n recovery passed; expanded isolated drill verified four databases, seven staged files and fifteen required configuration files; timer enabled |
| Monitoring | Six targets confirmed up across validation: host, workstation, application collector, Tempo, Prometheus and Alertmanager; host textfile scrape error reported zero |
| Notification delivery | Synthetic alert received through both email and Telegram |
| Controlled failure injection | Stopped a Grafana container; watchdog started it; the follow-up check within 150 seconds showed it running again |
| Recovery audit trail | Watchdog journal recorded successful start; Prometheus exposed a unique recovery event and a restart count of one; both notification channels delivered the recovery event |
| Application readiness coverage | All 13 checks across 11 containers confirmed passing at validation; the dashboard separately shows failed and unexecuted checks |
| Application failure injection | A labeled synthetic failing probe appeared in Grafana, an application warning fired and a notification was delivered, without interrupting any application |
| Remote incident drill-down | A fresh email opened the correct private Alertmanager HTTPS page. Its Source link opened Prometheus with the original alert expression and returned the synthetic failure series |
| Tempo operational incident | Repeated index counter increases observed despite readiness; cold backup and block quarantine completed; readiness, native scrape and historical trace retrieval passed after restart |
| Post-repair polling | Three completed polling cycles observed with no new tenant-index error series; ongoing monitoring remains enabled |
| End-to-end trace transaction | Unique OTLP trace accepted (HTTP 200) and retrieved by ID; one-off retrieval took 4.16 seconds; scheduled transaction took 6.12 seconds total and published success, duration and zero consecutive failures |
| Expanded synthetic transactions | All five transaction series reported success and zero consecutive failures; Grafana updated and validated |
| Synthetic fault injection and regression tests | Invalid n8n test token produced four consecutive failures; critical state observed pending; valid-token execution restored success. All synthetic rule tests passed; actual critical paging was not exercised to completion |
| Functional VPN incident | Active VPN unit and tunnel route but timed-out IP and DNS probes; full restart and DNS configuration restored VPN IPv4 and external heartbeat |
| VPN DNS self-repair | Controlled removal restored automatically; repair count incremented from zero to one in about one second |
| VPN restart self-healing | Three isolated probe failures automatically requested a real VPN restart; changed invocation and healthy connectivity/DNS/guard verified in about four seconds; restart and DNS repair firing/resolved notifications confirmed in both channels |
| External host and monitoring heartbeat | Host ping returned HTTP 200; dedicated Alertmanager receiver active; webhook attempt with zero failures |
| External dead-man failure injection | Heartbeat-only silence caused the hosted pipeline check to go DOWN; both checks returned green after expiry; outage and recovery notifications received via email and Telegram |
| NOC platform | Initial 51-rule checkpoint and 24-panel platform dashboard validated; eight rule-test scenarios and 53 assertions passed. Later live inventory confirmed 90 loaded rules. |
| Incident journal and replies | Alert occurrence created and resolved, direct Telegram acknowledgment and ordinary email note linked to matching incident; original alert receipts retained |
| Durable recovery audit | 30 journal/audit regression tests passed; local test record delivered; isolated disposable container automatically started and both records linked to a single incident |
| Functional recovery verification | 11 verifier tests passed, including authenticated classification integration; actual Grafana watchdog-start identity, fresh functional probe evidence and verified flag confirmed in live incident, subsequent source resolution and final self-healed classification confirmed |
| Verification runtime correction | SQLite WAL sandbox access initially failed; narrow systemd path exception restored verification without another application restart. Corrected verifier deployment package prepared |
| Incident pipeline monitoring | Collector pause generated stale-pipeline incidents; restoration resolved them; freshness rule tests and independent channel metrics validated |
| Hardware and protection monitoring | Five drive roles visible; SMART self-test schedule and history collected; backup-drive short test passed; 44-panel hardware/protection dashboard provisioned |
| Infrastructure packaging | Private baseline committed; baseline CI passed; separate AI-assisted source review and my own code review drove remediation; application-node and receiver deployment validated in separate VMs, including timed firewall rollback and unchanged reapply |
| Backup replication lab | Independently encrypted destination; manual copy and duplicate prevention, two consecutive unattended new-snapshot transfers, receiver-local full data-read checks and isolated verified restores passed; final cache warning resolved |

The controlled container failure demonstrated **detection → automatic recovery → verified runtime state → persistent event → operator notification**, without a manual container start. The application probe injection separately proved **detection → alert evaluation → notification → remote drill-down** without an outage. The real Tempo incident adds **diagnosis → targeted repair → functional verification → preventive monitoring**. The VPN incident similarly drove a targeted recovery policy and two controlled acceptance tests. External heartbeat detection adds monitoring from outside the local failure domain. The new journal closes the audit loop with operator acknowledgment, exact recovery evidence and functional verification. These are distinct operational workflows, not a claim that the system self-heals every type of failure.

## Engineering decisions

| Decision | Rationale and trade-off |
| --- | --- |
| Keep monitoring, alert delivery and watchdog independent of n8n | An n8n outage must not prevent its own recovery or notification. The platform still has a single physical host failure domain. |
| Use host-level collectors and systemd timers | Reuse the installed exporter and avoid giving a monitoring container privileged Docker control. Sampling does not provide exact timestamps for every short native restart. |
| Use a bounded remediation allowlist | Limit recovery scope and avoid interfering with planned maintenance; this is not a general-purpose orchestration system. |
| Provision Grafana and alert rules as configuration | Repeatable deployment and reviewable dashboard definitions. The private package captures configuration and deployment roles; the public case study omits live configuration. Clean application-node installation and receiver deployment are accepted in the isolated lab; the full primary profile remains pending. |
| Separate current state from historical errors | A nonzero lifetime SMART or container restart counter is not proof of a current incident; alert on changes and persistent conditions. |
| Test restoration and controlled failure | A successful backup job or green dashboard alone is insufficient evidence of recoverability. |
| Separate runtime, readiness, native internals and synthetic operations | A running container can be unready and a ready service can have failing internal operations. Use independent evidence before deciding on recovery. |
| Prefer application-specific counter deltas with reset protection | Tempo's cumulative counter reflected real historical failures; ongoing increases distinguished recurrence from past damage. |
| Use private, actionable notification deep links | An operator can pivot directly from an alert to the live source query over the authenticated overlay, without exposing management endpoints publicly. |
| Preserve private management and VPN boundaries | Do not trade fail-closed egress for convenience. Functional probes, lifecycle DNS hooks and bounded restart recovery address degraded VPN behavior without disabling the guard. |
| Monitor the monitoring platform externally | Separate direct host and Prometheus → Alertmanager heartbeat checks detect common failure modes outside the local host; the external provider and shared host/VPN path remain dependencies. |
| Isolate functional test traffic | Dedicated synthetic streams, topic and workflow avoid interacting with real application requests and keep test volume bounded. |
| Decouple recovery from the incident journal | Durable local spool and retrying delivery prevent a journal outage from holding up watchdog actions. Queue backlog, worker freshness and delivery failures are now monitored. |
| Correlate by exact attempt and incarnation, not timing alone | Avoid assigning a recovery to an unrelated alert or accepting old probe results. Require current process identity and multiple post-restart probe cycles before marking functional recovery. |
| Keep acknowledgment, source resolution and recovery classification distinct | Operator comments do not clear monitoring conditions. Verified evidence can be present while a restart event is firing; event retention time is not an outage duration. |
| Test both configuration and runtime behavior | Prometheus rule tests cover evaluation logic; controlled runtime tests provide separate proof of detection and recovery. |

## Roadmap

**Completed since the initial build:** journal/worker/communication-channel monitoring; live self-healed classification; expanded encrypted backup and isolated restore verification; hardware and capacity forecasting; scheduled SMART self-tests; private infrastructure source capture and CI validation; isolated application-node and secure remote-receiver deployment; tested transactional firewall rollback; independently verified manual and unattended remote replication and isolated recovery; operational hardening, disposable systemd CI validation and Phase 4 lab acceptance merged into the private main branch.

**Next engineering milestones:**

- Continue observing scheduled lab replication, verification and failure monitoring; maintain independent recovery credentials before expanding deployment.
- Validate remote maintenance and retention under separate authorization, independent recovery credentials and a full replacement-host recovery drill.
- Validate the full primary deployment profile and extend the logically separate VM receiver to a geographically separate backup host with independent physical failure domains.
- Continue observing scheduled weekly repository checks and daily restore verification on the physical-host baseline; monitor disk trends and accumulate sufficient history for capacity forecasts.
- Extend exact incident correlation to VPN/DNS recovery and add full native NOC operational evidence to Prometheus/Alertmanager recovery verification.
- Close monitoring security and coverage gaps, including network exposure policy validation, incident-journal recovery policy, warning/critical inhibition, and individual inbound reply-channel failure drills.
- Exercise remaining controlled failure scenarios (independent host heartbeat, critical synthetic notification, stale collectors, Tempo polling stall and retry exhaustion).
- Extend the incident journal with history analytics and recovery outcomes while distinguishing alert retention, service functionality and actual downtime.

## Related personal project

- [Plex Queue](https://github.com/AnthonyGargano/plex-queue) — application automation and OpenTelemetry instrumentation; Xtern hosts the monitoring backend.

**Public-safe scope:** this architecture and test evidence are intentionally sanitized. Private network identifiers, account details, device serials, credentials, notification endpoints, live dashboard URLs, raw logs, trace/block IDs, unredacted screenshots and machine-specific firewall configuration are omitted.
