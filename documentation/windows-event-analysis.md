
# Windows Security Event Analysis with Wazuh

## 1. Overview

This practical exercise investigates Windows Security Events collected from a Windows 10 endpoint using the Wazuh Agent.

The objective is to understand Windows authentication events and how a SIEM platform can collect and analyse them.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| SIEM | Wazuh |
| Manager OS | Amazon Linux 2023 |
| Endpoint OS | Windows 10 Home |
| Agent name | win-07 |
| Agent ID | 002 |
| Log source | Windows Security Event Log |

## 3. Windows Security Event IDs

### Event ID 4624 – Successful Logon

Indicates that a user successfully logged on to Windows.

SOC analysts use this event to investigate authentication activity and identify unusual login patterns.

### Event ID 4625 – Failed Logon

Indicates that a logon attempt failed.

SOC analysts investigate repeated failures, unknown usernames, suspicious source addresses and unusual authentication patterns.

A controlled failed-login test was performed in this lab to generate Event ID 4625.

### Event ID 4801 – Workstation Unlocked

Indicates that a workstation was unlocked.

This event was generated during a manual lab test. A custom Wazuh rule was created, but successful alert generation has not yet been confirmed.

## 4. Wazuh Event Collection

The Windows endpoint was configured to send Security event-channel logs to Wazuh.

Configuration example:

```xml
<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Wazuh archive logs were inspected to verify that Windows events were reaching the manager.

Archive file:

```text
/var/ossec/logs/archives/archives.json
```

## 5. Investigating Failed Logons

The following command was used on the Wazuh server to search collected Event ID 4625 records:

```bash
sudo grep '"eventID":"4625"' /var/ossec/logs/archives/archives.json | tail -5
```

This helped verify that Windows failed-login events were being collected.

## 6. Custom Detection Rule

A custom rule was tested to identify repeated failed login attempts for the same target username.

```xml
<rule id="100100" level="12" frequency="6" timeframe="120">
  <if_matched_sid>60122</if_matched_sid>
  <same_field>win.eventdata.targetUserName</same_field>
  <description>High severity: Repeated Windows failed login attempts for the same user.</description>
  <group>authentication_failed,windows,brute_force,</group>
</rule>
```

The rule uses:

- Rule ID 100100: Custom rule identifier.
- Level 12: Alert severity level.
- Frequency 6: Matching events threshold.
- Timeframe 120: Time window in seconds.
- Parent rule 60122: Built-in failed-login detection rule.
- Same field: Groups matching attempts by target username.

The custom rule was tested in the lab and generated a Level 12 alert.

## 7. Archives vs Alerts

**Archives:** Store collected events.

**Alerts:** Store events that match alert-producing detection rules.

An event appearing in the archives does not automatically mean that an alert will be generated.

## 8. Practical Learning Outcomes

- Investigated Windows authentication events.
- Generated controlled failed-login activity.
- Verified event collection through Wazuh archives.
- Explored built-in Wazuh Windows security rules.
- Created and tested a custom repeated failed-login detection rule.
- Learned the difference between event collection and alert generation.

## 9. Pending Investigation

- Confirm successful Windows workstation unlock alert generation.
- Expand endpoint monitoring with Sysmon.
- Investigate process creation and PowerShell activity.

## 10. Conclusion

This exercise provided practical experience in Windows Security Event analysis, Wazuh event collection and custom authentication detection. It forms part of an ongoing SOC Analyst home lab project.
