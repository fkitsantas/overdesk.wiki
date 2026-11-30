# Permissions

Overdesk never records or stores what you type. It needs permissions so it can read your keyboard and mouse and type and click on your other computers.

## macOS

Overdesk asks for two permissions. You approve them once in System Settings, under Privacy & Security. After granting both, choose **Reopen Overdesk**.

| Permission | Why |
|---|---|
| Input Monitoring | Lets Overdesk see your keyboard and mouse so they can drive your other computers. |
| Accessibility | Lets your other computers type and click on this Mac. |

Overdesk also announces itself on the local network, so macOS may ask for Local Network access. Allow it, or computers will not find each other.

Current builds are ad-hoc signed. macOS permissions (Input Monitoring, Accessibility, Local Network) may need to be granted again after an update.

## Windows

Windows asks for no special permission. It does not let a standard app type into windows that run as administrator.

## Linux and FreeBSD on Wayland

Wayland gives apps no view of the pointer outside their windows. Overdesk uses the desktop portals instead, with no root access:

- **InputCapture** to capture input when the pointer crosses a screen edge.
- **RemoteDesktop** to type and click on this computer.

The desktop shows consent dialogs the first time. RemoteDesktop consent is remembered. InputCapture consent is not remembered where the portal is too old. Details are in [[Linux and Wayland]].

## Linux and BSD on X11

X11 asks for no special permission.

## Stored keys

Each device's key is kept in the Keychain (macOS), DPAPI (Windows) or the Secret Service (Linux and BSD).
