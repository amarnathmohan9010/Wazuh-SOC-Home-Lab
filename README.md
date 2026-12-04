# 🔐 Wazuh SOC Analyst Home Lab

A hands-on cybersecurity home lab focused on Security Operations Center (SOC) operations, SIEM monitoring, Windows endpoint security, security event analysis and custom threat detection using **Wazuh SIEM**.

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

This lab simulates a basic security monitoring workflow using a Windows endpoint and a Wazuh server.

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
| Remote Administration | SSH |

## 🔍 Practical Work Completed

### 1. Wazuh Server and Endpoint Configuration

- Configured Wazuh Manager and Dashboard.
- Connected a Windows 10 endpoint using Wazuh Agent.
- Verified endpoint connectivity and agent status.
- Practised Linux server administration using SSH.
- Explored Wazuh manager and agent service management.

### 2. Windows Security Event Analysis

Investigated the following Windows Security Event IDs:

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4801 | Workstation Unlocked |

Generated controlled failed-login activity in the Windows lab environment and investigated the corresponding security events.

### 3. Windows Failed Login Investigation

Investigated Windows Security Event ID 4625.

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
| Failure Information | Unknown username or bad password |

**SOC Investigation Finding:**

The event represents a failed local interactive logon attempt using an unknown username.

The source address `::1` is the IPv6 loopback address. This was a controlled local lab test, not evidence of a remote attacker.

### 4. Wazuh Event Monitoring

- Explored Wazuh security event data.
- Investigated Windows authentication events in the Wazuh Alerts index.
- Analysed agent information and Windows event fields.
- Examined event timestamps, usernames, logon types and failure information.
- Learned the difference between collected events, archived events and generated alerts.

### 5. Custom Wazuh Detection Rules

- Explored built-in Windows security detection rules.
- Studied Wazuh rule hierarchy and severity levels.
- Created and tested a custom repeated failed-login detection rule.
- Investigated alert generation and configuration troubleshooting.

**Custom Detection Rule Example:**

```xml
<rule id="100100" level="12" frequency="6" timeframe="120">
  <if_matched_sid>60122</if_matched_sid>
  <same_field>win.eventdata.targetUserName</same_field>
  <description>High severity: Repeated Windows failed login attempts for the same user.</description>
  <group>authentication_failed,windows,brute_force,</group>
</rule>
```

**Rule explanation:**

| Parameter | Description |
|---|---|
| Rule ID | 100100 – Custom rule |
| Level | 12 – Alert severity |
| Frequency | 6 matching events |
| Timeframe | 120 seconds |
| Parent Rule | 60122 – Windows failed login |
| Same Field | Target username |

The rule is designed to identify repeated failed-login events for the same target username within the configured time window.

### 6. Wazuh Threat Hunting Dashboard

Explored the Wazuh Threat Hunting dashboard and investigated authentication-related security activity.

One captured dashboard showed:

| Dashboard Metric | Observed Value |
|---|---:|
| Total Events | 1,127 |
| Level 12 or Above Alerts | 57 |
| Authentication Failures | 32 |
| Authentication Success | 2 |

These values represent the captured dashboard view, not lifetime totals.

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

![Windows Event 4625](screenshots/02-windows-event-4625.png.png)

Windows Event Viewer showing a failed login attempt and its authentication failure information.

### 2. Wazuh Archives – Event Evidence

![Wazuh Archives Event](screenshots/03-wazuh-archives-event.png.png)

Wazuh event investigation evidence from the Windows endpoint.

### 3. Additional Wazuh Event Evidence

![Additional Wazuh Archives](screenshots/05-wazuh-archives-event.png.png)

Additional captured Wazuh event information.

### 4. Wazuh Event Investigation

![Wazuh Event Investigation](screenshots/4-wazuh-archives-event.png.png)

Further investigation of Windows security event details.

### 5. Custom Brute-Force Alert Evidence

![Custom Brute Force Alert](screenshots/5-custom-brute-force-alert.png.png)

Captured Wazuh dashboard alert evidence during the authentication investigation.

### 6. Additional Custom Alert Evidence

![Additional Custom Alert](screenshots/6-custom-brute-force-alert.png.png)

Additional captured alert and threat hunting information.

### 7. Custom Failed-Login Detection Rule

![Custom Failed Login Rule](screenshots/7-custom-failed-login-rule.png)

Custom Wazuh XML rule configuration for repeated Windows failed-login detection.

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

- [ ] Capture connected Windows agent overview.
- [ ] Document actual `archives.json` event evidence.
- [ ] Verify custom rule ID 100100 alert details.
- [ ] Complete Windows workstation unlock alert investigation.
- [ ] Integrate Sysmon for advanced endpoint monitoring.
- [ ] Monitor Windows process creation.
- [ ] Implement PowerShell activity monitoring.
- [ ] Configure File Integrity Monitoring (FIM).
- [ ] Detect suspicious network activity.
- [ ] Integrate Suricata IDS.
- [ ] Explore threat intelligence integration.
- [ ] Practise incident investigation and response.
- [ ] Develop a complete SOC monitoring workflow.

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
    ├── 02-windows-event-4625.png.png
    ├── 03-wazuh-archives-event.png.png
    ├── 05-wazuh-archives-event.png.png
    ├── 4-wazuh-archives-event.png.png
    ├── 5-custom-brute-force-alert.png.png
    ├── 6-custom-brute-force-alert.png.png
    └── 7-custom-failed-login-rule.png
```

## ⚠️ Disclaimer

This project is developed in a personal virtual lab for educational and cybersecurity skill-development purposes. All security testing is performed on systems under my control or with appropriate permission.

## 👨‍💻 About This Project

This is an ongoing practical learning project as I work towards a career in **Cybersecurity and Security Operations (SOC Analyst)**.

I will continue documenting new security tools, detection scenarios, threat investigations and incident response exercises.

**Learning by building. Practising by investigating. Improving every day.**
