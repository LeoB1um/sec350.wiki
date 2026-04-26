# Disclaimer
Most of the final is stuff we've done in earlier labs, whether its how to setup a system or installing a wazuh agent. If you're stuck on something it is most likely in one of my previous labs. For what I have here 

# firewall rule collection

```bash
# Block ICMP from WAN to edge01
set firewall ipv4 input-filter rule 10 action 'drop'
set firewall ipv4 input-filter rule 10 description 'block ICMP from WAN'
set firewall ipv4 input-filter rule 10 protocol 'icmp'
set firewall ipv4 input-filter rule 10 inbound-interface name 'eth0'
commit 
save
```

```bash
# allows DMZ to do DNS resolutuion
set firewall ipv4 name DMZ_to_LAN rule 30 action accept
set firewall ipv4 name DMZ_to_LAN rule 30 description 'DNS Resolution'
set firewall ipv4 name DMZ_to_LAN rule 30 destination address 172.16.200.11
set firewall ipv4 name DMZ_to_LAN rule 30 destination port 53
set firewall ipv4 name DMZ_to_LAN rule 30 protocol tcp_udp
```

# Locking down user
- sudo chmod 700 /home/guest

I dunno, i wasn't too sure what I was supposed to do so I just modified the home directory and didnt give it sudo. There wasnt a guest account by default so.....

# Web Access Firewall (WAF)
Ok so I found out that Mod-Security is depreiciated for nginx, and has been since 2024. So the plan to just setup Mod-Security is a bust. As such I did a quick google search for another WAF that worked with nginx and I found SafeLine. Safeline is pretty easy to install and works with certs. I'll find out how hard it is later to use it when I set up https. (crossing fingers) Anyway setup:

### Step 0: Firewalls *sigh*
you could do this offline but its probably way harder, I just added a temp rule on my firewall that allows the systems in the DMZ to access the internet for this.

