# Splunk Enterprise Deployment and Hardening

## 1. Overview

Splunk Enterprise serves as the primary Security
Information and Event Management (SIEM) platform
within the SOC home lab.

The platform provides centralized log indexing,
security analytics, event correlation and
investigation capabilities.

## 2. Server Specifications

| Component | Configuration |
|---|---|
| Hostname | SIEM-01 |
| Operating System | Ubuntu Server 24.04 LTS |
| Processor | 4 vCPU |
| Memory | 6 GB |
| Storage | 100 GB |
| IP Address | 192.168.56.30/24 |
| Default Gateway | 192.168.56.1 |
| SIEM | Splunk Enterprise 10.6.2.5 |
| Installation Path | /opt/splunk |
| Service Account | splunk |

## 3. Deployment Architecture

```mermaid
flowchart LR
    A[KALI-01] -->|SSH TCP 22| B[Ubuntu Server]
    A -->|HTTPS TCP 8000| C[Splunk Web]
    B --> C
    C --> D[Splunkd]
    D --> E[Internal Indexes]
    D --> F[KV Store]
    G[pfSense] -.->|Planned Syslog| B
```

## 4. Operating System Preparation

The Ubuntu server was updated and configured
with the following supporting packages:

- OpenSSH Server
- Chrony
- Rsyslog
- UFW
- Open VM Tools
- Curl
- Wget
- Tcpdump
- DNS utilities
- Htop
- Jq

System updates and time synchronization were
completed before SIEM deployment.

## 5. SSH Security Hardening

SSH public-key authentication was implemented
using an Ed25519 key pair.

The following security configuration was applied:

```conf
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
LoginGraceTime 30
AllowUsers socadmin
```

The configuration was validated before
reloading the SSH service.

Private keys and authentication credentials
are excluded from this repository.

## 6. Host-Based Firewall

UFW was configured using a default-deny
incoming traffic policy.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.10 to any port 22 proto tcp
sudo ufw allow from 192.168.56.10 to any port 8000 proto tcp
sudo ufw logging low
sudo ufw enable
```

### Network Access Policy

| Port | Service | Access |
|---|---|---|
| 22/TCP | SSH | KALI-01 only |
| 8000/TCP | Splunk Web | KALI-01 only |
| 8089/TCP | Splunk Management | Remote access blocked |
| 514/UDP | Syslog | Planned |
| 9997/TCP | Forwarder ingestion | Planned |
| 8088/TCP | HTTP Event Collector | Planned |

## 7. Splunk Installation

Splunk Enterprise was installed using the
official Linux AMD64 Debian package.

Package integrity was checked using SHA-512.

The installation was configured to run under
a dedicated non-root service account.

### File Ownership

A permission issue encountered during initial
deployment was corrected by restoring ownership
of the dedicated Splunk installation directory.

```bash
sudo chown -R splunk:splunk /opt/splunk
```

This remediation was specific to the standalone
laboratory installation.

### Start Splunk

```bash
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
```

## 8. Automatic Service Startup

Splunk was configured as a systemd-managed service.

```bash
sudo /opt/splunk/bin/splunk enable boot-start \
-systemd-managed 1 \
-user splunk \
-group splunk
```

Service verification:

```bash
systemctl is-enabled Splunkd.service
systemctl is-active Splunkd.service
systemctl show Splunkd.service -p User -p Group
```

Expected operational state:

```text
enabled
active
User=splunk
Group=splunk
```

## 9. HTTPS Configuration

Configuration file:

/opt/splunk/etc/system/local/web.conf

```ini
[settings]
enableSplunkWebSSL = true
httpport = 8000
```

File ownership and permissions:

```bash
sudo chown splunk:splunk /opt/splunk/etc/system/local/web.conf
sudo chmod 640 /opt/splunk/etc/system/local/web.conf
```

The service was restarted and HTTPS
connectivity was validated.

```bash
curl -kI https://127.0.0.1:8000
```

Observed response:

```text
HTTP/1.1 303 See Other
Server: Splunkd
Location: https://127.0.0.1:8000/en-US/
```

The curl -k option was used for diagnostic
connectivity testing only.

Certificate trust and hostname validation
remain outstanding security improvements.

## 10. Time Synchronization

Chrony was configured to synchronize
with the pfSense firewall.

```conf
server 192.168.56.1 iburst prefer
```

Verification commands:

```bash
chronyc sources -v
chronyc tracking
systemctl is-active chrony
```

Accurate timestamps support event correlation,
incident investigation and forensic analysis.

## 11. SIEM Operational Validation

| Validation | Result |
|---|---|
| Splunk service startup | Passed |
| Non-root execution | Passed |
| HTTPS connectivity | Passed |
| Administrator authentication | Passed |
| Internal log ingestion | Passed |
| SPL query execution | Passed |
| KV Store availability | Passed |
| Reboot persistence | Passed |
| Recovery snapshot | Completed |

### KV Store Verification

```bash
sudo -u splunk /opt/splunk/bin/splunk show kvstore-status
```

Observed status:

```text
status : ready
```

## 12. Resource Assessment

The following measurements were recorded
during initial operational testing.

| Resource | Observed Value |
|---|---|
| Total usable RAM | 5.7 GiB |
| RAM used | Approximately 1.5 GiB |
| Available RAM | Approximately 4.3 GiB |
| Root filesystem | 96 GB |
| Disk used | Approximately 15 GB |
| Disk utilization | 16% |
| Swap utilization | Negligible |
| CPU load average | 1.72 / 1.25 / 0.82 |

These measurements represent a point-in-time
assessment of the initial laboratory workload.

They do not establish production capacity.

## 13. Troubleshooting

| Issue | Investigation or Resolution |
|---|---|
| Permission denied during startup | Corrected installation ownership |
| Temporary HTTPS connection failure | Checked service initialization and listening ports |
| Chrony configuration failure | Corrected configuration syntax |
| KV Store connection errors | Investigated startup telemetry and verified ready status |
| Calculated-field errors | Examined raw events and effective configuration |
| Unexpected power interruption | Validated service recovery and infrastructure health |

Default Splunk configuration files were not
modified during calculated-field investigation.

## 14. Recovery Management

The following SIEM snapshots were created:

- SIEM-01_Secure_Baseline_v1
- SIEM-01_Splunk_Installed_v1

The second snapshot preserves the operational
SIEM deployment before external log integration.

## 15. Known Limitations

- Standalone Splunk deployment.
- Limited laboratory hardware resources.
- Certificate trust hardening remains pending.
- External firewall telemetry not yet integrated.
- Endpoint telemetry not yet integrated.
- No high-availability architecture.
- No production capacity or performance certification.

## 16. Planned Improvements

- Dedicated security indexes.
- pfSense remote syslog integration.
- Windows Event Log and Sysmon collection.
- Linux security telemetry.
- Security dashboards.
- SPL detection rules.
- MITRE ATT&CK mappings.
- Microsoft Sentinel integration.
- Incident response simulations.

## 17. Skills Demonstrated

- SIEM installation and administration
- Linux server hardening
- SSH security
- TLS configuration
- Host-based firewall administration
- Systemd service management
- Log analysis
- Application troubleshooting
- Resource monitoring
- Operational validation
- Disaster recovery
