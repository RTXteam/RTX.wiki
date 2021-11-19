1. ssh into the arax server: `ssh <user>@<arax server name>`
2. get into the docker container: `sudo docker exec -ti rtx1 bash`
3. look at which services are running: `service --status-all` this should return a list that looks similar to the following:
```
 [ + ]  RTX_Complete
 [ + ]  RTX_OpenAPI_beta
 [ + ]  RTX_OpenAPI_devED
 [ + ]  RTX_OpenAPI_devLM
 [ - ]  RTX_OpenAPI_dili
 [ + ]  RTX_OpenAPI_kg2
 [ - ]  RTX_OpenAPI_legacy
 [ - ]  RTX_OpenAPI_mvp
 [ - ]  RTX_OpenAPI_production
 [ + ]  RTX_OpenAPI_test
 [ + ]  apache-htcacheclean
 [ + ]  apache2
 [ - ]  apparmor
 [ - ]  bootmisc.sh
 [ - ]  checkfs.sh
 [ - ]  checkroot-bootclean.sh
 [ - ]  checkroot.sh
 [ - ]  cron
 [ - ]  dbus
 [ - ]  hostname.sh
 [ ? ]  hwclock.sh
 [ - ]  killprocs
 [ - ]  mountall-bootclean.sh
 [ - ]  mountall.sh
 [ - ]  mountdevsubfs.sh
 [ - ]  mountkernfs.sh
 [ - ]  mountnfs-bootclean.sh
 [ - ]  mountnfs.sh
 [ + ]  mysql
 [ + ]  neo4j
 [ ? ]  networking
 [ - ]  nginx
 [ ? ]  ondemand
 [ - ]  procps
 [ - ]  rc.local
 [ - ]  rsync
 [ - ]  sendsigs
 [ - ]  umountfs
 [ - ]  umountnfs.sh
 [ - ]  umountroot
 [ - ]  unattended-upgrades
 [ - ]  urandom
 [ - ]  x11-common
```
4. the services that need to be running for production are `apache2`, `mysql`, `apache-htcacheclean`, `RTX_Complete`, and `RTX_OpenAPI_production`. 
5. In this case `RTX_OpenAPI_production` is not running to start again run `service RTX_OpenAPI_production start` to start it again. This should print the following if all goes well:
```
 * Starting system RTX_OpenAPI_production daemon                         [ OK ]
```

# But what if the whole container has gone down?

1. Check the list of containers: `sudo docker ps -a`
2. (a) If the container `rtx1` is running but is not responding restart it with `sudo docker restart rtx1`

   (b) Otherwise, if it is stopped start it with `sudo docker start rtx1`
3. get into the docker container: `sudo docker exec -ti rtx1 bash`
4. Start all of the commonly used services:
```
service apache2 start
service apache-htcacheclean start
service mysql start
service RTX_Complete start
service RTX_OpenAPI_production start
service RTX_OpenAPI_kg2 start
service RTX_OpenAPI_beta start
service RTX_OpenAPI_kg2beta start
service RTX_OpenAPI_test start
service RTX_OpenAPI_devED start
service RTX_OpenAPI_devLM start
```
5. Wait a few seconds and double check that it is running at arax.ncats.io