This page serves as a record of what I did and my troubleshooting steps for lab 1
# Network Map
> at the end of the first class


## RW01
> Road Warrior (Xubuntu)

Simple setup for this system
- Add sudo user
  - sudo useradd -m g users `<user>`<br>
    adds a new user in the users group
  - sudo usermod -aG sudo `<user>`<br>
    Adds an exsisting user to the sudoers file

- Change Hostname
  - sudo hostnamectl set-hostname `<new-hostname>`

- Configure IP configuration (ip, mask, gateway etc.)
  - Open up a netplan file or make a new one in */etc/netplan* <br>
    **`sudo [nano/vi] /etc/netplan/<netplan filename>`**
  - Add the network config to your YAML file <br>
something like:
```
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens18:
      addresses:
        - [10.0.17.13/24](http://10.0.17.13/24)
      routes:
        - to: default
          via: 10.0.17.2
      nameservers:
        addresses: [10.0.17.2]
      dhcp4: no
```
  - run `sudo netplan generate` to make sure your file works
  - run `sudo netplan apply` to apply the changes to your network config

  - You can also run `sudo chmod 600 <name of YAML file>` to ensure the file is only accessable to the root user<br>
    Its not *required* for the config to work, but its a security risk thats easily fixable if you're deploying.

## fw01
> Firewall (VyOS)

### Adding Network Adapters to ProxMox
There is a slight factor that we have to dance around for this device. Since we are handling networking virtually, you have to configure what network ports are what instead of plugging in physical cables. But in ProxMox its not particularly hard. All you have to do is find the VM you want to configure and select it, them find the hardware section then select: <br>

<div align="center">
<code>Hardware -> Add -> Network Device</code> <br> <br>
<img width="289" height="376" alt="image" src="https://github.com/user-attachments/assets/1362e86d-b554-47bb-9e14-3b6d9f7c5f53" />
</div>

### Configuring Network Adapters in ProxMox
Once you have your network adapter setup you can configure it by `Double Clicking`

<div align="center">
<img width="601" height="269" alt="image" src="https://github.com/user-attachments/assets/b277a622-8a68-439b-abd4-6cf95a33b72e" />
</div>

>[!NOTE]
>Once everything is setup you may need to restart the system

### Config on system

Now that the network adapters are setup you can begin to configure them on the machine

Interestingly VyOS is very similar to Cisco devices in the sense that to do configure things you need to enter the **Configure** mode which is done by running `configure` on your device. Like Cisco you will know you have entered the mode when the **~$** next to your user changes to a **#**.

To apply changes you must first use `commit` to commit them and then `save` to save them.<br> 
You can exit with `exit`

The first thing we are going to do is change the **hostname** of this device with
- `set system host-name <new-hostname>`

<br><br>
If **DHCP** has been configured and you **don't want** it then in configure mode you can run 
- `delete interfaces ethernet <port name> address dhcp`
> <port name> should be something like "eth0" in this case

<br><br>
We can also set descriptions about each interface on the device with:
- `set interfaces ethernet <port name> description <description>`

<br><br>
To check information about our ports we can run `show interfaces` to see. Running it while in configure mode will show you the full JSON file. 

To set static IPs to an interface you need to run 
- `set interfaces ethernet <port name> address <IP address>/<mask>`
> this runs with CIDR so the '/' is necessary


### Gateways and DNS 
Now that ports are configured correctly (they should be) you would think that the firewall would have internet connection, but since **DNS** was never setup, it has no clue what anyone is. It also has no idea where anything is since we also never told it where to look for anything. Anyway setting up this is also pretty simple. 

In configure mode we need to run 
- `set protocols static route 0.0.0.0/0 next-hop <default gateway>`
> 0.0.0.0/0 is a catch all to redirect all traffic that your device has no clue where to send to the set <default gateway>

To set up our default gateway

To set up our DNS we need to run
- `set system name-server <DNS IP>

Then `commit`, `save`, and DNS + Gateway is setup and you can test this with `ping google.com` or your favorite website of choosing.

### Configuring for NAT and DNS forwarding
> This is intended to be done after you have a 2nd system on your network to test with. Something like [web01](https://github.com/LeoB1um/sec350/wiki/Lab-01-%E2%80%90-Routing-and-DMZ#web01)

Since fw01 is sitting inbetween our router and network(s) need to tell it what to do with packets coming from our various networks.

#### NAT
To set up NAT you need to run the following commands

```bash
# Adds a description to a rule 
set nat source rule <rule-number> description "<description>"

# Specifies the name of the interface you are configuring (Ex. eth0)
set nat source rule <rule-number> outbound-interface name <wan interface>

# specifies the source of the packets, what ip are they coming from and 
# what subnet is it on (Ex.  10.0.1.0/29)
set nat source rule <rule-number> source address <source network>

