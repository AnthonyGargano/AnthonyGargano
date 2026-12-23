# Incident report — Tempo storage index failure

[Back to Xtern architecture and monitoring](../README.md)

**Date:** December 22, 2026  
**Environment:** Personal homelab, Grafana Tempo with local filesystem storage  
**Status:** Targeted repair completed; immediate functional recovery validated, recurrence monitoring enabled

## Executive summary

While expanding the homelab from container monitoring to application health checks, I found a failure mode that a green readiness indicator alone could not detect. Tempo's tenant-index polling was experiencing repeated errors despite the service reporting ready. I isolated a malformed block in local storage, performed a narrowly scoped repair with a verified cold backup, and validated both historical trace retrieval and a new trace traversing the OpenTelemetry-to-Tempo pipeline. I then added native application monitoring to detect the same class of failure in the future.

## Detection and impact

The affected component was Tempo's trace backend. Application probes initially observed intermittent HTTP 503 responses, but the readiness endpoint subsequently returned HTTP 200 without a container restart. Recent logs showed repeated JSON parsing errors in the tenant block polling operation, roughly five minutes apart.

The practical risk was impaired discovery and retrieval of historical trace blocks and potentially interrupted retention processing. I did not measure a complete service outage, prove that all historical traces were inaccessible, or establish an exact data-loss duration.

## Evidence

| Evidence | Observation | Interpretation |
| --- | --- | --- |
| Runtime state | Container running; readiness later returned HTTP 200 | Runtime and readiness alone did not expose the persistent storage issue |
| Application logs | Repeated tenant block polling errors reporting unexpected end of JSON input | Backend metadata parsing was failing |
| Native Tempo metrics | 288 polling operations and 576 cumulative tenant-index errors at initial inspection | Historical errors were substantial; cumulative counts alone did not prove recurrence |
| Live counter trend | Errors increased from 576 to 578 and then 580 while readiness was healthy | Confirmed this was an active problem, not merely a lifetime counter |
| Local storage inspection | Same block present in backend and WAL storage; metadata, data, index and bloom files were zero bytes in both copies | Strong candidate for malformed block metadata; no non-empty trace payload found in those directories |

The metric used was `tempodb_blocklist_tenant_index_errors_total`, with `tempodb_blocklist_poll_duration_seconds_count` as the independent polling-progress signal. During diagnosis, I added a private 30-second native Prometheus scrape of Tempo and verified the target was up, so the counter trend could be observed continuously instead of relying only on container logs.

A [related Tempo issue report](https://github.com/grafana/tempo/issues/8054) describes empty block metadata interfering with tenant block discovery and retention under local storage. That informed the diagnosis, but the reported affected versions differ from this lab's deployment. The exact cause of the original zero-byte files was not established; I did not attribute it to a specific disk, power-loss event, or upstream defect.

## Controlled remediation

I chose a targeted manual repair rather than a restart loop or blanket volume deletion.

1. Confirmed the synthetic failure-injection test had ended, the correct backup filesystem was mounted, the active container's Tempo volume matched expectations, and the service was running.
2. Enabled watchdog maintenance mode to prevent an unintended automatic restart during repair.
3. Stopped only Tempo for a consistent backup.
4. Rechecked the two suspect block directories after shutdown and aborted on any unexpected non-empty file.
5. Archived the complete Tempo data volume to the dedicated backup drive, verified archive readability, and recorded a checksum.
6. Quarantined only the two affected block directories outside active storage, retaining both the full-volume backup and the original block directories. No blanket deletion was performed.
7. Restarted Tempo, allowed it to initialize, verified readiness, and removed the temporary maintenance marker. Startup initially returned HTTP 503 before becoming ready.

The raw incident backup was access-restricted; it was separate from the normal encrypted Restic repository. The intervention temporarily interrupted trace ingestion and query availability; other persistent applications were not intentionally stopped. The backup and quarantined files preserve a recovery path if further investigation is needed. A migration or full-volume restore from this incident archive was not performed after the repair.

## Recovery verification

| Acceptance criterion | Observed result |
| --- | --- |
| Backup verification | Full volume archive created, readable archive listing verified, checksum recorded |
| Intended remediation | Both malformed block directories quarantined; other blocks left in place |
| Application availability | Tempo restarted and readiness returned HTTP 200 |
| Monitoring restored | Prometheus native scrape returned `up = 1` |
| Polling progress | Three completed post-repair polling cycles observed |
| Index errors | No new tenant-index error series observed after restart through initial validation |
| Historical data | Search returned five historical trace results (requested limit of five); one selected trace was retrieved successfully |
| Fresh trace | OpenTelemetry accepted a labeled test span (HTTP 200); retrieval by its unique trace ID verified the expected span after 4.16 seconds of lookup time |
| Scheduled validation | First recurring synthetic transaction succeeded in 6.12 seconds total; both ingestion and retrieval passed, with zero consecutive failures |

Old counter samples can remain visible in range-based Prometheus/Grafana queries after a restart. Their presence is not itself a new incident. The immediate observed recovery was successful; long-term behavior and the full extent of historical trace availability have not been independently proven. The synthetic test confirms the ingest-to-query path, not guaranteed persistence of every new trace after a restart.

## Prevention and operational improvements

| Control | Purpose |
| --- | --- |
| Native Tempo metrics scrape | Expose backend operation alongside readiness and container state |
| Internal operations dashboard | Show scrape availability, polling activity, current errors and historical counter changes |
| Tenant-index error alert | Warn after repeated estimated errors in the 10-minute window; require fresh current series and account for counter resets |
| Polling-stall alert | Escalate if polling makes no progress over approximately 15 minutes with sufficient samples |
| Native metrics unavailability alert | Warn if the monitoring target cannot be scraped while the container is running |
| Recurring synthetic trace transaction | Inject one low-volume, labeled span approximately every five minutes; verify retrieval, duration, freshness, and consecutive failure count |
| Warning/critical synthetic alerts | Two and four consecutive failed executions respectively; stale collector monitored separately |
| Maintenance safeguards | Suppress intentional recovery attempts and application warnings during planned work; avoid unbounded application-health-based restarts |
| Private notification drill-down | Alertmanager and Prometheus query links are reachable through the authenticated Tailscale overlay; a separate synthetic failure test verified the links in a delivered email |

The new rules were loaded and evaluated successfully. Their individual failure/critical/stall paths have not all been exercised, and warning and critical notifications can overlap during escalation. The later Xtern expansion added four additional synthetic transactions, Prometheus/Alertmanager native self-scrapes and independent external heartbeat monitoring. The monitoring-pipeline heartbeat's outage and recovery notification path was tested successfully. See the [current Xtern case study](../README.md) for the updated state; an off-site backup copy remains planned.

## Lessons

- Container state, readiness, native operational metrics, and working transactions answer different questions. A single green health indicator can mask a serious degraded service.
- A cumulative error counter is not an incident by itself. A live increase is stronger evidence of recurrence.
- Scope repair narrowly; require a consistent backup and verify it before moving production data, even in a homelab.
- Verify recovery at the actual service boundary, including historical data and a fresh transaction.
- Close the engineering loop: turn the failure mode you found into a signal, actionable alert and operator drill-down.

This is a personal lab incident report, not employer system information or an SLA claim. Machine identifiers, private network addresses, storage paths, raw traces, credentials and notification endpoints have been omitted.
