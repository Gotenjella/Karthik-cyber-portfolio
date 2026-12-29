
# Advanced File Integrity Monitoring System (AFMS)

**Status:** Under Development  
**Category:** Final-Year B.Tech Cybersecurity Project

## Overview

Advanced File Integrity Monitoring System (AFMS) is an endpoint security application designed to monitor files and directories in real time, detect unauthorized modifications, identify suspicious activities, and generate security alerts.

The system combines event-driven monitoring and adaptive polling with cryptographic hash verification to improve file monitoring efficiency and reduce unnecessary resource consumption.

## Problem Statement

Traditional file integrity monitoring systems may experience limitations such as:

- High resource consumption due to continuous polling.
- Missed file events during periods of high activity.
- Limited detection of ransomware-related file modifications.
- Lack of contextual threat severity classification.
- Insufficient visibility into unauthorized file access.

AFMS aims to address these limitations through a hybrid monitoring architecture and additional security mechanisms.

## Objectives

- Detect unauthorized file modifications in real time.
- Optimize system resource utilization.
- Recover missed file system events.
- Identify suspicious file modification patterns.
- Classify security events based on severity.
- Maintain security audit records.
- Provide timely security alerts to administrators.

## Core System Features

- Real-time event-driven file monitoring.
- Adaptive polling mechanism.
- SHA-256 file integrity verification.
- Event Loss Recovery Algorithm.
- Change Classification Algorithm.
- File Criticality Scoring Algorithm.
- Security monitoring dashboard.
- Real-time alerts.

## Proposed Security Enhancements

| Feature | Purpose |
|---|---|
| Ransomware Detection | Identify suspicious mass file modifications and extension changes |
| Email Alerting | Notify administrators about security events |
| Threat Severity Scoring | Prioritize suspicious activities |
| File Access Auditing | Track file access and available user activity information |
| Tamper-Resistant Audit Logs | Improve audit log integrity |
| Role-Based Monitoring Policies | Apply monitoring policies according to user roles |
| USB Device Monitoring | Monitor removable storage device activity |

## System Architecture

    File System
        |
        v
    Event-Driven Monitoring + Adaptive Polling
        |
        v
    File Integrity Verification (SHA-256)
        |
        v
    Event Recovery and Change Classification
        |
        v
    File Criticality and Threat Severity Scoring
        |
        v
    Security Dashboard + Audit Logs + Email Alerts

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Watchdog | Real-time file system monitoring |
| SHA-256 | File integrity verification |
| MySQL | Security event and metadata storage |
| SMTP | Email alert notifications |

## Deployment Design

AFMS is designed to operate primarily in an offline environment.

Core file monitoring, integrity verification, threat analysis, database storage, and dashboard functionality operate locally.

Internet connectivity is required for email alert delivery.

## Security Applications

- Endpoint security monitoring
- File integrity monitoring
- Ransomware activity detection
- Unauthorized file modification detection
- Insider threat monitoring
- Security incident investigation
- Audit logging and compliance monitoring

## Expected Outcomes

- Improved visibility into file system activities.
- Reduced risk of missed file modification events.
- Efficient monitoring through adaptive polling.
- Improved detection of suspicious file activity.
- Prioritized security alerts for administrators.

## Development Status

This project is currently under development as part of my final-year B.Tech Computer Science and Engineering (Cybersecurity) academic curriculum.

Source code, architecture documentation, implementation screenshots, and testing results will be updated as development progresses.

## Research Foundation

The project is based on the research paper:

"Hybrid Real-Time File Integrity Monitoring System (FIMS) Using Adaptive Polling"

AFMS extends the underlying hybrid monitoring approach with additional security monitoring and detection capabilities.

## Limitations

- Detection capabilities are subject to implementation and testing.
- File access attribution depends on operating system auditing capabilities.
- Email notifications require internet connectivity.
- The application is not intended to replace a complete enterprise EDR solution.

## Developer

Jella Karthik Markandeya

B.Tech Computer Science and Engineering (Cybersecurity)

Expected Graduation: May 2027

## Disclaimer

This project is developed for academic research, cybersecurity education, and authorized security monitoring.
