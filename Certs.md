## Intro
In this lab I will be working on making and setting up certificates as well as installing a CA on my AD01, and setting up a lovely Web of trust. We will also be setting up a Sub rooted CA onto mgmt01. 

---
### Installing CA on AD01

On Mgmt01 we are going to go onto our server manager -> all servers -> ad01 -> Add Roles and Features -> Server Roles -> Active Directory Certificates services -> Role CA

<img width="1065" height="692" alt="{F8305B17-A913-44D4-BC65-BD4F5052B337}" src="https://github.com/user-attachments/assets/7671558d-259f-4cde-b86f-44263352f960" />

During set up make sure your enterprise admin is being used for credentials on the CA -> elijah-dom@elijah.local -> again make sure to select CA again for a role. -> Specify this is the Enterprise CA, -> and a Root CA type (Remember mgmt01 is going to be our subordinate CA) -> create a new private key -> SHA512 key length:4096 -> Leave common name as is 


--- 

