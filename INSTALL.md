# mactolife broadcom-wl-fixes: install

[← Overview](OVERVIEW.md)

The script `mactolife-broadcom-wl-fixes-install` follows these steps, showing each
command and asking before each change; this document shows how to do them by
hand.

Check the computer with [STATUS.md](STATUS.md) first, and read the [overview](OVERVIEW.md): it lists everything the install changes.

## Before you start

Download and unpack release v1.2 as the [README](README.md#getting-the-files)
describes. The commands below expect it in your home folder, as
`~/broadcom-wl-fixes-1.2`; if you put it elsewhere, change that path.

All commands below are run as your own user, from your home folder unless a
step says otherwise. Commands that need root use `sudo`.

If an earlier release (v1 or v1.1) left records in your home folder, move them
first, as [upgrade](UPGRADE.md#files-from-an-earlier-release) describes.

## Secure Boot

These procedures have not been tested with Secure Boot active (legacy Macs do
not have it). With it active, the kernel only loads modules signed by a key the
firmware trusts. dkms signs the driver it builds in step 5 with its own key, so
after step 5 that key must be enrolled before the driver will load:

```
sudo mokutil --import /var/lib/dkms/mok.pub
```

On Ubuntu the key is `/var/lib/shim-signed/mok/MOK.der`. `mokutil` asks for a
one-time password; restart, and confirm the key with that password on the MOK
manager screen that appears before the system starts.
[Status](STATUS.md) shows whether Secure Boot is active.

## Step 0: Check the system is up to date, and record current installation

The build must use headers for the kernel you are running, so the system has to
be up to date first.

```
sudo apt update
apt list --upgradable 2>/dev/null | tail -n +2 | wc -l
```

Check: `0`. If not, run `sudo apt upgrade`, restart if a new kernel was
installed, and start again.

Record the current installation in `/var/lib/mactolife-broadcom-wl-fixes`. The
uninstall shows it to you later:

```
sudo mkdir -p /var/lib/mactolife-broadcom-wl-fixes
{ date -R; dpkg-query -W -f='${Package} ${Version} ${db:Status-Abbrev}\n' broadcom-sta-dkms; } 2>&1 | sudo tee /var/lib/mactolife-broadcom-wl-fixes/before.txt > /dev/null
cat /var/lib/mactolife-broadcom-wl-fixes/before.txt
```

Check: the date, then either `broadcom-sta-dkms <version> ii` (the
distribution's driver is installed) or `dpkg-query: no packages found
matching broadcom-sta-dkms`.

## Step 1: Check for the driver's source, and add it if needed

Check whether apt can already fetch the driver's source package:

```
apt-cache showsrc broadcom-sta | grep -E '^Version:'
```

If this shows a version, your apt sources already include it: nothing is
added, go on to step 2.

If it shows nothing, add one file so apt can fetch the driver's source package.
Use the same mirror (`URIs`) and suites that your system already uses: see
`/etc/apt/sources.list` or `/etc/apt/sources.list.d/`.

Debian 13 (for Debian 12 use `bookworm bookworm-updates`; for forky use
`forky forky-updates`):

```
sudo tee /etc/apt/sources.list.d/mactolife-broadcom-wl-fixes.sources <<'EOF'
# mactolife broadcom-wl-fixes: Debian's source for broadcom-sta, used to rebuild it with our patches.
# Remove this file to undo.
Types: deb-src
URIs: http://deb.debian.org/debian/
Suites: trixie trixie-updates
Components: non-free
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF
```

Ubuntu 26.04:

```
sudo tee /etc/apt/sources.list.d/mactolife-broadcom-wl-fixes.sources <<'EOF'
# mactolife broadcom-wl-fixes: Ubuntu's source for broadcom-sta, used to rebuild it with our patches.
# Remove this file to undo.
Types: deb-src
URIs: http://archive.ubuntu.com/ubuntu/
Suites: resolute resolute-updates
Components: restricted
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
EOF
```

Then:

```
sudo apt update
apt-cache showsrc broadcom-sta | grep -E '^Version:'
```

Check: `apt update` fetches the `non-free Sources` (Ubuntu: `restricted
Sources`) with no errors, and `showsrc` shows the driver source version for
your system (table above).

## Step 2: Install the build packages and kernel headers, and record them

apt shows what it will install, and prompts if anything else is needed. On
Ubuntu use
`linux-headers-generic` instead of `linux-headers-amd64`.

```
mkdir ~/broadcom-wl-fixes-1.2/build
since=$(date '+%Y-%m-%d  %H:%M:%S')
sudo apt-get --no-install-recommends build-dep broadcom-sta 2>&1 | tee ~/broadcom-wl-fixes-1.2/build/build.log
sudo apt-get --no-install-recommends install linux-headers-amd64 2>&1 | tee -a ~/broadcom-wl-fixes-1.2/build/build.log
awk -v since="$since" '/^Start-Date:/ { s = substr($0, 13); f = 0 } /^Commandline: apt-get --no-install-recommends build-dep broadcom-sta$/ && s >= since { p = ""; f = 1; next } f && /^Install: / { p = substr($0, 10) } END { print p }' /var/log/apt/history.log | sed 's/ ([^)]*)//g' | tr ',' '\n' | sed 's/^ *//; s/:.*//' | grep -v -x -e '' -e broadcom-sta-dkms | sudo tee -a /var/lib/mactolife-broadcom-wl-fixes/packages.txt > /dev/null
awk -v since="$since" '/^Start-Date:/ { s = substr($0, 13); f = 0 } /^Commandline: apt-get --no-install-recommends install linux-headers-/ && s >= since { p = ""; f = 1; next } f && /^Install: / { p = substr($0, 10) } END { print p }' /var/log/apt/history.log | sed 's/ ([^)]*)//g' | tr ',' '\n' | sed 's/^ *//; s/:.*//' | grep -v -x -e '' -e broadcom-sta-dkms | sudo tee -a /var/lib/mactolife-broadcom-wl-fixes/packages.txt > /dev/null
sudo sort -u -o /var/lib/mactolife-broadcom-wl-fixes/packages.txt /var/lib/mactolife-broadcom-wl-fixes/packages.txt
wc -l < /var/lib/mactolife-broadcom-wl-fixes/packages.txt
dpkg-query -W -f='${Package} ${db:Status-Abbrev}\n' linux-headers-$(uname -r)
```

The record lists only the packages these two commands newly installed, not
packages that were already there. `since` is the time just before apt runs, so only apt's log entries from then on are checked.

Checks:
- The count equals the number of packages apt said it newly installed, both
  commands together.
- `linux-headers-<your running kernel>` shows `ii`.

## Step 3: Get the source and add the patches

```
cd ~/broadcom-wl-fixes-1.2/build
echo "Patches: $(ls ~/broadcom-wl-fixes-1.2/patches/*.patch | wc -l), without Debian paths: $(grep -L 'amd64/src/' ~/broadcom-wl-fixes-1.2/patches/*.patch | wc -l)"
apt-get source --download-only broadcom-sta
dpkg-source -x broadcom-sta_*.dsc
cd broadcom-sta-*/
ls -d amd64/src/wl/sys
for p in ~/broadcom-wl-fixes-1.2/patches/*.patch; do [ -f "$p" ] || continue; cp "$p" "debian/patches/mactolife-$(basename "$p")"; echo "mactolife-$(basename "$p")" >> debian/patches/series; done
tail -n 8 debian/patches/series
v=$(dpkg-parsechangelog -S Version); d=$(dpkg-parsechangelog -S Distribution)
{ printf 'broadcom-sta (%s+mactolife1) %s; urgency=medium\n\n  * mactolife broadcom-wl-fixes patch set 1: add wlfix1 to wlfix6.\n    https://github.com/stormnz/broadcom-wl-fixes\n\n -- Raine Storm Softworks Limited <broadcom-wl-fixes@storm.nz>  %s\n\n' "$v" "$d" "$(date -R)"; cat debian/changelog; } > debian/changelog.new && mv debian/changelog.new debian/changelog
dpkg-parsechangelog -S Version
```

Checks:
- `Patches: 6, without Debian paths: 0`.
- `dpkg-source -x` unpacks and applies the distribution's own patches.
  The `.dsc` signature could not be checked (`cannot verify inline
  signature`) because the Debian developer keyrings are not installed. This
  is expected: apt has already verified the files against the signed archive
  index.
- `amd64/src/wl/sys` exists.
- The series ends with `mactolife-0001-…` to `mactolife-0006-…`.
- The version is the driver source version followed by `+mactolife1`.

## Step 4: Build the package and check the fixes are in it

Still in the `broadcom-sta-6.30.223.271` folder. No `sudo`.

```
dpkg-buildpackage -b -us -uc
ls ../*.deb
dpkg-deb --fsys-tarfile ../broadcom-sta-dkms_*+mactolife*_*.deb | tar -xO --wildcards '*/src/wl/sys/wl_linux.c' | grep -c -E 'wlfix|wl_deaf_recover'
```

Checks:
- The build prints `applying mactolife-0001-…` to `mactolife-0006-…` and
  ends without errors.
- `ls` shows `broadcom-sta-dkms_…+mactolife1_…deb` (also `-common` and
  `-source`, which are not needed).
- The count is `13`. `0` means the fixes are not in the package: stop.

## Step 5: Install the rebuilt driver, record what it added, and hold it

apt shows what it will install, and prompts if anything else is needed, such as
recommended packages. If the distribution's driver is installed, this is an upgrade
over it; otherwise it is a new install. dkms then builds the driver for each
installed kernel.

```
since=$(date '+%Y-%m-%d  %H:%M:%S')
sudo apt-get install ./../broadcom-sta-dkms_*+mactolife*_*.deb 2>&1 | tee ~/broadcom-wl-fixes-1.2/build/install.log
awk -v since="$since" '/^Start-Date:/ { s = substr($0, 13); f = 0 } /^Commandline: apt-get install .*broadcom-sta-dkms_/ && s >= since { p = ""; f = 1; next } f && /^Install: / { p = substr($0, 10) } END { print p }' /var/log/apt/history.log | sed 's/ ([^)]*)//g' | tr ',' '\n' | sed 's/^ *//; s/:.*//' | grep -v -x -e '' -e broadcom-sta-dkms | sudo tee -a /var/lib/mactolife-broadcom-wl-fixes/packages.txt > /dev/null
sudo sort -u -o /var/lib/mactolife-broadcom-wl-fixes/packages.txt /var/lib/mactolife-broadcom-wl-fixes/packages.txt
wc -l < /var/lib/mactolife-broadcom-wl-fixes/packages.txt
sleep 5
echo 'broadcom-sta-dkms hold' | sudo dpkg --set-selections
apt-mark showhold
dpkg-query -W -f='${Package} ${Version} ${db:Status-Abbrev}\n' broadcom-sta-dkms
sudo dkms status
/usr/sbin/modinfo wl | grep -E '^(filename|parm: +wl_deaf)'
cd ~
```

The hold stops apt replacing the driver with the distribution's version.
`sleep 5` comes first: on Ubuntu 26.04, PackageKit rewrites apt's cache just
after apt installs something, and a hold set in that same moment was ignored by
apt.
[Status](STATUS.md) shows when the distribution publishes a newer driver
source: that is your cue to [upgrade](UPGRADE.md).

Checks:
- The record grows by the packages apt newly installed besides the driver.
- The driver shows `<version>+mactolife1 hi`.
- `apt-mark showhold` lists `broadcom-sta-dkms`: apt sees the hold.
- `dkms status` shows `broadcom-sta` installed for your kernel(s).
- `modinfo` shows a file under `updates/dkms/` and `parm: wl_deaf_recover`.

## Step 6: Keep NetworkManager retrying WiFi logins (optional)

NetworkManager normally gives up after 3 failed logins. With the `wl` driver, a
login can fail while the chip is still recovering, and NetworkManager stops
trying. This change makes NetworkManager keep trying, and only applies to
devices using the `wl` driver.

```
sudo tee /etc/NetworkManager/conf.d/90-mactolife-broadcom-wl-fixes.conf <<'EOF'
# mactolife broadcom-wl-fixes: keep retrying failed WiFi logins on the wl driver
# instead of giving up after 3. Remove this file to undo.
[connection-mactolife-broadcom-wl-fixes]
match-device=driver:wl
connection.auth-retries=0
EOF
sudo nmcli general reload conf
sudo NetworkManager --print-config | grep -B1 -A2 'match-device=driver:wl'
```

Check: the output shows the `[connection-mactolife-broadcom-wl-fixes]` section
with both settings.

The build folder, `~/broadcom-wl-fixes-1.2/build`, is not needed any more:
it can be left, or removed.

Restart the computer (`sudo systemctl reboot`) to load the patched driver.

After the restart the WiFi interface may have a new name (for example `wlan0` may
become `wlp3s0`). A WiFi configuration tied to the old name will not connect.
Reconfigure it, or remove the tie to the old name (`nmcli connection show` lists
your connections):

```
sudo nmcli connection modify "<connection name>" connection.interface-name ""
```
