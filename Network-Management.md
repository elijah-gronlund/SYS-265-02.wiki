### FW01 pfsense SNMP service.

---

- First step of this lab is to enable the SNMP service on our firewall via pfsense, this is pretty straight forward to get set up
- Log into pfsense then go to services -> SNMP, then configure it 

<img width="1279" height="807" alt="{AA630F4C-B1AC-4B8E-945C-04AEE05F82DA}" src="https://github.com/user-attachments/assets/bc650fe8-24bd-4951-af03-c4f382780658" />
<img width="1113" height="244" alt="{631E70B1-43CB-4EC8-938A-1A12E34C6DBF}" src="https://github.com/user-attachments/assets/29396838-e4c0-45f3-892b-d09300101c1d" />
- Once that is done restart the service 
<img width="1321" height="356" alt="{63C49B02-F00E-4E79-B0F8-8C52F50C46ED}" src="https://github.com/user-attachments/assets/61c224a9-67b9-40b4-baf1-ad88a6352214" />

---
### Configuring nmon

- first thing we need to do with out knew box is config it, new user, new pass, new configs, and disable ssh as root
- `sudo useradd -m YourFirstName && sudo passwd YourFirstName`
- `sudo usermod -aG wheel YourFirstName`
- `sudo passwd root`
- `sudo hostnamectl set-hostname YourLastNameVM`
- `sudo nmcli con mod ens18 ipv4.addresses 10.0.5.200/24`
- `sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2`
- `sudo nmcli con mod ens18 ipv4.dns "10.0.5.5"`
- `sudo nmcli con mod ens18 ipv4.dns-search "elijah.local"`
- `sudo nmcli con mod ens18 ipv4.method manual`
- `sudo nmcli con mod ens18 connection.autoconnect yes`
- `sudo nmcli con down ens18 && sudo nmcli con up ens18`

- Once that was completed I then went to my mgmt VM and created an A record as well as associated pointer
- This will allow me to ssh into my new VM 


<img width="988" height="764" alt="image" src="https://github.com/user-attachments/assets/4d6af73a-90c2-4f90-b634-a0ae94a73be3" />

- Once that has been completed start an SSH session from Powershell into out nmon01 box