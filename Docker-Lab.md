
### The Goal of this lab is to configure my docker01 VM and understand a little bit about docker.

<img width="630" height="626" alt="Screenshot 2024-12-09 030405" src="https://github.com/user-attachments/assets/25c4afcc-0de7-4d7e-a6cb-c574db536d60" />

---

## Networking 
---
- Check on network adapter
- docker01-elijah ip: 10.0.5.12/24
- default gateway ip: 10.0.5.2
- DNS Server ip: 10.0.5.5
---
### Networking & Setup 
---
> Net plan Guide; https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux
- `sudo vi /etc/netplan/00-installer-config.yaml`
- <img width="430" height="229" alt="{19079DC0-6A6A-4634-86FC-35CE8AA6DA37}" src="https://github.com/user-attachments/assets/508f9289-b2c6-4f50-bafc-052769b7ce0b" />
- `sudo netplan try`
> This can test to see if it works
- `ifconfig(install using sudo install net-tools)`
> Hostname can be changed via `hostnamectl set-hostname docker01-elijah`
---
### Hostname, Hostfile, Users
---
- `sudo vi /etc/hosts`
- `add docker01-elijah to ipv4 section`
> Change the preserve_hostname to true and add your hostname 
- `sudo vi /etc/cloud/cloud.cfg`
- <img width="485" height="45" alt="{7827A6C0-E9C5-4B87-850B-F3189EEA2891}" src="https://github.com/user-attachments/assets/d5549840-359a-4db2-bed0-b2e88d53e2b6" />
> Named sudo user 
- `sudo adduser elijah`
- `sudo usermod -aG sudo elijah`
- `groups elijah`
> Disbale root SSH quick 
- `sudo vi /etc/ssh/sshd_config`
- <img width="145" height="73" alt="{85C122A4-9836-4CE1-BADC-60CA1AA3F21C}" src="https://github.com/user-attachments/assets/615e25b0-e86d-4f50-bd90-fd7dbc25ea73" />
---
### Join the Realm!
---
- `sudo apt-get update`
- `sudo apt install realmd samba`
- `sudo realm discover elijah.local
    - Install any extra or needed packages 
    - <img width="586" height="366" alt="image" src="https://github.com/user-attachments/assets/a469364f-2a6d-4ce3-9898-55bcecbadb49" />
- `sudo realm join elijah.local -u -elijah-dom`(I believe that is the admin account)
- `realm list` (Double check we are in)
--- 
### Add DNS records on mgmt01
- mgm01 -> Server Manager -> ad01-elijah-> DNS manager -> Forward Lookup Zones -> elijah.local -> New Host (A or AAAA)
- <img width="557" height="485" alt="image" src="https://github.com/user-attachments/assets/240e5d43-aef8-48bb-a6bd-6b317ee47b03" />
---
### Install Docker 
``` 
- sudo apt install apt-transport-https ca-certificates curl software-properties-common
- curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
- sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable
- apt-cache policy docker-ce
- sudo apt install docker-ce
- sudo systemctl status docker
- sudo usermod -aG docker elijah
- su - elijah
- groups
- docker version
```
---
### Docker Compose 
```
- sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docler-compose
- sudo chmod +x /usr/local/bin/docker-compose
- docker-compose --version
```
> test using a hello message to make sure it works 
- `docker run --rm archlinux:latest /bin/echo "HELLO SYS265 FROM ELIJAH THE GOOB OF GOOBERNETIES"`
- `docker run` this will be run from a new container

---
### Wordpress
---

- `mkdir DockerizedWordPress`
- `cd /DockerizedWordPress`
- `vi docker-compose.yaml`
- <img width="554" height="507" alt="{28BA724A-CFDD-4479-999A-E1F8D98E7A5A}" src="https://github.com/user-attachments/assets/c6e06fbe-d3d1-48c9-ab97-e6a942206ff9" />
- docker compose up -d
- docker ps 
---
### Open them ports MF
```
- sudo ufw enable 
- sudo ufw allow 32768
- sudo ufw allow OpenSSH
- sudo ufw reload 
- sudo ufw status
```
---
- Should be up on mgmt 
<img width="1099" height="377" alt="image" src="https://github.com/user-attachments/assets/93f4fbd1-16e2-4cdb-9f26-6bc851ecb4ea" />

---
<img width="654" height="904" alt="Screenshot 2026-01-29 230814" src="https://github.com/user-attachments/assets/0d26f922-77b8-438c-ae6e-51a752e9289e" />



 