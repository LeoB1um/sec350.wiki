# Network Diagram

<img style="width: 100%; height: 100%; object-fit: cover; object-position: center;" alt="network diagram sec350 week 3" src="https://github.com/user-attachments/assets/9947de04-7a3e-407b-ba28-127095e15bb7" />


# Info 
This lab improves our logging by configuring rsyslog to include timestamps and timezone information across multiple systems. We also setup mgmt01 and a fully configures log01 into a logging server that properly receives, forwards, and organizes system and authentication logs from Linux hosts and VyOS.

# Beginning
> Starting on rw01

If we inspect our logging, as of right now there is not any information that is useful.

we can see the current date and time by running `date` (since were on xubuntu. This may need `datetimectl` on other distros. I'm not sure how different ways there are to do this.)

However if we send a log with:

- `logger -t test timingiseverything` 

then look at the log that we made:
- `sudo cat /var/log/syslog | grep timingiseverything`

we get no indicator of timezone. As an interesting note, while `date` uses AM/PM, log files run in the 24hr time format. So if you see any time from 0-12 you can assume its AM. Additionally, we don't know what Timezone we're in, or what year the log happened in. 

To fix this we can navigate to rw01s main rsyslog.conf:
- `<vi/nano> /etc/rsyslog.conf`

and comment out the line `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`

then restart rsyslog

- `sudo systemctl restart rsyslog`

Then if you run the test again then you will see that the timestamp gains more detail.

## Next machines

For now we are going to ignore fw01 since VyOS has a much more complicated solution that can be circumnavigated by our logging systems. 

However we are going to be doing the same thing on web01 and log01
The only difference is we are going to be commenting out the line
- `module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")` 
since both are running Rocky 9.5 instead of xubuntu

The only other difference is that we need to search the messages file instead of the syslog file

so therefore the command list after restarting rsyslog should be this:

- `logger -t test TimeTestFrom<system>` 
- `sudo cat /var/log/messages | grep TimeTestFrom<system>`


# A new system
> Move to mgmt01 <br> Running xubuntu

For this system we need to:
- Place it on the **LAN** (cabling in proxmox)
- Give it the right IP
- Change default password
- Create named admin (using `adduser` not `useradd`)
- Create a [NAT source rule](../Lab-01:-Routing-and-DMZ#nat) for fw01 so mgmt01 has internet connection.
- Create a NAT source rule for fw01 so LAN can connect to the DMZ, but not the otherway around. 
- Install Chrome Remote Desktop


# Organizing logs
> move to log01
Having all of our remote logs stuffed into log01's `/var/log/messages` or `/var/log/secure` is not helpful. Remote logs should be segregated and ideally stored on reliable and redundant storage in a manner that supports dealing with discrete event types. As such I'm going to go over creating a directory hierarchy to add organization.

To start edit the rsyslog.conf file again.
- `(vi/nano) /etc/rsyslog.conf`

We are going to be commenting out the TCP and UDP syslog reception

This <br>
<img width="504" height="159" alt="image" src="https://github.com/user-attachments/assets/affc1ce7-6797-4899-91e3-080580f4e191" />

To this <br>
<img width="471" height="155" alt="image" src="https://github.com/user-attachments/assets/d79b8147-3c88-49a4-8e6b-699ef5578686" />

Then were going to work on a custom "drop-in" configuration file. 

we are going to be using the config file found [here](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) which you can use either curl or wget for. 

Ex.
- `sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`

>[!WARNING]
> When you run the wget command, you **MUST** be in the directory, `/etc/rsyslog.d`. If you download it and then move it later it won't work. Its probably got something to do with file permissions but I really have no clue. (I spent an hour and a half trying to figure it out)

then save the config file to `/etc/rsyslog.d` and restart rsyslog

> [!Note]
> This configuration file (03-sec350.conf) will dynamically create and name files based upon hostname, date and > process name. Input over udp 514 is associated with the RemoteDevice ruleset, which in turn uses the dynamic > template configuration called “DynFile”.

Now that the new config is setup we can test it by making a test log on web01 using logger. Same commands as earlier:
- logger -t test TimeTestFrom<system>
- sudo cat /var/log/messages | grep TimeTestFrom<system>

# Tracking login logs
> This was done on web01

If you do this wrong you can create a log loop and fill up your storage. 

To track logins on web01 all you have to do is:
1. Create a new .conf file in `/etc/rsyslog.d` on the system you are tracking logs on. 
2. Make sure that file has these lines:
  - `user.notice @<log server ip addr>`
  - `authpriv.* @<log server ip addr>`
3. save the file and reload rsyslog

You can then test the config by purposly failing your login when trying to ssh into the system that you put this dropin on and then checking the logserver.


# Logging on fw01
> also goes over how to change passwords on VyOS

To setup logging on VyOS you have to adjust the config to send authentication messages to log01. To do this all you have to do is enter config and then run:
- `set system syslog remote <log server IP> facility authpriv level info`

then save and commit changes

