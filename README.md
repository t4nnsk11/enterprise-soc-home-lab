# Enterprise SOC Home Lab

![Status](https://img.shields.io/badge/Project-In_Progress-orange)
![Splunk](https://img.shields.io/badge/SIEM-Splunk_Enterprise-green)
![pfSense](https://img.shields.io/badge/Firewall-pfSense-blue)
![Linux](https://img.shields.io/badge/OS-Linux-yellow)
![License](https://img.shields.io/badge/License-MIT-blue)

## Project Overview

A hands-on Security Operations Center (SOC) laboratory
designed to simulate enterprise security monitoring,
threat detection, threat hunting and incident response.

The project bridges academic cybersecurity knowledge
with practical security operations through a controlled
virtualized environment.

## Project Objectives

- Design a dedicated virtualized security infrastructure.
- Implement network isolation and firewall policies.
- Deploy and harden a SIEM platform.
- Collect and correlate network and endpoint telemetry.
- Develop SPL and KQL detection queries.
- Map adversary behavior to MITRE ATT&CK.
- Conduct controlled security incident simulations.
- Document investigations and remediation procedures.

## Technologies

| Technology | Purpose | Status |
|---|---|---|
| VMware Workstation | Virtualization | Operational |
| pfSense | Firewall and network security | Operational |
| Kali Linux | Security analyst workstation | Operational |
| Ubuntu Server 24.04 LTS | SIEM infrastructure | Operational |
| Splunk Enterprise | Security monitoring and analytics | Operational |
| Rsyslog | Remote log collection | Planned |
| Windows 10 | Endpoint monitoring | Planned |
| Sysmon | Endpoint telemetry | Planned |
| Active Directory | Identity infrastructure | Planned |
| Microsoft Sentinel | Cloud SIEM | Planned |

## Network Architecture

```mermaid
flowchart TD
    A[Internet] --> B[VMware NAT - VMnet8]
    B --> C[pfSense Firewall - FW-01]
    C --> D[Private SOC Network - VMnet2]
    D --> E[KALI-01]
    D --> F[SIEM-01 - Splunk Enterprise]
    D -.-> G[WIN-01 - Planned]
    D -.-> H[LINUX-01 - Planned]
    D -.-> I[DC-01 - Planned]
    C -. Planned Syslog .-> F
    J[Microsoft Sentinel - Planned]
```

## Network Addressing

| Host | IP Address | Role |
|---|---|---|
| FW-01 | 192.168.56.1 | Firewall and gateway |
| KALI-01 | 192.168.56.10 | SOC analyst workstation |
| WIN-01 | 192.168.56.20 | Planned Windows endpoint |
| SIEM-01 | 192.168.56.30 | Splunk Enterprise |
| LINUX-01 | 192.168.56.40 | Planned Linux endpoint |
| DC-01 | 192.168.56.50 | Planned domain controller |

## Implemented Security Controls

- Dedicated private virtual network.
- Restricted access to external private networks.
- Firewall rule logging.
- Controlled DNS and NTP communication.
- SSH public-key authentication.
- Disabled SSH password authentication.
- Disabled direct SSH root login.
- UFW host-based firewall.
- Restricted Splunk Web access.
- HTTPS encryption.
- Dedicated non-root Splunk service account.
- Automatic service startup through systemd.
- VMware recovery snapshots.

Certificate trust and hostname validation hardening
remain outstanding tasks.

## Splunk Enterprise Deployment

Splunk Enterprise was deployed on Ubuntu Server
with a dedicated non-root service account.

### Deployment Validation

- Successful administrator authentication.
- HTTPS connectivity.
- Internal log ingestion.
- SPL search execution.
- KV Store availability.
- System resource assessment.
- Automatic startup and reboot persistence.
- Baseline recovery snapshot.

## Practical SPL Investigations

### Identify Available Log Sources

```spl
index=_internal
| stats count by sourcetype
| sort - count
```

### Investigate Errors and Warnings

```spl
index=_internal sourcetype=splunkd
earliest=-15m latest=now
| where log_level="ERROR" OR log_level="WARN"
| stats count latest(_raw) AS latest_event
  by component log_level
| sort - count
```

### Analyze Raw Application Errors

```spl
index=_internal sourcetype=splunkd
component=CalcFieldProcessor
| table _time host component _raw
| sort - _time
| head 10
```

### Validate Recent Log Ingestion

```spl
index=_internal earliest=-5m latest=now
| stats count by sourcetype
| sort - count
```

## Technical Troubleshooting

During deployment, several operational issues
were investigated and addressed:

| Issue | Action |
|---|---|
| Splunk file permission errors | Corrected service ownership |
| Temporary Web connectivity failure | Verified service initialization |
| NTP configuration error | Corrected Chrony configuration |
| KV Store connection errors | Investigated startup logs and verified readiness |
| Calculated-field errors | Examined raw logs and default configuration |
| Unexpected power interruption | Verified infrastructure and service recovery |

## Project Roadmap

### Phase 1 - Infrastructure

- [x] VMware network configuration
- [x] pfSense deployment
- [x] Private network isolation
- [x] Kali Linux deployment
- [x] Ubuntu Server deployment
- [x] SSH and host firewall hardening

### Phase 2 - SIEM Deployment

- [x] Splunk Enterprise installation
- [x] Non-root service configuration
- [x] HTTPS configuration
- [x] Internal log analysis
- [x] KV Store verification
- [x] Reboot persistence testing
- [x] Baseline snapshot
- [ ] Certificate trust hardening

### Phase 3 - Security Monitoring

- [ ] Dedicated security indexes
- [ ] pfSense log ingestion
- [ ] Windows endpoint monitoring
- [ ] Sysmon integration
- [ ] Linux endpoint monitoring
- [ ] Microsoft Sentinel integration

### Phase 4 - Advanced Security Operations

- [ ] Detection engineering
- [ ] Threat hunting
- [ ] MITRE ATT&CK mapping
- [ ] Security dashboards
- [ ] Incident response simulations
- [ ] Digital forensics investigations

## Skills Demonstrated

- Network security engineering
- Linux system administration
- Firewall configuration
- Infrastructure hardening
- SIEM deployment
- SPL query development
- Log analysis
- Technical troubleshooting
- Service recovery
- Technical documentation

## Security Disclaimer

This project is intended exclusively for educational
purposes and authorized cybersecurity testing.

All security simulations will be performed against
systems owned by the lab operator or explicitly
authorized for testing.

Network isolation is not equivalent to full malware
containment. Live malware is outside the current scope.

## License

This project is licensed under the MIT License.
Third-party software remains subject to its own licenses.
