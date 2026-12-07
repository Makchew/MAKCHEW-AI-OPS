# Network Configuration

## 1. Overview

The MAKCHEW AI OPS environment operates on the home LAN.

AI-MANAGER serves as the central management machine and communicates with other Linux systems over SSH.

## 2. Network Inventory

| Machine | IP Address | Purpose |
|---|---|---|
| AI-MANAGER | AI_MANAGER_LAN_IP | Central management |
| LinuxLab | LINUXLAB_LAN_IP | Managed Linux machine |
| Home Router | ROUTER_LAN_IP | Default gateway |

## 3. AI-MANAGER Network Interface

| Setting | Value |
|---|---|
| Interface | enp0s3 |
| IPv4 Address | AI_MANAGER_LAN_IP |
| Subnet | HOME_LAN_SUBNET |
| Default Gateway | ROUTER_LAN_IP |

## 4. DHCP Reservation

A DHCP reservation was configured through the Race Communications GigaSpire router.

Reserved device information:

- Device Name: ai-manager
- Reserved IPv4 Address: AI_MANAGER_IP
- MAC Address: AI_MANAGER_MAC_ADDRESS

This reservation keeps AI-MANAGER associated with the same LAN address.

## 5. Firewall Configuration

UFW (Uncomplicated Firewall) is enabled on AI-MANAGER.

Firewall defaults:

- Incoming connections: Denied
- Outgoing connections: Allowed
- Routed traffic: Denied

Allowed inbound service:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH remote administration |

Inherited WireGuard and HTTP firewall rules were removed from the cloned VM.

## 6. Network Verification

The following commands were used:

```bash
ip addr
ip route
ping -c 4 8.8.8.8
sudo ufw status numbered
```

Results:

- LAN connectivity verified.
- Default gateway identified.
- Internet connectivity verified.
- Zero packet loss during the four-packet ping test.

## 7. Docker Network Interfaces

The cloned VM contains Docker network interfaces:

- docker0: DOCKER_NET_INTERFACE_IP
- br-3bd39bdce1bb: DOCKER_NET_INTERFACE_IP


These interfaces were observed but not modified during initial network configuration.

## 8. Network Design Goals

The network will support:

- Remote SSH administration
- Ansible automation
- Local AI service integration
- Future homelab node expansion
- Controlled infrastructure management
