# RVTM Documentation:

### Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.

* **Screenshot shows DC02 being off on Proxmox, with being able to successfully log into Wks01**

<img width="1136" height="575" alt="image" src="https://github.com/user-attachments/assets/3a6e4974-4054-4eb0-8c51-ed84da701438" />

<img width="1605" height="423" alt="image" src="https://github.com/user-attachments/assets/481f50e5-c49e-40f9-8ad8-f927ac48d0da" />

* **Sucessful login into Wks02**

<img width="1410" height="695" alt="image" src="https://github.com/user-attachments/assets/0f73722f-80bc-49c0-9835-77f71e43b86b" />

<img width="1476" height="505" alt="image" src="https://github.com/user-attachments/assets/a4bfb997-cd5e-4a8a-a11a-2922b9515abd" />

* **Successful Login into Mgmt01**

<img width="1697" height="640" alt="image" src="https://github.com/user-attachments/assets/e6689f1a-2709-46aa-8f78-34cc1457aeb8" />

<img width="1373" height="520" alt="image" src="https://github.com/user-attachments/assets/4627ba3c-0459-4f2b-a927-378c0592758f" />

* **Here is me accessing `Active Directory Users and Computers` on DC01 in Server Manager's Active Directory Domain Services**

<img width="1495" height="737" alt="image" src="https://github.com/user-attachments/assets/1c9e430c-ac99-46e6-b41d-f73ffdc473d0" />

---------------------------------------------------------------------------------------------------------------------------------------------------------
### DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.

* **Before turning off DHCP01**
* **To confirm that DHCP is there on WKS01**

<img width="738" height="674" alt="image" src="https://github.com/user-attachments/assets/dc1310e5-26af-4575-9b18-c4e9e55432c9" />

* **After turning off DHCP01**

<img width="591" height="407" alt="image" src="https://github.com/user-attachments/assets/c00f0452-cb08-4851-9ba6-215888adf2fd" />

<img width="697" height="547" alt="image" src="https://github.com/user-attachments/assets/bb3e8222-b510-46dd-8857-295205a3cbed" />

* **This shows that our new DHCP address (which is the IP of DHCP02-GroupA1) is now 172.16.1.18**
---------------------------------------------------------------------------------------------------------------------------------------------------------
### MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.
---------------------------------------------------------------------------------------------------------------------------------------------------------
### Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook.
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Active Directory Infrastructure

## Requirements

| Req ID | Requirement | Command/Evidence |
|--------|-------------|------------------|
| REQ-01 | Domain `GroupA1.local` exists and is functional | `Get-ADDomain` returns `GroupA1.local` |
| REQ-02 | DC01 is a domain controller | `Get-ADDomainController -Identity DC01-GROUPA1` |
| REQ-03 | DC02 is a domain controller | `Get-ADDomainController -Identity DC02-GROUPA1` |
| REQ-04 | MGMT01 joined to domain | `(Get-WmiObject Win32_ComputerSystem).Domain` returns `GroupA1.local` on MGMT01 |
| REQ-05 | DFS1 joined to domain | `(Get-WmiObject Win32_ComputerSystem).Domain` returns `GroupA1.local` on DFS1 |
| REQ-06 | DFS2 joined to domain | `(Get-WmiObject Win32_ComputerSystem).Domain` returns `GroupA1.local` on DFS2 |
| REQ-07 | WKS01 joined to domain | `(Get-WmiObject Win32_ComputerSystem).Domain` returns `GroupA1.local` on WKS01 |
| REQ-08 | WKS02 joined to domain | `(Get-WmiObject Win32_ComputerSystem).Domain` returns `GroupA1.local` on WKS02 |
| REQ-09 | At least one Linux system joined to domain | `realm list` shows `GroupA1.local` or `adcli info GroupA1.local` succeeds |
| REQ-10 | All systems visible in AD | `Get-ADComputer -Filter * \| Select Name, DistinguishedName` shows all systems |

## Requirement Mapping

| Task | Requirement |
|------|-------------|
| Create AD domain | REQ-01 |
| Promote DC01 | REQ-02 |
| Promote DC02 | REQ-03 |
| Domain-join MGMT01 | REQ-04 |
| Domain-join DFS1 | REQ-05 |
| Domain-join DFS2 | REQ-06 |
| Domain-join WKS01 | REQ-07 |
| Domain-join WKS02 | REQ-08 |
| Domain-join Linux system | REQ-09 |
| Verify all systems in AD | REQ-10 |
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Linux Admins Sudo Access

## Requirements

