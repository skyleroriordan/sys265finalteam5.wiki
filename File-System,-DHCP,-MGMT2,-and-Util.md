# DHCP1 and DHCP2
On both systems used `nmtui` to set the hostnames, gateway to `172.16.1.2`, the DNS servers to `172.16.1.12`and `172.16.1.13`, and the search domain to team5.local. Set DHCP1's IP to `172.16.1.10`and DHCP2's to` 172.16.1.11`.

To install the dhcp servers I used `sudo yum install dhcp`, and then `systemctl enable dhcpd`. 

Used firewall-cmd --permanent 



### File System 1
Pass: `Test12345!`

### MGMT2
Setup info:

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/112408779/a681df7f-d98e-45d8-9aec-e4d6266f6e0d)

Steps taken to join to domain: `sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob- mkhomedir packagekit`

`sudo realm join team5.local`

### Util


### Docker
Setup info:

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/112408779/ec7fe56c-24f3-4bde-8149-267175f42939)


