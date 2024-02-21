
Source: https://linuxiac.com/how-to-set-up-lemp-stack-with-docker-compose/

# Docker Build

### 1. docker compose version

to check that I have it and it is up to date with build instructions

### 2. Intended File structure

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/99e2b0c4-9bf9-4064-93ad-d41bdf60840d)

### 3. Forming structure

`mkdir lemp`

`cd lemp`

`mkdir nginx-conf`

`mkdir php-files`

### 4. In lemp directory

`nano docker-compose.yml`

```version: '3.8'

# Services
services:

    # PHP Service
    php:
        build:
            dockerfile: php-dockerfile
        volumes:
            - './php-files:/var/www/html'
        depends_on:
            - mariadb

    # Nginx Service
    nginx:
        image: nginx:latest
        ports:
            - 80:80
        links:
            - 'php'
        volumes:
            - './php-files:/var/www/html'
            - './nginx-conf:/etc/nginx/conf.d'
        depends_on:
            - php

    # MariaDB Service
    mariadb:
        image: mariadb:10.9
        environment:
            MYSQL_ROOT_PASSWORD: your_password
        volumes:
            - mysqldata:/var/lib/mysql

    # phpMyAdmin Service
    phpmyadmin:
        image: phpmyadmin/phpmyadmin:latest
        ports:
            - 8080:80
        environment:
            PMA_HOST: mariadb
        depends_on:
            - mariadb

# Volumes
volumes:

  mysqldata: 
```


`ctrl o`

`ctrl x`

### 5. In lemp directory create php-dockerfile

`nano php-dockerfile`

```FROM php:8.1-fpm

# Installing dependencies for the PHP modules
RUN apt-get update && \
    apt-get install -y zip libzip-dev libpng-dev

# Installing additional PHP modules
RUN docker-php-ext-install mysqli pdo pdo_mysql gd zip
```



`ctrl o`

`ctrl x`

### 6. In lemp/php-files

`nano index.php`

```<?php phpinfo(); ?>```



`ctrl o`

`ctrl x`

### 7. In lemp/nginx-conf

`nano nginx.conf`

```server {
    listen 80 default_server;
    listen [::]:80 default_server;
    
    server_name localhost;

    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~* \.php$ {
        fastcgi_pass php:9000;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param SCRIPT_NAME $fastcgi_script_name;
    }
}
```


`ctrl o`

`ctrl x`

### 8. MariaDB Service in compose-yml file

I replaced  `your_password` with `RoxiRUlesTheWorld` next to the directive `MYSQL_ROOT_PASSWORD`


```# MariaDB Service
    mariadb:
        image: mariadb:10.9
        environment:
            MYSQL_ROOT_PASSWORD: RoxiRulesTheWorld
        volumes:
            - mysqldata:/var/lib/mysql
```


### 9. build and start-up

`docker compose up --build`

### 10. visit: 10.0.5.12:80:80

### 11. Log in:

username: root

password: RoxiRulesTheWorld


***

### Error:

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/8891eaf6-7a88-464b-b238-070060a01ec8)

### Solution: `docker compose up --build`


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/79652b56-8b14-4c2a-937a-a718b3ce4117)


# My changes

I added the root password.


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/315ad8a1-56c2-44f4-91f5-144b3930ed35)



### Not sure how to solve this error

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/022e628a-084a-4584-b4cb-687e91d33774)

Error resolved

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/3b1c7aa0-c12f-490b-aaa1-928839fcce44)

Solution:

`docker compose stop <image id>`

`docker compose up -d --build`















