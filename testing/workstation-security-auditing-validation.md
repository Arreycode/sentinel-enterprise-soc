# SENTINEL - Workstation Security Auditing Validation

**Project:** SENTINEL
**Component:** Windows Advanced Audit Policy
**GPO:** SENTINEL - Workstation Audit Policy
**Scope:** SENTINEL/Workstations
**Test workstation:** SENTINEL-W11
**Domain:** sentinel.local
**Test date:** 26 December 2026
**Status:** Implemented and tested

## 1. Objective

This document describes the implementation and validation of centralized Windows security auditing on SENTINEL domain workstations.

The objective is to record security-relevant activities, including authentication attempts, process creation, account management, security group modifications and changes to the audit configuration.

These events provide security evidence for subsequent monitoring and investigation through the SENTINEL SOC.

## 2. Group Policy Implementation

A dedicated Group Policy Object was created:

`SENTINEL - Workstation Audit Policy`

The GPO is linked to:

`sentinel.local/SENTINEL/Workstations`

**Security filtering:** Authenticated Users.

The policy uses Advanced Audit Policy Configuration to define which security activities Windows records.

The following effective settings were verified on SENTINEL-W11:

| Audit category | Subcategory | Effective setting |
|---|---|---|
| Logon/Logoff | Logon | Success and Failure |
| Logon/Logoff | Logoff | Success |
| Logon/Logoff | Account Lockout | Success |
| Logon/Logoff | Special Logon | Success |
| Logon/Logoff | Other Logon/Logoff Events | Success and Failure |
| Account Management | User Account Management | Success and Failure |
| Account Management | Security Group Management | Success |
| Detailed Tracking | Process Creation | Success |
| Policy Change | Audit Policy Change | Success and Failure |
| Account Logon | Credential Validation | Success and Failure |

The Group Policy setting below was also enabled:

`Computer Configuration > Policies > Administrative Templates > System > Audit Process Creation > Include command line in process creation events`

This adds process command-line information to Event ID 4688.

## 3. Effective Policy Verification

After applying Group Policy, the following commands were executed on SENTINEL-W11:

```powershell
gpupdate /force
```

```powershell
auditpol /get /category:*
```

The effective audit configuration was checked against the workstation's Group Policy results.

The following command was also used to inspect individual audit subcategories:

```powershell
auditpol /get /subcategory:"Account Lockout"
```

**Verified result:**

```text
Account Lockout    Success
```

Account Lockout auditing was therefore documented as Success, not Failure.

Failed password attempts were independently validated through Logon auditing.

## 4. Security Event Validation

The following tests were performed on SENTINEL-W11.

### 4.1 Authentication Monitoring

**Event ID 4624 - Successful logon**

A successful service logon was observed with Logon Type 5.

A separate successful workstation unlock was also observed with Logon Type 7.

These events confirm successful logon auditing. The observed service logon was not treated as an interactive user sign-in.

**Event ID 4625 - Failed logon**

An unsuccessful interactive logon attempt was generated.

Observed details included:

- Account: Administrator
- Logon Type: 2
- Failure reason: Unknown user name or bad password.
- Substatus: 0xC000006A
- Source address: 127.0.0.1

This confirmed that Windows recorded the failed password attempt.

### 4.2 Process Creation Monitoring

**Event ID 4688 - A new process has been created**

The following command was executed:

```powershell
Start-Process cmd.exe -ArgumentList "/c whoami"
```

The Security log recorded process creation events for:

- cmd.exe
- whoami.exe
- conhost.exe

The events contained process names, creator information and command-line details.

This confirmed process creation auditing and command-line logging.

### 4.3 User Account Management

**Event ID 4720 - A user account was created**

A temporary local account named `SOC-TestUser` was created.

The event identified:

- Subject: Administrator
- New account: SOC-TestUser
- Account domain: SENTINEL-W11

The account was configured to require a password before being removed.

**Event ID 4726 - A user account was deleted**

The temporary account was deleted.

The event identified:

- Subject: Administrator
- Target account: SOC-TestUser
- Account domain: SENTINEL-W11

Both events were successfully observed.

### 4.4 Security Group Management

A temporary local security group named `SOC-TestGroup` was created.

**Event ID 4732 - A member was added to a security-enabled local group**

The Administrator account was added to the temporary group.

**Event ID 4733 - A member was removed from a security-enabled local group**

The Administrator account was subsequently removed.

Both events identified `SOC-TestGroup` as the affected group.

### 4.5 Audit Policy Change Monitoring

**Event ID 4719 - System audit policy was changed**

A controlled test was performed by temporarily disabling successful Process Creation auditing.

The following command was executed:

```powershell
auditpol /set /subcategory:"Process Creation" /success:disable
```

Windows generated Event ID 4719.

The recorded event identified:

- Subject: Administrator
- Category: Detailed Tracking
- Subcategory: Process Creation
- Change: Success removed

After validation, the original configuration was restored:

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
```

The final verification confirmed:

```text
Process Creation    Success
```

The original auditing configuration was successfully restored.

## 5. Test Cleanup

The temporary test objects were removed after validation:

- SOC-TestUser was deleted.
- SOC-TestGroup was deleted.
- Administrator was removed from the temporary group before group deletion.
- Process Creation auditing was restored to Success.

No temporary test accounts or groups were intentionally retained.

## 6. Verified Security Events

| Event ID | Security activity | Validation |
|---|---|---|
| 4624 | Successful service logon and workstation unlock | Observed |
| 4625 | Failed interactive logon | Verified |
| 4688 | Process creation | Verified |
| 4720 | User account creation | Verified |
| 4726 | User account deletion | Verified |
| 4732 | Local group member added | Verified |
| 4733 | Local group member removed | Verified |
| 4719 | Audit policy modification | Verified |

## 7. Security Relevance

Centralized workstation auditing provides visibility into activities that could indicate misuse, unauthorized access or suspicious administrative behaviour.

The collected events can support:

- Authentication monitoring.
- Detection of repeated failed logon attempts.
- Investigation of newly created accounts.
- Monitoring of security group membership changes.
- Process execution investigations.
- Detection of attempts to weaken security auditing.

Event collection and centralized alerting are separate capabilities. The validation in this document confirms local Windows event generation, not yet centralized SOC ingestion or automated detection.

## 8. Scope and Limitations

This implementation validates selected Windows security auditing capabilities on SENTINEL-W11.

The tests do not establish that every Windows audit subcategory is configured or that every possible security event has been validated.

The following activities remain outside the scope of this validation:

- Centralized Windows event collection.
- SIEM ingestion and correlation.
- Automated security alert generation.
- Incident response automation.
- Validation across every workstation.

These capabilities will be addressed in subsequent SENTINEL SOC implementation phases.

## 9. Conclusion

The SENTINEL Workstation Audit Policy was implemented and its selected auditing capabilities were validated on SENTINEL-W11.

Windows successfully generated the tested security events, including authentication failures, process creation, account management, security group changes and audit policy modifications.

This establishes the workstation-level auditing foundation required for subsequent centralized security monitoring and detection.
