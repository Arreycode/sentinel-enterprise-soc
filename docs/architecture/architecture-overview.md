# SENTINEL — Enterprise Architecture Overview

**Project:** SENTINEL — Enterprise Hybrid Security Operations Platform
**Architecture version:** 1.0
**Status:** Proposed
**Scope:** Medium-sized enterprise simulation (200–500 employees)

## 1. Purpose

SENTINEL is an enterprise-inspired security infrastructure and
security operations platform designed to demonstrate the design,
deployment, monitoring, testing and documentation of a segmented
hybrid IT environment.

The lab represents a fictional medium-sized enterprise with
centralised identity management, internal infrastructure,
employee endpoints, network security controls and a Security
Operations Centre (SOC).

The project is an educational and professional portfolio
environment. It is not a production enterprise deployment.

## 2. Architecture objectives

The architecture aims to demonstrate:

- Network segmentation and controlled inter-zone communication.
- Firewall administration and security policy enforcement.
- Windows Server and Active Directory administration.
- Linux server administration.
- Centralised endpoint security monitoring.
- Network threat detection.
- Security event investigation.
- Infrastructure and security automation.
- Evidence-based validation and technical documentation.

## 3. High-level components

| Component | Planned technology | Responsibility |
|---|---|---|
| Virtualisation | VMware Workstation | Hosts the lab systems |
| Firewall | OPNsense | Routing and network access control |
| Identity | Windows Server / Active Directory | Centralised identity and DNS |
| Linux infrastructure | Debian | Linux services and administration |
| Employee endpoint | Windows 11 | Simulated corporate workstation |
| SIEM | Wazuh | Endpoint security monitoring and analysis |
| Network detection | Suricata | Network intrusion detection |
| Automation | Ansible and Python | Repeatable administration tasks |
| Version control | Git and GitHub | Source control and project history |

All components are planned. Their deployment and integration will be
recorded only after implementation and validation.

## 4. Network security zones

The initial architecture contains four internal security zones:

| Zone | Network | Purpose |
|---|---|---|
| Management | 10.10.10.0/24 | Administrative access |
| Servers | 10.10.20.0/24 | Infrastructure services |
| Office / Identity | 10.10.30.0/24 | Employee endpoints and identity services |
| SOC | 10.10.40.0/24 | Security monitoring and investigation |

OPNsense will provide the routing and policy enforcement between
these networks.

A separate DMZ is reserved for a later implementation phase.
It is not part of the initial four-zone deployment.

## 5. Security design principles

The architecture follows these principles:

1. Least privilege: grant only the access required for a task.
2. Segmentation: separate systems according to their function.
3. Default deny: block inter-zone traffic unless explicitly allowed.
4. Centralised monitoring: collect relevant security events.
5. Secure administration: restrict management access.
6. Reproducibility: document configurations and deployment steps.
7. Evidence-based validation: test and record security controls.

## 6. Deployment constraints

The lab runs on a Windows 11 laptop with 16 GB of physical RAM.
Virtual machines will therefore be started selectively.

Virtual disks will use dynamic allocation and be stored on the
external SSD. The host operating system and VMware application
remain on the internal system drive.

Resource allocations are initial planning values and will be
adjusted after testing.

## 7. Project phases

| Phase | Scope | Status |
|---|---|---|
| 1 | Foundation and repository | Completed |
| 2 | Architecture and design | In progress |
| 3 | Virtual network and firewall | Planned |
| 4 | Windows and Linux infrastructure | Planned |
| 5 | Wazuh security monitoring | Planned |
| 6 | Suricata network detection | Planned |
| 7 | Automation and integration | Planned |
| 8 | Security testing and reporting | Planned |
| 9 | DMZ extension | Later phase |

## 8. Scope and limitations

SENTINEL is a controlled, isolated lab. Security testing will be
performed only against systems owned by the project or explicitly
authorised for testing.

The initial design uses separate VMware virtual network segments.
These are not claimed to be tagged 802.1Q VLANs.

No component is considered deployed or validated until its
configuration and test evidence have been recorded.

## 9. Project ownership

Author: Alice Ebai
Repository: sentinel-enterprise-soc