### Step 1: Initial install
This program needs [Docker](https://www.docker.com/) (version 20.10.14+) and [Docker Compose](https://docs.docker.com/compose/) (version 2.0.0+).

To install **Both** run:
- `curl -fsSL https://get.docker.com | bash`

Then once that's installed (check the versions) you can install safeline:
- `bash -c "$(curl -fsSLk https://waf.chaitin.com/release/latest/manager.sh)" -- --en`

Then just follow the prompts in the command line to finish the install. 

>[!NOTE]
> I Installed all this on nginx01

### Step 2: Configuring Safeline
At the end of the install you should have gotten a temp admin password. Use that to log to the dashboard on any system that can access it. Since its a gui access the only system that should be able to access it right now is traveler since there should currently be a rule that DMZ has unrestricted access to WAN. 

SafeLine defaults to opening a site on port `9443` so all you have to do is navigate to the IP address of `nginx01` and add the port to it. Then login with the credentials SafeLine gives you. 

Once logged in you should see this:<br>
![safeline dashboard](https://github.com/user-attachments/assets/97ab53f7-e2fd-4cc9-8be6-280c2d6fdee1)

First navigate to the Applications tab on the left and select `Add Application`

(Top left)<br>
![applications tab](https://github.com/user-attachments/assets/25ca74fc-0ca9-4197-bcfb-14e0a0d9f92e)

(Top right)<br>
![add application button](https://github.com/user-attachments/assets/bc9e883c-d219-436c-b4c8-d44fa3eab17f)

Once you click on the `Add applications` button you will be greeted with this menu:<br>
![app menu](https://github.com/user-attachments/assets/94d2c16b-9161-4400-9fbc-d98a98682689)

What I did for right now was this
Set:
```
Domain: 172.16.50.3 # nginx01 Ip address
port: # Leave 80, get rid of 443 for now.
Upstream: http://127.0.0.1:8080
Application Name: # Whatever you want it to be
```
![filled app](https://github.com/user-attachments/assets/376924f8-921e-46d5-b5a6-38d2dd294b05)

>[!Note]
> This will probably not let you add the application yet, so keep going

Lastly, you need to change the default port that the nginx server is running on to port 8080, since we are tunneling all traffic through SafeLine. if we leave both on port 80 theres a port conflict.

To do this locate the nginx config file at:
- `/etc/nginx/sites-available` 

and edit `default`.

Find the two lines 
```vi
listen 80;
listen [::]:80;
```

and change them to 

```vi
listen 127.0.0.1:8080;
```

Then run:
- `sudo nginx -s reload` 
to reload the configs.

You should be able to add the application and tunnel traffic thru SafeLine to the webserver. 

Then boom: WAF
![Waf working](https://github.com/user-attachments/assets/4383f4fe-2ee1-4d97-b340-351a6291098f)

# Certificate Authority Setup (god this sucks)

### CA Setup (MGMT02)
Installed AD CS role via Server Manager as an Enterprise Root CA named `leo-CA`.
Exported CA certificate via CA Properties → View Certificate → Copy to File → Base-64 encoded X.509 (.cer).

### nginx01 Certificate

Generate CSR on nginx01:
```bash
openssl req -new -newkey rsa:2048 -nodes -keyout nginx01.key -out nginx01.csr \
-subj "/CN=nginx01.leo.local" \
-addext "subjectAltName=DNS:nginx01.leo.local,IP:172.16.50.3"
```

Submit CSR on mgmt02:
```powershell
certreq -submit -attrib "CertificateTemplate:WebServer" nginx01.csr nginx01.cer
```

Transfer files to nginx01 via mgmt01:
```bash
scp leo-adm@172.16.200.11:"C:/Users/leo-adm/Documents/nginx01.cer" ~/
scp nginx01.cer leo@172.16.50.3:~/
```

Uploaded `nginx01.cer` and `nginx01.key` to SafeLine WAF for HTTPS termination on port 443.

### CA Distribution

**Linux (Firefox):**
Settings → Privacy & Security → View Certificates → Authorities → Import → check "Trust this CA to identify websites"

**Windows (wks01):**
Double click `ca-cert.cer` → Install Certificate → Local Machine → Trusted Root Certification Authorities

### Verification
Confirmed successful HTTPS via `https://nginx01.leo.local` from wks01 and Linux clients.


# CA passwordless SSH

### Generate SSH CA (on mgmt02)
```powershell
ssh-keygen -t ed25519 -f ssh_ca
```

### Generate User Keypairs

**On traveler (guest user):**
```bash
ssh-keygen -t ed25519 -f travelerkey
```

**On mgmt01 (admin user):**
```bash
ssh-keygen -t ed25519 -f mgmt01key
```

### Copy Public Keys to mgmt02 for Signing

**From traveler:**
```powershell
scp travelerkey.pub leo-adm@172.16.200.11:"C:/Users/leo-adm/Documents/"
```

**From mgmt01:**
```bash
scp mgmt01key.pub leo-adm@172.16.200.11:"C:/Users/leo-adm/Documents/"
```

### Sign Keys with CA (on mgmt02)
```powershell
# Sign traveler's key for guest account
ssh-keygen -s ssh_ca -I "traveler-guest" -n "guest" travelerkey.pub

## Sign mgmt01's key for admin account
ssh-keygen -s ssh_ca -I "mgmt01-admin" -n "jumpadmin" mgmt01key.pub
```

### Configure jump01 to Trust the CA

**Copy CA public key and signed certs to jump01 (via mgmt01):**
```bash
scp leo-adm@172.16.200.11:"C:/Users/leo-adm/Documents/ssh_ca.pub" ~/
scp ~/ssh_ca.pub leo@172.16.50.4:~/
```

**On jump01:**
```bash
sudo mv ~/ssh_ca.pub /etc/ssh/
echo "TrustedUserCAKeys /etc/ssh/ssh_ca.pub" | sudo tee -a /etc/ssh/sshd_config
sudo systemctl restart ssh
```

### Copy Signed Certs to Respective Machines

**On traveler:**
```powershell
# Place in ~/.ssh/
# travelerkey        -> private key
# travelerkey-cert.pub -> signed cert
ssh-add $env:USERPROFILE\.ssh\travelerkey
# May have to enable the ssh-agent
```

**On mgmt01:**
```bash
# Place in ~/.ssh/
# mgmt01key          -> private key
# mgmt01key-cert.pub -> signed cert
ssh-add ~/.ssh/mgmt01key
```

### Test Passwordless SSH

**From traveler to guest account:**
```powershell
ssh guest@172.16.50.4
```

**From mgmt01 to admin account:**
```bash
ssh jumpadmin@172.16.50.4
```


