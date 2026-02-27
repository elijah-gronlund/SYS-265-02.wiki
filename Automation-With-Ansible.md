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
- Domain: lily.local
- Create a sudo user named ‘deployer’
- Add it to the DNS server 

`sudo nmtui`

<img width="630" height="329" alt="image" src="https://github.com/user-attachments/assets/2c313790-271a-43fb-ac0d-0f75223bb126" />

- Set hostname too

<img width="530" height="140" alt="image" src="https://github.com/user-attachments/assets/5692d514-bc3a-4ee8-8621-b6e42d3ece01" />



