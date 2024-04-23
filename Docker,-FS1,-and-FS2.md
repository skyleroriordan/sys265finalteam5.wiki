# Util

# Docker
Setup info:

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/112408779/ec7fe56c-24f3-4bde-8149-267175f42939)

# dfs1 & dfs2

Used sconfig to set hostnames. Restarted then set IP to `172.16.1.20 `for dfs1 and `172.16.1.25 `for dfs2. Set gateway, DNS servers and joined team5.local.

To allow ping requests had to run: `netsh advfirewall firewall add rule name="ICMP Allow incoming V4 echo request" protocol="icmpv4:8,any" dir=in action=allow`

On mgmt01added DNS records (A and PTR) and then added the servers in server manager. Added DFS Management Tools on mgmt01. Added DFS Replication server and DFS namespaces role to `dfs1` & `dfs2`.
 
Created a new share on `dfs1` and one on `dfs2` by using computer management then new share. Created a folder on each. 

Using the `DFS Management` tool created a new namespace on `mgmt01` called `dfshare`. Made a new folder on the namespace and added the shares from `dfs1` & `dfs2`. This prompted me to create a replication group. Added `dfs1` & `dfs2 `to it with `dfs1 `being the primary. 



