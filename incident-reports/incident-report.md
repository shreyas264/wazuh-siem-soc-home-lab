# Security Incident Report – SSH Brute-Force Simulation

## 1. Incident Information

| Field | Details |
|---|---|
| Incident ID | LAB-INC-001 |
| Incident Type | SSH Authentication Brute-Force Activity |
| Detection Source | Wazuh SIEM |
| Target System | Ubuntu Victim |
| Target IP | 192.168.56.106 |
| Source IP | 192.168.56.102 |
| Affected Service | SSH (Port 22) |
| Username | testuser |
| Severity Observed | Wazuh Level 10 |
| Status | Investigated – Controlled Lab Simulation |
| Analyst Role | SOC L1 (Lab Exercise) |

## 2. Executive Summary

Wazuh SIEM detected repeated SSH authentication failures targeting the Ubuntu victim machine from a Kali Linux system.

The activity involved repeated authentication attempts using a non-existent username, `testuser`.

Wazuh generated multiple security alerts, including a Level 10 brute-force-related alert (Rule ID: 5712).

The investigation identified the source IP, reviewed the username involved, and examined authentication activity for evidence of successful access.

No successful SSH authentication was identified during the investigation.

The activity was confirmed as part of a controlled security testing exercise in an isolated virtual lab.

## 3. Detection Details

The following Wazuh rules were observed:

| Rule ID | Alert Description | Severity |
|---|---|---|
| 5710 | SSH authentication failure / invalid user | Level 5 |
| 2502 | Repeated missed password events | Verify from alert |
| 5712 | SSH brute-force attempt involving a non-existent user | Level 10 |

Approximately 25 SSH-related alerts were observed during the simulation.

## 4. Indicators of Compromise / Observables

| Indicator | Observed Value |
|---|---|
| Source IP | 192.168.56.102 |
| Destination IP | 192.168.56.106 |
| Destination Port | 22 |
| Protocol | SSH |
| Username | testuser |
| Authentication Result | Failed |
| Wazuh Rule ID | 5712 |

Note: These are lab investigation observables. The source IP belongs to the controlled Kali Linux testing machine and should not be treated as an external malicious IP.

## 5. Investigation Process

### Step 1: Alert Review

Reviewed the Wazuh Dashboard and identified repeated SSH authentication-related alerts.

The highest observed alert severity was Level 10, associated with Rule ID 5712.

### Step 2: Source IP Validation

Identified the source IP as `192.168.56.102`.

Compared it with the lab network configuration and confirmed that it belonged to the Kali Linux testing machine.

### Step 3: Username Validation

Reviewed the username involved in the authentication attempts.

The username `testuser` was identified as a non-existent account on the Ubuntu victim machine.

### Step 4: Authentication Analysis

Reviewed the SSH authentication failure events and checked for evidence of successful login activity.

No successful SSH authentication was identified during the investigation.

### Step 5: Investigation Outcome

The observed activity matched the controlled SSH authentication simulation performed in the lab.

The investigation did not identify evidence of successful access through the simulated attempts.

## 6. Impact Assessment

| Assessment Area | Finding |
|---|---|
| Authentication Attempts | Repeated failures |
| Successful Unauthorized Access | Not observed |
| Account Compromise | No evidence identified |
| System Availability | No impact identified |
| Data Exposure | No evidence identified |
| Overall Lab Impact | No confirmed compromise |

## 7. Recommended Response Actions

For a similar event in a production environment, the following actions would be considered:

1. Validate the source IP and determine whether it is authorized.
2. Check whether the targeted username belongs to a valid account.
3. Investigate successful login events around the alert period.
4. Review additional authentication activity from the same source.
5. Check for suspicious activity on the targeted endpoint.
6. Escalate to SOC L2 if suspicious activity or potential compromise is identified.
7. Preserve relevant logs and document investigation findings.

## 8. Escalation Notes

**L1 Analyst Findings:**

- Repeated SSH authentication failures were detected.
- Source IP was identified as `192.168.56.102`.
- The username `testuser` was not an existing account.
- Wazuh Rule ID 5712 generated a Level 10 alert.
- No successful SSH authentication was identified.

**Escalation Recommendation:**

In a production environment, further investigation would be recommended if the source were unauthorized, activity continued, valid accounts were targeted, or evidence of successful authentication emerged.

## 9. Final Conclusion

The Wazuh SIEM successfully detected repeated SSH authentication failures and generated alerts based on configured detection rules.

The investigation demonstrated the SOC L1 workflow, including alert review, source IP validation, username verification, authentication analysis, impact assessment, and escalation considerations.

This exercise provided practical experience in security monitoring, log analysis, incident documentation, and basic security incident triage.

## 10. Disclaimer

This incident report documents a controlled SSH authentication simulation conducted in an isolated virtual lab for educational and cybersecurity learning purposes. It does not represent an actual production security incident.

## 11. Supporting Evidence

### Wazuh SSH Brute-Force Alert

![SSH Brute-Force Alert](../screenshots/05-ssh-bruteForce-detection.png)

### Rule 5712 Detection

![Rule 5712](../screenshots/06-ruleId5712.png)

### Alert Investigation

![Alert Investigation](../screenshots/07-alert-investigation-analysis.png)