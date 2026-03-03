# Overview 

In this lab I will be using ansible to create some automated processes in order to streamline productivity as well as efficiency 

---
## Part 1 Configuration 
---

### Step 1 Controller 
---
Controller is an Ubuntu server so similar to same setup as ubuntu docker was. We also have to do similar things to set it up as we did with ubuntu 
- Ip Addr- 10.0.5.90/24
- Gateway: 10.0.5.2
- DNS Server: 10.0.5.5 
- Domain: elijah.local
- Create a named sudo user elijah, & another sudo user named ‘deployer’
- Add it to the DNS server

In order to configure network do the following 

```
cd /etc/neplan

sudo vi 00-installer-config.yaml
```
<img width="371" height="249" alt="image" src="https://github.com/user-attachments/assets/af540338-4cab-44e4-b3af-5f68c9528af7" />

**To make sure that the configs work and no syntax errors**

`sudo netplan apply`

- Then we have to change hostname
`sudo vi /etc/hostname`

<img width="132" height="46" alt="image" src="https://github.com/user-attachments/assets/cd0e7019-abc5-42c9-b3f6-749e5681c53b" />

- Now adding a new sudo user 
```
sudo adduser elijah

sudo usermod -aG adm elijah

id elijah
```

<img width="743" height="83" alt="image" src="https://github.com/user-attachments/assets/6f52ad28-d618-4c3f-8617-77f333b52f46" />

- Now follow the same process for deployer 

```
sudo adduser deployer

sudo usermod -aG adm deployer

id deployer
```

<img width="432" height="58" alt="image" src="https://github.com/user-attachments/assets/32436086-a4db-4eed-80dd-126ad28e6f86" />


- Now add them both to sudo 

`sudo usermod -aG sudo elijah/deployer`


<img width="557" height="68" alt="image" src="https://github.com/user-attachments/assets/9187fc93-8865-4802-92ee-ee5ab587b244" />

**Update the cloud.cfg so our hostname can stick.**

```
su - lily/deployer

sudo vi /etc/cloud/cloud.cfg
```
<img width="798" height="65" alt="image" src="https://github.com/user-attachments/assets/e5ba0515-f312-47fd-a86f-dd3faca3e4f1" />

`sudo reboot`

**Now we have to disable root ssh**

```
vi /etc/ssh/sshd_config

sudo service ssh restart

sudo service ssh start
```

<img width="233" height="103" alt="image" src="https://github.com/user-attachments/assets/e719bded-115d-488d-bbf2-6eda8d5fd0d1" />


<img width="524" height="37" alt="image" src="https://github.com/user-attachments/assets/3b12c9ed-db1a-4826-a89f-27c6288cbcd7" />


- Don't forget to create records for our DNS server 


<img width="433" height="299" alt="image" src="https://github.com/user-attachments/assets/ca00e88d-8463-41a7-9574-ebb84de54e1d" />

<img width="477" height="29" alt="image" src="https://github.com/user-attachments/assets/c987bf37-6167-40dd-adb8-2b8fe6113370" />
<img width="655" height="27" alt="image" src="https://github.com/user-attachments/assets/54b8a6ae-8220-4623-8ff9-e7807cbaea72" />

---
### Step 2 Ansible 1 - centos7
---
Now we have to set up our first ansible which I believe is a centos7 first thing we need to do is set it up with basic configs just like we did with ansible controller

- Ip Addr- 10.0.5.91/24
- Gateway: 10.0.5.2
- DNS Server: 10.0.5.5
- Domain: elijah.local
- Create a sudo user named ‘deployer’
- Add it to the DNS server 

`sudo nmtui`

<img width="630" height="329" alt="image" src="https://github.com/user-attachments/assets/2c313790-271a-43fb-ac0d-0f75223bb126" />

- Set hostname too

<img width="530" height="140" alt="image" src="https://github.com/user-attachments/assets/5692d514-bc3a-4ee8-8621-b6e42d3ece01" />

**Once that is done make sure to restart the network**

`sudo systemctl restart NetworkManager`

**Then we can add our deployer user**

```
useradd deployer

passwd deployer

usermod -aG wheel deployer
```
<img width="409" height="101" alt="image" src="https://github.com/user-attachments/assets/3703e89a-0ccb-4f1e-807e-71250e7439ec" />

**Again disable root SSH**
```
sudo -i

vi /etc/ssh/sshd_config

systemctl restart sshd

systemctl start sshd
```

<img width="198" height="110" alt="image" src="https://github.com/user-attachments/assets/3745f5cb-3346-4b06-823a-4c46cf76d55e" />


<img width="551" height="99" alt="image" src="https://github.com/user-attachments/assets/6928cffc-82d2-4084-9c91-34a6670df931" />

**Now add it to the DNS Server**

<img width="437" height="198" alt="image" src="https://github.com/user-attachments/assets/841bd9d3-3641-40d5-8cc2-52f3f8720ac2" />

<img width="487" height="24" alt="image" src="https://github.com/user-attachments/assets/6a296379-7303-4504-9669-943ea512791c" />

