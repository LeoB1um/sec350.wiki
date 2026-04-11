# Introduction

This lab focuses on setting up and monitoring Windows logging in a networked environment using Wazuh. Starting by configuring Active Directory Domain Services and joining a workstation to the domain. We also are installing Wazuh agents on both systems (domain controller and local system) to collect and analyze security events. Finally, we are going to perform a series of login and remote access tests to generate logs and verifying that Wazuh is functioning as intended.


# Setting up ADDS

Setting up ADDS is extremely simple. I followed the steps for the GUI installation via server manager which you can find [at learn.microsoft.com](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-#attach-a-server-to-an-rodc-account-using-server-manager)

# Adding wks01 to domain

Our domain controller is `mgmt02` and if we look at our network diagram we can see its sitting pretty behind `fw-mgmt`. The problem with this is that Domain Controllers need a couple of ports to function. But since we so nicely locked down our firewall, that means we need to poke a couple of holes and allow some traffic in through `fw-mgmt`. If you remember when we set it up we added two name rules:
1. `LAN_to_MGMT` which controls traffic coming from the LAN VLAN to the MGMT VLAN
2. `MGMT_to_LAN` which controls traffic coming from the MGMT VLAN to the LAN VLAN

The ports that we need to open are `53`, `88`, `389`, `445`, `464`, `636`, `3268-3269`, `9389`, and `49152-65535`

We need to allow incoming connections on ports `53`, `88`, `389`, `445`, `464`, `636`, `3268-3269`, `9389` with </br>
```bash
set firewall ipv4 name LAN_to_MGMT rule 30 action accept
set firewall ipv4 name LAN_to_MGMT rule 30 description "AD TCP to DC"
set firewall ipv4 name LAN_to_MGMT rule 30 destination port 53,88,135,389,445,464,636,3268-3269,9389,49152-65535
set firewall ipv4 name LAN_to_MGMT rule 30 protocol tcp
set firewall ipv4 name LAN_to_MGMT rule 31 action accept
set firewall ipv4 name LAN_to_MGMT rule 31 description "Allow AD UPD to DC"
set firewall ipv4 name LAN_to_MGMT rule 31 destination port 53,88,132,389,464
set firewall ipv4 name LAN_to_MGMT rule 31 protocol udp

```

We also need to allow DNS to forward packets to 10.0.17.2:
```bash
set firewall ipv4 name MGMT_to_LAN rule 20 action accept
set firewall ipv4 name MGMT_to_LAN rule 20 description "Allow MGMT DNS to upstream"
set firewall ipv4 name MGMT_to_LAN rule 20 destination address 10.0.17.2
set firewall ipv4 name MGMT_to_LAN rule 20 destination port 53
set firewall ipv4 name MGMT_to_LAN rule 20 protocol tcp_udp
```

I got the ports I needed for ADDS from [lazyadmin.nl](https://lazyadmin.nl/it/domain-controller-ports/). We don't need netbios since its not a service we are using and its outdated.

Once you added all these ports you can check to ensure that `wks01` can see using powershell: `Test-NetConnection 172.16.200.11 -Port 53` or bash `nc -zv 172.16.200.11 53`

At this point you can add wks01 to our domain by navigating to `Control Panel\System and Security\System`. Then find the section that says `Computer Name, Domain, and Workgroup settings`. Then click the `Change Settings` button in that menu. Then in the menu that opens, select `Computer Name` in the top tabs, then find "To rename this computr or change its domain or workgroup, click Change" and click the change button. In the new menu that opens, under `Member of` select `Domain:` and type in the domain name of the domain. You should be prompted for a login, this will be an account with `Domain Admin` perms on the Domain Controller. This could be the Admin account made by default, if you know the password. 

### Adding a User to Domain Admin
If you made a user with local admin perms, you can give that account the `Domain Admin` role pretty easily. On `mgmt02` navigate to `Server Manager -> AD DS` then right click on the domain controller you want to configure and select `Active Directory Users and Computers`. Then navigate to the domain you want to configure and select the Users directory. In there select the user you want to configure, and either double click or right click and select `properties`. Then select the `Members Of` tab, click the `Add` button and type in `Domain Admin` in the `Enter the object names to select` box. Then check names to ensure you have the correct names. Then click the multiple `OK` buttons to save your work. After waiting a bit for the information to propogate you should be able to add `wks01` to the domain with your newly made `Domain Admin`.

It should take around 30-60 seconds for the domain to take. You will also be prompted to restart the computer.

(If it didn't work you may have forgotten ports, like I did.... oops)


# Installing wazuh

This is actually a deceivingly simple process.

### wks01
Starting with `wks01` we can just use the commands wazuh gives us:

`Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.11.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows'`

I did have to remove the `/q` flag for it to work though. It may have been supressing the gui that the installer opens.

Then we run `NET START WazuhSvc` and all's good in the world. 

### mgmt02
We are going to start on wks01 and modify the command wazuh gave us:

- `Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile C:\wazuh-agent-4.3.11.msi`

This downloads the file locally.

Then we can use RDP to transfer the file. Also part of this labs requirements. To do so:

1. Open RDP
2. In the RDP login screen click Show Options
3. Go to the Local Resources tab
4. Click More under Local devices and resources
5. Expand Drives and check your C: drive
6. Then connect to mgmt02

Then when RDP-ed into mgmt02 it will show up as a redirected drive in file explorer: <br>
<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/6383df3a-a0ab-499d-8d93-f010ca944380" />

This allows us to drag-and-drop copy the file over to mgmt02.

Then we can run this modified command:
- `msiexec.exe /i C:Path\to\wazuh-agent-4.3.11.msi WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows'`

(I also had to run this without the `/q` flag)

and finish by starting the program with:
- `NET START WazuhSvc`

just like before


> [!NOTE]
> I used google chat to copy paste commands into vms. You can also copy thru RDP.


