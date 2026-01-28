### DHCP Server 
(Make sure your on a domain admin) 
- Start on your ad Select add roles and features 
- Add a DHCP server targeting your AD01
- Once its installed go to DHCP on server manager 
- Click more at the top for more dhcp configuration 
- Continue to "Complete DHCP configuration"
- Assign creds for users to join
- Once that is done go to DHCP manager 
- On IPv4 set the scope to an ip range of 150,175 
- and subnet mask to 255.255.255.0
- Leave add exclusive and delay page blank 
- on router (default gateway) page assign 10.0.5.2 as the router 
- complete the rest of the wizard with base configs 

### Wks
- Set IP address to Automatic instead of manual. 
- to test that you are getting connection 
- ipconfig /release
- ipconfig /renew 
- ipconfig /all 

### SNAPSHOT TIME 