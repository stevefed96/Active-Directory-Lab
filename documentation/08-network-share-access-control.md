
# Network Share Access Control and Troubleshooting

## Objective

Configure departmental SMB network shares and enforce role-based access restrictions using Active Directory security groups and NTFS permissions.

Test authorized and unauthorized access from a domain-joined Windows 11 workstation.

Troubleshoot and resolve an access-denied issue caused by incorrect NTFS permissions.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Domain | ad.lab.test |
| Server OS | Windows Server 2025 |
| Client OS | Windows 11 Pro |
| File Location | C:\LabShares |
| Protocol | SMB |

### Security Groups

- SG-IT
- SG-Finance
- SG-Sales

### Test Accounts

- John Smith — jsmith — SG-IT
- Sarah Johnson — sjohnson — SG-Finance
- Michael Brown — mbrown — SG-Sales

## 1. Configure Departmental Network Shares

On DC01, configured SMB sharing for the following directories:

- `C:\LabShares\IT`
- `C:\LabShares\Finance`
- `C:\LabShares\Sales`

Enabled Advanced Sharing for each folder.

Configured departmental security groups with Change and Read share permissions.

Configured Administrators with Full Control.

Removed Everyone from each share's permissions list.

### Network Paths

- `\\DC01\IT`
- `\\DC01\Finance`
- `\\DC01\Sales`

### Technical Explanation

SMB allows computers to access shared folders across a network.

Windows evaluates both SMB share permissions and NTFS permissions when accessing shared files remotely.

The most restrictive applicable permissions determine effective access.

### Lab Architecture Note

For this isolated home lab, departmental SMB shares were hosted on DC01 for convenience. In a production environment, a dedicated file server would generally be preferable to separate file-sharing from domain controller responsibilities.

## 2. Test IT Department Access

Signed in to CLIENT01 using AD\jsmith.

Opened:

`\\DC01\IT`

Successfully created IT-Access-Test.txt.

![IT Share Access](../screenshots/client01-it-share-access.png)

Next, signed in using AD\sjohnson.

Attempted to open the IT share.

Result: Access Denied.

![IT Access Denied](../screenshots/client01-it-share-access-denied.png)

This confirmed that IT access was restricted to the authorized security group.

## 3. Troubleshoot Finance Share Access

### Problem

Sarah Johnson belonged to SG-Finance but received Access Denied when attempting to access:

`\\DC01\Finance`

### Investigation

Verified Sarah's identity and group membership using:

`whoami`

`whoami /groups`

Confirmed that Sarah's security token included SG-Finance.

On DC01, examined the Finance share permissions using:

`Get-SmbShareAccess -Name Finance`

Confirmed SG-Finance had Change access.

Next, examined NTFS permissions:

`icacls C:\LabShares\Finance`

### Root Cause

The SG-Finance group was missing from the Finance folder's NTFS permissions.

Although the network share allowed the group access, the NTFS permissions did not grant the necessary folder access.

### Comparison With Earlier Testing

During the initial NTFS configuration and Effective Access testing documented in [Section 05](05-ntfs-permissions.md), the Finance permissions appeared to be correctly configured. However, during subsequent SMB testing, the `icacls` output showed that the `SG-Finance` entry was missing.

The missing permission explained Sarah Johnson's access-denied result. The exact reason it was absent during later testing was not established. Restoring Modify permissions resolved the issue without granting unauthorized access.

![Finance Permissions Before Fix](../screenshots/finance-ntfs-permissions-before-fix.png)

### Resolution

Opened the Finance folder's Security properties.

Added SG-Finance and granted Modify permissions.

Verified the corrected permissions using:

`icacls C:\LabShares\Finance`

![Finance Permissions Fixed](../screenshots/finance-ntfs-permissions-fixed.png)

### Verification

Signed in to CLIENT01 as AD\sjohnson.

Successfully accessed the Finance share and created Finance-Access-Test.txt.

![Finance Access Successful](../screenshots/client01-finance-share-access.png)

Signed in as AD\jsmith and attempted to access the Finance share.

Result: Access Denied.

![Finance Access Denied](../screenshots/client01-finance-share-access-denied.png)

The issue was resolved without granting unauthorized access.

## 4. Configure and Test Sales Share

Configured the Sales SMB share and verified SG-Sales had NTFS Modify permissions.

Signed in to CLIENT01 using AD\mbrown.

Opened:

`\\DC01\Sales`

Successfully created Sales-Access-Test.txt.

![Sales Share Access](../screenshots/client01-sales-share-access.png)

Tested access using John Smith and Sarah Johnson.

Both users were denied access.

![Sales Access Denied](../screenshots/client01-sales-share-access-denied.png)

## 5. Final Access Control Test Results

| User | IT | Finance | Sales |
|---|---|---|---|
| John Smith | Allowed | Denied | Denied |
| Sarah Johnson | Denied | Allowed | Denied |
| Michael Brown | Not tested | Not tested | Allowed |

All performed tests produced the expected results.

## 6. Skills Practiced

- SMB file sharing
- NTFS permission administration
- Active Directory security groups
- Role-based access control (RBAC)
- Least-privilege access management
- Windows domain authentication
- Troubleshooting Access Denied errors
- PowerShell SMB administration
- icacls permission inspection
- Verifying security group membership
- Documenting technical incidents

## 7. Lessons Learned

- Share permissions and NTFS permissions are separate security controls.
- Correct Active Directory group membership does not guarantee resource access.
- A missing NTFS Allow permission can prevent access despite correct SMB share permissions.
- whoami /groups helps verify the security groups in a user's current logon session.
- Get-SmbShareAccess helps inspect SMB share permissions.
- icacls helps inspect NTFS permissions.
- Testing authorized and unauthorized users helps verify least-privilege access.
- Effective troubleshooting requires identifying the root cause before changing permissions.

## 8. Related Lab Work

Following these network-share access tests, authentication events and Kerberos auditing were investigated in [Section 09 — Security Event Log Analysis](09-security-event-log-analysis.md).
