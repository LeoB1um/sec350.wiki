# Network Diagram
<img width="100%" height="100%" alt="network diagram sec350(1)" src="https://github.com/user-attachments/assets/857b945e-f253-498a-8d9b-224508c9225d" />

# Introduction
This lab had us setting up an adhoc VPN via ssh. Really simple. 


## FW Configs
First we need to tweak our firewall rules a bit. 

We need to add rule 20 on our DMZ_to_LAN connection on edge01 (new firewall after assessment)

```bash
set firewall ipv4 name DMZ_to_LAN rule 20 description "Allows RDP connection from DMZ to LAN"
set firewall ipv4 name DMZ_to_LAN rule 20 destination address 172.16.200.11
set firewall ipv4 name DMZ_to_LAN rule 20 destination port 3389
set firewall ipv4 name DMZ_to_LAN rule 20 protocol tcp
set firewall ipv4 name DMZ_to_LAN rule 20 action accept
```

and we need to add a new rule allowing port 3389 from LAN to MGMT on fw-mgmt:

```bash
set firewall ipv4 name LAN_to_MGMT rule 20 description "Allows RDP connection from LAN to MGMT"
set firewall ipv4 name LAN_to_MGMT rule 20 destination address 172.16.200.11
set firewall ipv4 name LAN_to_MGMT rule 20 destination port 3389
set firewall ipv4 name LAN_to_MGMT rule 20 protocol tcp
set firewall ipv4 name LAN_to_MGMT rule 20 action accept
```

## SSH in
The goal of this lab is to RDP in from traveler. so we need to forward our RDP packets through jump01 with:

- `ssh -L [local_port]:[destination]:[destination_port] user@forwardingsystem`

so the command I used looked like this:
- `ssh -L 13389:172.16.200.11:3389 leo@10.0.17.113`

Three things of note here.

1. With this command if it opens an ssh session with jump it worked. You can check it with `netstat -ano | findstr 13389` and if you see a line like `127.0.0.1:13389` then it 100% worked. You can also make a headless session by adding the `-N` flag before `-L`

2. The reason the local port is different is because 3389 is taken by RDP locally. So our session can't send data back to it.

3. I have ssh forwarding on my firewall which is why I have to connect via the firewall IP not jump01s ip.

## to connect via RDP
Really simple. Just open RDP on Traveler and put `localhost:13389` or whatever local port you used and it should connect. If it didn't then your port may be currently in use.
