# Wazuh Built-in Detection Rules

## Overview

This project used Wazuh's built-in detection rules to identify and monitor SSH authentication-related security events. No custom detection rules were created.

The following rule IDs were observed during the controlled SSH authentication attack simulation.

## Observed Rules

| Rule ID | Alert Description | Level |
|---|---|---:|
| 5710 | SSH authentication failure – invalid user | 5 |
| 2502 | Syslog: repeated missed password events | Verify in alert |
| 5712 | SSH brute-force attempt involving a non-existent user | 10 |

## Detection Scenario

- **Source:** Kali Linux – `192.168.56.102`
- **Target:** Ubuntu endpoint – `192.168.56.106`
- **Activity:** Repeated SSH login attempts using an invalid username (`testuser`).
- **Result:** Approximately 25 SSH-related alerts were observed.
- **Investigation:** No successful SSH authentication was identified during the investigation.

## Analyst Notes

The alerts were reviewed as part of a simulated SOC L1 investigation. The following checks were performed:

1. Identified and reviewed the source IP address.
2. Checked whether the targeted username was valid.
3. Reviewed the alert severity and rule descriptions.
4. Examined the number of authentication attempts.
5. Checked for evidence of successful authentication.
6. Documented the findings and considered escalation.

## Custom Rules

No custom Wazuh rules were developed as part of this project. The investigation demonstrates the use of existing Wazuh detection capabilities and basic security alert triage.