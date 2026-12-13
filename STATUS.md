# mactolife broadcom-wl-fixes: status

[← Overview](OVERVIEW.md)

These checks change nothing. The script `mactolife-broadcom-wl-fixes-status-1`
runs the same checks and prints the same lines; this document shows how to make
each check by hand. Run them as yourself, not with `sudo`.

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
| Source | `apt-cache showsrc broadcom-sta \| grep '^Version:'` | The newest driver source the distribution offers (needs the source line from install step 1). If the mactolife driver is installed and this is newer than the version it was built from, an [upgrade](UPGRADE.md) is due |
| Original | `sed -n 2p ~/mactolife-broadcom-wl-fixes-before.txt` | The driver package that was installed before the mactolife install, or `no packages found` if there was none |
| Kernel | `uname -r` | The running kernel. If the mactolife driver is installed, it should be one of the kernels it was built for (below) |

## Networking

For each WiFi interface:

```
for n in /sys/class/net/*; do [ -e "$n/wireless" ] || [ -e "$n/phy80211" ] || continue; echo "$(basename "$n"): $(basename "$(readlink -f "$n/device/driver")")"; done
systemctl is-active NetworkManager
nmcli -t -f DEVICE,TYPE,STATE device
/usr/sbin/NetworkManager --print-config | grep '^connection.auth-retries='
```

| Line | Meaning |
| --- | --- |
| Driver | The driver attached to each WiFi interface, e.g. `wlp3s0: wl`, `wlp3s0: b43` |
| NetworkManager | For each WiFi interface: `managed`, or `unmanaged` if `nmcli` shows it as unmanaged; `disabled` if NetworkManager is not running |
| Retries | The `connection.auth-retries` value in effect: `0` with the optional setting from install step 6; blank if not set (NetworkManager's default is 3) |

## mactolife

Only when the mactolife driver is installed.

```
dpkg-query -W -f='${Package} ${Version} ${db:Status-Abbrev}\n' broadcom-sta-dkms
ls /sys/module/wl/parameters/wl_deaf_recover
apt-mark showhold
/usr/sbin/dkms status
cat ~/mactolife-broadcom-wl-fixes-packages.txt
```

| Line | Meaning |
| --- | --- |
| Version | The installed driver, e.g. `broadcom-sta-dkms 6.30.223.271-26+mactolife2` |
| Loaded | `yes` if the patched driver is running: only the patched driver has the `wl_deaf_recover` parameter |
| Held | `yes` if `dpkg-query` shows `hi` and `apt-mark showhold` lists `broadcom-sta-dkms` (dpkg holds it, and apt sees the hold) |
| Kernel | The kernels dkms has built the driver for |
| Added packages | The packages the install added (see [Uninstall](UNINSTALL.md) step U6) |

New mactolife patch sets are published at
https://github.com/stormnz/broadcom-wl-fixes; nothing on the computer can
tell you about them.

## WiFi device

```
lspci -nnk -d 14e4:
```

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
| Already installed | mactolife installed | The mactolife driver is installed |
| Not a candidate | No Broadcom WiFi device | No Broadcom network controller |
| Not a candidate | Chip not supported by Broadcom wl | The chip is not in the table above |
| Potential candidate | Distribution not supported | Not Debian or Ubuntu, or not based on them |
| Potential candidate | Chip not tested | The chip is not one of the tested chips |
| Potential candidate | Distribution not tested | Not one of the [tested systems](OVERVIEW.md#tested-systems) |
| Strong candidate | Fixes known problems, including freezes | A BCM4331 on a tested system: the fixes recover it when it stops sending and receiving |
| Candidate | Fixes known problems | Another tested chip on a tested system |

If the chip is not on the `wl` driver now, installing switches it to `wl`.
