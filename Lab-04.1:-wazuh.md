# Network Map
No change from lab 3

# Introduction
In the last lab `log01` got depreciated, but we still need logging. So in exchange I did initial setup on a ubuntu server named `wazuh01` which, as its name hints at, is going to be running wazah. 

# Installing
To start we need to install `wazah`, but specifically version 4.3. From what I heard we had configuration issues with what we were trying to do with 4.14.

To install the specific version of `wazah` this we need to run this command:

- `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i` 

Once wazah is installed you should be able to access the service by going to `https://<ip of system you installed wazah on>`
You will also see the username and password that came default with your install underneath it:


<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/a2ab7f4d-9152-4321-b825-4c9a9316f581" />


# Setting up groups

To create a group in the `Wazuh` management console, find the small arrow in the top left, then go `Management > Groups`

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/18e814fe-f953-4c62-a278-4a28cd479c08" />

In this menu I created a new group called `linix`

Then navigate to the original menu since we need to make an agent now. While I haven't figured out **yet** how to navigate to the `agents` menu through menuing, the dashboard has a handy `Add agents` button on the home page. 

Once in the `Agents` page we are going to select the following options(some only show up if you select previous ones before):

- Redhat/CentoS
- CentOS 6 or higher (Note, it will work on Rocky)
- x86_64
- 172.16.200.10 (wazuh IP address)
- Linux


It looks like this: 
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/2f02aab2-c4f3-4049-899a-0166c7b615bc" />


Then we can use the commands below to install wazuh on the systems that fit the requirements. The first of which is `Web01`.

Since copying between machines is hard I recommend using `scp` to copy the file cross systems.

- `scp /path/original/file user@<IP to other system>:/path/for/file/to/end/up`
 - Im not sure if it can read the `~` character (tilde/grave key)

you could alternatively SSH into the system and directly copy commands. 

Before we actually run the commands we are going to install `chkconfig` on `web01`. 

Then we can run the commands provided by the `Wazuh agent creation menu` in the order they say too. (we are using systemd comand syntax I.E. systemctl)


## Agent not showing up on dashboard
>troubleshooting 🤕

I had an issue where my agent would not show up on my wazuh dashboard.

Now, my initial setup was: put everything into a .txt, copy it over to `web01` and then run it: `bash commands.txt`. Yes `I didn't put sudo before bash`. I have no clue if that broke something (probably did), but my agent didn't get registered on my dashboard. The first thing I did was rerun the file with sudo. Didn't work. The second thing I did was open `port 1514/udp` on `web01` and restarted the service and restarted it, but that didn't work. Then I was checking config files, everything looked in order, but I also found that the agent was using `tcp` instead of `udp`. So I changed the open port to `1514/tcp` and removed the open `udp` port. After restarting, still nothing. 

To do a sanity check to see if I could even communicate with my wazuh machine I installed netcat on web01 and ran the command:

- `nc -zv 172.16.200.10 1514`

That told me that the port was open, but for some reason the agent wasn't talking to the server. Then I started looking through documentation on wazuh and found that you could check agent status with this command:

- `grep ^status /var/ossec/var/run/wazuh-agentd.state`

This told me that my agent state was `Pending`. After a bit more research I found that wazuh provides users with a manual registration script which can help if an agent disconnects and you need to reregester it or you're troubleshooting a connection. The command is:

- `/var/ossec/bin/agent-auth -m <wazuh server IP>`
 - In my case `<wazuh server ip>` was `172.16.200.10`

This registered my agent and it finally showed up on my dashboard. But only as never connected. So I checked the status in `wazuh-agentd.state` again and it still showed up as pending. I also ran:

- `ss -atunp`

Which told me that the status of the tcp connection was `SYN-SENT`. Then decided to look at the logs:
- `sudo cat /var/ossec/logs/ossec.log` (could have probably used tail)

I saw that I was unable to connect to the Auth service at `172.168.200.10:1515`. This made me realize that I had never opened `port 1515` and after checking whether it was using `tcp` or `udp` (it was using `tcp` It does by default) I opened it on my firewall. Now the keen eyed will have spotted the still lurking problem. The IP is wrong. 

🤦

Now thankfully this is not hard to fix. All you have to do is edit the ossec.conf file and change the IP to the correct one. To edit the file run:

- `sudo (vi/nano) /var/ossec/etc/ossec.conf`

Then find the spot where it says address right at the top and change it to the desired IP and save. Then reload the agent.

Code looks like this: <br>
<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/cd2b2cf8-1da0-4bcf-9a29-dec988568dee" />


Oh and for deliverables sake, the agent files are located in `/var/ossec`

### key locations
Configuration: `/var/ossec/etc/ossec.conf`
Shared Config: `/var/ossec/etc/shared/`
Logs: `/var/ossec/logs/`
Binaries: `/var/ossec/bin/`
Queue/State Files: `/var/ossec/var/run/`

