# automated-soc-threat-intel-soar

# Enterprise Automated SOC Threat Intelligence & Active Incident Response Pipeline

## Executive Summary

This project implements an automated **Security Operations Center (SOC) threat intelligence and active incident response pipeline** using **Shuffle SOAR** and **VirusTotal**. The workflow automates the process of receiving a security indicator, performing threat intelligence enrichment, analyzing the returned intelligence data, generating a SOC alert, and executing an automated containment action.

The pipeline demonstrates how **Security Orchestration, Automation and Response (SOAR)** can be used to connect threat intelligence, incident analysis, security notification, and active mitigation into a single repeatable workflow.

---

## Project Architecture

```text
                         [ Security Indicator / IOC ]
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Automated SOC Pipeline                          │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                       Shuffle SOAR                              │   │
│   │          Automated Workflow / Playbook Execution                │   │
│   └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                    Threat Intelligence                          │   │
│   │                  Indicator Enrichment                            │   │
│   └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                       VirusTotal API                             │   │
│   │             Reputation / Threat Intelligence Analysis            │   │
│   └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                    Incident Analysis                             │   │
│   │                JSON Response Processing                          │   │
│   └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                     SOC Notification                             │   │
│   │                  Automated Alert Summary                          │   │
│   └──────────────────────────────┬──────────────────────────────────┘   │
│                                  ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                 Automated Containment                            │   │
│   │                 iptables Mitigation Action                        │   │
│   └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: Environment Preparation and Shuffle SOAR Deployment

The first phase focuses on preparing the containerized security automation environment and launching the **Shuffle SOAR** platform required for the automated SOC workflow.

```bash
docker compose up -d
docker ps
```

The running containers are verified to ensure that the SOAR environment is operational before configuring and executing the security playbook.

<img width="1919" height="1015" alt="01_shuffle_dashboard png" src="https://github.com/user-attachments/assets/f6b80ea6-d988-4448-9590-dd0575dd50c8" />


---

## Phase 2: SOAR Workflow and Playbook Configuration

The second phase focuses on creating and configuring the automated **SOAR playbook**. The workflow connects the threat intelligence enrichment, analysis, notification, and containment stages into a single automated security response pipeline.

```text
[ Security Indicator / IOC ]
             │
             ▼
[ Indicator Processing ]
             │
             ▼
[ Threat Intelligence Lookup ]
             │
             ▼
[ VirusTotal Analysis ]
             │
             ▼
[ Result Processing ]
             │
             ▼
[ SOC Alert Generation ]
             │
             ▼
[ Notification ]
             │
             ▼
[ Containment / Mitigation ]
```

The configured workflow nodes automate the individual stages of the incident-response process and pass the required information between each stage.

<img width="1867" height="1031" alt="02_soar_workflow_nodes png (2)" src="https://github.com/user-attachments/assets/5b9f3d67-dc88-430d-b32e-278546e6397c" />


---

## Phase 3: Threat Intelligence Enrichment and SOAR Execution

The third phase executes the configured SOAR workflow and performs automated threat intelligence analysis using **VirusTotal**.

The security indicator is submitted to the VirusTotal API, where the workflow retrieves reputation and threat intelligence information associated with the indicator.

The returned JSON response can contain:

* **Malicious detection results**
* **Suspicious classifications**
* **Security vendor analysis**
* **Reputation information**
* **Detection statistics**
* **Indicator metadata**

The SOAR workflow processes the returned JSON response and uses the resulting threat intelligence information for the subsequent SOC notification and response stages.

<img width="1855" height="984" alt="03_soar_execution_result png" src="https://github.com/user-attachments/assets/0c993f0f-fa4a-4abe-8809-d0321abd124b" />


---

## Phase 4: SOC Alert Generation and Notification

The fourth phase converts the threat intelligence results into a structured **SOC alert summary** and delivers the alert through the configured notification mechanism.

The generated SOC alert contains relevant information from the automated threat intelligence analysis, allowing security analysts to quickly understand the detected indicator and its associated threat information.

```text
Alert Type
Indicator
Threat Classification
Reputation
Detection Information
Risk Level
Recommended Action
Containment Status
```

The automated notification eliminates the requirement for a security analyst to manually monitor every individual stage of the investigation.

<img width="1853" height="1034" alt="04_soar_notification_alert png" src="https://github.com/user-attachments/assets/8ab3f221-e879-4ea5-8942-0c1fdac0722b" />


---

## Phase 5: Automated Containment and Mitigation Action

The final phase demonstrates the **active incident response capability** of the pipeline.

After the threat intelligence analysis identifies an indicator requiring containment, the workflow automatically executes a mitigation action.

The malicious IP indicator is passed to the containment stage, where an **iptables-based blocking action** can be performed to prevent further communication with the identified threat source.

```text
[ Malicious IP Indicator ]
             │
             ▼
