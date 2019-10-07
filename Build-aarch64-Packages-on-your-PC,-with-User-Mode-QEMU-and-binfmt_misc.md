Compile resource-hungry `aarch64` builds from a `chroot` on your PC, using QEMU's user-mode emulation, via Linux's `binfmt_misc`.

## Introduction

Although most Gentoo packages can straighforwardly be built from source on an RPi3/4 (particularly if you have [`distcc`](https://wiki.gentoo.org/wiki/Distcc) backing, as described elsewhere in [this wiki](https://github.com/sakaki-/gentoo-on-rpi-64bit/wiki)), some are more problematic. For example, at the time of writing, [`dev-lang/rust`](https://packages.gentoo.org/packages/dev-lang/rust) cannot exploit `distcc` (nor will it cross-emerge), and tops out at about 3GiB of swap emerging natively on an RPi3. This is very inefficient, and can lead to build times measured (literally) in days.

But there is another way! Using the [`binfmt_misc`](https://www.kernel.org/doc/Documentation/admin-guide/binfmt-misc.rst) framework, you can request your PC's Linux kernel vector through a nominated "handler" (interpreter or emulator), any time it is asked to invoke an alien userland binary whose initial bytes match a given pattern. As such, if we register a (statically compiled for `x86-64`) user-mode [QEMU](https://en.wikipedia.org/wiki/QEMU) `aarch64` emulator in this capacity, for files matching the `aarch64` ELF header "[magic](https://unix.stackexchange.com/questions/153352/what-is-elf-magic)", we can temporarily mount our RPi system's rootfs ('sysroot') on the PC, `chroot` into it, and then invoke `emerge` operations from there.

The technique may feel slightly surreal the first time you try it, but it works, and can be very useful. Because the `chroot`-ed system is _not_ using QEMU in full system-emulation-mode (but rather, in [user-mode](https://en.wikipedia.org/wiki/QEMU#Operating_modes), where only individual userland binaries are [dynamically translated](http://www.csd.uoc.gr/~hy428/reading/qemu-internals-slides-may6-2014.pdf) on demand, and the PC's kernel still [ultimately handles](https://en.wikipedia.org/wiki/Thunk#Interoperability) all system calls), you can use all the memory and CPU threads available on your PC - so no more 1GiB RAM limit (or swapping)! Furthermore, on a sufficiently powerful `x86-64` host, the improved parallelism available (for all "guest" compiler types, even `rustc` etc.) easily outweighs the loss in per-thread performance (due to binary translation) when compared to native RPi3 (or even RPi4) execution.

In what follows, I'll describe how to set this up when using my [gentoo-on-rpi-64bit](https://github.com/sakaki-/gentoo-on-rpi-64bit) image's rootfs, and a Gentoo Linux PC. It isn't hard to do ^-^

> Note for advanced users: while this user-mode QEMU / `binfmt_misc` / `chroot` approach _can_ be used as an pure alternative to `distcc` on a sufficiently powerful PC host, actually the two approaches complement each other well. That's because:
>  * QEMU can add PC muscle behind tricky compiles (such as those using e.g. `rustc`) which do _not_ distribute, but
>  * for those packages that _do_ use `distcc` (in non-pump mode), QEMU can _also_ perform client header pre-processing more rapidly (in general) than the RPi3 can natively, and
>  * the `distcc` `x86-64` cross-compiler (server) running natively on the PC host (even if it is servicing requests from its own client in the QEMU `chroot`) will run more efficiently than an `aarch64` compiler translated by QEMU.

The instructions which follow may easily be adapted for other target sysroot / host distribution combinations, but doing so is out of scope for this brief article.

## <a id="prep_static_qemu"></a>Preparing a Static QEMU on your Gentoo PC

> <a id="downloadable_qemu"></a>Note that I also have _prebuilt_ `x86-64` versions of the static `qemu-aarch64` and `qemu-aarch64-wrapper` binaries referred to in this section available for download on GitHub ([here](https://github.com/sakaki-/gentoo-on-rpi-64bit/releases/download/v1.2.2/qemu-aarch64) and [here](https://github.com/sakaki-/gentoo-on-rpi-64bit/releases/download/v1.2.1/qemu-aarch64-wrapper)); you may prefer to use these to save time (or if using a non-Gentoo PC host). Use at your own risk! The wrapper is GPL-3 licensed, for the QEMU licenses, please see [here](https://packages.gentoo.org/packages/app-emulation/qemu).

First, you'll need to build a statically-linked `x86-64` QEMU user-mode emulator for `aarch64`.

To do this, add the following line to `/etc/portage/make.conf` on your `x86-64` Gentoo PC:

```bash
QEMU_USER_TARGETS="aarch64"
```

> If you already have a `QEMU_USER_TARGETS` specified, simply add `aarch64` to the existing list instead (separated by a space), if it is not already present.

Then, create the file `/etc/portage/package.use/qemu`, and add to it:
```bash
# build QEMU's user targets as static binaries
app-emulation/qemu static-user
# requirements of qemu (caused by static-user)
dev-libs/glib static-libs
sys-apps/attr static-libs
sys-libs/zlib static-libs
dev-libs/libpcre static-libs
```

That done, emerge QEMU:

```console
root@gentoo-pc ~ # emerge --ask --verbose app-emulation/qemu
```

When complete, an `aarch64` user-mode emulator should be present at `/usr/bin/qemu-aarch64`:

```console
root@gentoo-pc ~ # file /usr/bin/qemu-aarch64
/usr/bin/qemu-aarch64: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, for GNU/Linux 3.2.0, stripped
```

The output you see may of course differ slightly, depending on the current versions of software installed on your PC, but the important thing to note is that this is an `x86-64` binary, and is statically linked (requires no dynamic libraries at run-time to function).

We'll not have the kernel call this QEMU application directly, however. Instead, we'll use a _wrapper_, to allow us to pass additional arguments to it when invoked - in this case, to stipulate the type of CPU to emulate (_viz_.: a [Cortex A53](https://en.wikipedia.org/wiki/ARM_Cortex-A53) for RPi3 B/B+; if you prefer to emulate an RPi4, use `cortex-a72` instead).

To do so, create a file called `qemu-aarch64-wrapper.c`, and put in it:

```C
/*
 * Call QEMU binary with additional "-cpu cortex-a53" argument.
 *
 * Copyright (c) 2018 sakaki <sakaki@deciban.com>
 * License: GPL v3.0+
 *
 * Based on code from the Gentoo Embedded Handbook
 * ("General/Compiling_with_qemu_user_chroot")
 */

#include <string.h>
#include <unistd.h>

int main(int argc, char **argv, char **envp) {
	char *newargv[argc + 3];

	newargv[0] = argv[0];
	newargv[1] = "-cpu";
	newargv[2] = "cortex-a53";

	memcpy(&newargv[3], &argv[1], sizeof(*argv) * (argc -1));
	newargv[argc + 2] = NULL;
	return execve("/usr/local/bin/qemu-aarch64", newargv, envp);
}
```

> Note that this expects the 'real' QEMU to live at `/usr/local/bin/qemu-aarch64`; we will copy it there (within the `chroot` rootfs) [shortly](#oneoff_sysroot_prep).

Compile and link it (stripped):

```console
root@gentoo-pc ~ # gcc -static -O3 -s -o qemu-aarch64-wrapper qemu-aarch64-wrapper.c
root@gentoo-pc ~ # file qemu-aarch64-wrapper
qemu-aarch64-wrapper: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, for GNU/Linux 3.2.0, stripped
```

Again, your output may differ slightly, but the important point is, that this too is an `x86-64` static executable. We'll place it at `/usr/local/bin/qemu-aarch64-wrapper` within the `chroot` rootfs [in a moment](#oneoff_sysroot_prep).

## <a id="ensure_binfmt_misc"></a>Ensuring your PC's Kernel Supports `binfmt_misc`

To check if your current kernel has the necessary `binfmt_misc` support configured already, issue:

```console
root@gentoo-pc ~ # modprobe configs &>/dev/null
root@gentoo-pc ~ # zgrep CONFIG_BINFMT_MISC /proc/config.gz
```

<a id="is_binfmt_misc_modularized"></a>If that returns `CONFIG_BINFMT_MISC=y` (preferred) or `CONFIG_BINFMT_MISC=m`, then you already have the necessary option selected, and should [jump to the next section below](#mounting_sysroot), now.

Otherwise, you'll need to configure the option, rebuild your kernel, and then restart.

If you use my [`buildkernel`](https://wiki.gentoo.org/wiki/Sakaki%27s_EFI_Install_Guide/Configuring_and_Building_the_Kernel) script on your PC, just issue:

```console
root@gentoo-pc ~ # buildkernel --menuconfig
```

Or, if you use `genkernel`, instead issue:

```console
root@gentoo-pc ~ # genkernel <your normal genkernel options> --menuconfig
```

Or, if you prefer to build your kernels manually, ensure that you have a current version of the kernel source tree in `/usr/src/linux`, and then issue:

```console
root@gentoo-pc ~ # cd /usr/src/linux
root@gentoo-pc /usr/src/linux # make distclean
root@gentoo-pc /usr/src/linux # zcat /proc/config.gz > .config
root@gentoo-pc /usr/src/linux # make olddefconfig
root@gentoo-pc /usr/src/linux # make menuconfig
```

Once the configuration tool starts, navigate to the <kbd>Executable file formats / Emulations</kbd> category, enter it, then select the <kbd>Kernel support for MISC binaries</kbd> option (by pressing <kbd>y</kbd>; doing so sets `CONFIG_BINFMT_MISC=y` in the kernel configuration file):

> I have some brief instructions for using the kernel configuration tool, [here](https://wiki.gentoo.org/wiki/Sakaki%27s_EFI_Install_Guide/Setting_up_the_GNOME_3_Desktop#make_menuconfig_intro).

<img src="https://raw.githubusercontent.com/sakaki-/resources/master/raspberrypi/pi3/binfmt_misc.png" alt="Turning on the kernel option BINFMT_MISC" width="600px"/>

> Your output will likely differ, depending on kernel version etc. Note that you can also elect to modularize this option if desired, but I recommend building it in.

With that done, exit the tool by hitting <kbd>Esc</kbd> four times, then press <kbd>y</kbd> when prompted "Do you wish to save your new configuration?".

The tool will then exit, and, if you are using either the `buildkernel` or `genkernel` scripts, the kernel should automatically build and install. However, if working manually, you'll need to kick this off yourself:

```console
root@gentoo-pc /usr/src/linux # make
root@gentoo-pc /usr/src/linux # make modules_install
root@gentoo-pc /usr/src/linux # make install
root@gentoo-pc /usr/src/linux # cd
root@gentoo-pc ~ #
```

> For further notes on building custom kernels, please see the [Gentoo Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Kernel).

Once the new kernel has been built and installed successfully, reboot to start using it.

That done, you are in a position to follow along with the rest of the tutorial, so continue reading [immediately below](#mounting_sysroot).

## <a id="mounting_sysroot"></a>Mounting your [gentoo-on-rpi-64bit](https://github.com/sakaki-/gentoo-on-rpi-64bit) Image's rootfs and bootfs

Next, we need to mount the root and boot filing systems ('rootfs' and 'bootfs') of your RPi4/3's [gentoo-on-rpi-64bit](https://github.com/sakaki-/gentoo-on-rpi-64bit) image on your PC.

If you are currently running the image on your RPi, shut this down and, when ready, disconnect power. Then take the microSD card from the RPi, and insert it into your PC.

> You may need an adaptor to do this, depending on what slots are available on your PC, just as when you wrote the original project image. Users booting their RPi3 from a USB stick, or USB-adapted SSD, should of course just substitute that device for the microSD card in these instructions.

<a id="mounting_sysroot_command"></a>Locate the device path of the image (you can use the `lsblk` tool to help you). Then, create a mountpoint, and mount the image's root partition filing system ('sysroot') on your PC; this lives in the second partition of the image, so issue:

```console
root@gentoo-pc ~ # mkdir -pv /mnt/piroot
root@gentoo-pc ~ # mount -v -t ext4 /dev/XXX2 /mnt/piroot
```

> NB: **substitute** your actual image sysroot path for `/dev/XXX2` in the above command. For example, on your PC, if say the microSD card was registered as `/dev/sdc`, the correct path would be `/dev/sdc2`; if instead it was registered as `/dev/mmcblk0`, the correct path would actually be `/dev/mmcblk0p2`, and so on.

Once mounted, you should be able to look at the files on the image sysroot on your PC:

```console
root@gentoo-pc ~ # ls /mnt/piroot
bin   dev  firmware  lib    lost+found  mnt  proc  run   sys  usr
boot  etc  home      lib64  media       opt  root  sbin  tmp  var
```

> The actual layout you see may vary slightly, of course, depending on which version of the image you have, changes you have made yourself etc.

Next, because some operations will assume you have the boot filing system ('bootfs') mounted at `/boot` within this rootfs, let's also set that up now. Issue:

```console
root@gentoo-pc ~ # mount -v -t vfat /dev/XXX1 /mnt/piroot/boot
```

> NB: **substitute** your actual (image) bootfs path for `/dev/XXX1` in the above command; this will be the same as for your rootfs [above](#mounting_sysroot_command), _but_ with a concluding "1" instead of "2". So, if for example your rootfs is on `/dev/sdc2`, you would use `/dev/sdc1` here; if `/dev/sdb2`, use `/dev/sdb1`; if `/dev/mmcblk0p2`, use `/dev/mmcblk0p1`, and so on.

### <a id="create_new_tmpdir"></a>Specify a Build Workspace on your Host PC (Optional)

Then, _if_ your mounted rootfs is on a slow device like a microSD card, it makes sense to leverage the host PC's storage for Portage's `$TMPDIR` in the `chroot` (by default, `(/mnt/piroot)/var/tmp/portage`), since this is where all the build action will happen, so we want it as fast as possible (if your RPi's image rootfs is on e.g. a fast SSD instead, you can safely [skip this step](#oneoff_sysroot_prep)).

Now, while it _is_ possible to simply bind-mount your host PC's `/var/tmp/portage` directory over `/mnt/piroot/var/tmp/portage` to achieve this goal, that can cause collisions to occur, should you try to simultaneously `emerge` the same package on the host and `chroot`. As such, it is better to create a dedicated work directory on the host PC, and mount that.

Here, you have two options, choose whichever better suits your situation:

Option 1: if your host PC has only modest amounts of RAM available, create the working directory on disk at an appropriate location, and then bind-mount this. So, for example, issue:
```console
root@gentoo-pc ~ # [[ -d /var/tmp/pi-portage ]] || (mkdir /var/tmp/pi-portage; chown portage:portage /var/tmp/pi-portage; chmod 775 /var/tmp/pi-portage)
root@gentoo-pc ~ # mount -v --rbind /var/tmp/pi-portage /mnt/piroot/var/tmp/portage
```

Option 2: if your PC has copious RAM available (> 64GiB, say), it makes sense to create the working directory as a `tmpfs` in memory. So, for example, following [this guide](https://wiki.gentoo.org/wiki/Portage_TMPDIR_on_tmpfs) you could issue:
```console
root@gentoo-pc ~ # mount -v -t tmpfs -o size=16G,mode=775,uid=portage,gid=portage,nr_inodes=0 tmpfs /mnt/piroot/var/tmp/portage
```

## <a id="oneoff_sysroot_prep"></a>Preparing the Mounted rootfs (One-Off)

Now we have the image rootfs mounted, we can prepare it for use in a `binfmt_misc` `chroot`, by copying in the static QEMU, and wrapper, that we prepared [earlier](#prep_static_qemu). Issue:

```console
root@gentoo-pc ~ # cp -av /usr/bin/qemu-aarch64 /mnt/piroot/usr/local/bin/qemu-aarch64
root@gentoo-pc ~ # cp -av qemu-aarch64-wrapper /mnt/piroot/usr/local/bin/qemu-aarch64-wrapper
```

> Of course, if you [chose](#downloadable_qemu) to download my prebuilt copy of these binaries instead, modify the above source paths as appropriate.

This preparation step need only be done once (for any given target image rootfs).

> Note that it is fine to leave these binaries present, even when the image is booted 'natively' on an RPi3 (they won't be runnable in such a situation, but will do no harm).

## <a id="register_handler"></a>Adding a `binfmt_misc` Matching Rule (One-Off)

Next, we need to define a `binfmt_misc` matching rule, which will instruct the PC's kernel to vector to our `(/mnt/piroot)/usr/local/bin/qemu-aarch64-wrapper` handler (and so on to `(/mnt/piroot)/usr/local/bin/qemu-aarch64 -cpu cortex-a53`) whenever an attempt is made to execute an `aarch64` ELF binary.

To do so, create the file `/etc/binfmt.d/qemu-aarch64`, and put in it:

```
# emulate aarch64 ELF binaries using a static QEMU, with -cpu cortex-a53
:aarch64:M::\x7fELF\x02\x01\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\xb7:\xff\xff\xff\xff\xff\xff\xff\xfc\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff:/usr/local/bin/qemu-aarch64-wrapper:
```

This may look complicated, but the details are actually [straightforward](https://www.kernel.org/doc/Documentation/admin-guide/binfmt-misc.rst). The fields in the file are colon separated. The first field just specifies a name for the rule, in this case 'aarch64' (creating a corresponding entry at `/proc/sys/fs/binfmt_misc/aarch64`), and the second, 'M', indicates that we are matching on some 'magic' (i.e., identifier) bytes at the start of the file. The third field is blank, implying a zero offset to said magic, and the next field contains the pattern to match. Then comes a mask, which is ANDed with the candidate file header bytes before matching, then the full path to the handler to invoke in case of a match, and lastly some flags (here, empty).

> Note that the eighth byte of the mask field has been set to `0xfc`, to allow running of `gcc` etc. (which has `OSABI_GNU`, not `OSABI_SYSV`, specified in its [ELF header](https://www.intezer.com/executable-linkable-format-101-part1-sections-segments/); see e.g. [Debian bug #799120](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=799120)).

You can verify for yourself that this will work. Dump the start of the `/bin/ls` binary on your PC:
```console
root@gentoo-pc ~ # file /bin/ls
/bin/ls: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, stripped
root@gentoo-pc ~ # hexdump --canonical /bin/ls | head -n 2
00000000  7f 45 4c 46 02 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
00000010  03 00 3e 00 01 00 00 00  80 54 00 00 00 00 00 00  |..>......T......|
```

And do the same for the `/mnt/piroot/bin/ls` binary, on the mounted rootfs:

```console
root@gentoo-pc ~ # file /mnt/piroot/bin/ls
/mnt/piroot/bin/ls: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, stripped
root@gentoo-pc ~ # hexdump --canonical /mnt/piroot/bin/ls | head -n 2
00000000  7f 45 4c 46 02 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
00000010  03 00 b7 00 01 00 00 00  1c 5d 00 00 00 00 00 00  |.........]......|
```

As you can see, the first 19 bytes of the `x86-64` `ls` binary are
`7f454c4602010100000000000000000003003e`, which when masked with
`fffffffffffffffcfffffffffffffffffeffff` is `7f454c4602010100000000000000000002003e`. This does _not_ match the target `7f454c460201010000000000000000000200b7` ("ELF" = `454c46`) magic. By contrast, the first 19 bytes of the `aarch64` `ls` binary are `7f454c460201010000000000000000000300b7`, which when masked is `7f454c460201010000000000000000000200b7`. This _does_ match.
 
> Note that this rule will cause _all_ attempted execution of `aarch64` binaries on your PC to vector to the `qemu-aarch64-wrapper` handler; if you are emulating multiple different `aarch64` processors, this may not be what you want. For most users however, a direct vector like this is the most straightforward approach. Note also that although the RPi3 and RPi4 use different processors, they are both ARMv8a architecture systems.

Save the `/etc/binfmt.d/qemu-aarch64` file, and then restart the `binfmt` service to pick it up. This service should already be installed (and activated) on your PC, whether you are running `OpenRC` or `systemd`.

`OpenRC` users should issue:

```console
root@gentoo-pc ~ # rc-service binfmt restart
```

Whereas, `systemd` users should issue:

```console
root@gentoo-pc ~ # systemctl restart systemd-binfmt
```

Again, this only needs to be done once. The changes you have made will persist (on your PC) even if you reboot.

Next, check that the service has restarted correctly.

`OpenRC` users should issue:

```console
root@gentoo-pc ~ # rc-service binfmt status
```

Whereas, `systemd` users should issue:

```console
root@gentoo-pc ~ # systemctl status systemd-binfmt
```

to perform this check.

> NB, if your kernel has `binfmt_misc` _modularized_ (`CONFIG_BINFMT_MISC=m`; see [earlier](#is_binfmt_misc_modularized)), rather than built in, you may need to manually `modprobe` it here (and add it to your on-boot autoloaded module set). Most modern systems _will_ autoload the module, however, and in any event, if you have it built in instead (`CONFIG_BINFMT_MISC=y`, recommended) the problem will not arise.

If that was OK, you should now be able to see (on either `OpenRC` or `systemd`) that your handler has been registered:

```console
root@gentoo-pc ~ # cat /proc/sys/fs/binfmt_misc/aarch64 
enabled
interpreter /usr/local/bin/qemu-aarch64-wrapper
flags: 
offset 0
magic 7f454c460201010000000000000000000200b7
mask fffffffffffffffcfffffffffffffffffeffff
```

> Remember, the above path `/usr/local/bin/qemu-aarch64-wrapper`, _will_ resolve once we `chroot` into the mounted rootfs.

We are now ready to prepare, and then enter, the `chroot` itself!

## <a id="enter_chroot"></a>Setting Up and Entering the rootfs `chroot`

Our first `chroot` preparation task is to ensure that the host system's special filesystems (_viz._: `/dev`, `/proc`, and `/sys`) are available inside it. To do so, we'll bind-mount them (for more details, please see [here](https://wiki.gentoo.org/wiki/Chroot) and [here](https://unix.stackexchange.com/questions/117414/confusion-about-mount-options)):

```console
root@gentoo-pc ~ # mount -v --rbind /dev /mnt/piroot/dev
root@gentoo-pc ~ # mount -v --make-rslave /mnt/piroot/dev
root@gentoo-pc ~ # mount -v -t proc /proc /mnt/piroot/proc
root@gentoo-pc ~ # mount -v --rbind /sys /mnt/piroot/sys
root@gentoo-pc ~ # mount -v --make-rslave /mnt/piroot/sys
```

> We don't bind-mount `/tmp` here, since our primary goal is to set up a build system, not one in which we can e.g. run `aarch64` X applications on the host machine's X server. You can of course add this if required - be sure to copy in an appropriate `.Xauthority` file if you do (see e.g. [these notes](https://github.com/sakaki-/wikitest/wiki/Running-32-bit-Software-on-your-64-bit-Gentoo-System#copy_xauthority)).

Next, to ensure DNS works as expected, we'll copy the 'host' system's [`/etc/resolv.conf` file](https://wiki.archlinux.org/index.php/resolv.conf) into the 'donor' (retaining the original so it can be restored later):

```console
root@gentoo-pc ~ # mv -v /mnt/piroot/etc/resolv.conf{,.orig}
root@gentoo-pc ~ # cp -v -L /etc/resolv.conf /mnt/piroot/etc/
```

Next, check that `/dev/shm` on your host PC is an actual `tmpfs` mount, and not a symlink (if the latter, it will become invalid after the `chroot`):

```console
root@gentoo-pc ~ # test -L /dev/shm && echo "FIXME" || echo "OK"
```

If the above test returned "OK", your system is already fine, so [skip ahead to the next step](#dev_shm_fixed) now.

However, if it returned "FIXME", then issue the following to make `dev/shm/` a proper `tmpfs` mount:

```console
root@gentoo-pc ~ # rm -v /dev/shm && mkdir -v /dev/shm
root@gentoo-pc ~ # mount -v -t tmpfs -o nosuid,nodev,noexec shm /dev/shm
root@gentoo-pc ~ # chmod -v 1777 /dev/shm
```

<a id="dev_shm_fixed"></a>Now we are ready to enter the `chroot`! Issue:

```console
root@gentoo-pc ~ # chroot /mnt/piroot /bin/bash --login
root@gentoo-pc / # 
```

We're in, but the console prompt is a bit confusing! As everything we do (at this prompt) is running inside a `chroot`-ed `aarch64` system, we should modify it for clarity. Issue:

```console
root@gentoo-pc / # export PS1="${PS1//\\h/pi64-chroot}"
root@pi64-chroot / # cd /root
root@pi64-chroot ~ #
```

<a id="extra_chroot_prompt"></a>Now the `chroot` is set up, you can easily open one or more additional shell prompts 'inside' it. To do so (at your option), just start up another root terminal window on your PC, and therein issue:

```console
root@gentoo-pc ~ # chroot /mnt/piroot /bin/bash --login
root@gentoo-pc / # export PS1="${PS1//\\h/pi64-chroot}"
root@pi64-chroot / # cd /root
root@pi64-chroot ~ #
```

There is no need to repeat any of the `mount` steps etc. when doing this

> _Within_ the `chroot` terminal(s), the path `/mnt/piroot` on the 'host' will appear as the "true" root, `/` (hence the name of the command, **ch**ange **root**), and paths on the host such as '/bin' (that haven't been bind-mounted) will be inaccessible (i.e., `/bin` inside the chroot will refer to the path `/mnt/piroot/bin` outside). For avoidance of doubt, if you open another terminal on your PC's desktop of course, that will be (initially at least) _outside_ of the `chroot`, with a 'normal' view of the filesystem.

Have a look around your `chroot` 'jail':

```console
root@pi64-chroot ~ #  ls /
bin   dev  firmware  lib    lost+found  mnt  proc  run   sys  usr
boot  etc  home      lib64  media       opt  root  sbin  tmp  var
```

That was an `aarch64` `ls` you just ran (courtesy of QEMU and the `binfmt_misc` machinery), but the kernel is still that of your PC (as this is a user-mode emulation only; note however that the 'machine' component output from `uname --all` now shows as `aarch64`):

```console
root@pi64-chroot ~ #  file $(which ls)
/bin/ls: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, stripped
root@pi64-chroot ~ #  uname --all
Linux gentoo-pc 4.16.3-gentoo #4 SMP Sun Apr 22 13:54:47 BST 2018 aarch64 GNU/Linux
```

Your output will of course differ somewhat (different kernel version etc.), but the take-home point is: **you just ran an `aarch64` program on your `x86-64` PC system**.

> Indeed, this has been happening behind the scenes from the moment you launched `/bin/bash` in the `chroot` ^-^.

Nevertheless, you can do much more than that! As we are `chroot`-ed inside a full Gentoo system (in this terminal window), we can leverage your PC's (hopefully!) larger memory and parallel processing capability, allowing us to `emerge` packages, such as `dev-lang/rust`, whose build requirements (swap etc.) are prohibitive when running 'natively' on an RPi3 (or even RPi4, for packages such as Chromium).

> Another advantage is potentially faster media access speeds, particularly if your PC has USB 3 access to your image's rootfs (microSD card, USB stick or SSD).

So let's try that out next!

## <a id="working_in_chroot"></a>Working Within the `binfmt_misc` `chroot` Environment

You can perform (almost) any standard [`emerge`](https://dev.gentoo.org/~zmedico/portage/doc/man/emerge.1.html) or [`ebuild`](https://dev.gentoo.org/~zmedico/portage/doc/man/ebuild.1.html) operation within the `chroot` (some exceptions are described in a [later section](#no_silver_bullet)).

> Note: if using modern versions of Portage, you may need to turn **off** `pid-sandbox` in `FEATURES` to allow `emerge` to work correctly in a `chroot` environment. See e.g. [this thread](https://forums.gentoo.org/viewtopic-p-8302518.html#8302518) for further details.

For example, suppose we wanted to build the package `dev-lang/rust-1.25.0` (and any dependencies), using all available (PC) threads where possible, and inhibiting the specified `MAKEOPTS` value from being subsequently 'clamped' too low during the build by protective `package.bashrc` entries in the [custom profile](https://github.com/sakaki-/rpi3-overlay/tree/master/profiles/targets/rpi3/package.bashrc).

To do so, issue (e.g.):
```console
root@pi64-chroot ~ # export MAKEOPTS="-j$(($(nproc)+1)) -l$(nproc)"
root@pi64-chroot ~ # export SUPPRESS_BASHRC_MAKEOPTS=1
root@pi64-chroot ~ # emerge --ask --verbose ~dev-lang/rust-1.25.0
```

> This will attempt to build the most recent revision of `rust-1.25.0`, together with any dependencies (such as e.g. `dev-util/cargo`). For further background on the Portage package management system, please see my notes [here](https://wiki.gentoo.org/wiki/Sakaki%27s_EFI_Install_Guide/Installing_the_Gentoo_Stage_3_Files#Gentoo.2C_Portage.2C_Ebuilds_and_emerge_.28Background_Reading.29). 

Confirm when prompted, and off it goes! Here's a screenshot of just such a (highly parallel) `binfmt_misc` `chroot` build of an `aarch64` `rust-1.25.0` in action, on the author's PC workstation:

<img src="https://raw.githubusercontent.com/sakaki-/resources/master/raspberrypi/pi3/binfmt_misc_chroot.png" alt="Highly parallel build of dev-lang/rust-1.25.0 using a binfmt_misc QEMU user-mode chroot on a PC" width="960px"/>

While the process is running, you can monitor the spawned tasks using a tool such as `htop` (which allows you to e.g. easily apply a command filter, such as "qemu-aarch64", by pressing <kbd>F4</kbd>), as shown above.

### <a id="restarting_build"></a> Restarting a Failed `emerge`

For most packages, an `emerge` like this will run successfully to completion (if that applies to you, then just [skip ahead to the next section](#binpkg_export), now).

However, sometimes you will encounter errors (or lock-ups) due to parallelism, and these can be dealt with successfully simply by killing the `emerge` if necessary (using <kbd>Ctrl</kbd>-<kbd>c</kbd>), and then restarting.

Note, however, that after you have stopped the `emerge` (or it has failed out by itself), but _prior_ to restarting it, you should first clean up any null object files and lock 'dotfiles', which may have been left from the previous run. To do this for our example package (`dev-lang/rust-1.25.0`), you would issue:

```console
root@pi64-chroot ~ # find /var/tmp/portage/dev-lang/rust-1.25.0 -empty -name '*.o' -delete
root@pi64-chroot ~ # find /var/tmp/portage/dev-lang/rust-1.25.0 -name '.*lock*' -delete
```

Then, restart the build. You need to use the lower-level `ebuild` command (rather than `emerge`) to do this: it should try to pick up where it left off. Suppose, for example, that all dependencies of `rust-1.25.0` had built successfully, but that the `rust` build itself had frozen. Then, after stopping it and performing the clean-up as just described, you could restart the build manually by issuing:

```console
root@pi64-chroot ~ # ebuild /usr/portage/dev-lang/rust/rust-1.25.0.ebuild merge
```

> NB do **not** use the `clean` directive to `ebuild` here: otherwise the whole process will start from the beginning, and all build progress will be lost.

Hopefully your build will now run to completion correctly.

## <a id="binpkg_export"></a>Installing the Resulting Binary Package on Other Hosts

Congratulations, you should now have the target `aarch64` package (in the case of this example, `dev-lang/rust-1.25.0`) installed on the image rootfs!

Since our example app is non-graphical, you can even try it out immediately, in the `chroot`; issue:

```console
root@pi64-chroot ~ # rustc --version
rustc 1.25.0-dev
```

Furthermore, because the [gentoo-on-rpi-64bit](https://github.com/sakaki-/gentoo-on-rpi-64bit) image defaults to having the `buildpkg` [FEATURES](https://wiki.gentoo.org/wiki/FEATURES) directive set, a binary package will _also_ automatically have been created in `$PKGDIR` (which is `/usr/portage/packages`, unless you have customized it), as a by-product of the `emerge`, and through this you can efficiently install your new package on other RPi3 units (running the same OS).

In the case of our example, the created binary package is `/usr/portage/packages/dev-lang/rust-1.25.0.tbz2`. If you copy this to the same location on another [gentoo-on-rpi-64bit](https://github.com/sakaki-/gentoo-on-rpi-64bit) RPi, and then on that machine run:

```console
pi64 ~ # emaint binhost --fix
```

to pick it up, you can then simply issue (e.g.):

```console
pi64 ~ # emerge --ask --verbose --usepkg ~dev-lang/rust-1.25.0
```

And you should see (unless you have e.g. different USE flags set for this package on the two images) that Portage will offer to install the binary package, which is _much_ faster than building locally.

There are of course many more sophisticated ways of dealing with binary packages in Gentoo: please see [this article](https://wiki.gentoo.org/wiki/Binary_package_guide) for further details.

## <a id="no_silver_bullet"></a>Issues Encountered when using the QEMU `chroot`

Although the vast majority of packages will build successfully when using a user-mode QEMU `binfmt_misc` `chroot` as described here, not all will.

If your package [build involves `javac`](https://bugs.linaro.org/show_bug.cgi?id=3259) (e.g., you are trying to `emerge` `dev-java/icedtea`) or invokes some of the more exotic syscalls (e.g. `dev-lang/go`), then the build may fail in the `chroot`. You simply need to try it again with the image booted natively on an RPi4 / RPi3 (or under a full system-mode QEMU emulation).

Note that you may also see a number of QEMU errors emitted during regular builds, of the form "qemu: Unsupported syscall: nnn". This occurs because QEMU has to map the `aarch64` Linux kernel call numbers (and arguments) into a form comprehensible by your PC's `x86-64` kernel - and the mapping code, while pretty good, is not complete. You can see a lookup table for these system calls [here](https://fedora.juszkiewicz.com.pl/syscalls.html). The two most common unsupported syscalls encountered when emerging are:
* **277**: [`seccomp`](http://www.man7.org/linux/man-pages/man2/seccomp.2.html): this is [called by the `scanelf` program](https://forums.gentoo.org/viewtopic-p-8005536.html#8005536) during Portage QA checks (and a few other places). It may safely be ignored, as `scanelf` still produces valid output even when `seccomp` is unavailable. To suppress the message, you can re-emerge `app-misc/pax-utils` (which supplies `scanelf`) with the `-seccomp` USE flag (thanks to [deagol](https://forums.gentoo.org/viewtopic-p-8005536.html#8005536) for this tip).
* **285**: [`copy_file_range`](http://www.man7.org/linux/man-pages/man2/copy_file_range.2.html): this call is emulated by modern `glibc` where not available, and as it only [became available with Linux 4.5](http://www.man7.org/linux/man-pages/man2/copy_file_range.2.html#VERSIONS), programs should have alternative mechanisms in place anyway if invoking it fails. Therefore, this error may also generally safely be ignored.

> Some of these issues may have been resolved with the 3.0.0 release of `app-emulation/qemu` - to be checked.

## <a id="exiting_chroot"></a>Exiting the `chroot`, and Cleaning Up

When you're finished working with the chroot (and have no builds running therein), you can exit from it, remembering to restore the original `/etc/resolv.conf`:

```console
root@pi64-chroot ~ # rm /etc/resolv.conf
root@pi64-chroot ~ # mv -v /etc/resolv.conf{.orig,}
root@pi64-chroot ~ # exit
root@gentoo-pc ~ # 
```

You're now back natively in the 'outer' system within this terminal.

If you elected to enter the `chroot` from one or more additional shell prompts [earlier](#extra_chroot_prompt), be sure to `exit` from each of these also, before continuing.

Then, dismount the special mounts we set up. First, if you chose to set up working space on the host [earlier](#create_new_tmpdir), dismount that:

```console
root@gentoo-pc ~ # umount -v /mnt/piroot/var/tmp/portage
```

Then (all users) dismount the remaining mounts:

```console
root@gentoo-pc ~ # umount -lv /mnt/piroot/{proc,sys,dev,boot,}
root@gentoo-pc ~ # sync
```

> That's ell-vee, the '-l' being the short-form for `--lazy`, without which you have to follow a very strict order to get dismounting to work correctly.

Once this completes, you can safely remove your gentoo-on-rpi-64bit microSD card (or other media) into your (powered off) RPi3 / RPi4, and reboot it. Your newly built package(s) should now be useable!

To re-enter the `chroot` again with the same image, simply follow the process from "Mounting your [gentoo-on-rpi-64bit](https://github.com/sakaki-/gentoo-on-rpi-64bit) Image's rootfs and bootfs" [above](#mounting_sysroot), but _omit_ the sections marked "(One-Off)" (_viz_.: "[Preparing the Mounted rootfs (One-Off)](#oneoff_sysroot_prep)" and "[Adding a `binfmt_misc` Matching Rule (One-Off)](#register_handler)").

Have fun ^-^

## <a id="references"></a>References / Acknowledgements

You may also find the following Gentoo Wiki articles useful (I did!):

* [Embedded Handbook: Compiling with QEMU User chroot](https://wiki.gentoo.org/wiki/Embedded_Handbook/General/Compiling_with_qemu_user_chroot)
* [Crossdev qemu-static-user-chroot](https://wiki.gentoo.org/wiki/Crossdev_qemu-static-user-chroot)
* [NeddySeagoon: Pi3 Build Root: Static QEMU](https://wiki.gentoo.org/wiki/User:NeddySeagoon/Pi3_Build_Root#Static_QEMU)
