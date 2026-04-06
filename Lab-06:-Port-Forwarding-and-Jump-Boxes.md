# Network Map
<img width="100%" height="100%" alt="network diagram sec350(4)" src="https://github.com/user-attachments/assets/a1bcd554-107e-4666-9d68-72a17018d715" />

# Introduction
This lab has us setting up port forwarding from `rw01` to `web01` and a Jump box on our DMZ to replace the static routes we currently have setup.

# Removing static routes

Since I (re)configured `rw01` with nmtui it was as simple as running that and just changing the static routes from that menu. However, one could also manually edit the wired connection like so:

1. Select "Edit Connections" <br>
<img 
  alt="image" 
  src="https://github.com/user-attachments/assets/2f4426c6-0475-47a1-9413-bd83d1b98b54"
  style="max-width: 100%; height: auto;"
/>

2. Double Click on the connection you want to edit
<img style="max-width: 100%; height: auto" alt="image" src="https://github.com/user-attachments/assets/37b8071e-8394-446e-8680-9fccbbd0023a" />

3. Select `IPv4 -> Routes`
<img style="max-width: 100%; height: auto" alt="image" src="https://github.com/user-attachments/assets/92aea6a6-ee4b-44af-a446-89037d1b2e83" />

4. Remove all the custom routes in the routes menu that opens.
<img style="max-width: 100%; height: auto" alt="image" src="https://github.com/user-attachments/assets/cfc9a4da-a608-4cc2-af63-9e09784649e0" />

then make sure to click `OK` and `save` until all menus are closed.

You may also need to restart the system to ensure everything updates correctly (atleast I did, since this is also a test device it shouldn't be a problem even in a production environment)


# Port Forwarding
> On `fw01` 

To set this up on our firewall we need to add the following rule:

http packets forwarded to web01

```bash
conf
set nat destination rule 10 description "HTTP to web01"
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 destination port 80
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit
save
```

ssh packets forwarded to jump (we setup after this, this is a preemptive firewall rule)

```bash
conf
set nat destination rule 20 description "SSH to jump01"
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 destination port 22
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
commit
save
```

We also need to add a modifier to allow ssh into jump which we haven't configured yet:

```bash
set firewall ipv4 name WAN_to_DMZ rule 20 action accept
set firewall ipv4 name WAN_to_DMZ rule 20 description 'allow SSH to jump01'
set firewall ipv4 name WAN_to_DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN_to_DMZ rule 20 destination port 22
set firewall ipv4 name WAN_to_DMZ rule 20 protocol tcp
```

We also still want to allow mgmt01 to manage jump01:

```bash 
set firewall ipv4 name LAN_to_DMZ rule 30 action accept
set firewall ipv4 name LAN_to_DMZ rule 30 description 'allow mgmt01 to access jump01 thru ssh'
set firewall ipv4 name LAN_to_DMZ rule 30 source address 172.16.150.10
set firewall ipv4 name LAN_to_DMZ rule 30 source port 22
set firewall ipv4 name LAN_to_DMZ rule 30 destination address 172.16.50.4
```

# Jump box
> Ubuntu server

>[!NOTE]
>💡A Jump Box is a system, normally exposing SSH, RDP or a VPN port to a less secure network.  It is typically located within a DMZ and is used as an initial access point for remote administration.  Once authenticated to the Jump Box, you can leverage its position in the network to pivot to internal systems (so can an attacker).  It is regularly used in industry when someone needs network access.  The Jump Box needs to be resistant to Bruteforce password attacks and be watched like a hawk. Its access to internal networks should be restricted to what it needs and no more. We are going to deploy one of these to the DMZ for our external web admin to use when administering the web server.

My setup for this system will be to fit the following requirements:
- Network: DMZ Network
- IP Address: 172.16.50.4/29
- hostname: jump-yourname
- Create named user sudo’er account


Also a quick gotcha is that we need to cable the box correctly, so just making sure to change the box the right VLAN in proxmox. Oh and snapshot it.

To start our config we are going to do something similar to the YAML I did in [Lab 03](https://github.com/LeoB1um/sec350/wiki/Lab-01%3A-Routing-and-DMZ#rw01) and the user add instructions in [Lab 01](https://github.com/LeoB1um/sec350/wiki/Lab-01%3A-Routing-and-DMZ#rw01)


Some differences with adding users. The commands in Lab 01 work but ubuntu requires you to do a bit extra. Therefore instead of using `useradd` to add a user I used `adduser`. It autofills information for you. 

- `sudo adduser <username>`
- `sudo usermod -aG <group> <username>`

Otherwise the rest of the commands work as intended


Heres my YAML file
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      addresses:
        - 172.16.50.4/29
      routes:
        - to: default
          via: 172.16.50.2
      nameservers:
        addresses: [10.0.17.2]
      dhcp4: no
```


# SSH keys

We were tasked with adding an ssh access to `jump01` from `rw01`

To do this we had to do a couple of things. However, all the firewall rules should have been done preemptively.

Because of this all thats left to do is to generate the key and copy it to the system. To do this run:

- `ssh-keygen -t ed25565`
- `ssh-copy-id <user>@<Ip of system>`

In this case we would be sshing to the eth0 ip address since we have it set to forward specific port access to ips on our DMZ. As such, trying to ssh directly to the system should fail. 


## mgmt01 -> jump01


So for this there are a couple things we need to do.

On jump01
- Make a new account named `<name>-adm`
- give the -adm account sudo 
- remove sudo from the other named account

On mgmt01
- make an sshkey if there isn't one already
  - `ssh-keygen -t ed25565`
- then copy it to jump01 under the new adm account
  - `ssh-copy-id <user>-adm@<Ip of system>`

at this point we can also secure our system by disabling password sign in and root sign in by disabling it in `/etc/ssh/sshd_conf`

I also edited the local hosts file to make life easier and added an entry for `172.16.50.4`


# Wazuh on Jump01
This is pretty simple to do. 

To install the wazuh agent we need to do a couple of things on jump01. First preliminary investigation:

whats the system: `cat /etc/os-release`
whats the architecture: `uname -m`

then we also need to temporarily allow our DMZ to access the internet.

start with altering the default actions of both WAN_to_DMZ and DMZ_to_WAN:

```bash 
set firewall ipv4 name WAN_to_DMZ default-action accept
set firewall ipv4 name DMZ_to_WAN default-action accept
```

then follow through with the wazuh instructions. 

Once finished we can revert the changes:
```bash
set firewall ipv4 name WAN_to_DMZ default-action drop
set firewall ipv4 name DMZ_to_WAN default-action drop
```

Now if security is of key concern we can also just pull the package to mgmt01 and then `scp` it to jump01.