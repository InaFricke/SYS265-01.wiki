## 3 topics/articles from the lecture/lab that you were unfamiliar with 

Article 1:

Article 2:

Article 3:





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

## Ports Protocolscals

Example

pfSense supports SNMP
When enabled, it will listen for requests to port 161/UDP.
An external system (typically a management system) will use an SNMP client to query fw01 forSNMP-basedd information.
This is a Client->Server Pull Method.  
SNMP Get/Set Requests

## Traps

An alternative is to set a condition on theSNMP-enabledd device, where when a certain threshold is reached (ex: CPU temperature)
The device will send an SNMP Trap to a management system listening on UDP/162 for a more proactive response
SNMP Trap/Inform



`161 is for everyone`

`162 is for me and you`

# Lab overview

### SNMP agents 

1. Enable existing SNMP agent on fw01

2. Configure a management system in which to launch SNMP queries (nmon01)

3. Install SNMP agents on:

- ad01

- web01

4. Command line tests

# START LAB

***
# Web01-ina Original config

cable to LAN

`nmtui`

1. IP: 10.0.5.200/24

2. Gateway: 10.0.5.2

3. DNS: 10.0.5.5

4. Rename web01-ina

### Users

user: ina

PW: Roxi

`useradd ina`

`passwd ina` (Roxi)

`usermod -aG wheel ina`

Test: Ping reply from mgmt01-ina

### Disable root login

`sudo vi /etc/ssh/sshd_config`

1. Remove `#`

2. change yes to no

3. :wq

<img width="179" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/812fe6d7-19bb-4484-85eb-2315be8419dd">

4. `sudo systemctl restart sshd`


### Add Web01-ina to DNS records

1. create a new host record

2. check create associated PTR record (check that it was created in the reverse lookup zone)

<img width="257" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/9177ebb4-9a21-46fa-ad60-708bebb808ff">

# nmon01-ina original config

cable to LAN

`nmtui`

1. IP: 10.0.5.11/24

2. Gateway: 10.0.5.2

3. DNS: 10.0.5.5

4. Rename nmon01-ina

### Users

user: ina.fricke

PW: Roxi

`useradd ina.fricke`

`passwd ina.fricke` (Roxi)

`usermod -aG wheel ina.fricke`

Test: Ping reply from mgmt01-ina

### Disable root login

`sudo vi /etc/ssh/sshd_config`

1. Remove `#`

2. change yes to no

3. :wq

<img width="179" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/812fe6d7-19bb-4484-85eb-2315be8419dd">

4. `sudo systemctl restart sshd`


### Add nmon01-ina to DNS records

1. create a new host record

2. check create associated PTR record (check that it was created in the reverse lookup zone)

### Join nmon01-ina to the domain

1. `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir ssd`

2. `sudo realm join --user=ina.fricke-adm@ina.local ina.local`

3. `realm list`

should say domain-name: ina.local

4. test if domain named user can log into nmon01

<img width="273" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/cb336f02-93ef-4337-8ab5-c16c98d0946d">

### SNMP config on firewall GUI

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/adecab31-6cdc-43b7-a51b-1d6980dd273b)

1. Browse to Services | SNMP.

2. Check Enable SNMP Daemon.

3. Leave Polling Port set to the default of UDP 161.

4. Specify a System Location (lakeside)

5. Specify a System Contact. (ina fricke)

6. community string SYS265

7. Interface binding LAN


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/eec7d507-5e04-4ddd-b4f6-8eb380fed36c)

8. the red arrow restarts the service

***
# nmon01-ina SNMP client install (do over)

1. ssh on wks01-ina `ssh ina.fricke@nmon01-ina`

2. `sudo yum install net-snmp-utils`

3. check if you can snmpwalk fw01-ina


# Web01-ina SNMP server install (do over)

1. `sudo yum remove net-snmp-utils net-snmp`

2. `Sudo su`

3. `sudo rm -r /etc/snmp`

### re-install snmp server

4. `sudo yum install net-snmp-utils net-snmp`

5. `truncate -s 0 snmpd.conf`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/4f520fee-e880-41c4-b809-e01bf6ae0950)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/0e630db9-4be9-4bb2-b828-1dbb4effa9e3)

6. enable and start the snmpd service (run sudo if necessary)

`systemctl enable snmpd`

`systemctl start snmpd`

7. check the status of the snmpd service (run sudo if necessary)

it should be active

`systemctl status snmpd`

### Firewall port 161/udp (run sudo if necessary)

1. allow port 161/udp or the snmp service through the firewall permanently

`firewall-cmd --permanent --add-port=161/udp`

`firewall-cmd --reload`

`firewall-cmd --query-port=161/udp`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/f5575752-84df-4856-8d20-18302ef139c0)

7.
SUCSESSSSSSS!!!!

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/defac778-9f3e-4f84-9cd7-45feabb8cede)


# MGMT

1. Installed on AD

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/61845872-cd13-4af2-8f67-b451c7b247bb)


2. Received error on MGMT saying I didn't have the right permissions

3. Logged out logged back in again and it worked
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/7c644abd-fd8d-487e-aa8a-26eee7f54ea4)

# Enable remote management on AD 

1. 

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/f887693d-6f94-40fd-b1a9-e64408432977)

`SetNetFirewallRule -DisplayGroup "Remote Event Log Management" -Enable True`

2. It worked!

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/aa571f33-a823-44ca-8ba3-89c2e0065876)

### Adjust Service Properties

1. right click on SNMP service, select properties

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/952e8007-25be-42d6-a2ec-b93ff3105001)

2. Enter the community string `SYS265`

3. Enter `nmon01-ina` under "accept SNMP packets from these hosts" Then `apply` and `ok`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/b1236a84-055f-488e-aabe-8c0f75ffffb6)

### Query AD01 from nmon01

From nmon01, find out how much snmp information is available.  In this case, 12070 lines were returned from the SNMP query to ad01.


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/86eaa9af-a641-452a-9639-883726567ab5)

### Capturing snmp packets nmon01->web01

1. Start tdp dump capture

2. Run snmpwalk for web01-ina on nmon

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/6337c096-9f7b-4bb4-94f3-1390fc597d38)

3. Results should populate!

On web01, run [tcpdump](https://www.tcpdump.org/manpages/tcpdump.1.html) listening to your primary interface, port 161 (udp/tcp), capturing 10 packets and dumping the packets in [ASCII](https://en.wikipedia.org/wiki/ASCII) format.














