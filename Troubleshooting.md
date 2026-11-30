# Troubleshooting

## Overdesk says it needs two permissions (macOS)

Grant **Input Monitoring** and **Accessibility** in System Settings, then choose **Reopen Overdesk**. After an update you may need to grant them again. See [[Permissions]].

## The other computer does not appear

- Both computers must run Overdesk, on the same network.
- A VPN, a guest Wi-Fi network or client isolation on Wi-Fi can block computers from seeing each other. Overdesk ignores VPN tunnels and prefers the shared local network, and gives a hint when a VPN blocks the local network.
- A firewall must allow UDP 5353 (mDNS) and UDP 24801. See [[Firewalls and proxies]].
- On macOS, allow Local Network access.
- Try **Enter an address instead**. See [[Pairing and connecting]].

## Connection lost

The app says "Lost connection to <name>" and your keyboard and mouse come back to your computer. Paired computers reconnect on their own when they can.

## I am stuck on the other computer

Press the escape chord: Ctrl+Option+Cmd+Esc on a Mac, Ctrl+Alt+Win+Esc on Windows or Linux. See [[Using Overdesk]].

## Pro says it could not verify

Make sure the computer can reach overdesk.org. See [[Firewalls and proxies]].

## Report a bug

1. In the menu-bar or tray menu choose **Report a bug…**. Overdesk saves `overdesk-diagnostics-YYYYMMDD-HHMMSS.txt` to your Downloads folder and opens the support page already filled in. Attach the file.
2. On the other computer, choose **Save diagnostics file**.

The file holds versions, your OS, displays, paired and nearby devices (short id and OS), the connection state and the newest log lines, at most 512 KiB. It never holds keystrokes, pointer positions, clipboard contents, PINs, keys or email addresses.

Reports are public on [GitHub issues](https://github.com/fkitsantas/overdesk/issues). Diagnostics files you attach on [overdesk.org/support](https://overdesk.org/support) stay private and are deleted after 90 days. For licences, your account or privacy, email support@overdesk.org.

Security problems go privately: see the [security policy](https://github.com/fkitsantas/overdesk/blob/main/SECURITY.md).

## Log file

Overdesk always writes a log, rotated at 1 MiB (one old file is kept).

| OS | Log file |
|---|---|
| macOS | `~/Library/Application Support/Overdesk/logs/overdesk.log` |
| Windows | `%APPDATA%\Overdesk\logs\overdesk.log` |
| Linux, FreeBSD, OpenBSD | `~/.overdesk/logs/overdesk.log` |

`OVERDESK_HOME` moves the folder that holds `logs`.
