# mactolife broadcom-wl-fixes: status

[← Overview](OVERVIEW.md)

The script `mactolife-broadcom-wl-fixes-status`
runs the same checks and prints the same lines; this document shows how to make
each check by hand. Do not use `sudo` for any of these commands.

## Computer

| Line | Command | Meaning |
| --- | --- | --- |
| Hardware | `cat /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name` | The maker and model the firmware reports, e.g. `Apple Inc.` `iMac14,2` |
| Architecture | `uname -m` | e.g. `x86_64` |
| Secure Boot | `od -An -tu1 -j4 -N1 /sys/firmware/efi/efivars/SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c` | `1`: active; `0`: disabled; `No such file or directory`: not supported |

If Secure Boot is active, see the Secure Boot note in [Install](INSTALL.md).

## Distribution

| Line | Command | Meaning |
| --- | --- | --- |
| Release | `. /etc/os-release; echo "$PRETTY_NAME"` | The distribution and release |
| Source | `apt-cache showsrc broadcom-sta \| grep '^Version:'` | The newest driver source the distribution offers (needs the source line from install step 1). If the mactolife driver is installed and this is newer than the version it was built from, the driver needs rebuilding: see [upgrade](UPGRADE.md) |
| Original | `sed -n 2p /var/lib/mactolife-broadcom-wl-fixes/before.txt` | The driver package that was installed before the mactolife install, or `no packages found` if there was none |
| Kernel | `uname -r` | The running kernel. If the mactolife driver is installed, it should be one of the kernels it was built for (below) |

## Networking

```
systemctl is-active NetworkManager
/usr/sbin/NetworkManager --print-config | grep '^connection.auth-retries='
```

| Line | Meaning |
| --- | --- |
| NetworkManager | `running`, or `disabled` if NetworkManager is not running |
| Retries | The `connection.auth-retries` value in effect: `0` with the optional setting from install step 6; blank if not set (NetworkManager's default is 3); `N/A` if NetworkManager is not running |

## mactolife

Only when the mactolife driver is installed.

```
dpkg-query -W -f='${Package} ${Version} ${db:Status-Abbrev}\n' broadcom-sta-dkms
apt-mark showhold
/usr/sbin/dkms status
cat /var/lib/mactolife-broadcom-wl-fixes/packages.txt
```

| Line | Meaning |
| --- | --- |
| Version | The installed driver, e.g. `broadcom-sta-dkms 6.30.223.271-26+mactolife2` |
| Patch set | The installed driver's patch set (the number after `+mactolife`), and in brackets the patch set of the release the script came with |
| Held | `yes` if `dpkg-query` shows `hi` and `apt-mark showhold` lists `broadcom-sta-dkms` (dpkg holds it, and apt sees the hold) |
| Kernel | The kernels dkms has built the driver for |
| Added packages | The number of packages the install added; the command in brackets lists them |

New mactolife patch sets are published at
https://github.com/stormnz/broadcom-wl-fixes/releases. Check the patch number
or download the latest release and run its status script.

## WiFi device

One section for each WiFi device: each PCI network controller, and any other
device that has a WiFi interface (a USB adapter, say).

```
lspci -nnk -d 14e4:
ls -l /sys/bus/ssb/devices/*/driver /sys/bus/bcma/devices/*/driver
ls /sys/module/wl/parameters
cat /sys/module/wl/parameters/wl_deaf_recover
dpkg --verify broadcom-sta-dkms
for n in /sys/class/net/*; do [ -e "$n/wireless" ] || [ -e "$n/phy80211" ] || continue; echo "$(basename "$n"): $(readlink -f "$n/device")"; done
nmcli -t -f DEVICE,TYPE,STATE device
```

| Line | Meaning |
| --- | --- |
| Chip | The chip, from the table below; for a device that is not Broadcom, its vendor and device numbers, e.g. `8086:24fd` |
| Driver | The WiFi driver attached to the device, e.g. `wl`, `b43`, `brcmsmac`; `none` if no driver is attached. With `b43`, `b43legacy` or `brcmsmac`, `lspci` shows a bridge driver (`b43-pci-bridge` or `bcma-pci-bridge`) as the kernel driver in use, and the WiFi driver is the one attached to the chip's core, shown by the first `ls` command. `wl (with unknown patches)` means the `wl` driver has been patched, but the mactolife package is not installed, so the script cannot tell what the patches are. The script reports this if the running `wl` driver has the `wl_deaf_recover` setting, or if `dpkg --verify broadcom-sta-dkms` shows that files in `/usr/src` have been changed. |
| wl_deaf_recover | Shown only when the driver is `wl`. The patched driver's chip recovery setting (fix 4): `1` detects a chip that has stopped and resets it; `0` detects and logs only. Blank if the running driver does not have the setting, e.g. the patched driver is not loaded yet |
| Interface | The device's WiFi interfaces, e.g. `wlp3s0`; `none` if the driver has not created one, e.g. because its firmware is missing |
| NetworkManager | For one interface: `managed`, or `unmanaged` if `nmcli` shows it as unmanaged; for more than one, the same for each, e.g. `wlp3s0: managed, p2p0: unmanaged`; `disabled` if NetworkManager is not running; `N/A` if there is no interface |

Each Broadcom device also gets a Verdict and Reason (below); other devices get none.

`14e4` is Broadcom's PCI vendor number. Look for a `Network controller`; the
device number after `14e4:` identifies the chip:

| Device | Chip | Device | Chip |
| --- | --- | --- | --- |
| 4311, 4312 | BCM4311 | 4353 | BCM43224 |
| 4315 | BCM4312 | 4357 | BCM43225 |
| 4727 | BCM4313 | 4358 | BCM43227 |
| 4328, 4329, 432a | BCM4321 | 4359 | BCM43228 |
| 432b, 432c, 432d | BCM4322 | 4365 | BCM43142 |
| 4331 | BCM4331 | 43a0 | BCM4360 |
| 43b1 | BCM4352 | | |

The fixes have been tested on the BCM4331, BCM4360, BCM4322 and BCM43224.

| Verdict | Reason | When |
| --- | --- | --- |
| Upgrade available | Patch set N installed; this release has patch set M | The installed patch set is older than this release's |
| Rebuild needed | Updated driver source | The installed patch set is this release's, and the distribution offers a newer driver source than the one it was built from |
| Already installed | mactolife patch set N installed | The installed patch set is this release's, and the driver source is current |
| Already installed | Patch set N installed; this release has patch set M | The installed patch set is newer than this release's |
| Not a candidate | No Broadcom WiFi device | No Broadcom network controller |
| Not a candidate | Chip not supported by Broadcom wl | The chip is not in the table above |
| Potential candidate | Distribution not supported | Not Debian or Ubuntu, or not based on them |
| Potential candidate | Chip not tested | The chip is not one of the tested chips |
| Potential candidate | Distribution not tested | Not one of the [tested systems](OVERVIEW.md#tested-systems) |
| Strong candidate | Fixes known problems, including freezes | A BCM4331 on a tested system: the fixes recover it when it stops sending and receiving |
| Candidate | Fixes known problems | Another tested chip on a tested system |

When the driver has unknown patches, the verdict ends with `(ignoring unknown patches)`. The verdict is based only on the chip and the distribution, because the script cannot tell what the unknown patches do.

Installing mactolife replaces the patched driver. Settings the old driver used may be left in `/etc/modprobe.d`. If the kernel log shows `unknown parameter` for `wl` after installing, remove that setting.

If the chip is not on the `wl` driver now, installing switches it to `wl`.
