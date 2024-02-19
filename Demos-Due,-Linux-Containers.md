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

###  Network configuration

`sudo vi/etc/netplan/00-installer-config.yaml`


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/08ecdb0e-62a1-4bfb-8864-5891a0e6b9e5)


`sudo netplan apply`


https://www.serverlab.ca/tutorials/linux/administration-linux/how-to-configure-networking-in-ubuntu-20-04-with-netplan/


###  Hostname

`sudo nano /etc/hostname`

1. enter `docker01-ina`

2. sudo reboot

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/174c75fb-4ec4-485d-a3e5-9fc94bd8f8df)


* Create a local user then a power user

`sudo adduser ina`     pw: Roxi

`sudo usermod aG sudo ina`

`groups ina` to check if it worked

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/2eca795c-81bf-4206-8ee5-2e54c1c045a7)

https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-ubuntu-20-04

* DNS records

1. create a Host (A) record and check create associated pointer record

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/a1bc85a7-94b3-458d-a117-cf053225ef8c)


* dissable root SSH

`sudo nano  /etc/ssh/sshd_config`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/333eedb3-929c-482c-969a-5b721a71c309)

https://www.digitalocean.com/community/tutorials/how-to-disable-root-login-on-ubuntu-20-04


* Domain joined

YAYAYAY

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/2c3977ad-8fee-4243-af82-0f7041a7e395)


# Install Docker

1. `sudo apt update`

2. `sudo apt install apt-transport-https ca-certificates curl software-properties-common`

3. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

this warning is ok it will be a different key everytime

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/88be99f6-f42d-4b17-b54a-b93d7484e1bb)

4. `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

press enter

5. `apt-cache policy docker-ce`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/0080cb05-9a8c-4ae3-88f5-7cee684462af)

6. `sudo apt install docker-ce`

7. `sudo systemctl status docker`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/d4f46757-9ed3-4e70-ab0a-331f30e607aa)

### Executing the Docker Command Without Sudo

1. `sudo usermod -aG docker ina`

2. `su - ina`

3.` Groups`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/4771cd55-493e-4472-8e27-788ba89092b9)

### Helpfull Docker commands

command syntax

- `docker [option] [command] [arguments]`

- `docker` (produces all subcommands)

-  `docker info` (system-wide info)

- `docker {docker-subcommand} --help`

Used  the instructions for steps 1-3 

(https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

# Hello-world

hello -world was not on installed on my docker. So docker contacted the Docker daemon and pulled the latest hello world image from the Docker Hub. It created a new container from the image and ran the executable that was steamed to me the docker client and outputed to the screen.

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/4cbaec5e-996b-40cb-b4bd-596a71a14e25)

# Install Docker-Compose

1. `sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

2. `sudo chmod +x /usr/local/bin/docker-compose`

3. `docker-compose --version`    (to verify)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/e210c4cc-1468-4fd1-a0ef-acdfa4efc90b)


### Roxi Rules

1. The screenshot below shows the command pulling down an Arch Linux based docker image, it invokes it in a container, and runs /bin/echo "Roxi Rules The World '' before deleting the container (the --rm).

2. ![image](https://github.com/InaFricke/SYS265-01/assets/112408740/d66e4580-2258-455b-a6ad-234445d8001b)

### List images command

You can list the downloaded images on docker01 via the following command.

`docker images`

### Docker Arch Linux Container

The following commands will:

Print out the current version of Ubuntu on docker01.

`cat /etc/lsb-release`

Print out the current version of docker01's linux kernel.

`echo "current kernal is: $(uname -a)"`

Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.Print out the kernel being used by the Ubuntu container.

`docker run -it archlinux /bin/uname -a`

## Docker Web Application

The following command will pull down the image, application and dependencies associated with a simple python web application.

1. `docker run -d -P training/webapp python app.py`

-d = detach (run container in the background and print container ID)

-P = publish all (publish a exposed port(s) to random ports)

<img width="545" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/837b1234-51cf-4bf6-94d9-08abb71ab5c2">

<img width="544" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/9353a965-27a4-41a8-91d1-a87388d516b0">

## Docker Networking

1. `docker ps`    - lists docker containers

<img width="584" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/69b056bb-6bfe-4d59-ab41-63a298809099">


2. PrtX = 32768

Docker has configured packet forwarding on your base OS.  In this case, traffic destined to host port PortX/tcp will be sent to the containerized application listening on 5000/tcp.  You will need to allow the port (32768/tcp) that shows up in docker ps through your firewalld firewall and reload.

3. 

`sudo ufw 32768/tcp`

`sudo ufw enable`

`sudo ufw reload`

3. Will not work on mgmt but it does work on wks (I will not stop the test app untill told wks is ok)


<img width="279" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/247c600b-6b2d-496d-ab91-ece8b87292e0">

4. `docker stop vigorous_newton`

# Dockerized Wordpress

downloaded putty

1. `mkdir wordpress`

2. nano compose.yml

shift + right click

Figure out how to format code block
services:
  db:
    # We use a mariadb image which supports both amd64 & arm64 architecture
    image: mariadb:10.6.4-focal
    # If you really want to use MySQL, uncomment the following line
    #image: mysql:8.0.27
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:


3.  `docker compose up -d`
  
4. `docker ps`   

<img width="612" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/821e622b-4eba-436a-84b3-c413cf92adc7">
 
5. visit ( i was not doing this before could have been my only problem)
http://docker01-ina/wp-admin/install.php

6. Username: Ina PW: Roxi
<img width="371" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/fe718e3b-ec05-404c-a6b0-2a1ee9f160f8">

7. create new page and publish it

http://docker01-ina/roxi-rules-sys265/

<img width="956" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/c36afcf4-7564-47ee-a7ef-380786671b0e">






























***
Failed steps + Remediation + troubleshooting

1. `wget https://github.com/docker/awesome-compose/blob/master/wordpress-mysql/compose.yaml`

<img width="543" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/489c1e67-d84d-4205-985e-9240f31627b4">

wget did not work. I painfully copied the compose.yaml file 

2. `docker compose up -d`

<img width="221" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/beedd952-4791-49c7-9e46-18af97dd7860">

3. `docker ps`

<img width="899" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/5e8d0a76-b561-44be-9615-43478b13482a">


***

### Problem:

It is missing MySQL but maybe not because we named it mariadb:10.6.4-focal in correct I forgot to add image line

<img width="394" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/76cfa043-e793-4b7e-97e1-6171ae8b1312">

<img width="392" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/a60f36f5-83ce-49ff-a09e-46342971f3f7">

I am still getting an error connection refused


***

ssh stopped working I had to add port 22
maybe I need to add port 80 and 8000?

<img width="272" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/89aca980-13d3-444a-93ac-d2771f4a0c38">

<img width="246" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/466bca50-0e17-4bfe-a67d-cdb3388c2bf3">


### Do a webapp (hub.docker.com)

- kali?
-alpine


### Retry Wordpress

1. sudo rm compose.yaml

2. should not have done this made it impossible to remove containers without work!!!

`docker stop <Container_ID>`

`docker rm <Container_ID>`

https://www.ibm.com/docs/en/cloud-paks/cp-management/2.3.x?topic=monitoring-removing-data-collector-docker-container-kubernetes-pod










