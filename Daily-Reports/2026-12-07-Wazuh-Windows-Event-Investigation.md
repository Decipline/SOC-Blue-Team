# Daily SOC Analyst Practical Report

**Date:** 7 December 2026  
**Project:** Home SOC Lab – Security Monitoring and Investigation  
**SIEM Platform:** Wazuh 4.14  
**Server OS:** Ubuntu Server 24.04.5 LTS  
**Windows Agent:** SOC_AGENT  
**Wazuh Manager:** soc-server

## 1. Objective

To perform endpoint security monitoring and investigation using Wazuh SIEM and Windows Event Viewer. The main objective was to identify Windows authentication failures, inspect security logs, analyze generated alerts, understand MITRE ATT&CK mappings, and investigate Wazuh rule hierarchy.

## 2. Tasks Performed

### 2.1 Wazuh-Based Security Inspection and Monitoring

- Accessed the Wazuh Dashboard.
- Navigated to Threat Hunting → Events.
- Monitored incoming security events from the Windows endpoint.
- Used DQL to filter events using Rule ID 60122.
- Identified three Windows failed-login alerts.
- Verified the Windows agent SOC_AGENT was forwarding security events to the Wazuh manager.
- Inspected alert timestamps, agent details, rule descriptions, severity levels, and rule IDs.
- Investigated the relationship between Windows endpoint events and Wazuh-generated alerts.

### 2.2 Windows Event Viewer-Based Inspection

- Used Windows Event Viewer to inspect Windows security logs.
- Explored Windows Logs → Security.
- Investigated authentication-related security events.
- Studied Event ID 4625, which represents a failed logon attempt.
- Understood how Windows records authentication failures and how these events can be collected by the Wazuh agent.
- Examined the relationship between Windows-generated security events and their corresponding Wazuh alerts.

### 2.3 Wazuh Alert Investigation

Investigated the following security alert:

| Field | Value |
|---|---|
| Agent | SOC_AGENT |
| Rule ID | 60122 |
| Rule Level | 5 |
| Windows Event ID | 4625 |
| Description | Logon Failure – Unknown user or bad password |
| Rule File | 0580-win-security_rules.xml |
| Rule Group | authentication_failed |
| MITRE Technique Displayed | Account Access Removal |
| MITRE Tactic Displayed | Impact |

### 2.4 MITRE ATT&CK Investigation

- Located MITRE ATT&CK information in the Wazuh rule details.
- Identified the displayed tactic as Impact.
- Investigated the parent rule's MITRE technique mapping.
- Identified T1078 (Valid Accounts) in rule 60105.
- Studied T1110 (Brute Force) as a possible classification for repeated authentication failures.
- Learned that a single failed login does not establish brute-force activity.

### 2.5 Wazuh Rule Hierarchy Investigation

Inspected the following Wazuh rule file:

`/var/ossec/ruleset/rules/0580-win-security_rules.xml`

Used Linux terminal commands to locate and inspect rule definitions.

Example:

```bash
sudo grep -n -A 20 -B 5 '60105' /var/ossec/ruleset/rules/0580-win-security_rules.xml
```

Identified the following rule relationships:

| Rule ID | Description | Parent Rule |
|---|---|---|
| 60001 | Windows base rule | — |
| 60104 | Windows audit failure event | 60001 |
| 60105 | Windows Logon Failure | 60104 |
| 60107 | Failed privileged operation | 60104 |
| 60122 | Unknown user or bad password | 60105 |

Also examined the `<if_sid>` directive to understand parent-child rule relationships and MITRE mapping inheritance.

## 3. Key Learning Outcomes

1. Learned endpoint security monitoring using Wazuh SIEM.
2. Practiced filtering and investigating security events using DQL.
3. Understood Windows Event ID 4625 and authentication failure logs.
4. Learned to inspect Windows Security logs through Event Viewer.
5. Understood how Windows security events are forwarded to Wazuh.
6. Practiced identifying alert severity, descriptions, timestamps, and rule IDs.
7. Learned Wazuh XML rule inspection and parent-child rule relationships.
8. Improved understanding of MITRE ATT&CK tactics and techniques.
9. Developed practical SOC L1 investigation and log-analysis skills.

## 4. Conclusion

Today's practical session focused on endpoint security monitoring and authentication event investigation using Wazuh SIEM and Windows Event Viewer.

Successfully identified Windows failed-login events, monitored their transmission to the Wazuh manager, investigated corresponding security alerts, and examined Wazuh rule definitions and their parent-child relationships.

The session provided practical experience in Windows security log analysis, SIEM monitoring, MITRE ATT&CK mapping, and basic SOC L1 alert investigation.
