# Demos Due, Linux Containers

# Containerization

### Docker 

* Docker is a mature Open Source containerization solution based upon  previous solutions like `BSD Jails`


* Because we are using the same kernel and libraries, we can run ~6-8x more the number of containerized apps than a virtualized platform can run

#### Advantages of Docker

* Build, Ship and Run any app, anywhere


* OS and Software dependencies are packaged within the application container, vastly simplifying the management of software and version dependencies


#### Jail breaking

Jailbreaking is the process of exploiting the flaws of a locked-down electronic device to install software other than what the manufacturer has made available for that device. Jailbreaking allows the device owner to gain full access to the root of the operating system and access all the features.


***

### The Lab

1. docker uses the function of OS as its OS

2. Docer is a process (PID), Everything running in it like the images/ services are (PIDD), you can do this all through command line 

3. change version types 

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/2741caf6-4c0c-4838-8aaa-3a1afe282fb0)

`daemon` is a Unix/Linux program that executes in the background ready to perform an operation when required

4. IP is set to a port. You must tunnel your way through the container. It is like a port folder


***

Snap shot

Login:

champuser

Ch@mpl@1n!22

* Set to LAN

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/2e53bfcb-26d7-4c7b-a41a-41e2fc60371c)


* Network configuration

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/dc95af39-f5ec-43f9-bf05-faa95e29fe1d)


###  Hostname

`sudo nano /etc/hostname`

1. enter `docker01-ina`

2. sudo reboot

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/174c75fb-4ec4-485d-a3e5-9fc94bd8f8df)


* Create a local user then power user
* DNS records
* Domain joined
* dissable root SSH

### Do a webapp (hub.docker.com)

- kali?
-alpine
