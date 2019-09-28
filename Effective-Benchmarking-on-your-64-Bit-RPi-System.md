Run benchmarks on your RPi 4 (or RPi 3) at full speed!

## Introduction

If you would like to run **benchmarks** on your [gentoo-on-rpi-64bit](https://github.com/sakaki-/gentoo-on-rpi-64bit) system, I recommend doing so **from the command line, with no GUI running**, where possible. That's because there is a small, but non-zero, CPU-load incurred in maintaining and rendering the supplied Xfce4 desktop, which can negatively impact recorded benchmark results.

> NB: if you are running a test that _requires_ a desktop, such as a GL benchmark, the below will obviously not apply. However, in such a case, please see [these later notes](#graphical_benchmarks) instead.

## Temporarily Disabling the Desktop, and Periodic Tasks

Fortunately, it's easy to *temporarily* turn off the GUI (and other periodic maintenance tasks), whilst your benchmark is running. To do so, first ensure your benchmark is compiled and ready to run. Then, open a console, and issue:

```console
demouser@pi64 ~ $ sudo rc-update del xdm default
demouser@pi64 ~ $ sudo rc-update del cronie default
```

> Note that the above only prevents the services from _starting_ at boot time, it does _not_ uninstall (or immediately stop) them. `xdm` is the service responsible for launching the graphical desktop, and `cronie` is responsible for running periodically scheduled services, such as system updating via `genup`. We don't want either running during benchmarking.

Then, reboot. Your system will start back up to a textual prompt.

> Any Bluetooth keyboard you have [paired](https://github.com/sakaki-/gentoo-on-rpi3-64bit#add_bt_device) (and trusted) should still be usable at the textual prompt, after a restart (and obviously, a wired or 'USB-dongled' wireless keyboard will also be usable). However, since the graphical `NetworkManager` control applet won't be running, WiFi will not be operational (it _can_ be brought up in a headless context, but that is beyond the scope of this short note). If you have an Ethernet cable connected, that should work however, so you can e.g. `ssh` in via that route, if you don't want to attach a monitor.

Login, and run your benchmark.

> Remember, by default on the image, the password for the `demouser` account is `raspberrypi64`, and for `root`, also `raspberrypi64`.

Once you are done benchmarking, resume the regular task scheduler and graphical desktop. Still running from the textual console, issue:

```console
demouser@pi64 ~ $ sudo rc-update add cronie default
demouser@pi64 ~ $ sudo rc-update add xdm default
demouser@pi64 ~ $ sudo rc-service cronie start
demouser@pi64 ~ $ sudo rc-service xdm start
```

The GUI should start up immediately (and will also start up automatically on the next boot).

## <a id="graphical_benchmarks"></a>Running Graphical Benchmarks

If your benchmark _requires_ a graphical desktop to run (for example, a GL test), obviously the above approach will not work. _However_, in such a case, please make sure that _compositing_ is turned off for the
duration of the test (as this is a provides a significant GL loading during normal use).

You can turn compositing _off_ via a settings dialog, which you access via <kbd>Applications</kbd>&rarr;<kbd>Settings</kbd>&rarr;<kbd>Window Manager Tweaks</kbd>, <kbd>Compositor</kbd>.

Once you have run the benchmark, you can of course turn compositing back on again (via the same dialog).

