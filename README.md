# Anthony Gargano

**Software Engineering Manager | Technology Operations, Automation & Reliability**

I've spent more than 20 years in telecommunications, starting in technical support and working my way through network operations, programming, business intelligence and software development management. Today I lead a software development team building automation and data integrations for a 24/7 Network Operations Center (NOC).

I've managed teams of up to 12 engineers. I use daily stand-ups, weekly one-on-one check-ins and longer monthly meetings to help people work through problems, give feedback and support their development. We've worked with both waterfall and Agile. In operations, priorities can change quickly; part of my job is adapting to what's happening without losing sight of the work we need to deliver.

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
| Real-time market research and simulation (private) | Python application for running ten parallel paper-only experiments, collecting data and comparing results. Includes automated tests and Grafana/Loki/Alloy monitoring. |
| [Sudoku Desktop](https://github.com/AnthonyGargano/sukoku-desktop) | A Go/Fyne desktop game with puzzle generation, solving algorithms, persistence, tests and benchmarks. [CI](https://github.com/AnthonyGargano/sukoku-desktop/actions) |

Xtern's [case study](projects/xtern/README.md) includes its architecture, actual incidents, recovery tests and deployment status. I've demonstrated repeatable configuration, timed firewall rollback and an authenticated remote backup and restore across isolated Linux VMs. Scheduled replication is enabled; the first unattended new-snapshot transfer remains under acceptance testing. This isn't a production rollout or geographically separate disaster recovery.

## How I work

I use AI coding tools to speed up implementation and help review changes. For Xtern, I set the requirements, directed separate implementation and review workflows, reviewed the code myself, built and tested it locally in Docker containers and validated the findings. When the results didn't prove what we were trying to establish, I adjusted the prompts, required changes and tested again. I made the deployment decisions.

That's an extension of how I already work with software teams, not a substitute for understanding the work.

## Tools I work with

**Professional:** Python, SQL, Perl, Kafka, Redpanda, Amazon S3, PostgreSQL, MariaDB, MongoDB, Linux, Docker, Grafana.

**Personal projects:** Go, Git, GitHub Actions, Ansible, automated testing, OpenTelemetry, Prometheus, Loki, Tempo, Alloy, REST APIs, WebSockets, SQLite, SSH, Hyper-V, systemd, nftables, Tailscale and Restic.
