In this Lab we are setting up my fw01, ad01 , and wks01, and I also believe web01.


First step is to configure my Firewall

---

## Firewall



* I made sure to add network drivers 
* I Set net0 to WAN and net1 to LAN 
* Then I went through the steps to getting FW01 functioning 
- First I set up which interface was set to WAN and which was set to LAN
- Second I assigned each interface
- Then I assign each interface an IP I assign `10.0.17.105` to the WAN interface, and `10.0.5.2` to the LAN interface and set the upstream gateway `10.0.17.2`

---
## Workstation 

* After firewall is almost done being configured we have to set up workstation to access pfsense to finish set up
* First create a new account via add a user in settings and promote them to an administrator(skip all the Microsoft junk asking for emails) 
* Then go to control panel> Network and internet > Network and sharing -> Change adapter settings -> Ethernet -> Properties -> IPv4 and set the new IP to `10.0.5.100`, default gateway to `10.0.5.2` and DNS to `8.8.8.8` for now.
- Then go to https://10.0.5.2 and login with the associated credentials to pfsense 
- Once here follow the prompts and change the following, hostname:fw01-yourfirstname, Domain: yourfirsname.local, primary DNS server `8.8.8.8`, and make sure to uncheck block RFC1918 Private Networks. 
- Then test and ping `10.0.5.2` and google.com 

---

## Active directory 

* This one is pretty straight forward, first set ip address to `10.0.5.5` netmask ton `255.255.255.0` gateway to `10.0.5.2` and DNS to `10.0.5.2` also change the computer name and ensure manual windows update is selected.
* Then we have to install AD, do this via powershell
- Use the commands for proper instalation 

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
`Install-ADDSForest -DomainName elijah.local`

- Then you are all set for AD. 

---

## Management 

* More difficult simply because I have not configured one of these before but overall not hard, First is to set up network information 
* First set the IP address to `10.0.5.10`, default gateway is `10.0.5.2` our firewall, DNS server is the IP of ours which is `10.0.5.5` make sure to set the hostname as well to `mgmt01-elijah` 
- Once all those steps have been completed then we can finally domain join out MGMT
- Once its rebooted then we have to make sure to log into a Domain admin account not a local one
- then make sure to install the following features 
<img width="545" height="413" alt="image" src="https://github.com/user-attachments/assets/f5eb956f-45f3-40ef-a82e-e84dea309471" />
- Then add ad01 via server manager on mgmt01 
- After it is joined make sure to add a new domain user (first.lastname) and a domain admin account (first.lastname-adm)
- Also using DNS manager make sure to add a reverse lookup zone, and A record and PTR records for fw01, ad01, and mgmt01. 
- Then domain join WKS01, and make sure to create the associated records for it.

---

## Troubleshooting
- I had a Kerberos issue where I could not add my AD to my management VM to manage it. I looked at the error code and found out it was one where credentials where invalid, So I switched to my domain administrator and it worked.
- I when doing the Traceroute command, was not getting DNS resolution, I went and looked back and found out it was because I forgot about the loopback address, So i just changed that DNS address and I was able to resolve the traceroute.


<img width="918" height="516" alt="image" src="https://github.com/user-attachments/assets/ddff965f-4100-4cf6-a483-269b97de8a07" />

