
# Detection and Alert Triage – Wazuh SIEM

## 1. Overview

This document describes the SSH authentication attack simulation performed in the Wazuh SIEM home lab and the alert investigation process followed from a SOC Level 1 analyst perspective.

The objective was to understand how authentication failures are detected, how Wazuh generates security alerts, and how an analyst investigates suspicious authentication activity.

## 2. Lab Environment

| Component | Details |
|---|---|
| SIEM | Wazuh 4.14.11 |
| SIEM Server | Ubuntu Server |
| Target Endpoint | Ubuntu Victim |
| Target IP | 192.168.56.106 |
| Source Machine | Kali Linux |
| Source IP | 192.168.56.102 |
| Attack Type | SSH authentication brute-force simulation |

## 3. Attack Simulation

A controlled SSH authentication simulation was performed from Kali Linux against the Ubuntu victim machine.

The simulation involved repeated SSH authentication attempts using a non-existent username.

The purpose was to generate authentication failure events and observe how Wazuh detects and categorizes suspicious activity.

### Source and Destination

| Parameter | Value |
|---|---|
| Source IP | 192.168.56.102 |
| Destination IP | 192.168.56.106 |
| Service | SSH |
| Destination Port | 22 |
| Username | testuser |
| Authentication Result | Failed |

## 4. Detection Results

During the simulation, approximately 25 SSH-related alerts were observed.

The following Wazuh rules were identified during the investigation:

| Rule ID | Description | Severity |
|---|---|---|
| 5710 | SSH authentication failure / invalid user | Level 5 |
| 2502 | Repeated missed password events | Verify from alert |
| 5712 | SSH brute-force attempt involving a non-existent user | Level 10 |

Rule 5712 indicated suspicious repeated authentication attempts involving a non-existent user.

## 5. SOC L1 Alert Investigation

After receiving the alerts, the following investigation process was followed.

### Step 1: Alert Identification

- Reviewed the alert generated in the Wazuh Dashboard.
- Identified the relevant Wazuh rule ID.
- Checked the alert description and severity level.

### Step 2: Source IP Validation

- Identified the source IP address: 192.168.56.102.
- Compared the source IP with the known Kali Linux lab machine.
- Confirmed that the activity originated from the controlled testing environment.

### Step 3: Username Validation

- Reviewed the username involved in the authentication attempts.
- Identified the username as `testuser`.
- Confirmed that the username was not an existing account on the Ubuntu victim machine.

### Step 4: Authentication Analysis

- Reviewed the repeated SSH authentication failure events.
- Observed approximately 25 SSH-related alerts.
- Checked for evidence of successful authentication.
- No successful SSH authentication was identified during the investigation.

### Step 5: Severity Assessment

- Reviewed the alert severity levels.
- Identified the Level 10 brute-force-related alert.
- Considered the repeated authentication failures and source IP context.

### Step 6: Investigation Outcome

The activity was identified as a controlled SSH authentication simulation.

The attempts resulted in authentication failures, and no successful SSH login was found during the investigation.

## 6. Investigation Summary

| Investigation Parameter | Finding |
|---|---|
| Alert Category | SSH Authentication |
| Source IP | 192.168.56.102 |
| Target IP | 192.168.56.106 |
| Username | testuser |
| Observed Alerts | Approximately 25 |
| Highest Observed Severity | Level 10 |
| Relevant Rule | 5712 |
| Successful Login | Not observed |
| Investigation Result | Controlled lab simulation |

## 7. L1 Escalation Considerations

In a real SOC environment, the following situations would require further investigation and possible escalation to L2:

- Repeated authentication attempts from an unknown external IP.
- Attempts targeting valid or privileged usernames.
- Evidence of successful authentication following repeated failures.
- Suspicious activity involving multiple accounts or endpoints.
- Continued authentication attempts after initial detection.

The L1 analyst should preserve relevant evidence, document findings, and escalate according to the organization's incident response procedure.

## 8. Key Learnings

Through this exercise, I gained practical experience in:

- Monitoring SSH authentication events.
- Understanding Wazuh rule IDs and severity levels.
- Identifying suspicious source IP addresses.
- Analyzing repeated authentication failures.
- Validating usernames and authentication outcomes.
- Performing basic SOC L1 alert triage.
- Documenting investigation findings and escalation considerations.

## 9. Conclusion

This exercise demonstrated how Wazuh SIEM can detect suspicious SSH authentication activity through log analysis and rule-based alert generation.

The investigation provided practical exposure to the SOC L1 workflow, including alert identification, source validation, authentication analysis, severity assessment, and escalation considerations.

## Disclaimer

All testing was performed in an isolated virtual lab environment for educational purposes.

### Alert Evidence

**SSH Brute-Force Detection**

![SSH Brute-Force Alert](../screenshots/05-ssh-bruteForce-detection.png)

**Wazuh Rule 5712 Details**

![Rule 5712 Alert](../screenshots/06-ruleId5712.png)

**Alert Investigation**

![Alert Investigation](../screenshots/07-alert-investigation-analysis.png)