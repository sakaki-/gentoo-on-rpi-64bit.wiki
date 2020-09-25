# Setting up Docker

This is just a quick run through on setting up docker and a Gui on the rpi under gentoo

  * https://wiki.gentoo.org/wiki/Docker

## Install

First to install docker from the command line as root
```
emerge app-emulation/docker
```

Next to start it up (assuming we're using openrc)
```
# Start the service
/etc/init.d/docker start
# Add to default run level
rc-update add docker default
```

## Kernel Configuration

In some cases we need to turn on some kernel options and rebuild the kernel. <br>
There is a script that can be used to check if the correct options are switched on.

```
/usr/share/docker/contrib/check-config.sh
```

However something to be aware of is that with newer kernel's they sometimes change the config option names. <br>
So you may get a False Positive on a missing configuration entry.

As an example
  * CONFIG_NF_NAT_IPV4 has moved to CONFIG_IP_NF_NAT
  * CONFIG_NF_NAT_NEEDED has moved to CONFIG_NF_NAT

## Docker Configuration

To show information about docker
```
docker info
```

To edit / change the docker configuration <br>
in this example I'm changing the data root where the images etc are stored
```
# Edit the docker config File
vi /etc/conf.d/docker
```

Change the data root
```
DOCKER_OPTS="--data-root /mnt/vol2/var/docker"
```

Restart docker
```
/etc/init.d/docker restart
```

To do a basic test to check we can deploy a docker image
```
docker run --rm hello-world
```

## Gui Setup

  * https://www.portainer.io/
  * https://appfleet.com/blog/top-gui-for-docker/

### Portainer

One of the best Gui's for docker is Portainer which is a web base UI for managing docker containers. <br>
In order to install it we need to deploy it as a docker container to the server.
```
docker volume create portainer_data
docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce
```

Note the above is for the newer version2. <br>
We should now be able to access the UI via the web on port 9000

  * http://DOCKER_HOST:9000

It should prompt for the creation of a new admin user, so set one up. <br>
And when asked click on the **Local / Continue** option for which docker server to manage
