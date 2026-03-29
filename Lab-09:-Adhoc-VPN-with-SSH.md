# Network Diagram
<img width="100%" height="100%" alt="network diagram sec350(1)" src="https://github.com/user-attachments/assets/857b945e-f253-498a-8d9b-224508c9225d" />

# Introduction
This lab had us setting up an adhoc VPN via ssh. Really simple. 


## FW Configs
First we need to tweak our firewall rules a bit. 

We need to add rule 20 on our DMZ_to_LAN connection.

```bash
set firewall ipv4 name DMZ_to_LAN rule 20 description "Allows RDP connection from DMZ to LAN"
set firewall ipv4 name DMZ_to_LAN rule 20 
set firewall ipv4 name DMZ_to_LAN rule 20 