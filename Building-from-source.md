# Building from source

You need [Rust](https://rustup.rs). `rust-toolchain.toml` picks the toolchain.

```sh
git clone https://github.com/fkitsantas/overdesk.git
cd overdesk
./scripts/check.sh                    # fmt, clippy, tests, docs, licences (Windows: scripts\check.ps1)
./scripts/check-cross.sh              # clippy for Windows, Linux and FreeBSD from a Mac (brew install zig)
cargo run --release -p overdesk-app   # the desktop app
```

Run the app on two computers on the same network. Pick the other under **Nearby devices**, check the 6-digit code and you are sharing. Builds from source update by rebuilding.

On a Mac, a terminal running the probes needs **Input Monitoring** and **Accessibility**.

## OpenBSD

```sh
doas pkg_add rust git
git clone https://github.com/fkitsantas/overdesk.git && cd overdesk
cargo build --release -p overdesk-app     # target/release/overdesk
```

## Packages

[docs/PACKAGING.md](https://github.com/fkitsantas/overdesk/blob/main/docs/PACKAGING.md) explains how installers and distribution packages are built.

## Contributing

- Open an issue first for anything bigger than a small fix.
- Branch from `main` and open the pull request into `main`.
- Run both check scripts before you push, and say in the pull request which systems you tested (X11 or Wayland on Linux and the BSDs).
- Sign the [CLA](https://github.com/fkitsantas/overdesk/blob/main/CLA.md) with one comment when asked.
- Document every item (the `missing_docs` lints are on), keep `unsafe` to the platform FFI modules, add tests, and never log keystrokes, clipboard contents, pairing codes, keys or email addresses.
- Do not copy code from Deskflow, Synergy, Barrier or Input Leap.

Full rules: [CONTRIBUTING.md](https://github.com/fkitsantas/overdesk/blob/main/CONTRIBUTING.md). Security problems go privately: [SECURITY.md](https://github.com/fkitsantas/overdesk/blob/main/SECURITY.md).
