# Web01-ina

1. `sudo yum remove net-snmp-utils net-snmp`

2. `Sudo su`

3. `sudo rm -r /etc/snmp`

### re-install snmp client

4. sudo yum install net-snmp-utils net-snmp

5. Truncate -s 0 snmpd.conf

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/4f520fee-e880-41c4-b809-e01bf6ae0950)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/0e630db9-4be9-4bb2-b828-1dbb4effa9e3)

6. 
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

#Enable remote management on AD 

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