| Req ID | Requirement | Command/Evidence |
|--------|-------------|------------------|
| REQ-01 | AD security group `linux-admins` exists | `Get-ADGroup linux-admins` |
| REQ-02 | Linux system joined to domain | `realm list` shows `GroupA1.local` |
| REQ-03 | linux-admins group members can SSH to Linux system | `ssh <user>@<linux-host>` succeeds with domain credentials |
| REQ-04 | linux-admins group members can sudo to root | `sudo whoami` returns `root` when logged in as a linux-admins member |
| REQ-05 | Sudoers config grants linux-admins root access | `cat /etc/sudoers.d/linux-admins` shows `%linux-admins ALL=(ALL) ALL` |
| REQ-06 | linux-admins group has at least one member | `Get-ADGroupMember linux-admins` returns members |

## Requirement Mapping

| Task | Requirement |
|------|-------------|
| Create linux-admins AD security group | REQ-01 |
| Join Linux system to domain | REQ-02 |
| Configure SSSD/realm for AD authentication | REQ-03 |
| Configure sudoers for linux-admins | REQ-04, REQ-05 |
| Add users to linux-admins group | REQ-06 |
---------------------------------------------------------------------------------------------------------------------------------------------------------
### Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)

* Installed Nginx Service to Docker with Compose!

<img width="515" height="105" alt="image" src="https://github.com/user-attachments/assets/b8bc6655-e102-4ec1-8a31-63b0b89c5a8c" />

* Syntax of `docker-compose.yml`

<img width="750" height="187" alt="image" src="https://github.com/user-attachments/assets/09c96bd9-6ecb-449a-81cc-7a4aea750369" />

* Nginx Webpage on Mgmt01

<img width="1274" height="830" alt="image" src="https://github.com/user-attachments/assets/a745177f-cebc-4625-9247-4a39b08806fb" />

* Syntax of Index.html

<img width="1283" height="485" alt="image" src="https://github.com/user-attachments/assets/8998bcea-d2ab-403c-8bed-bb2f928d24b3" />

> Note: Not my best work, but threw it together with the amateur knowledge of HTML and JS I have - Kerry
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Remote Desktop Between Workstations

## Requirements

| Req ID | Requirement | Command/Evidence |
|--------|-------------|------------------|
| REQ-01 | Remote Desktop GPO exists and is linked to Workstations OU | `gpresult /r` shows "Remote Desktop" under Applied GPOs on both WKS01 and WKS02 |
| REQ-02 | Remote Desktop enabled on WKS01 | `(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server').fDenyTSConnections` returns `0` |
| REQ-03 | Remote Desktop enabled on WKS02 | `(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server').fDenyTSConnections` returns `0` |
| REQ-04 | RDP port 3389 open on WKS01 | `Test-NetConnection WKS01-GROUPA1 -Port 3389` returns `TcpTestSucceeded: True` |
| REQ-05 | RDP port 3389 open on WKS02 | `Test-NetConnection WKS02-GROUPA1 -Port 3389` returns `TcpTestSucceeded: True` |
| REQ-06 | RDP from WKS01 to WKS02 succeeds | `mstsc /v:WKS02-GROUPA1` connects successfully |
| REQ-07 | RDP from WKS02 to WKS01 succeeds | `mstsc /v:WKS01-GROUPA1` connects successfully |
| REQ-08 | Firewall rule allows inbound RDP via GPO | GPO contains Windows Firewall inbound rule allowing TCP 3389 |

## Requirement Mapping

| Task | Requirement |
|------|-------------|
| Create and link Remote Desktop GPO | REQ-01 |
| Enable Remote Desktop via GPO | REQ-02, REQ-03 |
| Configure firewall rule for RDP | REQ-04, REQ-05, REQ-08 |
| Test RDP WKS01 → WKS02 | REQ-06 |
| Test RDP WKS02 → WKS01 | REQ-07 |
---------------------------------------------------------------------------------------------------------------------------------------------------------
### Use Ansible to install an apt-package.
<img width="1214" height="233" alt="image" src="https://github.com/user-attachments/assets/e4db86ee-d4ed-41fc-9675-b6d505ed8f93" />
<img width="327" height="129" alt="image" src="https://github.com/user-attachments/assets/0e5c1531-1449-49f7-98d8-8a4251463eff" />

---------------------------------------------------------------------------------------------------------------------------------------------------------
### Use Ansible to install a yum package.

* Not Possible due to having no RHEL Machines on infrastructure.
* I had tried multiple times to manually install Yum but it doesn't work nor does writing it into the playbook work.
* I had also tried putting a python3 interpreter into our hosts file but that also didn't work.

<img width="1282" height="422" alt="image" src="https://github.com/user-attachments/assets/a4059299-709c-4859-aa5c-75beaf555b40" />

<img width="1280" height="469" alt="image" src="https://github.com/user-attachments/assets/3e4bd875-45e5-456c-bd84-9f116b12683d" />

<img width="1278" height="426" alt="image" src="https://github.com/user-attachments/assets/96580994-f6a2-48e8-90eb-0f37901501c0" />