# Sets the method of translation, check table below for different translation methods
set nat source rule <rule-number> translation address <translation method>
```

For this setup we used `masquerade` 

#### Table with methods

| Method | What it does | Example after `<rule-number>` |
|------|--------------|-------------------------------|
| Masquerade | Uses the outbound interface’s current IP | `translation address masquerade` |
| Static IP | Uses one fixed IP address | `translation address 203.0.113.10` |
| IP range / pool | Uses one IP from a defined range | `translation address 203.0.113.10-203.0.113.14` |
| Interface | Uses the interface IP (assumed static) | `translation address interface` |
| Port translation (PAT) | Translates or controls source ports | `translation port 1024-65535` |


#### DNS

After running the commands and setting up a rule, you should notice that you can ping **with IP** but **not domain**. This is intentional. DNS hasn't been setup *yet* but this short section will allow your firewall to forward DNS requests outside of your network.


#### Commands
```bash
#listens for DNS requests on the specified local address
set service dns forwarding listen-address <address>

#allows DNS requests from the specified IP range (CIDR notation)
set service dns forwarding allow-from <ipaddress>/<mask>

#forwards DNS queries to the system-configured DNS servers
set service dns forwarding system
```



## web01
> Webserver (Rocky Linux 9.5 "Blue Onyx") <br>
> In DMZ

#### initial config
For info on the commands used in this section you can find them [here](https://github.com/LeoB1um/SYS-255/wiki/Lab-3#Commands) as well as some other commonly used Linux commands

First ensure that your system is actually plugged into the right network. In physical, is the ethernet cable plugged in correctly on both sides (correct VLAN). If in a virtual environment, ensure that the system is on the correct subnet in your virtual environment. (I.E. ProxMox  [this](https://github.com/LeoB1um/sec350/wiki/Lab-01%3A-Routing-and-DMZ/_edit#configuring-network-adapters-in-proxmox) again.  

For this section we need to:
- Create a user (`useradd` and `passwd`)
- Add new user to the sudo group *wheel* (`usermod`) 
- Change champusers password (`passwd`) 
- Configure the IP, DNS, Gateway, and hostname with `nmtui`

#### httpd

Since this system is a webserver we need something to host a webpage. For this we are using Apache.

[Here is how](https://github.com/LeoB1um/SYS-255/wiki/Installing-and-Configuring-Apache-on-Rocky-Linux-8-9) to install Apache on Rocky.

#### some hidden rw01 config
While i would have liked to keep this inline with the other config for rw01 it just doesn't make sense. 
As of right now, rw01 is the only system where we have a GUI. Therefore it allows us to test the webpage we just setup on. But to do that we need to tell rw01 where web01 is since its not on the same subnet. 


To do this we need to do some network config. First find the connection management icon in the top right of your gui and locate the `Edit Connections` button:

<div align="center">
<img width="615" height="401" alt="image" src="https://github.com/user-attachments/assets/7d6e52c9-01d5-48ab-968b-b777725f7a85" />
</div>

Then locate the network you want to configure and **double click** on it:<br>
>mine is netplan-ens18

<div align="center">
<img width="991" height="242" alt="image" src="https://github.com/user-attachments/assets/60196867-7c33-4b6c-8584-079e47407cd1" />
</div>

Then locate the routes button
<div align="center">
<img width="1002" height="770" alt="image" src="https://github.com/user-attachments/assets/fe257e13-7883-4105-bbfd-cc972c8e95f2" />
</div>

Then fill in the information with address being the network address, netmask matching your CIDR, and gateway being the default gateway for that subnet. 
<div align="center">
<img width="753" height="459" alt="image" src="https://github.com/user-attachments/assets/ad5fb3f5-8cca-442b-aef8-c6a19fc4004f" />
</div>

After saving and restarting your network (not sure if you have to restart the daemon, but I just disconnected and reconnected) you should be able to connect to your webpage.

<div align="center">
<img width="1930" height="1159" alt="image" src="https://github.com/user-attachments/assets/29e35ec2-fb13-4a9e-818d-e9e15885d87e" />
</div>

## log01
> System for logging
> Temporarily on DMZ

This system follows the same [initial config](Lab-01%3A-Routing-and-DMZ#initial-config) as web01

<br>
### rsyslog

rsyslog is a system for logging activity on your network. 

If you don't have this installed already, though it should be (default program), you can install it with `sudo dnf install rsyslog` and enable it with the same commands used to start Apache that were used earlier. (switching `httpd` for `rsyslog`)

For rsyslog to be useful on our network we need port 514 open on both **TCP** and **UDP**. We can modify the command we used earlier too add ports for Apache just changing what port and protocol (i.e. 514/udp & 514/tcp respectively)

Then remember to restart the firewall.




