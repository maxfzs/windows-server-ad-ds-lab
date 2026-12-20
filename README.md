# Active Directory Lab with Windows Server 2022

*Spanish version: [README-es.md](README-es.md)*

Setting up an Active Directory domain with two domain controllers in VirtualBox, following Microsoft Learn's guided project [*Administer Active Directory Domain Services*](https://learn.microsoft.com/en-us/training/modules/guided-project-administer-active-directory-domain-services/), which prepares you for the Microsoft Applied Skills credential of the same name. I passed that credential in December 2026.

I documented it to keep my own notes of what I did and why, and so I would not just follow steps without understanding them. The names of the domain, the OUs and the users (Tailwind Traders, Sydney, Melbourne...) come from the guide. I do not publish any lab passwords, and the screenshots are cropped.

**What is in the lab:**

- Two Windows Server 2022 servers: one promoted to a domain controller with a new forest, and the other joined to the domain and promoted later as a second controller.
- Transfer of an FSMO role and an AD site with its subnet.
- OUs, users, a group, delegation of permissions, attributes and the life cycle of accounts.
- Domain password policy, a fine-grained policy for Domain Admins and the Active Directory Recycle Bin.
- NTLM restriction, account auditing and user rights with GPOs.

## Environment

| | |
|---|---|
| Host PC | Windows Home, 8 GB of RAM |
| Hypervisor | VirtualBox (Hyper-V is not available on Windows Home) |
| Servers | Windows Server 2022 Standard Evaluation (Desktop Experience), 2 GB of RAM each |
| Network | VirtualBox NAT Network called `NATSwitch`, `10.10.10.0/24`, no DHCP |
| Domain | `tailwindtraders.internal` |

```
          VirtualBox NAT Network: 10.10.10.0/24
 ┌──────────────────────┐        ┌──────────────────────┐
 │ TAILWIND-DC1         │        │ TAILWIND-MBR1        │
 │ 10.10.10.10          │◄──────►│ 10.10.10.20          │
 │ Domain controller    │        │ Domain controller    │
 │ (1st)                │        │ (2nd)                │
 └──────────────────────┘        └──────────────────────┘
        Directory replication between both
```

## Part 1: Environment setup (phases 1 to 6)

### Phase 1: VirtualBox network

I created a NAT Network called `NATSwitch`, with the range `10.10.10.0/24` and no DHCP, and I put adapter 1 of each machine on that network. I also turned off VirtualBox's unattended installation so that I could choose every option of the installer myself.

*Why:* with a NAT Network, the machines can see each other and reach the Internet. With the normal NAT, each one stays isolated, and that does not work for a domain. No DHCP because the servers use fixed IPs.

![List of VirtualBox NAT Networks with NATSwitch and its range](fase-01-red-nat-natswitch-1.png)

![Adapter 1 of TAILWIND-DC1 connected to the NAT Network](fase-01-adaptador-red-vm-1.png)

### Phase 2: TAILWIND-DC1 and Windows Server installation

I created the VM with 2 GB of RAM and 50 GB of disk, and installed Windows Server 2022 Evaluation from the ISO. I chose *Standard Evaluation (Desktop Experience)*, which includes the graphical interface (the other option, Server Core, does not).

With 8 GB on my PC, 2 GB per machine was what allowed me to keep both running at the same time.

![VM summary in VirtualBox: RAM, disk, ISO and NAT Network](fase-02-resumen-VM-dc1-1.png)

### Phase 3: Fixed IP on DC1

I gave it the IP `10.10.10.10`, subnet mask `255.255.255.0`, default gateway `10.10.10.1` and, as temporary DNS servers to have Internet, `1.1.1.1` and `8.8.8.8`. Then I renamed the computer to `TAILWIND-DC1`.

*Why:* a domain controller needs a fixed IP, because the other computers find it there. And it is better to give it its final name before promoting it, because changing it afterwards causes problems.

![IPv4 properties of DC1 with IP, mask, gateway and DNS](fase-03-ip-fija-dc1-1.png)

