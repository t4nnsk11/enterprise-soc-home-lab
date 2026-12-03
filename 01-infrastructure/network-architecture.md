# -Network Architecture

## 1. Overview

The SOC laboratory operates within a dedicated VMware
virtualized environment, designed to provide controlled
security monitoring and authorized attack simulations.

## 2. Physical Host

| Component | Specification |
|---|---|
| Processor | Intel Xeon E5-1630 v3 |
| Memory | 16 GB RAM |
| Operating System | Windows 10 Pro |
| Hypervisor | VMware Workstation Pro 17.5.2 |

## 3. Virtual Networks

| Network | Type | Subnet | Purpose |
|---|---|---|---|
| VMnet8 | NAT | 192.168.17.0/24 | Internet connectivity |
| VMnet2 | Host-only | 192.168.56.0/24 | Private SOC network |

VMware DHCP and the host virtual adapter are disabled
on VMnet2. DHCP and routing are managed by pfSense.

## 4. Network Topology

```mermaid
flowchart TD
    A[Internet] --> B[VMware NAT]
    B --> C[pfSense WAN Interface]
    C --> D[pfSense LAN Interface]
    D --> E[VMnet2 Private Network]
    E --> F[KALI-01]
    E --> G[SIEM-01]
    E -.-> H[WIN-01 - Planned]
    E -.-> I[LINUX-01 - Planned]
    E -.-> J[DC-01 - Planned]
```

## 5. Virtual Machine Inventory

| Hostname | IP Address | Role | Status |
|---|---|---|---|
| FW-01 | 192.168.56.1 | Firewall | Operational |
| KALI-01 | 192.168.56.10 | Analyst workstation | Operational |
| SIEM-01 | 192.168.56.30 | Splunk Enterprise | Operational |
| WIN-01 | 192.168.56.20 | Windows endpoint | Planned |
| LINUX-01 | 192.168.56.40 | Linux endpoint | Planned |
| DC-01 | 192.168.56.50 | Domain controller | Planned |

## 6. SIEM Server Resources

| Resource | Allocation |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| CPU | 4 vCPU |
| RAM | 6 GB |
| Storage | 100 GB |
| Network Adapter | VMnet2 |
| Default Gateway | 192.168.56.1 |
| DNS Server | 192.168.56.1 |

## 7. Security Design

- Dedicated virtual network for laboratory systems.
- Restricted routed access to external private networks.
- Centralized firewall management.
- Controlled DNS and NTP communication.
- Host-based firewall restrictions.
- SSH public-key authentication.
- Encrypted SIEM Web communication.
- Non-root SIEM service execution.
- Recovery snapshots for critical infrastructure.

## 8. Connectivity Validation

| Test | Result |
|---|---|
| Internet connectivity | Passed |
| DNS resolution | Passed |
| External private network restrictions | Passed |
| SSH connectivity | Passed |
| Splunk HTTPS connectivity | Passed |
| SIEM reboot persistence | Passed |
| Internal log ingestion | Passed |

## 9. Recovery Snapshots

- FW-01_Secure_Baseline_v1
- SIEM-01_Secure_Baseline_v1
- SIEM-01_Splunk_Installed_v1

## 10. Known Limitations

- Laboratory hardware is not production-grade.
- Hosts currently share a single private subnet.
- Same-subnet traffic does not traverse the firewall.
- Certificate trust hardening remains pending.
- Live malware execution is outside the current scope.

## 11. Future Improvements

- Dedicated endpoint and server network segments.
- Centralized firewall telemetry.
- Windows and Linux endpoint monitoring.
- Active Directory infrastructure.
- Microsoft Sentinel cloud integration.
- Detection engineering and incident response exercises.
