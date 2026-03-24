## Intro
In this lab I will be working on making and setting up certificates as well as installing a CA on my AD01, and setting up a lovely Web of trust. We will also be setting up a Sub rooted CA onto mgmt01. 

---
### Part 1 Installing CA on AD01

On Mgmt01 we are going to go onto our server manager -> all servers -> ad01 -> Add Roles and Features -> Server Roles -> Active Directory Certificates services -> Role CA

<img width="1065" height="692" alt="{F8305B17-A913-44D4-BC65-BD4F5052B337}" src="https://github.com/user-attachments/assets/7671558d-259f-4cde-b86f-44263352f960" />

During set up make sure your enterprise admin is being used for credentials on the CA -> elijah-dom@elijah.local -> again make sure to select CA again for a role. -> Specify this is the Enterprise CA, -> and a Root CA type (Remember mgmt01 is going to be our subordinate CA) -> create a new private key -> SHA512 key length:4096 -> Leave common name as is -> Change validity to 7 years

<img width="496" height="238" alt="{19BAE184-7F0B-4D06-8D37-3B73967DD4D9}" src="https://github.com/user-attachments/assets/6a1b1ff7-0c64-4649-87b2-afe9ca8e85ef" />

Now that we have the CA installed and set up we need to give management CS tools so we can now manage out certificates. 

server manager > all servers > mgmt01 > add roles and features > features > remote server admin tool > role admin tools > active directory certificate services tools

<img width="794" height="570" alt="{D58B1844-3A75-4BBE-9E88-561FA9D06620}" src="https://github.com/user-attachments/assets/cee2c35a-6789-44b4-8770-dca570d17bb3" />


--- 

