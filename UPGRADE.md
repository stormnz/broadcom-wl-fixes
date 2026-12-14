# mactolife broadcom-wl-fixes: upgrade

[← Overview](OVERVIEW.md)

The script `mactolife-broadcom-wl-fixes-upgrade` follows these steps, showing each
command and asking before each change; this document shows how to do them by
hand.

Upgrade when either of these happens:

- The distribution publishes a newer driver source. [Status](STATUS.md) shows
  it: the Source line is newer than the version the installed driver was built
  from (the status script shows it in red, with the verdict Rebuild needed).
- mactolife publishes a new patch set, as release vN (built as `+mactolifeN`).
  A release vN.M, such as v1.1, has the same patch set as vN with corrected
  scripts and documents; a driver already built with that patch set does not
  need rebuilding.
  Releases are published at https://github.com/stormnz/broadcom-wl-fixes/releases;
  nothing on the computer can tell you about them. Download and unpack the new
  release as the [README](README.md#getting-the-files) describes, with its number
  in place of 1.2: its status script shows the verdict Upgrade available. Run
  the upgrade from its folder.

A new kernel needs nothing: dkms builds the driver for it.

Any source line the install added, the NetworkManager setting and the records
from the install stay in place. If they are from release v1 or v1.1, move them
first: see [files from an earlier release](#files-from-an-earlier-release).
In the commands below, use the new release's folder (`~/broadcom-wl-fixes-N`)
and its number: `+mactolife1` becomes `+mactolifeN` and the changelog line
names patch set N. For a new distribution source with the same patch set, keep
the number.

## Files from an earlier release

Releases v1 and v1.1 kept their records, logs and build folder in your home
folder. This release keeps the records in `/var/lib/mactolife-broadcom-wl-fixes`
and the logs in the build folder inside the release folder. The scripts offer to move them to their new locations.
By hand, inspect them first:

```
ls ~/mactolife-broadcom-wl-fixes-before.txt ~/mactolife-broadcom-wl-fixes-packages.txt ~/mactolife-broadcom-wl-fixes-build.log ~/mactolife-broadcom-wl-fixes-install.log ~/mactolife-broadcom-wl-fixes-build /var/lib/mactolife-broadcom-wl-fixes 2>&1
```

If `/var/lib/mactolife-broadcom-wl-fixes` already holds `before.txt` or
`packages.txt`, compare them with the old files and ensure you retain the
correct one before continuing. Otherwise move each record, then remove the old
logs and build folder:

```
sudo mkdir -p /var/lib/mactolife-broadcom-wl-fixes
sudo cp ~/mactolife-broadcom-wl-fixes-before.txt /var/lib/mactolife-broadcom-wl-fixes/before.txt
cmp ~/mactolife-broadcom-wl-fixes-before.txt /var/lib/mactolife-broadcom-wl-fixes/before.txt && rm ~/mactolife-broadcom-wl-fixes-before.txt
sudo cp ~/mactolife-broadcom-wl-fixes-packages.txt /var/lib/mactolife-broadcom-wl-fixes/packages.txt
cmp ~/mactolife-broadcom-wl-fixes-packages.txt /var/lib/mactolife-broadcom-wl-fixes/packages.txt && rm ~/mactolife-broadcom-wl-fixes-packages.txt
rm -f ~/mactolife-broadcom-wl-fixes-build.log ~/mactolife-broadcom-wl-fixes-install.log
rm -rf ~/mactolife-broadcom-wl-fixes-build
```

Check: `cmp` prints nothing, and the old files are gone.

## Step 1: See what there is to upgrade, and check the system is up to date

```
sudo apt update
apt-cache showsrc broadcom-sta | grep -E '^Version:'
dpkg-query -W -f='${Version}\n' broadcom-sta-dkms
apt list --upgradable 2>/dev/null | tail -n +2
```

Checks:
- The installed driver shows `<source version>+mactolifeN`. There is something
  to upgrade if the newest `Version:` from `showsrc` is newer than the part
  before `+mactolife`, or if you have a newer patch set. If neither, stop here:
  nothing has been changed except apt's lists.
- `apt list --upgradable` lists nothing other than `broadcom-sta-dkms`, if apt
  lists the held driver. If anything else is listed, run `sudo apt upgrade`,
  restart if a new kernel was installed, and start again.

## Step 2: Install any build packages the new source needs, and record them

Make the build folder in the release folder:

```
mkdir ~/broadcom-wl-fixes-1.2/build
sudo mkdir -p /var/lib/mactolife-broadcom-wl-fixes
since=$(date '+%Y-%m-%d  %H:%M:%S')
sudo apt-get --no-install-recommends build-dep broadcom-sta 2>&1 | tee ~/broadcom-wl-fixes-1.2/build/build.log
awk -v since="$since" '/^Start-Date:/ { s = substr($0, 13); f = 0 } /^Commandline: apt-get --no-install-recommends build-dep broadcom-sta$/ && s >= since { p = ""; f = 1; next } f && /^Install: / { p = substr($0, 10) } END { print p }' /var/log/apt/history.log | sed 's/ ([^)]*)//g' | tr ',' '\n' | sed 's/^ *//; s/:.*//' | grep -v -x -e '' -e broadcom-sta-dkms | sudo tee -a /var/lib/mactolife-broadcom-wl-fixes/packages.txt > /dev/null
sudo sort -u -o /var/lib/mactolife-broadcom-wl-fixes/packages.txt /var/lib/mactolife-broadcom-wl-fixes/packages.txt
wc -l < /var/lib/mactolife-broadcom-wl-fixes/packages.txt
```

Check: apt usually has nothing new to install. If it has, it shows the packages
and prompts first, and they are added to the record. `since` is the time just before apt runs, so only apt's log entries from then on are checked.

## Step 3: Get the new source and add the patches

Follow [install](INSTALL.md) step 3, with the release's folder and number
as above.

## Step 4: Build the package and check the fixes are in it

Follow [install](INSTALL.md) step 4.

## Step 5: Install the rebuilt driver over the current one, and hold it again

The hold is released first, as apt will not change a held package. apt shows
what it will install, and prompts if anything else is needed. dkms then builds
the driver for each installed kernel. `sleep 5` comes before each change to the
hold, as in [install](INSTALL.md) step 5.

```
cd ~/broadcom-wl-fixes-1.2/build/broadcom-sta-*/
sleep 5
echo 'broadcom-sta-dkms install' | sudo dpkg --set-selections
since=$(date '+%Y-%m-%d  %H:%M:%S')
sudo apt-get install ./../broadcom-sta-dkms_*+mactolife*_*.deb 2>&1 | tee ~/broadcom-wl-fixes-1.2/build/install.log
awk -v since="$since" '/^Start-Date:/ { s = substr($0, 13); f = 0 } /^Commandline: apt-get install .*broadcom-sta-dkms_/ && s >= since { p = ""; f = 1; next } f && /^Install: / { p = substr($0, 10) } END { print p }' /var/log/apt/history.log | sed 's/ ([^)]*)//g' | tr ',' '\n' | sed 's/^ *//; s/:.*//' | grep -v -x -e '' -e broadcom-sta-dkms | sudo tee -a /var/lib/mactolife-broadcom-wl-fixes/packages.txt > /dev/null
sudo sort -u -o /var/lib/mactolife-broadcom-wl-fixes/packages.txt /var/lib/mactolife-broadcom-wl-fixes/packages.txt
sleep 5
echo 'broadcom-sta-dkms hold' | sudo dpkg --set-selections
apt-mark showhold
dpkg-query -W -f='${Package} ${Version} ${db:Status-Abbrev}\n' broadcom-sta-dkms
sudo dkms status
/usr/sbin/modinfo wl | grep -E '^(filename|parm: +wl_deaf)'
cd ~
```

Checks:
- apt shows `1 upgraded, 0 newly installed` and unpacks the new version over
  the old one.
- The driver shows the new version, `hi`.
- `apt-mark showhold` lists `broadcom-sta-dkms`.
- `dkms status` and `modinfo` as in [install](INSTALL.md) step 5.

Restart the computer (`sudo systemctl reboot`) to load the upgraded driver.
