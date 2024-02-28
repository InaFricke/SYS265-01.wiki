# Git Deep Dive + Securing SSH

`git add .` (adds the current directory)

## Private key should not be seen on any other device besides docker

### add, commit, push

### Install git on docker01

1. `git --version`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/36d07dab-423b-4f62-aa3d-59b87ce66818)

https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-22-04

### The clone

1. `git clone https://github.com/InaFricke/SYS265-01`

do not put full file path it will reject it

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/8fa9e3e7-60ee-4b69-9263-60fdbc3c2390)

#### Helpful Resources

https://github.com/git-guides/git-clone

https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository?platform=linux&tool=cli

### Create a directory structure

1. `GitClone/SYS265-01` is now my connection to github (Eastmans is Docker01)

2. add files to the directory I copied some and created one

`cp file path file path to intended directory`


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/693078da-88cb-4b22-b900-8eb23d70c625)

### Add, commit and push.

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/51a3b600-dae7-421d-aedb-f8b9f4ad7a35)
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/6db67c20-a2d5-4a8c-8c9f-1644c739c14a)

1. 

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/e9c38c70-dc2b-482f-a2d5-51aa70bd94de)

1. Follow steps for [Creating a personal access token (classic)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/f9c765bd-2f0b-4ff0-aed6-531a7b028821)

1. Token: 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


3. ina@docker01-ina:~/GitClone/SYS265-01$ `git remote set-url origin https://InaFricke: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@github.com/InaFricke/SYS265-01.git`

ina@docker01-ina:~/GitClone/SYS265-01$ `git push origin main`


### Git on mgmt01

Was blocking downloads

1. 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/038030c2-346e-4f4f-a5cf-f2b40f025784)

2. 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/fc31d118-ec45-4e96-ba38-a9d3983f67c0)

### Clone your repo on mgmt01

1. launch git bash

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/25391ff4-a524-4d31-b41a-e4e8197f9e1c)

2. 



