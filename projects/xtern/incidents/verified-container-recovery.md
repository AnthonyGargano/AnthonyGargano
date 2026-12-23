# Controlled acceptance: verified container recovery

**Date:** December 23, 2026  
**Type:** planned failure-injection exercise in a personal homelab  
**Target:** noncritical research-stack Grafana instance  
**Result:** automatic process recovery, incident correlation, and functional verification passed; final source-alert resolution not yet observed at this checkpoint.

## Objective

The existing container watchdog could detect and restart a stopped supervised container. A restart alone did not prove the application was functional or tell an operator what action had actually taken place. This acceptance exercise validates the added incident journal, durable recovery audit, and functional recovery verifier as a connected workflow.

No research workload, primary observability service, VPN or other application was intentionally stopped. A scheduled, bounded fallback was armed before failure injection and canceled when the watchdog recovered the test target. Existing maintenance and rolling retry-budget safeguards were checked before the test.

## Design

```mermaid
flowchart TD
    STOP["Controlled container stop"] --> WATCH["Watchdog: detect exited on repeated checks"]
    WATCH --> RESTART["Request start and record process-level result"]
    RESTART --> IDENT["Capture container ID, start timestamp, restart counter"]
    RESTART --> ALERT["Prometheus restart event / Alertmanager"]
    ALERT --> JOURNAL["Persistent incident occurrence"]
    IDENT --> QUEUE["Authenticated durable recovery event spool"]
    QUEUE --> JOURNAL
    IDENT --> VERIFY["Independent functional verifier"]
    PROBE["Existing application and synthetic probes"] --> VERIFY
    VERIFY -->|"Same incarnation and fresh passing samples"| QUEUE
    VERIFY -->|"Exact linked incident"| VERIFIED["Verified recovery evidence, not forced alert resolution"]
    VERIFIED --> RESOLVE["Self-healed classification upon source resolution"]
```

The verifier also handles missing, stale, failing or superseded evidence. Its verification window is 20 minutes. It waits for two distinct post-restart collection cycles and checks the exact process incarnation before and after reading evidence. The primary application and synthetic monitoring remain independent; failed probes are not themselves restart commands.

## Acceptance sequence and evidence

| Stage | Observed outcome |
| --- | --- |
| Journal and operator-channel acceptance | Automatic alert creation, source resolution, Telegram acknowledgment/direct replies and natural-language email reply recorded on the intended incident |
| Journal and audit regression tests | 30 passed, including duplicate/retry behavior, authentication and exact alert correlation |
| Durable audit acceptance | Local synthetic audit event delivered, queue drained, no failures during acceptance |
| Isolated container failure injection | Network-disabled disposable container stopped; watchdog started it; request and process-level success records both linked to one restart-event incident |
| Functional verifier tests | 11 passed, including stale evidence, identity changes, missing coverage and end-to-end classification through the real journal API using a temporary database |
| Controlled Grafana failure injection | Watchdog started the stopped Grafana, without fallback intervention; audit recorded request, running result and the exact process identity |
| Incident correlation | All three original audit entries associated with the same incident; exact attempt identity retained |
| First verification run | Failed before functional evaluation because SQLite's WAL-mode coordination could not operate under the original filesystem sandbox |
| Sandbox correction | A narrowly scoped systemd override allowed the journal directory for WAL sidecars while keeping the main database file and SQL connection read-only; no second Grafana restart required |
| Functional verification | Two fresh application collection cycles followed recovery; verifier recorded a passing result and reconfirmed process identity |
| Classification delivery | Authenticated recovery verification attached to the same incident; pending verification and classification-retry counts returned to zero |
| Incident state at checkpoint | Source alert still firing, verified recovery flag true, resolution type unknown pending source resolution |

The final classification transition on source resolution was exercised in automated integration tests. It was not yet observed for this live Grafana event at the time of the documentation update. The restart event's retention window is not actual application downtime.

## Runtime defect and correction

The verifier initially had a read-only systemd filesystem sandbox with only the recovery spool directory writable. Its SQLite connection was opened in read-only mode, but the active WAL-mode database still required access to coordination sidecars. A live test exposed the mismatch, even though local tests and initial idle service startup passed.

The corrected service configuration retains the strict filesystem sandbox, adds a scoped journal directory exception and explicitly keeps the main database file read-only. The Python connection retains read-only mode and query-only policy. Recovery verification and journal classification writes take place through a separate authenticated local API. This correction was incorporated in the functional verifier 0.1.1 deployment package. The live system uses the equivalent service override.

This illustrates why integration tests and runtime acceptance under the actual service sandbox are complementary.

## What this demonstrates — and what remains

- The Docker watchdog can recover an allowlisted stopped container within its policy and preserve evidence that the watchdog, rather than the operator, issued the start.
- A restart result is distinguishable from actual service functionality; the same restarted Grafana's database health was checked after the event.
- Recovery evidence can arrive before or after an Alertmanager notification and be correlated without time-based guessing.
- Acknowledgment, remediation evidence, source resolution and classification are separate properties of the incident.
- A journal delivery outage does not directly block the watchdog recovery policy; local queue records are retained and retried.
- No claim is made that this test proves all workload paths, full data durability, production service availability, or actual downtime metrics.

Automatic functional classification remains scoped to new, exactly correlated Docker watchdog-start events with sufficient probe coverage. PIA and DNS recovery evidence is retained, but exact mapping to their alert occurrences is still pending. Prometheus and Alertmanager need full native operational verification beyond readiness. Journal, audit-delivery and verifier health rules and backup/restore validation are the next engineering priorities.

**Public-safe scope:** no local addresses, alert identifiers, account identifiers, credentials, tokens, internal endpoint URLs, raw payloads or unredacted logs are included.