<img width="603" height="25" alt="image" src="https://github.com/user-attachments/assets/259faffc-5375-41ff-9423-94885ad8a371" />

---
### Step 3 - ansible02 setup - Rocky 
---
- Ip Addr- 10.0.5.92/24
- Gateway: 10.0.5.2
- DNS Server: 10.0.5.5
- Domain: elijah.local
- Create a sudo user named ‘deployer’
- Add it to the DNS server

`sudo nmtui`

<img width="749" height="350" alt="image" src="https://github.com/user-attachments/assets/55737f29-00c4-40ed-a02c-b329b2b0783e" />


<img width="536" height="153" alt="image" src="https://github.com/user-attachments/assets/0f603594-0f23-4cb0-9e74-f8733db3a1db" />

**Restart Network**

```
systemctl restart NetworkManager

systemctl status NetworkManager
```

**Adding the deployer sudo user**
```
useradd deployer

passwd deployer

usermod -aG wheel deployer
```
- A deployer account was already on my VM So I changed the password and added it to the wheel group.

<img width="400" height="87" alt="image" src="https://github.com/user-attachments/assets/3e32efd2-5b9d-4b6f-84c3-f68ae848d636" />

**Disabling root SSH**
```
sudo -i

vi /etc/ssh/sshd_config

systemctl restart sshd

systemctl start sshd
```

<img width="192" height="101" alt="image" src="https://github.com/user-attachments/assets/f642e9e3-3304-4706-862f-3da95adcc65f" />

<img width="596" height="66" alt="image" src="https://github.com/user-attachments/assets/41667403-75f0-4fe4-bcc4-fed4b83b7402" />

**Now add to DNS**

<img width="375" height="190" alt="image" src="https://github.com/user-attachments/assets/746512f6-e6da-406f-b7b3-475aaec43dde" />

<img width="485" height="29" alt="image" src="https://github.com/user-attachments/assets/283d1693-c10b-4e6e-815f-ee78c9270b7e" />


<img width="604" height="29" alt="image" src="https://github.com/user-attachments/assets/e14b2836-80fa-4866-9abb-714262d5871b" />

---

## Part 2 Installing Ansible 

### step 1 Installing Ansible 
```
sudo su - deployer 

sudo -i 

sudo apt install ansible sshpass python3-paramkio 
```

`ansible --version`

- To make sure it was installed 

<img width="874" height="240" alt="{F79CBFC2-B86F-4786-B5AE-FAB5D9DD683C}" src="https://github.com/user-attachments/assets/b92901ab-3d58-4479-8f64-f509a3d95e1b" />

### step 2 Creating requirements of password less login 

**Create /etc/sudoers.d/sys265 on all linux systems**
```
cd /etc/sudoers.d

vi sys265
```
<img width="439" height="73" alt="{3A1B66BA-461F-4571-86AC-542EE2D3FF6E}" src="https://github.com/user-attachments/assets/6a6be6b1-6b5f-4dbf-a522-1ca51b80b92e" />


- Now after that is made on all three boxes we need to make a public and private key on controller with a passphrase

`ssh-keygen -t rsa -C "sys265"`

<img width="540" height="407" alt="{5F1D5BE1-97D5-4652-810B-77FBA1587D99}" src="https://github.com/user-attachments/assets/5217920a-2022-4163-b12f-1c2011d81a07" />

Now we have to transfer the Pub key onto our ansible boxes using `ssh-copy-id -i ~/.ssh/id_rsa.pub username@hostname`

<img width="943" height="194" alt="{BDD6CE27-83F1-48DE-BD2E-8BF4EAA985EA}" src="https://github.com/user-attachments/assets/3c09f613-2d65-44a7-bf95-63d32bc51384" />
 
and 

<img width="933" height="192" alt="{9332B604-299A-4506-B286-E8BCCE4D2045}" src="https://github.com/user-attachments/assets/7ae3972b-c4d9-45a5-ad72-8b22dd68f36c" />

---

The following commands enable ssh-agent, ssh-agent can decrypt our private key so that we can have password less log in, we only will have to enter our passphrase. We are also going to extend the time needed to reenter credentials

```
cd

eval $(ssh-agent)

ssh-add -t 14400

ssh deployer@ansible02-elijah

```

<img width="439" height="73" alt="{3A1B66BA-461F-4571-86AC-542EE2D3FF6E}" src="https://github.com/user-attachments/assets/4945bb0d-b5a8-4099-96e6-ebbe45ec5bdc" />

- TA DAH
---
## Part 3 ansible galaxy 

### Step 1 Install ansible galaxy 
```
Still in ansible directory

ansible-galaxy install semuadmin.webmin -p roles/ 

vi roles/webmin
```

<img width="494" height="382" alt="{5CB4D6A3-4220-4A01-BE5B-9E342784FACC}" src="https://github.com/user-attachments/assets/df0517f2-d213-40f7-97cb-e997fe621384" />


Once that file is made run it 

`ansible-playbook -i inventory.txt roles/webmin.yml`


