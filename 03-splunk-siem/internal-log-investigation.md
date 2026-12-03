# Case Study 001 — SIEM Operational Investigation

## 1. Investigation Summary

| Attribute | Details |
|---|---|
| Case ID | SOC-LAB-001 |
| Classification | Operational anomaly |
| Environment | Enterprise SOC Home Lab |
| Affected Asset | SIEM-01 |
| Platform | Splunk Enterprise |
| Investigation Method | SPL and Linux diagnostics |
| Security Compromise | Not established |
| Operational Status | Operational |
| Investigation Status | Monitoring |

## 2. Executive Summary

During the initial deployment of Splunk Enterprise,
internal telemetry revealed numerous ERROR and WARN
events associated with calculated fields, internal
services and KV Store connectivity.

An investigation was conducted to determine whether
these events indicated persistent service failures,
configuration problems or temporary startup conditions.

The investigation included log analysis, configuration
validation, service health checks, resource monitoring
and reboot persistence testing.

## 3. Investigation Objectives

- Identify affected Splunk components.
- Analyze raw application logs.
- Distinguish historical errors from active failures.
- Examine effective configuration.
- Validate KV Store availability.
- Assess system resource utilization.
- Confirm continued log ingestion.
- Verify operational recovery.

## 4. Initial Detection

The investigation began with an inventory
of available internal log sources.

```spl
index=_internal
| stats count by sourcetype
| sort - count
```

The initial search returned approximately
25,979 events across 38 sourcetypes.

Selected results:

| Sourcetype | Event Count |
|---|---:|
| splunkd | 12608 |
| node:supervisor | 2626 |
| node:sidecar:kvstore_pdl:stdout | 2602 |
| splunkd_access | 1820 |
| node:sidecar:postgres:stdout | 1221 |
| splunk_btool | 885 |

These results established that internal telemetry
was being successfully collected and indexed.

## 5. Error and Warning Investigation

The initial severity-based search identified
approximately 2,675 ERROR and WARN events.

```spl
index=_internal sourcetype=splunkd
(log_level=ERROR OR log_level=WARN)
| table _time host component log_level message
| sort - _time
```

The message field was not populated as expected.

Raw event inspection was therefore used
to obtain additional context.

```spl
index=_internal sourcetype=splunkd
| where log_level="ERROR" OR log_level="WARN"
| table _time host component log_level _raw
| sort - _time
```

## 6. Finding 001 — Calculated Field Errors

Component:

CalcFieldProcessor

Observed error:

Failed to reverse calculate field 'log_level'

Associated expression:

upper(coalesce(log_level, level))

Approximately 1,440 related events were observed.

Many events shared the same timestamp,
suggesting repetitive application processing errors.

### Configuration Investigation

The effective Splunk configuration was examined:

```bash
sudo -u splunk /opt/splunk/bin/splunk \
btool props list --debug | grep -F 'EVAL-log_level'
```

The calculated-field expression originated from
the default Splunk configuration.

No unauthorized configuration modification
was established.

### Investigation Assessment

The errors may have been associated with search
optimization and calculated-field processing.

A definitive software-level root cause was
not established.

### Mitigation

Severity filtering was moved into a subsequent
SPL where command.

Default Splunk configuration files were not modified.

## 7. Finding 002 — Internal Service Connectivity

Historical logs contained errors and warnings
associated with internal service connectivity.

Affected components included:

- KVServiceClient
- HttpClientRequest
- IntrospectionGenerator
- IPCBroker
- AdminManager

Observed symptoms included:

- Connection refused
- HTTP 502 responses
- Closed WebSocket connections
- Temporary internal service unavailability

A subsequent event indicated that the KV service
transitioned to READY.

### Service Validation

```bash
sudo -u splunk /opt/splunk/bin/splunk show kvstore-status
```

Reported status:

ready

The available evidence was consistent with
temporary service initialization conditions.

Persistent KV Store failure was not observed
during subsequent validation.

## 8. Finding 003 — Remaining Operational Warnings

A time-bounded search was conducted to distinguish
recent anomalies from historical events.

```spl
index=_internal sourcetype=splunkd
earliest=-15m latest=now
| where log_level="ERROR" OR log_level="WARN"
| stats count latest(_raw) AS latest_event
  by component log_level
| sort - count
```

The search returned seven recent events.

| Component | Severity | Count |
|---|---|---:|
| AdminManager | ERROR | 3 |
| HttpListener | WARN | 2 |
| LatestIDataEndpoints | WARN | 2 |

The remaining events involved:

- HTTP Event Collector connection cache.
- Local connections without received data.
- Distributed index introspection.

HTTP Event Collector had not yet been configured.

These events were retained for future investigation.

No new CalcFieldProcessor or KV Store errors
were observed within this specific search window.

## 9. Resource Investigation

Linux diagnostics were used to evaluate
potential resource exhaustion.

```bash
free -h
uptime
df -h
```

| Resource | Observed Value |
|---|---|
| Total usable RAM | 5.7 GiB |
| Available RAM | 4.3 GiB |
| Disk utilization | 16% |
| Swap utilization | Negligible |
| CPU load average | 1.72 / 1.25 / 0.82 |

No immediate evidence of resource exhaustion
was observed at the time of measurement.

## 10. Operational Recovery Validation

The SIEM server was rebooted to validate
service persistence and continued availability.

```bash
systemctl is-enabled Splunkd.service
systemctl is-active Splunkd.service
systemctl --failed
sudo ss -lntp
curl -kI https://127.0.0.1:8000
```

Post-reboot checks confirmed:

- Splunk service availability.
- HTTPS connectivity.
- Active host firewall.
- Continued internal log ingestion.
- No failed systemd units.

A recent internal log search returned
approximately 2,462 events across 19 sourcetypes.

```spl
index=_internal earliest=-5m latest=now
| stats count by sourcetype
| sort - count
```

## 11. Investigation Findings

| Finding | Assessment |
|---|---|
| Calculated-field errors | Investigated; workaround applied |
| KV Store connectivity | Operational readiness verified |
| Resource exhaustion | Not observed |
| Persistent service failure | Not observed during validation |
| Unauthorized access | Not established by available evidence |
| Remaining warnings | Require future monitoring |
| SIEM availability | Verified |

## 12. Lessons Learned

- Application errors do not automatically
  indicate a cybersecurity incident.
- Raw logs provide important investigative context.
- Historical errors must be distinguished from
  current operational failures.
- Time-bounded searches improve investigation accuracy.
- Effective configuration should be examined
  before modifying application settings.
- Service health must be independently validated.
- Operational recovery does not prove the absence
  of a security compromise.

## 13. Recovery Snapshot

Following operational validation, a VMware
recovery snapshot was created:

SIEM-01_Splunk_Installed_v1

## 14. Conclusion

The investigation demonstrated practical SIEM
troubleshooting, structured log analysis,
configuration validation and operational
recovery verification.

Splunk remained operational during subsequent
validation.

The precise cause of every historical error
was not conclusively established.

Further monitoring will continue as external
security telemetry is integrated.

## 15. Skills Demonstrated

- Security telemetry analysis
- SPL query development
- Raw log investigation
- Event severity analysis
- Configuration troubleshooting
- Root cause assessment
- Linux diagnostics
- Service health validation
- Evidence-based reporting
- Recovery verification
