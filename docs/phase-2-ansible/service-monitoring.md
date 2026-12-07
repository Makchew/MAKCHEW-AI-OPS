
# Ansible Service Monitoring

## Overview

This playbook uses Ansible to remotely check the status of important Linux services on managed servers.

The monitoring process is read-only and does not modify the target system.

## Services Monitored

| Service | Purpose |
|---|---|
| SSH | Remote server administration |
| Docker | Container management |
| UFW | Firewall management |

## Playbook Location

`ansible/playbooks/service_check.yml`

## Ansible Concepts Used

### 1. Command Module

Uses `ansible.builtin.command` to execute:

`systemctl is-active`

This retrieves the current state of each service.

### 2. Loops

Uses `loop` to check multiple services without duplicating tasks.

### 3. Registered Variables

Uses `register: service_status` to capture the results of each service check.

### 4. Loop Control

Uses `loop_control` with `label` to make task output easier to read.

### 5. Error Handling

- `changed_when: false` identifies the checks as non-modifying.
- `failed_when: false` allows the playbook to report inactive or missing services without stopping.

## Validation

Successfully executed against LinuxLab.

Verified results:

- SSH: Active
- Docker: Active
- UFW: Active

Execution summary:

- Successful tasks: 2
- Changed tasks: 0
- Unreachable hosts: 0
- Failed tasks: 0

## Security Considerations

This playbook performs read-only service monitoring.

It does not restart services, modify firewall rules, or change system configurations.

## Status

Completed and tested.
