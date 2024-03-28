# Automation

## Initial configuration 

### controller (ubuntu)(10.0.5.90)

1. Cable to LAN

#### Networking

2. Power on

3. `sudo vi/etc/netplan/00-installer-config.yaml`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/3c1eccb4-cff9-474e-834c-13187353e65e)

4. `sudo netplan apply`

#### Hostname

5. `sudo nano /etc/hostname`

enter: controller-ina

6. `sudo reboot`

#### Named user

7. 

``` 

sudo adduser ina   (PW Roxi)

usermod -aG sudo ina

groups ina 

```

``` 

sudo adduser deployer (PW Taki)

usermod -aG sudo deployer

groups deployer

```

### Add NSlookup records

1. controller-ina

### ansible1(centos) (10.0.5.91)

1. Cable to LAN

2. nmtui

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/66f54616-1017-4d42-b1b7-4e30dd5976bb)

I put in the wrong IP had to run `systemctl restart network` to force update

3. set the hostname to ansible01-ina

4. 
```
adduser deployer 

passwd deployer (PW Taki)

usermod -aG wheel deployer

```

### Add NSlookup records

1. ansible01-ina

### Dissable root login

`vi /etc/ssh/sshd_config`

`systemctl restart sshd`

### ansible2(rocky) (10.0.5.92)

1. Cable to LAN

2. nmtui

3. set the hostname to ansible02-ina

4. 
```
adduser deployer 

passwd deployer (PW Taki)

usermod -aG wheel deployer

```

### Dissable root login

`vi /etc/ssh/sshd_config`

`systemctl restart sshd`


# Testing DNS, SSH and Ping

The screenshot below shows a putty ssh session from wks01-ina into controller-ina as my named user ina. It shows a successful DNS lookup of ad01-ina and successful pings by name of ansible01, ansible02 and champlain.edu.

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/cceed6b0-2fb9-4811-9c94-b5da126d6479)

# Proving root capabilities

The screenshot below shows that I was able switch from my named user ina to deployer and then root. Using sudo -su , and sudo -i .

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/b87112d0-6462-40cb-9fa7-339bd4011840)

# Installing Ansible

`sudo apt install ansible sshpass python3-paramiko`

# Create /etc/sudoers.d/sys265 on all Linux systems

1. sudo -i to enter into root

2. cd /etc/sudoers.d

3. nano sys265

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/eb56cd10-ec96-409f-8249-1409fc0bb651)


# RSA KeyPair

1. enter deployer

2. 

``` 

ssh-keygen

(/home/deployer/.ssh/id_rsa /home/deployer/.ssh/id_rsa.pub PW Roxi)

ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-ina

ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-ina

```
Should get this message

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/1539b35a-e81c-4bd6-a6a0-7d60bf86aeda)


ssh-agent allows you to decrypt your private key, in this case for 4 hours so that you only have to type your passphrase once every four hours. The eval command will test to see if ssh-agent is running, and if not, it will run it.


``` 

eval $(ssh-agent)       -Agent pid 10574

ssh-add -t 14400

```

test to prove it is working

`ssh ansible 01-ina`

`sudo -i`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/d16d6087-7911-4555-8ec5-9232cb2ec66a)

I was able to passwordlessly ssh into ansible01-ina and ansible02-ina as deployer. Once on I was able to elevate to root without a password on each system.

# First run

```
mkdir -p ansible/roles

cd ansible/

echo ansible01-ina >> inventory.txt

echo ansible02-ina >> inventory.txt

cat inventory.txt

ansible all -m ping -i inventory.txt

```

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/177a6e2e-e238-442d-8a88-31e0425b7de9)

I am not sure why their users are different. Thes screenshot below shows 3 executed commands that are not ID. I ran Hostname, users and groups. -i stands for inventory and -a stands for module arguments. 

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/55f98049-cc37-48a5-a2ca-e32addac4d8b)

### Update your inventory to categorize your ansible2 host by type.  Then test ping against just the hosts under the [webmin] tag

1. vi inventory.txt

add [webmin] under ansible01

2. cat inventory.txt

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/1bd55beb-bc9a-4ffa-b8da-090f3d1dde06)

3. `ansible webmin -m ping -i inventory.txt`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/b6b40cff-6acc-4c6a-9e82-cb48a3c3777e)


# webmin playbook installation

Ansible galaxy is similar to Docker Hub and contains a rich set of Ansible scripts. Below is a relatively simple script that installs an administration tool on our Centos server.

1. `ansible-galaxy install semuadmin.webmin -p roles/`

2. `ls roles/`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/85b3f75b-1b7d-4faf-880d-908d840f69d9)

### Configure the inventory 

ansible2 is in the webmin group

Create a playbook called webmin.yml within the roles directory that has the displayed content. Recall that there are 2 OS families in play for ansible here: Redhat and Rocky (syntax hint). Don't use tabs, use two spaces for indentation. 

1. cd roles/semuadmin.webmin/tasks

2. vi webmin.yml

3. change from redhat to rocky

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/cf093649-5cf5-4331-b883-7a4fa6ff577b)

1. cd roles/

2. vi webmin.yml

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/750d7e9b-4cad-4249-a7c9-4b5b8f26b5ae)



# Back track

1. sudo rm -r both files/directory

exp 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/9adadcd4-b47b-4cfb-8f3d-0e9bc2f96f37)

<img width="506" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/01b58831-f8c4-4a38-a663-959c38af1b12">


2. missing the roles link to account name. 





check thatsudoesrs.d files is on all boxes