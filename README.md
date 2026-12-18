# mactolife broadcom-wl-fixes

Fixes for the Broadcom `wl` WiFi driver on Intel Macs running Debian or
Ubuntu with NetworkManager.

The fixes are six patches to the distribution's own driver package,
`broadcom-sta-dkms`. The package is rebuilt with the patches using the
distribution's own tools, and installed with the version `…+mactolife1` so it
can be told apart from the distribution's. Uninstalling puts the
distribution's driver back.

The story of how the faults were found, with diagrams and test results, is told in [Giving Intel Macs a second life: fixing Broadcom WiFi on Debian](https://medium.com/@RaineStormSoftworks/giving-intel-macs-a-second-life-fixing-broadcom-wifi-on-debian-5defab33e25f) on Medium.

## The problems and the fixes

| Fix | Problem | What the fix does |
| --- | --- | --- |
| wlfix1 | After the link drops, or after a disconnect, the driver goes on joining and roaming by itself, out of step with NetworkManager. | Tells the driver to disassociate after link down and on disconnect. |
| wlfix2 | When an access point refuses a connection, the failure is not reported, so wpa_supplicant waits out its own timeout. A failure can also be reported against the previous access point. | Reports every failed join, against the access point that was asked for. |
| wlfix3 | After a roam, the driver cannot find the new access point on current kernels, and reports the previous association's details. | Finds the access point after a roam and reports the new association's details. |
| wlfix4 | The chip can stop sending and receiving altogether. WiFi then stays down until the driver is reloaded or the computer is restarted. | Detects a chip that has stopped, and resets it, at most once a minute. Setting the module parameter `wl_deaf_recover=0` detects and logs only. |
| wlfix5 | When the driver roams by itself, wpa_supplicant can be told of the roam after the new access point's handshake, and disconnects 10 seconds later. | Reports the roam at link up, before the handshake. |
| wlfix6 | Reading the transmit power as an ordinary user (for example `iw dev`) logs two errors. | Refuses quietly; the transmit power is left out of the reply. |

## Will it help my Mac?

Most Intel Macs from about 2008 to 2014 have a Broadcom WiFi chip that uses
the `wl` driver: the BCM4321, BCM4322, BCM43224, BCM4331 or BCM4360. From 2015
Apple began moving to the BCM43602, which uses a different driver; these fixes
do not apply to it. Some earlier Macs used Atheros chips instead. To be sure,
run the [status](STATUS.md) script: it reads the chip and gives a verdict.

## Getting the files

Download release v1.2 and unpack it in your home folder:

```
cd ~
wget -O broadcom-wl-fixes-1.2.tar.gz https://github.com/stormnz/broadcom-wl-fixes/archive/refs/tags/v1.2.tar.gz
tar -xzf broadcom-wl-fixes-1.2.tar.gz
cd broadcom-wl-fixes-1.2
```

Then check the computer:

```
bash mactolife-broadcom-wl-fixes-status
```

Run the scripts from this folder: the install and upgrade use the patches in
its `patches` folder. With git, `git clone --branch v1.2
https://github.com/stormnz/broadcom-wl-fixes.git` gives the same files, in a
folder named `broadcom-wl-fixes`.

Once the install has finished, the release folder (`~/broadcom-wl-fixes-1.2`,
which holds the build folder) and the downloaded file
(`broadcom-wl-fixes-1.2.tar.gz`) can be left, or removed. To upgrade or
uninstall later, download a release again and run its script.

## Tested

| Chips | Systems |
| --- | --- |
| BCM4322, BCM43224, BCM4331, BCM4360 | Debian 12, Debian 13, Debian testing, Ubuntu 26.04 LTS |

All the tested systems use NetworkManager. Details are in the
[overview](OVERVIEW.md#tested-systems).

## Documents and scripts

Start with the [overview](OVERVIEW.md). Each script follows its document,
shows each command, and asks before each change.

| Document | Script | What it covers |
| --- | --- | --- |
| [Status](STATUS.md) | `mactolife-broadcom-wl-fixes-status` | Checking a computer, without changing anything |
| [Install](INSTALL.md) | `mactolife-broadcom-wl-fixes-install` | Rebuilding the driver with the patches and installing it |
| [Upgrade](UPGRADE.md) | `mactolife-broadcom-wl-fixes-upgrade` | Rebuilding after a newer driver source or patch set |
| [Uninstall](UNINSTALL.md) | `mactolife-broadcom-wl-fixes-uninstall` | Removing the patched driver and everything else of ours |

## Licence

The patches, scripts and documents are released under the [MIT licence](LICENSE),
the same licence as Debian's packaging of the driver. The Broadcom driver
itself remains under Broadcom's licence.
