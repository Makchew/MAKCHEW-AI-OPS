# AI-MANAGER Virtual Machine Setup

## 1. Project Overview

AI-MANAGER is the central management machine for the MAKCHEW AI OPS homelab environment.

It will eventually host infrastructure automation, AI services, monitoring tools, and custom management applications.

## 2. Virtualization Environment

- Host Operating System: Windows
- Hypervisor: Oracle VirtualBox
- Guest Operating System: Linux Mint 22.3 Cinnamon
- VM Name: AI-MANAGER
- Linux Hostname: ai-manager

## 3. Virtual Machine Resources

| Resource | Configuration |
|---|---|
| Memory | 8 GB RAM |
| CPU | 4 virtual CPUs |
| Operating System | Linux Mint |
| Virtualization | VirtualBox |

## 4. Initial Configuration

The AI-MANAGER virtual machine was created by cloning the existing LinuxLab virtual machine.

The following configuration changes were made:

1. Renamed the Linux hostname to `ai-manager`.
2. Regenerated SSH host keys to establish a unique SSH identity.
3. Disabled inherited WireGuard automatic startup.
4. Removed cloned WireGuard configuration and keys.
5. Removed unnecessary inherited firewall rules.
6. Verified SSH service availability.

## 5. SSH Service

The SSH service was verified as active and listening on port 22.

SSH allows remote administration from the Windows host and communication with other Linux machines.

## 6. Verification

The following commands were used to verify the system:

```bash
hostname
free -h
nproc
sudo systemctl status ssh --no-pager
```

Expected hostname:

`ai-manager`

Expected resources:

- Approximately 8 GB RAM
- 4 CPU cores

## 7. Intended Role

AI-MANAGER will serve as the central control node for the MAKCHEW AI OPS environment.

Planned responsibilities include:

- Ansible infrastructure automation
- Local AI integration
- AI-assisted system administration
- FastAPI management services
- Infrastructure monitoring
- Homelab orchestration
