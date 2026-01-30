
<img width="630" height="626" alt="Screenshot 2024-12-09 030405" src="https://github.com/user-attachments/assets/ddc6fddf-5d13-4225-9633-0b85a3cdabcc" />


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
- Use sudo nmtui to set the following network configs 
- ipv4.addresses 10.0.5.11/24, gateway 10.0.5.2, dns "10.0.5.5", domain search "elijah.local"
- Once that was completed I then went to my mgmt VM and created an A record as well as associated pointer
- This will allow me to ssh into my new VM 


<img width="988" height="764" alt="image" src="https://github.com/user-attachments/assets/4d6af73a-90c2-4f90-b634-a0ae94a73be3" />

- Once that has been completed start an SSH session from Powershell into out nmon01 box
- use dnf to install some snmp utils 
- `sudo dnf install net-snmp-utils'
- check that it works via `snmpwalk -Os -c SYS265 -v2c fw01-elijah system`
- as well as `nslookup 10.0.5.2` (will have to install via `sudo dnf install dnsutils`)
-Then switch to web01 

### Web01 
- `sudo dnf install net-snmp utils-net-snmp`
- use the following command to make a copy of the config file `sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.backup`
- now we are gonna use `truncat -s 0` to clear the file 
- `sudo truncate -s 0 /etc/snmp/snmpd.conf`
- Now we have to edit the file, `sudo vi /etc/snmp/snmpd.conf
- PLug in the following configs 
<img width="531" height="109" alt="image" src="https://github.com/user-attachments/assets/17ef8392-720e-4c19-9940-ac0f54146543" />

---


- Now we have to enable snmp 
- `sudo systemctl enable snmpd && sudo systemctl start snmpd`
- `sudo systemctl status snmpd`
- `sudo firewall-cmd --permanent --add-port=161/udp`
- `sudo firewall-cmd --reload`

---

### AD01
- on Mgmt1 go to add roles and features 
- under features targeting your ad install snmp services 
- once that is installed restart AD 

### mgmt01 
- Same as the previous go to roles and features 
- under features and under, remote server administration tools, and and Feature administration tools, install snmp tools 
- The restart the server

### Firewal rules 
- Now we have to find a way to start a remote powershell session with out AD in order to edit a firewall rule blocking ssh
- on mgmt1 start a powershell session, and enter the following command 
- `Enter-PSSession -ComputerName ad01-savannah -Credential savannah\administrator`
- `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`
- Once is done we should be able to start computer management on ad01

<img width="1003" height="721" alt="Screenshot 2026-01-29 123723" src="https://github.com/user-attachments/assets/f08ebade-50e6-475b-812f-c4f9fa0aa828" />

- add SYS265 as an accepted community name 
- and nmon01-elijah as an accepted host ( I accidentally put ad here)


### Web01

- now we are back on web and we are going to install tcpdumb as well start a capture
- this way we will be able to capture some information and place it in a file as ascii text 
- `sudo dnf install tcpdump`
- Once that is installed then we are gonna start a tcpdump on port 161
- `sudo tcpdump -i ens18 port 161 -c10 -AAA`

- Then Switch to **nmon** once that capture is started run the following command
- `snmpwalk -Os -c SYS265 -v2c Web01-elijah system`

- Then if you check back on your web console you should have some traffic from the snmpwalk


<img width="931" height="511" alt="image" src="https://github.com/user-attachments/assets/2e8ed02d-2a42-40a0-a989-2f97dc2c0626" />

---

### TCPdump
- This is capable of capturing and displaying as well as often decoding different kinds of protocols across the network. using tcpdump you are able to filter different packets using different syntaxs in order to better troubleshoot or monitor the network.
- One cool thing I read it does is that it stores what ir finds in a binary format so you cannot open it in a text editor and read it 
-  https://www.redhat.com/en/blog/introduction-using-tcpdump-linux-command-line

### SNMPwalk
- This stands for simple network management Protocol, it was made for easy connections between a multitude of deices on a network. 
- It works by transmitting messages from a SNMP Manager in this case my Mgmt server, to a SNMP remote device, such as my ad, or web
- https://www.solarwinds.com/resources/it-glossary/snmp-walk 

### DNF install 
- One thing that I learned recently but did really know prior, is that DNF has replaced yum, and is the more up to date service. So from now on I am going to use that instead of yum since it is more up to date

