# Network Diagram

<img style="width: 100%; height: 100%; object-fit: cover; object-position: center;" alt="network diagram sec350 week 3" src="https://github.com/user-attachments/assets/9947de04-7a3e-407b-ba28-127095e15bb7" />


# Info 
This lab improves our logging by configuring rsyslog to include timestamps and timezone information across multiple systems. We also set up mgmt01 and fully configure log01 into a logging server that properly receives, forwards, and organizes system and authentication logs from Linux hosts and VyOS.

# Beginning
> Starting on rw01

If we inspect our logging, as of right now there is not any information that is useful.

We can see the current date and time by running 'date' (since we're on Xubuntu). This may require 'datetimectl' on other distributions. I’m not sure how many different ways there are to do this.

However, if we send a log with:

- `logger -t test timingiseverything` 

Then look at the log that we made:
- `sudo cat /var/log/syslog | grep timingiseverything`

We get no indicator of the timezone. As an interesting note, while date uses AM/PM, log files run in the 24hr time format. So if you see any time from 0-12, you can assume it's AM. Additionally, we don’t know what Timezone we’re in, or what year the log happened in.

To fix this, we can navigate to rw01s main rsyslog.conf:
- `<vi/nano> /etc/rsyslog.conf`

and comment out the line `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`

Then restart rsyslog with:

- `sudo systemctl restart rsyslog`

Then, if you run the test again, you will see that the timestamp gains more detail.

## Next machines

For now, we are going to ignore fw01 since VyOS has a much more complicated solution that can be circumvented by our logging systems.

However, we are going to be doing the same thing on web01 and log01. The only difference is that we will comment out the line:

- `module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")` 

since both are running Rocky 9.5 instead of Xubuntu

The only other difference is that we need to search the messages file instead of the syslog file.

Therefore, the command list after restarting rsyslog should be this:

- `logger -t test TimeTestFrom<system>` 
- `sudo cat /var/log/messages | grep TimeTestFrom<system>`


# A new system
> Move to mgmt01 <br> Running xubuntu

For this system, we need to:
- Place it on the LAN (cabling in Proxmox)
- Give it the right IP
- Change the default password
- Create named admin (using `adduser` not `useradd`)
- Create a [NAT source rule](../Lab-01:-Routing-and-DMZ#NAT) for fw01 so mgmt01 has an internet connection.
- Create a NAT source rule for fw01 so LAN can connect to the DMZ, but not the other way around.
- Install Chrome Remote Desktop


# Organizing logs
> move to log01
Having all of our remote logs stuffed into log01’s `/var/log/messages` or `/var/log/secure` is not helpful. Remote logs should be segregated and ideally stored on reliable and redundant storage in a manner that supports dealing with discrete event types. As such, I’m going to go over creating a directory hierarchy to add organization.

To start edit the rsyslog.conf file again.
- `(vi/nano) /etc/rsyslog.conf`

We are going to be commenting out the TCP and UDP syslog reception.

This <br>
<img width="504" height="159" alt="image" src="https://github.com/user-attachments/assets/affc1ce7-6797-4899-91e3-080580f4e191" />

To this <br>
<img width="471" height="155" alt="image" src="https://github.com/user-attachments/assets/d79b8147-3c88-49a4-8e6b-699ef5578686" />

Then were going to work on a custom "drop-in" configuration file. 

we are going to be using the config file found [here](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) which you can use either curl or wget for. 

Ex.
- `sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`

>[!WARNING]
> When you run the wget command, you MUST be in the directory, /etc/rsyslog.d. If you download it and then move it later, it won’t work. It's probably got something to do with file permissions, but I really have no clue. (I spent an hour and a half trying to figure it out)

then save the config file to `/etc/rsyslog.d` and restart rsyslog

> [!Note]
> This configuration file (03-sec350.conf) will dynamically create and name files based upon hostname, date, and > process name. Input over UDP 514 is associated with the RemoteDevice ruleset, which in turn uses the dynamic > template configuration called “DynFile”.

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

You can then test the config by purposely failing your login when trying to ssh into the system that you put this drop-in on and then checking the logserver.

But wait, what exactly is `authpriv`? Well, `authpriv` is a syslog classification used for authentication and authorization–related events. This includes SSH logins, failed authentication attempts, privilege escalation via sudo, and other security-sensitive access actions. Generally, `authpriv` messages are written to protected local log files rather than general system logs. On RHEL-based systems, these events are stored in `/var/log/secure`, while Debian-based systems store them in `/var/log/auth.log`.

With our drop-in, we told Linux to send logs for logins and privilege elevations to our log server for centralized logging.

# Logging on fw01
To set up logging on fw01, the system must be configured to forward authentication-related messages to log01.

To do this, enter configuration mode and run:

- `set system syslog remote <log server IP> facility authpriv level info`

Then save and commit the changes.

To verify that logging is working, you can intentionally trigger an authentication event on fw01 (such as a failed SSH login) and then move to log01 and check for a log made for the system fw01, since we have a drop-in set to configure log separation automatically. If you see a directory for fw01, then the authentication messages are being forwarded correctly.

# Final bits

## Changing VyOS password

To change a password for a user that already exists, you can run the command (in config mode)

- `set system login user <name> authentication plaintext-password <password>`

This changes the password of an existing user or makes a new one if the user doesn’t exist.
More documentation on VyOS Login/user management:
https://docs.vyos.io/en/latest/configuration/system/login.html
More documentation on VyOS Login/user management:
https://docs.vyos.io/en/latest/configuration/system/login.html

## Key Based Authentication
Surprisingly I don't have a github page for this yet. (UNTIL NOW)

SSH key-based authentication is essentially a system that allows you to remove passwords from the equation and makes connecting between machines more secure since it proves your identity cryptographically. (that's definitely a word)

Anyway to start you need to generate a key on the machine you're connecting with:
- `ssh-keygen -t ed25519 -C <key name>`

Then select a location for the key to be generated or leave it as the default.

You should select a passphrase for security. (unless lab environment, or if you don’t care.)

This will generate a private key and a `*.pub` public key

Then, once the public key is generated, all you have to do is run:

- `ssh-copy-id <user>@<ip>`

which will automatically append your public key to the authorized keys on the system specified. You can then test by just sshing into the system. 

Lastly you can secure the system a bit more by editing `/etc/ssh/sshd_config` and change `PasswordAuthentication` to `no` and `PubkeyAuthentication` if it's not already. You should also disable root login while you’re here.

Then, to finish, restart the ssh service on the system. something like
- `sudo systemctl restart sshd`


# Issues
Really this lab was pretty smooth sailing and I would have done it in about 3 hours total. However, It was not. 

The only issue I encountered is something that I cant explain. I had downloaded the github code from the gmcyber github to my home directory and then moved it to the correct directory afterward. However for SOME reason, still have no clue, it would not register the file as a config file at all. It just didn't exsist. I tried permissions changes, troubleshooting. At somepoint I figured out some kind of typo. However, I never got around to fixing the file. I decided to just try grabbing it again, same command, except this time I ran `wget` in `/etc/rsyslog.d` instead of the home dir and magically it fixed it. No clue why, just glad it worked. Probably easy to replicate too. 
