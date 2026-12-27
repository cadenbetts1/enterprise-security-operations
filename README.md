# Enterprise Security Operations

## Project Overview
Designed and deployed an enterprise Security Operations Center
(SOC) home lab to develop hands-on experience in centralized
security monitoring, SIEM administration, detection engineering,
vulnerability management, incident response, and digital forensics.

## Project Status
- [x] SOC Deployment and Splunk
- [ ] Detection Engineering and Vulnerability Management
- [ ] Incident Response and Digital Forensics

## Technologies and Tools
- Splunk Enterprise
- Splunk Universal Forwarder
- Windows Server 2025
- Windows 11
- Ubuntu Linux
- VMware Workstation
- Active Directory Domain Services
- Windows PowerShell
- Splunk Search Processing Language (SPL)
- Windows Security Event Logs

## Lab Architecture

| System | Role | IP Address |
|---|---|---|
| DC01 | Domain Controller | 192.168.50.10 |
| Windows11VM | Enterprise Workstation | 192.168.50.20 |
| SOC01-Splunk | Centralized SIEM Server | 192.168.50.30 |

The virtual machines communicate through an isolated enterprise
lab network. Windows endpoints forward event logs to Splunk
using TCP port 9997.

## Phase 1 - SOC Deployment and Splunk

### Implementation
- Deployed and configured Splunk Enterprise on Ubuntu.
- Installed Universal Forwarders on Windows Server 2025 and Windows 11.
- Configured centralized collection of Windows Application,
  Security, and System event logs.
- Verified forwarder service status and network connectivity.
- Validated Windows security event ingestion.
- Investigated successful and failed authentication events.
- Created an authentication monitoring dashboard.
- Configured and tested an automated failed logon alert.

### Security Event Monitoring

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |

### Detection Configuration
- Detection: DC01 Failed Logon Detection
- Data source: Windows Security Event Logs
- Schedule: Every five minutes
- Search window: Previous five minutes
- Trigger: At least one failed logon
- Severity: Medium
- Action: Add to Triggered Alerts

This detection threshold was selected for controlled lab testing
and would require tuning before production use.

### Verified Results
- Confirmed active Splunk and Universal Forwarder services.
- Validated communication over TCP port 9997.
- Received 473 DC01 security events within a 15-minute search.
- Detected and investigated simulated failed logon attempts.
- Created authentication statistics and trend visualizations.
- Successfully triggered an automated security alert on
  December 27, 2026.
- Observed approximately 43 seconds between the test event
  and the scheduled alert triggering.

### Troubleshooting
- Resolved VMware Tools and clipboard integration issues.
- Used temporary NAT connectivity to install Ubuntu packages.
- Restored isolated enterprise lab networking.
- Managed host memory limitations by operating a maximum
  of two virtual machines simultaneously.
- Distinguished PowerShell, Linux shell, and SPL syntax
  during troubleshooting.

### Skills Developed
- SIEM deployment and administration
- Centralized log management
- Windows security event analysis
- SPL search development
- Authentication monitoring
- Security dashboard development
- Automated alert configuration
- Security event investigation
- Infrastructure troubleshooting

## Phase 2 - Detection Engineering and Vulnerability Management
Planned for December 28-31, 2026.

## Phase 3 - Incident Response and Digital Forensics
Planned for January 1-5, 2027.

## Lab Disclaimer
All testing was conducted in an authorized, isolated personal
home lab using controlled test accounts and simulated events.
No production or military systems were targeted or accessed
as part of this project.

## Author
Caden M. Betts
