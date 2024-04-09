# Firewall
Made sure there were two network adapters, one for `LAN` and one for `WAN`. Started up pfsense and set `em0` to `WAN` and `em1` to `LAN`. `LAN' was set to `172.16.1.2` and `WAN` was set `172.16.1.127`. 

***
# Workstations
Turned on `w1`and changed the network adapter settings to LAN. Set the IP to `172.16.1.100`, the subnet to `255.255.255.0`, and the gateway and DNS to `172.16.1.2`. 

Repeated for `w2` but set the IP to `172.16.1.101`. 

***
# Firewall Continued
On w1 typed `172.16.1.2` into the search bar. Logged into pfsense as admin. Set hostname to `fw1`. Set the domain to `team5.local`. primary DNS was set to `8.8.8.8 `and RFC1918 Private Networks were allowed. 

***
# DC1 
Turned and changed network adapter settings to `LAN`. Typed `sconfig `and set the hostname to `dc1`. 

Then restart and enter network settings and set IP to `172.16.1.12`, the subnet to `255.255.255.0`, and the gateway to `172.16.1.2`.

After exiting to the command line evoked `powershell `and typed `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
and then `Install-ADDSForest -DomainName team5.local`

***

# DC2
Set the adapter to `LAN`; set the hostname to `dc2`; and using sconfig set IP to `172.16.1.13`, the subnet to `255.255.255.0` and the gateway to `172.16.1.2`. Join to domain `team5.local`

***
# MGMT01
Changed network adapter to `LAN'. After powering on set the hostname to 'mgmt01'. 

After rebooting, changed the adapter settings. IP was set to `172.16.1.14`, subnet `255.255.255.0`, gateway to `172.16.1.2`, and Primary DNS to `172.16.1.12`.

Started server manager and went to add roles and features and added the `DNS Management tools` and 'Remote Server Administration Tools' features to `mgmt01`. Then went to add servers and added `dc1` and `dc2'. Went to add roles and features and selected `dc2`. Added the `DNS server role', `DNS server tools`, `ADDS services`, `DNS services`, and `global catalog services`. 

Finished the configuration for `dc2` using the wizard. 
  
Set the alternate `DNS` to `172.16.1.13`.

Using `Active Directory Users and Computers` added user `team5 `and domain admin user `team5-adm'.

***
# Back to w1 and w2
Set primary DNS to `172.16.1.12` and alternate `DNS` to `172.16.1.13`.
Domain join to `team5.local'.

***
# Back to mgmt01
Using `DNS Manager`, add A records and PTR records for `fw1`, `dc1`, `dc2`, `w1`, and `w2`.