<img width="1238" height="653" alt="{8F19E1ED-0E53-44AB-B71F-5809FE260F90}" src="https://github.com/user-attachments/assets/c92140c6-9d9a-4499-b02c-d0bfaf3dc3a5" />


Once that successfully runs we are gonna want to ssh into ansible 2 and set 10000 as an open port on tcp and reload the firewall

```
sudo firewall-cmd --add-port=10000/tcp --permanent
sudo firewall-cmd --reload
```
Then we can navigate to ansible02-elijah 


<img width="1036" height="734" alt="{406630A0-8E43-4136-9657-8C6CC647B86C}" src="https://github.com/user-attachments/assets/1446fb46-06b2-4e58-b808-f5695d3270ba" />

### Step 2 New role implementing on asnible1

We have to create a new instance on ansible 1, First thing we are gonna need to do is remove ansible02 from our yml file, 

<img width="651" height="124" alt="image" src="https://github.com/user-attachments/assets/998c8f5c-be01-4d2f-8584-cc4d8a3e51b9" />


Once that is done we are gonna ssh into deployer and add a new port 

```
sudo firewall-cmd --permanent --add-port=80/tcp

sudo firewall-cmd --reload

sudo firewall-cmd --query-port=80/tcp
```

<img width="790" height="180" alt="image" src="https://github.com/user-attachments/assets/8ced6332-0b5a-4c7d-a5a5-a76d371774bc" />

**MAKE SURE TO DO IT ON THE RIGHT BOX ANSIBLE 1 NOT 2

<img width="385" height="105" alt="image" src="https://github.com/user-attachments/assets/0ac44039-1b1c-4f00-a0fb-c6b828252521" />



- Once that is done we are going back to controller and we are gonna create a new yml file for out website.

```
cd ansible/roles

ansible-galaxy role install allanroque.deploy_apache_server

vi apache.yml

```

<img width="629" height="183" alt="image" src="https://github.com/user-attachments/assets/bcaee832-919c-4b69-ba44-1598e07da3db" />

- Now we can run th playbook 

```
cd ..

ansible-playbook -i inventory.txt roles/apache.yml
```

Our Apache page can be viewed at "http://ansible01-elijah.elijah.local"

## Part 4

### Step 1 Windows Automation

First we need to prepare our windows box.

- First we need to install and start openssh on mgmt 

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

Start-Service sshd

Set-Service -Name sshd -StartupType 'Automatic'
```

- Then set the PowerShell to default ssh shell

```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

**Now we can SSH into mgmt from controller**

`ssh elijah-dom@elijah.local@mgmt01-elijah`

### Step 2 Ansible and windows 

- Edit the inventory file to appear as below 

<img width="577" height="215" alt="image" src="https://github.com/user-attachments/assets/8ed53142-e2ad-47f5-b76d-76d47df86178" />

Now win ping mgmt01 :)

<img width="1277" height="178" alt="Screenshot 2026-03-02 181656" src="https://github.com/user-attachments/assets/67caf913-d8dc-42ba-aa3d-5aadf4fc69a0" />

### Step 3 Preparing wks

- Add workstation into inventory under windows 
- Then make sure to open port 22/tcp on wks administer PowerShell 

```
netsh advfirewall firewall add rule name="Open Port 22" dir=in action=allow protocol=TCP localport=22

netsh advfirewall firewall add rule name="Open Port 22" dir=out action=allow protocol=TCP localport=22
```

Now add the following file to the ansible directory 

<img width="605" height="104" alt="image" src="https://github.com/user-attachments/assets/2be9b5f4-f5de-4ed8-a003-7bc17476fb9d" />


- Now install ssh service on wks same as before 

<img width="898" height="251" alt="image" src="https://github.com/user-attachments/assets/d4d2ee17-af82-40ae-95c8-a9474ff09e8d" />

Then set the execution policy to unrestricted 

`Set-ExecutionPolicy unrestricted`

- However had issues still with wks and was not able to log in over ssh I kept getting and error with the password or account being invalid,Still after looking over logs resetting passwords and etc still I have had no luck, So I will come back to this.  

- I have now fixed the issue It was a problem with my yml file, I have been trying to use ssh from ansible to wks instead of winrm, 

<img width="653" height="367" alt="image" src="https://github.com/user-attachments/assets/7f471398-3fea-4e9a-9e89-8e350604d032" />
---

- Now we are going to set up and install chocolatey 

This is going to be our yml file 

<img width="698" height="258" alt="Screenshot 2026-03-03 152400" src="https://github.com/user-attachments/assets/df80d7c7-7ea4-4a45-885b-0c96980c9048" />

-Then we run the playbook 


<img width="1425" height="454" alt="Screenshot 2026-03-03 152203" src="https://github.com/user-attachments/assets/6736e4d6-b947-4c1e-b1d8-f78970371b0d" />

- Then we have to make sure that its installed on mgmt, start an ssh sesstion from controller.


<img width="804" height="203" alt="Screenshot 2026-03-03 152605" src="https://github.com/user-attachments/assets/c4553168-24cf-4dbd-a1a2-6c57123e73b3" />

