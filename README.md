# Anthony Gargano

**Software Engineering Manager | Technology Operations, Automation & Reliability**

I've spent more than 20 years in telecommunications, starting in technical support and working my way through network operations, programming, business intelligence and software development management. Today I lead a software development team building automation and data integrations for a 24/7 Network Operations Center (NOC).

I've managed up to 12 engineers. We have daily stand-ups, weekly one-on-ones and longer monthly meetings for feedback and development. We've worked with waterfall and are currently using Agile. In operations, priorities change, sometimes several times in a day. You have to be able to shift gears without losing sight of the bigger picture.

I still enjoy getting into the technical details. Having worked in the NOC myself, I know how much of a difference the right tool can make for the people using it.

[LinkedIn](https://www.linkedin.com/in/anthonyrgargano/)

## Work I'm proud of

- Led a field-operations data integration that reduced turnaround by approximately 90%, from 15 minutes to 1.5 minutes.
- Led team delivery of bulk ticketing automation supporting batches of 200+ equipment replacements.
- Built a containerized customer-impact data platform supporting incident management, notifications, storm reporting and automated post-outage customer credits.
- Designed proactive network outage automation around historical baselines, rate-of-change analysis, validation before escalation and correlation of related events. Adapted the design for fiber infrastructure.
- Lead work on automation for regulatory reporting and public-safety outage notifications, including recurring updates and closure notices.

These are examples of my professional work. The repositories below are personal projects; they do not contain employer code or systems.

## Personal projects

I like building things that solve problems I run into. My home lab gives me a place to try new technologies and apply what I've learned at work.

| Project | What it does |
| --- | --- |
| [Xtern — Self-healing homelab](projects/xtern/README.md) | Repurposed hardware running Linux, Docker, monitoring, automated recovery, and encrypted backups. I've also been packaging the infrastructure with Ansible and validating recovery and rollback in isolated lab environments. |
| [Plex Queue](https://github.com/AnthonyGargano/plex-queue) | Built so I can manage my Plex library from Telegram when I'm away from my computer, across multiple hosts and drives. Includes duplicate detection, access controls, automated tests and optional OpenTelemetry monitoring. [CI](https://github.com/AnthonyGargano/plex-queue/actions) |
| Real-time market research and simulation (private) | Python application for running parallel paper-only experiments, collecting data and comparing results. Includes automated tests and Grafana/Loki/Alloy monitoring. |
| [Sudoku Desktop](https://github.com/AnthonyGargano/sukoku-desktop) | A Go/Fyne desktop game with puzzle generation, solving algorithms, persistence, tests and benchmarks. [CI](https://github.com/AnthonyGargano/sukoku-desktop/actions) |

Xtern's [case study](projects/xtern/README.md) covers the architecture, real incidents, recovery tests and deployment status. I've demonstrated repeatable configuration, timed firewall rollback, and encrypted backup replication across two isolated Linux VMs. The first unattended backup, replication and restore-verification cycle passed, and an independent receiver-side restore verified the transferred snapshot. All 11 disposable integration tests and all 12 GitHub Actions jobs passed for the reviewed code. Final closeout is waiting on one more scheduled cycle after operational hardening. This isn't a production rollout or geographically separate disaster recovery.

## How I work

I encourage engineers at every level to challenge each other's work. Senior engineers question designs and implementation, junior engineers bring new technologies and ideas to the table, and mid-level engineers learn from both. Code review is how we improve the software and develop the people building it. I carry that same mindset into my personal projects.

I use AI coding tools to help me build things that would otherwise take considerably more of my time. I set the requirements and acceptance criteria, review the implementation myself, and test it locally before approving changes.

I designed and documented separate code-review (Bugbot) and security-review gates for my AI-assisted development workflow. Findings go back into implementation, and both reviews are repeated until the findings are resolved. I use regression tests, independent validation and credential scanning alongside that process, and retain operator approval for releases. A passing test suite isn't proof that every failure mode has been covered; when a review finds something we missed, I fix it and test again.

## Tools I work with

**Professional:** Python, SQL, Perl, Kafka, Redpanda, Amazon S3, PostgreSQL, MariaDB, MongoDB, Linux, Docker, Grafana.

**Personal projects:** Go, Git, GitHub Actions, Ansible, automated testing, OpenTelemetry, Prometheus, Loki, Tempo, Alloy, REST APIs, WebSockets, SQLite, SSH, Hyper-V, systemd, nftables, Tailscale and Restic.
