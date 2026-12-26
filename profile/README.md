# io-free

io-free is a set of **I/O-free** [Rust](https://www.rust-lang.org) libraries: protocols written once, that run on any runtime.

Usually, a protocol library picks the runtime for you. It comes with `tokio`, `rustls` or `native-tls`, and if you made other choices, you have to live with both. Here, a library never touches a socket, a file or a clock. It is made of plain `async fn` that *ask* for what they need ("read this stream", "what time is it?"), and your application answers with the runtime and the dependencies *you* picked. This way, the same code runs in a blocking CLI, in an async program, in an Android app or in a test without network.

The idea is heavily inspired by [Sans I/O](https://sans-io.readthedocs.io/). It comes from [Pimalaya](https://github.com/pimalaya), where these libraries drive mail, contact and calendar applications.

> [!NOTE]
> These libraries are young, and not released yet. The versions of `io-http`, `io-oauth`, `io-sasl`, `io-fs` and `io-process` you can find on [crates.io](https://crates.io) are older and do not use io-free. For now, a project takes them from git: declare the ones you need, then point every io-free crate of your dependency tree to its repository in `[patch.crates-io]`, as [io-net-std](https://github.com/io-free/io-net-std/blob/master/Cargo.toml) does.

## How it fits together

```mermaid
flowchart TD
    App[Your application] --> Protocols & Hosts
    Protocols["<b>Protocols</b><br/>io-http, io-oauth, io-sasl, io-socks"] --> Requests
    Hosts["<b>Hosts</b><br/>io-net-std, io-fs-std, io-time-std, etc"] --> Requests
    Requests["<b>Requests</b><br/>io-net, io-fs, io-time, etc"] --> Core
    Core["<b>Core</b><br/>io-free"]
```

- **The core** defines how a coroutine asks and how an application answers. It knows no request.
- **Requests** say what can be asked, with one crate per domain: network, files, time, etc.
- **Hosts** perform these requests for real. An application picks one per domain, or writes its own.
- **Protocols** only know the core and the requests, never the host that answers them.

## Libraries

Everything starts from the core, [io-free](https://github.com/io-free/io-free). Then, each domain has its requests and its hosts:

| Domain | Requests | Hosts |
|---|---|---|
| Network: TCP, TLS, Unix and UDP sockets | [io-net](https://github.com/io-free/io-net) | [io-net-std](https://github.com/io-free/io-net-std) |
| Files and directories | [io-fs](https://github.com/io-free/io-fs) | [io-fs-std](https://github.com/io-free/io-fs-std) |
| Clocks and sleep | [io-time](https://github.com/io-free/io-time) | [io-time-std](https://github.com/io-free/io-time-std) |
| Environment variables, home directory, hostname | [io-env](https://github.com/io-free/io-env) | [io-env-std](https://github.com/io-free/io-env-std) |
| Running programs | [io-process](https://github.com/io-free/io-process) | [io-process-std](https://github.com/io-free/io-process-std) |
| Secure random bytes | [io-random](https://github.com/io-free/io-random) | [io-random-std](https://github.com/io-free/io-random-std) |
| Desktop notifications | [io-notify](https://github.com/io-free/io-notify) | [io-notify-dbus](https://github.com/io-free/io-notify-dbus) (Linux), [io-notify-rust](https://github.com/io-free/io-notify-rust) (macOS and Windows) |

The `-std` hosts are blocking, built on the Rust standard library. There is no ready-made host for tokio yet, but [this example](https://github.com/io-free/io-http/blob/master/examples/tokio_client.rs) shows how to write one.

Finally, the protocols:

- [io-http](https://github.com/io-free/io-http): HTTP/1.0 and HTTP/1.1 client
- [io-oauth](https://github.com/io-free/io-oauth): OAuth 2.0 client
- [io-sasl](https://github.com/io-free/io-sasl): SASL mechanisms, from PLAIN to SCRAM and OAUTHBEARER
- [io-socks](https://github.com/io-free/io-socks): SOCKS5 client

Pimalaya maintains more of them for its own domain, like [io-imap](https://github.com/pimalaya/io-imap), [io-smtp](https://github.com/pimalaya/io-smtp), [io-jmap](https://github.com/pimalaya/io-jmap), [io-managesieve](https://github.com/pimalaya/io-managesieve) or [io-webdav](https://github.com/pimalaya/io-webdav) (CalDAV and CardDAV).

All the libraries of this organization are licensed under MIT or Apache-2.0, at your choice.

## Where to find what

- **Understand the pattern**: the [io-free README](https://github.com/io-free/io-free#readme) holds a complete program, and the [header of the crate](https://github.com/io-free/io-free/blob/master/src/lib.rs) explains every piece of it.
- **Examples**: [TLS and STARTTLS](https://github.com/io-free/io-net-std/tree/master/examples), [HTTP, blocking and on tokio](https://github.com/io-free/io-http/tree/master/examples), [OAuth flows](https://github.com/io-free/io-oauth/tree/master/examples), [SOCKS5](https://github.com/io-free/io-socks/tree/master/examples).
- **Real applications**: [Himalaya](https://github.com/pimalaya/himalaya) (emails), [Neverest](https://github.com/pimalaya/neverest) (synchronization), [Ortie](https://github.com/pimalaya/ortie) (OAuth tokens) or the [Android app](https://github.com/pimalaya/android).
- **API documentation**: run `cargo doc --open` inside a repository, till the first releases bring it to [docs.rs](https://docs.rs).
- **Specifications**: what a library guarantees is in its cairn/spec folder, and why it changed in cairn/log (see [Cairn](https://github.com/pimalaya/cairn)).
- **Questions and ideas**: come and talk on [Matrix](https://matrix.to/#/#pimalaya:matrix.org).
- **Bugs**: open an issue on the repository of the library.
- **Contributing**: read the CONTRIBUTING.md of the repository, and the [AI policy](https://github.com/pimalaya/.github/blob/master/AI_POLICY.md).

## Social

- Chat on [Matrix](https://matrix.to/#/#pimalaya:matrix.org)
- News on [Mastodon](https://fosstodon.org/@pimalaya) or [RSS](https://fosstodon.org/@pimalaya.rss)
- Mail at [pimalaya.org@posteo.net](mailto:pimalaya.org@posteo.net)

## Sponsoring

[![nlnet](https://nlnet.nl/logo/banner-160x60.png)](https://nlnet.nl/)

Special thanks to the [NLnet foundation](https://nlnet.nl/) and the [European Commission](https://www.ngi.eu/) that have been financially supporting the project for years:

- 2022 → 2023: [NGI Assure](https://nlnet.nl/project/Himalaya/)
- 2023 → 2024: [NGI Zero Entrust](https://nlnet.nl/project/Pimalaya/)
- 2024 → 2026: [NGI Zero Core](https://nlnet.nl/project/Pimalaya-PIM/)
- 2026 → 2027: [NGI Zero Commons Fund](https://nlnet.nl/project/Pimalaya-pimdir/)

This program is part of Pimalaya, free software funded entirely by grants and donations. If you find it useful, consider [sponsoring](https://pimalaya.org/sponsor/) its development:

[![GitHub](https://img.shields.io/badge/-GitHub%20Sponsors-fafbfc?logo=GitHub%20Sponsors)](https://github.com/sponsors/soywod)
[![Ko-fi](https://img.shields.io/badge/-Ko--fi-ff5e5a?logo=Ko-fi&logoColor=ffffff)](https://ko-fi.com/pimalaya)
[![Buy Me a Coffee](https://img.shields.io/badge/-Buy%20Me%20a%20Coffee-ffdd00?logo=Buy%20Me%20A%20Coffee&logoColor=000000)](https://www.buymeacoffee.com/pimalaya)
[![Liberapay](https://img.shields.io/badge/-Liberapay-f6c915?logo=Liberapay&logoColor=222222)](https://liberapay.com/pimalaya)
[![thanks.dev](https://img.shields.io/badge/-thanks.dev-000000?logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQuMDk3IiBoZWlnaHQ9IjE3LjU5NyIgY2xhc3M9InctMzYgbWwtMiBsZzpteC0wIHByaW50Om14LTAgcHJpbnQ6aW52ZXJ0IiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPjxwYXRoIGQ9Ik05Ljc4MyAxNy41OTdINy4zOThjLTEuMTY4IDAtMi4wOTItLjI5Ny0yLjc3My0uODktLjY4LS41OTMtMS4wMi0xLjQ2Mi0xLjAyLTIuNjA2di0xLjM0NmMwLTEuMDE4LS4yMjctMS43NS0uNjc4LTIuMTk1LS40NTItLjQ0Ni0xLjIzMi0uNjY5LTIuMzQtLjY2OUgwVjcuNzA1aC41ODdjMS4xMDggMCAxLjg4OC0uMjIyIDIuMzQtLjY2OC40NTEtLjQ0Ni42NzctMS4xNzcuNjc3LTIuMTk1VjMuNDk2YzAtMS4xNDQuMzQtMi4wMTMgMS4wMjEtMi42MDZDNS4zMDUuMjk3IDYuMjMgMCA3LjM5OCAwaDIuMzg1djEuOTg3aC0uOTg1Yy0uMzYxIDAtLjY4OC4wMjctLjk4LjA4MmExLjcxOSAxLjcxOSAwIDAgMC0uNzM2LjMwN2MtLjIwNS4xNTYtLjM1OC4zODQtLjQ2LjY4Mi0uMTAzLjI5OC0uMTU0LjY4Mi0uMTU0IDEuMTUxVjUuMjNjMCAuODY3LS4yNDkgMS41ODYtLjc0NSAyLjE1NS0uNDk3LjU2OS0xLjE1OCAxLjAwNC0xLjk4MyAxLjMwNXYuMjE3Yy44MjUuMyAxLjQ4Ni43MzYgMS45ODMgMS4zMDUuNDk2LjU3Ljc0NSAxLjI4Ny43NDUgMi4xNTR2MS4wMjFjMCAuNDcuMDUxLjg1NC4xNTMgMS4xNTIuMTAzLjI5OC4yNTYuNTI1LjQ2MS42ODIuMTkzLjE1Ny40MzcuMjYuNzMyLjMxMi4yOTUuMDUuNjIzLjA3Ni45ODQuMDc2aC45ODVabTE0LjMxNC03LjcwNmgtLjU4OGMtMS4xMDggMC0xLjg4OC4yMjMtMi4zNC42NjktLjQ1LjQ0NS0uNjc3IDEuMTc3LS42NzcgMi4xOTVWMTQuMWMwIDEuMTQ0LS4zNCAyLjAxMy0xLjAyIDIuNjA2LS42OC41OTMtMS42MDUuODktMi43NzQuODloLTIuMzg0di0xLjk4OGguOTg0Yy4zNjIgMCAuNjg4LS4wMjcuOTgtLjA4LjI5Mi0uMDU1LjUzOC0uMTU3LjczNy0uMzA4LjIwNC0uMTU3LjM1OC0uMzg0LjQ2LS42ODIuMTAzLS4yOTguMTU0LS42ODIuMTU0LTEuMTUydi0xLjAyYzAtLjg2OC4yNDgtMS41ODYuNzQ1LTIuMTU1LjQ5Ny0uNTcgMS4xNTgtMS4wMDQgMS45ODMtMS4zMDV2LS4yMTdjLS44MjUtLjMwMS0xLjQ4Ni0uNzM2LTEuOTgzLTEuMzA1LS40OTctLjU3LS43NDUtMS4yODgtLjc0NS0yLjE1NXYtMS4wMmMwLS40Ny0uMDUxLS44NTQtLjE1NC0xLjE1Mi0uMTAyLS4yOTgtLjI1Ni0uNTI2LS40Ni0uNjgyYTEuNzE5IDEuNzE5IDAgMCAwLS43MzctLjMwNyA1LjM5NSA1LjM5NSAwIDAgMC0uOTgtLjA4MmgtLjk4NFYwaDIuMzg0YzEuMTY5IDAgMi4wOTMuMjk3IDIuNzc0Ljg5LjY4LjU5MyAxLjAyIDEuNDYyIDEuMDIgMi42MDZ2MS4zNDZjMCAxLjAxOC4yMjYgMS43NS42NzggMi4xOTUuNDUxLjQ0NiAxLjIzMS42NjggMi4zNC42NjhoLjU4N3oiIGZpbGw9IiNmZmYiLz48L3N2Zz4=)](https://thanks.dev/u/gh/soywod)
[![PayPal](https://img.shields.io/badge/-PayPal-0079c1?logo=PayPal&logoColor=ffffff)](https://www.paypal.com/paypalme/soywod)
