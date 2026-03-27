## Intro
In this lab I will be working on making and setting up certificates as well as installing a CA on my AD01, and setting up a lovely Web of trust. We will also be setting up a Sub rooted CA onto mgmt01. 

---
### Part 1 Installing CA on AD01

On Mgmt01 we are going to go onto our server manager -> all servers -> ad01 -> Add Roles and Features -> Server Roles -> Active Directory Certificates services -> Role CA

- <img width="1065" height="692" alt="{F8305B17-A913-44D4-BC65-BD4F5052B337}" src="https://github.com/user-attachments/assets/7671558d-259f-4cde-b86f-44263352f960" />

During set up make sure your enterprise admin is being used for credentials on the CA -> elijah-dom@elijah.local -> again make sure to select CA again for a role. -> Specify this is the Enterprise CA, -> and a Root CA type (Remember mgmt01 is going to be our subordinate CA) -> create a new private key -> SHA512 key length:4096 -> Leave common name as is -> Change validity to 7 years

- <img width="496" height="238" alt="{19BAE184-7F0B-4D06-8D37-3B73967DD4D9}" src="https://github.com/user-attachments/assets/6a1b1ff7-0c64-4649-87b2-afe9ca8e85ef" />

Now that we have the CA installed and set up we need to give management CS tools so we can now manage out certificates. 

server manager > all servers > mgmt01 > add roles and features > features > remote server admin tool > role admin tools > active directory certificate services tools


ado1 > certification authority > elijah-ad01-elijah-ca ? properties > certificate #0 > details > copy to file > DER encoded binary > name: ad01-elijah-cert

- <img width="875" height="223" alt="image" src="https://github.com/user-attachments/assets/f2219467-93d1-438b-aa12-b218520c835e" />

---

## Part 2 Installing Subordinate CA on mgmt01

mgmt01 > server manager > all servers > amgmt01 > add roles and features > server roles > AD CS role (first one) > roles are CA and Certificate Enrollment Web Service > leave IIS config as is

Configure Active Directory Certificate Services on the destination server > CA and CA Enrollment Web Service (do one and then the other if there's an error) > Enterprise CA > Sub CA > Create New Key > SHA512 4096 bits > leave name as is > request cert from parent CA (ad01

- <img width="922" height="355" alt="image" src="https://github.com/user-attachments/assets/bad59827-b6e6-4349-ac93-03f6b47f2167" />

- <img width="668" height="371" alt="image" src="https://github.com/user-attachments/assets/625d67ad-b3cc-451a-903d-7d77368e7887" />

- Once that is done then we can finish with setup wizard and configure the next role

- <img width="342" height="185" alt="image" src="https://github.com/user-attachments/assets/2a58aab4-82b6-4598-b4fd-19d3e0daa5d9" />

- <img width="816" height="458" alt="image" src="https://github.com/user-attachments/assets/23a8aaee-0763-4b02-9dba-94ba7d69eba7" />

--- 
## Part 3 Champ Lab Template 

- Creating a custom cert from a cert template
- Navigate to elijah-mgmt01-elijah-ca (sub ca) > Certificate Templates > Manage > "User" Template > Duplicate Template
- General tab > Name: Champ Lab User
- Extensions tab > Edit > Add > Smart Card Logon

- <img width="1353" height="893" alt="image" src="https://github.com/user-attachments/assets/6b10abbb-9016-42ba-ba91-dbfb5352303b" />

- Subject Name tab > Remove "Include email name in subject name" and uncheck "email name"
- Security tab > Authenticated users can read, enroll, and autoenroll
- back on elijah-mgmt01-elijah-ca > Certificate Templates > New > Certificate Template to Issue > Champ Lab User

- <img width="494" height="695" alt="image" src="https://github.com/user-attachments/assets/b0fc9af1-2724-4dce-8cc4-98f1a55b0a2b" />

---
## Group Policy for Auto Enrollment 

- On Server Manager Search & Open Group Policy Management Console > Forest: elijah.local > Domains > elijah.local > Create a GPO, and Link it Here > Name: Champ Lab Users
- Click Champ Lab Users > Edit > User Configuration > Policies > Windows Settings > Security Settings > Public Key Policies > Certificate Services Client- Auto Enrollment > Select Enabled and All Boxes

- <img width="1087" height="709" alt="image" src="https://github.com/user-attachments/assets/c752b127-de87-42b0-9b24-7d38fc768339" />

- Check on wks01:
- gpupdate /force
- gpresult /r

<img width="864" height="937" alt="image" src="https://github.com/user-attachments/assets/ba21c041-0914-45e3-be07-e6619b820a20" />


