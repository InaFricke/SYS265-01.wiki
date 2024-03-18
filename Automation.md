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

ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01

eval $(ssh-agent)       -Agent pid 10214

ssh-add -t 14400


```
