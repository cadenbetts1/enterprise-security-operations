# Enterprise Security Operations

## Project Overview

Designed and deployed an enterprise Security Operations Center
(SOC) home lab using Splunk Enterprise to demonstrate centralized
security monitoring, SIEM administration, authentication analysis,
automated threat detection, and security event investigation.

## Technologies Used

- Splunk Enterprise
- Splunk Universal Forwarder
- IBM QRadar (prior SIEM experience)
- Windows Server 2025
- Windows 11
- Ubuntu Linux
- VMware Workstation
- Active Directory
- Windows PowerShell
- Splunk Search Processing Language (SPL)

## Lab Architecture

| System | Role | IP Address |
|---|---|---|
| DC01 | Active Directory Domain Controller | 192.168.50.10 |
| Windows11VM | Enterprise Workstation | 192.168.50.20 |
| SOC01-Splunk | Centralized SIEM Server | 192.168.50.30 |

The environment operates on an isolated virtual network.
Windows systems forward event logs to Splunk Enterprise
over TCP port 9997.

## SIEM Deployment

- Installed and configured Splunk Enterprise on Ubuntu.
- Configured automatic Splunk service startup.
- Established static IP addressing and network connectivity.
- Configured Splunk receiving port 9997.
- Installed Universal Forwarders on Windows endpoints.
- Configured Windows Application, Security, and System log collection.
- Validated centralized event ingestion from multiple hosts.

## Security Monitoring and Analysis

Investigated Windows authentication activity using Splunk SPL.

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |

Analyzed authentication event counts, logon types, account
information, timestamps, source network addresses, and
authentication failure reasons.

### Example SPL Searches

Authentication events by host:

```spl
index=main sourcetype="WinEventLog:Security"
(EventCode=4624 OR EventCode=4625)
| stats count by host EventCode
```

Failed authentication attempts:

```spl
index=main host=DC01
sourcetype="WinEventLog:Security" EventCode=4625
```

Authentication trends:

```spl
index=main sourcetype="WinEventLog:Security"
(EventCode=4624 OR EventCode=4625)
| timechart span=1h
count(eval(EventCode=4624)) AS Successful
count(eval(EventCode=4625)) AS Failed
```

## SOC Authentication Dashboard

Developed a monitoring dashboard displaying successful and
failed authentication events across Windows hosts, including
authentication trends over a 24-hour period.

![SOC Authentication Dashboard](screenshots/49_SOC_Authentication_Dashboard_Completed.png)

## Automated Security Detection

Configured and successfully tested a scheduled Splunk alert
for failed Windows authentication attempts.

| Setting | Configuration |
|---|---|
| Detection | DC01 Failed Logon Detection |
| Event ID | 4625 |
| Schedule | Every 5 minutes |
| Search window | Previous 5 minutes |
| Trigger threshold | Greater than 0 results |
| Severity | Medium |
| Action | Add to Triggered Alerts |

The alert threshold was selected for controlled lab testing.

![Triggered Security Alert](screenshots/51_Splunk_Failed_Logon_Alert_Triggered.png)

## Security Event Investigation

Generated a controlled failed authentication attempt using
a fictional account and investigated the resulting event.

Confirmed the event ID, logon type, source address,
failure reason, and authentication status information.

![Security Event Investigation](screenshots/52_Splunk_Triggered_Alert_Investigation.png)

## Verified Results

- Successfully established centralized Windows event logging.
- Verified ingestion of 473 security events from DC01 within
  a 15-minute search window.
- Successfully investigated Windows authentication activity.
- Developed an operational SOC monitoring dashboard.
- Validated automated security alert execution.
- Observed approximately 43 seconds between a simulated
  failed logon and the scheduled alert triggering.
- Documented implementation and validation with 52 screenshots.

## Troubleshooting

Resolved issues involving:

- VMware Tools installation and clipboard integration.
- Splunk Universal Forwarder installation errors.
- Windows file permissions and service accounts.
- Network connectivity and event forwarding.
- Ubuntu package installation.
- Virtual machine resource limitations.

## Skills Demonstrated

- SIEM deployment and administration
- Enterprise security monitoring
- Centralized log management
- Windows security event analysis
- SPL search development
- Authentication monitoring
- Security dashboard development
- Automated alert configuration
- Security event investigation
- Infrastructure troubleshooting

## Project Evidence

[View all 52 technical screenshots](screenshots/)

## Lab Disclaimer

All activities were performed in an isolated personal home
lab using controlled test accounts and simulated security
events.

## Author

Caden M. Betts
