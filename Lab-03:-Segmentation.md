# Network Diagram

<img style="width: 100%; height: 100%; object-fit: cover; object-position: center;" alt="network diagram sec350 week 4"  src="https://github.com/user-attachments/assets/eddd345d-946f-4c4b-8bf0-f6bcb4cdd8b3" />

# Firewall configs
[Firewall Configs](https://github.com/LeoB1um/sec350/tree/main/fw%20configs)

# wks01 
> windows 10 system

This is a system designed to act as a user on our network. To configure it we need to:
- Change the hostname
- Change the password of the default user
- Add a new user with admin
- Give it an IP address

Really just basic initial config
It is also going on our LAN vlan


# fw-mgmt
> VyOS system

Same as when setting up fw01. Add new adaptors, configure them to be on the correct vlan in Proxmox, and then configure the ports correctly. More information can be found here: [Lab 01: Routing and DMZ](../Lab-01:-Routing-and-DMZ#fw01) in the fw01 section.


We are going to be enabling `RIP` on `fw-mgmt` and `fw01`

to start we are going to actually go on `fw01` and run the following commands

```bash
# I'm running this on the interface which my LAN network is on
set protocols rip interface eth<x> 

#Shares routes to DMZ
set protocols rip network <DMZ IP range>

#Shares routes to WAN
set protocols rip network 10.0.17.0/24
```
>[!NOTE]
> You need to specify all routes you want the RIP network to know about, it wont do It automatically

Then on `fw-mgmt` we are going to run:

```bash
set protocols rip interface eth0

#shares routes to the Management network
set protocols rip network '<mgmt IP range>`
```

Ok so, for some reason `web01` which was on my DMZ VLAN was able to ping both `mgmt01` and `wazah01` and vice versa. HOWEVER, `mgmt01` and `wazah01` didn't seem to exist to each other. The solution that I found was to enable proxy arp on `fw-mgmt`. Is this the best solution, most likely not. Did it work? Yes.

In config mode run:
```bash
set interfaces ethernet eth0 ip enable-proxy-arp
```

# mgmt02
> Windows server 2019

Same kind of initial config as wks01. (The checklist)

There is one difference with adding a user which is that windows server uses lusrmgr.msc to manage users as a default. This actually makes things slightly easier since you can avoid menuing as much through the default windows settings. 
> I dunno I found it easier but after writing the explanation its slightly more menuing i think, I dunno I found it easier. 

To add a new user, navigate to the `Users` directory under Local users and groups, then right click in open open space in the area under the preexisting users. Then find `New User...` and fill in the information as prompted. Once your finished click ok and you have your new user! Since I need this user to be an Admin on the system I'm going to continue. Right click on the new user and find `Properties`, then in properties find `Member Of`. Then click `Add`, which will open the `Select Groups` menu. In the `Enter the objects names` section type `Administrator` then check names. It should autofill some information. If> I dunno I found it easier but after writing the explanation its slightly more menuing i think, I dunno I found it easier. 


# Wazuh01
> Ubuntu server

This is a system that is going to replace our log01 system

To configure this its very similar to how I configured `rw01` in [[Lab 01: Routing and DMZ#rw01]]. The only difference is slight changes to the YAML network plan which is this:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      addresses:
        - 172.16.200.10/28
      routes:
        - to: default
          via: 172.16.200.2
      nameservers:
        addresses: [10.0.17.2]
      dhcp4: no
```

The only changes are the IP and range given to the system and changing the renderer to `networkd` instead of `NetworkManager`.

Also remember to change the vlan on the device to the correct one. (*facepalm*)


# Cleanup

Since we are depreciating `log01` we need to remove all the configuration we did for it to prevent security holes.

- On web01 we need to remove the rsyslog dropin configuration from /etc/rsyslog.d
  - a quick `sudo rm` 
- On fw1 we need to delete syslog host 172.16.50.5 setting from configuration
 - enter `configure` and run: `delete system syslog remote 172.16.50.5`






# fw-mgmt
> VyOS system

Same as when setting up fw01. Add new adaptors, configure them to be on the correct vlan in Proxmox, and then configure the ports correctly. More information can be found here: [Lab 01: Routing and DMZ](../Lab-01:-Routing-and-DMZ#fw01) in the fw01 section.




# mgmt02
> Windows server 2019

Same kind of initial config as wks01. (The checklist)

There is one difference with adding a user which is that windows server uses lusrmgr.msc to manage users as a default. This actually makes things slightly easier since you can avoid menuing as much through the default windows settings. 
> I dunno I found it easier but after writing the explanation its slightly more menuing i think, I dunno I found it easier. 

To add a new user, navigate to the `Users` directory under Local users and groups, then right click in open open space in the area under the preexisting users. Then find `New User...` and fill in the information as prompted. Once your finished click ok and you have your new user! Since I need this user to be an Admin on the system I'm going to continue. Right click on the new user and find `Properties`, then in properties find `Member Of`. Then click `Add`, which will open the `Select Groups` menu. In the `Enter the objects names` section type `Administrator` then check names. It should autofill some information. If> I dunno I found it easier but after writing the explanation its slightly more menuing i think, I dunno I found it easier. 

