# Installing

Install Overdesk on every computer you want on your desk. Overdesk is pre-alpha, so some builds may not be published yet. The [Download page](https://overdesk.org/download) shows every build and its version.

Overdesk installs per user. It needs no administrator rights, no service and no root helper. One limit: Windows does not let a standard app type into windows that run as administrator.

## macOS

- Download the `.dmg` from [overdesk.org/download](https://overdesk.org/download) (Apple silicon or Intel). The minimum macOS is 11.0.
- Current builds are not notarised. If macOS blocks the app, right-click it and choose Open.
- Because of that, macOS may ask you to grant permissions again after an update. See [[Permissions]].
- The official download updates itself.

## Windows

- Download the per-user installer (`.exe`, x64 or ARM64). It never needs admin rights.
- Current installers are unsigned, so SmartScreen may warn you.
- The official download updates itself.

## Linux

Pick the format for your distribution:

| Distributions | Package |
|---|---|
| Ubuntu, Debian, Mint | `.deb` |
| Fedora, openSUSE, RHEL family | `.rpm` |
| Arch, Manjaro | pacman package, or the AUR package `overdesk` |
| Anything else | `.AppImage` (per user, no install) |

The AppImage updates itself; for the other packages, install the new version when one is out. Builds are made on Ubuntu 22.04, so they run on 22.04 and anything newer.

The tray icon uses the StatusNotifierItem protocol. KDE, XFCE, Cinnamon and MATE show it. Stock GNOME needs the "AppIndicator and KStatusNotifierItem Support" extension. With no tray host, the app skips the icon, and closing the window quits.

See also [[Linux and Wayland]].

## FreeBSD

FreeBSD 14 and later: install the `pkg`, or build the `x11/overdesk` port. It never updates itself. `pkg` and ports update it.

## OpenBSD

X11 only, built from source or ports. It never updates itself. See [[Building from source]]. A Wayland session gives a clear error.

## Builds from source

They update by rebuilding.

More detail: [docs/PACKAGING.md](https://github.com/fkitsantas/overdesk/blob/main/docs/PACKAGING.md).
