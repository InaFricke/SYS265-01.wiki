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




