# FAQ

## Is Overdesk open source?

Everything in the public repository is AGPL-3.0-only. The Pro features are a separate closed module. See [[Free and Pro]].

## Which systems does it run on?

macOS, Windows, Linux, FreeBSD and OpenBSD. Pro also supports Android TV. See [[Installing]].

## Does it need admin rights?

No. It installs and updates per user. Windows does not let a standard app type into windows that run as administrator.

## Is my typing sent anywhere?

Only to your own paired computers, over an encrypted connection. There is no Overdesk server in between and no cloud. The Free edition needs no account.

## Do I need to type IP addresses?

No. Nearby computers appear by name. You can still enter an address. See [[Pairing and connecting]].

## What are the ports?

UDP 24801 between your computers and UDP 5353 for discovery. See [[Firewalls and proxies]].

## Does it share passwords I copy?

No. Copies marked as private by password managers are never shared.

## Does it work behind a company proxy?

It uses `HTTPS_PROXY`. PAC and WPAD are not supported. See [[Firewalls and proxies]].

## Can my company license it?

Yes. To embed Overdesk in a closed-source product, ask for a [commercial licence](https://github.com/fkitsantas/overdesk/blob/main/COMMERCIAL.md).

## How do I get help?

Email support@overdesk.org, or see [[Troubleshooting]] to report a bug.
