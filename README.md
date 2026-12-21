# SENTINEL
## Enterprise Hybrid Security Operations Platform

**DESIGN. DEFEND. DETECT. INVESTIGATE. AUTOMATE.**

SENTINEL is an enterprise-inspired infrastructure security
and security operations engineering platform.

The project demonstrates the design, deployment, monitoring,
testing and documentation of a segmented hybrid IT environment.

---

## Project vision

Build a reproducible enterprise-style environment that demonstrates:

- Network architecture and segmentation.
- Firewall configuration and network defence.
- Windows and Linux infrastructure management.
- Centralised security monitoring.
- Network intrusion detection.
- Security investigation and incident response.
- Infrastructure automation.

## Technology stack

| Domain | Technology |
|---|---|
| Virtualisation | VMware Workstation |
| Firewall | OPNsense |
| Identity management | Windows Server / Active Directory |
| Linux infrastructure | Debian |
| Security monitoring | Wazuh |
| Network detection | Suricata |
| Automation | Ansible and Python |
| Version control | Git and GitHub |

## Network design

| Security zone | Network | Purpose |
|---|---|---|
| Management | 10.10.10.0/24 | Administrative access |
| Servers | 10.10.20.0/24 | Infrastructure services |
| Office / Identity | 10.10.30.0/24 | Employee systems and identity |
| SOC | 10.10.40.0/24 | Security monitoring |

OPNsense will enforce communication policies between zones.

These are proposed design parameters and will be validated during implementation.

## Engineering principles

1. Least privilege.
2. Network segmentation.
3. Secure configuration.
4. Reproducible deployment.
5. Evidence-based testing.
6. Infrastructure automation.
7. Documented architectural decisions.

## Repository structure

- `docs/` — Architecture and engineering documentation.
- `infrastructure/` — Infrastructure configuration.
- `security/` — Monitoring and detection.
- `automation/` — Automation scripts and playbooks.
- `testing/` — Test plans and validation evidence.
- `reports/` — Technical and executive reports.
- `assets/` — Diagrams and visual evidence.

## Project status

**Current phase:** Foundation and architecture planning.

No infrastructure components are claimed to be deployed or validated yet.

## Project author

Alice Ebai

Independent educational and professional portfolio project.

All security testing will take place in an authorised, isolated lab.
