# Linux and Wayland

Overdesk picks X11 or Wayland at run time.

| System | Support |
|---|---|
| Linux, X11 | Supported (XInput2 and XTest). |
| Linux, Wayland | Built on the desktop portals. Not yet hand-tested on real GNOME or Plasma desktops. |
| FreeBSD | X11, and Wayland where the portals exist (KDE Plasma 6.1+). |
| OpenBSD | X11 only. A Wayland session gives a clear error. |

If the portals are unavailable on Wayland, the error says so. XWayland/X11 is not used, because it only reaches XWayland windows.

## How Wayland works here

Wayland gives apps no view of the pointer outside their windows and no way to grab input. Overdesk uses two portals, per user and without root:

- **InputCapture** sets pointer barriers on screen edges. When the pointer crosses one, the compositor starts capture.
- **RemoteDesktop** types and clicks on this computer.

## Desktop support

- InputCapture: GNOME 45+ and Plasma 6.1+. No wlroots or Sway support was found.
- RemoteDesktop with EIS: GNOME and Plasma 6.0+.
- The compositor, not Overdesk, decides when capture starts.

## Consent

Consent dialogs appear on first run. RemoteDesktop consent is remembered with a restore token kept in `wayland-restore-token` (mode 0600) in `OVERDESK_HOME` or `~/.overdesk`. InputCapture consent is not remembered, because GNOME 46 offers only the older portal interface. Without a matching `.desktop` file the consent dialog may appear on every start. The rpm, AUR, FreeBSD and OpenBSD packages install it; the deb and AppImage may not match.

## Taking control back

Press Ctrl+Alt+Super+Esc while captured. Overdesk also gives input back if the portal or capture fails.

## Clipboard

Receiving works everywhere. Sending works on KDE (6.7+), Sway (1.11+) and Hyprland. GNOME has no suitable protocol for background apps, so nothing is sent outward there, but receiving still works.

## Tray

Stock GNOME needs the "AppIndicator and KStatusNotifierItem Support" extension to show the tray icon.

Full design note: [docs/WAYLAND.md](https://github.com/fkitsantas/overdesk/blob/main/docs/WAYLAND.md).