<img width="1276" height="410" alt="image" src="https://github.com/user-attachments/assets/a6abe0ab-94a1-4a92-b88e-730d6d43e681" />

<img width="1275" height="723" alt="image" src="https://github.com/user-attachments/assets/6279aa54-3a14-47e3-b497-b2ebf2a6f488" />

<img width="1281" height="454" alt="image" src="https://github.com/user-attachments/assets/5ad9d241-cd0e-4590-a8b2-e3eea0f9a1a3" />

---------------------------------------------------------------------------------------------------------------------------------------------------------
### Use Ansible to add a new Linux local user can be an SSH user or one with a password.
<img width="955" height="277" alt="image" src="https://github.com/user-attachments/assets/10e0fa29-bc4e-4dce-a9a6-0cdddaf2f62e" />
<img width="569" height="193" alt="image" src="https://github.com/user-attachments/assets/d71db951-411c-4b39-bd12-8e9cef5beadc" />

---------------------------------------------------------------------------------------------------------------------------------------------------------
### Use Ansible to add a new Windows domain user.

* Playbook for this to happen

<img width="1279" height="256" alt="image" src="https://github.com/user-attachments/assets/b0941947-4d66-4e28-9fff-f2e115f015f4" />

* hosts file

<img width="1279" height="516" alt="image" src="https://github.com/user-attachments/assets/343fd5fb-e5b8-4d7c-9966-36c503bd5d42" />

### Dc01

<img width="553" height="143" alt="image" src="https://github.com/user-attachments/assets/3a5f1709-24dc-4393-8736-70131794b435" />

***

* Had to go into C:\seconfig.cfg to change the `SeInteractiveLogonRight`. The one in the screenshot is the SID for the Domain Admins.
* I had to go in and append the SID for `testduser` in order for logons on that account to work.

<img width="885" height="474" alt="image" src="https://github.com/user-attachments/assets/b6f6d9c9-6fad-47b8-bbf5-0855cb1e7e07" />

* This is the SID for `testduser` (the one under `value`)

<img width="795" height="132" alt="image" src="https://github.com/user-attachments/assets/f4eaf3f1-8dbe-4362-a16f-26d2937c890b" />

* The final `SeInteractiveLogonRight` looked like the following:
````
SeInteractiveLogonRight = *S-1-5-32-544,*S-1-5-32-548,*S-1-5-32-549,*S-1-5-32-550,*S-1-5-32-551,*S-1-5-9,*S-1-5-21-2841205431-147945293-3029027474-1113
````

* Re-import the new policy and apply it:

````
secedit /configure /db C:\Windows\security\local.sdb /cfg C:\secpolicy.cfg /overwrite
gpupdate /force
````

***

### Dc02

<img width="769" height="391" alt="image" src="https://github.com/user-attachments/assets/99be2147-a921-4ced-b252-9ee101f6f87d" />

***

* Below is what I did to have `testduser` be able to login

<img width="1067" height="432" alt="image" src="https://github.com/user-attachments/assets/166dba56-edb6-42df-9264-ec81b5729efd" />

* Inside of C:\secpolicy.cfg, edit the following line with `testduser`'s SID

<img width="936" height="498" alt="image" src="https://github.com/user-attachments/assets/7cbdfcd7-f1d3-4ec4-9a96-301b2d7c45f3" />

> **Note: Where it says `SeInteractiveLogonRight = testduser, *S-1-5-32-544,...`, THIS IS BAD!!! The username was added as plaintext instead of SID.**

* Should like the following below:

<img width="1227" height="341" alt="image" src="https://github.com/user-attachments/assets/bb731713-1318-4802-9b4f-150559b0f0e4" />

* Re-import the policy and apply the policy

<img width="967" height="217" alt="image" src="https://github.com/user-attachments/assets/fa3a725d-eae2-4c0b-99b7-97abaf003194" />

---------------------------------------------------------------------------------------------------------------------------------------------------------
# Ansible Controller (mgmt02) and nodes are configured and communicate via ansible command

| Req ID | Requirement | Command/Evidence |
|---|---|---|
| REQ-01 | UFW must be enabled | `ufw status` |
| REQ-02 | Default policy must be deny | `ufw status verbose` |
| REQ-03 | SSH (port 22) must be allowed | `nmap -p 22 <host>` |
| REQ-04 | SSH must be rate limited via UFW | `ufw status numbered` |
| REQ-05 | Admin must have NOPASSWD sudo | `sudo -l -U Admin` |

### **Requirement Mapping**

| Task | Requirement |
|---|---|
| Enable UFW | REQ-01, REQ-02 |
| Allow SSH through UFW | REQ-03 |
| Rate limit SSH | REQ-04 |
| Configure sudoers | REQ-05 |
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Util is domain joined

