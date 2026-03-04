This is going to be a lab where we are going to be using some amazing and beautiful group policy on our ad
---

## Part 1 AD Preperation

### Step 1 New OU

- On AD go to Users and Computers, and create a new OU under elijah.local 

Once this is created and you have your new Test OU then we can add out elijah-user, and our wks

Now using powershell we are going to move them to a new ou 

```
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=elijah,DC=local"

Move-ADobject 'CN=elijah,OU=Test OU,DC=elijah,DC=local' -TargetPath 'OU=Software Deploy,DC=elijah,DC=local'

Move-ADobject 'CN=wks01-elijah,OU=Test OU,DC=elijah,DC=local' -TargetPath 'OU=Software Deploy,DC=elijah,DC=local'

get-ADOrganizationalUnit -Identity "OU=Test OU,DC=elijah,DC=local" | 
    set-ADOrganizationalUnit –ProtectedFromAccidentalDeletion $false

Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=elijah,DC=local" -Recursive -Confirm:$false
```
- Step 2 GPO

- For this part of the assignment we have to create a share on our mgmt server, so we have to go on server manager and install "File Server Resource Manager" 

on Server manager -> All Servers -> right click management -> Add Roles and Features 


<img width="962" height="257" alt="image" src="https://github.com/user-attachments/assets/8ffd0fa4-bd43-4231-921d-802594f23952" />

<img width="712" height="577" alt="image" src="https://github.com/user-attachments/assets/948a88f1-dc9d-4651-ad94-99bf951008b2" />

Then we have to start a share from MGMT on Server Manager go to "File and Storage Services" and create a new share

<img width="1183" height="409" alt="Screenshot 2026-03-04 123814" src="https://github.com/user-attachments/assets/1a02fc43-894f-4c4b-bba3-abd5d3a29647" />

- Once this Share is created we are gonna copy the putty install file over onto it, this way all our machines will have access to it.

<img width="1340" height="702" alt="Screenshot 2026-03-04 124454" src="https://github.com/user-attachments/assets/cae0c922-4a98-480a-800d-e008fc49b86e" />


Now you should be able to access it across the network 

<img width="724" height="782" alt="image" src="https://github.com/user-attachments/assets/32e7e9d8-e38f-47c8-a78f-a2c2c62cda54" />

- New Group Policy time!

Now that GPO management Needs to be installed, go to Add Roles and Features Wizard and add it under features

<img width="965" height="626" alt="image" src="https://github.com/user-attachments/assets/8a283315-8999-46e1-9060-352516b33127" />

- Now that we are in GPO we are going to make a software policy in order to install putty, First under SoftWare Deplot we are gonna create a new GPO called "Deploy SW"

<img width="921" height="310" alt="image" src="https://github.com/user-attachments/assets/4b1a461c-7917-4b59-bf4a-f607f97d42b4" />


