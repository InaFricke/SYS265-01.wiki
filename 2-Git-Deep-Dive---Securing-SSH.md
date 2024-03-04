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

