# Anthony Gargano

**Software Development Manager | Technology Operations & Automation**

I lead software development in network operations, backed by more than 20 years of experience in telecommunications and technology operations.

My work focuses on bridging software engineering, infrastructure and operational teams to reduce manual workloads, improve reliability and solve complex operational problems.

## Engineering Focus

- Enterprise and network operations automation
- Event-driven architectures and systems integration
- Incident management and automated remediation
- Observability and operational reliability
- Engineering leadership and software delivery
- AI-assisted development and engineering governance

## Professional Engineering Highlights

- **Event-Driven Automation** — Led the development of event-driven solutions for network fault detection, event correlation, automated incident creation and escalation.

- **Operational Efficiency** — Led automation initiatives that reduced manual ticket creation, repetitive diagnostics and operational workloads.

- **Enterprise Systems Integration** — Oversaw integrations across network monitoring, incident management, workforce management and customer notification platforms.

- **Reliability & Compliance** — Led engineering initiatives supporting regulatory reporting, outage notifications and operational visibility.

- **Engineering Leadership** — Guide software development teams through requirements, architecture, implementation, code review, deployment and ongoing operational support.

- **AI-Assisted Engineering** — Drive the adoption of agentic AI within software development workflows, emphasizing code quality, security and engineering accountability.

## Agentic Development & Delivery Practices

I use repository-scoped Cursor rules to govern AI-assisted development rather than allowing generated changes to move directly into source control.

- **Review gates:** run Bugbot and Security Review on each code diff, address real findings, and repeat both reviews until the latest changes are clean before committing or pushing.
- **Risk-based validation:** emphasize access controls, filesystem boundaries, safe destructive operations, credential handling and security-sensitive logging. Passing tests are essential but do not replace code and security reviews.
- **Context continuity:** use structured handoffs and a custom Cursor hook implementation for carrying context across agent sessions. Keep sensitive notes and transcript excerpts out of version control, with redaction and bounded context as safeguards.
- **Delivery discipline:** separate planning from implementation when tradeoffs require it; use incremental changes, explicit verification and review gates. Automated CI is an additional layer of validation, not a substitute for these controls.

An example of these practices is available in the [Plex Queue review rules](https://github.com/AnthonyGargano/plex-queue/tree/main/.cursor/rules) and [project context tooling](https://github.com/AnthonyGargano/plex-queue/tree/main/.cursor).

## Technical Toolkit

Python · Go · SQL · Linux · Kafka · Redpanda  
Docker · Grafana · OpenTelemetry · Git

## Personal Projects

- [Sudoku Desktop](https://github.com/AnthonyGargano/sukoku-desktop) — Native desktop application built with Go and Fyne, featuring puzzle generation, solving algorithms and game-state management.
- [Plex Queue](https://github.com/AnthonyGargano/plex-queue) — Homelab automation integrating media library management, remote services, access controls and observability.

## Engineering Philosophy

I believe automation should solve problems rather than introduce unnecessary complexity. Reliability, maintainability, security and measurable operational improvements are central to how I approach software development.

I use AI-assisted engineering to accelerate development while emphasizing architectural decisions, validation, code quality and operational accountability.
