# SOC L1 Alert Reporting – Incident Documentation

## Project Overview

This document provides a structured format for reporting and documenting security alerts during SOC Level 1 operations.

**Role:** SOC L1 Analyst  
**Category:** Blue Team / Security Operations  
**Focus:** Security Alert Reporting and Incident Documentation

## 1. Incident Information

| Field | Description |
|---|---|
| Incident ID | SOC-2026-001 (Sample) |
| Alert Name | Suspicious Authentication Activity |
| Severity | Medium (Illustrative) |
| Status | Sample Investigation |
| Source | SIEM Alert |
| Affected Asset | LAB-WINDOWS-01 (Example) |

## 2. Executive Summary

This sample report illustrates how a SOC L1 analyst documents a security alert involving repeated authentication failures.

The scenario is illustrative and does not represent a verified security incident.

## 3. Initial Alert Details

The hypothetical alert indicates multiple failed authentication attempts associated with a user account.

Information to collect:

- Event timestamps
- Source IP address
- Target endpoint
- Username
- Authentication result
- Number of failed attempts
- Related security events

## 4. Investigation Process

1. Review the original SIEM alert.
2. Identify the affected endpoint.
3. Examine authentication logs.
4. Review the event timeline.
5. Check for successful authentication after failures.
6. Correlate related events.
7. Assess potential security impact.

## 5. Findings

**Investigation status:** Illustrative scenario only.

Actual findings must be recorded after examining the relevant security logs.

## 6. Recommended Actions

Depending on verified evidence:

- Continue monitoring the affected account.
- Verify suspicious authentication activity.
- Escalate potentially compromised accounts.
- Recommend password reset when justified.
- Preserve relevant logs for further investigation.

## 7. Escalation Details

Escalate to SOC L2 or the incident response team when the investigation identifies credible evidence of compromise or requires additional privileges and expertise.

## 8. Conclusion

A structured SOC report helps security teams communicate findings, maintain incident records, and support effective incident response.

---

**SOC Workflow:** Detect → Analyze → Investigate → Document → Escalate
