
# Phase 2 - Ansible Automation Setup

## 1. Overview

This phase establishes AI-MANAGER as the Ansible control node and LinuxLab as the first managed Linux machine.

Ansible communicates with managed machines over SSH and executes automation tasks remotely.

## 2. Environment

### Control Node
- Hostname: AI-MANAGER
- OS: Linux Mint
- Ansible Core: 2.16.3
- Python: 3.12.3
- Role: Ansible control node

### Managed Node
- Hostname: LinuxLab
- OS: Linux Mint 22.3
- Python: 3.12.3
- Connection: SSH
- Authentication: Dedicated Ed25519 SSH key

## 3. Installation

Install Ansible:

```bash
sudo apt update
sudo apt install ansible -y
```

Verify:

```bash
ansible --version
python3 --version
```

## 4. Project Structure

```text
ansible/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── group_vars/
├── playbooks/
│   ├── system_check.yml
│   └── maintenance_marker.yml
└── roles/
```

## 5. Ansible Configuration

File: `ansible/ansible.cfg`

```ini
[defaults]
inventory = ./inventory/hosts.ini
remote_user = automation_user
private_key_file = ~/.ssh/ansible_ed25519
host_key_checking = True
retry_files_enabled = False
interpreter_python = auto_silent

[privilege_escalation]
become = False
```

The inventory overrides the default remote user with the actual managed-node account.

## 6. Inventory Configuration

File: `ansible/inventory/hosts.ini`

```ini
[linux_servers]
linuxlab ansible_host=MANAGED_NODE_IP ansible_user=MANAGED_NODE_USER
```

The actual inventory contains private network information and is excluded from Git.

## 7. Connectivity Test

Verify the inventory:

```bash
ansible-inventory --list
```

Test Ansible connectivity:

```bash
ansible linux_servers -m ping
```

Expected result:

```text
linuxlab | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Ansible's ping module verifies SSH connectivity and Python execution on the managed node.

## 8. System Information Playbook

File: `ansible/playbooks/system_check.yml`

The playbook gathers system facts and displays:

- Hostname
- Operating system
- Kernel version
- Architecture
- IP address
- Total memory

Validate and execute:

```bash
ansible-playbook playbooks/system_check.yml --syntax-check
ansible-playbook playbooks/system_check.yml
```

Result: Successful execution with zero changes.

## 9. Maintenance Marker Playbook

File: `ansible/playbooks/maintenance_marker.yml`

This playbook creates:

`/tmp/ansible-maintenance-check.txt`

It uses the Ansible copy module to create a file with defined content, ownership, and permissions.

Validate and execute:

```bash
ansible-playbook playbooks/maintenance_marker.yml --syntax-check
ansible-playbook playbooks/maintenance_marker.yml
```

Verify remotely:

```bash
ansible linux_servers -m command -a "cat /tmp/ansible-maintenance-check.txt"
```

## 10. Idempotency Test

The maintenance marker playbook was executed twice.

| Execution | Result |
|---|---|
| First run | changed=1 |
| Second run | changed=0 |

This demonstrates Ansible idempotency.

Ansible checks the current state against the desired state and avoids unnecessary changes when the system is already configured correctly.

## 11. Security Considerations

- Dedicated SSH key used for Ansible.
- SSH host-key checking remains enabled.
- Private inventory excluded from Git.
- Private SSH keys excluded from Git.
- Privilege escalation disabled by default.
- Initial automation tasks use limited, controlled operations.

## 12. Phase 2 Results

Completed:

- Ansible installed on AI-MANAGER.
- Project-specific Ansible configuration created.
- LinuxLab registered in inventory.
- SSH key authentication verified.
- Ansible connectivity test passed.
- System information playbook executed.
- Maintenance marker playbook executed.
- Idempotency successfully demonstrated.

## 13. Next Phase

Phase 3 will introduce AI integration, beginning with the local AI runtime and controlled interaction with the infrastructure automation environment.
