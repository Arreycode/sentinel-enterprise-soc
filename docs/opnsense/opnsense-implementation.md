# SENTINEL – OPNsense Firewall Implementation

## 1. Overview

OPNsense is the central firewall and routing platform in the SENTINEL enterprise security lab.

It connects the different internal network segments, controls traffic between them and provides a central point for network security enforcement.

**Deployment status:** Installed and configured.

## 2. Virtual Machine Configuration

| Setting | Configuration |
|---|---|
| Virtual machine | SENTINEL-OPNsense-Firewall |
| Hypervisor | VMware Workstation Pro |
| Operating system | OPNsense 26.7 |
| CPU | 2 cores |
| Memory | 3 GB |
| Virtual disk | 20 GB |
| Installation type | UFS |

## 3. Virtual Network Adapter Assignments

OPNsense was configured with five virtual network adapters.

| VMware adapter | VMware network | OPNsense interface | Purpose |
|---|---|---|---|
| Adapter 1 | VMnet8 | WAN (le0) | External connectivity through NAT |
| Adapter 2 | VMnet2 | LAN (le1) | Management |
| Adapter 3 | VMnet3 | OPT1 (le2) | Servers |
| Adapter 4 | VMnet4 | OPT2 (le3) | Office |
| Adapter 5 | VMnet9 | OPT3 (le4) | SOC |

The interface assignments were verified using MAC addresses.

## 4. Interface IP Addressing

| Interface | Description | IP address | Subnet |
|---|---|---|---|
| WAN | External | 192.168.32.130 | /24 |
| LAN | Management | 10.10.10.1 | /24 |
| OPT1 | Servers | 10.10.20.1 | /24 |
| OPT2 | Office | 10.10.30.1 | /24 |
| OPT3 | SOC | 10.10.40.1 | /24 |

The WAN interface receives its address through VMware NAT DHCP. Internal interfaces use static addresses.

## 5. VMware Network Configuration

| VMware network | Type | Subnet | Purpose |
|---|---|---|---|
| VMnet8 | NAT | 192.168.32.0/24 | WAN |
| VMnet2 | Host-only | 10.10.10.0/24 | Management |
| VMnet3 | Host-only | 10.10.20.0/24 | Servers |
| VMnet4 | Host-only | 10.10.30.0/24 | Office |
| VMnet9 | Host-only | 10.10.40.0/24 | SOC |

VMware DHCP was disabled on the four internal networks. The Windows host virtual adapters were enabled.

## 6. Firewall Configuration

The internal interfaces use a restrictive firewall policy.

The Management interface has default LAN allow rules. The Servers, Office and SOC interfaces do not have unrestricted allow rules.

Specific ICMP rules were created to permit the Windows host to ping the corresponding OPNsense gateways.

An additional ICMP rule was created for the Windows Server:

- Source: 10.10.20.10
- Destination: SERVERS address
- Protocol: ICMP Echo Request
- Action: Pass
- Logging: Enabled

An HTTPS management rule was also created:

- Source: 10.10.20.10
- Destination: SERVERS address
- Protocol: TCP
- Destination port: 443
- Action: Pass
- Logging: Enabled

## 7. Connectivity Verification

The following connectivity tests were performed from the Windows Server.

### Gateway test

```powershell
ping 10.10.20.1
```

**Result:** Successful. Four packets received and zero lost.

### HTTPS connectivity test

```powershell
Test-NetConnection 10.10.20.1 -Port 443
```

**Result:** Successful.

```text
TcpTestSucceeded : True
```

## 8. Security Considerations

- Internal networks are separated into distinct VMware network segments.
- OPNsense provides routing and firewall enforcement between interfaces.
- Firewall access is granted through specific rules rather than unrestricted access.
- The Windows Server is permitted to access the firewall management interface over HTTPS.
- Firewall logging is enabled on the specific access rules.

**Note:** Full inter-zone isolation and security enforcement still require testing using separate VMs connected to their respective networks.

## 9. Implementation Status

| Component | Status |
|---|---|
| OPNsense installation | Completed |
| WAN configuration | Completed |
| Management interface | Completed |
| Servers interface | Completed |
| Office interface | Completed |
| SOC interface | Completed |
| Initial firewall rules | Completed |
| Windows Server gateway connectivity | Verified |
| HTTPS connectivity to gateway | Verified |
| Full inter-zone security testing | Pending |

## 10. Next Steps

- Complete and verify inter-zone firewall policies.
- Deploy the Windows client in the Office network.
- Deploy the SOC monitoring server.
- Integrate network and endpoint telemetry with Wazuh.