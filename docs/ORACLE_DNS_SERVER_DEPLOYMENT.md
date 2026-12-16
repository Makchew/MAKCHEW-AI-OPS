# MAKCHEW-AI-OPS

## Oracle Cloud DNS Server — Deployment & SSH Setup

**Project:** MAKCHEW-AI-OPS
**Server:** MAKCHEW-DNS01
**Hostname:** `makchew-dns01-vnic`
**Status:** Instance running; SSH connectivity verified
**Operating System:** Ubuntu 24.04.5 LTS

---

## 1. Deployment Objective

Provision an Oracle Cloud virtual machine to serve as a publicly accessible authoritative DNS server.

The server will eventually run BIND9 and host DNS zones for a domain owned or controlled by the project.

AI-MANAGER will serve as the local administration and future Ansible control node.

## 2. Oracle Cloud Instance Configuration

### Operating System

- Image provider: Canonical
- Image: Ubuntu 24.04 Minimal
- Version: Ubuntu 24.04.5 LTS
- Architecture: x86-64 (AMD64)

**Important:** The original Ubuntu ARM64 image was replaced with the x86-64 image to support the AMD E2.1.Micro shape.

### Compute Shape

- Shape: `VM.Standard.E2.1.Micro`
- Architecture: x86-64
- Always Free eligibility: Displayed by Oracle
- CPU and memory: Subject to the selected shape's allocation

The original intended shape was `VM.Standard.A1.Flex` with 1 OCPU and 6 GB RAM. Oracle reported insufficient capacity in AD-1, AD-2, and AD-3, so the AMD Micro shape was selected instead.

### Storage Configuration

- Boot volume: 50 GB
- Boot volume performance: 10 VPU
- Customer-managed encryption key: Disabled
- In-transit encryption: Disabled

Oracle-managed encryption remains in use.

### SSH Key Configuration

Oracle generated an SSH key pair during instance creation.

- Private key: Downloaded and retained on the Windows host.
- Public key: Downloaded and retained on the Windows host.
- Private key must never be uploaded to GitHub or shared publicly.

## 3. Networking Configuration

The instance was created with a Primary VNIC.

Initially, Oracle did not assign a public IPv4 address.

The public IP was subsequently assigned through the VNIC's IP administration settings using an ephemeral public IP.

This enabled external SSH connectivity.

**Networking items to verify and document:**

- VCN name and CIDR block
- Subnet name and CIDR block
- Subnet configured as public
- Internet Gateway and route table
- Public IPv4 address assignment
- Ingress security rules for SSH (TCP 22)
- Future DNS ingress rules (UDP 53 and TCP 53)

Do not assume the DNS ports are open until their security rules have been configured and tested.

## 4. AI-MANAGER SSH Connectivity

### Administration architecture

AI-MANAGER is the local Linux Mint control node.

MAKCHEW-DNS01 is the remote Oracle Cloud Ubuntu server.

The intended connection is:

`AI-MANAGER → SSH → MAKCHEW-DNS01`

### SSH command

The general SSH connection syntax is:

```bash
ssh -i ~/.ssh/PRIVATE_KEY_FILENAME ubuntu@PUBLIC_IP_ADDRESS
```

Replace the placeholders with the actual private key filename and Oracle-assigned public IPv4 address.

The Oracle Ubuntu image uses `ubuntu` as its default login account.

### SSH key security

The private key should be stored in:

```bash
~/.ssh/
```

