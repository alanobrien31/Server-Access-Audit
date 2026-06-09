# Windows Server Access Audit Script

## Overview

This PowerShell script audits who has access to a Windows Server both locally and through Remote Desktop Services (RDP). It provides visibility into local group memberships, logon rights assignments, active user sessions, and recent successful logons.

The script is intended for system administrators, security teams, and auditors who need to validate server access permissions and identify potential access paths granted through local configuration or Group Policy.

---

## Features

The script collects and displays the following information:

### 1. Local Group Memberships

Enumerates members of the following local groups:

* Administrators
* Remote Desktop Users
* Users

For each member, the script displays:

* Name
* Object Type
* Principal Source

---

### 2. User Rights Assignments

Extracts and resolves logon-related permissions from the local security policy.

The following rights are audited:

| User Right                        | Description                                  |
| --------------------------------- | -------------------------------------------- |
| SeInteractiveLogonRight           | Allow log on locally                         |
| SeDenyInteractiveLogonRight       | Deny log on locally                          |
| SeRemoteInteractiveLogonRight     | Allow log on through Remote Desktop Services |
| SeDenyRemoteInteractiveLogonRight | Deny log on through Remote Desktop Services  |

The script resolves:

* Well-known SIDs
* Standard Windows SIDs
* Local account names
* Built-in security principals

If a SID cannot be resolved, it is displayed as:

```text
<Unknown/Unable to resolve>
```

---

### 3. Active User Sessions

Displays currently logged-on users using:

```powershell
quser
```

This includes:

* Username
* Session Name
* Session ID
* Session State
* Idle Time
* Logon Time

---

### 4. Recent Successful Logons

Queries the Windows Security Event Log for the most recent successful logon events.

* Event ID: 4624
* Default: Last 20 events

The following details are displayed:

* Time Created
* Account Name
* Logon Type
* Workstation

---

## Requirements

### Operating System

Supported on:

* Windows Server 2016
* Windows Server 2019
* Windows Server 2022
* Windows 10/11 (Administrative Use)

### Permissions

The script must be executed from an elevated PowerShell session.

Run PowerShell as:

```text
Run as Administrator
```

### PowerShell Modules

Uses built-in cmdlets:

```powershell
Get-LocalGroupMember
Get-WinEvent
```

No additional modules are required.

---

## Usage

### Execute the Script

```powershell
.\ServerAccessAudit.ps1
```

### Example

```powershell
PS C:\Scripts> .\ServerAccessAudit.ps1
```

---

## Sample Output

```text
===============================
 SERVER ACCESS AUDIT SCRIPT
===============================

[1] LOCAL GROUP MEMBERSHIPS

Group: Administrators

Name                     ObjectClass PrincipalSource
----                     ----------- ---------------
DOMAIN\Admins            Group       ActiveDirectory
SERVER01\Administrator   User        Local

[2] USER RIGHTS ASSIGNMENTS (Logon Permissions)

SeRemoteInteractiveLogonRight :

*S-1-5-32-544 -> BUILTIN\Administrators
*S-1-5-32-555 -> BUILTIN\Remote Desktop Users

[3] CURRENTLY LOGGED-IN USERS

 USERNAME              SESSIONNAME        ID STATE

 Administrator         console             1 Active

[4] RECENT SUCCESSFUL LOGONS (Event ID 4624)

 TimeCreated           Account        LogonType
 -----------           -------        ---------
 2025-06-24 10:22:15  Administrator  10
```

---

## Notes

### Group Policy Considerations

Membership of local groups does not always determine access.

Users may receive logon permissions through:

* Group Policy Objects (GPOs)
* Domain Security Policies
* User Rights Assignments

Review both local group membership and User Rights Assignments to determine effective access.

---

### CLIUSR Account

The `CLIUSR` account is a local user account automatically created by the Windows Failover Clustering feature.

It is used internally by cluster services and may appear in audit results.

---

### Well-Known SID Reference

For additional SID definitions and Microsoft documentation:

https://learn.microsoft.com/en-us/windows/win32/secauthz/well-known-sids

---

## Cleanup

The script exports a temporary security policy file during execution:

```text
%TEMP%\secpol.cfg
```

The file is automatically removed when the script completes.

---

## Security Recommendations

When reviewing results:

* Verify only authorized users are members of Administrators.
* Review Remote Desktop Users membership carefully.
* Investigate unresolved SIDs.
* Confirm deny logon rights are configured appropriately.
* Review recent successful logons for unexpected accounts.
* Validate access granted through Group Policy.

---

## Version History

### Version 2.0

Author: Alan O'Brien
Email: [aobrien@ehs.com](mailto:aobrien@ehs.com)

Changes:

* Added User Rights Assignment auditing
* Added SID-to-name resolution
* Added well-known SID mappings
* Added active session reporting
* Added Security Event Log auditing
* Improved handling of local account names such as CLIUSR

---

## Disclaimer

This script is provided as-is without warranty. Always validate results against your organization's security policies and Active Directory configuration before making access-related decisions.
