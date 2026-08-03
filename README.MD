[8/3/2026 4:09 PM] Mahdi: # Windows Sysmon Endpoint Monitoring Enterprise Lab

<p align="center">

![Windows](https://img.shields.io/badge/Windows-11-0078D6?style=for-the-badge&logo=windows)

![Sysmon](https://img.shields.io/badge/Sysmon-v15.21-success?style=for-the-badge)

![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-red?style=for-the-badge)

![SOC Lab](https://img.shields.io/badge/SOC-Endpoint_Monitoring-darkred?style=for-the-badge)

</p>

---

## Business Scenario

Modern organizations require detailed endpoint visibility to detect suspicious activities occurring on Windows workstations.

To simulate a real SOC environment, Microsoft Sysmon was deployed using the Olaf Hartong configuration. This lab demonstrates how endpoint telemetry can be collected, analyzed, and mapped to the MITRE ATT&CK Framework for threat detection and security investigations.

---

# Project Overview

This repository documents the deployment and configuration of Microsoft Sysmon on Windows 11.

The primary objective is to understand how Sysmon enhances Windows logging and how SOC Analysts use endpoint telemetry to investigate suspicious activities, detect persistence techniques, and map attacker behavior using MITRE ATT&CK.

---

# Objectives

- Deploy Microsoft Sysmon
- Configure Olaf Hartong Sysmon Rules
- Monitor Windows Endpoint Activities
- Analyze Process Creation Events
- Analyze Network Connections
- Analyze File Creation Events
- Analyze Registry Modifications
- Analyze DNS Queries
- Map Events to MITRE ATT&CK
- Perform Basic Detection Scenarios

---

# Lab Environment

| Component | Configuration |
|------------|---------------|
| Hypervisor | VMware Workstation Pro |
| Operating System | Windows 11 Pro |
| Sysmon Version | v15.21 |
| Configuration | Olaf Hartong Sysmon Configuration |
| Log Viewer | Windows Event Viewer |

---

# Lab Architecture

> Windows Endpoint Monitoring Workflow
```text
+----------------------+
|  Windows 11 Endpoint |
+----------+-----------+
           |
           | System Activity
           |
           v
+----------------------+
|       Sysmon         |
|  Endpoint Telemetry  |
+----------+-----------+
           |
           | Windows Events
           |
           v
+----------------------+
| Windows Event Viewer |
+----------+-----------+
           |
           | Event Analysis
           |
           v
+----------------------+
|     SOC Analyst      |
+----------+-----------+
           |
           | MITRE Mapping
           |
           v
+----------------------+
| Threat Detection     |
+----------------------+
```
---

# Project Scope

The following components have been implemented in this lab:

- Sysmon Deployment
- Sysmon Configuration
- Process Monitoring
- Network Connection Monitoring
- File Creation Monitoring
- Registry Monitoring
- DNS Monitoring
- MITRE ATT&CK Mapping
- Detection Scenarios

---

# Security Relevance

Sysmon provides enhanced endpoint visibility by recording detailed Windows activities that are not available through default Windows logging.

SOC Analysts rely on Sysmon to investigate suspicious processes, persistence mechanisms, network communications, DNS activity, and endpoint behavior during incident investigations.

---

# Technical Skills Demonstrated

- Sysmon Deployment
- Sysmon Configuration
- Windows Endpoint Monitoring
- Windows Event Analysis
- Process Monitoring
- Network Monitoring
- File Monitoring
- Registry Monitoring
- DNS Monitoring
- MITRE ATT&CK Mapping
- Threat Detection Fundamentals

---

# Project Gallery


## Process Creation (Event ID 1)

![Event ID 1](images/lab-powershell-process.png)

---

## Network Connection (Event ID 3)

![Event ID 3](images/lab-dns-query-networkConnection.png)

---

## File Creation (Event ID 11)

![Event ID 11](images/lab-file-create.png)

---

## Registry Modification (Event ID 13)

![Event ID 13](images/event-id-13-registry.png)

---

## DNS Query (Event ID 22)

![Event ID 22](images/lab-dns-query1.png)

---

## MITRE ATT&CK Mapping

![MITRE Mapping](images/mitre-mapping-table.png)

---

# Detection Scenarios
[8/3/2026 4:09 PM] Mahdi: The following attack-oriented scenarios were demonstrated during this lab:

- PowerShell Execution Detection
- Network Connection Monitoring
- DNS Query Investigation
- File Creation Monitoring
- Registry Persistence Detection
- MITRE ATT&CK Technique Mapping

---

# MITRE ATT&CK Mapping

| Sysmon Event | MITRE ATT&CK |
|--------------|--------------|
| Event ID 1 | T1059 – Command and Scripting Interpreter |
| Event ID 3 | T1071 – Application Layer Protocol |
| Event ID 11 | T1105 – Ingress Tool Transfer* |
| Event ID 13 | T1547 – Boot or Logon Autostart Execution |
| Event ID 22 | T1071.004 – DNS |

> Note: The mappings above represent the attack scenarios demonstrated in this lab. In real-world investigations, MITRE ATT&CK techniques depend on the context of the activity rather than the Sysmon Event ID alone.

---

# Enterprise Design Highlights

- Enhanced Windows Logging
- Endpoint Telemetry Collection
- Process Visibility
- Network Activity Monitoring
- Registry Persistence Detection
- DNS Monitoring
- MITRE ATT&CK Mapping
- SOC-oriented Detection Workflow

---

# Lessons Learned

During this project I gained practical experience with:

- Deploying Microsoft Sysmon
- Configuring Endpoint Telemetry
- Windows Event Analysis
- Process Investigation
- Network Activity Monitoring
- Registry Analysis
- DNS Monitoring
- MITRE ATT&CK Mapping
- Detection Workflow

---

# Future Work

The infrastructure created in this repository will be extended with:

- Windows Event Forwarding (WEF)
- Splunk Enterprise
- SIEM Log Analysis
- Threat Hunting
- Detection Engineering
- Incident Response

---

# Repository Status

| Module | Status |
|----------|--------|
| Sysmon Deployment | ✅ |
| Sysmon Configuration | ✅ |
| Event ID 1 | ✅ |
| Event ID 3 | ✅ |
| Event ID 11 | ✅ |
| Event ID 13 | ✅ |
| Event ID 22 | ✅ |
| Detection Lab | ✅ |
| MITRE ATT&CK Mapping | ✅ |
| Splunk Enterprise | ⏳ |

---

# Author

Mohammad Khazaee

Cybersecurity Portfolio