| Req ID | Requirement | Command/Evidence |
|---|---|---|
| REQ-01 | Util must be domain joined | `realm list` |

### Requirement Mapping

| Task | Requirement |
|---|---|
| Join domain | REQ-01 |
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Redundant DHCP works

| Req ID | Requirement | Command/Evidence |
|---|---|---|
| REQ-01 | Redundant DHCP must work | `dhcp-lease-list` |

(CAN ALSO BE CHECKED BY TURNING OFF ONE DHCP MACHINE AND RUNNING "ipconfig /release ipconfig /renew")
### Requirement Mapping

| Task | Requirement |
|---|---|
| Configure redundant DHCP | REQ-01 |
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Corporate Wallpaper GPO - RTVM

## Requirements

| Req ID | Requirement | Command/Evidence |
|--------|-------------|------------------|
| REQ-01 | Corporate wallpaper GPO applies to domain-joined workstations | Log in as domain user, verify wallpaper is set. `gpresult /r` shows "Corporate Wallpaper Policy" under Applied GPOs. |
| REQ-02 | Wallpaper image accessible via NETLOGON share | `dir \\dc01-GroupA1.GroupA1.local\NETLOGON\corpwallpaper.jpg` |
| REQ-03 | Workstation is domain-joined | `(Get-WmiObject Win32_ComputerSystem).Domain` returns `GroupA1.local` |

## Requirement Mapping

| Task | Requirement |
|------|-------------|
| Configure Corporate Wallpaper GPO | REQ-01 |
| Place wallpaper in NETLOGON share | REQ-02 |
| Domain-join workstation | REQ-03 |

---------------------------------------------------------------------------------------------------------------------------------------------------------

# Remote Desktop 

## Requirements

| Req ID | Requirement | Command/Evidence |
|--------|-------------|------------------|
| REQ-01 | Remote Desktop enabled via GPO on domain workstations | `gpresult /r` shows "Remote Desktop" under Applied GPOs |
| REQ-02 | RDP connection succeeds to workstation | `mstsc /v:WKS01-GROUPA1` or `Test-NetConnection <target> -Port 3389` |
| REQ-03 | RDP port 3389 open on target machine | `Test-NetConnection <target> -Port 3389` returns `TcpTestSucceeded: True` |

## Requirement Mapping

| Task | Requirement |
|------|-------------|
| Configure Remote Desktop GPO | REQ-01 |
| Test RDP connectivity | REQ-02 |
| Verify firewall allows RDP | REQ-03 |
---------------------------------------------------------------------------------------------------------------------------------------------------------

# User Profiles and Home Directories DFS Share

## Requirements

| Req ID | Requirement | Command/Evidence |
|--------|-------------|------------------|
| REQ-01 | Roaming profile path set via GPO to DFS share | `gpresult /r \| Select-String "Roaming"` shows `\\MGMT01-GroupA1.GroupA1.local\UserData\Profiles\<username>.V6` |
| REQ-02 | Folder Redirection (Documents) set via GPO to DFS share | `(Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders').Personal` shows `\\MGMT01-GroupA1.GroupA1.local\UserData\HomeDir\<username>\Documents` |
| REQ-03 | GPO applies to both WKS01 and WKS02 | `gpresult /r` on both workstations shows "User Profiles DFS" under Applied GPOs |
| REQ-04 | Loopback processing enabled for user policies on workstation OU | Computer Config → Admin Templates → System → Group Policy → Configure user Group Policy loopback processing mode → Enabled (Merge) |
| REQ-05 | DFS share accessible from workstations | `dir \\MGMT01-GroupA1.GroupA1.local\UserData\HomeDir` succeeds |

## Requirement Mapping

| Task | Requirement |
|------|-------------|
| Configure roaming profile path GPO | REQ-01 |
| Configure Folder Redirection GPO | REQ-02 |
| Link GPO to Workstations OU | REQ-03 |
| Enable loopback processing | REQ-04 |
| Create and share DFS folders on MGMT01 | REQ-05 |
---------------------------------------------------------------------------------------------------------------------------------------------------------

# DFS 

## Requirements

| Req ID | Requirement | Command/Evidence |
|--------|-------------|------------------|
| REQ-01 | DFS Namespace role installed | `Get-WindowsFeature FS-DFS-Namespace` shows Installed |
| REQ-02 | DFS namespace exists and is online | `Get-DfsnRoot -Domain GroupA1.local` shows `\\GroupA1.local\UserData` Online |
| REQ-03 | DFS share accessible from workstations | `dir \\MGMT01-GroupA1.GroupA1.local\UserData` shows HomeDir and Profiles |

## Requirement Mapping

| Task | Requirement |
|------|-------------|
| Install DFS Namespace role | REQ-01 |
| Create DFS namespace | REQ-02 |
| Verify DFS accessibility | REQ-03 |