# Incident report — VPN functional failure and automated recovery

[Back to Xtern architecture and monitoring](../README.md)

**Date:** December 22, 2026  
**Environment:** Personal Ubuntu homelab using OpenVPN, systemd-resolved, a fail-closed egress guard and a private Tailscale management path  
**Status:** Connectivity and DNS restored; lifecycle integration deployed; controlled DNS repair and VPN restart tests passed

## Summary

While introducing an external host heartbeat, I found that an active VPN service and an apparently valid tunnel route did not imply functional connectivity. The heartbeat failed on DNS resolution, but testing a public IPv4 destination directly also timed out. OpenVPN logs showed repeated TLS handshake failures and reconnect attempts. A full VPN service restart restored the data path; setting VPN-specific DNS restored name resolution and the heartbeat.

Rather than rely on manual repair whenever the tunnel entered this state, I added lifecycle DNS integration and a bounded functional watchdog. Two controlled fault-injection exercises verified automatic DNS repair and a real VPN restart. The firewall guard and private management path remained part of the recovery design.

## Evidence and diagnosis

| Observation | Interpretation |
| --- | --- |
| External heartbeat failed with a resolver error | Outbound heartbeat could not reach its destination |
| Tunnel DNS had no active resolver scope | VPN-specific DNS configuration was missing |
| A public IPv4 destination routed through the tunnel, but HTTPS timed out | The failure was not only DNS; the tunnel data path was unusable |
| Direct queries to the two VPN DNS resolvers timed out | Configuring DNS alone could not restore service |
| OpenVPN unit was active; logs showed recurring TLS handshake failures and soft restarts | Runtime state and route presence were insufficient indicators of connection health |
| Full service restart restored direct-IP HTTPS access | Functional egress recovered without disabling the kill switch |
| VPN resolver settings restored; hostname lookup used the tunnel and HTTPS succeeded | DNS and connectivity were both recovered |
| External host heartbeat returned HTTP 200 | The original symptom was resolved |

The exact upstream cause of the repeated TLS failures was not established. I did not measure the full outage duration or attribute it to a specific provider fault. The lesson is that a valid route and a running process are necessary but not sufficient evidence.

## Remediation and safeguards

- Retain the existing fail-closed VPN guard and private management access. Ordinary Internet egress is not permitted to bypass the VPN during recovery.
- Install OpenVPN route lifecycle hooks to apply the tunnel-scoped DNS servers only when the expected tunnel route is present, and remove those settings as the tunnel is torn down.
- Run a host-side functional watchdog approximately once per minute; observe guard state, direct connectivity and DNS independently.
- Repair missing VPN DNS configuration without unnecessarily restarting the VPN.
- Request a VPN service restart after three consecutive failed connectivity checks, with a cooldown and a rolling 24-hour limit of four watchdog restart attempts. Persist the counters and do not retry indefinitely.
- Expose connectivity, DNS, guard status, overall health, consecutive failure count, recovery activity and freshness through Node Exporter textfile metrics; Prometheus evaluates the resulting operational signals.
- Keep the external heartbeat outside the local alerting failure domain.

## Controlled acceptance tests

| Test | Method | Observed result |
| --- | --- | --- |
| DNS configuration repair | Temporarily remove the tunnel DNS configuration, schedule a safety recovery, and run the watchdog in a detached unit | Missing configuration detected and restored; DNS repair count increased from 0 to 1 in approximately one second |
| Automatic VPN restart | Inject three failed connectivity probes in isolated transient units, preserving the actual guard and other applications; schedule a safety recovery | Watchdog requested an actual OpenVPN service restart; systemd invocation changed |
| Functional verification | Run the normal health probe after restart | Connectivity, DNS, and guard checks all returned healthy; failure count reset; one restart attempt recorded in rolling history; functional recovery observed about four seconds after injection began |
| External heartbeat | Run the host heartbeat through the recovered VPN and DNS path | HTTP 200 confirmed |

The probe injection accelerated the normal multi-check failure threshold; these timings are not a promise of outage resolution in four seconds under real network conditions. The test proved the watchdog's restart decision and functional recovery, not every possible VPN failure or the restart-budget-exhaustion path. The previous host and container cut-off tests established that direct public connections timed out when the VPN was stopped; those tests did not establish comprehensive leak protection against every possible configuration change.

The operator also confirmed that firing and resolved messages for VPN DNS reconciliation and the automatic restart attempt arrived through email and Telegram.

## Operational follow-through

The deployed monitoring now separates tunnel state, functional connectivity, DNS, egress-guard integrity, repeated recovery attempts and stale collection data. A second external heartbeat independently traverses Prometheus and Alertmanager. A scoped, time-limited heartbeat silence produced an external DOWN notification, followed by a recovery notification when the silence expired; both external checks were subsequently green. Email and Telegram delivery of the external outage and recovery notifications was confirmed. This confirms that the monitoring pipeline can be detected as unavailable from outside the lab even when the local system cannot notify normally. It does not test every notification integration or remove the shared host and network dependencies.

## Lessons

- Verify the user's actual service path, not just the process or interface status.
- Diagnose transport and resolver failures separately before restarting a service.
- Prefer a minimal repair when possible; escalate to a bounded restart only when functional evidence warrants it.
- Keep recovery guardrails in place, record actions, and require post-recovery functional verification.
- Monitor the monitoring system from outside its own failure domain.

This is a personal lab incident report, not an employer incident, security certification or service-level guarantee. Private addresses, device and network identifiers, VPN endpoints, credentials, raw logs and notification destinations are intentionally omitted.
