# mactolife broadcom-wl-fixes: uninstall

[← Overview](OVERVIEW.md)

The script `mactolife-broadcom-wl-fixes-uninstall` follows these steps, showing each
command and asking before each change; this document shows how to do them by
hand.

This removes the patched driver and everything of ours. It does not put the
system back exactly as it was: the build packages are listed for you to remove
if you no longer need them (step U6).

If the install was from release v1 or v1.1, its records are in your home folder:
move them first, as described in
[upgrade](UPGRADE.md#files-from-an-earlier-release).

## U0: See what is in place, and what was in place before

```
cat /var/lib/mactolife-broadcom-wl-fixes/before.txt
dpkg-query -W -f='${Package} ${Version} ${db:Status-Abbrev}\n' broadcom-sta-dkms
apt-cache policy broadcom-sta-dkms
```

The first file says what was installed before our install. `apt-cache policy`
shows our version (from `/var/lib/dpkg/status`) and, if your apt sources
offer it, the distribution's version.

## U1: Release the hold

```
sleep 5
echo 'broadcom-sta-dkms install' | sudo dpkg --set-selections
dpkg-query -W -f='${db:Status-Abbrev}\n' broadcom-sta-dkms
apt-mark showhold
```

Checks: the status shows `ii` (no longer `hi`), and `showhold` prints nothing.

## U2: Remove the driver, or go back to the distribution's driver

Choose one. U0 shows what you had before the install.

**Remove the driver.** apt shows what it will remove and prompts first.

```
sudo apt-get purge broadcom-sta-dkms
dpkg-query -W -f='${Package} ${db:Status-Abbrev}\n' broadcom-sta-dkms 2>&1
sudo dkms status
/usr/sbin/modinfo wl 2>&1 | head -n 1
```

Checks: the driver shows `un` or `no packages found`; `dkms status` does not
list `broadcom-sta`; `modinfo` reports that `wl` is not found.

**Go back to the distribution's driver** (only if `apt-cache policy` in U0
lists a version without `+mactolife`; use that version):

```
sudo apt-get install broadcom-sta-dkms=<distribution's version>
dpkg-query -W -f='${Package} ${Version} ${db:Status-Abbrev}\n' broadcom-sta-dkms
sudo dkms status
/usr/sbin/modinfo wl | grep -E '^(filename|parm: +wl_deaf)'
```

apt shows the driver as DOWNGRADED and dpkg warns that it is `downgrading`:
both expected. apt prompts first.

Checks: the driver shows the distribution's version, `ii`; `dkms status`
shows it installed; `modinfo` shows the file and no `wl_deaf_recover` line.

## U3: Remove the NetworkManager setting (if you added it in install step 6)

```
sudo rm /etc/NetworkManager/conf.d/90-mactolife-broadcom-wl-fixes.conf
sudo nmcli general reload conf
sudo NetworkManager --print-config | grep -c 'mactolife'
```

Check: `0`.

## U4: Remove the source line

The install adds this file only if your apt sources did not already include the
driver's source. Check whether it is there:

```
ls /etc/apt/sources.list.d/mactolife-broadcom-wl-fixes.sources
```

If it is there, remove it:

```
sudo rm /etc/apt/sources.list.d/mactolife-broadcom-wl-fixes.sources
sudo apt update
```

Check: `apt update` shows no errors. If `ls` reported `No such file or
directory`, there is nothing to remove: go on to U5.

## U5: The build packages

The install recorded the packages it added. You may no longer need them. This
lists them and simulates removing them; nothing is removed:

```
echo "The install added $(wc -l < /var/lib/mactolife-broadcom-wl-fixes/packages.txt) packages:"; tr '\n' ' ' < /var/lib/mactolife-broadcom-wl-fixes/packages.txt; echo
sudo apt-get -s purge $(cat /var/lib/mactolife-broadcom-wl-fixes/packages.txt) | grep -E '^(Purg|Remv) '
```

Check: apt would remove the packages in the record, and nothing else.

If it would also remove other packages, something on your system now depends
on them: for example, if you went back to the distribution's driver in U2 and
our install had brought `dkms`, that driver needs it. Then do not run U6 as
written. Keep the record file and remove the packages you no longer need
yourself.

## U6: Remove the build packages (optional), then the records

```
sudo apt-get purge $(cat /var/lib/mactolife-broadcom-wl-fixes/packages.txt)
sudo rm /var/lib/mactolife-broadcom-wl-fixes/packages.txt /var/lib/mactolife-broadcom-wl-fixes/before.txt
sudo rmdir /var/lib/mactolife-broadcom-wl-fixes
ls /var/lib/mactolife-broadcom-wl-fixes 2>&1
```

Checks: apt removes the number of packages in the record; the last command
reports `No such file or directory`.

If you keep the build packages, keep the list in
`/var/lib/mactolife-broadcom-wl-fixes/packages.txt` for removing them later, and remove
only the other record:

```
sudo rm /var/lib/mactolife-broadcom-wl-fixes/before.txt
```

Restart the computer (`sudo systemctl reboot`) to finish the change of driver.

After the restart the WiFi interface may have a new name (for example `wlp3s0` may
become `wlan0`). A WiFi configuration tied to the old name will not connect.
Reconfigure it, or remove the tie to the old name (`nmcli connection show` lists
your connections):

```
sudo nmcli connection modify "<connection name>" connection.interface-name ""
```
