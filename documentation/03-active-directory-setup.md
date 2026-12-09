
# Active Directory Domain Services Installation and Configuration

## Objective

Deploy Active Directory Domain Services (AD DS) on Windows Server 2025, promote DC01 to a domain controller, and verify that the domain and DNS services are functioning.

This environment will support future exercises involving user administration, authentication, Group Policy, and security monitoring.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Operating System | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| Server Name | DC01 |
| IPv4 Address | 192.168.50.10 |
| Network | AD-LAB (Internal Network) |
| Domain | ad.lab.test |
| NetBIOS Name | AD |
| Forest Functional Level | Windows Server 2025 |
| Domain Functional Level | Windows Server 2025 |

## 1. Install Active Directory Domain Services

Opened Server Manager and navigated to:

Manage → Add Roles and Features

Selected:
- Role-based or feature-based installation
- Destination server: DC01
- Active Directory Domain Services (AD DS)
- Required management features

Completed the installation wizard and confirmed the AD DS role was installed successfully.

![AD DS Role Installation](../screenshots/adds-role-installation.png)

## 2. Promote DC01 to a Domain Controller

After installing AD DS, selected "Promote this server to a domain controller."

### Deployment Configuration

Selected "Add a new forest" because this lab did not have an existing Active Directory domain.

Configured the root domain name:

`ad.lab.test`

### Domain Controller Options

- Forest functional level: Windows Server 2025
- Domain functional level: Windows Server 2025
- DNS Server: Enabled
- Global Catalog: Enabled
- Read-only Domain Controller: Disabled
- Directory Services Restore Mode (DSRM) password: Configured and stored securely

### Additional Configuration

- DNS delegation: Not configured
- NetBIOS domain name: AD
- Database location: Default
- Log file location: Default
- SYSVOL location: Default

Reviewed the configuration settings before installation.

![AD Domain Configuration](../screenshots/ad-domain-configuration.png)

## 3. Complete Domain Controller Promotion

Ran the prerequisite checks and confirmed that the server passed.

Completed the promotion process and restarted DC01.

After restarting, logged in using the domain Administrator account.

Opened Server Manager and confirmed that Active Directory Domain Services and DNS were present.

![Domain Controller Verification](../screenshots/domain-controller-verification.png)

## 4. Verify Active Directory with PowerShell

Opened Windows PowerShell and executed:

`Get-ADDomain`

The command successfully retrieved information about the Active Directory domain.

Verified the domain configuration, including:

- DNS domain name: ad.lab.test
- NetBIOS domain name: AD
- Domain controller: DC01

![PowerShell AD Domain Verification](../screenshots/ad-domain-powershell-verification.png)

### Technical Explanation

Get-ADDomain is a PowerShell cmdlet used to retrieve information about an Active Directory domain.

Successfully retrieving this information confirms that Active Directory domain information is accessible through the PowerShell Active Directory module.

## 5. Verify DNS Service Records

Active Directory relies on DNS to help computers locate domain controllers.

Executed the following PowerShell command:

`Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.ad.lab.test" -Type SRV`

The command returned an SRV record identifying:

- Domain controller: dc01.ad.lab.test
- IPv4 address: 192.168.50.10

![DNS SRV Record Verification](../screenshots/ad-dns-srv-verification.png)

### Technical Explanation

DNS SRV records identify servers providing specific network services.

The queried record allows clients to discover domain controllers offering LDAP services over TCP.

The successful DNS query confirms that the expected service-location record is available and that DC01's hostname resolves to its configured IP address.

## 6. Lessons Learned

Through this exercise, I gained hands-on experience with:

- Installing Windows Server roles and management tools.
- Deploying Active Directory Domain Services.
- Creating a new Active Directory forest and domain.
- Understanding domain and forest functional levels.
- Configuring DNS and Global Catalog services.
- Understanding the purpose of NetBIOS domain names.
- Using PowerShell to retrieve Active Directory information.
- Verifying DNS service-location records.

## 7. Next Steps

- Create Organizational Units (OUs).
- Provision and manage domain user accounts.
- Create departmental security groups.
- Configure group memberships and access controls.
- Implement Group Policy.
- Join a Windows client to the domain.
