# Network Map
No change from Lab 3

# Introduction
This lab has us managing traffic between our VLANS by implementing firewall functionality. 

Also take snapshots here if the firewall is functional.

# fw01
On `fw01` we are going to create our zones with the following commands:
```bash
conf
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
commit 
save
```

We are now going to make the default rule for fw01 `drop`. This means that any incoming or outgoing traffic that does not explicitly match an allowed rule is silently discarded.

To do this all we can run the following commands:

```bash
set firewall ipv4 name WAN_to_DMZ default-action drop
set firewall ipv4 name DMZ_to_WAN default-action drop
set firewall ipv4 name WAN_to_DMZ default-log
set firewall ipv4 name DMZ_to_WAN default-log
```

We are also going to assign them zones

```bash
set firewall zone WAN from DMZ firewall name DMZ_to_WAN 
set firewall zone DMZ from WAN firewall name WAN_to_DMZ 
commit
save
```

Now if we ping web01 from rw01 it should fail. We can check logs by running
- `tail -f /var/log/messages.1 | grep WAN` 

## Allowing inbound http to web01
For this we are going to append a rule to the firewall rule `WAN_to_DMZ`
Its goal is to allow http traffic to our DMZ. 

to do this we need to run the following commands:

```bash
set firewall ipv4 name WAN_to_DMZ rule 10 action accept
set firewall ipv4 name WAN_to_DMZ rule 10 protocol tcp
set firewall ipv4 name WAN_to_DMZ rule 10 destination address 192.168.50.10
set firewall ipv4 name WAN_to_DMZ rule 10 destination port 80

# Not nessacary but I wanted to describe it
set firewall ipv4 name WAN_to_DMZ rule 10 description "Allows HTTP traffic to web01"
```

This will allow traffic into our server **HOWEVER**, it will not allow traffic out of it. To do this we need to make a rule that allows all traffic that has made a successful connection out of our firewall again. To do this run:

```bash
set firewall ipv4 name DMZ_to_WAN rule 1 action accept
set firewall ipv4 name DMZ_to_WAN rule 1 state established

# Description
set firewall ipv4 name DMZ_to_WAN rule 1 description "Allows connections that have reached a system to leave"
```

## Connecting DMZ to LAN 
This is much the same as the commands for making the zone policies for connecting the DMZ and WAN together, just this time we are doing for the LAN network

same commands different rule names:

Default actions
```bash
set firewall ipv4 name LAN_to_DMZ default-action drop
set firewall ipv4 name DMZ_to_LAN default-action drop
set firewall ipv4 name LAN_to_DMZ default-log
set firewall ipv4 name DMZ_to_LAN default-log
```

Zone names
```bash 
set firewall zone LAN from DMZ firewall name DMZ_to_LAN 
set firewall zone DMZ from LAN firewall name LAN_to_DMZ 
```

If you have been reading through this documentation of my processes, you will notice that this will block all things trying to get to a device that isn't on my WAN, say our `wazuh01` logger. So in response to this some of the first ports we should unblock are ports `1514/tcp` and `1515/tcp`.

To do this, run:

```bash
set firewall ipv4 name DMZ_to_LAN rule 10 action accept
set firewall ipv4 name DMZ_to_LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ_to_LAN rule 10 destination port 1514-1515
set firewall ipv4 name DMZ_to_LAN rule 10 protocol tcp

set firewall ipv4 name DMZ_to_LAN rule 10 description "Allows wazuh agent to communicate with wazuh server"
```

We also need to create a rule for our LAN to DMZ that allows traffic to connect back

```bash
set firewall ipv4 name LAN_to_DMZ rule 1 action accept
set firewall ipv4 name LAN_to_DMZ rule 1 state established 
set firewall ipv4 name LAN_to_DMZ rule 1 state related 
```

## connecting to the internet
While our network is very secure now, we've gotten complaints from our employees that they cant access spotify, or really the internet for that matter when they are on our LAN. We need to allow clients to initiate any connections to the WAN. This one requirement can be the [Achilles Heel](https://en.wikipedia.org/wiki/Achilles%27_heel) of network security.  Clients in this zone typically need to initiate connections in a very permissive manner to do their jobs. We are definitely going to look at supplementary host based controls and restrictive web proxies later.

To create this rule all you need to do is run the following configuration:

```bash
set firewall ipv4 name LAN_to_WAN default-action drop
set firewall ipv4 name LAN_to_WAN default-log
set firewall ipv4 name LAN_to_WAN rule 1 action accept
```

We also need to set this up in the other direction, hence:


```bash
set firewall ipv4 name WAN_to_LAN default-action drop
set firewall ipv4 name WAN_to_LAN default-log
set firewall ipv4 name WAN_to_LAN rule 1 action accept
```

We also need to actually make the name a part of the correct groups so we need to run this command to finish it off

```bash
set firewall zone WAN from LAN firewall name LAN_to_WAN
set firewall zone LAN from WAN firewall name WAN_to_LAN
```

By the end of this section, if you run `show firewall zone` in regular shell you should get an output like this:

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/3c40db30-10c2-48ce-916b-6890f02fb0eb" />