![ipconfig on DC1 with the IP 10.10.10.10](fase-03-ipconfig-dc1-1.png)

### Phase 4: Install AD DS and create the domain

I installed the Active Directory Domain Services role and promoted the server with the *Add a new forest* option for `tailwindtraders.internal`, with its DSRM password and the DNS that the wizard suggests. After the restart, I signed in as `TAILWINDTRADERS\Administrator`.

*Why:* installing the role only adds the software. The promotion is what turns the server into a domain controller and creates the domain. It is a new forest because there is no domain yet to join.

![Server Manager notification to promote the server to a domain controller](fase-04-promocion-dominio-pendiente-1.png)

![Sign-in screen as TAILWINDTRADERS\Administrator after the promotion](fase-04-login-dominio-dc1-1.png)

### Phase 5: TAILWIND-MBR1 as a member server

I created the second VM from scratch, with the same ISO and the same network, and gave it the IP `10.10.10.20`. As preferred DNS I used DC1 itself (`10.10.10.10`).

*Why:* I do not clone DC1 because copying a server that is already promoted duplicates internal Windows identifiers. And the DNS points to the controller because that is where the records are that say where the domain's authentication service is: with another DNS, MBR1 would not find the domain.

![ipconfig on MBR1 with the IP 10.10.10.20](fase-05-ipconfig-mbr1-1.png)

### Phase 6: Join MBR1 to the domain

With DC1 turned on, I joined MBR1 to the `TAILWINDTRADERS` domain with the domain administrator account and restarted.

*Why:* when a computer joins, a computer account is created in AD and a trust relationship is set up with the controller. From then on, the server accepts domain accounts and receives its GPOs. That is why DC1 has to be on at that moment.

![Server Manager on MBR1 with the domain tailwindtraders.internal](fase-06-mbr1-unido-al-dominio-1.png)

## Part 2: Domain controllers (phases 7 to 9)

### Phase 7: MBR1 as the second controller

I installed AD DS on MBR1 and promoted it with *Add a domain controller to an existing domain*, authenticating with the domain administrator account and giving it its own DSRM password.

*Why:* with two controllers there is redundancy: if one goes down, the other keeps authenticating, and both replicate the directory between them. The option is "existing domain" because the domain already exists. The proof that it worked is in the next phase: only a domain controller can hold an FSMO role.

![Promotion wizard with Add a domain controller to an existing domain](fase-07-asistente-segundo-dc-1.png)

### Phase 8: Transfer the RID Master role

From MBR1, in Active Directory Users and Computers, I opened *Operations Masters*, RID tab, and moved the role from DC1 to MBR1. I checked it with `netdom query fsmo` and with `Get-ADDomain | Select-Object RIDMaster`.

*Why:* the RID Master gives the controllers the blocks of identifiers used to create new objects. Only one controller can hold it at a time. This is a planned transfer, with both controllers healthy, which is what you do before shutting down or replacing the server that holds the role. If the controller with the role breaks for good, what you do is a forced takeover (*seize*), which is a different thing.

| Role | Scope | What it does | Where it is |
|---|---|---|---|
| Schema Master | Forest | Controls the schema (which types of objects exist) | DC1 |
| Domain Naming Master | Forest | Controls adding or removing domains in the forest | DC1 |
| PDC Emulator | Domain | Domain time, password changes, account lockouts and default GPO editing | DC1 |
| **RID Master** | Domain | Hands out blocks of identifiers to the controllers | **MBR1** |
| Infrastructure Master | Domain | Keeps references to objects from other domains | DC1 |

Almost everything you do day to day (creating users, OUs, groups) can be done from either of the two controllers, because the change is replicated. The role only matters for specific tasks.

![Output of netdom query fsmo and Get-ADDomain with the RID Master on MBR1](fase-08-fsmo-rid-master-1.png)

### Phase 9: Sydney site and its subnet

In Active Directory Sites and Services, from DC1, I created the `Sydney` site (linked to `DEFAULTIPSITELINK`) and associated the subnet `172.16.1.0/24` with it.

