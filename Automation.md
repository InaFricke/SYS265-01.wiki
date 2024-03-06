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