## LAN to DMZ
This section we want anything from the `LAN` to be able to access port `80/tcp` on web01(172.16.50.3).
We also want only mgmt01(172.16.150.10) to be able to access anything on our `DMZ` through port `22/tcp`

To setup all access to port 80 from lan do:

```bash
set firewall ipv4 name LAN_to_DMZ rule 10 action accept
set firewall ipv4 name LAN_to_DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name LAN_to_DMZ rule 10 destination port 80
set firewall ipv4 name LAN_to_DMZ rule 10 protocol tcp

set firewall ipv4 name LAN_to_DMZ rule 10 description "Allows devices on LAN to access port 80 on web01"
```

to allow return packets from the DMZ we need to do: 
```bash 
set firewall ipv4 name DMZ_to_LAN rule 1 action accept
set firewall ipv4 name DMZ_to_LAN rule 1 state established 
set firewall ipv4 name DMZ_to_LAN rule 1 state related
```


To only allow ssh packets from 172.16.150.10 run:
```bash
set firewall ipv4 name LAN_to_DMZ rule 20 action accept
set firewall ipv4 name LAN_to_DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN_to_DMZ rule 20 destination port 22
set firewall ipv4 name LAN_to_DMZ rule 20 protocol tcp
```


# fw-mgmt
we have a couple goals for this section

for LAN to MGMT traffic we need to create a LAN_to_MGMT firewall that:
- Allows `1514,1515/tcp` from `LAN` to `wazuh`
- Allows `443/tcp` from mgmt01 on LAN to `wazuh`
- Allows `22/tcp` from mgmt01 on `LAN` to `wazuh`
- Allows established traffic back through the related firewall

For MGMT to LAN traffic we need to create a MGMT_to_LAN firewall that:
- Allows MGMT to initiate any connection to the LAN
- Allows MGMT to initiate any connection to the DMZ
- Allows established traffic back again
<br>

first some initial setup on the firewall:

```bash
conf
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
set firewall ipv4 name LAN_to_MGMT default-action drop
set firewall ipv4 name MGMT_to_LAN default-action drop
set firewall ipv4 name LAN_to_MGMT default-log
set firewall ipv4 name MGMT_to_LAN default-log
set firewall zone LAN from MGMT firewall name MGMT_to_LAN
set firewall zone MGMT from LAN firewall name LAN_to_MGMT
commit
save
```

<br>

>[!NOTE]
> The `action accept`, `state established`, `state related` rules are generally set to firewall `rule 1` since that is best practice. Firewalls may read rules hierarchically, lowest number first. I set them to rule 100 but that shouldn't cause an issue for this lab specifically. 

To set the LAN to MGMT traffic run:<br>
```bash
# Allow 1514-1515/tcp from LAN to Wazuh
set firewall ipv4 name LAN_to_MGMT rule 10 action accept
set firewall ipv4 name LAN_to_MGMT rule 10 description 'Allow 1514 TCP to Wazuh'
set firewall ipv4 name LAN_to_MGMT rule 10 protocol tcp
set firewall ipv4 name LAN_to_MGMT rule 10 destination port 1514-1515
set firewall ipv4 name LAN_to_MGMT rule 10 destination address 172.16.200.10

# Allow 443,22/tcp from mgmt01 on LAN to Wazuh
set firewall ipv4 name LAN_to_MGMT rule 11 action accept
set firewall ipv4 name LAN_to_MGMT rule 11 description 'Allow 443 TCP from mgmt01 to Wazuh'
set firewall ipv4 name LAN_to_MGMT rule 11 protocol tcp
set firewall ipv4 name LAN_to_MGMT rule 11 source address 172.16.150.10
set firewall ipv4 name LAN_to_MGMT rule 11 destination port 443,22
set firewall ipv4 name LAN_to_MGMT rule 11 destination address 172.16.200.10

# Allow established/related traffic back
set firewall ipv4 name LAN_to_MGMT rule 100 action accept
set firewall ipv4 name LAN_to_MGMT rule 100 state established 
set firewall ipv4 name LAN_to_MGMT rule 100 state related 
```
<br>

for MGMT to LAN traffic
```bash
# Create an address group for MGMT destinations (pretty cool huh)
set firewall group network MGMT_destinations network 172.16.150.0/24
set firewall group network MGMT_destinations network 172.16.50.0/29

# Single rule for MGMT to initiate any connection to LAN and DMZ
set firewall ipv4 name MGMT_to_LAN rule 10 action accept
set firewall ipv4 name MGMT_to_LAN rule 10 description 'MGMT can initiate any to LAN and DMZ'
set firewall ipv4 name MGMT_to_LAN rule 10 source address 172.16.200.0/28
set firewall ipv4 name MGMT_to_LAN rule 10 destination group network MGMT_destinations

# allowing return connections
set firewall ipv4 name MGMT_to_LAN rule 100 action accept
set firewall ipv4 name MGMT_to_LAN rule 100 state established 
set firewall ipv4 name MGMT_to_LAN rule 100 state related 
```

