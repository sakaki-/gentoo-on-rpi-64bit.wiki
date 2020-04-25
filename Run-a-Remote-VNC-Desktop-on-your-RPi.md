Remotely access a desktop session on your RPi4 or RPi3, using VNC, even when your Pi doesn't have a local monitor or keyboard attached!

## Introduction

It is often useful to be able to connect to your RPi4/3 from a (possibly geographically distant) computer, and run a **remote desktop** on it.

So, in this tutorial, I'll show how to set up a **[`tigervnc`](https://packages.gentoo.org/packages/net-misc/tigervnc)** server on your RPi, and also (briefly) review how to install and use both the `tigervnc` client on a Linux box, and the compatible [RealVNC VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/windows/) client on a Windows box.

> [VNC](https://en.wikipedia.org/wiki/Virtual_Network_Computing) is a widely used remote access protocol, for which many open-source (and proprietary) clients (and servers) are available.

The process involved isn't difficult or time consuming!

> For avoidance of doubt, you _won't_ need to keep a screen, mouse or keyboard locally attached to the RPi you wish to remotely access (although you can do if you wish).

## Installing and Setting Up the `tigervnc` Server

Although not shipped pre-installed with the image, the [FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software) `tigervnc` package is available in pre-compiled form on the project's [binhost](https://github.com/sakaki-/gentoo-on-rpi-64bit#binhost), and the `server` USE flag for this package is (by default) set, via the [custom profile](https://github.com/sakaki-/rpi3-overlay/blob/master/profiles/targets/rpi3/package.use/tigervnc).

So, to install it, running as the regular user, you need simply issue:

```console
demouser@pi64 ~ $ sudo emaint sync --repo genpi64
demouser@pi64 ~ $ sudo emerge --verbose --noreplace net-misc/tigervnc
```

This shouldn't take long to complete. <a id="setup_vnc_password"></a>Once done, set up a VNC password for your regular user. Issue:

```console
demouser@pi64 ~ $ vncpasswd
Password: <type your new VNC password, and press Enter>
Verify: <type it again, and press Enter>
Would you like to enter a view-only password (y/n)? <press n then Enter>
```

> Choose a password that is _different_ from that which you use for login, and, for compatibility with popular VNC clients, between 6 and 8 characters in length. Don't be too concerned about security implications of such a password, as I'll cover how to tunnel your VNC traffic securely over `ssh`, [later](#ssh_tunnel) in this tutorial.

With that done, we need to run the server once briefly: this will create a number of default files, which we can then edit as required.

Still as the regular user, issue:

```console
demouser@pi64 ~ $ vncserver

New 'pi64:1 (demouser)' desktop is pi64:1

Creating default startup script /home/demouser/.vnc/xstartup
Creating default config /home/demouser/.vnc/config
Starting applications specified in /home/demouser/.vnc/xstartup
Log file is /home/demouser/.vnc/pi64:1.log
```

> Your output may differ slightly.

Since the files we need now exist, you can safely stop the server (on display `:1`) again. Issue:

```console
demouser@pi64 ~ $ vncserver -kill :1
```

Next, edit your (regular user's) `~/.vnc/xstartup` file (it will have been created by the previous `vncserver` run), to instruct `tigervnc` how you'd like your (virtual) desktop to appear. Issue:

```console
demouser@pi64 ~ $ mousepad ~/.vnc/xstartup &>/dev/null&
```

> If setting up the RPi over an `ssh` connection, you can use e.g. `nano -w ~/.vnc/xstartup` instead.

Then edit this file so it reads:

```sh
#!/bin/sh
# run a regular desktop
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
vncconfig -iconic &
xfce4-session &
```

Save the file, and exit the editor.

The simple script above, which you can of course modify as required, specifies that:
* the created session should be isolated from any existing one;
* the `vncconfig` program (which allows shared clipboard preferences etc. to be set) should be started and iconified; and
* a vanilla `xfce4-session` should be commenced (using your user's default panel settings etc.).

With that done, we need to instruct the `tigervnc` server to bring up this virtual display whenever it is run. To do so, issue (you need root privileges this time, so we'll use `sudo`):

```console
demouser@pi64 ~ $ sudo mousepad /etc/conf.d/tigervnc &>/dev/null&
```

> If setting up the RPi over an `ssh` connection, you can use e.g. `sudo nano -w /etc/conf.d/tigervnc` instead.

Modify the `DISPLAYS` line in that file, editing it so it now reads:

```ini
DISPLAYS="demouser:1"
```

> Obviously, adapt for your username, if not still running as `demouser`.

Leave the rest of the file as-is. Save the file, and exit the editor.

> Tip: you can also uncomment and tweak the `VNC_OPTS` in this file, if you want to pass options to `vncserver`. For example, to change the default desktop dimensions of the virtual desktop, pass `-geometry <width>x<height>` here. You can get a overview of what's available by looking at `man vncserver`. We'll run with the default settings to get going, but feel free to revisit this later should you wish.

In order for Qt applications to launch, you need to export your XAUTHORITY environment variable.  You can do this automatically by adding the the following line to the end of your `.bashrc` file.

```console
demouser@pi64 ~ $ echo "export XAUTHORITY=~/.Xauthority" >> ~/.bashrc
```

That's the basic configuration done!

## Testing the Service

You can now start the `tigervnc` service to test it out (this will invoke `vncserver` for us, under the hood). Issue:

```console
demouser@pi64 ~ $ sudo rc-service tigervnc start
```

and the VNC server should begin running, listening for connections on port `5901/tcp` by default.

<a id="find_ip_address"></a>Now find the current IP address of your RPi, with:


```console
demouser@pi64 ~ $ ifconfig
```

> I'll use the (example) address `192.168.1.100` in what follows, but obviously, you'll need to substitute with your own. For test purposes, it's best to run the client machine on the same (hopefully firewalled!) local network as your RPi, since we don't yet have `ssh` set up, so the connection will be insecure.

Next, we can set up the client system. In what follows, I'll describe how to connect from both a Linux and Windows PC.

> Both `tigervnc` and RealVNC VNC Viewer are also available for macOS.

### Option 1: Connecting from a Linux System

The best performance when connecting from another Linux box will be achieved by using a `tigervnc` client (since that will support all the available compression options etc.)

For example, suppose you have a Gentoo Linux PC on same subnet as your RPi4 / RPi3.

> You could of course use another RPi to be the client, if you chose ^-^

You could then simply issue:

```console
user@gentoopc ~ $ sudo emerge --verbose --noreplace net-misc/tigervnc
```

to install it.

> Other VNC clients are, of course, available. Check your particular distro's package list for details.

Next, make sure you have basic connectivity to your RPi:

```console
user@gentoopc ~ $ ping -c 3 192.168.1.100
```

> Remember to adapt the IP address as required for the actual address of _your_ RPi, which you determined using `ifconfig` [above](#find_ip_address).

and, assuming it responds to the `ping` as expected, start the viewer (VNC client):

```console
user@gentoopc ~ $ vncviewer 192.168.1.100:5901 &
```

> Again, remember to substitute the appropriate IP address for `192.168.1.100` in the above. The `:5901` suffix denotes which port to connect to, and should be retained.

Enter the VNC access password when prompted (the one you set up [earlier](#setup_vnc_password)), press <kbd>OK</kbd>, and voilà, you should have a remote desktop visible!

![tigervnc client connection from Linux PC to gentoo-on-rpi-64bit system](https://raw.githubusercontent.com/sakaki-/resources/master/raspberrypi/pi3/tigervnc_client.jpg)

This can now be used like a regular desktop connection. Obviously, things like video playback will be considerably slower than when running locally, as each individual update must be sent across the network, but overall the experience should be quite usable.

> One point to note: if you _do_ run a local graphical session on your target RPi4 / RPi3 as well, it will be distinct from this one, even if both are running at the same time. It is possible to set `tigervnc` up so the remote and local (if any) desktops are one and the same (an approach sometimes used by remote helpdesks etc.) but we we won't cover that here. Look at `man x0vncserver` if this topic interests you, for further information.

### Option 2: Connecting from a Windows System

Many options (including `tigervnc`!) are available on Windows, but I'll concentrate on RealVNC's VNC Viewer here, as it is widely used. If you don't already have it on your system, download and install it now (be sure you choose the "Windows" version), from [here](https://www.realvnc.com/en/connect/download/viewer/windows/).

> The RealVNC Viewer software is (financially) free to use at time of writing, but has a click-through EULA you will need to review and accept, upon installation.

> You can also use the native Windows `RDP` viewer if you wish; please see [[my notes here|Access your RPi's Desktop Remotely from a Windows Box via RDP]].

Once done, open the app, dismiss any initial dialogs, then click on <kbd>File</kbd> &rarr; <kbd>New connection...</kbd>. Enter the address and a short nickname in the dialog that opens, as shown in the example below:

<img src="https://raw.githubusercontent.com/sakaki-/resources/master/raspberrypi/pi3/vnc_connect_dialog.png" alt="Specifying connection parameters to a RealVNC client on Windows" width="400"/>

> Remember to substitute the appropriate IP address for `192.168.1.100` in the above. The `::5901` suffix denotes which port to connect to, and should be retained (you use a dual colon separator for this app).

Once you have filled this out, to avoid an ugly display, click on the <kbd>Options</kbd> tab, and then set the `Picture quality:` dropdown to `Medium` (at least). Then click <kbd>OK</kbd> to dismiss the dialog.

You should now see a large icon representing your new connection, labelled with the nickname you specified. Double-click on it, dismissing the `Unencrypted connection` warning (if shown) by pressing <kbd>Continue</kbd>, and then enter the password you set [earlier](#setup_vnc_password) when prompted, and click <kbd>OK</kbd>. That's it, you should now be in:

![RealVNC client connection from Windows PC to gentoo-on-rpi-64bit system](https://raw.githubusercontent.com/sakaki-/resources/master/raspberrypi/pi3/vnc_connect_desktop.jpg)

If you move your cursor to the top centre edge of the virtual desktop, a drop-down menu will appear, from where you can change viewer settings etc. 

## <a id="start_on_boot"></a>Automatically Starting the `tigervnc` Server on Boot

If you would like the `tigervnc` server to start automatically each boot, then simply issue:

```console
demouser@pi64 ~ $ sudo rc-update add tigervnc default
```

You need only do this once.

> Tip: you may wish to assign a fixed IP address to your RPi (either via your router, or using NetworkManager) if you are going to connect to it regularly, for convenience. Also, note that wired headless systems are generally more reliable, and easier to debug, than wireless ones.

To remove the auto-start again (should you want to do so at some future point), simply issue:

```console
demouser@pi64 ~ $ sudo rc-update del tigervnc default
```

## Running your RPi with no Attached Monitor

If you wish, you can run your target RPi4 (or RPi3) with no monitor attached, and use the virtual desktop exclusively. If you do this, you can also, at your option, disable the default `vc4` graphics display driver and X11 server, to save system resources. To do so (remember, this is optional!) issue:

```console
demouser@pi64 ~ $ sudo rc-update del xdm default
```

then:

```console
demouser@pi64 ~ $ sudo mousepad /boot/config.txt &>/dev/null&
```

> If setting up the RPi over an `ssh` connection, you can use e.g. `sudo nano -w /boot/config.txt` instead.

Comment out the following line in that file, so it now reads:

```ini
#dtoverlay=vc4-fkms-v3d,cma-256
```

> Depending on your configuration, the `,cma-256` suffix may be absent; even so, that's the line you need to comment out.

Leave the rest of the file as-is. Save, and exit the editor. Make sure you have set up the `tigervnc` server to automatically start up on boot (as described [above](#start_on_boot)), then reboot your RPi.

Should you wish to re-enable a locally connected display at some point in future, simply uncomment the above line in `/boot/config.txt` again, and then issue:

```console
demouser@pi64 ~ $ sudo rc-update add xdm default
```

and reboot.

## <a id="ssh_tunnel"></a>Tunnelling VNC over `ssh`

If you would like to connect to your RPi's remote desktop across the Internet, you don't have to expose the unencrypted VNC server traffic directly. Instead, you can use `ssh` to _tunnel_ your VNC connection, which is much more secure.

Assuming you already:
* have working `ssh` credentials set up on your RPi for your regular user (password or public key), and
* can successfully use these to log in remotely (to a shell prompt), and
* have set up a `tigervnc` server on that RPi as detailed above;
then it is a simple matter to create such a tunnel.

To do so, on your remote Linux (i.e. VNC client) PC simply issue:

```console
user@gentoopc ~ $ ssh -f -N -T -L 55901:127.0.0.1:5901 demouser@yourhost.org
```

In the above, the `-f` makes the command run in the background; `-N` means there is no separate remote command to execute; `-T` disables pseudo-terminal allocation, and `-L` precedes the port-forwarding specification string itself. `127.0.0.1` is the special IPv4 local loopback address.

> Obviously, substitute the address you normally use to access your RPi across the Internet, for `demouser@yourhost.org` in the above. Feel free to substitute another port for the local 55901 used above, if you like; there's nothing 'magic' about it.

After typing in the login password for `demouser` and pressing <kbd>Enter</kbd> (if you don't have password-less public key login set up, that is), the above `ssh` command will appear to complete silently, but in fact will set up a persistent port-forwarding tunnel between port 55901 on 127.0.0.1 (`localhost`) and port 5901 on the RPi (as you can check with e.g. `netstat -vatn`).

> Tip: to make it easier to disconnect the `ssh` tunnel when done, you can omit the `-f`; you can then kill it (in the terminal window) with <kbd>Ctrl</kbd><kbd>c</kbd> when finished.

> **Important**: make sure you have *changed* the `demouser` and `root` passwords (from the shipped `raspberrypi64` defaults) &mdash; or better yet have set up public-key-only remote logins &mdash; before exposing your RPi4/3 to the Internet for `ssh` access.

You can now start up a VNC connection as before, except this time, point the viewer at the _local_ side of the tunnel:

```console
user@gentoopc ~ $ vncviewer 127.0.0.1:55901 &
```

You can ignore any warnings from `vncviewer` that `This connection is not secure` now: the client is unaware that the connection is being tunneled (securely) via `ssh` (but it is). 

> Windows users can also set up this kind of `ssh` tunnel using e.g. the free [`PuTTY`](https://www.ssh.com/ssh/putty/) application (see e.g. [these notes](https://www.theurbanpenguin.com/creating-an-ssh-tunnel-with-putty-to-secure-vnc/) for further details). macOS users have the `ssh` utility [directly available](https://www.ssh.com/ssh/putty/mac/#sec-Using-the-built-in-SSH-client-in-Mac-OS-X) at the command line.

Have fun!
