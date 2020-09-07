This page contains commands how to start DS with specified custom 3rd party service config

### ds-custom-redis

```
docker run --name ds-redis -itd -p 80:80 -e REDIS_SERVER_HOST='REDIS_IP' -e REDIS_SERVER_PORT='6379' -v /opt/onlyoffice/Data:/var/www/onlyoffice/Data onlyoffice/documentserver
sleep 30 # init doc-server
docker exec -it ds-redis sed -i 's/600000/100000/g' /var/www/onlyoffice/documentserver/server/Metrics/config/config.js
docker exec -it ds-redis /var/www/onlyoffice/documentserver/npm/node_modules/.bin/json -f /etc/onlyoffice/documentserver/default.json -I -e 'this.statsd.useMetrics=true'
docker exec -it ds-redis supervisorctl restart all
```

### ds-custom-redis-cluster

```
docker run --name ds-redis-cluster -itd -p 80:80 -e REDIS_SERVER_HOST='REDIS_CLUSTER_IP' -e REDIS_SERVER_PORT='6379' -v /opt/onlyoffice/Data:/var/www/onlyoffice/Data onlyoffice/documentserver-ie
sleep 30 # init doc-server
docker exec -it ds-redis-cluster sed -i 's/600000/100000/g' /var/www/onlyoffice/documentserver/server/Metrics/config/config.js
docker exec -it ds-redis-cluster /var/www/onlyoffice/documentserver/npm/node_modules/.bin/json -f /etc/onlyoffice/documentserver/default.json -I -e 'this.statsd.useMetrics=true'
docker exec -it ds-redis-cluster supervisorctl restart all
```

### ds-custom-rabbit

```
docker run --name ds-rabbit -itd -p 80:80 -e AMQP_SERVER_URL='amqp://admin:password@RABBIT_IP' -e AMQP_SERVER_TYPE='rabbitmq' -v /opt/onlyoffice/Data:/var/www/onlyoffice/Data onlyoffice/documentserver
sleep 30 # init doc-server
docker exec -it ds-rabbit sed -i 's/600000/100000/g' /var/www/onlyoffice/documentserver/server/Metrics/config/config.js
docker exec -it ds-rabbit /var/www/onlyoffice/documentserver/npm/node_modules/.bin/json -f /etc/onlyoffice/documentserver/default.json -I -e 'this.statsd.useMetrics=true'
docker exec -it ds-rabbit supervisorctl restart all
```

### ds-custom-postgres

```
docker run --name ds-postgre -itd -p 80:80 -e POSTGRESQL_SERVER_HOST='POSTGRES_IP' -e POSTGRESQL_SERVER_PORT=5432 -e POSTGRESQL_SERVER_DB_NAME='onlyoffice' -e POSTGRESQL_SERVER_USER='onlyoffice' -e POSTGRESQL_SERVER_PASS='onlyoffice' -v /opt/onlyoffice/Data:/var/www/onlyoffice/Data onlyoffice/documentserver
sleep 30 # init doc-server
docker exec -it ds-postgre sed -i 's/600000/100000/g' /var/www/onlyoffice/documentserver/server/Metrics/config/config.js
docker exec -it ds-postgre /var/www/onlyoffice/documentserver/npm/node_modules/.bin/json -f /etc/onlyoffice/documentserver/default.json -I -e 'this.statsd.useMetrics=true'
docker exec -it ds-postgre supervisorctl restart all
```

### ds-custom-all-services

```
docker run --name=ds-custom-services -itd -p 80:80 -e POSTGRESQL_SERVER_HOST='POSTGRE_IP' -e POSTGRESQL_SERVER_PORT=5432 -e POSTGRESQL_SERVER_DB_NAME='onlyoffice' -e POSTGRESQL_SERVER_USER='onlyoffice' -e POSTGRESQL_SERVER_PASS='onlyoffice' -e REDIS_SERVER_HOST='REDIS_IP' -e REDIS_SERVER_PORT='6379' -e AMQP_SERVER_URL='amqp://onlyoffice:onlyoffice@RABBIT_IP:5672' -e AMQP_SERVER_TYPE='rabbitmq' -v /opt/onlyoffice/Data:/var/www/onlyoffice/Data onlyoffice/documentserver
sleep 30 # init doc-server
docker exec -it ds-custom-services sed -i 's/600000/100000/g' /var/www/onlyoffice/documentserver/server/Metrics/config/config.js
docker exec -it ds-custom-services /var/www/onlyoffice/documentserver/npm/node_modules/.bin/json -f /etc/onlyoffice/documentserver/default.json -I -e 'this.statsd.useMetrics=true'
docker exec -it ds-custom-services supervisorctl restart all
```
