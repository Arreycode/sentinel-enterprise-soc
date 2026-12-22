# SENTINEL – Virtual Network Adapter Configuration

## 1. Purpose

This document records the virtual network adapters used by SENTINEL, including their VMware network connections, MAC addresses, and corresponding OPNsense interfaces.

The purpose is to make the network configuration traceable and easier to troubleshoot.

## 2. Understanding the components

SENTINEL uses VMware Workstation to create an isolated virtual network environment.

The following terms are important:

- **Virtual network adapter (NIC):** The network interface assigned to a virtual machine. It allows the VM to send and receive network traffic.
- **VMnet:** A virtual network provided by VMware. It acts like a virtual switch connecting virtual machines and, where enabled, the Windows host.
- **MAC address:** A unique hardware address assigned to a network adapter. It helps identify the correct adapter.
- **OPNsense interface:** The network interface inside the firewall operating system. OPNsense assigns a role to each interface, such as WAN, Management, or Servers.

A virtual machine's network adapter connects to a VMware VMnet. OPNsense uses its own virtual adapters to connect to the different network segments.

## 3. OPNsense virtual machine

The OPNsense firewall has five virtual network adapters.

| VMware adapter | VMware network | OPNsense device | OPNsense role | MAC address |
|---|---|---|---|---|
| Adapter 1 | VMnet8 (NAT) | le0 | WAN | 00:0c:29:ed:46:87 |
| Adapter 2 | VMnet2 | le1 | Management (LAN) | 00:0c:29:ed:46:91 |
| Adapter 3 | VMnet3 | le2 | Servers (OPT1) | 00:0c:29:ed:46:9b |
| Adapter 4 | VMnet4 | le3 | Office (OPT2) | 00:0c:29:ed:46:a5 |
| Adapter 5 | VMnet9 | le4 | SOC (OPT3) | 00:0c:29:ed:46:af |

### 3.1 Interface identification

The adapter mapping was verified using MAC addresses.

This is important because interface names such as `le0` and `le1` should not be assigned to network roles based on assumptions.

The MAC addresses were compared with the virtual network adapter settings in VMware Workstation to establish the correct mapping.

### 3.2 OPNsense network addressing

| Interface | Network | Firewall gateway |
|---|---|---|
| WAN | 192.168.32.0/24 | VMware NAT gateway: 192.168.32.2 |
| Management | 10.10.10.0/24 | 10.10.10.1 |
| Servers | 10.10.20.0/24 | 10.10.20.1 |
| Office | 10.10.30.0/24 | 10.10.30.1 |
| SOC | 10.10.40.0/24 | 10.10.40.1 |

The WAN interface receives its address through DHCP from the VMware NAT network.

The four internal interfaces use static IPv4 addresses.

## 4. Windows Server virtual network adapter

The Windows Server virtual machine has one virtual network adapter.

| Property | Configuration |
|---|---|
| Virtual machine | SENTINEL-DC01 |
| VMware adapter | Adapter 1 |
| VMware network | VMnet3 (Host-only) |
| Network zone | Servers |
| MAC address | 00-0C-29-34-17-16 |
| IPv4 address | 10.10.20.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 10.10.20.1 |
| Preferred DNS | 10.10.20.10 |
| DHCP | Disabled (static configuration) |

The Windows Server virtual machine connects only to the Servers network.

Its default gateway is the OPNsense Servers interface. Windows Server also hosts Active Directory Domain Services and DNS for the `sentinel.local` domain.

## 5. Windows host virtual network adapters

The Windows 11 host has virtual network adapters that allow it to communicate with the internal VMware networks.

| VMware network | Host IPv4 address |
|---|---|
| VMnet2 – Management | 10.10.10.2 |
| VMnet3 – Servers | 10.10.20.2 |
| VMnet4 – Office | 10.10.30.2 |
| VMnet9 – SOC | 10.10.40.2 |

These are adapters on the Windows host. They are not additional adapters inside the Windows Server or OPNsense virtual machines.

The host adapters are useful for administration and connectivity testing. However, because the host is connected to multiple internal networks, host-based connectivity tests alone cannot prove that inter-zone firewall restrictions are working.

## 6. VMware network configuration

The four internal networks use Host-only networking.

| VMnet | Network type | Subnet | VMware DHCP |
|---|---|---|---|
| VMnet2 | Host-only | 10.10.10.0/24 | Disabled |
| VMnet3 | Host-only | 10.10.20.0/24 | Disabled |
| VMnet4 | Host-only | 10.10.30.0/24 | Disabled |
| VMnet9 | Host-only | 10.10.40.0/24 | Disabled |
| VMnet8 | NAT | 192.168.32.0/24 | VMware NAT configuration |

The four internal networks are separate VMware virtual networks. They are not configured as 802.1Q VLANs.

Each internal network has a dedicated OPNsense interface and subnet.

## 7. Security and design considerations

- Each internal security zone has its own VMware network.
- OPNsense provides routing and firewall policy enforcement between the internal networks.
- VMware DHCP is disabled on the four internal networks because IP addressing is managed separately.
- The Windows Server virtual machine is connected only to the Servers network.
- The Windows host has access to multiple internal networks through its VMware virtual adapters.
- Firewall restrictions must be tested using separate virtual machines connected to their intended networks. Testing only from the Windows host is insufficient to demonstrate segmentation.

## 8. Implementation status

| Component | Status |
|---|---|
| OPNsense five-adapter configuration | Implemented |
| OPNsense MAC-to-interface mapping | Verified |
| Four internal VMware networks | Implemented |
| Windows Server network adapter | Implemented |
| Windows Server static IPv4 configuration | Verified |
| Windows host virtual adapters | Configured |
| Windows 11 employee client adapter | Planned |
| Debian server adapter | Planned |
| Wazuh SOC server adapter | Planned |
| Full inter-zone segmentation testing | Pending |

## 9. Summary

The SENTINEL virtual network design uses separate VMware virtual networks for Management, Servers, Office, and SOC.

OPNsense connects to all four internal networks and the external VMware NAT network through five virtual adapters.

This provides the network foundation for implementing firewall policies, Active Directory, security monitoring, and controlled communication between security zones.