*Why:* a site represents a physical location, and the subnet tells AD which IPs belong to it. This way, computers find the closest controller and replication is organized. In my lab it changes nothing functionally, because the machines are on `10.10.10.0/24`: it is a configuration exercise.

![Active Directory Sites and Services with the Sydney site and its subnet](fase-09-unidad3-sitio-sidney-creado-1.png)

## Part 3: Users, groups and permissions (phases 10 to 15)

### Phase 10: OUs

I created three organizational units under the domain: `Sydney`, `Melbourne` and `Brisbane`.

*Why:* an OU is used to organize users, groups and computers, and above all to delegate tasks and apply GPOs only to that set of objects.

![Domain tree with the three OUs](fase-10-unidad4-OUs-creadas-1.png)

### Phase 11: Users

I created the user `SydneyContractor` in the Sydney OU, with the account set to expire on January 1, 2030. I copied that user to create `MelbourneContractor` and `BrisbaneContractor`, and dragged them to their OUs.

*Why:* contractors usually get an end date, so the account stops working on its own. When you copy a user, the new one starts from the original's configuration, but it is created in the same OU, so you have to move it.

I checked it with PowerShell:

```powershell
Get-ADUser -Filter 'Name -like "*Contractor*"' -Properties AccountExpirationDate | Select-Object Name, DistinguishedName, AccountExpirationDate
```

It returns the three users, each one in its OU.

![Account tab of SydneyContractor with the expiration date](fase-11-creacionusuario-expiracion-1.png)

The first attempt at the command failed with a syntax error: I was missing a closing double quote in the filter. PowerShell shows the position where the problem starts, so I fixed it and it worked.

![First attempt of Get-ADUser with a syntax error](fase-11-powershell-error-1.png)

![Corrected Get-ADUser, with the three Contractor users in their OU](fase-11-powershell-solucionado--1.png)

### Phase 12: Groups

In the Sydney OU I created the security group `Sydney Administrators`, with Universal scope. I added `SydneyContractor` to that group and to the built-in group `Protected Users`.

*Why:* permissions are assigned to groups and not to people, so when someone joins or leaves a position, only the group changes. *Protected Users* adds protections to the account: it cannot authenticate with NTLM, its credentials are not cached and Kerberos tickets last less time. The downside is that nothing that depends on NTLM will work with that account.

![Member Of tab of SydneyContractor with Sydney Administrators and Protected Users](fase-12-member-of2-1.png)

### Phase 13: Delegation of permissions

On the Sydney OU I used the *Delegate Control* wizard and delegated to the `Sydney Administrators` group the task "Reset user passwords and force password change at next logon".

*Why:* this is the principle of least privilege. That group can reset passwords only in that OU, without being a domain administrator.

![Delegation of control over the Sydney OU to the Sydney Administrators group](fase-13-delegacion-permisos-1.png)

### Phase 14: City attribute and search

In the properties of `SydneyContractor`, Address tab, I set City = Sydney. Then I searched with *Find* (Advanced tab: field User > City, condition *Is (exactly)*, value `Sydney`) and the user appeared in the results.

*Why:* attributes are the data of each object, and being able to search by them makes it possible to find users by city, department or another criterion. It is common in support and in audits.

![Search for City = Sydney with SydneyContractor in the results](fase-14-busqueda-city-1.png)

### Phase 15: Disable an account and reset a password

I disabled the `MelbourneContractor` account and reset the password of `BrisbaneContractor`.

*Why:* disabling cuts access without deleting the object: its history, its identifier and its group memberships are kept, and it can be re-enabled. I did the Brisbane reset as domain administrator, because the delegation from phase 13 only covers the Sydney OU.

![MelbourneContractor disabled](fase-15-cuenta-deshabilitada-1.png)

![Confirmation of the password reset for BrisbaneContractor](fase-15-contrasena-restablecida-1.png)

## Part 4: Passwords and Recycle Bin (phases 16 to 18)

### Phase 16: Domain password policy

