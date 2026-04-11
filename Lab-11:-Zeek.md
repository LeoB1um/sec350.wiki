# Network Map
<img width="100%" height="100%" alt="network diagram sec350" src="https://github.com/user-attachments/assets/a8bbf564-3963-4124-aaec-469facb027a9" />


# Starting steps
First power off mgmt01 and add a 2nd network adapter in proxmox. Assign the new adapter to your `DMZ`. We are also changing the 1st original adapter to be on our `MGMT` VLAN.

We are configuring our DMZ IP as: 172.16.50.6/29
We are configuring our MGMT IP as: 172.16.200.13/28

I used this yaml file (nmtui was crashing out and I dont like it anymore)


```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 172.16.50.6/29
      nameservers:
        addresses:
          - 172.16.50.2
      routes:
        - to: default
          via: 172.16.50.2

    ens19:
      dhcp4: false
      addresses:
        - 172.16.200.13/28
```


We also need to change the hostname to `zeek01-<hostname>` because lab reasons.

Additionally we need to create a "temporary" rule that allows zeek01 to connect to the internet fully. Basically action accept from source.

```bash
set firewall ipv4 name DMZ_to_WAN rule 10 description "allow zeek to access internet"
set firewall ipv4 name DMZ_to_WAN rule 10 action accept
set firewall ipv4 name DMZ_to_WAN rule 10 source address 172.16.50.6
```

If you set everything up but it still doesn't connect to the internet you may also need to set a default route otherwise the traffic gets confused on where to go. To do this run:
- `sudo ip route add default via 172.16.50.2 dev ens18`

This section will have succeeded if you have:
- Two Ethernet ports
- The ability to ping systems on the DMZ and MGMT vlans
- The ability to connect to the internet via the DMZ


# Installing Zeek
Pretty simple install, especially since we were given the command in the lab:

```bash
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list

curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null

sudo apt update
sudo apt install zeek
```

The one thing to keep track of is what version your OS is. We're using Ubuntu 22.04 so this package works for us. But all you have to do is ensure that the package is correct for your OS.

Some other additional things are:
- Make sure to select the LocalOnly configuration if presented with any package configuration screens for Postfix.
- If asked to restart services, do so
- Zeek will be located in `/opt/zeek`


# Setting up node.cfg
node.cfg is located in `/opt/zeek/etc/node.cfg`. Make a copy of the original, name it something like `node.orig`. Then I deleted the remaining `node.cfg` and made a new one to copy this config in, edited for my system of course:

```bash
#SEC350
[logger]
type=logger
host=zeek-hermione


[manager]
type=manager
host=zeek-hermione

[proxy-1]
type=proxy
host=zeek-hermione

[worker-1]
type=worker
host=zeek-hermione
interface=ens160

[worker-2]
type=worker
host=zeek-hermione
interface=ens192
```

My interfaces were ens18 and ens19 respectively. I also made my hostname zeek01-leo. Thanks Joe. (ITS INGRAINED AAAAAAA)

# Network.cfg
Similar thing except we are just going to edit network.cfg which is located in the same location. 

We just need it to reflect our networks so as long as it has the lines: 
```
#sec350 networks:
172.16.50.0/29 sec350-DMZ
172.16.200.0/28 sec350-MGMT
```
you should be set.

# modifying log output
Zeek logs in a pipe delimited format which is kind of hard to read and even harder to parse.  We can change this default by modifying the `local.zeek` file. Append the following to the end of the `/opt/zeek/share/zeek/site/local.zeek` file:

- `@load policy/tuning/json-logs.zeek`

We also want to adjust the log rotation value in /opt/zeek/etc/zeekctl.cfg so that to rotates every 86400 seconds. To do this we need to edit the value `LogRotationInterval`. It should be right at the top but in vim, if you haven't entered insert mode and are still read only, you can search for strings with `/<text here>`
<img width="287" height="304" alt="image" src="https://github.com/user-attachments/assets/ad01499a-e978-4877-8e03-957e7ce0f874" />

# Adjusting root's PATH
Zeek needs to be root to work. So we need to add it to path. To do so run the following commands:

```bash
sudo su                                                        # switch to root user
echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile      # append zeek's bin directory to root's PATH permanently
source /root/.profile                                          # reload the profile to apply the change immediately
echo $PATH                                                     # verify zeek's bin directory is now in PATH
```

# Starting Zeek
Once all of this is setup we (as root) can run `zeekctl` (or `sudo zeekctl` if you're a user?) and then `deploy` in the zeek shell to start zeek

<img width="386" height="426" alt="image" src="https://github.com/user-attachments/assets/893256a2-73e5-4e3b-b3ae-22360519b3fb" />


# commands for the rest of the lab
Essentially you are going to be capturing raw packets and parsing them with zeek. On edge01 (old fw01) you need to run:

- `timeout 10 tcpdump -i eth0 -w /tmp/capture.pcap port 22 or port 53 or port 80`

then in the 60 seconds you gave yourself do the following on traveler:

1. Do an nslookup on google.com and champlain.edu or any website of your choosing. 
2. Visit another website on a web browser that you didn't nslookup
3. access your http site. 
4. Access jump via ssh. 
5. RDP ready to go

> [!TIP]
> I would preload all of the text so all you have to do is click through windows and hit enter a bunch of times. If you mess up you can reset with `ipconfig /flushdns` so that you don't have to deal with cached records. 

Once the tcpdump **naturally expires** (it may corrupt if you don't let it) scp it to your zeek box.

- `scp /tmp/capture.pcap <user>@172.16.50.6:~`

You can then parse the pcap file with:

- `/opt/zeek/bin/zeek -C -r ~/capture.pcap policy/tuning/json-logs.zeek`

Zeek will automatically separate the logs into dns.log, http.log, and ssh.log. 

For deliverable 3, grep dns.log for the sites you visited. 
For deliverable 4, grep http.log for `travelers` IP address (also known as the roaming system on your WAN network, if its been renamed since.)
For deliverable 5, grep http.log for the IP you used to connect to your webserver, probably the eth0 ip address
For deliverable 6, grep ssh.log for for `travelers` IP address. 

# Deliverable 7
Modify your tcpdump command 
`timeout 10 tcpdump -i eth2 -w /tmp/RDPcapture.pcap port 3389`

Use the RDP tunnel command from [[Lab 09: Adhoc VPN with SSH]]

Make an RDP connection

Copy the file over to Zeek01 once its ready
- `scp /tmp/RDPcapture.pcap <user>@172.16.50.6:~`

Parse it wth 
- `/opt/zeek/bin/zeek -C -r ~/capture.pcap policy/tuning/json-logs.zeek`

Honestly just do `cat rdp.log`. I only had two entries for it.

