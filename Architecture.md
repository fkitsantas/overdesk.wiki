# Architecture

Overdesk is a Rust workspace. Every computer runs the same code, as an equal peer. Two computers share one QUIC connection (TLS 1.3) with two lanes: pointer motion as unreliable datagrams, and keys, clipboard and state on a reliable, ordered stream.

| Crate | Role |
|---|---|
| `overdesk-proto` | Wire types for both lanes and length-prefixed control frames |
| `overdesk-core` | Pure logic: layout, cursor focus across screen edges, held-key release, Cmd/Ctrl remap |
| `overdesk-net` | QUIC transport: mutual TLS 1.3 with device certificates, pairing, mDNS discovery |
| `overdeskd` | The daemon and controller: capture, network and injection wired to the Desk engine |
| `overdesk-platform` | OS adapters: Quartz on macOS, hooks and `SendInput` on Windows, X11 and Wayland portals on Linux and FreeBSD |
| `overdesk-app` | The desktop app (iced): nearby computers, pairing, the Desk map, tray icon |

The full design is in [docs/ARCHITECTURE.md](https://github.com/fkitsantas/overdesk/blob/main/docs/ARCHITECTURE.md).
