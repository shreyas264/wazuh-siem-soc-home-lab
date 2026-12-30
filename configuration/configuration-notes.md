
# Wazuh SIEM – Configuration Notes

## 1. Overview

This document describes the important configuration details of the Wazuh SIEM home lab, including network interfaces, server addressing, endpoint communication, and agent configuration.

## 2. Wazuh Server Configuration

| Parameter | Configuration |
|---|---|
| Operating System | Ubuntu Server 24.04.5 |
| Wazuh Version | 4.14.11 |
| Host-Only IP | 192.168.56.10 |
| NAT IP | 10.0.2.15 |
| Host-Only Interface | enp0s8 |
| NAT Interface | enp0s3 |

The Wazuh server uses two network interfaces:

- NAT: Provides internet connectivity.
- Host-Only: Enables communication with lab endpoints.

## 3. Endpoint Configuration

### Ubuntu Endpoint

| Parameter | Value |
|---|---|
| Operating System | Ubuntu Server |
| IP Address | 192.168.56.106 |
| Agent | Wazuh Agent |
| Manager Address | 192.168.56.10 |

### Windows Endpoint

| Parameter | Value |
|---|---|
| Operating System | Windows 11 |
| Agent | Wazuh Agent |
| Manager Address | 192.168.56.10 |

## 4. Wazuh Agent Configuration

The Wazuh agents were configured to communicate with the centralized Wazuh Manager.

The manager address used in the lab was:

`192.168.56.10`

Agent connectivity was verified through the Wazuh Dashboard.

## 5. Monitoring Configuration

The lab monitored security events from Windows and Ubuntu endpoints.

Relevant monitoring activities included:

- Windows security event monitoring.
- Ubuntu authentication log monitoring.
- SSH authentication failure detection.
- Repeated authentication attempt detection.

## 6. Service Configuration

The following Wazuh services were installed and verified as active:

| Service | Purpose |
|---|---|
| wazuh-indexer | Security event indexing and storage |
| wazuh-manager | Event analysis and alert generation |
| wazuh-dashboard | Monitoring and investigation interface |

## 7. Troubleshooting Notes

During deployment, the Wazuh Manager experienced a service startup timeout.

A systemd service override was configured to allow additional startup time.

The service was subsequently restarted and verified as active.

## 8. Security Considerations

The following information should not be published in a public repository:

- Wazuh administrator passwords.
- Agent enrollment passwords or authentication keys.
- Private certificates and private keys.
- API credentials and access tokens.
- Sensitive production logs.

Only sanitized configuration examples and non-sensitive technical information should be shared.

## 9. Conclusion

The configuration enabled centralized endpoint monitoring through Wazuh SIEM.

The server and monitored endpoints communicated through the VirtualBox Host-Only network, allowing security events to be collected and investigated in a controlled lab environment.
