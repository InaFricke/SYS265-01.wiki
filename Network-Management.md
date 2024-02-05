
https://linuxize.com/post/how-to-add-user-to-sudoers-in-centos/

# Network Management

This implies that you are actually and proactively managing resources connected to your network and not waiting for problems. Proactive versus reactive response to many system problems and issues.

Systems can be queried about their general health:

CPU Utilization, Disk Utilization and Status, Temperature, Memory, etc


## Various Methods

- SNMP

- Proprietary Agents

- Log Centric Systems

- Homegrown

- We will


## DNS

1. DNS has 2 ports

2. UDP 53

3. TCP 53 (between 2 servers)

Name resolution, records, zones

## SNMP

1. P stands for protocol

2. 3 versions, 3rd is encrypted, 1 + 2 = not encrypted

3. A community string is a password, sent in clear text and defaulted to "public", and is used to access Read-Only resources

4. Version 3 supports Encryption, many legacy devices do not support v3

### 3 main components

-Managed device

-SNMP Service/Agents (runs on the device)

-Network Management System

Management Information Base (MIB)

- Contains a Hierarchical List of Object Identifiers (OIDs)

- SNMP Compliant systems map OIDS to system parameters such that someone can query the system L

## Ports and Protocals

Example

pfSense supports SNMP
When enabled, it will listen for requests to port 161/UDP.
An external system (typically a management system) will use an SNMP client to query fw01 for SNMP based information.
This is a Client->Server Pull Method.  
SNMP Get/Set Requests

## Traps

An alternative is to set a condition on the SNMP enabled device, where when a certain threshold is reached (ex: CPU temperature)
The device will send an SNMP Trap to a management system listening on UDP/162 for a more proactive response
SNMP Trap/Inform



`161 is for everyone`

`162 is for me and you`

# The Lab

### SNMP agents 

1. Enable existing SNMP agent on fw01

2. Configure a management system in which to launch SNMP queries (nmon01)

3. Install SNMP agents on:

- ad01

- web01

4. Command line tests

# START LAB


###  Web01-ina

2. IP: 10.0.5.200/24

3. wheel member 

user: bigdog 

PW: Roxi

Ping reply from mgmt01-ina

### SNMP

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/adecab31-6cdc-43b7-a51b-1d6980dd273b)

1. Browse to Services | SNMP.

2. Check Enable SNMP Daemon.

3. Leave Polling Port set to the default of UDP 161.

4. Specify a System Location (lakeside?)

5. Specify a System Contact. (ina fricke)

6. community string SYS265

7. Interface binding LAN


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/eec7d507-5e04-4ddd-b4f6-8eb380fed36c)

the red arrow restarts the service

### nmon01-ina

IP: 10.0.5.11/24

DNS’s IP: 10.0.5.5

Add domain to the search suffix in network

Change hostname: nmon01-ina

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/6349d662-41c1-4ff7-90fd-87d2da79fe69)

DNS records

Sudo named user

username: bigdog

PW: Roxi

Disable root SSH `sudo vi /etc/ssh/sshd_conf ig` `change yes to no and delete #, :wq`

manage your sudo account via PuTTY or Powershell/SSH from mgmt01 

### Join AD

1. 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/2b2386d3-474b-4a4c-b824-2f257677b751)

2.
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/b51f1325-003e-4e5f-a720-61a243f9a750)

Neither user is authorized???

Had to run as sudo now it is a member of ina.local!

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/d23c1e01-4202-4629-8338-5fa0ceafd014)

ina.fricke-adm@ina

<img width="365" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/ab9efe46-4932-44b8-ba2e-10024e825725">


### Error

nothing was pinging 
realized it was cabled to wan
switched now pings work

### SSH ERROR

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/94527ab0-076f-445d-b2af-5f535fccd8cf)

Cannot ssh will not recoginze it but I can see it is installed

### Logging in as ina.fricke-adm not working
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/2e6515b4-687b-4b1d-a64f-208f9e1bbd13)


## Install SNMP on nmon01-ina 

1. nslookup

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/0b898901-9d15-4bad-87f5-59a9c7a2ff70)


2. Add ina.fricke-adm@ina to wheel group

<img width="303" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/832a3015-169d-4550-88fc-3d4e61002d45">

<img width="195" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/6045adb7-03e3-422e-b751-405a1e79dcc1">


<img width="195" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/2b25348e-4233-4ee7-9481-f2741ddec67d">
<img width="263" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/67627123-d0e1-4b30-ad84-c8ff026271e8">


# web01-ina

1. add to domain through host and PTR records
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/64aad28d-16bf-435a-bd24-856caca42355)

2. Disable root login

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/176f03a7-0171-40c7-b331-79660d6e5d63)

3. Restart sshd

`sudo systemctl restart sshd`

4. useradd ina
user passwd ina Roxi
usermod -aG wheel ina


4. Install SNMP through ssh

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/63a5fe17-ff97-4932-87e0-b96e2589901a)

5. Edit copy of snmpd.config

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/4222ffa7-ad3f-4127-8362-90ad923b1780)

to delete `truncate -s 0 snmpd.conf`
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/25f9ad5f-34e7-4338-8858-4a73067956cb)


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/185dff94-ad08-4a3f-b4f5-1fe0ca1a77e9)

6.

`systemctl enable snmpd`
`systemctl start snmpd`
`systemctl status snmpd`


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/120fa0eb-1a9e-493f-b31c-392dc70ced10)

# nmon01-ina

1. 
`useradd ina.fricke`

`passwd ina.fricke` Roxi

`usermod -aG wheel ina.fricke`

2. ssh in and install snmpd

3. run nslookup for fw and 

`snmpwalk -Os -c SYS265 -v2c fw01-ina system`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/5a52fad9-9b01-42cb-85f4-ae805b086f73)

### ERROR cannot find web01-ina

1. history command told me I Installed the client snmp 

2. Uninstall

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/ab8e1968-e773-4d89-ab7d-5e439a5641f7)

3. sudo yum install net-snmp-utils (server now not client)



4. Firewall

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/d42269b7-9dde-44d6-9872-24f6d9b3243a)

`sudo firewall-cmd --permanent --add-port=161/udp`

`sudo firewall-cmd --reload`

`sudo firewall-cmd --query-port=161/udp`

5. 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/df02fbe5-4bab-4241-83fd-56638bf259b6)


# Install SNMP on AD

1. right click AD and select install roles and features

2. under features select SNMP service

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/1d17d1c9-a9b0-4eb1-bd0c-50ff58476e79)



# Install SNMP Tools on MGMT01

1. remote administration tools

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/f353c4e5-fabe-46bd-99ac-9531f37b6b05)


