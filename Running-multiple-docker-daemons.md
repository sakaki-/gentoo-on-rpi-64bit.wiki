# Setting up a 2nd Docker daemon

This is a list of details on how to run multiple docker daemons on a single host under gentoo. <br>
I found this useful from a point of view of running one daemon for development (default) and the other for production (-prod).

The idea being to avoid deleting anything inside the prod setup when messing with containers or images inside the default development daemon. <br>
So two separate isolated docker daemons, one that might contain a wiki or gitea server and a second for development / messing around with.

  * https://www.jujens.eu/posts/en/2018/Feb/25/multiple-docker/
  * https://stackoverflow.com/questions/32334167/is-it-possible-to-start-multiple-docker-daemons-on-the-same-machine


## Bridge Setup

Normally by default docker will setup it's own network bridge called **docker0** on the system and use that. <br>
Since we're using two docker daemons at the same time I've found it's better instead to set these up manually via gentoo's networking setup. <br>
To avoid both daemons trying to use the same bridge name at the same time.

  * https://wiki.gentoo.org/wiki/Network_bridge
  * https://docs.docker.com/network/bridge/

First lets setup the **/etc/conf.d/net** file (create one if it doesn't already exist)
``` sh
# Default docker for development
bridge_dockerdevel=""
config_dockerdevel="10.100.0.0 netmask 255.255.255.0"
routes_dockerdevel="default via 0.0.0.0"
bridge_forward_delay_dockerdevel=0
bridge_hello_time_dockerdevel=1000

# Isolated Docker production containers
bridge_dockerprod=""
config_dockerprod="10.101.0.0 netmask 255.255.255.0"
routes_dockerprod="default via 0.0.0.0"
bridge_forward_delay_dockerprod=0
bridge_hello_time_dockerprod=1000
```

Next let's create some symbolic links and start the bridges up.
``` sh
# Symbolic links for the network bridges
ln -s /etc/init.d/net.lo /etc/init.d/net.dockerdevel
ln -s /etc/init.d/net.lo /etc/init.d/net.dockerprod

# Add to default run level
rc-update add net.dockerdevel default
rc-update add net.dockerprod default

# Startup
/etc/init.d/net.dockerprod start
/etc/init.d/net.dockerdevel start
```

Important note, when setting this up don't use docker0 / net.docker0 as an interface name. <br>
This can lead to docker destroying / taking down the interface on stopping the service for some reason.

We can see if the setup is active via
``` sh
ifconfig -a
brctl show
```

## Docker Config Setup

Next we want to setup a second init script for docker-prod (production)
``` sh
cd /etc/init.d/
ln -s /etc/init.d/docker /etc/init.d/docker-prod
```

Next we want to copy over the conf.d file
``` sh
cd /etc/conf.d/
cp docker docker-prod
```

### conf.d files

For **/etc/conf.d/docker** we should be able to leave this as is assuming it's already been setup to look at **/etc/docker/daemon.json**

Next let's edit **/etc/conf.d/docker-prod**
``` sh
# /etc/conf.d/docker-prod: config file for /etc/init.d/docker-prod
DOCKER_LOGFILE="/var/log/docker-prod.log"
DOCKER_PIDFILE="/run/docker-prod.pid"
DOCKER_OPTS="--host unix:///var/run/docker-prod.sock --exec-root /var/run/docker-prod --config-file /etc/docker/daemon-prod.json"
```

For this second docker daemon we are changing a few settings so that they don't overlap with the default docker

  * log file -> /var/log/docker-prod.log
  * pid file -> /run/docker-prod.pid (used to track the process id)
  * data root -> /mnt/vol2/var/docker-prod (used for storing containers / images)
  * host socket -> unix:///var/run/docker-prod.sock (this allows us to connect to it from the cli using a different socket)
  * exec root -> /var/run/docker-prod (this is where docker stores it's temporary exec files)
  * config file -> /etc/docker/daemon-prod.json (used for additional settings)

### /etc/docker/ daemon config files

First lets edit **/etc/docker/daemon.json** which should be setup as the default docker config. <br>
Here we're adding a bridge setting to tell it to use a specific bridge interface that's already been setup
```json
{
 "data-root": "/mnt/vol2/var/docker",
 "bridge": "dockerdevel",
 "default-address-pools":
 [
  {"base":"10.100.0.0/16","size":24}
 ]
}
```


Next lets create a new **/etc/docker/daemon-prod.json** file <br>
This contains a different network subnet and different bridge interface (these needs to be different)
```json
{
 "data-root": "/mnt/vol2/var/docker-prod",
 "bridge": "dockerprod",
 "default-address-pools":
 [
  {"base":"10.101.0.0/16","size":24}
 ]
}
```



## Start docker / Setup Portainer

Next lets start both dockers up
``` sh
# Startup
/etc/init.d/docker start
/etc/init.d/docker-prod start

# Add to default run level
rc-update add docker default
rc-update add docker-prod default
```

For docker-prod we now just need to use the following option whenever we want to connect to it from the cli
```
-H unix:///var/run/docker-prod.sock
```

So to setup portainer on it
``` sh
docker -H unix:///var/run/docker-prod.sock volume create portainer_data
docker -H unix:///var/run/docker-prod.sock run -d -p 8001:8000 -p 9001:9000 --name=portainer --restart=always -v /var/run/docker-prod.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce
```

Note 

  * The use of a different port number 80001 / 9001 to avoid conflicting with the portainer on the default docker. <br>
    -p 8001:8000 -p 9001:9000

  * The use of a different socket so that it connects to the correct docker instance <br>
    -v /var/run/docker-prod.sock:/var/run/docker.sock
