# Take Wordpress container down

1. ` docker compose down` (don't want to mess with port 80)

2. mkdir bitnami

3. cd bitnami

4. nano compose.yaml

5. 

![image](https://github.com/InaFricke/SYS265-01/assets/112408740/0a5c24ac-3450-4de4-b4b1-dc9a0a1a8937)






https://linuxiac.com/how-to-set-up-lemp-stack-with-docker-compose/








# Mongo

Link to dockerhub resource

https://hub.docker.com/_/mongo


***

1. Rename and move compose.yml to usedwp.yml

2. Name yml file `stack.yml`

<img width="422" alt="image" src="https://github.com/InaFricke/SYS265-01/assets/112408740/81fb1615-3fde-4440-bc8a-7804d8fea485">


3. `docker-compose -f stack.yml up`

4. confirm firewall is open for 8081 

`sudo ufw allow 8081/tcp`

`sudo ufw reload'

4. once initialized visit http://docker01-ina:8081




