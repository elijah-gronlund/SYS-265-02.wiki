### Overview 
---
In this lab I will be installing and setting up git on My Docker, MGMT, and WEB systems. This way they can all pull and push data to my GitHub repository. Making backups easier.
---

## Part 1 Git Basics 
---
### Step 1 Install git Docker

First step us to install git on our Docker workstation 

- `apt-get install git`
- `git --version`
- `git clone https://github.com/elijah-gronlund/SYS-265-02`

- This will then create a repository in the current directory
- Consider making a file structure to make the data transmission and reception process easier

### Step 2 Set origin 

Set the remote origin, github does not use passwords for push/pull

- `git remote set-url origin https://`elijah-gronlund`:`(Github_Token)`@github.com/elijah-gronlund/SYS-265-02`

Once this is set if you are missing files you can use `git checkout .` this will disregard all local changes and revert all directories and files to the state they are at on the repository.

`git pull` will fetch and download all content from a remote repo and update the current one to match the remote ones content.

---
### Step 3 Install git on Windows

- Go to git website download, windows `64-bit installer`
When downloaded run the file, and execute git-bash, then clone your repository. 
- `git clone https://elijah-gronlund:<TOKEN>@github.com/elijah-gronlund/SYS-265-02`

- Now we are gonna create a mgmt01 directory with a readme.md file 
```
cd /Desktop/SYS-265-02
mkdir mgmt01
cd mgmt01
echo hostname >> README.md 
git add . 
git commit -m "added new readme" 
git push
```
- make sure to `git pull` from your docker to keep it up to date
----
Part 2 hardening SSH 
---
- for this we are going to be on our web01 machine and creating a secure-ssh.sh script

```
sudo yum install git

sudo git clone https://elijah-gronlund:TOKEN@github.com/elijah-gronlund/SYS-265-02

sudo mkdir -p linux /(public-keys,centos7)

cd linux 

sudo vi centos7/secure-ssh.sh

sudo chmod +x centos7/secure-ssh.sh

```
- once the script is made and permissions are set make sure to update the github

- `sudo git add .`
- `sudo git commit -m "added secure-ssh-sh`
- `sudo git push`

### Step 1 RSA Keypair 

- no private key in repo or you fail
```
ssh-keygen -t rsa -C "sys265"

sudo cp ~/.ssh/id_rsa.pub .
```
- then git push commit blah blah blah

### Step 2 Hardening script 

```
cd SYS-265-02

git pull
```
This is what the secure script I made contained at least the manual commands, they create a user that can only login via RSA private key.

This is on the docker VM
```
sudo useradd -m -d /home/sys265 -s /bin/bash sys265

sudo mkdir /home/sys265/.ssh

sudo cp SYS265/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys

(The one above wasn't working so I got rid of SYS265 - and then it worked)

sudo chmod 700 /home/sys265/.ssh

sudo chmod 600 /home/sys265/.ssh/authorized_keys

sudo chown -R sys265:sys265 /home/sys265/.ssh

```
- This is the new script that I have made that encompasses the commands above 

<img width="778" height="577" alt="image" src="https://github.com/user-attachments/assets/3bb7fb9d-905f-49b4-926b-694bd5336e99" />


