# DHCP1 and DHCP2
On both systems used `nmtui` to set the hostnames, gateway to `172.16.1.2`, the DNS servers to `172.16.1.12`and `172.16.1.13`, and the search domain to team5.local. 

Set DHCP1's IP to `172.16.1.10`and DHCP2's to` 172.16.1.11`.

To install the dhcp servers I used `sudo yum install dhcp`, and then `systemctl enable dhcpd`. 

used these to config the firewall for DHCP: `firewall-cmd --permanent firewall-cmd --add-service=dhcp`, `firewall-cmd --add-port=847/tcp --permanent`, `firewall-cmd --add-port=647/tcp --permanent` and `firewall-cmd --reload`

***

Then on DHCP1 edited the [config file](https://github.com/skyleroriordan/sys265finalteam5/blob/main/dhcp1configfile) /etc/dhcp/dhcpd.conf

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/113953398/52bc85ce-a700-45b0-acb3-022fde8becb0)

***
Then on DHCP2 edit [the file](https://github.com/skyleroriordan/sys265finalteam5/blob/main/dhcp2configfile) to like so

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/113953398/3716d85d-5d41-45c5-8b7c-9a3a79ce527d)

Then on both DHCP1 and DHCP2 use `systemctl start dhcpd`


# MGMT2
Setup info:

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/112408779/a681df7f-d98e-45d8-9aec-e4d6266f6e0d)

Steps taken to join to domain: `sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob- mkhomedir packagekit`

`sudo realm join team5.local`

Installed ansible `sudo apt install ansible sshpass python3-paramiko `

To make a Linux user, I used this playbook:

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/112408779/ecadb01e-38be-40d6-906b-cb7e1550e961)

The password needed to be hashed in order for the command to work, so I made a hash of the password that I wanted on the user. 

The command that I ran to run the playbook was:
`ansible-playbook -i inventory.txt linux_user/linux_user.yml` which returned this:

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/112408779/4d8a03e3-d527-4c0f-8835-0138927781eb)

Mind you, this is post running it for the first time, so the changed=0 is not accurate to the first run.
### Util 
network configs:

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/113953398/ea64d457-0a94-47c0-bd8e-a231ff9564e0)

To join util to domain used:  `sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob- mkhomedir packagekit`

`sudo realm join team5.local`

### Downloading Nmap onto Util

Prior to nmap installation, we needed to make a proper inventory file, which looks like:

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/112408779/fe0ee40a-4515-48b5-ae44-f47fb8789b57)

First the nmap playbook was created (pictured below), which is what will allow me to download nmap onto util from ansible.

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/112408779/e10d441c-766c-4199-b53e-80456127a81f)

Next, all we needed to do was run `ansible-playbook -i inventory.txt install_packages/nmap.yml` 


### Passwordless login on dhcp1, dhcp2, and util

added a user `deployer `and added to the sudo/wheel group on mgmt02, dhcp1, dhcp2 and util.

On mgmt02 used the following to create a ssh key to send to dhcp1, dhcp2 and util.

`ssh-keygen`
`ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@dhcp1`
`ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@dhcp2`
`ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@util`
`eval $(ssh-agent)`
`ssh-add -t 14400`

Installed ansible on util, dhcp1 and dhcp2 using `yum install python3-pip` and `pip3 install --upgrade pip` and then `pip3 install ansible`.
