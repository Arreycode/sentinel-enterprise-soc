# SENTINEL — Firewall Security Policy

**Version:** 1.0
**Status:** Proposed

## 1. Purpose

This document defines the initial security policy for traffic
between SENTINEL network zones.

OPNsense will enforce the policies.

The default security position is to deny traffic unless a
documented business or technical requirement justifies access.

## 2. Policy principles

1. Default deny for inter-zone traffic.
2. Least privilege.
3. Explicit source and destination definitions.
4. Restrict administrative protocols.
5. Permit only required application services.
6. Log selected security-relevant traffic.
7. Review rules after implementation and testing.

## 3. Initial traffic policy matrix

| Source | Destination | Initial decision | Reason |
|---|---|---|---|
| Office | Active Directory / DNS | Allow required services | Domain and name services |
| Office | Management | Deny | Protect administration |
| Management | Infrastructure | Allow approved access | System administration |
| Endpoints | Wazuh | Allow required agent traffic | Security monitoring |
| Servers | Wazuh | Allow required agent traffic | Security monitoring |
| SOC | Infrastructure | Restricted | Approved investigation |
| Internet | Internal networks | Deny unsolicited inbound | Perimeter protection |
| Internal networks | Internet | Restricted outbound | Updates and approved access |

These are policy intentions, not implemented firewall rules.

## 4. Service-level requirements

Exact ports and protocols must be defined before rules are created.

Examples of services to evaluate include:

- DNS: TCP/UDP 53.
- Kerberos: TCP/UDP 88.
- LDAP: TCP/UDP 389, where required.
- SMB: TCP 445, where required.
- NTP: UDP 123.
- Wazuh agent communication: TCP 1514.
- Wazuh agent enrollment: TCP 1515, if used.

The final rule set must reflect the selected Wazuh version,
deployment mode, Windows domain configuration and actual traffic
requirements. Do not open services simply because they are listed
here.

## 5. Administrative access

- Restrict firewall administration to authorised management hosts.
- Do not expose administrative interfaces directly to the internet.
- Use secure management protocols.
- Document approved administrator source addresses.
- Log relevant administrative activity.

## 6. Monitoring and logging

Firewall events and relevant security telemetry should be made
available for investigation.

Logging must be useful and proportionate. Excessive logging can
consume storage and make important events harder to identify.

## 7. Rule implementation and testing

Each implemented rule should record:

- Rule identifier and description.
- Source zone and address.
- Destination zone and address.
- Protocol and destination port.
- Action.
- Business or security justification.
- Logging requirement.
- Test case and observed result.

## 8. Acceptance criteria

The firewall policy will be accepted only after tests demonstrate:

- Required business services work.
- Unauthorised inter-zone access is blocked.
- Administrative access is restricted.
- Endpoint monitoring traffic reaches Wazuh.
- Unsolicited inbound internet traffic is blocked.
- Relevant firewall events are recorded.

## 9. Future DMZ policy

DMZ rules will be designed separately when the DMZ phase begins.
A DMZ host will not be trusted merely because it is inside the
company's virtual environment.

Only explicitly approved flows between the DMZ and other zones
will be permitted.
