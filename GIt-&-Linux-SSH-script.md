### Overview 
---
In this lab I will be installing and setting up git on My Docker, MGMT, and WEB systems. This way they can all pull and push data to my GitHub repository. Making backups easier.
---

## Part 1 Git Basics 
---
### Step 1 Install git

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





