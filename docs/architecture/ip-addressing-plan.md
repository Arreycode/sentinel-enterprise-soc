# SENTINEL — IP Addressing Plan

**Version:** 1.0
**Status:** Proposed

## 1. Addressing standard

Private IPv4 addressing will be used throughout the initial lab.

Address block: 10.10.0.0/16

The initial design uses four /24 subnets.

## 2. Subnet allocation

| Zone | Network | Prefix | Gateway |
|---|---|---|---|
| Management | 10.10.10.0 | /24 | 10.10.10.1 |
| Servers | 10.10.20.0 | /24 | 10.10.20.1 |
| Office / Identity | 10.10.30.0 | /24 | 10.10.30.1 |
| SOC | 10.10.40.0 | /24 | 10.10.40.1 |

Subnet mask: 255.255.255.0

## 3. Proposed static assignments

| System | Address | Zone | Function |
|---|---|---|---|
| OPNsense | 10.10.10.1 | Management | Zone gateway |
| OPNsense | 10.10.20.1 | Servers | Zone gateway |
| OPNsense | 10.10.30.1 | Office | Zone gateway |
| OPNsense | 10.10.40.1 | SOC | Zone gateway |
| Windows Server | 10.10.20.10 | Servers | AD and DNS |
| Debian Server | 10.10.20.20 | Servers | Linux infrastructure |
| Wazuh Server | 10.10.40.10 | SOC | Security monitoring |

The Windows 11 workstation will receive an address through DHCP.
A reservation may be created after the DHCP design is finalised.

## 4. Address allocation guidelines

- Reserve low addresses for gateways and infrastructure.
- Use documented static addresses for servers.
- Use DHCP for employee endpoints.
- Avoid duplicate addresses.
- Record every additional reservation or static assignment.
- Do not use the same subnet on multiple internal segments.

## 5. DHCP and DNS

Windows Server is the planned internal DNS and identity server.

DHCP placement is not yet finalised. We will decide whether to use
Windows Server DHCP or another controlled DHCP service during
infrastructure implementation.

DNS forwarding and external name resolution will be designed and
tested before deployment.

## 6. Addressing validation

Before systems are considered operational, verify:

- Correct IP address and subnet mask.
- Correct default gateway.
- No duplicate IP addresses.
- Correct DNS server configuration.
- Successful resolution of internal hostnames.
- Expected routing and firewall behaviour.

## 7. Change control

Any change to an assigned address, subnet, gateway or DHCP range
must be reflected in this document and committed to Git.
