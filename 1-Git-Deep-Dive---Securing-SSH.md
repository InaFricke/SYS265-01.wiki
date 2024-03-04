# Git Deep Dive + Securing SSH

# Part 1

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


### Git on Windows

Install the 64-bit version of Git on mgmt01 using defaults.


Was blocking downloads

1. 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/038030c2-346e-4f4f-a5cf-f2b40f025784)

2. 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/fc31d118-ec45-4e96-ba38-a9d3983f67c0)

### Clone your repo on mgmt01

1. launch git bash

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/25391ff4-a524-4d31-b41a-e4e8197f9e1c)

2. After opening 


```cd Desktop/```

```git clone https://github.com/InaFricke/SYS265-01```

```cd SYS265-01```

### Modify your repo 

Create a mgmt01 directory with a README.md file with some arbitrary content.

```

mkdir mgmt01

cd mgmt01

echo hostname >> README.md

cat README.md

```

I acidently the echoed "hostname" and "mgmt01 conf" to the README.md

##### Add, commit, and push to github.  

```
git add .

git status

git config user.name InaFricke

git commit -m "mgmt01"

```

checked to see the directory was made

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/04af4faa-8f48-4498-9ae8-78efdc145f8c)

created a new token called token2 in github

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/46b0c21b-dfde-45b0-8c60-6cf0894b4dae)

linked it

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/a82a8aa4-f870-4675-af5c-93a4e7d63b71)

``git push``

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/cdbd71e3-5a88-4f22-a2e2-49acf90e479e)

Worked as expected!

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/0ed7d486-987a-4da6-90cc-0e598b680b1d)


### Oops ... the intent was to put the actual hostname in the README file.

1. nano README.md (delete the content)

2. `echo $(hostname) >> README.md`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/716e5432-bb78-48b9-b9a7-4456371a9108)

3. 

``` 
git add .

git commit -m "oops"

git push

```

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/a26bd7e7-669e-4f6f-b7e8-e25e842b8416)

### Git pull

Update docker01

1. `git status`

2. `git pull`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/5ef2f223-1ac3-4379-8d84-e4979dffdea1)

# Part 2

### Installing git

1. on web01-ina `sudo yum install git`

2. should say complete

### Clone your tech journal to web01

1. sudo git clone https://github.com/InaFricke/SYS265-01

2. should say complete

3. run `ls` to check cd `SYS265-01`

4.
<img width="369" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/b804c0e2-bc18-4107-a76b-d1b614877f14">

### Organize and push changes

Let's organize our local repository a bit and then push the changes up to github.  We are going to create a few directories and a shell script called secure-ssh.sh

1. in SYS265-01 ` sudo mkdir linux`

I made a change in directory name

2.

```cd linux```

```sudo mkdir public-keys```

```sudo mkdir ubuntu```

``` cd ubuntu```

3.  Make secure-ssh.sh file

```
sudo nano secure-ssh.sh

sudo chmod +x secure-ssh.sh

cat secure-ssh.sh

```

4. add commit push (make new token)

`sudo git add .`

`sudo git commit -m "web"`

After many errors, I switched to putty and copied the token in. I also selected all possible privileges on the token

<img width="483" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/1b8455c6-7976-4cf9-b8d0-e71c67272974">

`sudo git push origin`

<img width="565" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/d38143be-45d4-48e8-bfea-86a3780979c5">


### RSA Key Pair

Create an RSA Keypair on web01, with no passphrase required.  Copy the PUBLIC key to the local repo, see the last two lines.

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/b12dff06-14e1-4035-8407-ca38c26e93e6)

1. `ssh-keygen -t rsa -C "sys265"`

2. no password

3. `sudo cp ~/.ssh/id_rsa.pub .`

4. `sudo git add .`

5. `sudo git commit -m "public key"`

6. `sudo git push`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/b0d5653b-9801-462f-b7f1-42383db9e08b)

### Git Pull on Docker 

`git status`

`git pull`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/d13bfa27-b5ee-40cc-a940-ab87352fd1a6)


### manual user and directory add

#### Created a lot of test users `rm -rf (directory)`


`sudo useradd -m -d /home/roxi2 -s /bin/bash sys265`

`sudo mkdir /home/roxi2/.ssh`

GitClone~ `sudo cp /SYS265-01/linux/public-keys/id_rsa.pub /home/roxi2/.ssh/authorized_keys`

`sudo chmod 700 /home/roxi2/.ssh`

`sudo chmod 600 /home/roxi2/.ssh/authorized_keys`

`sudo chown -R roxi2:roxi2 /home/roxi2/.ssh`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/47375d56-7831-47cd-a1d5-2e7cc6a2c4cf)

#### Check that it worked passwordless ssh from web01

The screenshot below shows successful passwordless ssh from web01-ina into docker01 as roxi2.

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/782535d3-bf80-48f0-a6a2-1b4ba9e1bf5b)

### Script

The following screenshot shows the manual creation of a user that can only login via RSA Private Key. You are going to need to figure out how to create such a user using a script. In this case, SYS265 is the created user.

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/c6ce037b-8c87-43eb-b861-f31e28b9ff30)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/2d67135d-3e9a-4424-bd80-b1eb094b2bb7)















1. chmod +x test.sh
2. 
put commands in and comment them out
3. engage the user 
echo "who is currently logged in?"

4. echo (for spacing) or pre and post

./ test.sh

prompting

$





