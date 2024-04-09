# Firewall
First, make sure there are two network adapters one for LAN and one for WAN. Start up pfsense and set em0 to WAN and em1 to LAN. LAN was set to 172.16.1.2 and WAN was set 172.16.1.127. 

***
# Workstations
Now turn on w1 and change the network adapter settings to LAN. Set the IP to 172.16.1.100, the subnet to 255.255.255.0, and the gateway and DNS to 172.16.1.2. 

Repeat for w2 but set the IP to 172.16.1.101. 

***
# Firewall Continued
On w1 type 172.16.1.2 into the search bar. Log into pfsense as admin. Set hostname to fw1. Set the domain to team5.local. primary DNS was set to 8.8.8.8 and RFC1918 Private Networks were allowed. 

***
#DC1
Turn on and change network adapter settings to LAN. Type 