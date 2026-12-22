# SENTINEL – Active Directory Deployment

## 1. Overview

This document describes the deployment of Active Directory Domain Services (AD DS) in the SENTINEL enterprise security lab.

Active Directory provides centralized identity management, authentication, authorization and administration of users, computers and security groups.

The deployment uses Microsoft Windows Server 2022 as the first Domain Controller.

**Implementation status:** Deployed and initial verification completed.

## 2. Server Configuration

| Setting | Configuration |
|---|---|
| Virtual machine | SENTINEL-Windows-Server |
| Computer name | SENTINEL-DC01 |
| Operating system | Windows Server 2022 Datacenter Evaluation |
| CPU | 2 virtual CPU cores |
| Memory | 4 GB |
| Virtual disk | 60 GB |
| VMware network | VMnet3 (Servers) |
| Network adapter | Ethernet0 |

## 3. Network Configuration

The server uses a static IPv4 configuration.

| Setting | Value |
|---|---|
| IPv4 address | 10.10.20.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 10.10.20.1 |
| Preferred DNS | 10.10.20.10 |
| DHCP | Disabled |

The server uses its own IP address as its preferred DNS server because it hosts the Active Directory DNS service.

## 4. Active Directory Domain Design

| Setting | Value |
|---|---|
| Forest name | sentinel.local |
| Domain name | sentinel.local |
| NetBIOS name | SENTINEL |
| Domain Controller | SENTINEL-DC01 |
| Forest functional level | Windows Server 2016 |
| Domain functional level | Windows Server 2016 |
| DNS Server | Enabled |
| Global Catalog | Enabled |
| Read-only Domain Controller | Disabled |

A new forest was created because SENTINEL did not have an existing Active Directory domain.

## 5. Installation and Deployment

The following implementation steps were completed:

1. Installed Windows Server 2022 Datacenter Evaluation with Desktop Experience.
2. Renamed the server to SENTINEL-DC01.
3. Configured the static IPv4 address.
4. Configured the default gateway and preferred DNS address.
5. Installed the Active Directory Domain Services server role.
6. Installed the required AD DS management tools.
7. Selected the option to add a new forest.
8. Configured the root domain as sentinel.local.
9. Enabled DNS Server and Global Catalog.
10. Set the NetBIOS domain name to SENTINEL.
11. Retained the default AD DS database, log and SYSVOL paths.
12. Completed the prerequisite checks and promoted the server to a Domain Controller.
13. Restarted the server after promotion.

## 6. PowerShell Verification

The following commands were executed after deployment.

### 6.1 Verify the Active Directory domain

```powershell
Get-ADDomain
```

**Verified results:**

- DNSRoot: sentinel.local
- NetBIOSName: SENTINEL
- Forest: sentinel.local
- DomainMode: Windows2016Domain

### 6.2 Verify the Domain Controller

```powershell
Get-ADDomainController
```

**Verified results:**

- HostName: SENTINEL-DC01.sentinel.local
- Domain: sentinel.local
- IPv4Address: 10.10.20.10
- Enabled: True
- IsGlobalCatalog: True
- IsReadOnly: False

### 6.3 Verify Active Directory services

```powershell
Get-Service NTDS,DNS,Netlogon
```

**Verified results:**

| Service | Display name | Status |
|---|---|---|
| NTDS | Active Directory Domain Services | Running |
| DNS | DNS Server | Running |
| Netlogon | Netlogon | Running |

## 7. Infrastructure Design Notes

- SENTINEL-DC01 is the first Domain Controller in the forest.
- The server currently holds the Active Directory operations master roles.
- DNS is hosted on the Domain Controller to support domain name resolution and Active Directory service discovery.
- The server is located in the dedicated Servers network.
- OPNsense provides the network gateway and firewall enforcement.

## 8. Security Considerations

- The Domain Controller uses a static IP address.
- Domain DNS points to the internal DNS service.
- Administrative access should