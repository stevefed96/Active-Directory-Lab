
# Active Directory User and Group Administration

## Objective

Practice common IT support and Identity and Access Management (IAM) tasks by creating and managing Active Directory users, Organizational Units (OUs), and security groups.

This exercise simulates employee onboarding, departmental access management, password resets, and account offboarding in a Windows domain environment.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2025 |
| Domain Controller | DC01 |
| Active Directory Domain | ad.lab.test |
| Management Tool | Active Directory Users and Computers (ADUC) |
| Command-Line Tool | Windows PowerShell |

## 1. Create Organizational Units

Opened Active Directory Users and Computers and created three Organizational Units under the ad.lab.test domain:

- Lab-Users
- Lab-Computers
- Lab-Groups

Enabled protection against accidental deletion when creating the OUs.

### Purpose

Organizational Units provide a structured way to organize Active Directory objects, delegate administrative tasks, and apply Group Policy.

The three OUs separate employee accounts, workstations, and security groups from the default Active Directory containers.

### Verification

Confirmed that all three OUs appeared beneath the domain in Active Directory Users and Computers.

![Active Directory OU Structure](../screenshots/active-directory-ou-structure.png)

## 2. Create Employee Accounts

Created three fictional employee accounts inside Lab-Users to simulate a small organization.

| Employee | Username | Department |
|---|---|---|
| John Smith | jsmith | IT |
| Sarah Johnson | sjohnson | Finance |
| Michael Brown | mbrown | Sales |

Configured temporary passwords and required password changes at the next logon.

### Verification

Confirmed that the user accounts appeared inside Lab-Users.

![Active Directory User Accounts](../screenshots/ad-test-user-accounts.png)

Used PowerShell to retrieve account information:

`Get-ADUser -Identity jsmith | Select-Object Name, SamAccountName, Enabled, DistinguishedName`

This command retrieves the user's name, account identifier, enabled status, and location within Active Directory.

## 3. Create Departmental Security Groups

Created three Global Security groups inside Lab-Groups:

- SG-IT
- SG-Finance
- SG-Sales

### Purpose

Security groups allow administrators to manage access for multiple users without configuring permissions separately for each individual.

Using departmental groups supports group-based access control and simplifies onboarding and offboarding.

### Verification

Confirmed the security groups appeared inside Lab-Groups.

![Active Directory Security Groups](../screenshots/ad-security-groups.png)

## 4. Assign Group Memberships

Assigned each employee to the appropriate departmental security group.

| Employee | Security Group |
|---|---|
| John Smith | SG-IT |
| Sarah Johnson | SG-Finance |
| Michael Brown | SG-Sales |

Used the Members tab in each group's properties to configure membership.

### PowerShell Verification

Executed the following commands:

`Get-ADGroupMember -Identity "SG-IT"`

`Get-ADGroupMember -Identity "SG-Finance"`

`Get-ADGroupMember -Identity "SG-Sales"`

Confirmed that each group contained the intended user account.

![PowerShell Group Membership Verification](../screenshots/ad-group-membership-powershell.png)

### Technical Explanation

Get-ADGroupMember retrieves members of an Active Directory group.

This command is useful when investigating access problems or verifying that employees belong to the correct security groups.

Group membership alone does not grant access to resources. Permissions must also be configured on the resources.

## 5. Reset an Employee Password

### Scenario

Sarah Johnson from Finance reported that she had forgotten her password.

### Implementation

1. Located Sarah Johnson in Lab-Users.
2. Right-clicked her account and selected Reset Password.
3. Assigned a new temporary password.
4. Selected User must change password at next logon.
5. Confirmed the password reset completed successfully.

### Security Considerations

In a production environment, help desk personnel must verify a user's identity according to organizational procedures before resetting credentials.

Temporary passwords should be communicated through an approved secure channel.

The password reset was completed in Active Directory. An actual workstation sign-in test will be performed later in the lab.

## 6. Disable an Employee Account

### Scenario

Michael Brown left the organization, requiring his domain account to be disabled as part of offboarding.

### Implementation

1. Located Michael Brown in Lab-Users.
2. Right-clicked the account.
3. Selected Disable Account.
4. Confirmed the account was disabled.

### PowerShell Verification

Executed:

`Get-ADUser -Identity mbrown | Select-Object Name, SamAccountName, Enabled`

Verified that the Enabled property returned False.

![Disabled Account Verification](../screenshots/ad-account-disable-verification.png)

### Technical Explanation

Disabling an account prevents new domain authentication while preserving the account object and its group memberships.

Disabling accounts is often preferable to immediately deleting them during employee offboarding.

## 7. Re-enable an Employee Account

### Scenario

Simulated restoring Michael Brown's account following an authorized request.

### Implementation

1. Located Michael Brown in Lab-Users.
2. Right-clicked the disabled account.
3. Selected Enable Account.
4. Confirmed the account was re-enabled.

### PowerShell Verification

Executed:

`Get-ADUser -Identity mbrown | Select-Object Name, SamAccountName, Enabled`

Verified that the Enabled property returned True.

![Enabled Account Verification](../screenshots/ad-account-enable-verification.png)

### Technical Explanation

Re-enabling an account restores its ability to authenticate, subject to other account restrictions.

In a production environment, existing group memberships and permissions should be reviewed before restoring access.

## 8. Skills Practiced

Through these exercises, I gained hands-on experience with:

- Active Directory Organizational Unit management
- User account provisioning
- Security group creation and administration
- Group membership assignments
- PowerShell-based account verification
- Password resets
- Account disabling and re-enabling
- Employee onboarding and offboarding procedures
- Basic identity and access management principles

## 9. Lessons Learned

- Active Directory provides centralized management of user accounts and security groups.
- Organizational Units help structure directory objects and support delegated administration.
- Security groups simplify the management of departmental access.
- PowerShell provides an efficient way to verify account properties and group memberships.
- Account disabling preserves directory information while restricting authentication.
- Administrative actions should be verified rather than assumed successful.
- Proper identity verification and least-privilege practices are important when managing employee accounts.

## 10. Next Steps

- Configure departmental NTFS folder permissions.
- Verify authorized and unauthorized file access.
- Implement Group Policy Objects.
- Join a Windows 11 workstation to the domain.
- Test employee authentication and troubleshoot access issues.
