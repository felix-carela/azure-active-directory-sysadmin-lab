# Azure Active Directory SysAdmin Lab

## Overview

This project demonstrates the deployment and administration of a Windows Server Active Directory environment hosted in Microsoft Azure.

The lab includes an Azure-hosted Windows Server domain controller, Active Directory Domain Services (AD DS), DNS, organizational units, domain users and security groups, Group Policy, and a domain-joined client virtual machine.

The environment was configured to simulate common System Administrator responsibilities such as deploying infrastructure, managing Active Directory users and groups, joining computers to a domain, applying Group Policy, configuring DNS, and securing Remote Desktop access.

---

## Technologies Used

- Microsoft Azure
- Windows Server 2025
- Active Directory Domain Services (AD DS)
- DNS
- Group Policy
- Windows Server Manager
- Windows 11 / Windows client administration
- Azure Virtual Networks
- Azure Network Security Groups
- Remote Desktop Protocol (RDP)
- PowerShell / Windows command-line tools

---

## Lab Environment

| Component | Configuration |
|---|---|
| Resource Group | `SysAdmin-Lab` |
| Virtual Network | `SysAdmin-VNet` |
| Server Subnet | `Servers` |
| Domain Controller | `DC01` |
| Active Directory Domain | `sysadminlab.local` |
| Client Computer | `CLIENT01` |
| DNS Server | `DC01` |
| Domain Controller Private IP | `10.0.1.4` |

---

# 1. Azure Infrastructure Deployment

I created the Azure infrastructure required to host the Active Directory environment.

The Windows Server virtual machine `DC01` was deployed in Azure and configured as the server that would later become the domain controller.

![DC01 Deployment](screenshots/DC01-Deployment-Complete.png)

To improve security, Remote Desktop access to the server was restricted using an Azure Network Security Group rather than leaving RDP open to all Internet addresses.

![Restricted RDP](screenshots/DC01-NSG-RDP-Restricted.png)

The domain controller was also configured with a static private IP address so that client computers could reliably use it as their DNS server.

![Static Private IP](screenshots/DC01-Static-Private-IP.png)

---

# 2. Active Directory Domain Services

I installed the Active Directory Domain Services role on `DC01`.

![AD DS Role](screenshots/DC01-Install-ADDS-Role.png)

After installing AD DS, I promoted `DC01` to a domain controller and created the new Active Directory forest:

`sysadminlab.local`

The prerequisite validation completed successfully before the server was promoted.

![AD DS Prerequisites](screenshots/DC01-ADDS-Prerequisites-Passed.png)

After the server restarted, I verified that `DC01` appeared under the **Domain Controllers** organizational unit in Active Directory Users and Computers.

![Domain Controller Verification](screenshots/DC01-Active-Directory-Domain-Controller.png)

---

# 3. DNS Configuration

DNS was installed alongside Active Directory Domain Services.

I verified that the `sysadminlab.local` forward lookup zone was created and that DNS records for the domain were available.

![DNS Forward Lookup Zone](screenshots/DC01-DNS-Forward-Lookup-Zone.png)

DNS is a critical component of Active Directory because domain clients use it to locate domain controllers and other Active Directory services.

---

# 4. Active Directory Organizational Structure

To organize the environment, I created several Organizational Units (OUs), including:

- `Lab-Users`
- `Lab-Groups`
- `Lab-Computers`

![Organizational Units](screenshots/AD-Organizational-Units.png)

I then created multiple domain user accounts for testing administrative tasks and domain authentication.

![Domain Users](screenshots/AD-Domain-User-Accounts.png)

Security groups were also created to demonstrate group-based administration and permissions management.

![Security Groups](screenshots/AD-Security-Groups.png)

---

# 5. Group Policy Configuration

I created a Group Policy Object named:

`User Security Policy`

The policy was linked to the `Lab-Users` OU so that users within that OU would automatically receive the configured restrictions.

![Group Policy](screenshots/GPO-User-Security-Policy.png)

This demonstrates centralized configuration management using Active Directory Group Policy.

---

# 6. CLIENT01 Deployment

A second Azure virtual machine named `CLIENT01` was deployed to act as a client computer in the Active Directory environment.

![CLIENT01 Deployment](screenshots/CLIENT01-Deployment-Complete.png)

Remote Desktop access to CLIENT01 was secured using an Azure Network Security Group rule.

![CLIENT01 RDP Security](screenshots/CLIENT01-RDP-Security-Rule.png)

The client was configured to use the domain controller `DC01` as its DNS server so that it could locate the `sysadminlab.local` Active Directory domain.

---

# 7. Joining CLIENT01 to the Domain

After configuring DNS, I joined `CLIENT01` to:

`sysadminlab.local`

The domain membership was then verified from the client.

![Domain Membership](screenshots/CLIENT01-Domain-Membership.png)

This confirmed communication between CLIENT01 and the domain controller.

---

# 8. Domain User Authentication

After joining the computer to the domain, I successfully authenticated to CLIENT01 using a domain user account.

![Domain User Login](screenshots/CLIENT01-Domain-User-Login.png)

This demonstrated that Active Directory authentication between CLIENT01 and DC01 was functioning correctly.

---

# 9. Group Policy Verification

I used the following command on CLIENT01 to verify which Group Policy Objects were being applied:

```powershell
gpresult /r
```

The results confirmed that the **User Security Policy** was successfully applied to the domain user from `DC01.sysadminlab.local`.

![Group Policy Applied](screenshots/CLIENT01-Group-Policy-Applied.png)

I also verified the policy by attempting to access a restricted Windows feature while signed in as the domain user.

Windows blocked the operation because of the Group Policy restriction.

![Group Policy Restriction](screenshots/CLIENT01-GPO-Control-Panel-Restriction.png)

This provided an end-to-end test showing that the policy configured on the domain controller was successfully delivered and enforced on the client computer.

---

# 10. Domain Controller Connectivity Test

Finally, I verified network communication between CLIENT01 and the domain controller.

![DC01 Connectivity Test](screenshots/CLIENT01-DC01-Connectivity-Test.png)

This confirmed that the client could communicate with the Active Directory infrastructure over the Azure virtual network.

---

## Skills Demonstrated

This project demonstrates hands-on experience with:

- Deploying Windows Server virtual machines in Azure
- Configuring Azure Virtual Networks and subnets
- Configuring Network Security Groups
- Restricting RDP access
- Configuring static private IP addressing
- Installing Active Directory Domain Services
- Promoting a Windows Server to a domain controller
- Creating and managing an Active Directory forest
- Configuring and verifying DNS
- Creating Organizational Units
- Managing Active Directory users and security groups
- Creating and linking Group Policy Objects
- Configuring client DNS settings
- Joining Windows computers to an Active Directory domain
- Authenticating with domain accounts
- Troubleshooting Remote Desktop permissions
- Verifying Group Policy with `gpupdate` and `gpresult`
- Testing domain controller connectivity

---

## Project Outcome

The completed environment consists of a functional Active Directory domain hosted in Microsoft Azure.

`DC01` provides Active Directory Domain Services and DNS for the `sysadminlab.local` domain, while `CLIENT01` operates as a domain-joined client.

Domain users can authenticate against the domain controller, and centrally managed Group Policy settings are successfully applied and enforced on the client.

The Azure virtual machines were deallocated when not in use to reduce unnecessary cloud resource costs.
