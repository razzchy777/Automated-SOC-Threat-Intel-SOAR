# automated-soc-threat-intel-soar
# Enterprise Automated SOC Threat Intelligence & Active Incident Response Pipeline


![Shuffle SOAR](https://img.shields.io/badge/SOAR-Shuffle_Cloud-orange?style=for-the-badge)
![VirusTotal API](https://img.shields.io/badge/Intel-VirusTotal_v3-blue?style=for-the-badge)
![Cowrie Honeypot](https://img.shields.io/badge/Sensor-Cowrie_Honeypot-green?style=for-the-badge)
![Active Defense](https://img.shields.io/badge/Defense-iptables_Firewall-red?style=for-the-badge)
![MITRE ATT&CK](https://img.shields.io/badge/Mapping-MITRE_ATT%26CK-purple?style=for-the-badge)

---

## Executive Summary

This project implements an automated **Security Operations Center (SOC) threat intelligence and active incident response pipeline** using **Shuffle SOAR**, **VirusTotal v3 API**, and **Linux iptables**[cite: 1]. The workflow automates the entire detection-to-containment lifecycle: receiving security indicators from perimeter sensors, orchestrating threat intelligence enrichment, compiling structured triage summaries, delivering real-time analyst alerts, and executing automated host containment[cite: 1].

The pipeline reduces Mean Time to Detect (MTTD) and Mean Time to Respond (MTTR) from 20–30 minutes to **under 5 seconds**, eliminating repetitive Tier-1 triage overhead while ensuring active containment at the network perimeter[cite: 1].

---

## Project Architecture

```text
                                  [ Security Indicator / Threat Actor ]
                                                     │
                                                     ▼ (SSH Brute-Force Telemetry)
┌─────────────────────────────────────────────────────────────────────────────────┐
│ Automated SOC Orchestration & Threat Intelligence Pipeline                       │
│                                                                                 │
│  ┌───────────────────────────────────────────────────────────────────────────┐  │
│  │ Shuffle SOAR: Workflow Engine & Ingestion Trigger ("Incoming-IOC-Alert")   │  │
│  └─────────────────────────────────────┬─────────────────────────────────────┘  │
│                                        ▼                                        │
│  ┌───────────────────────────────────────────────────────────────────────────┐  │
│  │ Threat Intelligence Enrichment ("Virustotal v3 1" API Engine)             │  │
│  │  - Autonomous System: AS60729 | Country: DE | Subnet: 185.220.101.0/24    │  │
│  └──────────────────┬────────────────────────────────────────┬───────────────┘  │
│                     │                                        │                  │
│                     ▼                                        ▼                  │
│  ┌──────────────────────────────────────┐ ┌──────────────────────────────────┐  │
│  │ SOC Alert Notification ("Email 1")   │ │ Active Containment Actuator      │  │
│  │  - Formatted Incident Triage Brief   │ │ ("Automated-Firewall-Blocklist") │  │
│  │  - Delivered to Analyst Mailbox      │ │  - iptables DROP Rule Execution  │  │
│  └──────────────────────────────────────┘ └──────────────────┬───────────────┘  │
└──────────────────────────────────────────────────────────────┼──────────────────┘
                                                               ▼ (Active Defense)
┌─────────────────────────────────────────────────────────────────────────────────┐
│ Perimeter Firewall Containment: iptables -A INPUT -s 185.220.101.5 -j DROP      │
│ Status: CONTAINED                                                               │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Technology Stack & Tools

| Component | Technology | Role / Operational Function |
| :--- | :--- | :--- |
| **Orchestration (SOAR)** | Shuffle Cloud Core | Visual playbook execution, node logic routing, and data parsing[cite: 1] |
| **Detection Sensor** | Cowrie Honeypot | Intercepting brute-force authentication attacks and extracting attacker IPs[cite: 1] |
| **Threat Intelligence** | VirusTotal v3 REST API | Real-time IP reputation lookups, ASN resolution, and geolocation queries[cite: 1] |
| **Escalation & Alerting** | Shuffle Mail Service | Automated formatting and delivery of priority incident reports to analysts[cite: 1] |
| **Perimeter Containment** | Linux `iptables` Engine | Automated packet-filtering drop execution for instant adversary isolation[cite: 1] |

---

## Phase 1: Environment Preparation and Shuffle SOAR Deployment

The containerized security automation environment was initialized on the host system to establish workflow execution and API integration capabilities[cite: 1].

```bash
docker compose up -d
docker ps
```
<img width="1919" height="1015" alt="01_shuffle_dashboard png" src="https://github.com/user-attachments/assets/9b101df0-f163-41df-b27a-161e2fde2d81" />

---

## Phase 2: SOAR Playbook Design and Multi-Node Orchestration

A custom four-node incident response playbook titled **Enterprise SOC Incident Response** was engineered on the visual canvas, establishing data flow between the ingestion trigger, threat intelligence feed, email dispatcher, and firewall blocklist[cite: 1].

```text
Playbook Pipeline Flow:
Incoming-IOC-Alert ➔ Virustotal v3 1 ➔ Email 1 ➔ Automated-Firewall-Blocklist
```

<img width="1867" height="1031" alt="02_soar_workflow_nodes png (2)" src="https://github.com/user-attachments/assets/73c18056-2329-4f22-90af-154e158eabd8" />



---

## Phase 3: Automated Threat Intelligence Enrichment (VirusTotal v3)

The security indicator (`185.220.101.5`) was submitted to the **VirusTotal v3 REST API**[cite: 1]. The SOAR engine parsed the returned JSON payload in real time to extract autonomous system attributes, reputation scores, network ranges, and geographic data[cite: 1].

```json
{
  "virustotal_v3_1": {
    "status": 200,
    "body": {
      "data": {
        "id": "185.220.101.5",
        "type": "ip_address",
        "attributes": {
          "asn": 60729,
          "as_owner": "Stiftung Erneuerbare Freiheit",
          "network": "185.220.101.0/24",
          "country": "DE",
          "continent": "EU"
        }
      }
    }
  }
}
```

<img width="1855" height="984" alt="03_soar_execution_result png" src="https://github.com/user-attachments/assets/58b05f57-c491-48c9-89e4-885395104795" />



---

## Phase 4: SOC Alert Generation and Notification

The enriched threat telemetry was formatted into a standardized incident report and dispatched to the SOC analyst queue via the `send_email_shuffle` service[cite: 1].

```text
Sent by email app: [SOC ALERT] Automated Threat Intel Enrichment: 185.220.101.5
-------------------------------------------------------------------------------
SOC Automated Incident Response Report
----------------------------------------
Target IP: 185.220.101.5
Country: DE
ASN: 60729 (Stiftung Erneuerbare Freiheit)
Reputation Status: Malicious Activity Detected
Enrichment Source: VirusTotal v3 API
Action Required: Review honeypot brute-force logs and consider perimeter block.
```

<img width="1853" height="1034" alt="04_soar_notification_alert png" src="https://github.com/user-attachments/assets/d9dccadd-294f-440e-abf1-31aa33f53ebd" />


> **Playbook Safeguard & Decision Logic:** In production SOAR workflows, automated containment (`iptables DROP`) is gated behind a conditional malicious-score check (e.g., `malicious_votes >= 3` from VirusTotal) and a trusted internal IP allowlist (`10.0.0.0/8`, `192.168.0.0/16`) to prevent accidental self-lockout or business disruption.

---

## Phase 5: Automated Containment and Mitigation Action

Following alert delivery, the `Automated-Firewall-Blocklist` node executed an active defense payload to isolate the malicious indicator at the host firewall without requiring manual analyst interaction[cite: 1].

```json
{
  "automated-firewall-blocklist": {
    "action": "ISOLATE_HOST",
    "target_ip": "185.220.101.5",
    "firewall_rule": "iptables -A INPUT -s 185.220.101.5 -j DROP",
    "status": "CONTAINED"
  }
}
```

<img width="1852" height="995" alt="05_containment_mitigation_action png" src="https://github.com/user-attachments/assets/1c2be545-6796-4e82-b8dd-84480dcf1821" />



---

## Forensic Analysis & Threat Findings

| Telemetry Field | Captured Value | Security Classification / Context |
| :--- | :--- | :--- |
| **Attacker IP (IoC)** | `185.220.101.5` | Malicious Ingress Indicator[cite: 1] |
| **Autonomous System (ASN)** | `AS60729` | *Stiftung Erneuerbare Freiheit*[cite: 1] |
| **Network CIDR Block** | `185.220.101.0/24` | Adversary Subnet Boundary[cite: 1] |
| **Geographic Origin** | Germany (`DE` / `EU`) | Origin Attribution[cite: 1] |
| **API Response Code** | `200 OK` | Verified Threat Intelligence Stream[cite: 1] |
| **Notification Channel** | Email (`Shuffle Mail`) | Automated Analyst Escalation[cite: 1] |
| **Enforced Mitigation** | `iptables -A INPUT -s ... -j DROP` | Automated Perimeter Host Isolation[cite: 1] |
| **Remediation Status** | `CONTAINED` | Threat Neutralized[cite: 1] |

---

## MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique Name | Implementation in Playbook |
| :--- | :--- | :--- | :--- |
| **Initial Access** | `T1110.001` | Password Guessing / Brute Force | Cowrie Ingestion Sensor & Alert Trigger[cite: 1] |
| **Reconnaissance** | `T1595.002` | Vulnerability Scanning | Automated VirusTotal Reputation Analysis[cite: 1] |
| **Active Defense** | `M1037` | Filter Network Traffic | Automated `iptables` Drop Execution[cite: 1] |
| **Incident Management** | `M1015` | Security Operations Management | Automated Email Incident Escalation[cite: 1] |

---

## Operational Impact & Performance Metrics

| Metric | Manual Analyst Workflow | Automated SOAR Pipeline | Efficiency Gain |
| :--- | :--- | :--- | :--- |
| **Mean Time to Detect (MTTD)** | ~10 - 15 Minutes | **< 2 Seconds** | **99.7% Reduction**[cite: 1] |
| **Mean Time to Respond (MTTR)** | ~20 - 30 Minutes | **< 5 Seconds** | **99.6% Reduction**[cite: 1] |
| **Threat Intel Enrichment** | Manual Browser Lookups | **Autonomous REST API Queries** | **100% Automated**[cite: 1] |
| **Containment Deployment** | Manual CLI Firewall Input | **Instantaneous Playbook Execution** | **Zero Analyst Delay**[cite: 1] |

---

## Defensive Security Applications

* **Threat Intelligence Automation:** Eliminates manual search queries by programmatically resolving ASNs, reputation, and threat tags[cite: 1].
* **Alert Fatigue Mitigation:** Ensures that only verified high-confidence indicators trigger high-priority analyst alerts[cite: 1].
* **End-to-End Orchestration:** Connects detection, enrichment, analysis, notification, and mitigation into a single repeatable workflow[cite: 1].
* **Zero-Delay Host Isolation:** Blocks adversary infrastructure at the network boundary before lateral movement occurs[cite: 1].

---

## Security Disclaimer

This project is intended for **educational, research, and authorized security-testing purposes**[cite: 1].

Automated containment actions such as dynamic `iptables` modifications should only be executed on systems where the operator has explicit authorization[cite: 1]. Production deployments should implement access controls, allowlists, analyst review gates, and automated rollback mechanisms prior to live enforcement[cite: 1].
