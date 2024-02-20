
Source: https://linuxiac.com/how-to-set-up-lemp-stack-with-docker-compose/

# Docker Build

1. docker compose version

to check that I have it and it is up to date with build instructions

2. Intended File structure

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/99e2b0c4-9bf9-4064-93ad-d41bdf60840d)

3. Forming structure

`mkdir lemp`

`cd lemp`

`mkdir nginx-conf`

`mkdir php-files`

4. In lemp directory

`nano docker-compose.yml`

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/852d8a61-74f6-48c1-8111-80725a246ee5)

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/0babc8d8-8171-4b4b-ab91-cdd7eba6fc3b)

`ctrl o`

`ctrl x`

5. create php-dockerfile

`nano php-dockerfile`








Error:

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/8891eaf6-7a88-464b-b238-070060a01ec8)

Solution: `docker compose up --build`


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/79652b56-8b14-4c2a-937a-a718b3ce4117)


# My changes

I added the root password.


![image](https://github.com/InaFricke/SYS265-01/assets/112408740/315ad8a1-56c2-44f4-91f5-144b3930ed35)



### Not sure how to solve this error

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/022e628a-084a-4584-b4cb-687e91d33774)












