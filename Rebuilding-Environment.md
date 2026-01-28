Started 12:55 am 1/27/26
### Hardware 
- First step was adding every single network driver and setting them to e1000
- Then booting up the firewall and assigning the interfaces 

### Firewall 
- Simple stuff assigned wan ip 10.0.17.105
- set upstream gateway 10.0.17.2
- set lan ip address 10.0.5.2
- allow ssh via option 14 on interface
- then tested ping to google.com and got resolution 
---
### Workstation
-Frist thing I did was set up my network to get connectivity 
- Set ip to 10.0.5.100, gateway 10.0.5.2 subnet 255.255.255.0, dns 10.0.5.2
- then went to pfsense site http/10.0.5.2
- configured pf sense changed hostname of FW to fw01-elijah
- set domain to elijah.local
- set upstream gateway to 10.0.17.2
- uncheck block RFC1918 private networks
- then go to DNS resolver and change outgoing interface from all to WAN
- Create new user on wks elijah, set password and hostname wks01-elijah
- restarted wks after that 

---
### Ad01 server core
- change password on login
- Set network adapter settings ip 10.0.5.2 subnet 255.255.255.0, default gateway 10.0.5.2, dns 10.0.5.2
- chang computer hostname ad01-elijah and restart, then invoke powershell
- install dns via the following commands 
- `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
- `Install-ADDSForest -DomainName elijah.local`
---
### Management
- Change admin pass upon log in when prompted
- Then use sconfig to change network settings ip 10.0.5.10, subnet /24 default gateway 10.0.5.2, dns 10.0.5.5
- change hostname to mgmt01-elijah 
- Once above is done join the domain via administrator credentials 
- Then install the following roles and features shown i lab documentation.
- Create two new users one domain user and one domain adm via users and computers 
- add ad01-elijah to server manager 
- Once ad01 is added create, A records, adn PTR records, as well as a reverse look up zone
- ptr records should include (ad01-elijah:ip10.0.5.5)(mgmt01-elijah:ip10.0.5.10)(fw01-elijah:ip10.0.5.2
---
### Join Workstation 
- Change wks dns to 10.0.5.5 and join it to the domain then check records
- Looks awesome sauce

### SNAPSHOT TIME 



