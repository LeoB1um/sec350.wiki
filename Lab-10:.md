# Introduction

This lab focuses on setting up and monitoring Windows logging in a networked environment using Wazuh. Starting by configuring Active Directory Domain Services and joining a workstation to the domain. We also are installing Wazuh agents on both systems (domain controller and local system) to collect and analyze security events. Finally, we are going to perform a series of login and remote access tests to generate logs and verifying that Wazuh is functioning as intended.


# Setting up ADDS

Setting up ADDS is extremely simple. I followed the steps for the GUI installation via server manager which you can find [at learn.microsoft.com](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-#attach-a-server-to-an-rodc-account-using-server-manager)

# Adding wks01 to domain

Our domain controller is `mgmt02` and if we look at our network diagram we can see its sitting pretty behind `fw-mgmt`. The problem with this is that Domain Controllers need a couple of ports to function. But since we so nicely locked down our firewall, that means we need to poke a couple of holes and allow some traffic in through `fw-mgmt`. If you remember when we set it up we added two name rules:
1. `LAN_to_MGMT` which controls traffic coming from the LAN VLAN to the MGMT VLAN
2. `MGMT_to_LAN` which controls traffic coming from the MGMT VLAN to the LAN VLAN

The ports that we need to open are `53, 88, 389, 445, 464, 636, 3268-3269, 9389, and 49152-65535`

We need to allow outgoing connections from mgmt02 on ports 53, 88, 389, 445, 464, 636, 3268-3269, 9389
