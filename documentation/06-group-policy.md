
# Group Policy Configuration and Verification

## Objective

Configure and deploy a Group Policy Object (GPO) to enforce workstation security settings in an Active Directory environment.

This exercise demonstrates centralized security management, Group Policy application, and verification on a domain-joined Windows 11 workstation.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Server OS | Windows Server 2025 |
| Client Workstation | CLIENT01 |
| Client OS | Windows 11 Pro |
| Domain | ad.lab.test |
| Organizational Unit | Lab-Computers |
| Group Policy Object | GPO-Workstation-Security |

## 1. Create the Group Policy Object

Opened Group Policy Management on DC01.

Navigated to:

Forest → Domains → ad.lab.test → Lab-Computers

Created a new GPO named:

`GPO-Workstation-Security`

Linked the GPO to the Lab-Computers Organizational Unit.

![GPO Creation](../screenshots/gpo-workstation-security-created.png)

### Technical Explanation

Group Policy allows administrators to centrally manage security and configuration settings across domain computers.

Linking a GPO to an Organizational Unit determines which objects can receive its settings, subject to policy filtering and inheritance.

## 2. Configure Workstation Inactivity Lock

Edited GPO-Workstation-Security.

Navigated to:

Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options

Selected:

`Interactive logon: Machine inactivity limit`

Enabled the policy setting and configured:

`600 seconds (10 minutes)`

![Inactivity Lock Configuration](../screenshots/gpo-inactivity-lock-policy.png)

### Security Purpose

Automatically locking inactive workstations reduces the risk of unauthorized access when employees leave their computers unattended.

## 3. Apply the GPO to CLIENT01

Joined CLIENT01 to the ad.lab.test domain and moved its computer account into Lab-Computers.

Opened an elevated Command Prompt on CLIENT01.

Executed:

`gpupdate /force`

The command completed successfully.

### Verify Applied Policies

Executed:

`gpresult /r /scope computer`

Confirmed that the following GPOs appeared under Applied Group Policy Objects:

- Default Domain Policy
- GPO-Workstation-Security

![Applied Group Policy Verification](../screenshots/client01-gpo-applied.png)

### Technical Explanation

The gpupdate command refreshes Group Policy settings.

The gpresult command displays policy application results, helping administrators verify which GPOs apply to a computer or user.

## 4. Verify Security Configuration

Opened Local Security Policy on CLIENT01 using:

`secpol.msc`

Navigated to:

Local Policies → Security Options

Confirmed that Interactive logon: Machine inactivity limit was configured to 600 seconds.

![Client Inactivity Policy](../screenshots/client01-inactivity-policy.png)

## 5. Test Policy Enforcement

### Test Procedure

1. Signed in to CLIENT01.
2. Left the workstation idle without keyboard or mouse activity.
3. Allowed approximately 10 minutes to pass.
4. Observed the workstation automatically lock.

### Result

**PASS — CLIENT01 automatically locked after approximately 10 minutes of inactivity.**

The test confirmed that the security setting was applied and produced the intended behavior.

## 6. Skills Practiced

- Group Policy Management
- Creating and linking GPOs
- Organizational Unit-based policy targeting
- Windows security configuration
- Group Policy refresh using gpupdate
- Policy verification using gpresult
- Local Security Policy inspection
- Security control testing

## 7. Lessons Learned

- Active Directory provides centralized management of workstation security settings.
- GPO links and computer OU placement affect policy application.
- Configuring a GPO does not automatically prove it has been applied.
- gpresult helps verify which policies a workstation receives.
- Testing actual workstation behavior provides additional evidence that the security setting is functioning.

## 8. Next Steps

- Complete Windows 11 workstation documentation.
- Practice domain-user authentication.
- Verify departmental file access using domain accounts.
- Investigate authentication and Group Policy events.
- Perform additional IT troubleshooting exercises.
