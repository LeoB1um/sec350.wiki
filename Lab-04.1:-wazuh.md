# Network Map

# Introduction
In the last lab `log01` got depreciated, but we still need logging. So in exchange I did initial setup on a ubuntu server named `wazuh01` which, as its name hints at, is going to be running wazah. 

# Installing
To start we need to install `wazah`, but specifically version 4.3. From what I heard we had configuration issues with what we were trying to do with 4.14.

To install the specific version of `wazah` this we need to run this command:

- `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i` 

Once wazah is installed you should be able to access the service by going to https://<ip of system you installed wazah on>
You will also see the username and password that came default with your install underneath it:


<img width="699" height="51" alt="image" src="https://github.com/user-attachments/assets/a2ab7f4d-9152-4321-b825-4c9a9316f581" />
