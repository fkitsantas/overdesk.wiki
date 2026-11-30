# Firewalls and proxies

Overdesk works between your own computers on the local network, with no Overdesk server in between. It only goes to the internet to check for updates and, with Pro, to keep the licence current. This page follows [overdesk.org/network](https://overdesk.org/network).

## To the internet

Allow these hosts. No keystrokes, clipboard contents or screen data are ever sent.

| What | Allow | When |
|---|---|---|
| Update check and download | overdesk.org (HTTPS, 443) | Every 6 hours, and 20 seconds after start |
| Update download, when a release is hosted on GitHub | github.com, objects.githubusercontent.com, release-assets.githubusercontent.com (HTTPS, 443) | Only when an update is found |
| Pro: activation and licence | overdesk.org (HTTPS, 443) | When you activate, and from time to time |

## Between your computers

These stay on the local network. A VPN, a guest network or client isolation on Wi-Fi can block them.

| What | Allow | When |
|---|---|---|
| Keyboard, mouse and clipboard | UDP 24801 between the computers (QUIC, encrypted) | While connected |
| Finding computers nearby | UDP 5353, multicast 224.0.0.251 (mDNS) | While Overdesk runs |

## Proxies

- Overdesk uses the proxy in the `HTTPS_PROXY` environment variable, and `NO_PROXY` for exceptions.
- Automatic proxy configuration (PAC or WPAD) is not supported.
- A proxy that inspects HTTPS works when its certificate authority is installed on the computer. Overdesk trusts the operating system's certificates. Updates and licences carry their own signatures, so an inspecting proxy cannot alter them.
- Pro can also use a proxy set in its settings (`http://` or `https://`, with an optional username and password). SOCKS is not supported. Licence checks use it at once, login included. The update check uses its address after a restart, but not the login. Behind a proxy that needs a login, allow the update hosts without one, or set `HTTPS_PROXY` with the login yourself. A proxy already set in the environment takes precedence for updates.

Questions about a managed deployment: support@overdesk.org.
