# Network Map

# Introduction
In the last lab `log01` got depreciated, but we still need logging. So in exchange I did initial setup on a ubuntu server named `wazuh01` which, as its name hints at, is going to be running wazah. 

# Installing
To start we need to install `wazah`, but specifically version 4.3. From what I heard we had configuration issues with what we were trying to do with 4.14.

To install the specific version of `wazah` this we need to run this command:

- `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`

