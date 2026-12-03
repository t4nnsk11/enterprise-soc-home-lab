# pfSense Firewall Configuration

## 1. Overview

pfSense serves as the primary network security gateway
for the SOC home lab.

The firewall provides routing, network access control,
DNS resolution, DHCP services and security event logging.

## 2. Firewall Specifications

| Component | Configuration |
|---|---|
| Hostname | FW-01 |
| Domain | soclab.home.arpa |
| Platform | pfSense CE |
| CPU | 2 vCPU |
| RAM | 2 GB |
| Storage | 16 GB |
| Timezone | Europe/Tirane |

## 3. Network Interfaces

| Interface | Adapter | Network | Configuration |
|---|---|---|---|
| WAN | em0 | VMnet8 | DHCP |
| LAN | em1 | VMnet2 | 192.168.56.1/24 |

The WAN interface receives its IP address from
the VMware NAT network.

The LAN interface provides gateway services
to the dedicated SOC network.

## 4. DHCP Configuration

- DHCP backend: Kea DHCP
- Network: 192.168.56.0/24
- Gateway: 192.168.56.1
- DNS server: 192.168.56.1
- DHCP range: 192.168.56.100-192.168.56.200
- Domain: soclab.home.arpa

Static mappings and manually configured addresses
are used for critical infrastructure.

## 5. DNS and NTP

### DNS

- Primary upstream DNS: 1.1.1.1
- Secondary upstream DNS: 8.8.8.8
- WAN DNS override disabled
- Laboratory clients use pfSense for DNS resolution

### NTP

- Centralized time synchronization through pfSense
- NTP access permitted from laboratory systems
- Ubuntu SIEM server synchronized using Chrony

Accurate timestamps are essential for SIEM correlation,
incident investigation and forensic timeline reconstruction.

## 6. Firewall Aliases

Alias name: Private_networks

| Network | Description |
|---|---|
| 10.0.0.0/8 | RFC 1918 private network |
| 172.16.0.0/12 | RFC 1918 private network |
| 192.168.0.0/16 | RFC 1918 private network |

This alias simplifies firewall policy management
and restricts routed access to private networks.

## 7. LAN Firewall Policies

Rules are evaluated from top to bottom.

| Order | Rule | Protocol | Destination | Port | Action |
|---|---|---|---|---|---|
| 1 | Anti-lockout | TCP | LAN address | 80/443 | Pass |
| 2 | ALLOW_NTP_TO_FIREWALL | UDP | LAN address | 123 | Pass |
| 3 | ALLOW_DNS_TO_FIREWALL | TCP/UDP | LAN address | 53 | Pass |
| 4 | BLOCK_PRIVATE_NETWORKS | IPv4 Any | Private_networks | Any | Block |
| 5 | Default LAN access | IPv4 Any | Any | Any | Pass |

The default IPv6 allow rule is disabled.

Logging is enabled for the custom DNS, NTP
and private-network restriction rules.

## 8. Firewall Decision Flow

```mermaid
flowchart TD
    A[Incoming LAN Traffic] --> B{Firewall Management?}
    B -->|Matches anti-lockout rule| C[Allow]
    B -->|No| D{NTP to Firewall?}
    D -->|Yes| C
    D -->|No| E{DNS to Firewall?}
    E -->|Yes| C
    E -->|No| F{Private Destination?}
    F -->|Yes| G[Block and Log]
    F -->|No| H[Allow IPv4 Traffic]
```

## 9. Security Validation

| Test | Expected Result | Status |
|---|---|---|
| Default gateway configuration | Correct gateway | Passed |
| Public IP connectivity | Allowed | Passed |
| DNS resolution | Operational | Passed |
| Access to physical home network | Blocked | Passed |
| Access to VMware NAT gateway | Blocked | Passed |
| External HTTPS connectivity | Allowed | Passed |

## 10. Recovery and Configuration Management

A pfSense configuration backup was created.

VMware recovery snapshot:

FW-01_Secure_Baseline_v1

Configuration backups containing sensitive information
are stored privately and excluded from the public repository.

## 11. Known Limitations

- Hosts on the same subnet communicate directly.
- Same-subnet traffic does not traverse pfSense.
- Current outbound Internet access is broadly permitted.
- Firewall isolation is not equivalent to malware containment.
- Remote firewall log ingestion is not yet configured.
- IDS/IPS capabilities are not yet implemented.

## 12. Planned Improvements

- Centralized syslog collection.
- Splunk firewall log ingestion.
- Firewall event field extraction.
- Network security dashboards.
- Suspicious connection detection.
- Controlled port-scan detection exercises.
- Dedicated network segmentation.
- IDS/IPS evaluation.

## 13. Skills Demonstrated

- Firewall administration
- Network security architecture
- TCP/IP networking
- DHCP and DNS administration
- Firewall rule evaluation
- Network access control
- Security logging
- Connectivity troubleshooting
- Configuration management
- Disaster recovery planning
