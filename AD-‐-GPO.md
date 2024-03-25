# AD Group Policy & SW Deployment

### Objectives:
 
#### Setup GPO

#### Deploy Application 

***


## Via AD Users & Computers, create a “Test OU”

1. 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/69eff26f-ae1d-4344-b669-62a701b988b0)

2. make sure to be in ina.local and uncheck protect against accidental deletion

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/9e1a08dc-916b-4f49-87cc-10b6056a1f99)

3. 
![image](https://github.com/InaFricke/SYS265-01/assets/112408740/2ac9d69e-12ec-4efc-a2cb-d397baa909a0)

**Create new OU**

`New-ADorganizationalUnit -Name 'name' -ProtectedFromAccidentialDeletion $False`

**Delete an OU**

`Remove-ADorganizationalUnit -Identity "OU=name,DC=ina,DC=local"`

**Move WKS01-ina**

`GetADComputer WKS01-ina |Move-ADobject -TargetPath "Ou=Software Deployment,DC=ina,DC=local"`

**Move user**

`GetADUser WKS01-ina |Move-ADobject -TargetPath "Ou=Software Deployment,DC=ina,DC=local"`

## Deploying Software via GPO

A popular GPO feature is deploying software across an AD domain

#### On MGMT01, download the current Putty x64-bit Windows Installer Package

1. All Servers, then right click MGMT01-ina, then add roles and features

2. Default until Select server roles

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/dded6859-7297-4190-a035-c58bea967fdf)

3. No features and install

Confirm installation succeeded

#### Create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly.

1. File and storage Services, then shares, right click and select new shares (may not see mgmt yet that's ok)

2. SMB quick share, mgmt01 for location (click)

3. share name = software

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/260c0b12-c0ba-4a41-8977-f5c164d22009)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/ef66257e-2e0d-411e-b1f2-d8154e01edbb)


***

Putty

1. Using internet explore I downloaded putty and placed it in the share folder

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/dd7d3f10-3025-4162-9c17-675c2bc2df82)

Issue:
1. Resolve by enabling

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/3fd5f182-a4ab-40d0-8a15-2d81c2e1511b)

2. Must put in the full file path \\mgmt01-ina.ina.local\software

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/df5ec975-7e3e-47d5-84f5-43886d220572)

### GPO

Via the Group Policy Management feature on MGMT (You may need to install this), create a new GPO named ‘Deploy SW’ within the Software Deploy OU.

1. Under features Select GPO (near the top)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/d7ad818b-f23f-47be-b7a8-d4455a50a7e6)


***

1. Tools, Group policy management

2. expand forest and right click software deployment, select new gpo and lick it here

3. Name it deploy software

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/0084afa0-68cf-4897-9de7-932448ea8844)

***

Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.

1. right click Deploy SW and edit

`computer config`

`policy`

`software settings`

2. right click software installation then select new

package

3. enter //mgmt01-ina.ina.local and select share then the putty installer


A completed assigned package should look like below. Then close the GPO Management Editor.


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/824c600a-f7fb-4ffd-8a50-8c45b0fa72fc)



### Install putty on WKS

1. Uninstall putty

2. `gupdate /force'

3. Y to allow restart

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/84d10191-6ceb-4600-ae62-d913209a4b44)

Voila!!!!

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/33b97f2f-15e2-48a7-a58f-c4e29b284385)

### Event Logs

1. tools then event log, windows logs, system,

I will complete when I find it.

#### Powershell

`Get-EventLog -LogName System -Newest 15`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/52c52551-f995-4213-978f-aa6f8defb800)

`Get-EventLog -LogName System -InstanceID 302`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/141261ae-b00f-48d6-a991-6899678d9e33)


