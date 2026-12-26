\# Endpoint Firewall Validation



**Project:** SENTINEL

**Component:** Windows Defender Firewall

**Status:** Implemented and tested

**Test date:** 26 December 2026



\## 1. Objective



Validate the Windows Defender Firewall configuration deployed through Group Policy and confirm that unsolicited inbound TCP connections are blocked at the endpoint.



Testing covered two traffic sources: the physical Windows host and the Domain Controller.



\## 2. Policy Implementation



The firewall configuration was deployed through the following Group Policy Object:



`SENTINEL - Endpoint Firewall`



**Scope:** `SENTINEL/Workstations`



The GPO was confirmed as applied on `SENTINEL-W11` using `gpresult`.



\### Effective firewall configuration



| Setting | Domain | Private | Public |

|---|---|---|---|

| Firewall | Enabled | Enabled | Enabled |

| Default inbound | Block | Block | Block |

| Default outbound | Allow | Allow | Allow |

| Log dropped packets | Enabled | Enabled | Enabled |

| Log successful connections | Disabled | Disabled | Disabled |

| Maximum log size | 16,384 KB | 16,384 KB | 16,384 KB |



Effective settings were verified using:



```powershell

Get-NetFirewallProfile -PolicyStore ActiveStore |

Format-Table Name, Enabled, DefaultInboundAction,

DefaultOutboundAction, LogBlocked, LogAllowed,

LogMaxSizeKilobytes

```



\## 3. Test Environment



| System | IPv4 address | Network |

|---|---|---|

| Physical Windows host | 10.10.30.2 | Office |

| SENTINEL-DC01 | 10.10.20.10 | Servers |

| SENTINEL-W11 | 10.10.30.100 | Office |



A temporary TCP listener was started on `SENTINEL-W11` using port `8443`.



The listener provided a destination service for the connection tests. It did not create a firewall exception.



\## 4. Test Results



\### Test 1 – Physical host to Windows 11



**Source:** `10.10.30.2`

**Destination:** `10.10.30.100:8443`



Command executed on the physical host:



```powershell

Test-NetConnection -ComputerName 10.10.30.100 -Port 8443

```



**Observed result:**



```text

PingSucceeded    : False

TcpTestSucceeded : False

```



The Windows Defender Firewall log recorded:



```text

2026-12-26 14:56:29 DROP TCP 10.10.30.2 10.10.30.100 58523 8443

```



**Result:** Passed. The incoming TCP connection attempt was recorded as dropped by Windows Defender Firewall.



\### Test 2 – Domain Controller to Windows 11



**Source:** `10.10.20.10`

**Destination:** `10.10.30.100:8443`



A temporary, narrowly scoped OPNsense rule was configured on the SERVERS interface to permit TCP traffic from the Domain Controller to the Windows 11 test endpoint on port 8443.



The Windows Defender Firewall remained enabled.



The endpoint firewall log recorded:



```text

2026-12-26 15:09:14 DROP TCP 10.10.20.10 10.10.30.100 60611 8443

```



**Result:** Passed. The traffic was permitted by the temporary OPNsense rule and subsequently recorded as dropped by Windows Defender Firewall.



This demonstrates the independent enforcement of endpoint firewall controls after network-level permission was granted.



\## 5. Logging Verification



Firewall logging was inspected at:



```text

C:\\Windows\\System32\\LogFiles\\Firewall\\pfirewall.log

```



The log contained dropped TCP packets identifying:



\- Timestamp.

\- Source and destination IP addresses.

\- Protocol.

\- Source and destination ports.

\- Drop action.



The recorded TCP SYN packets provided evidence of incoming connection attempts being dropped.



\## 6. Cleanup and Verification



After testing:



\- The temporary OPNsense rule was deleted.

\- The temporary TCP listener was stopped.

\- Port 8443 was checked again.

\- No listening TCP connection remained on port 8443.



The original firewall configuration was retained.



\## 7. Conclusion



The tests confirmed that Windows Defender Firewall blocked the tested unsolicited inbound TCP connection attempts from both the local Office network and the Servers network.



The results demonstrate host-based firewall enforcement and its role as an additional security layer alongside OPNsense.



**Scope limitation:** These tests validate the selected TCP port and two tested traffic paths. They do not constitute a complete firewall security assessment or prove that every inbound service and inter-zone traffic policy has been validated.
