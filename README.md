# MAKCHEW AI OPS

A self-hosted hybrid AI operations platform for infrastructure automation, system management, monitoring, and AI-assisted operations.

## Project Overview

MAKCHEW AI OPS is a homelab infrastructure project designed to combine traditional IT operations automation with artificial intelligence.

The platform will provide a centralized management environment for Linux systems, infrastructure automation, monitoring, and AI-assisted administration.

## Architecture

The planned architecture consists of:

- **AI-MANAGER:** Central Linux management machine.
- **Ansible:** Infrastructure automation and configuration management.
- **Ollama:** Local AI model runtime.
- **OpenHands:** AI-assisted development and agent execution.
- **FastAPI:** Custom management API.
- **SQLite:** Initial application database.
- **GitHub:** Version control and project documentation.

## Project Goals

1. Build a centralized Linux management environment.
2. Automate infrastructure administration using Ansible.
3. Integrate locally hosted AI models.
4. Develop a custom infrastructure management API.
5. Build a web-based management dashboard.
6. Introduce controlled AI-assisted operations.
7. Prepare the platform for future NAS and server migration.

## Project Structure

```text
MAKCHEW-AI-OPS/
├── README.md
├── docs/
│   ├── architecture/
│   ├── phase-1-foundation/
│   └── troubleshooting/
├── ansible/
├── scripts/
├── api/
└── dashboard/
```

## Development Roadmap

| Phase | Description | Status |
|---|---|---|
| 1 | Infrastructure Foundation | Completed |
| 2 | Ansible Automation | Planned |
| 3 | AI Integration | Planned |
| 4 | Management Dashboard | Planned |
| 5 | Monitoring and Controlled Autonomy | Planned |
| 6 | NAS and Server Migration | Planned |

## Technologies

- Linux Mint
- VirtualBox
- OpenSSH
- Git and GitHub
- Ansible
- Python
- FastAPI
- Ollama
- Docker

## Documentation

Implementation details, configuration procedures, and troubleshooting notes are maintained in the `docs/` directory.

## Security

This repository excludes private SSH keys, credentials, API secrets, and private configuration files.

## Project Status

Currently completing the infrastructure foundation and preparing the environment for Ansible-based automation.

---

**Maintained by:** Makchew
**Repository:** [MAKCHEW-AI-OPS](https://github.com/Makchew/MAKCHEW-AI-OPS)
