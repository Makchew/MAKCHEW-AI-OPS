
# Ansible Controlled Service Recovery

## Overview

This playbook demonstrates controlled service recovery on a remote Linux server using Ansible.

It checks a service, evaluates its state, requires explicit approval before restarting an inactive service, and verifies the result.

## Playbook Location

`ansible/playbooks/service_recovery.yml`

## Recovery Workflow

1. Check the current service status.
2. Display the detected status.
3. Evaluate whether the service is inactive.
4. Require explicit restart approval.
5. Restart the service using privilege escalation.
6. Verify the service is active.
7. Report unsuccessful recovery.

## Safety Controls

The playbook uses:

- `approve_restart: false` as the default.
- `when` conditions to require both approval and an inactive service.
- `become: true` for privileged service management.
- A verification task after attempting recovery.

The playbook does not automatically restart healthy services.

## Testing

### Test 1: Default approval disabled

Executed:

`ansible-playbook playbooks/service_recovery.yml`

Result:
- SSH was detected as active.
- Restart task was skipped.
- Verification confirmed SSH remained active.
- No changes were made.

### Test 2: Approval enabled, service active

Executed:

`ansible-playbook playbooks/service_recovery.yml -e "approve_restart=true"`

Result:
- SSH was detected as active.
- Restart task was skipped.
- No unnecessary restart occurred.

### Test 3: Actual recovery

Used the Cron service on LinuxLab.

Cron was temporarily stopped for testing.

Recovery executed using:

`ansible-playbook playbooks/service_recovery.yml -K -e "service_name=cron approve_restart=true"`

Result:
- Cron was detected as inactive.
- Explicit approval was provided.
- Ansible successfully restarted Cron.
- Verification confirmed Cron was active again.

## Final Execution Results

| Metric | Result |
|---|---|
| Successful tasks | 5 |
| Changed tasks | 1 |
| Failed tasks | 0 |
| Unreachable hosts | 0 |
| Skipped tasks | 1 |

## Security Considerations

- Privileged actions require sudo authentication.
- Restart approval is disabled by default.
- SSH was not stopped during testing.
- Cron was used as the recovery test service.

## Status

Completed and successfully tested against LinuxLab.
