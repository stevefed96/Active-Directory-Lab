
# NTFS Folder Permissions and Group-Based Access Control

## Objective

Configure and test NTFS folder permissions in a Windows Server 2025 Active Directory environment.

This exercise simulates departmental access management in an organization and demonstrates how security groups can be used to enforce the principle of least privilege.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2025 |
| Domain Controller | DC01 |
| Active Directory Domain | ad.lab.test |
| Folder Location | C:\LabShares |
| File System | NTFS |
| Management Tools | File Explorer, Active Directory Users and Computers |

## 1. Create Departmental Folders

Created a folder named `LabShares` on the C: drive.

Inside `C:\LabShares`, created three departmental folders:

- IT
- Finance
- Sales

Each folder represents a department requiring access to its own resources.

![Departmental Folder Structure](../screenshots/ad-department-folders.png)

## 2. Configure Finance Folder Permissions

Navigated to:

`C:\LabShares\Finance`

Opened Properties → Security → Advanced.

### Configuration Steps

1. Disabled permission inheritance.
2. Converted inherited permissions into explicit permissions.
3. Retained SYSTEM and Administrators with Full Control.
4. Retained the CREATOR OWNER entry.
5. Removed broad user permissions that would provide unintended access.
6. Added the SG-Finance security group.
7. Assigned SG-Finance Modify permission.
8. Applied the permissions to the folder, subfolders, and files.

### Permission Structure

| Principal | Permission |
|---|---|
| SYSTEM | Full Control |
| Administrators | Full Control |
| SG-Finance | Modify |
| CREATOR OWNER | Retained special inherited-object permissions |

![Finance Folder Permissions](../screenshots/ad-finance-folder-permissions.png)

### Technical Explanation

NTFS permissions control access to files and folders on NTFS volumes.

Modify permission generally allows users to read, create, change, and delete files without automatically granting permission to change the folder's access control list.

By assigning permissions to SG-Finance rather than individual users, administrators can manage departmental access through Active Directory group membership.

## 3. Verify Finance Folder Access

Used the Effective Access tab in Advanced Security Settings to evaluate permissions for individual domain users.

### Sarah Johnson — Authorized User

Sarah belongs to SG-Finance.

Evaluated her effective permissions on:

`C:\LabShares\Finance`

Confirmed that her account received the expected file access through group membership.

![Sarah Finance Effective Access](../screenshots/finance-sarah-effective-access.png)

### Michael Brown — Unauthorized User

Michael belongs to SG-Sales.

Evaluated his permissions on the Finance folder.

Verified that he did not have ordinary read or write access to Finance resources.

![Michael Finance Effective Access](../screenshots/finance-michael-effective-access.png)

### Troubleshooting Observation

During the initial permission review, the Effective Access window was opened for the parent folder, C:\LabShares, rather than the Finance subfolder.

Corrected the folder selection and repeated the access evaluation.

This demonstrated the importance of verifying the exact resource being tested when investigating permission issues.

## 4. Configure IT Folder Permissions

Navigated to:

`C:\LabShares\IT`

Repeated the permission configuration process:

1. Disabled inheritance and converted inherited entries into explicit entries.
2. Retained required system and administrative permissions.
3. Removed broad user access.
4. Assigned Modify permission to SG-IT.
5. Applied the configuration.

![IT Folder Permissions](../screenshots/ad-it-folder-permissions.png)

Used Effective Access to compare John Smith's authorized access with Sarah Johnson's restricted access.

## 5. Configure Sales Folder Permissions

Navigated to:

`C:\LabShares\Sales`

Repeated the configuration process, assigning Modify permission to SG-Sales.

![Sales Folder Permissions](../screenshots/ad-sales-folder-permissions.png)

Verified that Michael Brown received the expected permissions through SG-Sales.

![Michael Sales Effective Access](../screenshots/sales-michael-effective-access.png)

## 6. Access Control Summary

| Folder | Authorized Group | Assigned Permission |
|---|---|---|
| IT | SG-IT | Modify |
| Finance | SG-Finance | Modify |
| Sales | SG-Sales | Modify |

Departmental access was configured using Active Directory security groups instead of assigning individual user permissions.

## 7. Security Concepts Demonstrated

### Principle of Least Privilege

Users should receive only the permissions necessary to perform their responsibilities.

### Group-Based Access Control

Access can be managed through security group membership, simplifying administration when employees join, leave, or change departments.

### Permission Inheritance

NTFS permissions can be inherited from parent folders. Disabling inheritance allows specific folders to maintain their own access control entries.

### Effective Access

The Effective Access tool helps administrators evaluate the permissions a particular account has on a resource.

### CREATOR OWNER

CREATOR OWNER is a special Windows security identity that can grant permissions to users who create objects within a folder, depending on how the permission entry is configured.

## 8. Verification Scope and Follow-Up

The initial Effective Access checks were performed directly on DC01 before the departmental folders were configured as SMB network shares.

These checks evaluated NTFS permissions but did not demonstrate end-to-end network access from a domain-joined workstation.

During later SMB testing, Sarah Johnson encountered an access-denied error when attempting to open the Finance share.

Further investigation revealed that the `SG-Finance` group was missing from the folder's NTFS permissions at that time. The permission entry was restored, and successful access was verified from CLIENT01.

The reason for the discrepancy between the earlier permission checks and subsequent testing was not established.

The completed investigation and network access tests are documented in [Section 08 — Network Share Access Control and Troubleshooting](08-network-share-access-control.md).

## 9. Skills Practiced

- NTFS file and folder permissions
- Active Directory security group integration
- Permission inheritance management
- Group-based access control
- Least-privilege configuration
- Effective Access analysis
- Windows file-system administration
- Access troubleshooting

## 10. Lessons Learned

- Group-based permissions simplify access management.
- NTFS permissions determine access to local file-system resources.
- Inherited permissions can unintentionally provide broader access.
- Effective Access helps verify whether intended security restrictions are working.
- The exact folder being tested must be confirmed during troubleshooting.
- Security configurations should be validated rather than assumed correct.

## 11. Subsequent Lab Work

The following exercises were completed after these initial NTFS permission checks:

- [Group Policy deployment and verification](06-group-policy.md)
- [Windows 11 client deployment and domain integration](07-windows-client-setup.md)
- [SMB share access control and troubleshooting](08-network-share-access-control.md)
- [Windows security event log analysis](09-security-event-log-analysis.md)
