# Anthony Gargano

**Software Engineering Manager | Technology Operations, Automation & Reliability**

I'm a software engineering manager with 20+ years in telecommunications and technology operations. I lead teams delivering automation and data integrations for a 24/7 network operations center, combining hands-on development, people leadership and production ownership.

My career spans frontline technical support, network operations, business intelligence and software development leadership. [LinkedIn](https://www.linkedin.com/in/anthonyrgargano/)

I bring an operational perspective to software engineering: understand the problem, prioritize the work that matters, build a maintainable solution and measure the outcome.

## Engineering & leadership

- **People leadership** — Hire and coach engineers, evaluate performance, advocate for career growth and encourage ownership and knowledge sharing.
- **Delivery & strategy** — Balance new development with production support, scope pilots around measurable outcomes, and align engineering work with operational needs.
- **Systems architecture** — Design event-driven architectures and define integration boundaries, reliability and data-handling requirements.
- **Operational reliability** — Design for failure, recovery, observability and safe operational handoffs in business-critical environments.
- **Cross-functional execution** — Partner with engineering, operations, field teams and senior leadership to translate requirements into deliverable software.
- **Business intelligence** — Connect operational data, KPIs and reporting to decisions about service performance and process improvement.

## Selected professional outcomes

- Led a field-operations data integration that reduced turnaround by approximately 90%, from 15 minutes to 1.5 minutes.
- Led team delivery of bulk ticketing automation supporting batches of 200+ equipment replacements.
- Built a containerized customer-impact data platform supporting incident and notification workflows, cross-department storm reporting and automated post-outage customer credits.
- Originated the architecture for proactive network anomaly detection and incident orchestration: historical baselines, rate-of-change analysis, validation before escalation and event correlation across related network events, with extensions to fiber infrastructure.
- Built and maintain automation supporting time-sensitive regulatory reporting and public-safety outage notifications, including recurring status updates and closure notices.

These examples describe professional work at a high level; the repositories below contain personal projects, not employer code or systems.

## Personal projects

I maintain a personal engineering lab where I build, deploy and operate automation, real-time data processing and observability systems across Windows and Linux. These projects let me explore practical reliability, security, experimentation and iterative software delivery outside of my professional work.

| Project | Engineering focus |
| --- | --- |
| [Xtern — Self-healing Homelab](projects/xtern/README.md) | Repurposed Ubuntu reliability platform: 90 alert rules, 11 infrastructure dashboards, 13 application checks across 11 supervised containers, five synthetic transactions, bounded recovery, externally monitored heartbeats, incident journaling with verified self-healed classification, daily isolated restore verification, SMART and capacity forecasting, and an Ansible infrastructure package under deployment-readiness review. |
| [Plex Queue](https://github.com/AnthonyGargano/plex-queue) | Distributed Python automation with Telegram-based operator workflows, multi-host orchestration, access controls, duplicate detection, audit-first storage reconciliation and optional OpenTelemetry instrumentation. [CI](https://github.com/AnthonyGargano/plex-queue/actions) |
| Real-time market research & simulation platform (private) | Python, REST and WebSocket ingestion, parallel paper-only experiments, persistent research ledgers, cost and drawdown analysis, automated regression tests and Docker-hosted Grafana/Loki/Alloy observability. |
| [Sudoku Desktop](https://github.com/AnthonyGargano/sukoku-desktop) | Go/Fyne desktop application, constraint-solving algorithms, validated persistence and performance benchmarks. [CI](https://github.com/AnthonyGargano/sukoku-desktop/actions) |

### Architecture highlights

- **Xtern:** [infrastructure architecture, recovery workflow, data protection and deployment-readiness evidence](projects/xtern/README.md). A private version-controlled infrastructure package has passed CI validation; clean-machine installation and offsite recovery remain planned.
- **Plex Queue:** [architecture diagram and engineering decision log](https://github.com/AnthonyGargano/plex-queue#architecture).
- **Market research simulator:** simplified, paper-only data flow (private source and research data are not published).

```mermaid
flowchart LR
    API["Market data APIs"] --> ING["REST / WebSocket ingestion"]
    ING --> SIM["Parallel paper simulations"]
    CFG["Versioned experiment configuration"] --> SIM
    SIM --> LEDGER["Persistent research ledger"]
    LEDGER --> REPORT["Performance and cost analysis"]
    SIM --> METRICS["Structured metrics logs"]
    METRICS --> ALLOY["Grafana Alloy"]
    ALLOY --> LOKI["Loki"]
    LOKI --> GRAFANA["Grafana dashboards"]
```

## Development & delivery practices

My personal projects demonstrate incremental delivery, automated CI, regression testing, security-conscious design and documented code review gates. Engineering judgment, maintainability and accountability remain central to how I develop and operate software.

## Technical toolkit

**Engineering & operations:** Python · SQL · Perl · Kafka · Redpanda · Amazon S3 · PostgreSQL · MariaDB · MongoDB · Linux · Docker · Grafana

**Personal engineering portfolio:** Go · Python · Git · GitHub Actions · Ansible infrastructure packaging · automated regression testing · OpenTelemetry · Prometheus · Loki · Tempo · Alloy · REST APIs · WebSockets · SQLite · SSH · Hyper-V · repository-scoped code and security review
