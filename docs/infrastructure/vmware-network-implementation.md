# SENTINEL - VMware Network Implementation

**Status:** Configured in VMware Workstation; OPNsense integration pending
**Date:** 21 December 2026

## 1. Objective

Create four isolated internal virtual networks for the SENTINEL enterprise security laboratory.

The networks will be connected through OPNsense, which will provide routing, firewall enforcement and controlled internet access.

## 2. VMware Network Configuration

| Security Zone | VMware Network | Network Type | Subnet | DHCP |
|---|---|---|---|---|
| Management | VMnet2 | Host-only | 10.10.10.0/24 | Disabled |
| Servers | VMnet3 | Host-only | 10.10.20.0/24 | Disabled |
| Office | VMnet4 | Host-only | 10.10.30.0/24 | Disabled |
| SOC | VMnet9 | Host-only | 10.10.40.0/24 | Disabled |

All four networks have their VMware host virtual adapters enabled.

## 3. WAN Connectivity

The existing VMware NAT network will be retained.

| Purpose | VMware Network | Subnet |
|---|---|---|
| OPNsense WAN | VMnet8 | 192.168.32.0/24 |

VMnet8 will provide OPNsense with upstream connectivity through VMware NAT.

## 4. Planned OPNsense Interface Mapping

| OPNsense Interface | VMware Network | Planned Gateway |
|---|---|---|
| WAN | VMnet8 | Assigned by VMware DHCP |
| Management | VMnet2 | 10.10.10.1 |
| Servers | VMnet3 | 10.10.20.1 |
| Office | VMnet4 | 10.10.30.1 |
| SOC | VMnet9 | 10.10.40.1 |

Actual interface assignments will be verified during OPNsense installation.

## 5. Security Design

- Internal security zones use separate Host-only virtual networks.
- VMware DHCP is disabled on all four internal networks.
- OPNsense will control inter-zone routing and firewall policies.
- OPNsense will provide controlled internet access through its WAN interface.
- Unauthorised inter-zone communication will be denied.
- Existing VMware networks will not be repurposed.
- The existing Kali VM network configuration will remain unchanged.

## 6. Important Limitations

The four virtual networks are configured, but OPNsense has not yet been installed.

Therefore:

- Inter-zone routing is not yet implemented.
- Firewall policies are not yet enforced.
- Internet access through OPNsense is not yet operational.
- DHCP and DNS services for the internal networks remain to be configured.

Host virtual adapters are enabled, meaning the Windows host can potentially communicate with the internal networks. This must be considered in the security design.

## 7. Existing VMware Environment

The existing VMnet8 NAT network is retained for upstream connectivity.

Other pre-existing VMware networks are preserved and are not repurposed for SENTINEL.

## 8. Next Implementation Phase

Deploy OPNsense with five virtual network adapters:

1. WAN - VMnet8
2. Management - VMnet2
3. Servers - VMnet3
4. Office - VMnet4
5. SOC - VMnet9

After installation, verify interface mapping, routing, firewall policies and connectivity.
