# Wazuh SIEM – SOC Home Lab

## Project Overview

This project demonstrates the deployment and practical use of Wazuh SIEM for security monitoring, log analysis, threat detection, and basic SOC Level 1 alert investigation.

The lab was designed to monitor Windows and Ubuntu endpoints, simulate SSH authentication attacks, analyze generated security alerts, and practice an incident triage workflow.

## Objectives

- Deploy and configure Wazuh SIEM.
- Integrate Windows and Ubuntu endpoints.
- Monitor endpoint security events and authentication logs.
- Simulate SSH brute-force activity in a controlled lab.
- Investigate security alerts using Wazuh.
- Practice SOC L1 alert triage and escalation.

## Lab Environment

| Component | Details |
|---|---|
| SIEM Platform | Wazuh 4.14.11 |
| SIEM Server | Ubuntu Server 24.04.5 |
| Endpoints | Windows 11 and Ubuntu |
| Attack Simulation | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Attack Type | SSH authentication brute-force simulation |

## Lab Architecture

The lab consists of a centralized Wazuh server monitoring Windows and Ubuntu endpoints. Kali Linux was used to generate controlled SSH authentication attempts against the Ubuntu victim machine.

## Implementation

### 1. Wazuh Deployment
- Installed Wazuh SIEM on Ubuntu Server.
- Configured the Wazuh dashboard and management components.
- Verified dashboard accessibility.

### 2. Endpoint Integration
- Integrated Windows 11 and Ubuntu endpoints with Wazuh.
- Verified agent connectivity.
- Monitored endpoint security and authentication events.

### 3. SSH Attack Simulation
- Used Kali Linux to simulate repeated SSH authentication attempts against the Ubuntu endpoint.
- Generated invalid-user authentication events in the controlled lab environment.

### 4. Alert Detection and Investigation

Observed the following Wazuh rules during the investigation:

| Rule ID | Alert Description | Severity |
|---|---|---|
| 5710 | SSH authentication failure / invalid user | Level 5 |
| 2502 | Repeated missed password events | Observed |
| 5712 | SSH brute-force attempt involving a non-existent user | Level 10 |

Investigation included:
- Identifying the source IP address.
- Checking the username involved.
- Reviewing the number of authentication attempts.
- Checking whether any successful login occurred.
- Assessing alert severity and determining escalation requirements.

## Key Findings

- Detected repeated SSH authentication failures.
- Identified the source IP address as `192.168.56.102`.
- Observed approximately 25 SSH-related alerts during the simulation.
- Identified Wazuh brute-force detection through rule ID 5712.
- No successful SSH authentication was found during the investigation.

## SOC L1 Investigation Workflow

1. Review the generated security alert.
2. Identify the source IP and target endpoint.
3. Validate the username involved.
4. Examine authentication attempts and event details.
5. Check for successful login activity.
6. Assess alert severity.
7. Document findings and escalate suspicious activity when required.

## Screenshots

Screenshots demonstrating the Wazuh dashboard, endpoint integration, security events, and SSH brute-force investigation are available in the [`screenshots`](screenshots/) directory.

## Skills Practiced

- SIEM Monitoring
- Wazuh
- Linux Administration
- Windows Security Event Monitoring
- SSH Authentication Analysis
- Log Analysis
- Security Alert Investigation
- SOC L1 Alert Triage
- Incident Documentation

## Conclusion

This project provided hands-on experience with SIEM deployment, endpoint monitoring, security event analysis, and investigating SSH authentication attacks. It helped develop practical understanding of SOC L1 responsibilities, alert validation, and incident escalation.

## Disclaimer

This project was conducted in an isolated, controlled virtual lab environment for educational purposes. All attack simulations were performed against intentionally configured lab systems.