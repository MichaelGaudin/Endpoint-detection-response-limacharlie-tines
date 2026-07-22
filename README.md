# Endpoint-detection-response-limacharlie-tines
Enterprise endpoint detection and response (EDR) project using LimaCharlie and Tines to detect malicious activity, enrich alerts, automate notifications, and isolate compromised endpoints.

# Endpoint Detection & Response with LimaCharlie & Tines

## Overview

This project demonstrates an automated Endpoint Detection and Response (EDR) workflow using LimaCharlie and Tines. The solution detects malicious activity, enriches alerts with relevant endpoint information, notifies the security team, and supports rapid response by isolating compromised systems.

The lab simulates how a Security Operations Center (SOC) can automate repetitive incident response tasks while maintaining analyst visibility into endpoint activity.

---

## Business Scenario

An organization wants to reduce response times when malware is detected on employee workstations.

As the Security Analyst, responsibilities include:

- Monitoring endpoint activity
- Detecting malicious processes
- Enriching alerts
- Sending notifications
- Supporting endpoint isolation
- Documenting security incidents

---

## Objectives

✔ Deploy LimaCharlie

✔ Register Endpoint Sensor

✔ Create Detection Rules

✔ Detect Malicious Activity

✔ Configure Tines Workflow

✔ Enrich Alerts

✔ Send Email Notifications

✔ Send Slack Notifications

✔ Support Endpoint Isolation

✔ Validate End-to-End Workflow

---

## Lab Environment

| Component | Technology |
|-----------|------------|
| Endpoint Detection | LimaCharlie |
| Security Automation | Tines |
| Endpoint | Windows 11 |
| Notifications | Slack |
| Notifications | Email |

---

## Architecture

```
Windows Endpoint
        │
        ▼
LimaCharlie Sensor
        │
        ▼
Detection Rule Triggered
        │
        ▼
Tines Workflow
        │
        ├────────► Slack Notification
        │
        ├────────► Email Notification
        │
        ▼
Endpoint Isolation Decision
```
## Automated Response Workflow

```text
Malicious Process Detected
        │
        ▼
LimaCharlie Detection Rule
        │
        ▼
Trigger Tines Story
        │
        ├────────► Gather Alert Details
        ├────────► Send Slack Notification
        ├────────► Send Email Notification
        └────────► Present Endpoint Isolation Option
---

## Alert Information Captured

The automated workflow captured key incident details including:

- Detection Time
- Computer Name
- Source IP Address
- Process Name
- Command Line
- File Path
- Sensor ID
- Detection Link

These details provide analysts with the context needed to quickly investigate and respond to endpoint threats.

---

## Skills Demonstrated

- Endpoint Detection & Response (EDR)
- Security Automation (SOAR)
- Incident Response
- Threat Detection
- LimaCharlie
- Tines
- Alert Enrichment
- Endpoint Isolation
- Security Workflow Automation
- Technical Documentation

---

## Business Impact

This project demonstrates how automated detection and response workflows can reduce incident response time, improve analyst efficiency, and provide consistent handling of endpoint security events.

Rather than relying on manual investigation alone, the workflow enriches alerts with valuable context and supports rapid containment decisions.

---

## Lessons Learned

This project strengthened my understanding of endpoint detection, security automation, workflow orchestration, and the value of integrating EDR and SOAR technologies to improve incident response processes.

---

## Future Improvements

- Microsoft Defender for Endpoint Integration
- Microsoft Sentinel Integration
- MITRE ATT&CK Mapping
- Additional Detection Rules
- Automated Case Creation
- PowerShell-Based Response Actions