In the *Group Policy Management* console I edited the *Default Domain Policy* and, in *Account Policies > Password Policy*, set *Minimum password length* to 14 characters. I checked it with `Get-ADDefaultDomainPasswordPolicy`: length 14, complexity enabled and a maximum age of 42 days.

*Why:* the Default Domain Policy is the GPO linked to the whole domain, so a change there affects all users. It only applies to passwords that are created or changed from now on; it does not invalidate the existing ones. I left the rest of the rules (history of 24 passwords, maximum age of 42 days, complexity) with the default values.

![GPO editor with Minimum password length set to 14 characters](fase-16-password-policy.png)

![Result of Get-ADDefaultDomainPasswordPolicy](fase-16-powershell-password-length-1.png)

### Phase 17: Fine-grained password policy for Domain Admins

In the *Active Directory Administrative Center*, inside *System > Password Settings Container*, I created the policy `Domain Admin Password Policy` with precedence 1 and a minimum length of 16 characters, and applied it to the Domain Admins group. I checked with `Get-ADUserResultantPasswordPolicy Administrator` that it is the one that applies to that account.

*Why:* privileged accounts are the most dangerous if they are stolen, so they deserve stricter rules. A fine-grained policy (PSO) applies to specific users or security groups and has priority over the domain policy: for those users it wins entirely, the two are not mixed. If several policies apply to a user, the one with the lowest precedence value wins.

![Domain Admin Password Policy with precedence 1, length 16, applied to Domain Admins](fase-17-password-policy-domain-admins.png)

![Result of Get-ADUserResultantPasswordPolicy for the Administrator account](fase-17-powershell-password-length.png)

### Phase 18: Active Directory Recycle Bin

In ADAC, on `tailwindtraders (local)`, I chose *Enable Recycle Bin*. A warning appears saying that the action is irreversible, and then it failed.

![Warning that the Recycle Bin cannot be disabled once it is enabled](fase-18-enable-bin.png)

**The error.** ADAC and PowerShell returned *"The FSMO role ownership could not be verified because its directory partition has not replicated successfully with at least one replication partner"* (error 8610 in PowerShell).

![ADAC error: the FSMO role ownership could not be verified](fase-18-error-fsmo.png)

With `netdom query fsmo` I saw that the Domain Naming Master is on DC1. The activation needs to contact that controller, and DC1 had not yet completed a successful replication with MBR1.

**The solution.** I forced replication with `repadmin /syncall /AdeP` and then with `repadmin /replicate` in the opposite direction, so that DC1 would receive the data from MBR1, in the Configuration, domain and Schema partitions, until I saw "completed successfully" in all three. Then I enabled the feature with PowerShell:

```powershell
repadmin /syncall /AdeP
repadmin /replicate TAILWIND-DC1 TAILWIND-MBR1 "CN=Configuration,DC=tailwindtraders,DC=internal"
repadmin /replicate TAILWIND-DC1 TAILWIND-MBR1 "DC=tailwindtraders,DC=internal"
repadmin /replicate TAILWIND-DC1 TAILWIND-MBR1 "CN=Schema,CN=Configuration,DC=tailwindtraders,DC=internal"
Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target 'tailwindtraders.internal'
```

![Domain controllers, FSMO roles and repadmin /syncall](fase-18-error-fsmo-sol.png)

![Same error in PowerShell and forced replication with repadmin /replicate](fase-18-error-fsmo-sol2.png)

Along the way I made a typing mistake in the cmdlet (`Enable-_ADOptionalFeature`) and tried a first attempt with the domain as `.local` instead of `.internal`. When I repeated the command, PowerShell returned error 8323 (*"The specified value already exists"*), meaning the feature was already enabled. `Get-ADOptionalFeature` showed the forest as the enabled scope and `IsDisableable = False`, and in ADAC the Deleted Objects container appeared.

![Deleted Objects container visible and Enable Recycle Bin disabled](fase-18-enablebin.png)

