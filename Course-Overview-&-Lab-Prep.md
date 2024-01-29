WAN IP: `10.0.17.104`

Upstream GW: `10.0.17.2`

# Phase 1

1. Cableing (Set WAN or LAN Interface)

2. Configure Interfaces


## FW1

1. Add network addapter for LAN 

2. do not use DHCP set 

`WAN IP to 10.0.17.104`

`Upstream WAN GW 10.0.17.2`

`LAN IP to 10.0.5.2`

http://10.0.5.2/

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/0ac8d45b-0dd1-4671-866c-91f881fad359)

Ping google.com to check


## wks01

1. 

IP `10.0.5.100/24`

DNS 10.0.5.2

2. FW config for DNS

3. change hostname `sysdm.cpl`

name: wks01-ina

add 2 user accounts

user

username:dog

password:roxi

Local Admin (change account type to Admin)

username:bigdog

password:roxi


### Finish Firewall config

* hostname: fw01
* domain: ina.local
* DNS: 8.8.8.8

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/c81b9553-c051-4d04-99dd-8988b1a1bd89)

Uncheck block private networks on step 4

Admin password: Roxi

Check that WKS now can search champlain.edu

## AD

Change Password: HappySky11!

sconfig: 
enter 1

enter
S

enter info

enter 2

enter 4

Network Settings
	IP:  10.0.5.5
	Netmask: 255.255.255.0
	Gateway: 10.0.5.2
	Preferred DNS: 10.0.5.2
Computer Name:  ad01-ina


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/717b7c52-f2bc-4cc3-8c1d-ea2cce52e4e0)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/7720b43f-05db-4500-b163-b77da40631bd)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/85c049fc-60ef-4fb9-9f2d-edb78147a2dd)

after restart run `whoami`

ina/administrator

On AD DNS Should be set to 127.0.0.1

<img width="383" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/56c9ec89-4297-4d43-8c51-1a2753e5e50a">


## MGMT01

NOT WORKING
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/b8b8cdd1-81cd-4b4b-8f79-2e38c71d3887)

Using sconfig from command prompt, make updates manual (FAIL)

MGMT01 should have the IP address of 10.0.5.10

gateway of 10.0.5.2

DNS should be set to the IP of ad01(10.0.5.5) 

Hostname should be mgmt01-ina

Join it to ina.local

1. change password


<img width="405" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/7952ea32-2a4e-4170-8c27-c9d54f6e94de">

### To login as domain admin do `Adminstrator@ina`


### At this point every computer can point to 10.0.5.5

1. On WKS change DNS to 10.0.5.5

2. Join WKS to the INA.local domain using the `Administrator@ina ` 




# Eastman HINT Pin GUIs to taskbar 

# Add roles and features for MGTM

1. Defaults

2. 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/b9ba4775-f745-424a-b45c-871060f6d60b)

3. Complete install 

4. After configuring roles and features add ad01 as a server Right click all servers and add server

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/7c24dc90-c549-48c8-aa45-7e5f63bee75a)


# Messed something up?
1. Update A records

2. reverse


# Domain Users

Using Active Directory Users and Computers, create the following named users
ina.fricke (normal user)
PW: RoxiRa1l
Login: ina.fricke@ina.local



ina.fricke-adm (named domain admin)

PW: RoxiRa1l
Login: ina.fricke-adm@ina.local

<img width="205" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/6f8b70e7-104a-4090-81df-c8374c676f60">

 Add your -adm account to the Domain Admins group




# Phase 2

### Ask Proffecor


2. Why can't mgmt ping wks and vice versa


3. why didn't this command work
<img width="415" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/a25e9007-e51c-4564-8339-ca83f4ba1c9d">

<img width="423" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/3c078e1a-ac52-4c95-af7b-b1385c4f0d39">
PTR records are not showing up as a record type

4. the command is now working but it does not seem right it is missing fw01-ina
<img width="411" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/29eda16e-cc4f-4af7-85d0-ea5b66987c92">

<img width="429" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/e8626342-e3c6-4bb0-a3d2-9e50135df311">

Why cant I run PowerShell as administration in my ina.fricke-adm

why cant I log in to pfsense?
admin

roxi

# Trouble shooting

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/441ace6f-164c-48a3-aca9-943954a6b104)

On wks and mgmt open firewall rules and enable file and printer sharing for ICMPv4

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/f41c88bd-490c-427c-88d0-6945b7cf200b)

Made my ina.fricke-adm a member of the Domain Admins group (not administrators)



