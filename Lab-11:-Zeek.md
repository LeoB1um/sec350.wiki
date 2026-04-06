First power off mgmt01 and add a 2nd network adapter in proxmox. Assign the new adapter to your `DMZ`. We are also changing the 1st adapter to be on our `MGMT` VLAN.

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

Additionally we need to create a temporary rule that allows zeek01 to connect to the internet fully. Basically action accept from source.