
# SPL-SOC-001: SSH Brute-Force Investigation

## Incident Overview

This investigation was conducted using Splunk Enterprise and the Splunk tutorial dataset to identify suspicious SSH authentication activity.

Repeated failed login attempts from a single source IP across multiple servers and usernames indicated suspected automated credential guessing.

## Incident Details

| Parameter | Details |
|---|---|
| Incident ID | SPL-SOC-001 |
| Investigation Date | 29 December 2026 |
| Tool | Splunk Enterprise |
| Environment | Simulated SOC Lab |
| Source IP | 194.8.74.23 |
| Attack Type | Suspected SSH Brute Force |
| MITRE ATT&CK | T1110 - Brute Force |
| Severity | Medium (Preliminary) |
| Classification | Likely True Positive |
| Status | Investigation Completed |

## Key Findings

- 132 failed SSH authentication events.
- 74 distinct targeted usernames.
- Four targeted server log sources.
- Repeated authentication attempts within the same second.
- Peak activity of 46 failed attempts within one minute.
- Zero successful authentication events observed from the source IP in the available logs.

## Targeted Servers

| Server Log Source | Failed Attempts |
|---|---:|
| www1 | 62 |
| mailsv | 45 |
| www3 | 19 |
| www2 | 6 |
| Total | 132 |

## Attack Timeline

| Date | Failed Attempts |
|---|---:|
| 10 February 2018 | 6 |
| 11 February 2018 | 46 |
| 12 February 2018 | 15 |
| 13 February 2018 | 27 |
| 14 February 2018 | 0 |
| 15 February 2018 | 13 |
| 16 February 2018 | 7 |
| 17 February 2018 | 18 |

## Investigation Methodology

### Step 1: Identify Failed Authentication

    index=main sourcetype="www1/secure" "Failed password" "194.8.74.23"

Result: 132 matching events.

### Step 2: Check Successful Authentication

    index=main sourcetype="www1/secure" "Accepted" "194.8.74.23"

Result: Zero matching events.

### Step 3: Identify Targeted Servers

    index=main sourcetype="www1/secure" "Failed password" "194.8.74.23"
    | stats count by source
    | sort - count

Result: Four distinct server log sources.

### Step 4: Analyze Targeted Usernames

    index=main sourcetype="www1/secure" "Failed password" "194.8.74.23"
    | rex "Failed password for (?:invalid user )?(?<username>\S+)"
    | stats count by username
    | sort - count

Result: 74 distinct usernames, including root, admin, apache and system accounts.

### Step 5: Analyze Attack Frequency

    index=main sourcetype="www1/secure" "Failed password" "194.8.74.23"
    | bin _time span=1m
    | stats count by _time
    | sort _time

Result: Repeated bursts of failed authentication, suggesting automated activity.

## Threat Intelligence

| Platform | Reported Result |
|---|---|
| VirusTotal | Zero vendor detections |
| AbuseIPDB | 0% abuse confidence |

The reputation checks did not flag the IP address. However, clean IP reputation does not invalidate suspicious authentication behaviour.

## Recommended Response

In an equivalent production environment:

- Escalate suspicious authentication activity according to SOC procedures.
- Review related successful authentication events.
- Verify whether the activity was authorized.
- Review firewall and IDS/IPS logs.
- Consider authorized IP restrictions and authentication rate limiting.
- Monitor for recurring suspicious activity.

No production containment actions were performed during this simulated investigation.

## Conclusion

The repeated SSH authentication failures across multiple servers and usernames are consistent with automated credential guessing.

No successful authentication from the investigated source IP was observed in the available logs. Account compromise was therefore not confirmed.

## Skills Demonstrated

- Splunk Search Processing Language (SPL)
- Linux authentication log analysis
- SSH brute-force detection
- Regular expression field extraction
- Timeline analysis
- Threat intelligence enrichment
- MITRE ATT&CK mapping
- SOC incident documentation

## Investigation Evidence

- [Complete Incident Report](SPL-SOC-001_Incident_Investigation_Report.pdf)

## Investigation Report

[View Complete Incident Investigation Report](SPL-SOC-001_Incident_Investigation_Report.pdf)

The report includes:

- Incident overview
- SPL queries and results
- Investigation screenshots
- Targeted servers and usernames
- Attack timeline and visualization
- Threat intelligence findings
- Incident classification and severity
- Recommended response actions
- Investigation conclusion

## Disclaimer

This investigation was performed using the Splunk tutorial dataset in a controlled learning environment. It does not represent a confirmed real-world security breach.