Recommended permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/PRIVATE_KEY_FILENAME
```

### SSH verification

A successful SSH login was established from AI-MANAGER to the Oracle server.

The remote shell displayed:

```text
ubuntu@makchew-dns01-vnic:~$
```

This confirms that SSH authentication and remote shell access are working.

## 5. Server Verification

The following commands were executed successfully after connecting.

### Hostname and operating system

```bash
hostnamectl
cat /etc/os-release
```

Confirmed hostname:

```text
makchew-dns01-vnic
```

Confirmed operating system:

```text
Ubuntu 24.04.5 LTS
```

Confirmed architecture:

```text
x86-64
```

### Memory verification

Command:

```bash
free -h
```

Observed output:

| Resource         | Reported |
| ---------------- | -------: |
| Total memory     |  952 MiB |
| Used memory      |  188 MiB |
| Free memory      |  341 MiB |
| Available memory |  763 MiB |
| Swap             |      0 B |

### CPU verification

Command:

```bash
nproc
```

Observed:

```text
2
```

This reports two logical processors visible to the guest operating system.

### Disk verification

Command:

```bash
df -h
```

Observed root filesystem:

| Resource   |       Value |
| ---------- | ----------: |
| Filesystem | `/dev/sda1` |
| Total size |       48 GB |
| Used       |      1.2 GB |
| Available  |       47 GB |
| Usage      |          3% |

## 6. Current Infrastructure Architecture

| System           | Responsibility                            |
| ---------------- | ----------------------------------------- |
| AI-MANAGER       | Administration and future Ansible control |
| LinuxLab         | Local DNS experimentation and testing     |
| Linux Production | Reserved; not modified                    |
| MAKCHEW-DNS01    | Public cloud DNS server                   |

### Planned architecture

```text
                 AI-MANAGER
              Linux Mint / Ansible
                      |
                  SSH Access
                      |
                      v
             MAKCHEW-DNS01
               Oracle Cloud
              Ubuntu 24.04 LTS
                      |
                    BIND9
                      |
              Authoritative DNS
                      |
                Public Domain
```

## 7. Remaining Tasks

- [ ] Verify Oracle VCN, subnet, and route configuration.
- [ ] Verify SSH ingress restrictions.
- [ ] Update Ubuntu packages.
- [ ] Install BIND9.
- [ ] Configure authoritative-only DNS.
- [ ] Disable public recursive DNS access.
- [ ] Configure DNS zone files.
- [ ] Configure domain nameservers and glue records.
- [ ] Test external DNS resolution.
- [ ] Integrate MAKCHEW-DNS01 with Ansible on AI-MANAGER.
- [ ] Add DNS configuration to the MAKCHEW-AI-OPS GitHub repository.

---

**Deployment milestone:** Oracle Cloud instance successfully provisioned, public IPv4 assigned, and SSH access from AI-MANAGER confirmed.

**Next milestone:** Prepare Ubuntu and deploy BIND9.


## Deployment Progress — December 15, 2026

### Operating System Preparation — Completed

Successfully prepared the Oracle Cloud DNS server (`MAKCHEW-DNS01`) for DNS software installation.

**System information:**
- Hostname: `makchew-dns01-vnic`
- Operating System: Ubuntu 24.04.5 LTS
- Architecture: x86-64
- Private IP: `10.0.1.226`
- Network Interface: `ens3`
- Default Gateway: `10.0.1.1`

**Completed tasks:**
- [x] Established SSH connectivity from AI-MANAGER.
- [x] Configured SSH shortcut (`ssh makchew-dns`).
- [x] Verified hostname and operating system.
- [x] Verified private IP address and default route.
- [x] Confirmed external DNS resolution.
- [x] Confirmed outbound HTTPS connectivity.
- [x] Updated Ubuntu package lists.
- [x] Upgraded installed Ubuntu packages.
- [x] Rebooted server to load updated kernel.
- [x] Verified updated kernel: `7.0.0-1020-oracle`.
- [x] Confirmed no reboot is currently required.

### Current Deployment Status

The Oracle DNS server is patched and ready for DNS software installation.

**Not yet completed:**
- [ ] Install BIND9.
- [ ] Configure authoritative-only DNS.
- [ ] Disable public recursive DNS.
- [ ] Configure DNS zone files.
- [ ] Configure DNS security rules.
- [ ] Configure nameservers and registrar glue records.
- [ ] Test external DNS resolution.
- [ ] Integrate DNS management with Ansible.

### Next Session — BIND9 Installation

Connect from AI-MANAGER:

`ssh makchew-dns`

Install the required packages:

`sudo apt install bind9 bind9-utils dnsutils`

Do not configure public DNS recursion. The intended deployment is an authoritative-only DNS server.
