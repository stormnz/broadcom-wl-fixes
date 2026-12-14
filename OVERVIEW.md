# mactolife broadcom-wl-fixes: overview

These documents are for an experienced administrator. They rebuild the
distribution's own Broadcom `wl` driver package (`broadcom-sta-dkms`) with the
mactolife patches, install it, upgrade it and remove it again. The convenience
scripts follow these steps.

Every step uses the distribution's own tools (apt, dpkg-source,
dpkg-buildpackage, dkms) in the normal way. Each step ends with a check: if a
check does not match, stop there.

## Documents

| Document | Script | What it covers |
| --- | --- | --- |
| [Status](STATUS.md) | `mactolife-broadcom-wl-fixes-status` | Checking a computer, without changing anything: would the patched driver help it, and what state is it in |
| [Install](INSTALL.md) | `mactolife-broadcom-wl-fixes-install` | Rebuilding the driver with the patches and installing it |
| [Upgrade](UPGRADE.md) | `mactolife-broadcom-wl-fixes-upgrade` | Rebuilding after the distribution publishes a newer driver source, or mactolife a new patch set |
| [Uninstall](UNINSTALL.md) | `mactolife-broadcom-wl-fixes-uninstall` | Removing the patched driver, or going back to the distribution's driver, and everything else of ours |

## What the install changes on your computer

| What | Where | Removed by the uninstall |
| --- | --- | --- |
| A source line for the driver's source package, only if your apt sources do not already include it | `/etc/apt/sources.list.d/mactolife-broadcom-wl-fixes.sources` | Yes |
| Build packages (compiler, packaging tools, kernel headers) | installed with apt | You choose (uninstall step U6) |
| The rebuilt driver, version `…+mactolife1` | `broadcom-sta-dkms`, held (`dpkg --set-selections`) | Yes: removed, or replaced by the distribution's driver |
| A NetworkManager setting (optional, install step 6) | `/etc/NetworkManager/conf.d/90-mactolife-broadcom-wl-fixes.conf` | Yes |
| What was in place before, and what we installed | `/var/lib/mactolife-broadcom-wl-fixes/before.txt`, `/var/lib/mactolife-broadcom-wl-fixes/packages.txt` | Yes |
| The build folder, with its logs; not needed after the install | `build` in the release folder, for example `~/broadcom-wl-fixes-1.2/build/` | No: it goes when you remove the release folder |

Everything of ours is named `mactolife-broadcom-wl-fixes…` or carries
`+mactolife` in its version, so you can tell it from the distribution's files.

## Tested systems

| System | Component holding the driver | Driver source version | Headers package |
| --- | --- | --- | --- |
| Debian 12 (bookworm) | `non-free` | 6.30.223.271-23 | `linux-headers-amd64` |
| Debian 13 (trixie) | `non-free` | 6.30.223.271-26 | `linux-headers-amd64` |
| Debian testing (forky) | `non-free` | 6.30.223.271-32 | `linux-headers-amd64` |
| Ubuntu 26.04 LTS (resolute) | `restricted` | 6.30.223.271-29ubuntu1 | `linux-headers-generic` |

All four use NetworkManager.
