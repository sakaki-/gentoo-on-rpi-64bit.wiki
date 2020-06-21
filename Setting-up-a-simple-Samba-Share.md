This example is for a basic shared drive that can be accessed from windows without a username / password. <br>
Just to move files back and forth in an easy fashion.

A more detailed setup can be gleamed from reading the gentoo wiki guides.

  * https://wiki.gentoo.org/wiki/Samba/Guide
  * https://wiki.gentoo.org/wiki/Samba


## Installing

First lets make sure the packages we need are installed
```
emerge net-fs/samba
emerge cifs-utils
```

## Configuring samba

Next setup a new configuration
```
cp /etc/samba/smb.conf.default /etc/samba/smb.conf
```

Setup a new directory for general sharing (the below is just an example)
```
mkdir /mnt/vol2/share
chown -R demouser /mnt/vol2/share
chgrp -R demouser /mnt/vol2/share
```

Next lets change some settings
```
# Default workgroup used by most windows installs
   workgroup = WORKGROUP
# Lets add all interfaces
   interfaces = wlan0 lo eth0
# Lets add in our local subnet (this will vary based on your internal network in use)
# The 127. is for local loopback on 127.0.0.1
   hosts allow = 192.168.1. 127.
# Deny everything else
   hosts deny = 0.0.0.0/0

# This compares the user trying to access the share to the samba database
# if no match is found then map to the guest user account, this allows for shares with no logons
security = user
map to guest = Bad User

# Setup a directory anyone can read / write from
# but writes will appear to originate from the demouser account
[share]
   path = /mnt/vol2/share
   public = yes
   only guest = yes
   writable = yes
   printable = no
   force user = demouser
```

## Starting the service

```
# To start the service up
/etc/init.d/samba start

# To add samba to the default run level
rc-update add samba default
```

## Accessing the share from windows

In order to access the share from windows try typing in the following into windows explorer
```
\\<server-name>\
\\<server-name>\share
```

## Accessing the share from linux

Lets say we want to mount from within linux (a different linux box)
```
mkdir -p /mnt/test
mount.cifs //<server-name>/share /mnt/test -o guest
```

If we want to add to fstab to mount on bootup
```
//<server-name>/share /mnt/test cifs guest
```
