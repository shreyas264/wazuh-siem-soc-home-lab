
# Wazuh SIEM – Installation and Lab Setup

## 1. Overview

This document describes the setup of the Wazuh SIEM home lab using Oracle VirtualBox. It covers the virtual machine environment, Wazuh server deployment, endpoint integration, and basic connectivity verification.

## 2. Prerequisites

### Software Used

- Oracle VirtualBox
- Ubuntu Server 24.04.5 LTS
- Windows 11
- Kali Linux
- Wazuh 4.14.11

### Lab Hardware

- Host OS: Windows 11
- Processor: Intel Core i5-12450HX
- RAM: 16 GB
- Virtualization: Oracle VirtualBox

## 3. Virtual Machine Configuration

### Wazuh Server

| Configuration | Value |
|---|---|
| Operating System | Ubuntu Server 24.04.5 |
| CPU | 4 vCPUs |
| RAM | Approximately 8 GB |
| Disk | Approximately 62 GB |
| Network Adapter 1 | NAT |
| Network Adapter 2 | Host-Only |

### Network Configuration

| Interface | IP Address | Purpose |
|---|---|---|
| NAT (enp0s3) | 10.0.2.15 | Internet connectivity |
| Host-Only (enp0s8) | 192.168.56.10 | Lab communication |

The Host-Only network allows communication between the virtual machines and the host system.

## 4. Wazuh Server Installation

Wazuh was deployed on the Ubuntu Server virtual machine.

The deployment included the following components:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

### Installation Process

1. Update the Ubuntu system packages.
2. Configure network interfaces.
3. Verify internet connectivity.
4. Download the official Wazuh installation script.
5. Deploy the Wazuh components.
6. Verify the status of the installed services.
7. Access the Wazuh dashboard through a web browser.

### Service Verification

The following commands can be used to check Wazuh services:

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

Check network interfaces:

```bash
ip addr
```

Check connectivity:

```bash
ping -c 4 192.168.56.10
```

## 5. Endpoint Integration

Windows 11 and Ubuntu were integrated with the Wazuh server using Wazuh agents.

### Windows Endpoint

1. Download the Wazuh agent installer from the official Wazuh documentation.
2. Configure the Wazuh manager address.
3. Install and start the Wazuh agent.
4. Verify agent connectivity from the Wazuh dashboard.

### Ubuntu Endpoint

1. Configure the Ubuntu victim machine on the Host-Only network.
2. Install the Wazuh agent using the official Wazuh package repository.
3. Configure the manager address as `192.168.56.10`.
4. Start and enable the Wazuh agent.
5. Verify connectivity from the Wazuh dashboard.

## 6. Agent Connectivity Verification

After installation, endpoint connectivity was checked through the Wazuh dashboard.

The lab successfully monitored:

- Windows 11 endpoint
- Ubuntu victim endpoint

The connected agents were verified through the agent management interface.

## 7. Troubleshooting

During deployment, the Wazuh Manager experienced a service startup timeout.

The systemd service timeout configuration was adjusted using a systemd override to allow additional startup time.

The Wazuh Manager was subsequently restarted and its service status verified.

## 8. Result

The Wazuh SIEM environment was successfully deployed on Ubuntu Server.

Windows and Ubuntu endpoints were integrated, allowing centralized collection and monitoring of security events.

## References

- [Wazuh Official Documentation](https://documentation.wazuh.com/)
- [Wazuh Installation Guide](https://documentation.wazuh.com/current/installation-guide/index.html)
- [Wazuh Agent Deployment](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/index.html)
- [Oracle VirtualBox Documentation](https://www.virtualbox.org/manual/)
