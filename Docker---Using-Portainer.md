## Overview

This is just an overview to roughly explain how Docker / Portainer works for someone who has never used Docker before.
The following menu entries provide a simple overview of the Host and list of Events

  * Dashboard
  * Host
  * Events

## Settings

  * Endpoints <br>
    Each endpoint can be thought of as a connection to a docker server. <br>
    Typically in a small setup there will just be a local endpoint for the local docker server daemon

  * Registries <br>
    Each registry is a list of available images that can be deployed as a container. <br>
    DockerHub is the general online source of images, but personal / private registries can be added here also

## Runtime

  * Volumes <br>
    these are typically directories on the disk which are used for data storage outside of the container. <br>
    The idea is to keep data out of the container, such as database content. <br>
    A volume can be shared between multiple containers. <br>
    If you destroy a container and bring it back up again (as part of an upgrade) the volume will keep the data secure outside of the container.

  * Containers <br>
    A container can be thought of as similar to a virtual machine. <br>
    It's the server instance running or stopped inside of docker that might be a database or wiki or something else. <br>
    These are created from images which need to be downloaded if they're not already present. <br>
    Also the image needs to remain on disk while the container is in use.

  * Networks <br>
    This can be used to alter or change the internal network used by Docker images. <br>

  * Images <br>
    An image can be thought of as a template or image of data that can be deployed out as a container. <br>
    These are used for setting up new instances of a container.


## Deployment

When it comes to deploying docker images things can get a little complicated. <br>

Generally the first two main approaches are via

  * The use of "docker run" at the command line
  * The use of docker compose files such as docker-compose.yml

The main advantage of docker compose files is that you can keep all the settings / ports to be forwarded etc within a single file, instead of having to remember lots of command line options.
It's also possible to specify multiple containers to be created at the same time, such as a database and application to connect to the database as part of a "stack"

TODO




In order to deploy multiple images and settings all at the same time as a single job a thing called "docker compose" was invented. <br>
With docker compose scripts (see Gitea as an example - https://docs.gitea.io/en-us/install-with-docker/) <br>
This can be thought of as sitting a level above a docker image in terms of a script to set things up.

There has however been some issues getting docker-compose working with Portainer. <br>
The current version of docker-compose is run via python and can be emerged on the Rpi4 under gentoo

### Portainer - Application Templates

One alternative to this is a type of template employed by portainer called application templates. <br>
These are typically json files read in by portainer. They do have some drawbacks however. <br>
Currently with Version 2 of Portainer there's no support (yet) for adding url's for users own json files in the settings.

### Portainer - Stacks

Portainer Stacks is another option. <br>
This method uses an old library called Libcompose, the main drawback to this is that you can't use docker compose V3 scripts. It's limited to Version 2 of the script
see - https://github.com/portainer/portainer/issues/3750

I don't think this is the same as docker's recent stacks feature (which use docker swarm mode)
This makes things a little confusing

### Other Options

This video here shows some other available options for templates

  * https://www.youtube.com/watch?v=aQxtAmDEFXk

**Taisun** <br>
This uses a yaml file for it's stack which places values typed in a form into a docker compose file before running it - https://github.com/Taisun-Docker/taisun/wiki/Templates

**Yacht** <br>
This one seems very pre alpha - https://github.com/SelfhostedPro/Yacht