*Why:* the Recycle Bin lets you restore deleted objects (users, groups) with their attributes and their group memberships. Without it, a deleted object is left almost empty. It is a forest feature and it is irreversible, which is why the warning.

## Part 5: Security with GPO (phases 19 to 21, unit 6 of the guide)

### Phase 19: Restrict NTLM

In the *Default Domain Controllers Policy*, in *Security Options*, I set *Network security: Restrict NTLM: NTLM authentication in this domain* to **Deny all**. Windows warns that it may affect compatibility with applications, and I confirmed it.

*Why:* NTLM is an old protocol and weaker than Kerberos, and it allows attacks such as credential relay (*relay*). Blocking it forces the use of Kerberos. It goes in the controllers' policy because they are the ones that authenticate. In a real environment, you first audit what uses NTLM and then block it, so you do not break old applications. It complements phase 12: *Protected Users* already blocked NTLM for one account, and this restricts it for the whole domain.

![Restrict NTLM policy set to Deny all](fase-19-ntlm-deny-all.png)

![Windows confirmation dialog when changing the NTLM policy](fase-19-ntlm-confirmacion.png)

### Phase 20: Account auditing in the Sydney OU

I created the GPO `SydneyOUPolicy` and linked it to the Sydney OU. Inside it, in *Advanced Audit Policy Configuration > Account Management*, I enabled *Audit User Account Management* with Success and Failure.

*Why:* this leaves a record of who creates, modifies, disables or deletes accounts, whether the action succeeds or fails. The events appear in the Security log (for example, 4720 for a created account and 4725 for a disabled account). It is the advanced audit policy, which lets you enable specific subcategories.

*Scope:* this GPO configures the computer part (*Computer Configuration*), and the Sydney OU only has users and one group, no computers. In my lab it does not affect any machine. In a real environment, it would be linked to the OU of the computers or of the domain controllers.

![GPO SydneyOUPolicy linked to the Sydney OU, with the link enabled](fase-20-gpo-vinculada-sydney.png)

![Audit User Account Management configured with Success and Failure](fase-20-auditoria-cuentas.png)

### Phase 21: Deny log on as a service

In the same GPO, in *User Rights Assignment*, I set *Deny log on as a service* with the `Sydney Administrators` group.

*Why:* *Log on as a service* is the right that allows an account to run services. Denying it to an administrative group prevents those accounts from being used as service accounts. It is least privilege again, and a deny right takes priority over an allow right. It has the same scope as phase 20.

![Deny log on as a service configured for the Sydney Administrators group](fase-21-denegar-servicio.png)

## Problems I ran into

| Problem | What happened | How I solved it |
|---|---|---|
| VirtualBox unattended installation | It offered to create a user and a domain that were not the ones from the lab | I turned it off to install by hand |
| Hyper-V not available | The guide uses it and my Windows is Home | I used VirtualBox and translated the guide's network to a NAT Network |
| Low RAM | Two servers at the same time is tight with 8 GB | 2 GB per VM, closing the rest of the applications and starting DC1 first |
| Kernel-Power event 41 on MBR1 | The machine had restarted without a clean shutdown. It had nothing to do with the promotion | Since then I shut down from Start > Shut down and not by closing the VirtualBox window |
| Syntax error in `Get-ADUser -Filter` | One double quote was not closed (`ADFilterParsingException`) | I read the message, which marks the position, and rewrote the filter (phase 11) |
| The Recycle Bin would not enable | FSMO error 8610 because of missing replication between DC1 and MBR1 | I forced replication with `repadmin` (phase 18) |

## What I learned

- Almost everything in AD depends on DNS. When MBR1's DNS pointed to DC1, it found the domain without any problem.
- A replication error can block things that seem unrelated, like the Recycle Bin. Next time I will look at replication and the FSMO roles first.
- A GPO is only useful if it is linked where the objects it affects are. My `SydneyOUPolicy` configures computers in an OU that has none.
- Reading the whole error message saves a lot of time. Several of my failures were simple typing mistakes.
- On a domain controller you should always shut down from Windows.



