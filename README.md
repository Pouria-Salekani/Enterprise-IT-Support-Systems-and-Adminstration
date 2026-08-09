# Enterprise IT Support and Systems Administration 

Built a small-business IT environment using Microsoft Azure, Windows Server, Active Directory, Jira Service Management, Microsoft Entra ID, and Microsoft 365.

The lab focused on common entry-level IT support tasks: user administration, domain authentication, Group Policy, permissions, troubleshooting, ticketing, onboarding/offboarding, and Microsoft 365 administration. Furthermore, this lab is an extension of the lab done here: https://github.com/Pouria-Salekani/Active-Directory-Using-Azure.

---

## Table of Contents

- [Technologies](#technologies)
- [Environment](#environment)
- [Implementation](#implementation)
  - [1. Active Directory & Azure](#1-active-directory--azure)
  - [2. Users & Security Groups](#2-users--security-groups)
  - [3. Domain-Joined Workstation](#3-domain-joined-workstation)
  - [4. Group Policy](#4-group-policy)
  - [5. File Shares & Permissions](#5-file-shares--permissions)
- [Help Desk Scenarios](#help-desk-scenarios)
- [Jira Service Management](#jira-service-management)
- [Microsoft Entra ID & Microsoft 365](#microsoft-entra-id--microsoft-365)
- [Challenges & Troubleshooting](#challenges--troubleshooting)
- [Lab Limitations](#lab-limitations)

---

## Technologies

- Microsoft Azure
- Windows Server 2022
- Active Directory Domain Services
- DNS / DHCP
- Group Policy
- NTFS / SMB File Sharing
- Jira Service Management
- Microsoft Entra ID
- Microsoft 365 Admin Center
- Exchange Online
- Remote Desktop

---

## Environment

| System | Purpose |
| --- | --- |
| DC01 | Domain Controller, DNS, DHCP, file shares |
| CL01 | Windows Server 2022 domain-joined workstation |
| Jira Service Management | IT ticketing |
| Microsoft Entra ID | Cloud identity and access |
| Microsoft 365 | Users, licenses, groups, and mail |

**Domain:** `lab.local`

**Azure Network**

- VNet: `10.10.0.0/16`
- Server subnet: `10.10.10.0/24`
- Client subnet: `10.10.20.0/24`
- DC01: `10.10.10.4`

<img src="in-use-images/01-azure-vnet-subnets.png" width="600">

---

## Implementation

### 1. Active Directory & Azure

Deployed DC01 in Azure and configured:

- Active Directory Domain Services
- `lab.local` forest
- DNS
- Static private IP
- Remote administration

<img src="in-use-images/04-server-manager-domain-controller.png" width="600">

Created a separate `Company` OU structure:

```text
lab.local
└── Company
    ├── Users
    │   ├── IT
    │   ├── Sales
    │   └── Warehouse
    ├── Computers
    └── Groups
```

<img src="in-use-images/05-company-ou-structure.png" width="600">
---

### 2. Users & Security Groups

Created 9 users across IT, Sales, and Warehouse.

Created Global Security Groups:

- `GG_IT`
- `GG_Sales`
- `GG_Warehouse`

Users were assigned permissions through security groups instead of direct user permissions.

<img src="in-use-images/06-users-and-security-groups.png" width="400">

---

### 3. Domain-Joined Workstation

Deployed CL01 as a Windows Server 2022 Azure VM.

Configured CL01 to use DC01 for DNS:

```text
10.10.10.4
```
Verified DNS resolution and joined CL01 to the `lab.local` domain.

Confirmed the workstation could authenticate using Active Directory user accounts.

<img src="in-use-images/07-cl01-domain-joined.png" width="400">
---

### 4. Group Policy

Created a Group Policy Object named:

```text
Workstation Security Policy
```

Configured:

- Password-protected screen saver
- 15-minute inactivity timeout

Validated the policy on CL01 using:

```cmd
gpupdate /force
gpresult /r
```

`gpresult` confirmed that the policy was successfully applied to the domain user.

<img src="in-use-images/10-gpo-applied-to-domain-user.png" width="600">


---

### 5. File Shares & Permissions

Created departmental SMB shares on DC01:

```text
\\DC01\Sales
\\DC01\IT
\\DC01\Warehouse
```

Configured NTFS and share permissions using the corresponding Active Directory security groups:

- `GG_Sales` → Sales
- `GG_IT` → IT
- `GG_Warehouse` → Warehouse

Department users received **Modify** access to their own share while users outside the department were denied access.

For example, a Sales user was able to create, edit, and delete files in the Sales share but received **Access Denied** when attempting to open the IT share.

---

## Help Desk Scenarios

Performed common entry-level IT support tasks using the Active Directory environment.

### Password Reset

Reset John Heath's Active Directory password and verified successful authentication using the new credentials.

### Account Lockout

Configured the domain account lockout threshold to:

```text
5 invalid logon attempts
```

Generated repeated failed authentication attempts for `bjovi`, confirmed that the account became locked, unlocked the account through Active Directory Users and Computers, and verified successful authentication afterward.

### New Employee Onboarding

Created a new Warehouse employee:

```text
Name: Saul Goodman
Username: sgoodman
Department: Warehouse
```

Completed the following:

1. Created the Active Directory account
2. Assigned Warehouse account information
3. Added the user to `GG_Warehouse`
4. Verified domain authentication
5. Verified Warehouse share access
6. Confirmed Sales share access was denied

### Employee Offboarding

Simulated the departure of Sales employee `drooster`.

Completed the following:

1. Verified the user had access before offboarding
2. Disabled the Active Directory account
3. Removed the user from `GG_Sales`
4. Confirmed the account was inactive
5. Verified the user could no longer authenticate

### Temporary Department Access

Simulated a request for John Heath to temporarily access Warehouse resources.

Completed the following:

1. Verified Warehouse access was initially denied
2. Added `jheath` to `GG_Warehouse`
3. Cleared the existing network session
4. Reauthenticated the user
5. Verified Warehouse access
6. Removed `GG_Warehouse` afterward to restore least-privilege access

---

## Jira Service Management

Created an IT Service Management workspace and documented **7 resolved support tickets**.

| Ticket | Scenario |
| --- | --- |
| IS-1 | Password Reset |
| IS-2 | Account Lockout |
| IS-3 | DNS / Company Resource Access |
| IS-4 | New Employee Onboarding |
| IS-5 | Employee Offboarding |
| IS-6 | Department Access Request |
| IS-7 | Unauthorized File Share Access |

Each ticket included:

- User-reported problem
- Requested action
- Troubleshooting steps
- Actions taken
- Validation
- Final resolution

### Password Reset Ticket

Documented the password reset workflow from the original user request through Active Directory administration and successful authentication validation.

<img src="in-use-images/12-jira-password-reset-resolved.png" width="600">


### DNS Incident

CL01 was unable to locate internal company resources.

Troubleshooting was performed using:

```cmd
nslookup lab.local
ipconfig /all
```

The client was found to be using:

```text
8.8.8.8
```

instead of the internal Active Directory DNS server:

```text
10.10.10.4
```

The DNS configuration was corrected and validated using:

```cmd
nslookup lab.local
ping dc01.lab.local
```

<img src="in-use-images/13-jira-dns-incident-resolved.png" width="600">


### Resolved Ticket Queue

Created a dedicated Jira queue to display the completed support workload.

<img src="in-use-images/14-jira-ticket-activity.png" width="600">

---

## Microsoft Entra ID & Microsoft 365

Created representative cloud users for the same business environment and performed common Microsoft 365 administration tasks.

Cloud users included:

- John Heath
- Jimmy Turner
- Thomas Phill
- Saul Goodman

Configured and managed:

- User provisioning
- Microsoft 365 Business Standard licenses
- Password resets
- MFA
- Session revocation
- Sign-in blocking
- Microsoft 365 Groups
- Distribution lists
- Shared mailboxes

### Microsoft Entra ID Administration

Verified the cloud identities through Microsoft Entra ID and managed identity-related settings.

Performed:

- Password resets
- MFA administration
- Session revocation
- Administrative role assignment
- Sign-in blocking

### Least-Privilege Administration

Assigned Jimmy Turner the built-in:

```text
Helpdesk Administrator
```

role instead of granting Global Administrator privileges.

This provided help-desk administrative capabilities while following the principle of least privilege.

<img src="in-use-images/16-entra-helpdesk-admin-role.png" width="600">


### Microsoft 365 Groups

Created departmental Microsoft 365 Groups for:

- Sales
- IT
- Warehouse

These groups were used to organize cloud users and departmental collaboration.

### Shared Mailbox

Created an:

```text
IT Support
```

shared mailbox and delegated access to Jimmy Turner.

<img src="in-use-images/17-m365-shared-mailbox-delegation.png" width="600">


### Distribution List

Created a Warehouse distribution list for internal departmental communication.

External senders were not permitted to send messages to the list.

### Cloud User Offboarding

Simulated Microsoft 365 offboarding for Saul Goodman.

Completed:

1. Reset the user's password
2. Revoked active sessions
3. Removed the Microsoft 365 license
4. Blocked sign-in
5. Retained the account instead of immediately deleting it

This removed access while preserving the identity for administrative purposes.

---

## Challenges & Troubleshooting

### Windows DHCP in Azure

#### Problem

Installed the Windows DHCP Server role on DC01 and created a client scope for:

```text
10.10.20.0/24
```

However, CL01 continued receiving its IP configuration from Azure instead of DC01.

#### Investigation

Running:

```cmd
ipconfig /all
```

on CL01 showed that Azure's platform DHCP service was providing the IP address.

DC01 and CL01 were also located on separate Azure subnets:

```text
DC01 → 10.10.10.0/24
CL01 → 10.10.20.0/24
```

#### Root Cause

DHCP broadcast traffic does not automatically cross subnet boundaries.

A DHCP relay would be required for the Windows DHCP server on DC01 to provide leases to clients on the separate client subnet.

Azure also provides its own platform DHCP service to Azure virtual machines.

#### Resolution

Kept the Windows DHCP role and scope as part of the server configuration exercise but did not claim that DC01 issued CL01's lease.

CL01 continued using Azure DHCP for IP addressing while using DC01 for internal DNS.

#### Lesson Learned

Configuring a DHCP scope does not prove that clients are actually receiving leases from that server.

Client-side validation is required to determine the real DHCP source.

---

### Password Change During New User Onboarding

#### Problem

During Saul Goodman's onboarding, the following authentication test failed:

```cmd
net use \\DC01\Warehouse /user:LAB\sgoodman *
```

with:

```text
The user's password must be changed before signing in.
```

#### Root Cause

The newly created account had:

```text
User must change password at next logon
```

enabled.

The `net use` test was non-interactive and could not complete the required password-change process.

#### Resolution

Tested the user's actual access to the Sales folder using:

```cmd
dir \\DC01\Sales
```

The command returned:

```text
Access is denied.
```

This confirmed that Saul could connect to the server, but his Warehouse account did not have permission to access the Sales folder.

#### Lesson Learned

A correctly created account may still fail authentication if the sign-in method cannot satisfy an interactive requirement such as changing a temporary password.

---

### SMB Connection Did Not Prove Folder Access

#### Problem

While validating Saul Goodman's permissions, this command:

```cmd
net use \\DC01\Sales /user:LAB\sgoodman *
```

returned:

```text
The command completed successfully.
```

This initially appeared to indicate that the Warehouse user had access to the Sales share.

#### Investigation

Actual folder access was tested with:

```cmd
dir \\DC01\Sales
```

which returned:

```text
Access is denied.
```

#### Root Cause

`net use` successfully established an SMB connection but did not prove that the user was authorized to access the folder contents.

#### Resolution

Validated permissions by attempting to access the actual resource rather than relying only on the connection status.

The Sales share correctly denied access to the Warehouse user.

#### Lesson Learned

Successful authentication or connection establishment does not prove authorization.

Permissions should be validated against the actual resource.

---

### Incorrect DNS Configuration Prevented Domain Access

#### Problem

CL01 could not locate internal company systems or access domain resources by name.

#### Investigation

Ran:

```cmd
nslookup lab.local
ipconfig /all
```

The client was configured to use:

```text
8.8.8.8
```

instead of the internal Active Directory DNS server:

```text
10.10.10.4
```

#### Root Cause

The external DNS server did not contain the internal `lab.local` DNS records required to locate domain resources.

#### Resolution

Changed the preferred DNS server on CL01 back to:

```text
10.10.10.4
```

and cleared the DNS cache:

```cmd
ipconfig /flushdns
```

#### Verification

Validated the fix using:

```cmd
nslookup lab.local
ping dc01.lab.local
```

Internal name resolution and connectivity were restored.

#### Lesson Learned

DNS is a critical Active Directory dependency and should be one of the first settings checked when domain resources become unavailable.

---

## Lab Limitations

This project was created as a personal Azure and Microsoft 365 lab rather than a production enterprise environment.

- Azure platform DHCP issued CL01's actual IP lease. Windows DHCP was configured but did not serve CL01 because no DHCP relay was implemented between the server and client subnets.
- One Windows client VM was used due to Azure subscription and vCPU quota limits.
- Microsoft Intune was evaluated but device enrollment was not completed because automatic MDM enrollment required additional Microsoft Entra licensing.
  
These limitations are documented so the project accurately reflects what was configured and validated.
