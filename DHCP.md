### DHCP Server 
- Start on your ad Select add roles and features 
- Add a DHCP server targeting your AD01
- Once its installed go to DHCP on server manager 
- Click more at the top for more dhcp configuration 
- Continue to "Complete DHCP configuration"
- Assign creds for users to join 

<img width="597" height="443" alt="image" src="https://github.com/user-attachments/assets/8ba1c314-387f-4b9c-a0e5-26d81c47a451" />

- Once that is done go to DHCP manager 
- On IPv4 set the scope to an ip range of 150,175 
- and subnet mask to 255.255.255.0
- Leave add exclusive and delay page blank 
- on router (default gateway) page assign 10.0.5.2 as the router 
- complete the rest of the wizard with base configs 

### Wks
- 