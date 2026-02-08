# Network Diagram

<img style="width: 100%; height: 100%; object-fit: cover; object-position: center;" alt="network diagram sec350 week 4"  src="https://github.com/user-attachments/assets/eddd345d-946f-4c4b-8bf0-f6bcb4cdd8b3" />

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




# mgmt02
> Windows server 2019

Same kind of initial config as wks01. (The checklist)

There is one difference with adding a user which is that windows server uses lusrmgr.msc to manage users as a default. This actually makes things slightly easier since you can avoid menuing as much through the default windows settings. 
> I dunno I found it easier but after writing the explanation its slightly more menuing i think, I dunno I found it easier. 

To add a new user, navigate to the `Users` directory under Local users and groups, then right click in open open space in the area under the preexisting users. Then find `New User...` and fill in the information as prompted. Once your finished click ok and you have your new user! Since I need this user to be an Admin on the system I'm going to continue. Right click on the new user and find `Properties`, then in properties find `Member Of`. Then click `Add`, which will open the `Select Groups` menu. In the `Enter the objects names` section type `Administrator` then check names. It should autofill some information. If> I dunno I found it easier but after writing the explanation its slightly more menuing i think, I dunno I found it easier. 

