
# Windows Security Event Log Analysis

## Objective

Investigate successful and failed authentication events in a Windows Active Directory environment.

Use Windows Event Viewer and PowerShell to identify authentication activity, troubleshoot missing security logs, and verify Kerberos failure auditing.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Server OS | Windows Server 2025 |
| Client OS | Windows 11 Pro |
| Active Directory Domain | ad.lab.test |
| Domain User | jsmith |
| Client IP Address | 192.168.50.20 |
| Domain Controller IP | 192.168.50.10 |

## 1. Investigate Successful Logons — Event ID 4624

Signed in to CLIENT01 using the Active Directory account:

`AD\jsmith`

Opened Event Viewer using:

`eventvwr.msc`

Navigated to:

Windows Logs → Security

Filtered the Security log for Event ID 4624.

Located a successful authentication event associated with John Smith.

### Findings

- Event ID: 4624
- Account Name: jsmith
- Account Domain: AD
- Computer: CLIENT01.ad.lab.test
- Result: Successful logon

![Successful Logon Event](../screenshots/client01-successful-logon-event.png)

### Technical Explanation

Event ID 4624 records successful logons.

Security analysts use this event to investigate account activity and identify when logon sessions are established.

## 2. Investigate Failed Logons — Event ID 4625

Generated a controlled failed authentication attempt by entering an incorrect password for AD\jsmith.

Opened Event Viewer on CLIENT01 and filtered the Security log for Event ID 4625.

Investigated the unsuccessful authentication event.

![Failed Logon Event](../screenshots/client01-failed-logon-event.png)

### Technical Explanation

Event ID 4625 records failed logon attempts.

Failures can occur because of incorrect credentials, account restrictions, or other authentication problems.

A single failed login does not necessarily indicate malicious activity.

## 3. Investigate Kerberos Authentication — Event ID 4771

Opened Event Viewer on DC01.

Navigated to:

Windows Logs → Security

Filtered for Event ID 4771.

Initially, no matching events appeared.

Rather than repeatedly attempting authentication, investigated the domain controller's auditing configuration.

## 4. Troubleshoot Missing Kerberos Events

Opened an elevated PowerShell window on DC01.

Executed:

`auditpol /get /subcategory:"Kerberos Authentication Service"`

### Initial Finding

The policy showed:

`Kerberos Authentication Service: Success`

This confirmed that success auditing was configured, but failure auditing was not enabled.

### Resolution

Enabled failure auditing using:

`auditpol /set /subcategory:"Kerberos Authentication Service" /failure:enable`

Verified the configuration using:

`auditpol /get /subcategory:"Kerberos Authentication Service"`

### Result

The policy showed:

`Kerberos Authentication Service: Success and Failure`

![Kerberos Auditing Enabled](../screenshots/dc01-kerberos-auditing-enabled.png)

### Technical Explanation

Windows security auditing policies determine which security events the operating system records.

Without appropriate failure auditing, authentication failures might not appear in the expected event log.

This exercise changed the current audit policy directly on DC01. In production, centralized Group Policy management is preferable for consistent configuration.

## 5. Verify Kerberos Pre-Authentication Failure

After enabling failure auditing, generated one additional failed authentication attempt using AD\jsmith on CLIENT01.

Returned to DC01 and filtered the Security log for Event ID 4771.

Successfully located the matching event.

### Findings

| Field | Result |
|---|---|
| Event ID | 4771 |
| Account Name | jsmith |
| Client Address | 192.168.50.20 |
| Failure Code | 0x18 |

![Kerberos Authentication Failure](../screenshots/dc01-kerberos-preauthentication-failure.png)

### Technical Explanation

Event ID 4771 indicates that Kerberos pre-authentication failed.

Failure code 0x18 indicates invalid pre-authentication information, commonly caused by an incorrect password.

The Client Address field helped identify the workstation that generated the authentication request.

## 6. Security Analysis

The authentication failure was intentionally generated during testing.

The available evidence was consistent with the known lab activity:

- A known domain account was used.
- The request originated from CLIENT01.
- The failure occurred during a controlled incorrect-password test.
- The failure code was consistent with incorrect credentials.

### SOC Analyst Relevance

In a production environment, security analysts may correlate these events to investigate:

- Repeated failed authentication attempts
- Password guessing
- Account lockouts
- Unusual authentication sources
- Failed logons followed by successful access

A complete investigation requires examining activity patterns and additional context before concluding that an attack occurred.

## 7. Skills Practiced

- Windows Event Viewer
- Security log investigation
- Windows Event IDs 4624, 4625, and 4771
- Active Directory authentication
- Kerberos troubleshooting
- PowerShell administration
- Audit policy inspection using auditpol
- Security auditing configuration
- Authentication failure-code analysis
- Security event correlation
- Technical troubleshooting documentation

## 8. Lessons Learned

- Windows Event IDs identify specific categories of security activity.
- Successful and failed logons generate different events.
- Domain controllers and workstations record different aspects of authentication activity.
- Missing security events may indicate an auditing configuration problem.
- Audit policies should be verified before assuming an authentication event did not occur.
- Failure codes and client addresses provide important investigative context.
- Security events should be interpreted alongside known activity and surrounding evidence.

## 9. Conclusion

Successfully investigated Windows authentication events across a domain-joined workstation and Active Directory domain controller.

Identified and corrected missing Kerberos failure auditing.

Verified that a controlled incorrect-password attempt generated Event ID 4771 with the expected account, client address, and failure code.

This exercise demonstrated foundational Windows security monitoring and authentication troubleshooting skills applicable to IT support, IAM, and entry-level SOC analysis.