[ Threat Intelligence Validation ]
             │
             ▼
[ Risk Assessment ]
             │
             ▼
[ Containment Decision ]
             │
             ▼
[ iptables Block Rule ]
             │
             ▼
[ Mitigation Completed ]
```

The workflow records the result of the containment action so that the SOC can verify the successful execution of the automated response.

<img width="1852" height="995" alt="05_containment_mitigation_action png" src="https://github.com/user-attachments/assets/d02e5fe6-af26-4ca5-8148-350baad6b130" />


---

## Technologies Used

| Technology       | Purpose                                                |
| :--------------- | :----------------------------------------------------- |
| **Shuffle SOAR** | Security orchestration and automated incident response |
| **VirusTotal**   | Threat intelligence and indicator reputation analysis  |
| **Docker**       | Containerized security environment                     |
| **Linux**        | Security automation and response environment           |
| **iptables**     | Automated network-level containment                    |
| **REST API**     | Threat intelligence communication                      |
| **JSON**         | Structured security data processing                    |

---

## Security Capabilities Demonstrated

* **Security Orchestration and Automation**
* **Threat Intelligence Enrichment**
* **Indicator of Compromise (IoC) Analysis**
* **VirusTotal API Integration**
* **Automated Incident Investigation**
* **SOC Alert Generation**
* **Automated Security Notification**
* **Active Incident Response**
* **iptables-Based Containment**
* **Linux Security Automation**
* **Playbook-Based Response**
* **JSON-Based Security Data Processing**

---

## Incident Response Lifecycle

| Phase       | Activity                       | Outcome                             |
| :---------- | :----------------------------- | :---------------------------------- |
| **Phase 1** | Environment Preparation        | Shuffle SOAR environment deployed   |
| **Phase 2** | SOAR Workflow Configuration    | Automated playbook configured       |
| **Phase 3** | Threat Intelligence Enrichment | Indicator analyzed using VirusTotal |
| **Phase 4** | SOC Notification               | Automated alert summary delivered   |
| **Phase 5** | Containment & Mitigation       | Malicious indicator blocked         |

---

## Project Objectives

* **Automate repetitive SOC investigation tasks**
* **Integrate external threat intelligence into an automated workflow**
* **Reduce manual threat enrichment and analysis**
* **Generate structured SOC alerts automatically**
* **Demonstrate practical SOAR capabilities**
* **Implement automated containment and mitigation**
* **Create a repeatable incident-response workflow**
* **Improve the speed and consistency of security response**

---

## Defensive Security Applications

* **Threat Intelligence Automation:** Automatically enrich suspicious indicators with external threat intelligence.

* **SOC Automation:** Reduce repetitive manual investigation and response tasks performed by security analysts.

* **Incident Response:** Connect detection, enrichment, analysis, notification, and mitigation into a single workflow.

* **Automated Containment:** Enable authorized response mechanisms to automatically block malicious indicators.

* **Security Visibility:** Provide structured threat intelligence and incident information to SOC analysts.

---

## Security Disclaimer

This project is intended for **educational, research, laboratory, and authorized security-testing purposes**.

Automated containment mechanisms such as `iptables` modifications should only be executed on systems where the operator has explicit authorization.

Production deployments should implement appropriate **access controls, allowlisting, approval mechanisms, logging, auditing, rollback procedures, and failure-handling mechanisms** before enabling automated response actions.

---

