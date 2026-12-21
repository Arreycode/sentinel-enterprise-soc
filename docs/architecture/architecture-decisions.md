# SENTINEL — Architecture Decisions

**Version:** 1.0
**Status:** Proposed baseline

This document records important architecture decisions and their
reasoning. Decisions may be revised when implementation evidence
or technical constraints justify a change.

## ADR-001 — Medium enterprise simulation

**Decision:** Model a fictional enterprise of approximately
200–500 employees.

**Reason:** This provides realistic infrastructure and security
requirements without requiring hundreds of virtual machines.

**Consequence:** A small number of representative systems will
simulate the main enterprise functions.

## ADR-002 — VMware Workstation

**Decision:** Use VMware Workstation as the virtualisation platform.

**Reason:** It is available on the project host and supports the
isolated virtual networks required by the lab.

**Consequence:** Virtual network configuration and VM resource
allocation must be documented.

## ADR-003 — OPNsense as the network firewall

**Decision:** Use OPNsense as the central firewall and router.

**Reason:** It provides a practical platform for routing,
segmentation and firewall policy enforcement.

**Consequence:** Inter-zone communication will be controlled
through OPNsense interfaces and rules.

## ADR-004 — Four initial security zones

**Decision:** Separate Management, Servers, Office / Identity
and SOC into four internal networks.

**Reason:** Separation supports least privilege, controlled
communication and easier security testing.

**Consequence:** Each zone requires its own virtual network and
firewall interface.

## ADR-005 — Wazuh for security monitoring

**Decision:** Use Wazuh as the initial centralised security
monitoring platform.

**Reason:** It provides endpoint monitoring, security event
analysis and alerting capabilities suitable for the lab.

**Consequence:** Monitored endpoints will require correctly
configured agents and approved network access.

## ADR-006 — Suricata for network detection

**Decision:** Evaluate Suricata for network intrusion detection.

**Reason:** It complements endpoint monitoring with network-level
detection capabilities.

**Consequence:** Interface placement, traffic visibility and
integration with the monitoring environment must be validated.

## ADR-007 — DMZ deferred

**Decision:** Design for a future DMZ but postpone deployment.

**Reason:** The initial four-zone environment should be implemented
and validated before additional network complexity is introduced.

**Consequence:** DMZ addressing and firewall rules will be added
in a later architecture revision.

## ADR-008 — Resource-conscious deployment

**Decision:** Run only the virtual machines required for each
testing scenario.

**Reason:** The host has 16 GB of physical RAM.

**Consequence:** VM memory allocations and simultaneous workloads
must be monitored and adjusted based on actual performance.

## ADR-009 — Separate VMware networks before VLAN tagging

**Decision:** Begin with separate VMware virtual network segments.

**Reason:** This provides clear logical separation for the initial
lab without introducing unnecessary trunking complexity.

**Consequence:** The initial design must not be described as a
tagged 802.1Q VLAN implementation.

## ADR-010 — Evidence-based implementation

**Decision:** Do not claim a component or security control is
operational until configuration and test evidence exist.

**Reason:** The portfolio must demonstrate real engineering work,
not merely proposed architecture.

**Consequence:** Documentation, test results and Git history
must be updated throughout implementation.
