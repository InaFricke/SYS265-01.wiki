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

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/3fd5f182-a4ab-40d0-8a15-2d81c2e1511b)



