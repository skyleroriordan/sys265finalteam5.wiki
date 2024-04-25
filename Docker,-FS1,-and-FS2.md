# Util

# Docker
[Setup info:](https://github.com/skyleroriordan/sys265finalteam5/blob/main/dockerconfig)

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/112408779/ec7fe56c-24f3-4bde-8149-267175f42939)

### To set up the docker service

Installed prereqs: `sudo apt install apt-transport-https ca-certificates curl software-properties-common`

Added docker keys: `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

Added the docker repo: `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`

Installed docker using: `sudo apt update` `apt-cache policy docker-ce` `sudo apt install docker-ce`

Installed docker-compose: `sudo curl -L "https://github.com/docker/compose/releases/download/v2.5.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose` `sudo chmod +x /usr/local/bin/docker-compose`

### Docker Nginx

Pulled docker image: `docker pull nginx`

Created volume for nginx to run in: `docker volume create nginx-data`

Ran Container: `docker run -d --name nginx-team5 -p 80:80 =v nginx-data:/usr/share/nginx/html nginx`

Customized the [HTML File:](https://github.com/skyleroriordan/sys265finalteam5/blob/main/dockernginx)

![image](https://github.com/skyleroriordan/sys265finalteam5/assets/113953398/7d27a080-dd79-4cf5-bba4-289927af8d76)



# dfs1 & dfs2

Used sconfig to set hostnames. Restarted then set IP to `172.16.1.20 `for dfs1 and `172.16.1.25 `for dfs2. Set gateway, DNS servers and joined team5.local.

To allow ping requests had to run: `netsh advfirewall firewall add rule name="ICMP Allow incoming V4 echo request" protocol="icmpv4:8,any" dir=in action=allow`

On mgmt01added DNS records (A and PTR) and then added the servers in server manager. Added DFS Management Tools on mgmt01. Added DFS Replication server and DFS namespaces role to `dfs1` & `dfs2`.
 
Created a new share on `dfs1` and one on `dfs2` by using computer management then new share. Created a folder on each. 

Using the `DFS Management` tool created a new namespace on `mgmt01` called `dfshare`. Made a new folder on the namespace and added the shares from `dfs1` & `dfs2`. This prompted me to create a replication group. Added `dfs1` & `dfs2 `to it with `dfs1 `being the primary. 

## GPO 
Created a new OU called `workstations` and put `w1` and `w2` In it. Using `Group Policy Manager` created a new GPO in the OU called `workstation policies`. Edited the GPO to allow for remote desktop by enabling the rule: `Allow users to connect remotely using Remote Desktop Service`

To make the policy move user profiles and home directories to the dfs share, I edited the GPO `workstation policies` and edited the rule `Set user home folder` to be the dfs share. I also edited the rule `Set the roaming profile path for all users logging into this computer` to go to the dfs share.

To make a policy that applies corporate wallpaper to `w1`, `w2`, and `mgmt01` I first made an OU containing `mgmt01` and moved the OU called `workstations` into it. Then I created a GPO called `Wallpaper`. I then edited it and found the rule `Desktop Wallpaper` I specified the path to a jpg file stored on the dfsshare. 

