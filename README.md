# 🔐 Wazuh SOC Analyst Home Lab

A hands-on cybersecurity home lab focused on Security Operations Center (SOC) operations, SIEM monitoring, Windows endpoint security, security event analysis and custom threat detection using **Wazuh**.

**Project Status:** 🟡 In Progress

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Windows](https://img.shields.io/badge/Endpoint-Windows%2010-blue)
![Amazon Linux](https://img.shields.io/badge/Server-Amazon%20Linux%202023-orange)
![VirtualBox](https://img.shields.io/badge/Virtualization-VirtualBox-blue)
![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-red)
![Status](https://img.shields.io/badge/Project-In%20Progress-yellow)

---

## 🎯 Project Objective

The objective of this project is to build a practical SOC monitoring environment to understand how security events are collected, monitored, analysed and detected using a Security Information and Event Management (SIEM) platform.

The lab simulates an endpoint security monitoring workflow using a Windows 10 endpoint and a Wazuh server.

## 🏗️ Lab Architecture

The following diagram illustrates the lab environment and security event monitoring workflow.

![Wazuh SOC Lab Architecture](architecture/lab-architecture.png)

## 💻 Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| SIEM Platform | Wazuh |
| Server Operating System | Amazon Linux 2023 |
| Endpoint Operating System | Windows 10 Home |
| Wazuh Agent Version | 4.13.1 |
| Agent Name | win-07 |
| Agent ID | 002 |
| Agent Communication | TCP 1514 |

## 🔍 Practical Work Completed

### 1. Wazuh Server and Endpoint Configuration

- Configured Wazuh Manager and Dashboard.
- Connected a Windows 10 endpoint using Wazuh Agent.
- Verified endpoint connectivity and agent status.
- Practised Linux server administration using SSH.
- Explored Wazuh agent and manager service management.

### 2. Windows Security Event Analysis

Investigated the following Windows Security Event IDs:

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4801 | Workstation Unlocked |

Generated controlled failed-login activity in the Windows lab environment and investigated the corresponding security events.

### 3. Failed Login Investigation

Investigated Windows Event ID 4625.

**Observed event details:**

| Field | Observed Value |
|---|---|
| Event ID | 4625 |
| Agent | win-07 |
| Agent ID | 002 |
| Target Username | InvalidSOCUser |
| Logon Type | 2 – Interactive |
| Source Address | ::1 |
| Status | 0xC000006D |
| SubStatus | 0xC0000064 |
| Failure Reason | Unknown username or bad password |

**Investigation finding:**

The event represents a failed local interactive logon attempt using an unknown username. The source address `::1` is the IPv6 loopback address, indicating a local test rather than evidence of a remote attack.

### 4. Wazuh Event Monitoring

- Explored Wazuh security event data.
- Investigated Windows authentication events in the Wazuh Alerts index.
- Analysed agent information and Windows event fields.
- Explored event timestamps, usernames, logon types and failure information.
- Learned the difference between collected events, archived events and generated alerts.

### 5. Custom Detection Rules

- Explored built-in Windows security detection rules.
- Studied Wazuh rule hierarchy and severity levels.
- Created and tested a custom repeated failed-login detection rule.
- Investigated alert generation and configuration troubleshooting.

Example custom detection rule:

```xml
<rule id="100100" level="12" frequency="6" timeframe="120">
  <if_matched_sid>60122</if_matched_sid>
  <same_field>win.eventdata.targetUserName</same_field>
  <description>High severity: Repeated Windows failed login attempts for the same user.</description>
  <group>authentication_failed,windows,brute_force,</group>
</rule>
```

This rule was tested in the lab. It is intended to identify repeated failed-login events for the same target username within the configured time window.

### 6. Wazuh Threat Hunting Dashboard

Explored the Wazuh Threat Hunting dashboard and investigated authentication-related security activity.

One captured dashboard showed:

| Dashboard Metric | Observed Value |
|---|---:|
| Total Events | 1,127 |
| Level 12 or Above Alerts | 57 |
| Authentication Failures | 32 |
| Authentication Success | 2 |

These are dashboard values from the captured lab session, not overall lifetime totals.

### 7. Troubleshooting and Administration

Practised:

- Linux service management.
- Windows service monitoring.
- SSH remote administration.
- TCP connectivity testing.
- XML configuration validation.
- Wazuh log analysis.
- Security event troubleshooting.

---

## 📸 Practical Lab Screenshots

### 1. Windows Security Event ID 4625

![Windows Failed Login Event](https://github.com/amarnathmohan9010/Wazuh-SOC-Home-Lab/blob/main/screenshots/02-windows-event-4625.png.png?raw=true)


Windows Event Viewer showing a failed logon attempt for `InvalidSOCUser`, including failure information and logon type.

### 2. Wazuh Failed Login Event Details

![Wazuh Failed Login Event Details](screenshots/03-wazuh-failed-login-event-details.png)

Wazuh event details showing the Windows endpoint, target username, authentication information and Event ID 4625.

### 3. Additional Wazuh Event Evidence

![Wazuh Event Evidence](screenshots/04-wazuh-event-evidence.png)

Additional captured Wazuh event details from the investigation.

### 4. Wazuh Threat Hunting Dashboard

![Wazuh Threat Hunting Dashboard](screenshots/05-wazuh-threat-hunting-dashboard.png)

Threat Hunting dashboard showing total events, high-level alerts and authentication activity.

### 5. Additional Wazuh Alert Investigation

![Wazuh Alert Investigation](screenshots/06-wazuh-alert-investigation.png)

Additional alert investigation evidence from the Windows endpoint.

---

## 🧠 Key Learning Outcomes

- Understanding SIEM architecture and monitoring workflows.
- Analysing Windows Security Event Logs.
- Investigating failed authentication attempts.
- Understanding Windows logon types and failure codes.
- Collecting and investigating endpoint security events.
- Understanding Wazuh archives and alerts.
- Exploring built-in Wazuh detection rules.
- Creating and testing custom Wazuh rules.
- Analysing authentication-related dashboard metrics.
- Practising Linux administration and troubleshooting.

## 🚀 Future Improvements

- [ ] Capture and document the connected Windows agent overview.
- [ ] Capture actual `archives.json` event evidence.
- [ ] Add a screenshot of custom rule ID 100100.
- [ ] Capture the specific custom rule alert details.
- [ ] Confirm Windows workstation unlock alert generation.
- [ ] Integrate Sysmon for advanced endpoint monitoring.
- [ ] Monitor Windows process creation.
- [ ] Implement PowerShell activity monitoring.
- [ ] Configure File Integrity Monitoring (FIM).
- [ ] Detect suspicious network activity.
- [ ] Integrate Suricata IDS.
- [ ] Explore threat intelligence integration.
- [ ] Practise incident investigation and response.

## 📁 Repository Structure

```text
Wazuh-SOC-Home-Lab/
│
├── README.md
│
├── architecture/
│   ├── README.md
│   └── lab-architecture.png
│
├── documentation/
│   ├── README.md
│   └── windows-event-analysis.md
│
├── rules/
│   ├── README.md
│   └── local_rules.xml
│
└── screenshots/
    ├── 01-wazuh-connected-agent.png
    ├── 02-windows-event-4625.png
    ├── 03-wazuh-failed-login-event-details.png
    ├── 04-wazuh-event-evidence.png
    ├── 05-wazuh-threat-hunting-dashboard.png
    └── 06-wazuh-alert-investigation.png
```

## ⚠️ Disclaimer

This project is developed in a personal virtual lab for educational and cybersecurity skill-development purposes. All security testing is performed on systems under my control or with appropriate permission.

## 👨‍💻 About This Project

This is an ongoing practical learning project as I work towards a career in **Cybersecurity and Security Operations (SOC Analyst)**.

I will continue documenting new security tools, detection scenarios, threat investigations and incident response exercises.

**Learning by building. Practising by investigating. Improving every day.**
