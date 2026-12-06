# Microsoft Sentinel – SIEM & Threat Detection Project

## Project Overview

This project demonstrates the implementation and use of **Microsoft Sentinel**, a cloud-native Security Information and Event Management (SIEM) and Security Orchestration, Automation, and Response (SOAR) platform.

The objective was to build practical SOC skills by configuring centralized security monitoring, analyzing security events using Kusto Query Language (KQL), developing detection rules, and investigating potential security incidents.

## Objectives

- Configure Microsoft Sentinel for centralized security monitoring.
- Connect log sources and collect security events.
- Develop KQL queries for threat detection and investigation.
- Create and test analytics rules for common attack scenarios.
- Map detected attack techniques to the MITRE ATT&CK framework.
- Investigate security alerts and incidents from a SOC analyst perspective.

## Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Sentinel | SIEM and security monitoring |
| Azure Log Analytics Workspace | Log collection and analysis |
| Kusto Query Language (KQL) | Security event investigation and threat hunting |
| MITRE ATT&CK | Attack technique classification |
| Microsoft Azure | Cloud infrastructure |
| Analytics Rules | Automated threat detection |

## Hands-on Activities

### 1. Microsoft Sentinel Configuration
- Created and configured an Azure Log Analytics workspace.
- Enabled Microsoft Sentinel on the workspace.
- Connected available log sources for centralized monitoring.
- Verified log ingestion and explored security data.

### 2. KQL-Based Threat Hunting
- Developed and executed KQL queries to investigate security events.
- Analyzed authentication activities and suspicious event patterns.
- Identified potential indicators of malicious behavior.
- Practiced filtering, summarizing, and correlating security logs.

### 3. Detection Engineering

Created and tested analytics rules for the following security scenarios:

- **Brute-Force Attacks:** Identifying repeated failed authentication attempts.
- **Malware Detection:** Investigating suspicious file and process activity.
- **Port Scanning:** Identifying unusual network connection patterns.
- **Phishing Scenarios:** Investigating suspicious email and related security events.

### 4. MITRE ATT&CK Mapping
Mapped detected attack behaviors to relevant MITRE ATT&CK tactics and techniques to understand attacker objectives and improve detection coverage.

### 5. Incident Investigation
- Reviewed generated alerts and incidents in Microsoft Sentinel.
- Examined event details and supporting evidence.
- Investigated suspicious activities using KQL.
- Practiced assessing alert severity and documenting investigation findings.

## Project Workflow

Log Sources → Log Analytics Workspace → Microsoft Sentinel → KQL Queries → Analytics Rules → Security Alerts → Incident Investigation → MIT
