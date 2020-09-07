This page contains commands how to start DS with specified custom 3rd party service config

### ds-custom-redis

```
docker run --name ds-redis -itd -p 80:80 -e REDIS_SERVER_HOST='REDIS_IP' -e REDIS_SERVER_PORT='6379' -v /opt/onlyoffice/Data:/var/www/onlyoffice/Data onlyoffice/documentserver
sleep 30 # init doc-server
docker exec -it ds-redis sed -i 's/600000/100000/g' /var/www/onlyoffice/documentserver/server/Metrics/config/config.js
docker exec -it ds-redis /var/www/onlyoffice/documentserver/npm/node_modules/.bin/json -f /etc/onlyoffice/documentserver/default.json -I -e 'this.statsd.useMetrics=true'
docker exec -it ds-redis supervisorctl restart all
```

### ds-custom-rabbit

```
docker run --name ds-rabbit -itd -p 80:80 -e AMQP_SERVER_URL='amqp://admin:password@RABBIT_IP' -e AMQP_SERVER_TYPE='rabbitmq' -v /opt/onlyoffice/Data:/var/www/onlyoffice/Data onlyoffice/documentserver
sleep 30 # init doc-server
docker exec -it ds-rabbit sed -i 's/600000/100000/g' /var/www/onlyoffice/documentserver/server/Metrics/config/config.js
docker exec -it ds-rabbit /var/www/onlyoffice/documentserver/npm/node_modules/.bin/json -f /etc/onlyoffice/documentserver/default.json -I -e 'this.statsd.useMetrics=true'
docker exec -it ds-rabbit supervisorctl restart all
```