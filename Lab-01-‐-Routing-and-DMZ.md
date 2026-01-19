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

Since fw01 is sitting inbetween our router and network(s) need to tell it what to do with packets coming from or various networks

#### NAT


```bash
set nat source rule <rule-number> description "<description>"
set nat source rule <rule-number> outbound-interface name <wan-interface>
set nat source rule <rule-number> source address <source-network>
set nat source rule <rule-number> translation address <translation-method>
```

# continue work here (stopped at p12 of doc)

## web01
> Webserver (Rocky Linux 9.5 "Blue Onyx") <br>
> In DMZ

For info on the commands used in this section you can find them [here](https://github.com/LeoB1um/SYS-255/wiki/Lab-3#Commands) as well as some other commonly used Linux commands

For this section we need to:
- Create a user (`useradd` and `passwd`)
- Add new user to the sudo group *wheel* (`usermod`) 
- Change champusers password (`passwd`) 
- Configure the IP, DNS, and Gateway with `nmtui`



