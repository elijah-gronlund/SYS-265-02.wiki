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

Set the remote origin, github does not use passwords for push/pull

- `git remote set-url origin https://`elijah-gronlund`:`(Github_Token)`@github.com/elijah-gronlund/SYS-265-02`

Once this is set if you are missing files you can use `git checkout .` this will disregard all local changes and revert all directories and files to the state they are at on the repository.

`git pull` will fetch and download all content from a remote repo and update the current one to match the remote ones content.

---
### Step 2 Install git on Windows

- Go to git website download, windows `64-bit installer`
When downloaded run the file, and execute git-bash, then clone your repository. 
- `git clone https://elijah-gronlund:<TOKEN>@github.com/elijah-gronlund/SYS-265-02`

- Now we are gonna create a mgmt01 directory with a readme.md file 
``` cd `/Desktop/SYS-265-02
mkdir mgmt01
cd mgmt01
echo hostname >> README.md 
git add . 
git commit -m "added new readme" 
git push
```
- make sure to `git pull` from your docker to keep it up to date

---
- Part 2 hardening SSH 
---

```
sudo yum install git

sudo git clone https://elijah-gronlund:TOKEN@github.com/elijah-gronlund/SYS-265-02
```



