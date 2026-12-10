
# Windows 11 Client Setup and Active Directory Domain Integration

## Objective

Deploy a Windows 11 Pro workstation in Oracle VirtualBox, configure network connectivity, and join the workstation to an existing Active Directory domain.

This exercise demonstrates workstation deployment, IPv4 configuration, DNS troubleshooting, domain integration, and centralized computer management.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Client Operating System | Windows 11 Pro |
| Workstation Name | CLIENT01 |
| Domain Controller | DC01 |
| Active Directory Domain | ad.lab.test |
| Client IP Address | 192.168.50.20 |
| Domain Controller IP | 192.168.50.10 |
| Virtual Network | AD-LAB (Internal Network) |
| Client RAM | 4 GB |
| Client Processors | 2 |
| Virtual Disk | 80 GB |

## 1. Install Windows 11 Pro

Created a new virtual machine in Oracle VirtualBox.

Configured:
- Virtual machine name: CLIENT01
- Memory: 4096 MB
- Processors: 2
- Virtual hard disk: 80 GB
- EFI firmware and virtual TPM 2.0

Mounted the Windows 11 installation ISO and installed Windows 11 Pro.

Temporarily configured the virtual network adapter to use NAT to complete the Windows setup process.

Created a local administrator account named LabAdmin.

After installation, verified the computer name and operating system edition.

![Windows 11 Installation](../screenshots/client01-windows-installation.png)

### Technical Explanation

Windows 11 Pro supports joining traditional Active Directory domains, while Windows 11 Home does not.

The local administrator account allows workstation administration independently of Active Directory authentication.

## 2. Configure Virtual Networking

After Windows 11 installation, powered off CLIENT01 and changed its network adapter from NAT to Internal Network.

Selected the same virtual network used by DC01:

`AD-LAB`

This configuration allows the two virtual machines to communicate on an isolated network.

## 3. Assign Static IPv4 Configuration

Opened Network Connections using:

`ncpa.cpl`

Navigated to Ethernet Properties and configured Internet Protocol Version 4 (TCP/IPv4).

| Setting | Value |
|---|---|
| IPv4 Address | 192.168.50.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | None |
| Preferred DNS Server | 192.168.50.10 |

Verified the configuration using:

`ipconfig /all`

![Client Static IP Verification](../screenshots/client01-static-ip-verification.png)

### Technical Explanation

CLIENT01 and DC01 use addresses within the same IPv4 subnet.

The client uses DC01 as its preferred DNS server because Active Directory relies on DNS to locate domain controllers and authentication services.

## 4. Verify Network Connectivity

With both virtual machines running, opened Command Prompt on CLIENT01.

Executed:

`ping 192.168.50.10`

Confirmed successful ICMP replies from DC01.

![Client Connectivity Verification](../screenshots/client01-dc01-connectivity-test.png)

### Technical Explanation

Ping uses Internet Control Message Protocol (ICMP) to test whether a network destination responds.

Successful replies confirmed basic IP connectivity between CLIENT01 and DC01.

## 5. Verify DNS Resolution

Opened Command Prompt and queried the domain controller's hostname:

`nslookup dc01.ad.lab.test`

Confirmed that the hostname resolved to:

`192.168.50.10`

Next, queried Active Directory's domain controller service records:

`nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.lab.test 192.168.50.10`

Confirmed the SRV lookup identified:

`dc01.ad.lab.test`

![Client DNS Verification](../screenshots/client01-dns-verification.png)

### Technical Explanation

Active Directory clients rely on DNS service-location records to discover domain controllers.

Verifying these records before joining a domain helps identify DNS configuration problems that could prevent domain discovery.

## 6. Join CLIENT01 to Active Directory

Signed in to CLIENT01 using the local LabAdmin account.

Opened System Properties using:

`sysdm.cpl`

Navigated to:

Computer Name → Change → Member of → Domain

Entered the domain name:

`ad.lab.test`

Provided authorized domain Administrator credentials when prompted.

Windows confirmed successful domain joining.

Restarted CLIENT01 to complete the process.

## 7. Verify Domain Membership

After restarting, opened System Properties and verified:

- Full computer name: CLIENT01.ad.lab.test
- Domain: ad.lab.test

![Domain Membership Verification](../screenshots/client01-domain-membership-verification.png)

### Technical Explanation

Joining a workstation to Active Directory establishes its domain membership and creates a computer account in the directory.

The workstation can then participate in domain authentication and receive applicable Group Policy settings.

## 8. Organize CLIENT01 in Active Directory

On DC01, opened Active Directory Users and Computers.

Located CLIENT01 inside the default Computers container.

Moved the computer account into:

`Lab-Computers`

Confirmed CLIENT01 appeared in the designated Organizational Unit.

![Client OU Placement](../screenshots/client01-active-directory-ou.png)

### Technical Explanation

Placing workstations in Organizational Units allows administrators to organize computers and target them with Group Policy.

The Lab-Computers OU contains the custom GPO-Workstation-Security policy configured earlier in the project.

The policy's application and inactivity-lock behavior are documented separately in:

[Group Policy Configuration and Verification](06-group-policy.md)

## 9. Skills Practiced

- Windows 11 Pro installation
- Virtual machine configuration
- Local administrator account setup
- Virtual network configuration
- Static IPv4 addressing
- Windows DNS configuration
- Network connectivity verification
- DNS service record troubleshooting
- Active Directory domain joining
- Computer account administration
- Organizational Unit management

## 10. Lessons Learned

- Windows client editions have different domain-joining capabilities.
- Virtual machines must be connected to the correct network to communicate.
- Client DNS configuration is essential for Active Directory domain discovery.
- Ping and DNS queries test different aspects of network connectivity.
- Domain joining requires connectivity, DNS resolution, and authorized credentials.
- Organizing computer accounts into OUs supports centralized administration.

## 11. Next Steps

- Sign in using Active Directory domain user accounts.
- Configure departmental network shares.
- Test authorized and unauthorized file access.
- Investigate successful and failed authentication events.
- Complete Active Directory troubleshooting scenarios.
