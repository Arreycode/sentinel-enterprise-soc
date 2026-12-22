# SENTINEL – Virtual Machine Inventory

## 1. Overview

This document records the virtual machines used in the SENTINEL Enterprise Hybrid Security Operations Platform.

The environment is hosted on VMware Workstation Pro, with virtual machine files stored on an external SSD.

The lab simulates an enterprise network using separate infrastructure, server, office and security monitoring networks.

## 2. Hypervisor and Host Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Host operating system | Windows 11 Pro |
| Host processor | AMD Ryzen 7 5700U |
| Physical memory | 16 GB |
| VM storage location | External SSD |
| VM storage filesystem | NTFS |

## 3. Virtual Machine Inventory

### 3.1 SENTINEL-OPNsense-Firewall

| Setting | Configuration |
|---|---|
| Purpose | Firewall and network routing |
| Operating system | OPNsense 26.7 |
| CPU | 2 virtual cores |
| RAM | 3 GB |
| Virtual disk | 20 GB |
| Network adapters | 5 |
| Storage location | Virtual-Machines/OPNsense |

### 3.2 SENTINEL-Windows-Server

| Setting | Configuration |
|---|---|
| Purpose | Active Directory and DNS |
| Hostname | SENTINEL-DC01 |
| Operating system | Windows Server 2022 Datacenter Evaluation |
| CPU | 2 virtual cores |
| RAM | 4 GB |
| Virtual disk | 60 GB |
| Network adapters | 1 |
| Storage location | Virtual-Machines/Windows-Server |

## 4. Virtual Network Adapter Mapping

### OPNsense

| VMware adapter | VMnet | OPNsense interface | Network |
|---|---|---|---|
| Adapter 1 | VMnet8 | le0 (WAN) | NAT |
| Adapter 2 | VMnet2 | le1 (LAN) | Management |
| Adapter 3 | VMnet3 | le2 (OPT1) | Servers |
| Adapter 4 | VMnet4 | le3 (OPT2) | Office |
| Adapter 5 | VMnet9 | le4 (OPT3) | SOC |

### Windows Server

| Setting | Configuration |
|---|---|
| Virtual adapter | Ethernet0 |
| VMware network | VMnet3 |
| Network type | Host-only |
| MAC address | 00-0C-29-34-17-16 |
| IPv4 address | 10.10.20.10 |
| Default gateway | 10.10.20.1 |
| DNS server | 10.10.20.10 |

## 5. Storage and Isolation

- Virtual machines are stored on the external SSD.
- Virtual disks use dynamically allocated storage.
- Internal VMware networks are configured as separate host-only network segments.
- The WAN interface uses VMware NAT.
- Virtual machine files and installation media are excluded from Git version control.

## 6. Inventory Status

| Virtual machine | Purpose | Status |
|---|---|---|
| SENTINEL-OPNsense-Firewall | Firewall and routing | Operational |
| SENTINEL-Windows-Server | Active Directory and DNS | Operational |
| Windows 11 client | Office workstation | Planned for SENTINEL deployment |
| Debian server | Infrastructure services | Planned for SENTINEL deployment |
| Wazuh server | SIEM and security monitoring | Planned for deployment |

## 7. Notes

This inventory describes the current SENTINEL lab configuration. Resource allocations and network assignments will be updated as additional virtual machines are deployed and verified.