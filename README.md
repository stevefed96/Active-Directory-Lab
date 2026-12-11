
# Active Directory Home Lab

**Project Status: Completed — Core Lab**

## Project Overview

This project documents the deployment, configuration, administration, and troubleshooting of a virtualized Windows Active Directory environment.

Using Windows Server 2025 and Windows 11 Pro in Oracle VirtualBox, I built an isolated domain environment to develop practical skills in Windows administration, identity and access management, network troubleshooting, Group Policy, and security event analysis.

The lab includes hands-on configuration, verification, and troubleshooting exercises, supported by screenshots and technical documentation.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | Oracle VirtualBox |
| Domain Controller | DC01 — Windows Server 2025 |
| Client Workstation | CLIENT01 — Windows 11 Pro |
| Active Directory Domain | ad.lab.test |
| Virtual Network | AD-LAB (Internal Network) |
| Domain Controller IP | 192.168.50.10 |
| Client IP | 192.168.50.20 |
| Domain Services | Active Directory Domain Services (AD DS), DNS |

## Technical Accomplishments

### 1. Windows Server and Active Directory Deployment

- Installed and configured Windows Server 2025.
- Deployed Active Directory Domain Services and DNS.
- Promoted DC01 to a domain controller for `ad.lab.test`.
- Configured static IPv4 addressing and verified DNS service records.
- Joined a Windows 11 Pro workstation to the domain.

### 2. User and Group Administration

- Created Organizational Units for users, computers, and security groups.
- Created and managed domain user accounts.
- Configured departmental security groups: SG-IT, SG-Finance, and SG-Sales.
- Practiced password resets and disabling and re-enabling user accounts.
- Verified account information and group membership using PowerShell.

### 3. Group Policy Management

- Created and linked a custom Group Policy Object named `GPO-Workstation-Security`.
- Configured a 600-second workstation inactivity lock.
- Used `gpupdate` to refresh policy settings.
- Used `gpresult` to verify GPO application.
- Confirmed that CLIENT01 automatically locked after the configured inactivity period.

### 4. File Sharing and Access Control

- Configured departmental SMB network shares.
- Implemented NTFS and share permissions using Active Directory security groups.
- Tested authorized and unauthorized file access from CLIENT01.
- Verified that employees could access their assigned departmental resources while access by other departments was restricted.

### 5. Windows Security Event Analysis

- Investigated successful logon events (Event ID 4624).
- Investigated failed logon events (Event ID 4625).
- Examined Kerberos pre-authentication failures (Event ID 4771).
- Used Event Viewer to identify account and authentication activity.
- Inspected and configured Kerberos auditing using `auditpol`.
- Identified authentication failure codes and originating client addresses.

## Troubleshooting Highlights

### Case 1: Finance Share — Access Denied

**Problem:** A Finance department user was denied access to the Finance network share despite belonging to the appropriate Active Directory security group.

**Investigation:**
- Verified the user's identity and group membership using `whoami`.
- Inspected SMB share permissions with `Get-SmbShareAccess`.
- Inspected NTFS permissions with `icacls`.
- Identified missing NTFS permissions for the SG-Finance group.

**Resolution:** Granted the appropriate NTFS Modify permissions and verified that the authorized user could access and modify files.

**Validation:** Confirmed that an unauthorized IT department user remained unable to access the Finance share.

### Case 2: Missing Kerberos Authentication Failure Events

**Problem:** Event ID 4771 was not appearing in the domain controller's Security log after a controlled failed authentication attempt.

**Investigation:**
- Examined the Kerberos Authentication Service audit policy using `auditpol`.
- Discovered that only successful authentication events were being audited.

**Resolution:** Enabled failure auditing for the Kerberos Authentication Service.

**Validation:** Generated a new controlled authentication failure and confirmed Event ID 4771, including the account name, originating client IP address, and failure code `0x18`.

## Lab Documentation

Each section contains technical explanations, configuration procedures, verification steps, and supporting screenshots.

| Section | Documentation |
|---|---|
| 01 | [Windows Server Setup](documentation/01-windows-server-setup.md) |
| 02 | [Network Configuration](documentation/02-network-configuration.md) |
| 03 | [Active Directory Setup](documentation/03-active-directory-setup.md) |
| 04 | [User Administration](documentation/04-user-administration.md) |
| 05 | [NTFS Permissions](documentation/05-ntfs-permissions.md) |
| 06 | [Group Policy](documentation/06-group-policy.md) |
| 07 | [Windows Client Setup](documentation/07-windows-client-setup.md) |
| 08 | [Network Share Access Control](documentation/08-network-share-access-control.md) |
| 09 | [Security Event Log Analysis](documentation/09-security-event-log-analysis.md) |

## Technologies and Tools

- Windows Server 2025
- Windows 11 Pro
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- DNS
- Group Policy Management Console (GPMC)
- Active Directory Users and Computers (ADUC)
- PowerShell
- Windows Event Viewer
- SMB File Sharing
- NTFS Permissions
- Windows Security Auditing

## Skills Demonstrated

- Windows Server administration
- Active Directory administration
- User account provisioning and management
- Identity and access management (IAM) fundamentals
- Security group administration
- DNS and network troubleshooting
- Group Policy configuration and verification
- File system access control
- Authentication troubleshooting
- Windows security event investigation
- Technical documentation and problem resolution

## Future Enhancements

Potential extensions to this lab include:

- Automating user provisioning and account management with PowerShell.
- Investigating account lockouts and additional authentication scenarios.
- Forwarding Windows security events to a SIEM platform.
- Developing additional security monitoring and incident investigation scenarios.

These enhancements are outside the scope of the completed core lab.

## Conclusion

This project provided practical experience deploying, administering, securing, and troubleshooting a Windows Active Directory environment.

Beyond configuring core domain services, the lab emphasized validating security controls and investigating technical problems.

The completed exercises provide a foundation for IT support, system administration, identity and access management, and entry-level cybersecurity work.
