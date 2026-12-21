# SENTINEL — Network Architecture

**Version:** 1.0
**Status:** Proposed

## 1. Design

The initial network design uses four separate internal VMware
network segments connected to an OPNsense firewall.

OPNsense acts as the central routing and security enforcement point.
Inter-zone communication must pass through its firewall policies.

The external connection will use VMware NAT.

## 2. Network zones

| Zone | Subnet | Gateway | Function |
|---|---|---|---|
| Management | 10.10.10.0/24 | 10.10.10.1 | Administrative access |
| Servers | 10.10.20.0/24 | 10.10.20.1 | Internal infrastructure |
| Office / Identity | 10.10.30.0/24 | 10.10.30.1 | Employee systems |
| SOC | 10.10.40.0/24 | 10.10.40.1 | Security monitoring |

Each zone will use a separate virtual network in VMware Workstation.
Each internal network will connect to a dedicated OPNsense interface.

## Architecture diagram

![SENTINEL Network Architecture](../../assets/diagrams/sentinel-network-architecture.png)

*Proposed logical architecture. Interface assignments and network connectivity will be validated during deployment.*


## 3. Planned network topology

~~~
                    INTERNET
                       |
                  VMware NAT
                       |
               OPNsense Firewall
                       |
       +---------------+---------------+
       |               |               |
  Management        Servers          Office
  10.10.10.0/24   10.10.20.0/24   10.10.30.0/24
       |               |               |
       +---------------+---------------+
                       |
                      SOC
                 10.10.40.0/24
~~~
The diagram is conceptual. The final interface mapping and
virtual-network names will be documented during VMware
configuration.

## 4. Planned systems

### Management
Administrative access to infrastructure and network devices.
Management access will be restricted to authorised administration
workstations and approved protocols.

### Servers
- Windows Server providing Active Directory and DNS.
- Debian server providing selected Linux infrastructure services.

### Office / Identity
- Windows 11 employee workstation.
- Domain membership and centrally managed identity.

### SOC
- Wazuh all-in-one deployment for initial lab monitoring.
- Security investigation and alert analysis.
- Supporting monitoring components as resource limits allow.

Suricata will initially be evaluated on the firewall-facing
network interfaces. Its final placement and telemetry integration
will be confirmed during implementation.

## 5. Traffic flow

Examples of intended communication:

- Office endpoints to Active Directory and DNS for required
  domain and name-resolution services.
- Managed endpoints to Wazuh for agent communication.
- Infrastructure to approved DNS, update and time services.
- Administrators to infrastructure through restricted management
  paths.
- Relevant network security events to the SOC monitoring system.

Every flow will be translated into explicit firewall rules.

## 6. Segmentation requirements

- Internal networks must remain logically separated.
- Inter-zone traffic must be controlled by OPNsense.
- Office systems must not have unrestricted management access.
- SOC access to monitored systems must be limited to documented
  operational requirements.
- Unsolicited inbound internet traffic must not reach internal
  systems.
- Firewall rules must be reviewed and tested.

## 7. DMZ — future phase

A separate DMZ will be introduced after the initial four-zone
architecture has been deployed and validated.

The DMZ may host services intended to be reachable from external
networks, such as a public web application.

DMZ systems must not receive unrestricted access to internal
networks. Specific inbound and outbound flows will be documented
before implementation.

## 8. VLAN clarification

The initial design uses separate VMware virtual network segments.
A separate virtual network is not automatically equivalent to an
802.1Q VLAN.

VLAN tagging and trunking may be introduced in a later extension
if technically useful and supported by the selected lab design.

## 9. Validation requirements

The network will not be considered operational until we have tested:

- IP addressing and gateway reachability.
- DNS resolution.
- Routing between approved networks.
- Blocking of unauthorised inter-zone traffic.
- Internet access through the firewall.
- Isolation of internal networks.
- Monitoring of relevant network traffic.
