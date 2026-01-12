This page serves as a record of what I did and my troubleshooting steps for lab 1
# Network Map
> at the end of the first class


### RW01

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
<epic yaml file config yay>
```
  - run `sudo netplan generate` to make sure your file works
  - run `sudo netplan apply` to apply the changes to your network config

  - You can also run `sudo chmod 600 <name of YAML file>` to ensure the file is only accessable to the root user<br>
    Its not *required* for the config to work, but its a security risk thats easily fixable if you're deploying.

- Configure IP route to direct certain traffic to the organization’s DMZ
