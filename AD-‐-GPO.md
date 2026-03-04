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


