# SSH Configuration and Authentication

## 1. Overview

SSH (Secure Shell) provides encrypted remote access between machines.

AI-MANAGER uses SSH to communicate with LinuxLab and will use this connection for Ansible automation.

## 2. SSH Infrastructure

| Machine | Role |
|---|---|
| AI-MANAGER | SSH client and management controller |
| LinuxLab | Remote managed machine |
| SSH Port | 22/TCP |

## 3. SSH Server Configuration

The SSH service was verified on AI-MANAGER.

Commands used:

```bash
sudo systemctl status ssh --no-pager
```

The SSH service was confirmed active and listening on port 22.

SSH host keys were regenerated on AI-MANAGER after cloning to establish a unique machine identity.

## 4. Dedicated Ansible SSH Key

A dedicated Ed25519 SSH key pair was generated on AI-MANAGER.

Command:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible_ed25519 -C "ai-manager-ansible"
```

Key files:

| File | Purpose |
|---|---|
| ansible_ed25519 | Private authentication key |
| ansible_ed25519.pub | Public authentication key |

The existing default `id_ed25519` key was preserved.

The dedicated Ansible private key must never be uploaded to GitHub or shared.

## 5. Public Key Deployment

The public key was copied to LinuxLab.

Command:

```bash
ssh-copy-id -i ~/.ssh/ansible_ed25519.pub automation_user@LINUXLAB_LAN_IP
```

This allows LinuxLab to recognize and authenticate AI-MANAGER using its public key.

## 6. SSH Authentication Verification

The connection was tested using:

```bash
ssh -i ~/.ssh/ansible_ed25519 automation_user@LINUXLAB_LAN_IP
```

Successful authentication was confirmed without entering the LinuxLab account password.

The remote hostname was verified as:

`hostname`

## 7. Security Considerations

- Use dedicated SSH keys for automation.
- Protect private keys with appropriate file permissions.
- Never commit private keys to GitHub.
- Avoid sharing SSH credentials.
- Use restricted accounts and permissions for future automation tasks.

## 8. Future Integration

SSH will provide the communication layer for Ansible.

Planned automation includes:

- System information collection
- Package management
- Service monitoring
- Configuration management
- Controlled service restarts
