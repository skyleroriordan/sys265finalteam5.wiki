| Requirement | Description | Test |
| ----------- | ----------- | ---- |
| 1 | Redundant AD infrastructure using DC 1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. | [1](https://drive.google.com/file/d/19_ePUxDhSSESgSoqne8SClGJbfx8JKqJ/view?usp=drive_link) |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. |[2](https://drive.google.com/file/d/17xb2G_MeZNKQ8MD8jH-TIWnuufnTYKkc/view?usp=drive_link)| 
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [3a](https://drive.google.com/file/d/1ZEAJGUvLzqIiTJG4W9pbOgrM2F0u6Xe0/view?usp=drive_link) [3b](https://drive.google.com/file/d/145hUsiAKzNBPQfm8ad_dfsJaNHrNt3Lv/view?usp=sharing)|
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. | [4a](https://drive.google.com/file/d/1nECUAnjFoEkBnwLgmYsiMkHUG9SC2IPo/view?usp=drive_link) [4b](https://drive.google.com/file/d/1j-ItqGFz-JSPGz28yBCa3gbvidrtex8g/view?usp=drive_link)  |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. | [5](https://drive.google.com/file/d/1LQHnjym-HbrZePld7VU378wgbWCsaTja/view?usp=sharing) | 
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [6](https://drive.google.com/file/d/1Eg5ja3CzdbzmOj6uQ8lk5GQRJmmwi2l6/view?usp=drive_link)| 
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) | [7](https://drive.google.com/file/d/1Eqt1w_gStg6QhJ142LWW7oCx779Lp-2H/view?usp=drive_link)| 
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [8](https://drive.google.com/file/d/17Zn6zVSwcWX3Ue_uC95L1JzLh1N2vnUD/view?usp=sharing) | 
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. |[9](https://drive.google.com/file/d/1LQHnjym-HbrZePld7VU378wgbWCsaTja/view?usp=sharing) |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [10](https://drive.google.com/file/d/1Y1q5fldbQuBIKY26xPxu4EQef1vv-rM0/view?usp=sharing) | 
| 11 | Use Ansible to install an apt-package. | [11](https://drive.google.com/file/d/1fKEGYgIPDrMdYpsNw_C66gCIEj8Q5sLF/view?usp=sharing) |
| 12 | Use Ansible to install a yum package. | [12](https://drive.google.com/file/d/1j-ItqGFz-JSPGz28yBCa3gbvidrtex8g/view?usp=drive_link) |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [13](https://drive.google.com/file/d/1snM3PTu5gv7sJNhiJ0dn_JY1-bwJz6cm/view?usp=sharing) |
| 14 | Use Ansible to add a new Windows domain user. | |












